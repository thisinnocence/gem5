# gem5 主存控制器：从 AXI 风格请求到 DDR3 命令调度

源码基线：`a7c8753b3d`（当前 HEAD 只是在之后提交了笔记）。

构建配置：`build/ARM/gem5.opt`（gem5 25.1.0.1），ARM `starter_se.py`，
单通道 `DDR3_1600_8x8`，使用 `--cpu o3 --num-cores 4`。

本文证据来源：

- 源码静态阅读，结合 `clangd` / `lsp` 的 hover、definition、references；
- `build/ARM/gem5.opt` 运行 ARM 多核程序，打开
  `MemCtrl,DRAM,DRAMState` 调试日志；
- 用 `aarch64-linux-gnu-gcc -static` 编译小型读写测试程序，制造真实
  `WritebackDirty` 写回和读写切换；
- `gdb` 在 `processNextReqEvent`、`processRespondEvent`、
  `DRAMInterface::chooseNextFRFCFS`、`DRAMInterface::doBurstAccess`、
  `Rank::processRefreshEvent` 断点抓取的运行时调用栈和状态。

先给结论：

| 问题 | 结论 |
| --- | --- |
| 控制器管什么 | 请求排队、拆分/合并、QoS 优先级、读写切换、响应调度、retry |
| 介质接口管什么 | 地址解码成 rank/bank/row、bank 时序、FR-FCFS、刷新、功耗 |
| 写入什么时候完成 | 写入 `AbstractMemory` 的数据立即更新，控制器马上回写响应；DRAM 时序只延迟队列里的写 burst |
| 读什么时候完成 | 等 DRAM 返回 `readyTime`，再经过 `frontend + backend` 延迟返回 |
| 调度策略 | 默认 `frfcfs`，可选 `fcfs` |
| 读写切换 | 写队列高水位强制切写，写队列降到低水位或写够数再切回读 |
| 刷新 | 每个 rank 独立刷新状态机；`tREFI` 到期前 `tRP` 唤起；刷新期间该 rank 不可服务 |
| 总线协议 | 前端是 packet/retry 的存储请求；后端是 DDR3 的 ACT/PRE/RD/WR/REF 命令时序 |

---

## 1. 先看清职责边界：`MemCtrl` 和 `DRAMInterface`

`MemCtrl` 的类注释已经说明它是事件驱动、非逐周期调用的单通道控制器：

