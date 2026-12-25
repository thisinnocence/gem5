# gem5 缓存一致性:Classic Snooping 与 Ruby/CHI

源码基线:`a7c8753b3d`(当前 HEAD 只是在之后提交了笔记)。

构建配置:`build/ARM/gem5.opt`(gem5 25.1.0.1),
`build/ARM/gem5.build/config` 中 `RUBY=y`、`USE_MULTIPLE_PROTOCOLS=y`、
`PROTOCOL="CHI"`、`RUBY_PROTOCOL_CHI=y`。

本文证据来源:

- 源码静态阅读,结合 `clangd` / `lsp` 的 hover、definition、references;
- Classic 一致性:ARM `starter_se.py` 4 核 O3 运行 `hello`,
  `--debug-flags=Cache,SnoopFilter,CoherentXBar`,以及 gdb 断点;
- Ruby/CHI 一致性:ARM `SimpleBoard` + `PrivateL1CacheHierarchy`,
  2 核运行 `hello`,`--debug-flags=RubySlicc,RubyNetwork,ProtocolTrace`;
- 对比前文 [`gem5总线仲裁.md`](gem5总线仲裁.md) 和
  [`gem5总线路由.md`](gem5总线路由.md)。

先给出结论:

| 问题 | Classic Snooping(XBar + Cache) | Ruby/CHI |
| --- | --- | --- |
| 谁维护一致性 | 每个 cache 维护块状态,CoherentXBar 广播 snoop | 显式目录(HNF)维护 owner/sharer,SLICC 状态机 |
| 状态表示 | `CacheBlk` 的 `Readable/Writable/Dirty` 位 | `SC/UC/SD/UD` + 瞬态 `BUSY_INTR/BUSY_BLKD` |
| 请求类型 | `ReadCleanReq` / `ReadSharedReq` / `ReadExReq` / `UpgradeReq` / `InvalidateReq` | `ReadShared` / `ReadUnique` / `SnpShared` / `SnpSharedFwd` / `CompAck` 等 |
| 发现持有者 | 默认广播 snoop,可选 `SnoopFilter` 缩小范围 | `HNF` 直接查目录,定向发 snoop |
| 数据来源 | 内存,或 dirty cache-to-cache 响应 | 内存、HNF、或 owner 通过 DCT 转发 |
| 相同地址并发 | MSHR 合并 miss;`deferredTargets` 处理 snoop 顺序 | TBE + hazard/TBE 表项处理顺序 |

最核心的一句话:

> gem5 classic 的一致性不是靠一个"大状态机",而是靠
> **CacheBlk 的读写脏位 + MSHR 的请求合并/延迟 snoop + CoherentXBar 的广播与响应去重 + MSHR/WriteBuffer 的顺序控制**共同保证。

---

## 1. 全局地图:一次一致性读写会经过谁

以 ARM `starter_se.py` 的私有 L1 + 共享 L2 + `CoherentXBar` 为例:

```text
core
  |
L1 dcache / icache (Cache, 维护 CacheBlk 状态)
  |
toL2Bus (CoherentXBar, snoop filter, 广播 snoop)
  |
shared L2 (Cache)
  |
membus (CoherentXBar, snoop filter)
  |
MemCtrl (前文主存控制器)
```

各模块职责:

