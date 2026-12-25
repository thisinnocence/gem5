# gem5 总线仲裁：Classic XBar 的 Layer、排队与重试

源码基线：`a7c8753b3d`（当前 HEAD 只是在之后提交了笔记）。

构建配置：`build/ARM/gem5.opt`（gem5 25.1.0.1），ARM `starter_se.py`，
`--cpu minor --num-cores 2/4` 与 `--cpu o3 --num-cores 4`。

本文证据来源：

- 源码静态阅读，结合 `clangd` / `lsp` 的 definition、hover、references；
- `build/ARM/gem5.opt` 运行 ARM 多核程序，打开
  `BaseXBar,CoherentXBar,PacketQueue` 调试日志；
- `gdb` 在 `BaseXBar::Layer::tryTiming`、`retryWaiting`、
  `failedTiming`、`recvRetry` 断点抓取的运行时状态和调用栈。

先给结论：

| 问题 | 结论 |
| --- | --- |
| 总线仲裁在哪 | 不在一个全局 `Bus` 对象里，而在 `BaseXBar::Layer` |
| 一个仲裁点管什么 | 一个目标端口 + 一种包方向/类型 |
| 竞争时怎么选 | 到达顺序 FIFO；当前包未完成就 `push_back` 排队 |
| 是否有优先级/轮询 | Classic XBar 没有权重、QoS、轮询指针；只有 FIFO 和“失败重试优先” |
| 拿到总线后占用多久 | `header_latency` + `ceil(size / width)` 个周期 |
| 请求被下游拒绝怎么办 | `failedTiming` 记下 `waitingForPeer`，等下游 `recvReqRetry` |
| 响应会不会被下游拒绝 | 不会；CPU-side 是 queued port，响应入队必然成功。`respLayer` 忙时仍会 `tryTiming` 拒绝源端口，之后由 `RespLayer` retry |
| 和 AMBA 的关系 | 结构上对应 AXI/ACE 的多通道互连；但 gem5 用 packet + retry 建模，不逐周期模拟 VALID/READY |

---

## 1. 先看结构：XBar 里到底有几个“仲裁器”

### 1.1 `Layer` 就是仲裁点

`BaseXBar` 里的关键注释已经说得很直接：