- [`src/mem/mem_ctrl.hh:246-340`](../src/mem/mem_ctrl.hh#L246-L340)

它不直接知道 DDR3 的 `tRCD`、`tRP` 怎么算，而是通过 `MemInterface* dram`
调用介质接口：

- [`src/mem/mem_ctrl.hh:501-560`](../src/mem/mem_ctrl.hh#L501-L560) 保存
  `dram`、队列、阈值、`nextBurstAt`、`nextReqTime` 等；
- [`src/mem/dram_interface.hh:497-560`](../src/mem/dram_interface.hh#L497-L560)
  保存 DDR 专用时序参数；
- [`src/mem/mem_interface.hh:77-109`](../src/mem/mem_interface.hh#L77-L109)
  定义每个 bank 的状态。

可以这样分工：

```text
XBar / cache / CPU
        |
        |  packet: ReadCleanReq / ReadSharedReq / WritebackDirty ...
        v
+------------------- MemCtrl ----------------+
| recvTimingReq                               |
|   -> 拆 burst / QoS / 查队列满               |
|   -> readQueue / writeQueue / isInWriteQueue|
|   -> nextReqEvent / respondEvent            |
|   -> 读写方向切换、阈值、retry               |
+--------------------+------------------------+
                     | MemInterface*
                     v
+-------------- DRAMInterface ----------------+
| decodePacket: rank / bank / row             |
| Bank: openRow, rd/wr/pre/actAllowedAt       |
| chooseNextFRFCFS / minBankPrep              |
| doBurstAccess: PRE / ACT / RD / WR          |
| 刷新状态机、功耗状态机、DRAMPower            |
+---------------------------------------------+
```

`MemPacket` 是控制器和介质接口之间的最小单位：

- [`src/mem/mem_ctrl.hh:94-180`](../src/mem/mem_ctrl.hh#L94-L180)

关键字段：

| 字段 | 含义 |
| --- | --- |
| `entryTime` | 进入控制器队列的时间，算排队延迟 |
| `readyTime` | 该 burst 从 DRAM 完成的时间 |
| `pkt` | 原始的 `PacketPtr`，一个系统包可能拆成多个 `MemPacket` |
| `read` / `dram` | 读/写，以及是否真的访问 DRAM（NVM 时 `dram=false`） |
| `rank`、`bank`、`row`、`bankId` | 地址解码结果 |
| `addr`、`size` | 本 burst 的地址和大小（不超过一个 burst） |
| `burstHelper` | 系统包拆分后，统计有多少个 burst 已经完成 |
| `qosValue` | QoS 优先级，用于选择 `readQueue`/`writeQueue` 的第几维 |

---

## 2. 一个请求从进入控制器到返回

```mermaid
flowchart TD
    A[Packet 从 XBar 进入 MemCtrl::recvTimingReq] --> B{isWrite?}
    B -->|Read| C[readQueueFull?]
    C -->|满| C1[retryRdReq=true<br/>返回 false]
    C -->|可以收| D[addToReadQueue]
    D --> D1{每个 burst 是否都被<br/>writeQueue 覆盖?}
    D1 -->|全部覆盖| D2[accessAndRespond<br/>frontendLatency 后返回]
    D1 -->|否则| E["decodePacket 成 MemPacket<br/>push 到 readQueue[qos]"]
    E --> F[调度 nextReqEvent]
    F --> G[processNextReqEvent]
    G --> H[按方向选 readQueue/writeQueue<br/>chooseNext / FR-FCFS]
    H --> I[DRAMInterface::doBurstAccess]
    I --> J[readyTime 放入 respQueue]
    J --> K[respondEvent 到期]
    K --> L[processRespondEvent<br/>accessAndRespond frontend+backend]

    B -->|Write| M[writeQueueFull?]
    M -->|满| M1[retryWrReq=true<br/>返回 false]
    M -->|可以收| N[addToWriteQueue]
    N --> N1{同一 burst 地址<br/>已在 writeQueue?}
    N1 -->|是| N2[合并，不新增MemPacket]
    N1 -->|否| N3["decodePacket<br/>push 到 writeQueue[qos]"]
    N2 --> O[accessAndRespond<br/>数据写入 AbstractMemory<br/>frontendLatency 后返回]
    N2 --> F
    N3 --> O
    N3 --> F
```

这个图里有三个容易忽略但很重要的点：

1. **写请求立即完成**：写数据在 `addToWriteQueue` 里就通过
   `mem_intr->access(pkt)` 写进 `AbstractMemory` 的后备存储，控制器只把
   写 burst 的时序留在 `writeQueue`。
2. **读可能被写队列“截胡”**：`addToReadQueue` 先查 `writeQueue`，如果
   所有 burst 都被排队中的写覆盖，就直接 `accessAndRespond()`，不访问
   DRAM。
3. **读写走同一个 `nextReqEvent`**：控制器用 `busState` /
   `busStateNext` 在同一条内存通道上切换读和写。

---

## 3. 核心数据结构

### 3.1 控制器里的队列

- [`src/mem/mem_ctrl.hh:468-499`](../src/mem/mem_ctrl.hh#L468-L499)

```cpp
std::vector<MemPacketQueue> readQueue;   // 每个 QoS 优先级一个 queue
std::vector<MemPacketQueue> writeQueue;
std::unordered_set<Addr> isInWriteQueue; // 已排队写 burst 的地址集合
std::deque<MemPacket*> respQueue;        // 读完成等待发送的队列
std::unordered_multiset<Tick> burstTicks;// 每个 command window 已发命令数
```

- `readQueue` / `writeQueue` 是 `std::vector<std::deque<MemPacket*>>`，
  数组下标就是 QoS priority；默认 `qos_priorities=1`，即只有一个普通队列。
- `isInWriteQueue` 保证同一个 burst 地址最多只有一个写 `MemPacket`，用来
  做写合并，也让读请求能快速判断是否和写队列重叠。
- `respQueue` 里的 `MemPacket` 已经发出 DRAM RD 命令，等待 `readyTime`；
  算读队列容量时 `readQueueSize + respQueue.size()` 都算占用。
- `burstTicks` 是命令总线带宽检查用的“时间窗口计数”。

### 3.2 尺寸和阈值

构造时从参数和 `dram` 初始化：

- [`src/mem/mem_ctrl.cc:60-96`](../src/mem/mem_ctrl.cc#L60-L96)

| 变量 | ARM 运行配置里的值 | 含义 |
| --- | ---: | --- |
| `readBufferSize` | 32 | 读队列 + 响应队列上限 |
| `writeBufferSize` | 64 | 写队列上限 |
| `writeHighThreshold` | 54 | 64 × 85%：写队列超过它强制切写 |
| `writeLowThreshold` | 32 | 64 × 50%：写队列低于它可切回读 |
| `minReadsPerSwitch` | 16 | 强制切写前至少读的 burst 数 |
| `minWritesPerSwitch` | 16 | 切回读前至少写的 burst 数 |
| `frontendLatency` | 10 ns | 写/写队列命中读的前端延迟 |
| `backendLatency` | 10 ns | DRAM 读完成后的后端 + PHY 延迟 |
| `commandWindow` | 10 ns | 命令总线带宽统计窗口 |

### 3.3 DRAM 的 bank 状态

- [`src/mem/mem_interface.hh:77-109`](../src/mem/mem_interface.hh#L77-L109)

```cpp
class Bank {
  public:
    static const uint32_t NO_ROW = -1;

    uint32_t openRow;
    uint8_t bank;
    uint8_t bankgr;

    Tick rdAllowedAt;
    Tick wrAllowedAt;
    Tick preAllowedAt;
    Tick actAllowedAt;

    uint32_t rowAccesses;
    uint32_t bytesAccessed;
};
```

这是 DDR 时序模型的核心：

- `openRow`：当前打开的是哪一行；`NO_ROW` 表示 bank 关闭；
- `rdAllowedAt` / `wrAllowedAt`：最早能发 RD / WR 的时间（由 tRCD、
  tCCD、读写切换、rank-to-rank 等约束更新）；
- `preAllowedAt`：最早能 PRECHARGE 的时间（tRAS、tRTP、tWR 等）；
- `actAllowedAt`：最早能 ACTIVATE 的时间（tRP、tRRD、tXAW 等）；
- `rowAccesses` / `bytesAccessed`：用于 page policy 和统计。

每个 `Rank` 还维护：

- `refreshState` / `pwrState`：刷新/功耗状态机；
- `readEntries` / `writeEntries` / `outstandingEvents`：本 rank 还有多少
  读、写、未完成命令；
- `actTicks`：tXAW 窗口内的激活时间记录。

---

## 4. 请求入口：`recvTimingReq`

### 4.1 拆分 burst、QoS、队列满检查

- [`src/mem/mem_ctrl.cc:406-485`](../src/mem/mem_ctrl.cc#L406-L485)

```cpp
uint32_t burst_size = dram->bytesPerBurst();
unsigned offset = pkt->getAddr() & (burst_size - 1);
unsigned int pkt_count = divCeil(offset + size, burst_size);

qosSchedule({ &readQueue, &writeQueue }, burst_size, pkt);

if (pkt->isWrite()) {
    if (writeQueueFull(pkt_count)) { ... return false; }
    addToWriteQueue(pkt, pkt_count, dram);
    ...
} else {
    if (readQueueFull(pkt_count)) { ... return false; }
    if (!addToReadQueue(pkt, pkt_count, dram)) { ... }
}
```

`burst_size` 对 DDR3 `8x8` 是：

```text
devices_per_rank(8) × burst_length(8 beats) × device_bus_width(8 bit) / 8
= 64 bytes
```

所以一个 64B cache line 的请求通常正好是一个 `MemPacket`；如果请求跨越
burst 边界，或者大小超过 64B，就拆成多个 `MemPacket`。

队列满时不是阻塞等待，而是：

- 记 `retryRdReq = true` / `retryWrReq = true`；
- 返回 `false`，让发送方（XBar 的 Layer）之后等待 `sendRetryReq()`；
- 统计 `numRdRetry` / `numWrRetry`。

### 4.2 `addToReadQueue`：先查写队列

- [`src/mem/mem_ctrl.cc:188-301`](../src/mem/mem_ctrl.cc#L188-L301)

每拆出一个 burst，先看它是否被 `writeQueue` 里的写请求覆盖：

```cpp
if (isInWriteQueue.find(burst_addr) != isInWriteQueue.end()) {
    for (const auto& vec : writeQueue) {
        for (const auto& p : vec) {
            if (p->addr <= addr &&
                (addr + size) <= (p->addr + p->size)) {
                foundInWrQ = true;
                ...
            }
        }
    }
}
```

- 如果**所有** burst 都能由写队列满足，直接 `accessAndRespond()`，
  延迟是 `frontendLatency`，并返回 `true`；
- 否则为未命中的 burst 建 `MemPacket`，调用
  `mem_intr->decodePacket(...)` 解出 rank/bank/row，再
  `setupRank(rank, true)` 增加该 rank 的读计数，最后进入对应 QoS 队列：

```cpp
readQueue[mem_pkt->qosValue()].push_back(mem_pkt);
```

如果系统包被拆成多个 burst，会创建一个 `BurstHelper`；所有 burst 的
`burstsServiced` 加完才回复原始 `pkt`。这部分在 `processRespondEvent`
里完成。

### 4.3 `addToWriteQueue`：合并 + 立即写数据

- [`src/mem/mem_ctrl.cc:303-379`](../src/mem/mem_ctrl.cc#L303-L379)

```cpp
bool merged = isInWriteQueue.find(burstAlign(addr, mem_intr)) !=
              isInWriteQueue.end();
if (!merged) {
    mem_pkt = mem_intr->decodePacket(..., false, ...);
    ...
    writeQueue[mem_pkt->qosValue()].push_back(mem_pkt);
    isInWriteQueue.insert(burstAlign(addr, mem_intr));
} else {
    stats.mergedWrBursts++;
}
...
accessAndRespond(pkt, frontendLatency, mem_intr);
```

合并的语义：

- 同一个 64B burst 已经在 `writeQueue` 中时，不再新增 `MemPacket`，也不
  再单独占一次 DRAM 写时序；
- 但**数据本身已经由 `accessAndRespond()` 写进 `AbstractMemory` 的后备
  存储**，所以后来读同一个地址时数据是最新的；
- 这正是为什么写请求可以先回复，控制器只负责“DRAM 什么时候能看到这笔
  写”的时序。

`AbstractMemory::access()` 读写数据的实现：

- [`src/mem/abstract_mem.cc:440-485`](../src/mem/abstract_mem.cc#L440-L485)
  - 读：`pkt->setData(host_addr)`，把后备存储的数据拷进 packet；
  - 写：`pkt->writeData(host_addr)`，把 packet 数据写进后备存储。

---

## 5. 核心后处理：`processNextReqEvent`

这个函数是控制器的“调度器主循环”：

- [`src/mem/mem_ctrl.cc:880-1149`](../src/mem/mem_ctrl.cc#L880-L1149)

### 5.1 先决定总线方向

```cpp
if (turnPolicy) {
    busStateNext = selectNextBusState();
}

bool switched_cmd_type = (mem_intr->busState != mem_intr->busStateNext);
if (switched_cmd_type) {
    if (mem_intr->busState == READ) {
        stats.rdPerTurnAround.sample(mem_intr->readsThisTime);
        mem_intr->readsThisTime = 0;
    } else {
        stats.wrPerTurnAround.sample(mem_intr->writesThisTime);
        mem_intr->writesThisTime = 0;
    }
}
mem_intr->busState = mem_intr->busStateNext;
```

默认运行配置里 `qos_turnaround_policy = Null`，所以方向切换由下面的高低
水位逻辑决定；如果配置了 QoS turnaround policy，则由它先覆盖
`busStateNext`。

切方向时 `chooseNext` 会多传一个 `extra_col_delay`：

```cpp
to_read = chooseNext(*queue,
    switched_cmd_type ? minWriteToReadDataGap() : 0, mem_intr);
```

其中：

- `minWriteToReadDataGap = min(tWTR, tCS)`；
- `minReadToWriteDataGap = min(tRTW, tCS)`。

这样 FR-FCFS 在选下一笔时会把“切换方向需要的额外延迟”计入
`min_col_at`，不会挑一个看起来无缝、实际还要等 turnaround 的包。

### 5.2 `memBusy`：所有 rank 都在刷新就停

- [`src/mem/mem_ctrl.cc:837-856`](../src/mem/mem_ctrl.cc#L837-L856)

```cpp
bool mem_busy = mem_intr->isBusy(read_queue_empty, all_writes_nvm);
if (mem_busy) {
    return;
}
```

DRAM 的 `isBusy` 检查所有 rank 是否都在 `REF_IDLE` 之外；如果所有 rank
都不可用，则控制器直接返回，不安排新的 `nextReqEvent`，等刷新完成事件
重新 `restartScheduler()`。

### 5.3 读模式：选读包、插响应队列、判断是否切写

读队列非空时：

```cpp
uint8_t prio = numPriorities();
for (auto queue = readQueue.rbegin();
     queue != readQueue.rend(); ++queue) {
    prio--;
    to_read = chooseNext((*queue),
        switched_cmd_type ? minWriteToReadDataGap() : 0, mem_intr);
    if (to_read != queue->end()) {
        read_found = true;
        break;
    }
}
```

注意遍历方式是 `rbegin()` 到 `rend()`：`qos_priorities` 越大下标越大，
高索引优先。默认只有一个优先级，相当于普通 FIFO。

找到读包后：

1. `doBurstAccess(mem_pkt, mem_intr)` 向 DRAM 发命令，得到 `readyTime`；
2. `readQueue[mem_pkt->qosValue()].erase(to_read)` 从原队列删除；
3. 把 `mem_pkt` 放入 `respQueue`，如果它是第一个，调度
   `respondEvent` 到 `readyTime`；
4. 检查是否切写：

```cpp
if ((mem_intr->writeQueueSize > writeHighThreshold) &&
    (mem_intr->readsThisTime >= minReadsPerSwitch ||
     mem_intr->readQueueSize == 0) &&
    !(nvmWriteBlock(mem_intr))) {
    switch_to_writes = true;
}
```

读队列为空时：

- 如果写队列非空，且 `writeQueueSize > writeLowThreshold` 或正在 drain，
  切写；
- 否则直接返回，不安排下一次事件（真的没活干）。

### 5.4 写模式：发写命令、判断是否切回读

写模式和读模式对称：

- 按 `writeQueue` 的高优先级到低优先级遍历，调用 `chooseNext`；
- `doBurstAccess` 发出写 burst；
- 从 `isInWriteQueue` 删除地址；
- 从 `writeQueue` 删除 `MemPacket` 并 `delete mem_pkt`（写没有响应队列）；
- 统计 `writeQueueSize--`、`requestorWriteBytes` 等。

切回读的条件：

```cpp
bool below_threshold =
    mem_intr->writeQueueSize + minWritesPerSwitch < writeLowThreshold;

if (mem_intr->writeQueueSize == 0 ||
    (below_threshold && drainState() != DrainState::Draining) ||
    (mem_intr->readQueueSize && mem_intr->writesThisTime >= minWritesPerSwitch) ||
    (mem_intr->readQueueSize && (nvmWriteBlock(mem_intr)))) {
    mem_intr->busStateNext = MemCtrl::READ;
}
```

这就是为什么写队列有 **high/low 双阈值 + min burst 数**：

- 避免读写频繁切换导致 DRAM 总线 turnaround 损失；
- 又能在写队列积压时强制把写排空。

### 5.5 下一次事件什么时候醒

- [`src/mem/mem_ctrl.cc:795-835`](../src/mem/mem_ctrl.cc#L795-L835)

`doBurstAccess` 调用介质接口后，设置：

```cpp
mem_intr->nextReqTime =
    mem_intr->nextBurstAt - mem_intr->commandOffset();
```

`nextBurstAt` 是下一次数据 burst 最早开始时间；减去
`commandOffset()`（DRAM 为 `tRP + max(tRCD_RD, tRCD_WR)`）是为了提前
`tRP + tRCD` 醒来，给 PRE/ACT 留出准备时间。

最后：

```cpp
if (!next_req_event.scheduled())
    schedule(next_req_event, std::max(mem_intr->nextReqTime, curTick()));

if (retry_wr_req && mem_intr->writeQueueSize < writeBufferSize) {
    retry_wr_req = false;
    port.sendRetryReq();
}
```

---

## 6. DRAMInterface：地址、时序和 FR-FCFS

### 6.1 地址解码

- [`src/mem/dram_interface.cc:834-918`](../src/mem/dram_interface.cc#L834-L918)

`decodePacket` 先通过 `getCtrlAddr()` 把全局物理地址转成控制器内从 0
开始的地址，再除以 `burstSize` 得到 burst 编号，然后按
`addrMapping` 拆出 bank / rank / row：

```cpp
Addr addr = getCtrlAddr(pkt_addr);
addr = addr / burstSize;

if (addrMapping == RoRaBaChCo || addrMapping == RoRaBaCoCh) {
    addr = addr / burstsPerRowBuffer;

    bank = addr % banksPerRank;
    addr = addr / banksPerRank;

    rank = addr % ranksPerChannel;
    addr = addr / ranksPerChannel;

    row = addr % rowsPerBank;
}
```

ARM 运行配置是 `addr_mapping=RoRaBaCoCh`，`2 ranks × 8 banks`，
`rowBufferSize=8KiB`，`1 burst=64B`，所以每个 row buffer 有
`8192 / 64 = 128` 个 bursts。日志中可以直接看到：

```text
system.mem_ctrls.dram: Address: 0x140 Rank 0 Bank 0 Row 0
system.mem_ctrls.dram: Address: 0x79140 Rank 1 Bank 4 Row 3
system.mem_ctrls.dram: Address: 0xf2140 Rank 1 Bank 1 Row 7
```

### 6.2 `chooseNext` / `chooseNextFRFCFS`

`MemCtrl::chooseNext`：

- [`src/mem/mem_ctrl.cc:556-619`](../src/mem/mem_ctrl.cc#L556-L619)

- 队列只有 1 个包：只要 `packetReady()` 且 pseudo-channel 匹配就选它；
- `fcfs`：从队头开始找第一个目标 rank 可用的包；
- `frfcfs`：调用介质接口的 `chooseNextFRFCFS()`。

DRAM 的 FR-FCFS 选择逻辑：

- [`src/mem/dram_interface.cc:59-172`](../src/mem/dram_interface.cc#L59-L172)

它的优先级从高到低：

1. **无缝 row hit**：`openRow == pkt->row` 且 `col_allowed_at <= min_col_at`，
   直接选它并 `break`；
2. **已准备好但不是无缝的 row hit**：记住为 `prepped_pkt`，继续看后面有没有
   更无缝的；
3. **row miss**：调用 `minBankPrep()` 计算哪些 bank 能最早完成
   PRE/ACT，优先选可以“藏在后台”准备的 bank；
4. 没有可发的包则返回 `queue.end()`。

`minBankPrep`：

- [`src/mem/dram_interface.cc:1027-1116`](../src/mem/dram_interface.cc#L1027-L1116)

它遍历所有 bank，估算：

```cpp
Tick act_at = openRow == NO_ROW
    ? max(actAllowedAt, curTick())
    : max(preAllowedAt, curTick()) + tRP;
```

再算列命令最早时间 `act_at + tRCD`，与 `min_col_at` 比较：

- 能无缝接在上一笔 burst 后面的 bank 优先；
- 否则选最早能 ACT 的 bank；
- 如果 ACT 能藏在当前 burst 的 `tRCD` 时间窗里，`hidden_bank_prep=true`，
  优先选它，避免数据总线出现 bubble。

### 6.3 `doBurstAccess`：真正发 PRE/ACT/RD/WR

- [`src/mem/dram_interface.cc:346-617`](../src/mem/dram_interface.cc#L346-L617)

流程：

```cpp
Bank& bank_ref = rank_ref.banks[mem_pkt->bank];
bool row_hit = true;

if (bank_ref.openRow == mem_pkt->row) {
    // row hit
} else {
    row_hit = false;
    if (bank_ref.openRow != Bank::NO_ROW) {
        prechargeBank(...);
    }
    Tick act_tick = max(bank_ref.actAllowedAt, curTick());
    activateBank(rank_ref, bank_ref, act_tick, mem_pkt->row);
}

const Tick col_allowed_at =
    mem_pkt->isRead() ? bank_ref.rdAllowedAt : bank_ref.wrAllowedAt;

Tick cmd_at = max({col_allowed_at, next_burst_at, curTick()});
...
if (mem_pkt->isRead())
    mem_pkt->readyTime = cmd_at + tRL + tBURST;
else
    mem_pkt->readyTime = cmd_at + tWL + tBURST;
```

然后更新所有 bank 的 `rdAllowedAt` / `wrAllowedAt`：

- 同 rank、同 bank group：用 `tCCD_L` / `tCCD_L_WR` / `wrToRdDlySameBG` 等；
- 同 rank、不同 bank group：用 `burst_gap` / `writeToReadDelay()` /
  `readToWriteDelay()`；
- 不同 rank：用 `rankToRankDelay()`（`tBURST + tCS`）。

最后更新 `preAllowedAt`：

```cpp
bank_ref.preAllowedAt = max(
    bank_ref.preAllowedAt,
    mem_pkt->isRead() ? cmd_at + tRTP : mem_pkt->readyTime + tWR);
```

并处理 page policy：

```cpp
bool auto_precharge = pageMgmt == enums::close ||
    bank_ref.rowAccesses == maxAccessesPerRow;
```

`open_adaptive` / `close_adaptive` 还会扫描队列：

- `open_adaptive`：如果队列里还有同一个 bank 同一行的 hit，就保持打开；
  否则如果有同 bank 不同行的冲突，就 auto-precharge；
- `close_adaptive`：如果队列里没有 same-row hit，就 auto-precharge；
- `close`：每次都 auto-precharge；
- `open`：不主动关闭，除非达到 `maxAccessesPerRow`。

### 6.4 `activateBank` / `prechargeBank`

- [`src/mem/dram_interface.cc:174-282`](../src/mem/dram_interface.cc#L174-L282)
- [`src/mem/dram_interface.cc:283-345`](../src/mem/dram_interface.cc#L283-L345)

`activateBank` 关键约束：

| 约束 | 代码里的效果 |
| --- | --- |
| tRAS | `bank.preAllowedAt = act_at + tRAS` |
| tRCD | `rdAllowedAt = max(act_at + tRCD_RD, ...)`, `wrAllowedAt = max(act_at + tRCD_WR, ...)` |
| tRRD / tRRD_L | 同 rank 所有 bank 的 `actAllowedAt` 推后 |
| tXAW | 用 `rank.actTicks` 记录窗口内激活，最多 `activation_limit` 次，超出推到窗口后 |
| 命令带宽 | 调用 `ctrl->verifySingleCmd()` 或 `verifyMultiCmd()` |

`prechargeBank` 关键约束：

| 约束 | 代码里的效果 |
| --- | --- |
| tRP | `actAllowedAt = max(actAllowedAt, pre_at + tRP)` |
| tPPD | 同 rank 所有 bank 的 `preAllowedAt` 至少 `pre_at + tPPD` |
| 命令带宽 | 显式 PRE 需要 `verifySingleCmd()` |
| 统计数据 | `stats.bytesPerActivate.sample(bank.bytesAccessed)`，关闭页面时记录 |

### 6.5 命令总线带宽

- [`src/mem/mem_ctrl.cc:661-767`](../src/mem/mem_ctrl.cc#L661-L767)

`MemInterface::setCtrl` 里计算：

```cpp
maxCommandsPerWindow = command_window / tCK;
```

ARM 配置中：

```text
command_window = 10 ns = 10000 ticks
tCK = 1.25 ns = 1250 ticks
maxCommandsPerWindow = 8
```

`verifySingleCmd` 把命令按 `commandWindow` 对齐到 burst 窗口，并检查该窗口
是否已经发了 8 条命令；如果满了，就顺延到下一个 window。`verifyMultiCmd`
用于两周期命令（例如 two-cycle ACT 或 clock sync 时的多命令），保证两条
命令都在窗口预算内且间隔不超过约束。

日志里出现的：

```text
system.mem_ctrls: Removing burstTick for 100000
```

就是 `pruneBurstTick()` 在清掉已经过期的命令窗口记录。

---

## 7. 响应路径：`processRespondEvent`

- [`src/mem/mem_ctrl.cc:487-554`](../src/mem/mem_ctrl.cc#L487-L554)

```cpp
MemPacket* mem_pkt = queue.front();
mem_intr->respondEvent(mem_pkt->rank);

if (mem_pkt->burstHelper) {
    mem_pkt->burstHelper->burstsServiced++;
    if (burstsServiced == burstCount) {
        accessAndRespond(mem_pkt->pkt,
                         frontendLatency + backendLatency, mem_intr);
        delete mem_pkt->burstHelper;
    }
} else {
    accessAndRespond(mem_pkt->pkt,
                     frontendLatency + backendLatency, mem_intr);
}

queue.pop_front();
...
```

`DRAMInterface::respondEvent(rank)` 会：

- 减少 `rank->readEntries`；
- 减少 `rank->outstandingEvents`；
- 如果 rank 队列空、没有 outstanding 命令且开启 powerdown，就调度进入
  低功耗状态。

`accessAndRespond`：

- [`src/mem/mem_ctrl.cc:621-659`](../src/mem/mem_ctrl.cc#L621-L659)

```cpp
mem_intr->access(pkt);

if (needsResponse) {
    Tick response_time = curTick() + static_latency +
                         pkt->headerDelay + pkt->payloadDelay;
    pkt->headerDelay = pkt->payloadDelay = 0;
    port.schedTimingResp(pkt, response_time);
} else {
    pendingDelete.reset(pkt);
}
```

因此：

- 读路径 = `entryTime -> readyTime`（DRAM 排队 + 命令 + tCL + tBURST）
  `+ frontendLatency + backendLatency`；
- 写路径 = 进入 `writeQueue` 时 `access()` 写数据 + `frontendLatency`
  后回复，真正 DRAM 写稍后由 `nextReqEvent` 调度；
- `respQueue` 按 `readyTime` 顺序处理，下一笔响应事件调度在队首
  `readyTime`。

当响应释放了一个读队列名额：

```cpp
if (retry_rd_req) {
    retry_rd_req = false;
    port.sendRetryReq();
}
```

通知上游 XBar/Layer 可以重新发之前被拒绝的读请求。

---

## 8. 刷新和功耗状态机

### 8.1 刷新状态

刷新状态定义：

- [`src/mem/dram_interface.hh:135-210`](../src/mem/dram_interface.hh#L135-L210)
  - `REF_IDLE`
  - `REF_DRAIN`
  - `REF_PD_EXIT`
  - `REF_SREF_EXIT`
  - `REF_PRE`
  - `REF_START`
  - `REF_RUN`

`processRefreshEvent`：

- [`src/mem/dram_interface.cc:1286-1489`](../src/mem/dram_interface.cc#L1286-L1489)

流程：

```text
REF_IDLE
  -> refresh due -> REF_DRAIN
REF_DRAIN
  -> 等 activeRank 上的请求事件结束
  -> REF_PD_EXIT
REF_PD_EXIT
  -> 若在低功耗，先 wake up
  -> REF_PRE
REF_PRE
  -> 对所有打开的 bank 做 PREA（受 preAllowedAt 约束）
  -> 等所有 bank precharge 完成、power state 到 IDLE
  -> PWR_REF + REF_START
REF_START
  -> 发 REF 命令，refreshDueAt += tREFI
  -> 等 tRFC 后到 REF_RUN
REF_RUN
  -> 刷新完成，选择进低功耗或回 IDLE
  -> 下一次刷新回调 refreshDueAt - tRP
```

`DRAMInterface::startup` 安排第一次刷新在：

```cpp
r->startup(curTick() + tREFI - tRP);
```

也就是 **提前 `tRP` 唤起刷新**，给 precharge 留时间。

### 8.2 ARM 运行里的刷新打印

`DRAM` + `DRAMState` 日志（4 核 O3，DDR3-1600）：

```text
7786250: system.mem_ctrls.dram.rank1: Refresh due
7786250: system.mem_ctrls.dram.rank1: Precharging all
7786250: system.mem_ctrls.dram.rank0: Refresh due
7786250: system.mem_ctrls.dram.rank0: Refresh awaiting draining
...
8088500: system.mem_ctrls.dram.rank1: Refresh done at 8088500
         and next refresh at 15586250
8088500: system.mem_ctrls.dram.rank1: Was refreshing for 260000 ticks
...
8122250: system.mem_ctrls.dram.rank0: Refresh done at 8122250
         and next refresh at 15586250
8122250: system.mem_ctrls.dram.rank0: Was refreshing for 260000 ticks
```

对应参数：

- `tREFI = 7.8us = 7,800,000 ticks`；
- `tRP = 13.75ns = 13,750 ticks`；
- 第一次 `Refresh due` 在 `7,800,000 - 13,750 = 7,786,250` ticks；
- `tRFC = 260ns = 260,000 ticks`，日志精确显示 `Was refreshing for 260000 ticks`；
- 下一次刷新在 `7,786,250 + 7,800,000 = 15,586,250` ticks。

两个 rank 的刷新是独立调度的：rank1 先开始，rank0 如果还有正在处理的请求，
会打印 `Refresh awaiting draining`，等请求完成再刷新。如果所有 rank 都在
刷新，`MemCtrl::memBusy()` 返回 true，控制器暂停发新命令；刷新完成后
`processPowerEvent` 会调用 `restartScheduler()` 唤醒控制器。

### 8.3 功耗状态（默认关闭）

`DRAMInterface` 还定义了 6 个功率状态：

- `PWR_IDLE`、`PWR_REF`、`PWR_SREF`、`PWR_PRE_PDN`、`PWR_ACT`、
  `PWR_ACT_PDN`

但默认 `enable_dram_powerdown = false`。所以 ARM 默认配置下：

- 主要只看到 `PWR_ACT`（日志里的 state 4）和刷新/空闲切换；
- 不会主动进入 `PRE_PDN` / `ACT_PDN` / `SREF`；
- 打开 `--param 'system.mem_ctrls.dram.enable_dram_powerdown=True'` 后，
  `respondEvent`、`prechargeEvent`、刷新结束等路径才会调度进入低功耗，
  并受 `tXP`、`tXS` 唤醒延迟约束。

---

## 9. QoS 与 NVM/Hetero 边界

### 9.1 QoS（默认只有 1 个优先级）

QoS 基类：

- [`src/mem/qos/mem_ctrl.hh:79-142`](../src/mem/qos/mem_ctrl.hh#L79-L142)
- [`src/mem/qos/QoSMemCtrl.py:55-92`](../src/mem/qos/QoSMemCtrl.py#L55-L92)

默认 `qos_priorities = 1`，`qos_policy = Null`，`qos_turnaround_policy = Null`。
`qosSchedule()` 在没有 policy 时直接返回 `pkt->qosValue()`：

- [`src/mem/qos/mem_ctrl.hh:493-539`](../src/mem/qos/mem_ctrl.hh#L493-L539)

有 QoS 配置时：

- `qos_priorities` 决定 `readQueue` / `writeQueue` 有几档；
- `qosSchedule()` 调用 policy 给每个新包打优先级，并更新 `serviceTick`；
- `processNextReqEvent` 从 `readQueue.rbegin()` 开始遍历，最高优先级索引
  先服务；
- `qos_turnaround_policy` 可以选择 `READ`/`WRITE` 方向，例如
  `TurnaroundPolicyIdeal` 从最高优先级队列开始找非空队列；
- `qos_priority_escalation` 可以把某 requestor 已排队的包提升/降低到目标
  优先级。

### 9.2 NVM 和 HeteroMemCtrl

`MemCtrl` 只通过 `MemInterface*` 访问介质，所以也能接 `NVMInterface`：

- `NVMInterface::decodePacket` 建出来的 `MemPacket` 的 `dram=false`；
- `MemCtrl::nonDetermReads()` 调 `readsWaitingToIssue()` / `chooseRead()`；
- `nvmWriteBlock()` 检查 `writeRespQueueFull()`；
- `HeteroMemCtrl` 覆写 `chooseNextFRFCFS()` 和 `doBurstAccess()`，在同一个
  通道上同时比较 DRAM 和 NVM 的候选，并互相调用 `addRankToRankDelay()`：

  - [`src/mem/hetero_mem_ctrl.cc:249-303`](../src/mem/hetero_mem_ctrl.cc#L249-L303)

本文的运行和大部分分析针对 `MemCtrl + DRAMInterface`；上面这些是边界。

---

## 10. 和 DDR3 / AMBA 的对照

### 10.1 前端接口：像 AXI 的“存储事务”

内存控制器前面的 `SystemXBar` 把 CPU/cache 的请求变成 packet 发给
`MemCtrl`。从控制器视角看，它看到的是：

- 读写命令：`ReadCleanReq`、`ReadSharedReq`、`WritebackDirty`、`WriteReq` 等；
- 一次请求可能对应 64B / 多条 cache line；
- 返回时通过 `port.schedTimingResp()` 发回响应，走 queued response port。

这和 AXI 的 AR/R、AW/W/B 通道在系统层面类似：请求带地址/大小，响应带
数据；但 gem5 在控制器内部不是按 AXI 的逐拍 `VALID/READY` 模拟，而是
packet + burst + event。

### 10.2 后端接口：DDR3 命令序列

| DDR3/DRAM 概念 | gem5 代码 | 说明 |
| --- | --- | --- |
| 地址映射 | `decodePacket` | 物理地址拆成 rank / bank / row |
| row buffer | `Bank::openRow` | 当前打开的 row；命中即 row hit |
| ACT | `activateBank` | 打开 row，受 tRCD、tRRD、tXAW 等约束 |
| PRE | `prechargeBank` | 关闭 row，受 tRAS、tRP、tPPD 等约束 |
| RD / WR | `doBurstAccess` | 列读写；readyTime = cmd + tCL/tCWL + tBURST |
| REF | `Rank::processRefreshEvent` | 每 `tREFI` 刷新一次，持续 `tRFC` |
| 命令总线 | `verifySingleCmd` / `verifyMultiCmd` | 每 `commandWindow` 最多 8 条命令 |
| 数据总线 | `tBURST` | DDR3 BL8 在 x64 上 64B/5ns |
| page policy | `page_policy` / `auto_precharge` | `open_adaptive` 默认，按队列 hit/conflict 决定 |
| bank 状态 | `rdAllowedAt`、`wrAllowedAt`、`preAllowedAt`、`actAllowedAt` | 用时间戳而不是逐周期状态机 |

`DDR3-1600_8x8` 参数：

- [`src/mem/DRAMInterface.py:287-358`](../src/mem/DRAMInterface.py#L287-L358)

| 参数 | 值 |
| --- | ---: |
| `tCK` | 1.25 ns |
| `tBURST` | 5 ns |
| `tRCD` / `tCL` / `tRP` | 13.75 ns |
| `tRAS` | 35 ns |
| `tRRD` | 6 ns |
| `tXAW` / `activation_limit` | 30 ns / 4 |
| `tRFC` | 260 ns |
| `tREFI` | 7.8 us |
| `tWR` | 15 ns |
| `tWTR` / `tRTP` | 7.5 ns |
| `tRTW` / `tCS` | 2.5 ns |
| 组织 | 2 ranks × 8 banks × 8 devices × 8-bit，BL8，64B burst |

带宽对照：64-bit × 1.6 GT/s = 12.8 GB/s = `12800 MiB/s`，对应
`dram.peakBW = 12800`。

### 10.3 为什么是 FR-FCFS 而不是简单 FCFS

简单 FCFS 只按进入队列顺序发请求；DRAM 的 row buffer 让连续访问同一
row 的请求非常便宜（row hit 只需 RD/WR），跨 row 需要 PRE + ACT + tRCD。

FR-FCFS 等价于：

```text
优先找能无缝发的 row hit
  -> 其次找已准备好、但需要等列时机的 row hit
  -> 再找能最早做 PRE/ACT 的 row miss
```

这就是 `chooseNextFRFCFS` + `minBankPrep` 在做的事。它是“先看 row hit，
再用 FCFS/最早可发做 tie-break”的调度，不是纯 FCFS。

---

## 11. ARM 运行证据

### 11.1 配置

`m5out/config.ini` 中本次 ARM `starter_se.py` 的实际参数：

```text
system.mem_ctrls:
  type=MemCtrl
  mem_sched_policy=frfcfs
  min_reads_per_switch=16
  min_writes_per_switch=16
  static_frontend_latency=10000     # 10 ns
  static_backend_latency=10000      # 10 ns
  command_window=10000              # 10 ns
  write_high_thresh_perc=85
  write_low_thresh_perc=50
  qos_priorities=1
  qos_policy=Null
  qos_turnaround_policy=Null
  port=system.membus.mem_side_ports[0]

system.mem_ctrls.dram:
  type=DRAMInterface
  read_buffer_size=32
  write_buffer_size=64
  addr_mapping=RoRaBaCoCh
  page_policy=open_adaptive
  max_accesses_per_row=16
  device_size=512MiB
  device_bus_width=8
  burst_length=8
  device_rowbuffer_size=1KiB
  devices_per_rank=8
  ranks_per_channel=2
  banks_per_rank=8
  tCK=1250
  tBURST=5000
  tRCD=13750
  tCL=13750
  tRP=13750
  tRAS=35000
  tRRD=6000
  tXAW=30000
  activation_limit=4
  tRFC=260000
  tREFI=7800000
  enable_dram_powerdown=false
```

### 11.2 程序 1：4 核 hello 只读路径

命令：

```sh
build/ARM/gem5.opt \
  --debug-flags=MemCtrl,DRAM \
  --debug-file=/tmp/memctrl_arb.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello
```

第一次读请求的完整时序：

```text
3500: recvTimingReq: request ReadCleanReq addr 0x140 size 64
3500: dram: Address: 0x140 Rank 0 Bank 0 Row 0
3500: Adding to read queue
3500: Request scheduled immediately
3500: dram: Timing access to addr 0x140, rank/bank/row 0 0 0
3500: dram: Activate at tick 3500
3500: dram: Activate bank 0, rank 0 at tick 3500, now got 1 active
3500: dram: Schedule RD/WR burst at tick 27500
3500: Access to 0x140, ready at 46250 next burst at 32500.
3500: Command for 0x140, issued at 27500.
46250: processRespondEvent(): Some req has reached its readyTime
46250: dram: number of read entries for rank 0 is 1
46250: Responding to Address 0x140..
```

为什么是这些数字？

- `MemCtrl::startup()` 把 `dram->nextBurstAt` 初始化为
  `curTick + commandOffset()`；
- DRAM `commandOffset() = tRP + max(tRCD_RD, tRCD_WR) = 13.75ns + 13.75ns
  = 27.5ns = 27500 ticks`；
- 因此第一次命令被推到 tick `27500`；
- `tCL = 13.75ns = 13750 ticks`，`tBURST = 5ns = 5000 ticks`；
- `readyTime = 27500 + 13750 + 5000 = 46250 ticks`。

第二个读请求（rank1）可以看到 rank-to-rank 约束：

```text
5000: recvTimingReq: request ReadCleanReq addr 0x79140 size 64
5000: dram: Address: 0x79140 Rank 1 Bank 4 Row 3
5000: dram: Activate at tick 5000
5000: dram: Activate bank 4, rank 1 at tick 5000, now got 1 active
5000: dram: Schedule RD/WR burst at tick 35000
5000: Access to 0x79140, ready at 53750 next burst at 40000.
```

第一次 rank0 的 burst 在 `27500` 发出，rank-to-rank 延迟
`tBURST + tCS = 5000 + 2500 = 7500`，所以 rank1 最早在
`27500 + 7500 = 35000` 发 burst；ready 在
`35000 + 13750 + 5000 = 53750`。

这次运行统计（`m5out/stats.txt`，与日志同一次配置）：

| 指标 | 值 |
| --- | ---: |
| `simTicks` | 20,397,750 |
| `mem_ctrls.readReqs` | 1730 |
| `mem_ctrls.writeReqs` | 0 |
| `dram.readBursts` | 1730 |
| `dram.readRowHits` | 1215 |
| `dram.readRowHitRate` | 70.23% |
| `dram.pageHitRate` | 70.23% |
| `dram.avgQLat` | 23,779.78 ticks |
| `dram.avgBusLat` | 5,000.00 ticks（正好一个 `tBURST`） |
| `dram.avgMemAccLat` | 42,529.78 ticks |
| `dram.busUtil` | 42.41% |
| `dram.avgRdBW` | 5428.05 MiB/s |
| `mem_ctrls.avgRdQLen` | 4.77 |
| `mem_ctrls.numRdRetry` | 0 |

`hello` 基本只有取指/读数据，所以写请求为 0；为了观察写路径，使用下面的
AArch64 小程序。

### 11.3 程序 2：AArch64 读写程序，制造写回和读写切换

临时程序 `/tmp/arm_memtest.c`（用
`aarch64-linux-gnu-gcc -O2 -static -o /tmp/arm_memtest` 编译）：

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

#define TOTAL_WORDS (1u << 20)   /* 8 MiB static virtual array */
#define SLICE_WORDS (1u << 16)   /* 512 KiB per core */

static volatile uint64_t buf[TOTAL_WORDS];

int main(int argc, char **argv) {
    unsigned core = (argc > 1) ? (unsigned)atoi(argv[1]) : 0;
    unsigned base = (core & 3u) * SLICE_WORDS;
    volatile uint64_t *p = buf + base;

    for (unsigned r = 0; r < 2; ++r)
        for (unsigned i = 0; i < SLICE_WORDS; ++i)
            p[i] = (uint64_t)(i + r + core);

    uint64_t sum = 0;
    for (unsigned i = 0; i < SLICE_WORDS; ++i)
        sum += p[i];

    printf("core %u sum %llu\n", core, (unsigned long long)sum);
    return 0;
}
```

4 个核各写 512KiB，总工作集 2MiB，大于 L2 1MiB，迫使 dirty line 写回
内存控制器；命令：

```sh
build/ARM/gem5.opt -d /tmp/memctrl_memtest_stats \
  --debug-flags=MemCtrl,DRAM \
  --debug-file=/tmp/memctrl_memtest.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  '/tmp/arm_memtest 0' '/tmp/arm_memtest 1' \
  '/tmp/arm_memtest 2' '/tmp/arm_memtest 3'
```

日志里的第一笔写（tick 122783000）：

```text
122783000: recvTimingReq: request WritebackDirty addr 0x1bb1d80 size 64
122783000: Write queue limit 64, current size 0, entries needed 1
122783000: dram: Address: 0x1bb1d80 Rank 1 Bank 0 Row 221
122783000: Adding to write queue
122783000: Responding to Address 0x1bb1d80..
122783000: Done
122783000: Request scheduled immediately
```

- 写请求进入 `writeQueue`；
- `addToWriteQueue` 末尾立即 `accessAndRespond(..., frontendLatency)`，
  所以同一 tick 就返回响应（具体响应在 `frontendLatency=10ns` 后由端口
  队列发出）；
- 真正的 DRAM 写时序由后续 `processNextReqEvent` 在写模式下完成。

写队列满时的背压日志：

```text
140419000: Write queue full, not accepting
...
```

统计里 `numWrRetry = 29`：有 29 次写请求因为 64-entry 写队列满而被拒绝，
之后由控制器 `sendRetryReq()` 唤醒。

本次运行统计：

| 指标 | 值 |
| --- | ---: |
| `simTicks` | 1,047,350,250 |
| `simInsts` | 4,031,164 |
| `mem_ctrls.readReqs` | 37,075 |
| `mem_ctrls.writeReqs` | 55,224 |
| `mem_ctrls.numWrRetry` | 29 |
| `mem_ctrls.numRdRetry` | 0 |
| `mem_ctrls.avgRdQLen` | 2.60 |
| `mem_ctrls.avgWrQLen` | 25.36 |
| `mem_ctrls.mergedWrBursts` | 0 |
| `mem_ctrls.servicedByWrQ` | 0 |
| `mem_ctrls.numReadWriteTurnArounds` | 2,453 |
| `mem_ctrls.numWriteReadTurnArounds` | 2,453 |
| `mem_ctrls.numStayReadState` | 80,614 |
| `mem_ctrls.numStayWriteState` | 53,542 |
| `mem_ctrls.bytesReadSys` | 2,372,800 |
| `mem_ctrls.bytesWrittenSys` | 3,534,336 |
| `dram.readBursts` | 37,075 |
| `dram.writeBursts` | 55,193 |
| `dram.readRowHits` | 30,013 |
| `dram.writeRowHits` | 14,791 |
| `dram.readRowHitRate` | 80.95% |
| `dram.writeRowHitRate` | 26.80% |
| `dram.pageHitRate` | 48.56% |
| `dram.avgQLat` | 28,710.91 ticks |
| `dram.avgBusLat` | 5,000.00 ticks |
| `dram.avgMemAccLat` | 47,460.91 ticks |
| `dram.avgRdBW` | 2265.53 MiB/s |
| `dram.avgWrBW` | 3372.66 MiB/s |
| `dram.busUtil` | 44.05% |
| `dram.busUtilRead` | 17.70% |
| `dram.busUtilWrite` | 26.35% |

细节核对：

- `writeReqs = 55,224`，`dram.writeBursts = 55,193`，差 31；对应
  `bytesWrittenSys - dramBytesWritten = 3,534,336 - 3,532,352 = 1,984 bytes
  = 31 × 64B`。说明结束仿真时还有 31 个写 burst 留在队列中，尚未真正发到
  DRAM，和代码行为一致。
- 本次 `mergedWrBursts`、`servicedByWrQ` 都是 0：这个负载里没有出现
  同一 burst 的重复写合并，也没有读到仍在写队列中的地址；但这两个机制
  在代码中是完整存在的（见 `addToWriteQueue` / `addToReadQueue`）。
- 读行命中率 80.95%，写行命中率只有 26.80%，说明读路径的 FR-FCFS 更容易
  利用 open row 的顺序性，而写回（`WritebackDirty`）地址较分散。

### 11.4 FR-FCFS 日志片段

无缝 row hit：

```text
 99250: QoS Turnarounds selected state READ
 99250: dram: chooseNextFRFCFS checking DRAM packet in bank 6, row 136
 99250: dram: chooseNextFRFCFS bank 6 - Rank 0 available
 99250: dram: chooseNextFRFCFS Seamless buffer hit
 99250: dram: Timing access to addr 0x110c940, rank/bank/row 0 6 136
 99250: dram: Schedule RD/WR burst at tick 126750
 99250: Access to 0x110c940, ready at 145500 next burst at 131750.
```

非无缝但已准备好的 row hit：

```text
329500: dram: chooseNextFRFCFS checking DRAM packet in bank 6, row 0
329500: dram: chooseNextFRFCFS bank 6 - Rank 0 available
329500: dram: chooseNextFRFCFS checking DRAM packet in bank 2, row 68
329500: dram: chooseNextFRFCFS bank 2 - Rank 0 available
329500: dram: chooseNextFRFCFS Prepped row buffer hit
329500: dram: Timing access to addr 0x885c00, rank/bank/row 0 2 68
```

需要 precharge + activate 的 row miss：

```text
337000: dram: Timing access to addr 0xd740, rank/bank/row 0 6 0
337000: dram: Precharging bank 6, rank 0 at tick 340750, now got 7 active
337000: dram: Activate at tick 354500
337000: dram: Activate bank 6, rank 0 at tick 354500, now got 8 active
337000: dram: Schedule RD/WR burst at tick 368250
337000: Access to 0xd740, ready at 387000 next burst at 373250.
```

以及 auto-precharge：

```text
269500: dram: Auto-precharged bank: 9
```

### 11.5 读写切换日志

一次从读切写的窗口：

```text
129380000: recvTimingReq: request WritebackDirty addr 0x12a1dc0 size 64
129380000: Write queue limit 64, current size 32, entries needed 1
129380000: dram: Address: 0x12a1dc0 Rank 0 Bank 0 Row 149
129380000: Adding to write queue
129380000: Responding to Address 0x12a1dc0..
129380000: Done
129380000: Request scheduled immediately
129380000: QoS Turnarounds selected state READ
129380000: Switching to writes due to read queue empty
129380000: Switching to writes after 4817 reads with 0 reads waiting
```

随后 `processNextReqEvent` 进入写模式，`chooseNextFRFCFS` 扫描写队列里的
bank/row，选择第一笔最合适的写 burst。注意日志里该笔写加入前
`current size 32`，加入后变成 33，刚超过 `writeLowThreshold=32`，且读队列
为空，因此触发了“读队列空且写超过低水位就切写”。

---

## 12. gdb 断点与 clangd/LSP 看到的运行时状态

### 12.1 `processNextReqEvent`：第一次调度

```sh
gdb -q -batch \
  -ex "break 'gem5::memory::MemCtrl::processNextReqEvent(gem5::memory::MemInterface*, std::deque<gem5::memory::MemPacket*, std::allocator<gem5::memory::MemPacket*> >&, gem5::EventFunctionWrapper&, gem5::EventFunctionWrapper&, bool&)'" \
  -ex 'run configs/example/arm/starter_se.py --cpu o3 --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 5' \
  -ex 'p mem_intr->busState' \
  -ex 'p mem_intr->readQueueSize' \
  -ex 'p mem_intr->writeQueueSize' \
  -ex 'p mem_intr->nextBurstAt' \
  --args build/ARM/gem5.opt
```

第一次命中是 tick 3500 的第一次读请求，gdb 打印：

```text
busState      = READ
readQueueSize = 1
writeQueueSize= 0
nextBurstAt   = 27500
```

调用栈是 `EventFunctionWrapper::process -> processNextReqEvent`，说明它
确实是事件驱动的调度点，不是 `recvTimingReq` 里直接发 DRAM 命令。

### 12.2 `processRespondEvent`：读完成

```sh
gdb -q -batch \
  -ex "break 'gem5::memory::MemCtrl::processRespondEvent(gem5::memory::MemInterface*, std::deque<gem5::memory::MemPacket*, std::allocator<gem5::memory::MemPacket*> >&, gem5::EventFunctionWrapper&, bool&)'" \
  -ex 'run configs/example/arm/starter_se.py --cpu o3 --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 6' -ex 'p queue.size()' \
  --args build/ARM/gem5.opt
```

第一次命中时：

```text
queue = std::deque with 4 elements
调用栈: EventFunctionWrapper::process -> processRespondEvent
```

说明此时已有 4 个读响应排在 `respQueue` 里，事件由队首 `readyTime` 触发，
和日志里 46250 tick 的 `processRespondEvent` 对应。

### 12.3 `DRAMInterface::chooseNextFRFCFS`

```sh
gdb -q -batch \
  -ex "break 'gem5::memory::DRAMInterface::chooseNextFRFCFS(std::deque<gem5::memory::MemPacket*, std::allocator<gem5::memory::MemPacket*> >&, unsigned long) const'" \
  -ex 'run ...' -ex 'bt 8' -ex 'info args' -ex 'p queue.size()' \
  --args build/ARM/gem5.opt
```

命中时：

```text
queue.size() = 2
min_col_at   = 40000
调用栈:
  MemCtrl::processNextReqEvent
  MemCtrl::chooseNext
  MemCtrl::chooseNextFRFCFS
  DRAMInterface::chooseNextFRFCFS
```

这和调用链完全一致：`MemCtrl` 只负责按 QoS/读写方向选队列，真正的 row
hit / bank 时序判断交给 `DRAMInterface::chooseNextFRFCFS`。

### 12.4 `DRAMInterface::doBurstAccess`

```sh
gdb -q -batch \
  -ex "break 'gem5::memory::DRAMInterface::doBurstAccess(gem5::memory::MemPacket*, unsigned long, std::vector<std::deque<gem5::memory::MemPacket*, std::allocator<gem5::memory::MemPacket*> >, std::allocator<std::deque<gem5::memory::MemPacket*, std::allocator<gem5::memory::MemPacket*> > > > const&)'" \
  -ex 'run ...' -ex 'bt 7' -ex 'info args' \
  --args build/ARM/gem5.opt
```

命中时：

```text
next_burst_at = 27500
调用栈:
  MemCtrl::processNextReqEvent
  MemCtrl::doBurstAccess
  DRAMInterface::doBurstAccess
```

`next_burst_at=27500` 正是 `startup()` 里 `commandOffset()=tRP+tRCD=27.5ns`
算出来的初始值，和日志第一条 `Schedule RD/WR burst at tick 27500` 对齐。

### 12.5 `Rank::processRefreshEvent`

```sh
gdb -q -batch \
  -ex "break 'gem5::memory::DRAMInterface::Rank::processRefreshEvent()'" \
  -ex 'run ...' -ex 'bt 7' \
  --args build/ARM/gem5.opt
```

调用栈来自 `EventFunctionWrapper::process -> Rank::processRefreshEvent`；
对应日志 `7786250: dram.rank1: Refresh due`，说明刷新是每个 rank 独立的
event，而不是控制器 `nextReqEvent` 的一部分。

### 12.6 clangd / LSP 查询

```sh
lsp hover --file src/mem/mem_ctrl.hh --line 246 --symbol MemCtrl
lsp hover --file src/mem/mem_ctrl.cc --line 407 --symbol recvTimingReq
lsp hover --file src/mem/mem_ctrl.cc --line 881 --symbol processNextReqEvent
lsp references --file src/mem/mem_ctrl.cc --line 881 --symbol processNextReqEvent
lsp references --file src/mem/mem_ctrl.cc --line 796 --symbol doBurstAccess
lsp references --file src/mem/mem_ctrl.cc --line 601 --symbol chooseNextFRFCFS
```

LSP 结果显示：

- `MemCtrl` 类的 hover 明确描述事件驱动的单通道控制器；
- `doBurstAccess` 和 `chooseNextFRFCFS` 的引用包含 `HeteroMemCtrl` 的覆写，
  说明 DRAM/NVM 共享通道是另一层扩展；
- `processNextReqEvent` 除了由 `nextReqEvent` 构造的 lambda 调用外，还包含
  `HBMCtrl`（[`src/mem/hbm_ctrl.hh:64`](../src/mem/hbm_ctrl.hh#L64)）的
  pseudo-channel 变体，说明同一套控制器逻辑被复用到
  HBM 多 pseudo-channel。

---

## 13. 读代码时容易误解的点

1. **写请求“完成”早于 DRAM 写完成。**
   `addToWriteQueue` 立即 `accessAndRespond()`，数据写进后备存储并回复
   `frontendLatency`；`writeQueue` 只是 DRAM 时序队列。所以写延迟统计主要
   看队列长度，而不是每次写都等 DRAM。

2. **读命中写队列不是读 DRAM。**
   `addToReadQueue` 在 `isInWriteQueue` 里查到完整覆盖时，直接
   `accessAndRespond`，读延迟是 `frontendLatency`，不产生 DRAM burst。
   本次 memtest 里这个路径计数为 0，但代码逻辑明确。

3. **`mergedWrBursts` 是写合并计数，不是读写合并。**
   同一个 burst 地址已有写排队时，后面的写不再新增 `MemPacket`，只增加
   该计数；写数据仍然通过 `AbstractMemory::access` 更新。

4. **`readQueueFull` 把 `respQueue` 也算进去。**
   读队列容量不是只看 `readQueue`，而是
   `totalReadQueueSize + respQueue.size()`；已经发到 DRAM、还没返回的读
   也占用读 buffer 名额。

5. **`nextReqTime` 是“提前醒来”的时间，不是下一次 burst 时间。**
   `nextReqTime = nextBurstAt - commandOffset()`，提前 `tRP + max(tRCD)`，
   给 PRE/ACT 留时间；实际发数据在 `nextBurstAt` 之后。

6. **FR-FCFS 的“row hit”分无缝和已准备好两种。**
   `chooseNextFRFCFS` 里第一优先级是 `col_allowed_at <= min_col_at` 的
   seamless hit；如果当前 hit 还要等列时序，先记成 `prepped_pkt`，继续找
   有没有更早可发的。

7. **刷新不是控制器把写队列清空再统一刷。**
   每个 rank 自己跑 `processRefreshEvent`，通过 `refreshState` 和
   `outstandingEvents` 判断能不能 PRE/REF；一个 rank 刷新时，另一个 rank
   仍可能服务请求；只有所有 rank 都在刷新时 `memBusy` 才让控制器停。

8. **功耗状态默认没有开启。**
   `enable_dram_powerdown=false` 时 `inPwrIdleState()` 直接返回 true，
   不会进入 `PRE_PDN/SREF/ACT_PDN`；不要看到状态枚举就以为默认在省电。

---

## 14. 复现命令与代码索引

### 14.1 运行命令

```sh
# hello：读路径、行列命中、刷新
build/ARM/gem5.opt \
  --debug-flags=MemCtrl,DRAM,DRAMState \
  --debug-file=/tmp/memctrl_hello.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello

# memtest：写回、写队列满 retry、读写切换
build/ARM/gem5.opt -d /tmp/memctrl_memtest_stats \
  --debug-flags=MemCtrl,DRAM \
  --debug-file=/tmp/memctrl_memtest.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  '/tmp/arm_memtest 0' '/tmp/arm_memtest 1' \
  '/tmp/arm_memtest 2' '/tmp/arm_memtest 3'
```

### 14.2 代码索引

| 文件 | 作用 |
| --- | --- |
| [`src/mem/mem_ctrl.hh`](../src/mem/mem_ctrl.hh) | `MemPacket`、`BurstHelper`、队列和 controller 接口 |
| [`src/mem/mem_ctrl.cc`](../src/mem/mem_ctrl.cc) | `recvTimingReq`、`addToReadQueue`、`addToWriteQueue`、`processNextReqEvent`、`processRespondEvent`、读写切换、retry |
| [`src/mem/mem_interface.hh`](../src/mem/mem_interface.hh) | `Bank` 状态、burst 大小、接口虚函数 |
| [`src/mem/mem_interface.cc`](../src/mem/mem_interface.cc) | burstSize、tCK/tBURST、maxCommandsPerWindow |
| [`src/mem/dram_interface.hh`](../src/mem/dram_interface.hh) | DDR 专用时序参数、Rank/Bank 状态、刷新/功耗状态 |
| [`src/mem/dram_interface.cc`](../src/mem/dram_interface.cc) | 地址解码、FR-FCFS、`minBankPrep`、PRE/ACT/RD/WR、刷新状态机 |
| [`src/mem/DRAMInterface.py`](../src/mem/DRAMInterface.py) | DDR3_1600_8x8 参数和 page policy |
| [`src/mem/abstract_mem.cc`](../src/mem/abstract_mem.cc) | `access()` 读写后备存储 |
| [`src/mem/qos/mem_ctrl.hh`](../src/mem/qos/mem_ctrl.hh) | QoS 优先级、`qosSchedule`、escalation |
| [`src/mem/qos/mem_ctrl.cc`](../src/mem/qos/mem_ctrl.cc) | QoS 队列统计、turnaround 统计 |
| [`src/mem/hetero_mem_ctrl.cc`](../src/mem/hetero_mem_ctrl.cc) | DRAM/NVM 共享通道调度 |