| 模块 | 主要职责 | 关键文件 |
| --- | --- | --- |
| `CacheBlk` | 一个 cache line 的状态位:valid/readable/writable/dirty | [`src/mem/cache/cache_blk.hh`](../src/mem/cache/cache_blk.hh#L71-L105) |
| `Cache` | 命中/缺失、生成 miss 包、接收 snoop、响应 snoop、填块 | [`src/mem/cache/cache.cc`](../src/mem/cache/cache.cc#L419-L575), [`src/mem/cache/cache.cc`](../src/mem/cache/cache.cc#L1047-L1379) |
| `MSHR` | 合并同块 miss、保存多个目标、处理 snoop 与延迟目标 | [`src/mem/cache/mshr.hh`](../src/mem/cache/mshr.hh#L55-L330), [`src/mem/cache/mshr.cc`](../src/mem/cache/mshr.cc#L340-L780) |
| `CoherentXBar` | 地址路由、广播 snoop、选择 cache-to-cache vs memory、维护 `routeTo` | [`src/mem/coherent_xbar.cc`](../src/mem/coherent_xbar.cc#L148-L355) |
| `SnoopFilter` | 记录每个 line 的 requester/holder 掩码,缩小 snoop 范围 | [`src/mem/snoop_filter.hh`](../src/mem/snoop_filter.hh#L60-L180) |
| Ruby/CHI | 显式目录与 SLICC 状态机,独立于 classic cache | [`src/mem/ruby/protocol/chi/CHI-cache.sm`](../src/mem/ruby/protocol/chi/CHI-cache.sm#L225-L365) |

先看一个最容易理解的场景:**某个 L1 读 miss,CoherentXBar 广播 snoop,
另一个 cache 有 dirty 数据并直接返回**。

```mermaid
sequenceDiagram
    participant CPU as Core
    participant L1 as L1 Cache
    participant X as CoherentXBar
    participant SF as SnoopFilter
    participant O as Other Cache
    participant M as L2/Memory
    CPU->>L1: ReadReq miss
    L1->>L1: allocate MSHR + createMissPacket()
    L1->>X: sendTimingReq(ReadClean/ReadShared/ReadEx)
    X->>SF: lookupRequest()
    SF-->>X: 要 snoop 的端口集合
    X->>O: forwardTiming(snoop)
    O->>O: recvTimingSnoopReq -> handleSnoop()
    alt O 有 dirty 数据且需要响应
        O-->>X: snoop response with data, cacheResponding=1
        X->>X: routeTo 记录, sink/forward 判断
        X-->>L1: cache-to-cache response
    else O 只有 clean/S 副本或 snoop miss
        O->>O: clean hit 则清 Writable/置 hasSharers
        X->>M: 继续向 L2/Memory 转发
        M-->>X: ReadResp
        X-->>L1: 返回数据
    end
    L1->>L1: handleFill + serviceMSHRTargets()
```

这就是 classic snooping 的核心骨架:

1. 请求者按自己的状态决定发什么命令;
2. XBar 对请求做 snoop;
3. 如果某个 cache 有 dirty 数据,它可以直接承担响应,内存不再返回数据;
4. 如果没有 cache 响应,请求继续向下走,拿到数据后填回;
5. 所有等待同一 cache line 的 MSHR target 在 fill 后一起被满足。

---

## 2. Classic cache 的状态:不是显式 MESI 枚举,而是三个 bit

### 2.1 `CacheBlk::CoherenceBits`

源码定义在
[`src/mem/cache/cache_blk.hh:74-94`](../src/mem/cache/cache_blk.hh#L74-L94):

```cpp
enum CoherenceBits : unsigned
{
    WritableBit =       0x02,
    ReadableBit =       0x04,
    DirtyBit    =       0x08,
    AllBits     =       0x0e,
};
```

注意 `valid` 不在 `CoherenceBits` 里,它是 `TaggedEntry` 的 valid bit。
所以一个块的完整状态是:

```text
valid + readable + writable + dirty
```

`CacheBlk::print()` 把它映射成 MOESI 字母
([`src/mem/cache/cache_blk.hh:365-413`](../src/mem/cache/cache_blk.hh#L365-L413)):

```text
state       M   O   E   S   I
writable    1   0   1   0   0
dirty       1   1   0   0   0
valid       1   1   1   1   0
```

代码逻辑是:

```cpp
unsigned state =
    isSet(WritableBit) << 2 | isSet(DirtyBit) << 1 | isValid();
```

因此:

| 状态 | valid | readable | writable | dirty | 进入方式 | 典型离开方式 |
| --- | --- | --- | --- | --- | --- | --- |
| `I` | 0 | 0 | 0 | 0 | 无效/被 invalidate | 分配新块 |
| `S` | 1 | 1 | 0 | 0 | 带 `hasSharers` 的 fill | 收到 invalidating snoop 或写 miss 升级 |
| `E` | 1 | 1 | 1 | 0 | 不带 `hasSharers` 的非 dirty fill | 写命中 -> `M`;读 snoop -> `S` |
| `M` | 1 | 1 | 1 | 1 | 本 cache 写命中;或 cache-to-cache dirty fill | 读 snoop -> `O`/`S`;invalidate -> `I` |
| `O` | 1 | 1 | 0 | 1 | `M` 被非失效读 snoop 降级 | 读 snoop 仍可响应;写需要 upgrade |

这里有一个容易误读的点:

- `state: 6 (E)` 里的 `6` 是 `coherence` 位集合的十六进制值
  (`0x02 | 0x04 = 0x06`),并不是"状态编号 6";
- `state: 4 (S)` 是只有 `ReadableBit` 置位;
- `ReadableBit` 可以单独为 0 而 `valid` 仍为 1,例如存在未完成的
  write upgrade miss 时,块有效但暂时不可读
  ([`cache_blk.hh:82-86`](../src/mem/cache/cache_blk.hh#L82-L86))。

### 2.2 状态由谁修改

几个核心位置:

- `handleFill`:拿到读响应后设置 `Readable`;如果 `!hasSharers` 再设置
  `Writable`;如果 `cacheResponding` 说明数据来自另一个 dirty cache,
  再设置 `Dirty`。
  见 [`src/mem/cache/base.cc:1571-1663`](../src/mem/cache/base.cc#L1571-L1663)。
- 写命中:`BaseCache::satisfyRequest` 中把块置 `Dirty`
  ([`src/mem/cache/base.cc:1196-1210`](../src/mem/cache/base.cc#L1196-L1210))。
- 读 snoop:`Cache::handleSnoop` 中 `pkt->isRead() && !invalidate` 时:
  - 设置 `pkt->setHasSharers()`;
  - 如果请求不是 uncacheable,清 `WritableBit`。
  这对应 `M -> O`、`E -> S`、`O/S` 保持
  ([`src/mem/cache/cache.cc:1186-1200`](../src/mem/cache/cache.cc#L1186-L1200))。
- 失效 snoop:`handleSnoop` 最后调用 `invalidateBlock(blk)`
  ([`src/mem/cache/cache.cc:1251-1256`](../src/mem/cache/cache.cc#L1251-L1256))。

注意 `handleFill` 的注释:新填充的块"never allocated as Owned",
即 `O` 通常是由 `M` 被读 snoop 降级产生,而不是从下游直接填成 `O`
([`src/mem/cache/base.cc:1621-1645`](../src/mem/cache/base.cc#L1621-L1645))。

---

## 3. 请求入口:一次 miss 发什么包

### 3.1 `BaseCache::recvTimingReq` 与 `Cache::recvTimingReq`

Classic 路径大致是:

```text
Cache::recvTimingReq
  -> BaseCache::recvTimingReq
     -> handleTimingReqHit / handleTimingReqMiss
     -> access() -> tags->findBlock()
     -> allocateMissBuffer() / MSHR
```

对应代码:

- [`src/mem/cache/base.cc:454-690`](../src/mem/cache/base.cc#L454-L690):
  `BaseCache::recvTimingReq`,负责 hit/miss 分流;
- [`src/mem/cache/cache.cc:419-489`](../src/mem/cache/cache.cc#L419-L489):
  `Cache::recvTimingReq`,处理 LLSC/cache maintenance 等特例后调用
  `BaseCache::recvTimingReq`;
- [`src/mem/cache/base.cc:275-453`](../src/mem/cache/base.cc#L275-L453):
  `handleTimingReqHit` / `handleTimingReqMiss`;
- [`src/mem/cache/base.cc:1290-1548`](../src/mem/cache/base.cc#L1290-L1548):
  `BaseCache::access`,查 tag、处理 hit/miss 和 MSHR。

### 3.2 `createMissPacket`:把 CPU 请求翻译成一致性命令

`Cache::createMissPacket` 是经典 cache 一致性最关键的翻译函数,
位于 [`src/mem/cache/cache.cc:493-575`](../src/mem/cache/cache.cc#L493-L575)。

它根据"本 cache 有没有块、要不要写、是否整行写"生成下游命令:

```cpp
if (is_whole_line_write) {
    cmd = MemCmd::InvalidateReq;
} else if (blkValid && useUpgrades) {
    cmd = cpu_pkt->isLLSC() ? MemCmd::SCUpgradeReq : MemCmd::UpgradeReq;
} else {
    bool force_clean_rsp = isReadOnly || clusivity == enums::mostly_excl;
    cmd = needsWritable ? MemCmd::ReadExReq :
        (force_clean_rsp ? MemCmd::ReadCleanReq : MemCmd::ReadSharedReq);
}
```

对应表:

| 场景 | 发出的命令 | 含义 |
| --- | --- | --- |
| 整行写 | `InvalidateReq` | 让其他 cache 失效,本 cache 得到独占写权限 |
| 已有共享块,需要升级为可写 | `UpgradeReq` / `SCUpgradeReq` | 不重新取数据,只请求权限 |
| 缺失且需要写权限 | `ReadExReq` | 读并拿到 Exclusive/Modified 权限 |
| 缺失只读,只读 cache 或 mostly exclusive | `ReadCleanReq` | 只要 clean 副本,不希望拿到 dirty 数据 |
| 缺失只读,一般情况 | `ReadSharedReq` | 可以与其他 cache 共享 |

另外,如果上层已经标记 `hasSharers`,而且本次不需要写权限,
`createMissPacket` 会把 `hasSharers` 继续向下传
([`src/mem/cache/cache.cc:555-566`](../src/mem/cache/cache.cc#L555-L566))。
这保证下游知道"上面可能还有副本",不会误把数据当成独占。

### 3.3 MSHR:同一个 cache line 的 miss 只发一次

如果多个 CPU 请求命中同一个缺失块,`Cache` 不会发多个下游请求,
而是复用同一个 `MSHR`。`MSHR` 有一个 `TargetList`,
保存来自 CPU 和 snoop 的多个等待者:

- `targets`:当前要服务的请求;
- `deferredTargets`:暂时不能服务、等待后续条件的请求;
- `postInvalidate` / `postDowngrade`:fill 之后是否需要再失效/降级;
- `isForward`、`wasWholeLineWrite`、`downstreamPending` 等标志。

相关声明在
[`src/mem/cache/mshr.hh:55-330`](../src/mem/cache/mshr.hh#L55-L330),
发送逻辑在
[`src/mem/cache/mshr.cc:340-420`](../src/mem/cache/mshr.cc#L340-L420)。

fill 到达后,`Cache::serviceMSHRTargets` 会遍历 targets,逐个满足
([`src/mem/cache/cache.cc:700-830`](../src/mem/cache/cache.cc#L700-L830))。
因此对于同一地址的多个 core 请求:

1. 第一个 miss 分配 MSHR 并向下游发请求;
2. 后续同地址请求合并到 `deferredTargets` 或共享同一个响应;
3. fill 后一次性完成多个 target;
4. 若中途有 snoop,MSHR 还要处理"当前未发出"或"下游还在 buffer"
   的情况,避免 snoop 和 fill 顺序错乱。

---

## 4. Snoop 路径:谁能响应,谁必须失效

### 4.1 CoherentXBar:先查 snoop filter,再广播

`CoherentXBar::recvTimingReq` 从
[`src/mem/coherent_xbar.cc:148-355`](../src/mem/coherent_xbar.cc#L148-L355)
开始。核心步骤:

1. 识别 `is_express_snoop` 和 `cache_responding`;
2. `findPort(pkt)` 找到目标地址区间对应的 mem-side port;
3. 非 express snoop 走 `reqLayers[mem_side_port_id]->tryTiming(src_port)`;
4. `isDestination` / `snoopFilter->lookupRequest` 判断是否在本级处理;
5. `forwardTiming` 把 snoop 发给所有 snoop ports;
6. 如果某个 cache 在 snoop 中设置了 `cacheResponding`,XBar
   记录 `routeTo`,并可能 `sinkPacket` 不再向下转发;
7. 如果没有 cache 响应,继续向下转发或直接响应。

`snoopFilter->lookupRequest` 的位置在
[`src/mem/coherent_xbar.cc:760`](../src/mem/coherent_xbar.cc#L760) 附近;
`snoopFilter->updateResponse` 在响应返回时更新
([`src/mem/coherent_xbar.cc:836-838`](../src/mem/coherent_xbar.cc#L836-L838))。

### 4.2 `forwardTiming`:snoop 是不可拒绝的

`CoherentXBar::forwardTiming` 位于
[`src/mem/coherent_xbar.cc:699-725`](../src/mem/coherent_xbar.cc#L699-L725)。
它直接调用每个 snoop port 的 `sendTimingSnoopReq(pkt)`,
不像普通请求那样返回 false/wait retry。注释明确写着 cache 不能被
snoop 拒绝:

```cpp
// cache is not allowed to refuse snoop
p->sendTimingSnoopReq(pkt);
```

这就是 "snooping protocol" 和普通请求流控的区别:

- 普通请求可能因 MSHR 满、写缓冲满、XBar Layer 忙而被拒绝;
- snoop 请求必须立即处理,不能反压,否则协议可能死锁。

### 4.3 `Cache::recvTimingSnoopReq`:先看 MSHR,再看 cache block

入口在
[`src/mem/cache/cache.cc:1263-1379`](../src/mem/cache/cache.cc#L1263-L1379)。
顺序非常关键:

```cpp
CacheBlk *blk = tags->findBlock({pkt->getAddr(), is_secure});
MSHR *mshr = mshrQueue.findMatch(blk_addr, is_secure);

if (mshr && mshr->handleSnoop(pkt, order++)) {
    // defer snoop on in-service MSHR
    return;
}
```

然后检查 writeback buffer:

```cpp
WriteQueueEntry *wb_entry = writeBuffer.findMatch(blk_addr, is_secure);
if (wb_entry) {
    ...
    bool respond = wb_pkt->cmd == MemCmd::WritebackDirty &&
                   pkt->needsResponse();
    ...
}
```

最后才调用:

```cpp
uint32_t snoop_delay = handleSnoop(pkt, blk, true, false, false);
```

这条顺序说明了三件事:

1. 如果这个 line 正在 MSHR 中,可能不能直接根据 tag 回答,
   必须让 MSHR 处理;
2. 如果这个 line 正在 writeback buffer 中,虽然 tag 里已经没有它,
   但它仍然是一致性域的一部分,需要响应或丢弃 writeback;
3. 最后才按 tag 状态走 `handleSnoop`。

### 4.4 `handleSnoop`:dirty 才负责给数据,read 会降级,invalidate 会失效

`Cache::handleSnoop` 在
[`src/mem/cache/cache.cc:1047-1259`](../src/mem/cache/cache.cc#L1047-L1259)。
关键逻辑:

#### (1) 先向上层转发 snoop

如果 cache 还有上层 cache(`forwardSnoops`),会先构造一个
`express snoop` 包发给 `cpuSidePort`:

```cpp
Packet snoopPkt(pkt, true, true);
snoopPkt.setExpressSnoop();
snoopPkt.headerDelay = snoopPkt.payloadDelay = 0;
cpuSidePort.sendTimingSnoopReq(&snoopPkt);
```

这样私有 cache 层次中,snoop 能继续向上传播到 L1。

#### (2) 查 block

```cpp
bool blk_valid = blk && blk->isValid();
if (!blk_valid) {
    // snoop miss
    return snoop_delay;
}
```

如果块不存在,通常不负责响应;但如果这是由 MSHR 延迟的 snoop,
可能需要删除临时分配的 packet。

#### (3) 只有 Dirty 才响应

```cpp
respond = blk->isSet(CacheBlk::DirtyBit) && pkt->needsResponse();
```

如果当前块不是 dirty(`S`/`E`),即使 snoop 命中也不提供数据;
数据由下层 cache 或内存返回。此时如果请求是读且非失效:

```cpp
pkt->setHasSharers();
blk->clearCoherenceBits(CacheBlk::WritableBit);
```

所以:

- `E -> S`;
- `M -> O`(仍 dirty,可响应);
- `S -> S`;
- `O -> O`。

#### (4) dirty 响应时设置 `cacheResponding`

```cpp
if (respond) {
    pkt->setCacheResponding();
    if (!pkt->isClean() && blk->isSet(CacheBlk::WritableBit)) {
        pkt->setResponderHadWritable();
    }
    ...
    if (is_timing) {
        doTimingSupplyResponse(pkt, blk->data, is_deferred, pending_inval);
    } else { ... }
}
```

`cacheResponding` 是 classic 协议的关键"抢答"标志:

- XBar 看到后不再让内存返回数据;
- 如果多个 cache 都有数据,协议通过 MSHR/snoop 顺序和
  `cacheResponding` 保证不会出现两个 cache 同时提供数据;
- `responderHadWritable` 表示提供数据的是 Modified 状态,
  上层可以避免不必要的新一轮 invalidation。

`doTimingSupplyResponse` 在
[`src/mem/cache/cache.cc:1002-1044`](../src/mem/cache/cache.cc#L1002-L1044),
它把 snoop response 通过 `memSidePort.schedTimingSnoopResp`
发回 XBar。

#### (5) 最后才 invalidate

```cpp
if (blk_valid && invalidate) {
    invalidateBlock(blk);
}
```

顺序是刻意安排的:

- 先读 block 数据并组成响应;
- 再根据 `isRead` 降级 `Writable`;
- 如果 `invalidate` 才真正失效;
- 这样 `ReadEx`/`Upgrade` 的 snoop 可以既返回数据又让本 cache 失效。

---

## 5. `cacheResponding` 与 XBar 的响应去重

`CoherentXBar` 必须解决一个问题:

> 如果 snoop 到多个 cache,或者内存也会响应,怎么保证只返回一个数据?

### 5.1 `sinkPacket` / `forwardPacket`

`CoherentXBar::sinkPacket` 在
[`src/mem/coherent_xbar.cc:1087-1109`](../src/mem/coherent_xbar.cc#L1087-L1109),
它的条件包括:

- 本 XBar 是 point of coherency,且有 cache 响应;
- 本 XBar 是 PoC,且是无需响应的 coherency 包;
- clean eviction 被上层 cache 标成 `isBlockCached`;
- 某个 cache 已经承诺响应,且满足以下之一:
  - 请求不需要 writable;
  - 或者提供者本身有 writable(M 状态),不需要继续向下。

`forwardPacket` 在
[`src/mem/coherent_xbar.cc:1111-1123`](../src/mem/coherent_xbar.cc#L1111-L1123):

```cpp
if (pkt->isClean()) {
    return !isDestination(pkt);
}
return pkt->isRead() || pkt->isWrite() || !pointOfCoherency;
```

所以 "XBar 是 PoC" 且已有 cache 响应时,请求会被 sink 掉,
不会继续到内存,避免重复响应。

### 5.2 `snoopResp` 回程

当 cache 发送 snoop response 回到 XBar 时:

- 如果这是 XBar 自己为 prefetch 发出的 snoop,
  `outstandingSnoop` 中能找到请求,XBar 自己消费;
- 如果是转发别人的 snoop,则 `forwardAsSnoop` 为真,
  继续转发给原请求者;
- 最后通过 `routeTo` 找回请求来源端口。

对应代码:[`src/mem/coherent_xbar.cc:569-690`](../src/mem/coherent_xbar.cc#L569-L690)。

这也是为什么前文 `gem5总线仲裁.md` 里说响应路径和请求路径是分开的:
XBar 对普通请求有 `reqLayer` 流控,对响应用 `respLayer`/`snoopLayer`;
而 snoop request 本身是不可拒绝的广播。

---

## 6. SnoopFilter:用位掩码减少无效广播

### 6.1 跟踪什么

`SnoopFilter` 在
[`src/mem/snoop_filter.hh:60-180`](../src/mem/snoop_filter.hh#L60-L180)。
每个 cache line 对应一个 `SnoopItem`,包含:

```text
requested: 正在进行请求的端口位掩码
holder:    已经持有该 line 的端口位掩码
```

注释明确说明:

> For safety, `(requested | holder)` should be notified;
> the requesting MSHRs will take care of ordering.

也就是说:

- `requested` 表示"某端口已经发出请求但还没完成";
- `holder` 表示"某端口已经有该 line";
- 查询 snoop 时,只要某个端口在 `requested | holder` 中,
  它就应该收到 snoop;
- 通过这个掩码,XBar 不需要每次都广播给所有端口。

### 6.2 主要入口

- `SnoopFilter::lookupRequest`:普通请求到达 XBar 时,
  返回需要 snoop 的端口;
- `SnoopFilter::lookupSnoop`:从下层来的 snoop 查询上方 holder;
- `updateSnoopForward` / `updateSnoopResponse`:
  在 snoop 转发和响应时更新掩码;
- `updateResponse`:普通响应返回时更新 holder;
- `finishRequest`:请求结束,清理 `requested`。

代码位于
[`src/mem/snoop_filter.cc`](../src/mem/snoop_filter.cc)。
重要实现细节:

- 用 `std::vector<bool>` / bitset 记录端口;
- `lookupRequest` 如果命中单一 holder 或多 holder,会分别增加
  `hitSingleRequests` / `hitMultiRequests` 统计;
- 请求失败时会 `finishRequest(false, ...)`,避免脏位残留。

### 6.3 运行时的意义

在经典 ARM 4 核 `hello` 中:

```text
system.cpu_cluster.toL2Bus.snoop_filter.totRequests       1975
system.cpu_cluster.toL2Bus.snoop_filter.hitSingleRequests  307
system.cpu_cluster.toL2Bus.snoop_filter.hitMultiRequests    44
system.membus.snoop_filter.totRequests                    1730
system.membus.snoop_filter.hitSingleRequests               138
system.membus.snoop_filter.hitMultiRequests                 0
```

这说明:

- `toL2Bus` 确实利用了 snoop filter 跟踪了多个 L1 的持有情况;
- 307 次请求命中单一 holder,44 次命中多 holder;
- `membus` 的 snoop filter 主要面对共享 L2 端口,命中较少;
- 若没有 snoop filter,所有请求都可能需要广播到所有 snoop ports。

注意:`SnoopFilter` 只是**过滤 snoop 范围**,不是状态机本身。
真正决定 `respond/invalidate/downgrade` 的仍然是 `Cache::handleSnoop`。

---

## 7. Writeback、CleanEvict 与 write buffer

### 7.1 为什么 writeback 也在一致性域内

当 dirty block 被替换时,cache 会生成 `WritebackDirty`;
clean block 可能生成 `CleanEvict` 或 `WritebackClean`。
这些包进入 write buffer,之后可能和普通请求一起竞争主存控制器。

如果某个 line 刚被 evict,数据还在 write buffer 中,此时 snoop 到达:

- tag 里已经找不到 block;
- 如果不管 write buffer,就会出现"数据还在路上,但 cache 说没有"的漏洞;
- 所以 `Cache::recvTimingSnoopReq` 在查 tag 之前/之后也检查
  `writeBuffer.findMatch(blk_addr, is_secure)`。

相关代码:[`src/mem/cache/cache.cc:1307-1365`](../src/mem/cache/cache.cc#L1307-L1365)。

如果 writeback 是 dirty:

```cpp
bool respond = wb_pkt->cmd == MemCmd::WritebackDirty &&
               pkt->needsResponse();
bool have_writable = !wb_pkt->hasSharers();
bool invalidate = pkt->isInvalidate();
```

如果 snoop 是 invalidating,且 writeback 不是 `WriteClean`:
可以把 writeback 直接丢弃并 `markInService(wb_entry)`:

```cpp
if (invalidate && wb_pkt->cmd != MemCmd::WriteClean) {
    markInService(wb_entry);
    delete wb_pkt;
}
```

这避免"已经被 invalidate 的数据还要写回内存"。
`WriteClean` 不同,它可能包含 clean 请求需要的数据,因此不能随便丢弃。

### 7.2 CleanEvict 的 squashing

`CleanEvict` 本身不携带数据。如果它经过 XBar 时,
XBar 或上层 cache 发现该 line 仍在更高层 cache(`isBlockCached`),
可以把 CleanEvict sink 掉,不再送到内存。
`CoherentXBar::sinkPacket` 中就有一条:

```cpp
(pkt->isCleanEviction() && pkt->isBlockCached())
```

见 [`src/mem/coherent_xbar.cc:1103-1106`](../src/mem/coherent_xbar.cc#L1103-L1106)。

---

## 8. MSHR::handleSnoop:为什么不能简单地在 tag 里查完就响应

`snoop` 和 `fill` 可能同时发生。考虑以下时序:

```text
core0 miss line X -> 发 ReadSharedReq -> 等待响应
此时 core1 对 X 发 ReadExReq
XBar 把 snoop 发给 core0
core0 还没拿到数据,MSHR 正在服务
```

如果没有 MSHR 协调,core0 可能:

- 在 tag 中还没有 block,于是回答 miss;
- 但下游响应马上回来,core0 又填了一个可写/共享块;
- 结果 core1 已经拿到独占权限,core0 的块状态过期。

`MSHR::handleSnoop` 就是解决这个问题。源码在
[`src/mem/cache/mshr.cc:420-560`](../src/mem/cache/mshr.cc#L420-L560)。

核心思路:

1. 如果 MSHR 还没 `inService`,或 snoop 是 express 且
   `downstreamPending`,说明 MSHR 的请求逻辑上排在 snoop 之后,
   可以让 cache 按普通 `handleSnoop` 处理;
2. 否则 MSHR 处于服务中,需要把 snoop 挂到 target 上或
   标记 `postInvalidate` / `postDowngrade`;
3. fill 到达后,`serviceMSHRTargets` 先处理来自 snoop 的 target,
   再处理来自 CPU 的 target;
4. 如果 snoop 需要 invalidate,可能把 `postInvalidate` 置位,
   在 fill 后执行额外失效;
5. 如果 snoop 只要求降级,则 `postDowngrade` 让 fill 后的块保持
   正确的共享状态。

`Cache::recvTimingSnoopReq` 中调用:

```cpp
if (mshr && mshr->handleSnoop(pkt, order++)) {
    // defer snoop
    return;
}
```

对应 `order++` 体现同一 cache 中 snoop 的到达顺序;
`MSHR` 的 target 顺序和 `order` 共同保证后到的 snoop 不会覆盖前面的状态。

`Cache::serviceMSHRTargets` 里有一段专门处理 deferred target 的
`postInvalidate`:

```cpp
mshr->hasPostInvalidate()
// 传给 handleSnoop(tgt_pkt, blk, true, true, mshr->hasPostInvalidate())
```

见 [`src/mem/cache/cache.cc:933-934`](../src/mem/cache/cache.cc#L933-L934)。

这说明 classic 一致性的"状态机"其实是分散在:

- `CacheBlk` 状态位;
- `MSHR` 的 target 列表和 post* 标志;
- `WriteBuffer` 的 writeback 检查;
- `CoherentXBar` 的 snoop 广播与响应去重。

---

## 9. Ruby/CHI:显式目录 + SLICC 状态机

前面讲的是 `starter_se.py` 默认的 classic cache。gem5 另一条大路是
Ruby + CHI(`build/ARM/gem5.build/config` 中 `PROTOCOL="CHI"`)。

### 9.1 CHI cache 状态

`src/mem/ruby/protocol/chi/CHI-cache.sm` 定义了稳定的 cache 状态
([`CHI-cache.sm:231-285`](../src/mem/ruby/protocol/chi/CHI-cache.sm#L231-L285)):

| 状态 | 权限 | 含义 |
| --- | --- | --- |
| `I` | Invalid | 不在本地,也不在 upstream |
| `SC` | Read_Only | Shared Clean |
| `UC` | Read_Write | Unique Clean |
| `SD` | Read_Only | Shared Dirty |
| `UD` | Read_Write | Unique Dirty |
| `BUSY_INTR` | Busy | 等待数据/ack,但可以响应 snoop |
| `BUSY_BLKD` | Busy | 等待数据/ack,阻塞 snoop |

还有 `RU/RSC/RSD`、`SC_RSC`、`UD_RU` 等组合状态,
用于表示"本地 cache 和 upstream 同时持有该 line 的不同状态"。
CI 的稳定状态比 classic 更"显式":

- `SC/UC/SD/UD` 直接对应 shared/unique + clean/dirty;
- `BUSY_INTR/BUSY_BLKD` 是瞬态,由 TBE 中的 actions 驱动;
- 状态和动作在 SLICC 中生成 C++ 状态机,不是靠经典 cache 的三个 bit。

### 9.2 CHI 的请求和 snoop

`CHI-cache.sm` 中的事件包括:

```text
ReadShared, ReadNotSharedDirty, ReadUnique, ReadNoSnp,
SnpShared, SnpSharedFwd, SnpNotSharedDirtyFwd,
SnpUnique, SnpUniqueFwd, SnpOnce, SnpOnceFwd,
CompAck, CompData, ...
```

见 [`CHI-cache.sm:305-365`](../src/mem/ruby/protocol/chi/CHI-cache.sm#L305-L365)。

几个动作:

- `Initiate_ReadShared_Miss`:分配 TBE,按 DMT/DCT 选择
  `SendReadNoSnpDMT`、`SendReadShared` 或 `SendCompData`;
- `Initiate_ReadShared_Hit`:
  - 命中缓存时 `SendCompData` + `WaitCompAck`;
  - 命中 upstream 时,如果 `use_DCT`,发送 `SnpSharedFwdToOwner`;
- `Initiate_ReadUnique_Miss`:写 miss,发 `ReadUnique`/`ReadNoSnp`,
  等待 `CompAck`;
- `Initiate_InvalidationSnoop`:处理 `SnpUnique`/`SnpUniqueFwd`/
  `SnpCleanInvalid`;
- `Initiate_SnpShared`:处理 `SnpShared`/`SnpSharedFwd`,
  根据 owner/sharer 发送 `SnpShared` 或 `SnpOnce`。

对应代码:
[`CHI-cache-actions.sm:459-516`](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm#L459-L516),
[`CHI-cache-actions.sm:616-704`](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm#L616-L704),
[`CHI-cache-actions.sm:1427-1456`](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm#L1427-L1456),
[`CHI-cache-actions.sm:1920-1970`](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm#L1920-L1970)。

`CHI-cache-transitions.sm` 则把状态/事件映射到动作:
例如 `I --ReadShared--> BUSY_BLKD` 走 `Initiate_ReadShared_Miss`;
`{UD,SD,UC,SC} --ReadShared--> BUSY_BLKD` 走 `Initiate_ReadShared_Hit`;
`{UD_RU,UC_RU,RU,RSD,RUSD} --ReadShared--> BUSY_BLKD` 走
`Initiate_ReadShared_HitUpstream`
([`CHI-cache-transitions.sm:182-224`](../src/mem/ruby/protocol/chi/CHI-cache-transitions.sm#L182-L224))。

### 9.3 运行时 CHI 例子

运行临时配置:

```bash
build/ARM/gem5.opt --debug-flags=RubySlicc,RubyNetwork,ProtocolTrace \
  --debug-file=/tmp/chi_hello.log /tmp/chi_hello.py
```

配置:ARM `SimpleBoard` + `PrivateL1CacheHierarchy` + 2 核
`TimingSimpleCPU` + 32MiB `SingleChannelDDR3_1600`,运行 32 位 ARM `hello`。

关键统计:

```text
simTicks     25,468,173
simInsts          5,267
DRAM 读请求        351
```

日志中的一致性消息计数:

```text
ReadShared     1705
ReadUnique      215
SnpShared       297
SnpSharedFwd    231
CompAck        2688
CompData       2370
ReadNoSnp      1755
```

一个非常典型的地址 `0x140` 的 snoop-forward 过程:

```text
Cache-2(icache) 发 ReadShared
HNF directory 查到 owner
HNF 发 SnpSharedFwd 给 owner Cache-2
owner 状态 UC -> BUSY_BLKD,执行 DataArrayRead
owner 发送 CompData_SC 给请求者
owner 发送 SnpResp_SC_Fwded_SC 给 HNF
owner 最终 BUSY_BLKD -> SC
```

日志片段:

```text
73926: Cache AllocSnoop UC>UC [0x140]
73926: Cache SnpSharedFwd UC>BUSY_BLKD [0x140]
74259: Cache SnpSharedPipe BUSY_BLKD>BUSY_BLKD [0x140]
74592: Cache SendSnpSharedFwdCompData BUSY_BLKD>BUSY_BLKD [0x140]
74925: Cache Final BUSY_BLKD>SC [0x140]
74925: CHIDataMsg type = CompData_SC responder = Cache-2
```

对应源码动作:

- `Initiate_SnpShared` 决定发送 `SnpSharedFwdCompData`;
- `Initiate_SnpShared` 最后 `tbe.dataToBeSharedClean := true`
  ([`CHI-cache-actions.sm:1427-1456`](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm#L1427-L1456));
- 状态机从 `UC` 过渡到 `SC`。

这说明 Ruby/CHI 的核心是:

- HNF 作为目录知道 owner/sharer;
- 请求通过 `ReadShared`/`ReadUnique` 进入;
- snoop 通过 `SnpShared`/`SnpSharedFwd` 定向发给 owner;
- owner 用 `CompData`/`SnpResp` 提供数据和更新目录;
- `CompAck` 完成事务。

和 classic snooping 的对比:

| 维度 | Classic Snooping | Ruby/CHI |
| --- | --- | --- |
| 请求广播 | XBar 广播 snoop(可被 SnoopFilter 缩小) | HNF 按目录定向 snoop |
| owner 发现 | snoop 命中缓存 | `dir_owner` / `dir_sharers` |
| 数据转发 | `pkt->cacheResponding()` + `Cache::handleSnoop` | DCT/DMT,`SnpSharedFwd` + `CompData` |
| 事务状态 | 隐式分布在 MSHR/块状态/写缓冲 | 显式 TBE + `BUSY_INTR/BUSY_BLKD` |
| 顺序控制 | MSHR `deferredTargets`/`order` | CHI hazard、`CompAck`、TBE 状态 |
| 适用场景 | 中小规模 bus/XBar,易实现 | 大核数、目录式、可扩展 |

---

## 10. ARM 实测:Classic snooping 运行打印

### 10.1 运行命令

```bash
build/ARM/gem5.opt \
  --debug-flags=Cache,SnoopFilter,CoherentXBar \
  --debug-file=/tmp/coh_hello.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  > /tmp/coh_hello.out 2>&1
```

日志规模:`159,795` 行。

### 10.2 关键事件统计

```text
snoop hit for                130
  ReadCleanReq  E->S          56
  ReadCleanReq  S->S           4
  ReadSharedReq S->S          70
createMissPacket: ReadCleanReq  3077
createMissPacket: ReadSharedReq  480
createMissPacket: ReadExReq      394
WritebackDirty                    14
WritebackClean                  1221
snoop_filter: lookupRequest    11115
snoop_filter: updateResponse   10494
forwardTiming                   3524
```

注意这个 `hello` 是 4 个独立进程,不是共享同一物理页的线程;
但 L1I/L1D 属于同一个一致性域,共享 L2 也在同一个 `CoherentXBar` 下,
因此仍然会看到大量 snoop 和 cache-to-cache 交互。
这不影响理解协议,只是说明"跨核共享写"并不是 snoop 的唯一来源。
这 130 次 snoop hit 不能当作"多核共享脏数据"的完整覆盖:
若要观察 `M` 状态的 dirty snoop 和跨核 invalidation,需要让多个
活跃 core 真正共享同一物理页(例如多线程 / m5threads workload)。

### 10.3 一个 snoop hit 的日志

```text
83500: cpus0.icache: handleSnoop: snoop hit for ReadSharedReq [140:17f],
       old state is state: 4 (S) writable: 0 readable: 1 dirty: 0 ...
85000: cpus0.icache: handleSnoop: snoop hit for ReadCleanReq [c4c0:c4ff],
       old state is state: 6 (E) writable: 1 readable: 1 dirty: 0 ...
```

解释:

- `state: 4 (S)` 命中 `ReadSharedReq`:块是 shared、不 dirty,
  不负责提供数据,只设置 `hasSharers`/保持共享;
- `state: 6 (E)` 命中 `ReadCleanReq`:块是 exclusive、不 dirty,
  同样不提供数据,但会从 `E` 降级到 `S`(清 `WritableBit`);
- 如果块是 `M`(writable+dirty),则会设置 `cacheResponding` 并返回数据,
  XBar 在 `sinkPacket` 中阻止内存重复返回。

### 10.4 运行时 snoop filter 统计

```text
toL2Bus.snoop_filter.totRequests       1975
toL2Bus.snoop_filter.hitSingleRequests  307
toL2Bus.snoop_filter.hitMultiRequests    44
membus.snoop_filter.totRequests        1730
membus.snoop_filter.hitSingleRequests   138
membus.snoop_filter.hitMultiRequests      0
```

说明 `SnoopFilter` 确实在缩小广播范围;但它只是"优化/过滤",
不是正确性的唯一来源。若关闭 snoop filter,协议仍然可以通过全广播正确工作。

---

## 11. ARM 实测:CHI 的 L1I/L1D snoop-forward

运行:

```bash
build/ARM/gem5.opt \
  --debug-flags=RubySlicc,RubyNetwork,ProtocolTrace \
  --debug-file=/tmp/chi_hello.log \
  /tmp/chi_hello.py
```

配置是 `SimpleBoard` + `PrivateL1CacheHierarchy` + 2 核 ARM
`TimingSimpleCPU` + 32MiB `SingleChannelDDR3_1600`,运行同一个
`/tmp/chi_hello.py` 里的 32 位 ARM `hello`。

结果:

```text
simTicks 25,468,173
simInsts 5,267
Hello world!
```

注意:配置虽然创建了 2 个 CHI core cluster,但这是一个单线程 SE
workload;`Process::initState()` 只激活 `contextIds[0]` 对应的上下文
([`src/sim/process.cc:288-298`](../src/sim/process.cc#L288-L298)),
统计里 `core_clusters1` 的 demand load/store 为 0。
因此下面 `0x140` 的 `SnpSharedFwd` 实际是 **core0 的 L1I/L1D 之间**
通过 HNF 的 snoop-forward,不是跨核共享数据。
它仍能完整展示 CHI 的 snoop-forward 消息流和状态机,
但不要把它当作双核 dirty 数据竞争实验。

CHI 日志中的典型事件:

```text
ReadShared   1705
ReadUnique    215
SnpShared     297
SnpSharedFwd  231
CompAck      2688
CompData     2370
```

对地址 `0x140`:

```text
73926: Cache AllocSnoop UC>UC [0x140]
73926: Cache SnpSharedFwd UC>BUSY_BLKD [0x140]
74259: Cache SnpSharedPipe BUSY_BLKD>BUSY_BLKD [0x140]
74592: Cache SendSnpSharedFwdCompData BUSY_BLKD>BUSY_BLKD [0x140]
74925: Cache Final BUSY_BLKD>SC [0x140]
74925: CHIDataMsg type = CompData_SC responder = Cache-2
```

这段日志非常清楚地展示了 CHI 的"数据转发"路径:

1. `Cache-2` 是 owner,状态 `UC`;
2. 收到 `SnpSharedFwd` 后进入 `BUSY_BLKD`;
3. 读数据数组并发送 `CompData_SC`;
4. 同时向 HNF 发 `SnpResp_SC_Fwded_SC`;
5. 状态最终从 `UC` 变成 `SC`。

与 classic 的对比:

- classic 里,其他 cache 的 `handleSnoop` 直接改 tag 状态并
  `doTimingSupplyResponse`;
- CHI 里,状态变化和消息由 SLICC 生成的状态机驱动,
  HNF 通过目录知道该发给谁,不靠全广播。

---

## 12. gdb 与 clangd LSP 证据

### 12.1 gdb:命中 `Cache::handleSnoop`

```bash
gdb -q -batch \
  -ex "break 'gem5::Cache::handleSnoop(gem5::Packet*, gem5::CacheBlk*, bool, bool, bool)'" \
  -ex 'run configs/example/arm/starter_se.py --cpu o3 --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 10' -ex 'p blk->coherence' \
  --args build/ARM/gem5.opt
```

实际栈:

```text
#0 gem5::Cache::handleSnoop(...) at src/mem/cache/cache.cc:1049
#1 gem5::Cache::recvTimingSnoopReq(...) at src/mem/cache/cache.cc:1372
#2 gem5::ResponsePort::sendTimingSnoopReq(...) at src/mem/port.hh:478
#3 gem5::CoherentXBar::forwardTiming(...) at src/mem/coherent_xbar.cc:718
#4 gem5::CoherentXBar::recvTimingReq(...) at src/mem/coherent_xbar.cc:242
#5 gem5::RequestPort::sendTimingReq(...) at src/mem/port.hh:607
#6 gem5::BaseCache::sendMSHRQueuePacket(...) at src/mem/cache/base.cc:1990
#7 gem5::BaseCache::CacheReqPacketQueue::sendDeferredPacket(...)
```

关键值:

```text
is_timing = true
is_deferred = false
pending_inval = false
blk->coherence = 4    # 0x04 = ReadableBit = S 状态
```

这说明 snoop 是从另一个 cache 的 miss 请求经由 `CoherentXBar::forwardTiming`
同步广播过来的,并且 `handleSnoop` 中拿到的 block 状态是 `S`。

### 12.2 clangd / LSP 查询

实际使用过的查询:

```bash
lsp hover --file src/mem/cache/cache_blk.hh --line 78 --symbol CoherenceBits
lsp references --file src/mem/cache/cache.cc --line 1047 --symbol handleSnoop
lsp hover --file src/mem/cache/cache.cc --line 1047 --symbol handleSnoop
lsp references --file src/mem/coherent_xbar.cc --line 149 --symbol recvTimingReq
lsp definition --file src/mem/cache/base.cc --line 1146 --symbol satisfyRequest
```

LSP 结果确认:

- `CoherenceBits` 的注释说明 valid 不在枚举中,属于 `TaggedEntry`;
- `handleSnoop` 的引用点包括:
  - `Cache::recvTimingSnoopReq` 正常 snoop 路径
    ([`cache.cc:1372`](../src/mem/cache/cache.cc#L1372));
  - `MSHR` 处理被延迟 snoop 后回调
    ([`cache.cc:934`](../src/mem/cache/cache.cc#L934));
  - `recvAtomicSnoop` 原子模式路径
    ([`cache.cc:1389`](../src/mem/cache/cache.cc#L1389));
- `handleFill` / `satisfyRequest` 等函数覆盖了 fill 和 write hit 的状态更新。

---

## 13. 容易误解的点

### 13.1 `CacheBlk` 不是显式 MESI 状态机

它不是 enum `M/E/S/I` 加上一个 switch,而是:

- `TaggedEntry::valid`;
- `ReadableBit`;
- `WritableBit`;
- `DirtyBit`;

不同函数分别负责置位/清位。`print()` 只是方便调试把三个 bit
映射成 MOESI 字母。这样做的好处是容易支持 transient 状态
(比如 valid 但 not readable 的 upgrade miss),坏处是阅读时
要同时看多个修改点。

### 13.2 "有 block"不等于"能提供数据"

`handleSnoop` 中的 `respond` 条件是:

```cpp
blk->isSet(CacheBlk::DirtyBit) && pkt->needsResponse()
```

也就是说:

- `S`/`E` 命中 snoop 时通常不提供数据,只更新 `hasSharers`/降级;
- 只有 `M`/`O`(DirtyBit=1) 才能直接返回数据;
- 如果 snoop 是 clean 请求,`pkt->needsResponse()` 可能为假,
  此时只写回 dirty 数据但不作为普通响应。

### 13.3 `cacheResponding` 是去重关键

一个 cache 在 `handleSnoop` 中设置 `cacheResponding` 后:

- XBar 知道已经有 cache 承担数据返回;
- `sinkPacket` 可能直接把请求 sink 掉,不让内存再返回;
- 如果请求 needs writable 且响应者只有 Shared 数据,XBar 还要继续
  向下转发,因为共享副本不能提供写权限。

### 13.4 MSHR 不只是"miss 表"

MSHR 还承担一致性顺序:

- `targets` / `deferredTargets` 区分现在能服务和要等待的请求;
- `postInvalidate` / `postDowngrade` 记录 fill 后的额外动作;
- `handleSnoop` 处理"请求还没发出/还在下游 buffer"的 snoop;
- `serviceMSHRTargets` 在 fill 后按顺序满足来自 CPU 和 snoop 的 target。

因此,阅读 classic 一致性时不能只看 `Cache::handleSnoop`,
必须同时看 `Cache::recvTimingSnoopReq` 和 `MSHR::handleSnoop`。

### 13.5 Writeback buffer 也是缓存的一部分

一个块被替换后,数据可能还在 write buffer 中。
`recvTimingSnoopReq` 专门检查 `writeBuffer.findMatch(...)`,
否则 snoop 会以为该 line 不存在,返回 stale 数据。
这也是为什么 `WritebackDirty` / `WriteClean` 不是"普通内存写",
而是一致性协议的一部分。

### 13.6 单线程 SE 不会自动让多个 core 共享物理页

`SimpleBoard.set_se_binary_workload()` 会把同一个 `Process` 对象赋给
所有 core([`src/python/gem5/components/boards/se_binary_workload.py:292-295`](../src/python/gem5/components/boards/se_binary_workload.py#L292-L295)),
但 SE 模式下单线程程序的 `Process::initState()` 只激活
`contextIds[0]`([`src/sim/process.cc:288-298`](../src/sim/process.cc#L288-L298)),
其他 core 的线程上下文不会自动开始执行。
用 `SimpleBoard + PrivateL1SharedL2CacheHierarchy + 4 核` 跑单线程
`/tmp/arm_memtest` 实测时,`l1dcaches0..3` 都存在,但只有
`l1dcaches0` 产生访问,`l1dcaches1..3` 的 demand load/store 为 0。

因此:

- `starter_se.py` 的 4 个 CPU 各有独立 `Process`,4 核都活跃,但物理页不共享;
- `SimpleBoard` 的 4 个 CPU 共用同一个 `Process`,但单线程程序只有 core0
  活跃,也不会自动形成跨核共享脏数据;
- 真正的跨核写共享需要多线程/m5threads 之类的 workload 主动创建线程上下文,
  或者由测试配置显式映射共享物理内存。

### 13.7 Classic 和 CHI 不要混在一起读

当前 ARM build 同时编了 classic cache 和 Ruby/CHI:

- `starter_se.py` 默认走 classic cache + `CoherentXBar`;
- `SimpleBoard + PrivateL1CacheHierarchy` + `--protocol CHI` 走 Ruby/CHI;
- classic 的 `CacheBlk` bit 状态不参与 CHI 状态机;
- CHI 的 `SC/UC/SD/UD` 也不使用 `CacheBlk::CoherenceBits`。

读源码时先确认配置里 `cache_hierarchy` 是什么,否则很容易把
`Cache::handleSnoop` 和 `CHI-cache-actions.sm` 当成同一套代码。

---

## 14. 复现实验命令

### 14.1 Classic 4 核 ARM 日志

```bash
build/ARM/gem5.opt \
  --debug-flags=Cache,SnoopFilter,CoherentXBar \
  --debug-file=/tmp/coh_hello.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello
```

### 14.2 Classic 统计

```bash
build/ARM/gem5.opt \
  -d /tmp/coh_hello_stats \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 4 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello \
  tests/test-progs/hello/bin/arm/linux/hello

rg -n 'snoop_filter|snoopFanout|snoops' \
  /tmp/coh_hello_stats/stats.txt
```

### 14.3 Classic gdb

```bash
gdb -q -batch \
  -ex "break 'gem5::Cache::handleSnoop(gem5::Packet*, gem5::CacheBlk*, bool, bool, bool)'" \
  -ex 'run configs/example/arm/starter_se.py --cpu o3 --num-cores 4 --mem-channels 1 ...' \
  -ex 'bt 10' \
  -ex 'p blk->coherence' \
  --args build/ARM/gem5.opt
```

### 14.4 CHI 2 核 ARM

```bash
build/ARM/gem5.opt \
  --debug-flags=RubySlicc,RubyNetwork,ProtocolTrace \
  --debug-file=/tmp/chi_hello.log \
  /tmp/chi_hello.py
```

`/tmp/chi_hello.py` 的核心配置:

```python
import os
from gem5.coherence_protocol import CoherenceProtocol
from gem5.components.boards.simple_board import SimpleBoard
from gem5.components.cachehierarchies.chi.private_l1_cache_hierarchy import (
    PrivateL1CacheHierarchy,
)
from gem5.components.memory import SingleChannelDDR3_1600
from gem5.components.processors.cpu_types import CPUTypes
from gem5.components.processors.simple_processor import SimpleProcessor
from gem5.isas import ISA
from gem5.resources.resource import BinaryResource
from gem5.simulate.simulator import Simulator
from gem5.utils.requires import requires

requires(
    isa_required=ISA.ARM,
    coherence_protocol_required=CoherenceProtocol.CHI,
)

cache_hierarchy = PrivateL1CacheHierarchy(size="512KiB", assoc=8)
memory = SingleChannelDDR3_1600(size="32MiB")
processor = SimpleProcessor(
    cpu_type=CPUTypes.TIMING,
    isa=ISA.ARM,
    num_cores=2,
)
board = SimpleBoard(
    clk_freq="3GHz",
    processor=processor,
    memory=memory,
    cache_hierarchy=cache_hierarchy,
)
board.set_se_binary_workload(
    binary=BinaryResource(
        local_path=os.path.abspath(
            "tests/test-progs/hello/bin/arm/linux/hello"
        )
    )
)
Simulator(board=board).run()
```

(具体 path 以本机仓库位置为准。研究源码时,CHI 状态机位于
`src/mem/ruby/protocol/chi/CHI-cache.sm`、`CHI-cache-actions.sm`、
`CHI-cache-transitions.sm`。)

---

## 15. 代码索引

| 主题 | 文件 | 关键行 |
| --- | --- | --- |
| CacheBlk 状态位 | [`src/mem/cache/cache_blk.hh`](../src/mem/cache/cache_blk.hh) | `78-94` |
| MOESI 打印映射 | [`src/mem/cache/cache_blk.hh`](../src/mem/cache/cache_blk.hh) | `365-413` |
| 请求入口 | [`src/mem/cache/base.cc`](../src/mem/cache/base.cc) | `275-690` |
| 生成 miss 命令 | [`src/mem/cache/cache.cc`](../src/mem/cache/cache.cc) | `493-575` |
| MSHR target 服务 | [`src/mem/cache/cache.cc`](../src/mem/cache/cache.cc) | `700-830` |
| handleSnoop | [`src/mem/cache/cache.cc`](../src/mem/cache/cache.cc) | `1047-1259` |
| recvTimingSnoopReq | [`src/mem/cache/cache.cc`](../src/mem/cache/cache.cc) | `1263-1379` |
| fill 状态设置 | [`src/mem/cache/base.cc`](../src/mem/cache/base.cc) | `1571-1663` |
| 写命中置 dirty | [`src/mem/cache/base.cc`](../src/mem/cache/base.cc) | `1196-1210` |
| MSHR handleSnoop | [`src/mem/cache/mshr.cc`](../src/mem/cache/mshr.cc) | `420-560` |
| SnoopFilter | [`src/mem/snoop_filter.hh`](../src/mem/snoop_filter.hh) | `60-180` |
| SnoopFilter 实现 | [`src/mem/snoop_filter.cc`](../src/mem/snoop_filter.cc) | `全文件` |
| XBar 请求/snoop | [`src/mem/coherent_xbar.cc`](../src/mem/coherent_xbar.cc) | `148-355` |
| sink/forward | [`src/mem/coherent_xbar.cc`](../src/mem/coherent_xbar.cc) | `1087-1123` |
| CHI 状态 | [`src/mem/ruby/protocol/chi/CHI-cache.sm`](../src/mem/ruby/protocol/chi/CHI-cache.sm) | `231-365` |
| CHI 动作 | [`src/mem/ruby/protocol/chi/CHI-cache-actions.sm`](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm) | `459-704`, `1427-1456`, `1920-1970` |
| CHI 转移 | [`src/mem/ruby/protocol/chi/CHI-cache-transitions.sm`](../src/mem/ruby/protocol/chi/CHI-cache-transitions.sm) | `182-224` |
| CHI 配置 | [`configs/ruby/CHI.py`](../configs/ruby/CHI.py) | `全文件` |
| CHI 节点生成 | [`configs/ruby/CHI_config.py`](../configs/ruby/CHI_config.py) | `全文件` |
| 总线仲裁 | [`notes/gem5总线仲裁.md`](gem5总线仲裁.md) | — |
| 路由 | [`notes/gem5总线路由.md`](gem5总线路由.md) | — |
| 主存控制器 | [`notes/gem5主存控制器.md`](gem5主存控制器.md) | — |