- [`src/mem/xbar.hh:77-88`](../src/mem/xbar.hh#L77-L88)

```cpp
/**
 * A layer is an internal crossbar arbitration point with its own
 * flow control. Each layer is a converging multiplexer tree. By
 * instantiating one layer per destination port (and per packet
 * type, i.e. request, response, snoop request and snoop
 * response), we model full crossbar structures like AXI, ACE,
 * PCIe, etc.
 */
```

也就是说，gem5 的 classic crossbar 不是“所有端口抢一根共享总线”，而是：

- 对每个 **目标端口** 建一个收敛点；
- 再按 **包类型/方向** 拆成不同的 Layer；
- 每个 Layer 自己维护流控状态、等待队列和占用时间。

在 `CoherentXBar` 的构造函数里可以明确看到每个端口创建了哪些 Layer：

- [`src/mem/coherent_xbar.cc:74-108`](../src/mem/coherent_xbar.cc#L74-L108)

```cpp
// 每个 mem_side_port（目标端口）：
reqLayers.push_back(new ReqLayer(*bp, *this, ...));
snoopLayers.push_back(new SnoopRespLayer(*bp, *this, ...));

// 每个 cpu_side_port（目标端口）：
respLayers.push_back(new RespLayer(*bp, *this, ...));
```

`NoncoherentXBar` 结构相同，但没有 snoop 方向的 Layer：

- [`src/mem/noncoherent_xbar.cc:62-89`](../src/mem/noncoherent_xbar.cc#L62-L89)

### 1.2 Layer 类型对照

| Layer 子类 | `SrcType` → `DstType` | 建在哪里 | 负责什么 | `sendRetry` 调什么 |
| --- | --- | --- | --- | --- |
| `ReqLayer` | `ResponsePort*` → `RequestPort` | 每个 mem-side 目标端口 | CPU-side 的请求发往内存侧 | `retry_port->sendRetryReq()` |
| `RespLayer` | `RequestPort*` → `ResponsePort` | 每个 cpu-side 目标端口 | 内存侧的响应发往 CPU-side | `retry_port->sendRetryResp()` |
| `SnoopRespLayer` | `ResponsePort*` → `RequestPort` | 每个 mem-side 目标端口（Coherent） | 需要作为 snoop response 继续向下的响应 | `retry_port->sendRetrySnoopResp()` |

对应源码：

- [`src/mem/xbar.hh:237-305`](../src/mem/xbar.hh#L237-L305)

所以同一个 XBar 内，不同目标端口的不同 Layer 可以并行工作；只有发往
**同一个目标端口、同一类包** 的请求才会被同一个 Layer 仲裁。这一点和
AXI/ACE 的 crossbar 很像：拓扑上是 full crossbar，但每个 slave/通道的
汇聚点要自己仲裁。

> 注意：`XBar.py` 的注释写的是 “one Layer per requestor”，但 C++ 构造
> 代码是按 **destination port** 建 Layer；以 C++ 代码为准。

---

## 2. 核心数据结构：一个 Layer 的全部状态

`BaseXBar::Layer` 只有三个核心状态字段：

- [`src/mem/xbar.hh:187-217`](../src/mem/xbar.hh#L187-L217)

```cpp
enum State { IDLE, BUSY, RETRY };

State state;

// 已经尝试过、但被 busy 的 Layer 拒绝的源端口，按到达顺序排
std::deque<SrcType*> waitingForLayer;

// 已经发往目标端口失败，正在等目标端口发 retry 的那个源端口
SrcType* waitingForPeer;

void releaseLayer();
EventFunctionWrapper releaseEvent;

statistics::Scalar occupancy;
statistics::Formula utilization;
```

加上从父类继承来的：

- [`src/mem/xbar.hh:307-317`](../src/mem/xbar.hh#L307-L317)
  - `frontendLatency`
  - `forwardLatency`
  - `responseLatency`
  - `headerLatency`
  - `width`

以及 [`src/mem/xbar.cc:108-143`](../src/mem/xbar.cc#L108-L143) 的
`calcPacketTiming` 用 `width` 计算 `payloadDelay`：

```cpp
if (pkt->hasData()) {
    pkt->payloadDelay = std::max<Tick>(
        pkt->payloadDelay,
        divCeil(pkt->getSize(), width) * clockPeriod());
}
```

因此一个 Layer 的忙时间，不只和包头有关，还和包大小、总线宽度有关。

### 2.1 三个状态的关系

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> BUSY: tryTiming 成功
    BUSY --> BUSY: 新请求 tryTiming 失败，push_back(waitingForLayer)
    BUSY --> IDLE: releaseEvent -> releaseLayer
    IDLE --> RETRY: releaseLayer 发现等待者，retryWaiting 弹出队首
    RETRY --> BUSY: 队首同步重发 tryTiming
    RETRY --> BUSY: 队首未同步重发，occupyLayer(下一个时钟沿)
    BUSY --> BUSY: 目标端口拒绝，failedTiming 记录 waitingForPeer
    IDLE --> RETRY: recvRetry 且 state==IDLE，push_front(waitingForPeer)
    BUSY --> BUSY: recvRetry 且 state==BUSY，push_front(waitingForPeer)
```

注意图中 `BUSY` 和 `waitingForPeer` 是正交的：即使 `releaseEvent` 已经把
`state` 改回 `IDLE`，只要 `waitingForPeer != NULL`，Layer 仍然不会让新的
请求通过，而是继续等下游 retry。

---

## 3. 核心函数逐个讲

### 3.1 `tryTiming()`：仲裁入口

- [`src/mem/xbar.cc:186-213`](../src/mem/xbar.cc#L186-L213)

```cpp
if (state == BUSY || waitingForPeer != NULL) {
    assert(std::find(waitingForLayer.begin(), waitingForLayer.end(),
                     src_port) == waitingForLayer.end());
    waitingForLayer.push_back(src_port);
    return false;
}
state = BUSY;
return true;
```

行为可以拆成三点：

1. **Layer 空闲且没有等下游**：直接把 `state` 设为 `BUSY`，返回 `true`，
   相当于“仲裁赢了”。
2. **Layer 正忙，或正在等下游 retry**：把调用者塞到 `waitingForLayer`
   队尾，返回 `false`。
3. **不轮询、不比较优先级**：`push_back` 就是按“谁先来谁在前”排队。

注意 `state == RETRY` 不拒绝请求：`retryWaiting()` 刚刚给队首发了 retry，
队首同步回调 `tryTiming()` 时，`state` 从 `RETRY` 变成 `BUSY`，正常得到
总线。

### 3.2 `succeededTiming()`、`failedTiming()`、`occupyLayer()`

- [`src/mem/xbar.cc:165-182`](../src/mem/xbar.cc#L165-L182)
- [`src/mem/xbar.cc:217-247`](../src/mem/xbar.cc#L217-L247)

成功路径：

```cpp
state = BUSY;               // tryTiming 已经设置
releaseEvent.schedule(...); // occupyLayer(busy_time)
occupancy += until - curTick();
```

`occupyLayer` 做两件事：

- 在 `until` 时刻调度 `releaseEvent`；
- 累加 `occupancy`，用于 `utilization = occupancy / simTicks`。

失败路径：

```cpp
assert(waitingForPeer == NULL);
waitingForPeer = src_port;
assert(state == BUSY);
occupyLayer(busy_time);
```

失败时 `busy_time` 通常是 `clockEdge(Cycles(1))`，也就是至少占用到下一个
时钟沿。这样 Layer 不会在同一个 tick 里又让别的源端口进来；同时
`waitingForPeer` 记下了“哪一笔交易已经占用了这个 Layer，只是下游还没收”。

> 在 `CoherentXBar::recvTimingReq` 里，`failedTiming` 有两个入口：
> 一是 clean 操作在 snoop 前预检下游是否 busy
> [`src/mem/coherent_xbar.cc:204-215`](../src/mem/coherent_xbar.cc#L204-L215)；
> 二是通用的 `sendTimingReq` 返回失败
> [`src/mem/coherent_xbar.cc:310-323`](../src/mem/coherent_xbar.cc#L310-L323)。
> 两种最终都是同一个状态机行为。

### 3.3 `releaseLayer()`：忙时间结束，开始下一轮

- [`src/mem/xbar.cc:251-271`](../src/mem/xbar.cc#L251-L271)

```cpp
state = IDLE;

if (!waitingForLayer.empty()) {
    if (waitingForPeer == NULL)
        retryWaiting();
} else if (waitingForPeer == NULL &&
           drainState() == DrainState::Draining) {
    signalDrainDone();
}
```

两个关键条件：

- 只有 `waitingForPeer == NULL` 时才会去 retry `waitingForLayer`；
  如果还在等下游，说明刚才失败的那笔交易还没有完成，不能把 Layer 交给别人。
- 如果等待队列为空，并且系统正在 drain，才通知 drain 完成。

### 3.4 `retryWaiting()`：按 FIFO 叫下一个

- [`src/mem/xbar.cc:273-306`](../src/mem/xbar.cc#L273-L306)

```cpp
assert(!waitingForLayer.empty());
assert(state == IDLE);

state = RETRY;
SrcType* retryingPort = waitingForLayer.front();
waitingForLayer.pop_front();

sendRetry(retryingPort);

if (state == RETRY) {
    state = BUSY;
    occupyLayer(xbar.clockEdge());
}
```

这里有三个值得注意的细节：

1. `state` 先设为 `RETRY`，再调用 `sendRetry`，最后检查状态是否还是
   `RETRY`。
2. 如果被 retry 的源端口在 `sendRetry` 调用栈里同步重发并成功进入
   `tryTiming`，`state` 会变成 `BUSY`，函数返回时就不会重复占用。
3. 如果源端口收到 retry 后没有立刻重发（比如 cache 的 writeback 已经被
   squash），`state` 仍是 `RETRY`，于是 Layer 自己把它改成 `BUSY`，并
   占用到下一个时钟沿；这避免了 Layer 空转时被新请求插队。

### 3.5 `recvRetry()`：下游说“我现在能收了”

- [`src/mem/xbar.cc:308-330`](../src/mem/xbar.cc#L308-L330)

```cpp
assert(waitingForPeer != NULL);

waitingForLayer.push_front(waitingForPeer);
waitingForPeer = NULL;

if (state == IDLE)
    retryWaiting();
else
    assert(state == BUSY);
```

这里的 `push_front` 是 Classic XBar 里唯一一处显式“插队”：

- `waitingForPeer` 是之前已经拿到 Layer、但被下游拒绝的那笔交易；
- 下游现在 retry 了，它仍然是这笔交易在等，所以放回等待队列 **最前面**；
- 如果 Layer 已经 IDLE（releaseEvent 已经跑过，但之前因为
  `waitingForPeer` 没敢 retry 别人），立刻 `retryWaiting()` 让它先走；
- 如果仍然 BUSY，就先留在队首，等当前占用结束后第一个被 retry。

### 3.6 三种 retry 对应到不同的端口 API

- [`src/mem/xbar.hh:252-305`](../src/mem/xbar.hh#L252-L305)

| Layer | `sendRetry` 实际调用 | 接收方 |
| --- | --- | --- |
| `ReqLayer` | `sendRetryReq()` | `ResponsePort::recvReqRetry()` |
| `RespLayer` | `sendRetryResp()` | `RequestPort::recvRespRetry()` |
| `SnoopRespLayer` | `sendRetrySnoopResp()` | `RequestPort::recvRetrySnoopResp()` |

端口协议的 go/retry 语义在：

- [`src/mem/protocol/timing.cc:49-104`](../src/mem/protocol/timing.cc#L49-L104)
  - `sendTimingReq()` 实际调用对端 `recvTimingReq()`，返回 `bool`；
  - 返回 `false` 时，发送方必须等 `recvReqRetry()`，之后才能重发；
  - `tryTiming()` 调用对端 `tryTiming()`，只是一个“现在能不能接”的探测。

---

## 4. 发送方怎么配合：PacketQueue 与 cache 的 blocked 状态

XBar 的 `cpuSidePorts` 是 `QueuedResponsePort`：

- [`src/mem/qport.hh:61-100`](../src/mem/qport.hh#L61-L100)

它的响应先进入 `RespPacketQueue`，通过 `schedTimingResp()` 入队，因此
XBar 向下游 CPU-side 发响应时一般不会失败。请求方向则由缓存/CPU 侧的
端口自己维护队列或状态：

### 4.1 `PacketQueue::retry()`

- [`src/mem/packet_queue.cc:65-72`](../src/mem/packet_queue.cc#L65-L72)

```cpp
void
PacketQueue::retry()
{
    DPRINTF(PacketQueue, "Queue %s received retry\n", name());
    assert(waitingOnRetry);
    waitingOnRetry = false;
    sendDeferredPacket();
}
```

### 4.2 `PacketQueue::sendDeferredPacket()`

- [`src/mem/packet_queue.cc:190-218`](../src/mem/packet_queue.cc#L190-L218)

```cpp
DeferredPacket dp = transmitList.front();
transmitList.pop_front();

waitingOnRetry = !sendTiming(dp.pkt);

if (!waitingOnRetry) {
    schedSendEvent(deferredPacketReadyTime());
} else {
    transmitList.emplace_front(dp);
}
```

这正好对应 AXI 的“发送方保持 VALID”：

- 先从队列取队首发送；
- `sendTiming` 返回 `false` → 设置 `waitingOnRetry`，把包放回队首；
- 收到 `retry()` 后再执行 `sendDeferredPacket()`。

`PacketQueue` 的队列按 `tick` 排序，同地址还可以有 `forceOrder` 约束：

- [`src/mem/packet_queue.cc:106-151`](../src/mem/packet_queue.cc#L106-L151)

### 4.3 cache 的特殊队列：`CacheReqPacketQueue`

Cache 的请求队列不是普通 `transmitList`，而是从 MSHR / write buffer 取：

- [`src/mem/cache/base.cc:2723-2756`](../src/mem/cache/base.cc#L2723-L2756)

```cpp
QueueEntry* entry = cache.getNextQueueEntry();
...
if (checkConflictingSnoop(entry->getTarget()->pkt)) {
    return;
}
waitingOnRetry = entry->sendPacket(cache);
```

所以 cache 收到 retry 时，重新取的“下一笔”不一定是刚才失败的包：
如果之前失败的 writeback 已经被 snoop 消除，`getNextQueueEntry()` 可能
拿到别的请求。这也解释了 `PacketQueue::retry()` 注释里所说的“不一定
是同一个 packet”。

### 4.4 cache 对下游请求的拒绝

Cache 的 CPU-side 端口可以通过 `blocked` / `mustSendRetry` 拒绝请求：

- [`src/mem/cache/base.cc:2606-2619`](../src/mem/cache/base.cc#L2606-L2619)

```cpp
if (cache.system->bypassCaches() || pkt->isExpressSnoop()) {
    // 永远放行 express snoop
    return true;
} else if (blocked || mustSendRetry) {
    mustSendRetry = true;
    return false;
}
```

解除 blocked 时，`clearBlocked()` 会调度 `sendRetryEvent`：

- [`src/mem/cache/base.cc:167-186`](../src/mem/cache/base.cc#L167-L186)

```cpp
blocked = false;
if (mustSendRetry) {
    cache.schedule(sendRetryEvent, curTick() + 1);
}
...
mustSendRetry = false;
sendRetryReq();
```

这条路径正是 XBar 的 `recvReqRetry()` 来源。比如缓存 MSHR 满、write
buffer 满或目标数达到上限时，cache 就会先拒绝，之后通过
`sendRetryReq()` 通知 XBar。

---

## 5. CoherentXBar 的特化：普通请求、响应、snoop

### 5.1 `recvTimingReq()` 的仲裁入口

- [`src/mem/coherent_xbar.cc:148-171`](../src/mem/coherent_xbar.cc#L148-L171)

```cpp
PortID mem_side_port_id = findPort(pkt);

if (!is_express_snoop &&
    !reqLayers[mem_side_port_id]->tryTiming(src_port)) {
    DPRINTF(... BUSY ...);
    return false;
}
```

三个要点：

- 先 `findPort` 决定目标 mem-side 端口，再用对应的 `reqLayers` 仲裁；
  路由问题见 [`notes/gem5总线路由.md`](gem5总线路由.md)。
- **express snoop 完全绕过 Layer 状态机**：`!is_express_snoop` 条件为
  假时，不调用 `tryTiming`，也不占用 Layer。
- 普通请求成功后会走 `succeededTiming()`：
  [`src/mem/coherent_xbar.cc:351-352`](../src/mem/coherent_xbar.cc#L351-L352)。

### 5.2 响应路径

- [`src/mem/coherent_xbar.cc:446-506`](../src/mem/coherent_xbar.cc#L446-L506)

`recvTimingResp()` 对目标 `respLayers[cpu_side_port_id]` 调
`tryTiming(src_port)`，成功后用 `schedTimingResp()` 发给 CPU-side port，
再 `succeededTiming(packetFinishTime)`。

但注意：

- 如果 `respLayer` 正忙，`tryTiming(src_port)` 仍会返回 `false`，源端口
  要等 `RespLayer::sendRetry()` → `sendRetryResp()` 后再重发；
- CPU-side port 是 `QueuedResponsePort`，`schedTimingResp()` 只是入队，
  不会失败；
- 因此响应层没有 `failedTiming` 之类的“下游拒绝”路径，
  `waitingForPeer` 不会被置位；
- `CoherentXBar::recvReqRetry()` 也只转发给 `reqLayers`，不转发给
  `respLayers`：
  [`src/mem/coherent_xbar.cc:727-734`](../src/mem/coherent_xbar.cc#L727-L734)

```cpp
// responses and snoop responses never block on forwarding them,
// so the retry will always be coming from a port to which we
// tried to forward a request
reqLayers[mem_side_port_id]->recvRetry();
```

### 5.3 snoop 响应与 snoop 请求

Snoop 请求的广播走 `forwardTiming()`：

- [`src/mem/coherent_xbar.cc:699-725`](../src/mem/coherent_xbar.cc#L699-L725)

```cpp
// cache is not allowed to refuse snoop
p->sendTimingSnoopReq(pkt);
```

也就是说，**snoop request 不走仲裁、不能拒绝**，和 AMBA ACE 里 snoop
请求通道的语义相近；它直接发给目标缓存。

Snoop 响应在 `recvTimingSnoopResp()` 里分两种：

- [`src/mem/coherent_xbar.cc:570-608`](../src/mem/coherent_xbar.cc#L570-L608)

| 情况 | 用哪个 Layer | 处理 |
| --- | --- | --- |
| `forwardAsSnoop == true` | `snoopLayers[dest_port_id]` | 作为 snoop response 继续转发到 mem-side |
| `forwardAsSnoop == false` | `respLayers[dest_port_id]` | 这是本 XBar 发起的 snoop 的响应，转成普通响应回请求方 |

所以 `CoherentXBar` 的完整仲裁点其实是：

- 每个 mem-side：`reqLayers[i]` + `snoopLayers[i]`
- 每个 cpu-side：`respLayers[i]`

### 5.4 NoncoherentXBar

- [`src/mem/noncoherent_xbar.cc:101-176`](../src/mem/noncoherent_xbar.cc#L101-L176)

没有 snoop，代码更短：

- `recvTimingReq`：`reqLayers[mem_side_port_id]->tryTiming(src_port)`；
- 下游 `sendTimingReq` 失败：`failedTiming(src_port, clockEdge(Cycles(1)))`；
- 成功：`succeededTiming(packetFinishTime)`；
- `recvReqRetry` 同样只转给 `reqLayers`。

---

## 6. 这算不算“轮询仲裁”？

**不算。** 源码里没有 round-robin 指针、权重或优先级比较。它的策略可以
概括为：

| 场景 | 行为 | 源码位置 |
| --- | --- | --- |
| Layer 空闲 | 第一个调用 `tryTiming` 的端口直接赢 | `xbar.cc:197-212` |
| Layer 忙 | 后来的端口按到达顺序进 `waitingForLayer` 队尾 | `xbar.cc:206` |
| 忙时间结束 | 弹出队首 `retryWaiting` | `xbar.cc:288-293` |
| 队首没立刻重发 | Layer 自己占用到下一个时钟沿 | `xbar.cc:298-305` |
| 下游拒绝当前交易 | 记录 `waitingForPeer`，其他端口不能插队 | `xbar.cc:229-247` |
| 下游恢复 | 把 `waitingForPeer` 放回队首，优先重试 | `xbar.cc:319` |

因此：

- 同一 Layer 上，普通竞争是 **FIFO**；
- 下游失败的那笔交易有 **显式优先权**（`push_front`）；
- 完成一笔交易后不会自动“轮到下一个编号”，而是看等待队列里谁最早被
  放进来；
- 没有 QoS、带宽配额、按 master 优先级等机制。

这也意味着：

- 不会有多个源端口同时在一个 Layer 上传输；
- 不同目标端口的 Layer 互不影响，可以并行；
- 响应层虽然也 `tryTiming/occupy`，并会在层忙时让源端口等 retry，但因为
  目标端是 queued port，不会进入 `failedTiming`，也不会出现
  `waitingForPeer`；
- 如果下游长时间不 retry，整个 Layer 会被 `waitingForPeer` 卡住；
  这是模拟下游背压，不是 bug。

---

## 7. 和 AMBA 协议的对照

下面把 AMBA 的几个关键点和 gem5 Classic XBar 放在一起看。AMBA 规范本身
不强制互连采用哪一种仲裁算法，实际 SoC 常用 round-robin 或固定优先级。
gem5 选用的是“FIFO 队列 + retry”的简化实现。

### 7.1 AHB / AXI / ACE 一句话区别

| 协议 | 总线/通道结构 | 典型仲裁方式 |
| --- | --- | --- |
| AHB | 单一共享地址/数据总线，地址和数据流水 | 中央 arbiter 看 `HBUSREQ/HGRANT`，同一时刻一个 master 驱动地址 |
| AXI | 5 个独立通道：AW、W、B、AR、R，VALID/READY 握手 | 互连对每个 slave/通道做仲裁；允许多个 outstanding 和 burst |
| ACE | 在 AXI 基础上增加 snoop 通道 AC/CR/CD | 除普通 AXI 仲裁外，还要处理 snoop 请求/响应的一致性流 |
| gem5 Classic XBar | 每个目标端口一个 Layer，按方向/包类型分多组 | FIFO 等待队列；`sendTiming` 失败后等 retry |

### 7.2 AXI 通道和 gem5 Layer 的对应

| AMBA AXI/ACE | gem5 Classic XBar | 说明 |
| --- | --- | --- |
| AR/AW 地址通道 | `reqLayers[...]` | 请求先经 Layer 仲裁，再发给目标 mem-side port |
| R/B 响应通道 | `respLayers[...]` | 响应反向发回 CPU-side；目标端口是 queued port |
| ACE snoop 响应 | `snoopLayers[...]` | 只有需要作为 snoop response 转发的响应才占用这一层 |
| ACE snoop 请求 | `forwardTiming()` 广播 | 不进 Layer；注释明确 “cache is not allowed to refuse snoop” |
| VALID/READY | `sendTimingReq()` 返回值 + `recvReqRetry()` | 返回 `false` 相当于本次没被接受，发送方保持包并等待 retry |
| 一次 burst 的数据拍 | `payloadDelay = ceil(size / width) * clockPeriod()` | 不拆成逐拍事件，用一个占用窗口近似带宽 |
| interconnect 仲裁 | `tryTiming()` / `waitingForLayer` | 先到先得；同一个 Layer 一次只容纳一笔 |

### 7.3 一个重要差异：响应通道的背压

AXI 的 R/B 通道理论上也有 READY，slave/互连可以拒绝。gem5 Classic XBar
在响应方向使用 `QueuedResponsePort`：

- [`src/mem/xbar.hh:84-88`](../src/mem/xbar.hh#L84-L88) 说明 response layer
  的等待列表存放的是 memory-side ports；
- 如果 `respLayer` 忙，`tryTiming()` 会拒绝源端口，源端口等
  `RespLayer` 发 `sendRetryResp()` 后再重发，这一点仍然有仲裁等待；
- 但 `recvTimingResp()` 通过 `schedTimingResp()` 发给 CPU-side port，
  该调用只是入队、不会失败，所以不会出现 `failedTiming` 或
  `waitingForPeer`。

这点在读代码时容易误解：不要因为看到 `respLayers[...]->tryTiming()` 就
以为响应一定会出现 `failedTiming`；classic XBar 的响应目标端总是接受，
背压只来自 `respLayer` 自身的忙窗口。

### 7.4 与 Ruby/Garnet 网络仲裁的区别

Classic XBar 的 Layer 是 packet 级别的 FIFO 仲裁，但 Ruby/CHI 的片上网络
有另一套显式轮询仲裁，例如 Garnet 的 `SwitchAllocator`：

- [`src/mem/ruby/network/garnet/SwitchAllocator.cc:111-145`](../src/mem/ruby/network/garnet/SwitchAllocator.cc#L111-L145)
  的 `arbitrate_inports()`：每个输入端口按 round-robin 选一个 VC；
- [`src/mem/ruby/network/garnet/SwitchAllocator.cc:163-260`](../src/mem/ruby/network/garnet/SwitchAllocator.cc#L163-L260)
  的 `arbitrate_outports()`：每个输出端口按 round-robin 选一个输入端口，
  并在 `m_round_robin_inport` / `m_round_robin_invc` 上推进轮询指针。

所以不要把这两套机制混在一起：

- **Classic XBar**：`BaseXBar::Layer`，FIFO + retry，没有 RR 指针；
- **Ruby/Garnet 网络**：每个 router 的两级 RR 开关分配；
- 路由表/目标选择是另一个问题，见 [`notes/gem5总线路由.md`](gem5总线路由.md)。

---

## 8. ARM 多核运行证据

### 8.1 O3 4 核：同目标端口的 FIFO 排队

命令：

```sh
build/ARM/gem5.opt \
  --debug-flags=BaseXBar,CoherentXBar,PacketQueue \
  --debug-file=/tmp/xbar_arb_o3.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello
```

日志里 `toL2Bus.reqLayer0` 的开头非常直观：

```text
250: toL2Bus: recvTimingReq: src cpu_side_port[0] packet ReadCleanReq [140:17f] IF
250: toL2Bus.reqLayer0: The crossbar layer is now busy from tick 250 to 500
250: toL2Bus: recvTimingReq: src cpu_side_port[3] ... BUSY
250: toL2Bus: recvTimingReq: src cpu_side_port[6] ... BUSY
250: toL2Bus: recvTimingReq: src cpu_side_port[9] ... BUSY

500: cpus1.icache... Queue ... received retry
500: toL2Bus: recvTimingReq: src cpu_side_port[3] ...
500: toL2Bus.reqLayer0: busy from tick 500 to 750

750: cpus2.icache... Queue ... received retry
750: toL2Bus: recvTimingReq: src cpu_side_port[6] ...
750: toL2Bus.reqLayer0: busy from tick 750 to 1000

1000: cpus3.icache... Queue ... received retry
1000: toL2Bus: recvTimingReq: src cpu_side_port[9] ...
1000: toL2Bus.reqLayer0: busy from tick 1000 to 1250
```

对应关系：

- `cpu_side_port[0]` 先到，拿到 Layer，忙 250 tick；
- `cpu_side_port[3]`、`[6]`、`[9]` 在同一 tick 250 被拒，按这个顺序入队；
- 后续 retry 顺序正是 `[3]` → `[6]` → `[9]`；
- 每笔都占满 250 tick，说明 `toL2Bus` 的 `width=64`、工作频率 4GHz
  （250 tick/cycle）；每个 64B 的 `ReadCleanReq` 在当前配置下占一个忙
  窗口。

`membus.reqLayer0` 也能看到同样的 FIFO 行为（`SystemXBar` 默认
`width=16`，1GHz）：

```text
3500: membus.reqLayer0: busy from tick 3500 to 5000
3750: membus: recvTimingReq: src cpu_side_port[0] ... BUSY
5000: l2.mem_side_port... received retry
5000: membus.reqLayer0: busy from tick 5000 to 6000
5001: membus: recvTimingReq: src cpu_side_port[0] ... BUSY
6000: l2.mem_side_port... received retry
6000: membus.reqLayer0: busy from tick 6000 to 7000
6001: membus: recvTimingReq: ... BUSY
7000: l2.mem_side_port... received retry
7000: membus.reqLayer0: busy from tick 7000 to 8000
```

### 8.2 计数：Layer 拒绝 vs 下游拒绝

O3 4 核本次日志中的事件数：

| 事件 | 次数 |
| --- | ---: |
| `BUSY`（Layer 自己忙，被 `tryTiming` 拒绝） | 1041 |
| `RETRY`（下游拒绝，进入 `failedTiming`） | 20 |
| `Queue ... received retry`（源端口收到 retry） | 1061 |
| `layer is now busy`（占用窗口开始） | 7203 |

`1061 = 1041 + 20`：源端口收到的 retry 正好由两类事件构成：

- 被 Layer 排队后，`releaseLayer -> retryWaiting` 发出的 retry；
- 被下游拒绝后，下游恢复时 `recvRetry()` 发出的 retry。

作为对照，minor 2 核短程序（同样开 debug flags）日志里：

- `BUSY = 242`，`RETRY = 0`，`received retry = 242`；
- 说明这次运行中所有竞争都发生在 XBar Layer 自身，没有触发下游
  `failedTiming`。

### 8.3 Stats 里的 Layer 占用

`--outdir` 统计文件 `/tmp/arb_o3_stats/stats.txt`：

| 指标 | `occupancy`（ticks） | `simTicks` | 实际比例 |
| --- | ---: | ---: | ---: |
| `toL2Bus.reqLayer0` | 543,980 | 20,397,750 | 2.67% |
| `toL2Bus.respLayer0` | 149,249 | 20,397,750 | 0.73% |
| `membus.reqLayer0` | 2,260,516 | 20,397,750 | 11.08% |
| `membus.respLayer0` | 9,114,247 | 20,397,750 | 44.68% |

`stats.txt` 打印的 `utilization` 受 `precision(1)` 影响：

- [`src/mem/xbar.cc:157-161`](../src/mem/xbar.cc#L157-L161) 设置
  `utilization.precision(1)`，并且 `utilization = occupancy / simTicks`；
- 所以 2.67% 会显示为 `0.0`，11.08% 显示为 `0.1`，44.68% 显示为
  `0.4`。用原始 `occupancy` 除以 `simTicks` 才能看到真实比例。

---

## 9. gdb 断点看到的运行时状态

### 9.1 `tryTiming()`：竞争时返回 false

在 4 核 minor 配置上：

```sh
gdb -q -batch \
  -ex "break 'gem5::BaseXBar::Layer<gem5::ResponsePort, gem5::RequestPort>::tryTiming(gem5::ResponsePort*)'" \
  -ex 'run configs/example/arm/starter_se.py --cpu minor --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 6' -ex 'p state' -ex 'p waitingForLayer.size()' \
  --args build/ARM/gem5.opt
```

调用栈：

```text
BaseXBar::Layer<ResponsePort, RequestPort>::tryTiming
CoherentXBar::recvTimingReq
RequestPort::sendTimingReq
BaseCache::sendMSHRQueuePacket
BaseCache::CacheReqPacketQueue::sendDeferredPacket
EventFunctionWrapper::process
```

gdb 结果：

- 第一次命中：`state == IDLE`；
- 继续执行后第二次命中：`state == BUSY`。

这说明已有请求占用了 `reqLayer0`，新来的 cache 请求在
`CoherentXBar::recvTimingReq()` 里被 `tryTiming()` 拒绝，返回 `false`，
随后发送方保持 `waitingOnRetry`。

### 9.2 `retryWaiting()`：队里有 3 个等待者

```sh
gdb -q -batch \
  -ex "break 'gem5::BaseXBar::Layer<gem5::ResponsePort, gem5::RequestPort>::retryWaiting()'" \
  -ex 'run configs/example/arm/starter_se.py --cpu minor --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 8' -ex 'p state' -ex 'p waitingForLayer.size()' \
  --args build/ARM/gem5.opt
```

命中时：

```text
state = IDLE
waitingForLayer.size() = 3
```

调用栈来自 `EventFunctionWrapper::process`，也就是 `releaseEvent` 触发的
`releaseLayer -> retryWaiting`。4 个核同时访问同一目标，1 个正在占用，
另外 3 个正好在 `waitingForLayer` 里，和日志里的 `[3],[6],[9]` 顺序对应。

### 9.3 `failedTiming()`：下游拒绝时进入等待 peer

O3 4 核运行在 tick 104000 命中 `failedTiming`：

```text
BaseXBar::Layer<ResponsePort, RequestPort>::failedTiming
CoherentXBar::recvTimingReq
RequestPort::sendTimingReq
BaseCache::sendMSHRQueuePacket
BaseCache::CacheReqPacketQueue::sendDeferredPacket
ResponsePort::sendRetryReq
BaseXBar::ReqLayer::sendRetry
BaseXBar::Layer<ResponsePort, RequestPort>::retryWaiting
```

gdb 参数和状态：

```text
src_port = 0x...
busy_time = 104250
state = BUSY
waitingForPeer = NULL   # 断点在函数入口，下面马上赋值
```

这条栈很有意思：它不是普通的第一次发送失败，而是

1. `releaseEvent` 触发 `retryWaiting()`；
2. `retryWaiting()` 给等待队列队首发 `sendRetryReq()`；
3. 发送方同步重发，重新进入 `CoherentXBar::recvTimingReq()`；
4. 下游仍然拒绝，于是 `failedTiming()` 被嵌套调用。

这也验证了 `retryWaiting()` 注释里说的“同步重发可能在 zero time 内
再次调用 Layer”。

### 9.4 `recvRetry()`：下游恢复，插回队首并立刻重试

同一次 O3 运行中：

```sh
gdb -q -batch \
  -ex "break 'gem5::BaseXBar::Layer<gem5::ResponsePort, gem5::RequestPort>::recvRetry()'" \
  -ex 'run ...' \
  -ex 'bt 9' -ex 'p state' -ex 'p waitingForPeer' -ex 'p waitingForLayer.size()' \
  --args build/ARM/gem5.opt
```

调用栈：

```text
BaseXBar::Layer<ResponsePort, RequestPort>::recvRetry
ResponsePort::sendRetryReq
BaseCache::CacheResponsePort::processSendRetry
<std::function>::operator()
EventFunctionWrapper::process
```

命中时：

```text
state = IDLE
waitingForPeer = 0x...（非 NULL）
waitingForLayer.size() = 0
```

对应 `recvRetry()` 的入口状态：`waitingForPeer` 非空，下游通过
`BaseCache::CacheResponsePort::processSendRetry()` 发回 retry；因为
Layer 已经 IDLE，`recvRetry()` 会把它 `push_front` 到等待队列，然后
立刻调用 `retryWaiting()`，不需要等到下一个 release event。

---

## 10. 读代码时的几个易错点

1. **`waitingForLayer` 不是全局总线等待队列。**
   它是某个 Layer 的局部队列；不同目标端口的 Layer 各有各的队列，可以
   并行转发。

2. **`state == IDLE` 不等于 Layer 可用。**
   如果 `waitingForPeer != NULL`，`tryTiming()` 仍然会拒绝新请求，因为
   之前失败的那笔交易还占着这个 Layer。

3. **`failedTiming()` 的 `busy_time` 不是下游实际恢复时间。**
   它只是把 Layer 占用到下一个时钟沿，真正的等待由 `waitingForPeer`
   表示；下游 retry 到达后才解除。

4. **`retryWaiting()` 弹出队首前先 `pop_front`，然后才 `sendRetry`。**
   如果发送方在 `sendRetry` 中同步重发并且再次失败，`failedTiming()`
   会设置 `waitingForPeer`，但队首已经被弹出了；这正是后面
   `recvRetry()` 要用 `push_front(waitingForPeer)` 补回来的原因。

5. **响应层不处理 `recvReqRetry`。**
   `recvReqRetry()` 只转给 `reqLayers`；响应方向依赖目标 CPU-side 的
   queued port，XBar 响应转发不会失败。

6. **express snoop 绕过 Layer。**
   `CoherentXBar::recvTimingReq()` 中 `!is_express_snoop` 才调用
   `tryTiming()`；snoop 请求通过 `forwardTiming()` 无条件广播，不参与
   Layer 状态机。

7. **AMBA 的仲裁算法不固定，gem5 也不是 RR。**
   AXI 规范不规定 round-robin；gem5 Classic XBar 明确是 FIFO 等待队列
   + 下游失败优先，和 Ruby Garnet 的显式 RR `SwitchAllocator` 是两套
   不同层次的实现。

---

## 11. 复现命令与 LSP 查询

### 11.1 调试日志

```sh
build/ARM/gem5.opt \
  --debug-flags=BaseXBar,CoherentXBar,PacketQueue \
  --debug-file=/tmp/xbar_arb_o3.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello
```

统计文件：

```sh
build/ARM/gem5.opt -d /tmp/arb_o3_stats \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello
```

### 11.2 gdb

```sh
# tryTiming
gdb -q -batch \
  -ex "break 'gem5::BaseXBar::Layer<gem5::ResponsePort, gem5::RequestPort>::tryTiming(gem5::ResponsePort*)'" \
  -ex 'run configs/example/arm/starter_se.py --cpu minor --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 6' -ex 'p state' -ex 'p waitingForLayer.size()' \
  --args build/ARM/gem5.opt

# retryWaiting
gdb -q -batch \
  -ex "break 'gem5::BaseXBar::Layer<gem5::ResponsePort, gem5::RequestPort>::retryWaiting()'" \
  -ex 'run configs/example/arm/starter_se.py --cpu minor --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 8' -ex 'p state' -ex 'p waitingForLayer.size()' \
  --args build/ARM/gem5.opt

# failedTiming / recvRetry（O3 4 核更常见）
gdb -q -batch \
  -ex "break 'gem5::BaseXBar::Layer<gem5::ResponsePort, gem5::RequestPort>::failedTiming(gem5::ResponsePort*, unsigned long)'" \
  -ex 'run configs/example/arm/starter_se.py --cpu o3 --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 8' -ex 'info args' -ex 'p state' -ex 'p waitingForPeer' \
  --args build/ARM/gem5.opt

gdb -q -batch \
  -ex "break 'gem5::BaseXBar::Layer<gem5::ResponsePort, gem5::RequestPort>::recvRetry()'" \
  -ex 'run configs/example/arm/starter_se.py --cpu o3 --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 9' -ex 'p state' -ex 'p waitingForPeer' -ex 'p waitingForLayer.size()' \
  --args build/ARM/gem5.opt
```

### 11.3 clangd / LSP

```sh
lsp hover      --file src/mem/xbar.cc --line 186 --symbol tryTiming
lsp references --file src/mem/xbar.cc --line 186 --symbol tryTiming
lsp references --file src/mem/xbar.hh --line 211 --symbol waitingForLayer
lsp references --file src/mem/xbar.cc --line 229 --symbol failedTiming
```

---

## 12. 相关代码索引

| 文件 | 作用 |
| --- | --- |
| [`src/mem/xbar.hh`](../src/mem/xbar.hh) | `BaseXBar::Layer` 状态、等待队列、Layer 子类 |
| [`src/mem/xbar.cc`](../src/mem/xbar.cc) | `tryTiming` / `succeededTiming` / `failedTiming` / `releaseLayer` / `retryWaiting` / `recvRetry` / `calcPacketTiming` |
| [`src/mem/coherent_xbar.cc`](../src/mem/coherent_xbar.cc) | 请求、响应、snoop 响应的仲裁入口与转发 |
| [`src/mem/noncoherent_xbar.cc`](../src/mem/noncoherent_xbar.cc) | 无 snoop 版本 |
| [`src/mem/packet_queue.cc`](../src/mem/packet_queue.cc) | 发送方 `retry()`、`sendDeferredPacket()` |
| [`src/mem/qport.hh`](../src/mem/qport.hh) | queued port 如何把 `recvReqRetry` 接到队列 |
| [`src/mem/cache/base.cc`](../src/mem/cache/base.cc) | cache `tryTiming`、`blocked`、`processSendRetry`、`CacheReqPacketQueue` |
| [`src/mem/protocol/timing.cc`](../src/mem/protocol/timing.cc) | timing 协议 `sendReq` / `trySend` / retry 调用 |
| [`src/mem/ruby/network/garnet/SwitchAllocator.cc`](../src/mem/ruby/network/garnet/SwitchAllocator.cc) | Ruby/Garnet 的显式两级 RR 仲裁，和 Classic XBar 区分 |
