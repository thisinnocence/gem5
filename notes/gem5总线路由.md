# gem5 总线路由：物理地址到目标设备

源码基线：`a7c8753b3d`。

构建配置：`build/ARM/gem5.opt`，`build/ARM/gem5.build/config` 中
`RUBY=y`、`USE_MULTIPLE_PROTOCOLS=y`、`PROTOCOL="CHI"`、
`RUBY_PROTOCOL_CHI=y`。

本文结合以下证据整理：

- 代码静态阅读 + clangd（`lsp definition/references/hover`）；
- `build/ARM/gem5.opt` 运行 `AddrRanges/CoherentXBar/RubySlicc/RubyNetwork/ProtocolTrace` 调试日志；
- `gdb` 断点抓取的运行时调用栈。

先给出结论：

| 路径 | 路由依据 | 查表结构 | 输出 |
| --- | --- | --- | --- |
| Classic / XBar（AXI 风格互连） | `Packet` 的物理地址区间 | `AddrRangeMap<PortID, 3> portMap` | 出端口 `PortID` |
| Ruby / CHI 协议层 | 物理地址 | 控制器本地 `downstreamAddrMap` | 目标 `MachineID` |
| Ruby / CHI 网络层 | 目标 `MachineID` / `NodeID` | 交换机 `NetDest` 路由表 | 下一跳链路 / 虚拟网络 |

注意：当前源码树里没有独立的 AXI 协议模型；`src/arch/arm/fastmodel/amba_*_bridge.hh`
只是 FastModel AMBA-PV 到 TLM 的桥。AXI 风格互连在 gem5 中由
`NoncoherentXBar` / `CoherentXBar`（`SystemXBar`、`L2XBar` 等）承担。

## 1. Classic / XBar：Packet 地址区间 -> PortID

### 1.1 核心数据结构

`BaseXBar` 定义在 [xbar.hh](../src/mem/xbar.hh)：

```cpp
// src/mem/xbar.hh:319
AddrRangeMap<PortID, 3> portMap;

// src/mem/xbar.hh:327
std::unordered_map<RequestPtr, PortID> routeTo;

// src/mem/xbar.hh:330
AddrRangeList xbarRanges;
AddrRange defaultRange;   // src/mem/xbar.hh:332
```

clangd hover 的类型确认：

```text
field `portMap`
Type: AddrRangeMap<PortID, 3> (aka AddrRangeMap<short, 3>)
Size: 72 bytes

field `downstreamAddrMap`   // AbstractController，后文 CHI 部分
Type: std::unordered_map<MachineType, AddrRangeMap<MachineID, 3>>
```

`AddrRangeMap` 用 `std::map<AddrRange, V>` 实现 interval tree
（[addr_range_map.hh:62](../src/base/addr_range_map.hh#L62)）：
`contains(AddrRange)` 查找包含输入区间的表项；`insert()` 在区间重叠时返回
`end()`。`AddrRange` 的运行时布局可以从 gdb 看到：

```text
addr_range = {
  _start = 4223680,   // 0x4072c0
  _end   = 4223681,
  masks  = {},
  intlvMatch = 0
}
```

### 1.2 初始化：下游端口上报地址范围，建立 portMap

每个连接在 crossbar `mem_side_ports` 上的设备实现 `getAddrRanges()`。

[BaseXBar::recvRangeChange](../src/mem/xbar.cc#L374) 收到某个端口上报的范围：

```text
recvRangeChange(mem_side_port_id)
  gotAddrRanges[port_id] = true
  if (useDefaultRange) defaultRange = ranges.front()
  else:
    memSidePorts[port_id]->getAddrRanges()
    for r in ranges:
      portMap.insert(r, mem_side_port_id)
      if conflict -> fatal("two ports responding within range ...")
  if all ports reported:
    merge interleaved ranges -> xbarRanges
    sendRangeChange() upstream
```

关键代码位置：

- 填充 `portMap`：[xbar.cc:428-444](../src/mem/xbar.cc#L428)
- 重叠检查：`portMap.insert(...) == portMap.end()` 后取
  `portMap.intersects(r)` 直接 `fatal`（[xbar.cc:434-442](../src/mem/xbar.cc#L434)）
- 合并 interleaved ranges 得到 `xbarRanges`：
  [xbar.cc:449-531](../src/mem/xbar.cc#L449)
- 向上游 `sendRangeChange()`：[xbar.cc:530](../src/mem/xbar.cc#L530)

实际运行日志（两个 `SimpleMemory`，范围分别是 `[0:0x200000]` 和
`[0x200000:0x800000]`）：

```text
0: system.membus: Received range change from cpu_side_ports system.mem0.port
0: system.membus: Adding range [0:0x200000] for id 0
0: system.membus: Received range change from cpu_side_ports system.mem1.port
0: system.membus: Got address ranges from all responders
0: system.membus: Adding range [0x200000:0x800000] for id 1
0: system.membus: Aggregating address ranges
0: system.membus: -- Adding range [0:0x200000]
0: system.membus: -- Adding range [0x200000:0x800000]
```

### 1.3 请求路由：findPort 查物理地址区间

请求进入 `CoherentXBar::recvTimingReq`
（[coherent_xbar.cc:149](../src/mem/coherent_xbar.cc#L149)）或
`NoncoherentXBar::recvTimingReq`
（[noncoherent_xbar.cc:102](../src/mem/noncoherent_xbar.cc#L102)），
在转发前调用：

```cpp
// src/mem/coherent_xbar.cc:162
PortID mem_side_port_id = findPort(pkt);
```

`findPort(PacketPtr)` 是一个 inline 包装，取 `pkt->getAddrRange()`，再调用
`BaseXBar::findPort(AddrRange, PacketPtr)`
（[xbar.hh:353-356](../src/mem/xbar.hh#L353)、
[xbar.cc:334](../src/mem/xbar.cc#L334)）：

```cpp
auto i = portMap.contains(addr_range);
if (i != portMap.end())
    return i->second;              // 命中，返回出端口

if (useDefaultRange) {
    if (addr_range.isSubset(defaultRange))
        return defaultPortID;
} else if (defaultPortID != InvalidPortID) {
    return defaultPortID;
}

fatal("Unable to find destination for %s on %s\n", ...);
```

这里的 `pkt->getAddrRange()` 就是地址翻译后的物理地址 + 长度。
所以“按物理地址分发”发生在 interval tree 的 `contains()` 上。

用 `MemTest` 让两个区域都有请求：

- `base_addr_1 = 0x100000`，落在 `mem0`（`[0:0x200000]`）；
- `base_addr_2 = 0x400000`，落在 `mem1`（`[0x200000:0x800000]`）。

调试日志：

```text
0: system.membus: recvTimingReq: src system.membus.cpu_side_port[0] packet ReadReq [4072c0:4072c0]
0: system.membus: forwardTiming for ReadReq [4072c0:4072c0]
38000: system.membus: recvTimingResp: src system.membus.mem_side_port[1] packet ReadResp [4072c0:4072c0]

200000: system.membus: recvTimingReq: src system.membus.cpu_side_port[0] packet ReadReq [109540:109540]
200000: system.membus: forwardTiming for ReadReq [109540:109540]
238000: system.membus: recvTimingResp: src system.membus.mem_side_port[0] packet ReadResp [109540:109540]
```

`0x4072c0 >= 0x200000`，落到 `mem_side_port[1]`；
`0x109540 < 0x200000`，落到 `mem_side_port[0]`。
本次 100 个 load 的完整 trace 中：

- `mem_side_port[0]` 响应 74 次；
- `mem_side_port[1]` 响应 92 次。

gdb 断点 `BaseXBar::findPort(AddrRange, Packet*)` 抓到的调用栈：

```text
#0 gem5::BaseXBar::findPort(this=..., addr_range=..., pkt=...)
     at src/mem/xbar.cc:335
#1 gem5::BaseXBar::findPort(this=..., pkt=...) at src/mem/xbar.hh:355
#2 gem5::CoherentXBar::recvTimingReq(this=..., pkt=..., cpu_side_port_id=0)
     at src/mem/coherent_xbar.cc:162
#3 gem5::RequestPort::sendTimingReq(...) at src/mem/port.hh:607
#4 gem5::MemTest::sendPkt(...) at src/cpu/testers/memtest/memtest.cc:75
#5 gem5::MemTest::tick(...) at src/cpu/testers/memtest/memtest.cc:347
```

两次断点命中的参数：

```text
HIT 1: addr_range._start = 4223680  (0x4072c0), _end = 4223681
HIT 2: addr_range._start = 1086784  (0x109540), _end = 1086785
```

### 1.4 响应：routeTo 按 Request 指针回源

请求转发成功后，crossbar 记录“这个 `Request` 是从哪个 CPU-side 端口来的”：

```cpp
// src/mem/coherent_xbar.cc:343-344
assert(routeTo.find(pkt->req) == routeTo.end());
routeTo[pkt->req] = cpu_side_port_id;
```

响应从内存侧返回时，不再查地址，而是用同一个 `RequestPtr` 查回源端口：

```cpp
// src/mem/coherent_xbar.cc:447-497
CoherentXBar::recvTimingResp(PacketPtr pkt, PortID mem_side_port_id)
{
    const auto route_lookup = routeTo.find(pkt->req);
    assert(route_lookup != routeTo.end());
    const PortID cpu_side_port_id = route_lookup->second;
    ...
    cpuSidePorts[cpu_side_port_id]->schedTimingResp(pkt, ...);
    routeTo.erase(route_lookup);
}
```

`NoncoherentXBar` 同样使用 `routeTo`：
[noncoherent_xbar.cc:165-166](../src/mem/noncoherent_xbar.cc#L165)、
[noncoherent_xbar.cc:186](../src/mem/noncoherent_xbar.cc#L186)、
[noncoherent_xbar.cc:225](../src/mem/noncoherent_xbar.cc#L225)。

`CoherentXBar` 额外处理一致性 snoop：

- 普通请求在转发前广播给所有 snooping CPU-side 端口，或用
  `SnoopFilter` 筛选目标（
  [coherent_xbar.cc:199-240](../src/mem/coherent_xbar.cc#L199)）；
- 需要 snoop 响应时，把 `routeTo[pkt->req]` 记成发起请求的端口；
- snoop 响应回到 `recvTimingSnoopResp` 时同样通过 `routeTo` /
  `outstandingSnoop` 找到原请求者
  （[coherent_xbar.cc:576](../src/mem/coherent_xbar.cc#L576)）。

### 1.5 层次互连与 default range

- `xbarRanges` 是所有下游区间的并集；若下游存在 interleaved range，
  `recvRangeChange` 会把可合并的区间合并后再加入 `xbarRanges`，然后
  调用 `sendRangeChange()` 通知更上游的交叉开关。
- `default` 端口配合 `use_default_range` 构成两级查找：先查精确映射，
  再查默认范围（[xbar.cc:346-357](../src/mem/xbar.cc#L346)），常用于
  PCI 等局部 xbar。

## 2. CHI / Ruby：地址区间 -> MachineID -> NetDest -> NoC

CHI 走 Ruby，路由拆成两层：

1. **协议层**：控制器根据物理地址查本地 `downstreamAddrMap`，得到目标
   `MachineID`，写进消息的 `NetDest`；
2. **网络层**：NoC 只按目标 `NodeID` 转发，不再看地址。

### 2.1 本次实验的 CHI 拓扑与 MachineID

使用 `PrivateL1CacheHierarchy` + `SimpleBoard`，1 核 ARM
`TimingSimpleCPU`、32MiB `SingleChannelDDR3_1600`。生成的 `config.ini`
中控制器如下：

| 组件 | 类型 | version | 关键参数 |
| --- | --- | --- | --- |
| `board.cache_hierarchy.directory` | `CHI_Cache_Controller` | 0 | `is_HN=true`，`downstream_destinations=memory_controllers` |
| `board.cache_hierarchy.core_clusters.dcache` | `CHI_Cache_Controller` | 1 | `is_HN=false`，`downstream_destinations=directory` |
| `board.cache_hierarchy.core_clusters.icache` | `CHI_Cache_Controller` | 2 | `is_HN=false`，`downstream_destinations=directory` |
| `board.cache_hierarchy.memory_controllers` | `CHI_Memory_Controller` | 0 | `addr_ranges=0:33554432`（32MiB） |

因此日志中看到的 `MachineID`：

- `Cache-0` = HNF / directory；
- `Cache-1` = L1 dcache；
- `Cache-2` = L1 icache；
- `Memory-0` = SNF / memory controller。

`MachineID` 结构是 `{MachineType type; NodeID num;}`，打印为
`类型-编号`（[MachineID.hh:47-72](../src/mem/ruby/common/MachineID.hh#L47)）。

### 2.2 核心数据结构

[AbstractController.hh:482-484](../src/mem/ruby/slicc_interface/AbstractController.hh#L482)：

```cpp
std::unordered_map<MachineType, AddrRangeMap<MachineID, 3>>
  downstreamAddrMap;

NetDest downstreamDestinations;
NetDest upstreamDestinations;
```

- `downstreamAddrMap`：按下游控制器类型分类的“地址区间 -> MachineID”
  表，每个控制器各自维护一份；
- `downstreamDestinations`：`NetDest` 位图，表示所有可达下游节点，用于
  `allDownstreamDest()`、广播等；
- [Network.hh:180](../src/mem/ruby/network/Network.hh#L180) 的全局表：

```cpp
struct AddrMapNode {
    NodeID id;
    AddrRangeList ranges;
};
std::unordered_multimap<MachineType, AddrMapNode> addrMap;
```

- 消息的 `Destination` 是 `NetDest`，本质是按 `MachineType` 分段的
  `MachineID` 位图（[NetDest.hh:47](../src/mem/ruby/common/NetDest.hh#L47)），
  支持单播和多播/广播 snoop；
- 网络交换机侧：
  - `WeightBased::m_links[].m_routing_entry` 是 `NetDest`
    （[WeightBased.hh:76](../src/mem/ruby/network/simple/routing/WeightBased.hh#L76)）；
  - 运行时 `WeightBased::findRoute` 对消息 `Destination` 和每条链路
    `m_routing_entry` 做交集/AND 拆包
    （[WeightBased.cc:107-127](../src/mem/ruby/network/simple/routing/WeightBased.cc#L107)）。

### 2.3 配置阶段：给下游控制器分配地址区间

#### 多 HNF 的地址交错（完整 CHI 配置）

`configs/ruby/CHI.py:164` 调用：

```python
CHI_HNF.createAddrRanges(sysranges, system.cache_line_size.value, hnf_list)
```

`CHI_HNF.createAddrRanges`
（[CHI_config.py:636](../configs/ruby/CHI_config.py#L636)）按 cache line +
HNF 数量生成交错区间：

```python
block_size_bits = log2(cache_line_size)
llc_bits        = log2(len(hnfs))
numa_bit        = block_size_bits + llc_bits - 1
AddrRange(r.start, size=r.size(),
          intlvHighBit=numa_bit, intlvBits=llc_bits, intlvMatch=i)
```

即地址在低位 cache line bit 之上按 `llc_bits` 交错到不同 HNF。
每个 HNF 构造时把该区间写入 `CHI_HNFController.addr_ranges`
（[CHI_config.py:669](../configs/ruby/CHI_config.py#L669)）。

随后 `configs/ruby/CHI.py:222-229` 设置下游关系：

```python
for rnf in ruby_system.rnf:
    rnf.setDownstream(hnf_dests)       # RNF/RNI -> 所有 HNF
...
for hnf in ruby_system.hnf:
    hnf.setDownstream(mem_dests)       # HNF -> 所有 SNF(memory)
```

`setDownstream` 写入参数 `downstream_destinations`
（[CHI_config.py:160-165](../configs/ruby/CHI_config.py#L160)）。

#### stdlib 单目录配置

在本文运行的 `PrivateL1CacheHierarchy` 中只有一个 HNF directory，其
`addr_ranges` 为全地址范围；memory controller 的 `addr_ranges` 是
内存系统范围 `0:32MiB`。L1 的 `downstream_destinations` 指向
directory，directory 的 `downstream_destinations` 指向 memory controller
（见 [private_l1_cache_hierarchy.py:119](../src/python/gem5/components/cachehierarchies/chi/private_l1_cache_hierarchy.py#L119)
和 [private_l1_cache_hierarchy.py:214-215](../src/python/gem5/components/cachehierarchies/chi/private_l1_cache_hierarchy.py#L214)）。

### 2.4 初始化：建立 downstreamAddrMap

[AbstractController::init](../src/mem/ruby/slicc_interface/AbstractController.cc#L79)
遍历参数列表里的 `downstream_destinations`：

```cpp
// AbstractController.cc:99-112
downstreamDestinations.resize();
for (auto abs_cntrl : params().downstream_destinations) {
    MachineID mid = abs_cntrl->getMachineID();
    const AddrRangeList &ranges = abs_cntrl->getAddrRanges();
    for (const auto &addr_range : ranges) {
        auto i = downstreamAddrMap.find(mid.getType());
        if (i != downstreamAddrMap.end() &&
            i->second.intersects(addr_range) != i->second.end()) {
            fatal("%s: %s mapped to multiple machines of the same type\n",
                  name(), addr_range.to_string());
        }
        downstreamAddrMap[mid.getType()].insert(addr_range, mid);
    }
    downstreamDestinations.add(mid);
}
```

要点：

- 每个下游控制器通过 `getAddrRanges()` 提供自己的地址区间；
- 同 `MachineType` 的两个下游区间若重叠直接 `fatal`；
- 不同 `MachineType` 可以有相同地址区间，此时运行时可按类型区分；
- `downstreamDestinations` 记录所有下游 `MachineID` 的位图。

### 2.5 运行时：SLICC 发送动作做地址映射

`AbstractController::mapAddressToDownstreamMachine(Addr, MachineType)`
（[AbstractController.cc:434-456](../src/mem/ruby/slicc_interface/AbstractController.cc#L434)）：

```cpp
MachineID
AbstractController::mapAddressToDownstreamMachine(Addr addr, MachineType mtype)
const
{
    if (mtype == MachineType_NUM) {
        // 遍历所有类型，返回第一个 contains(addr) 的表项
        for (const auto &i : downstreamAddrMap) {
            const auto mapping = i.second.contains(addr);
            if (mapping != i.second.end())
                return mapping->second;
        }
    } else {
        auto i = downstreamAddrMap.find(mtype);
        if (i != downstreamAddrMap.end()) {
            const auto mapping = i->second.contains(addr);
            if (mapping != i->second.end())
                return mapping->second;
        }
    }
    fatal("%s: couldn't find mapping for address %x mtype=%s\n", ...);
}
```

CHI 的 SLICC 状态机在发送下游请求时调用它，例如：

- `Send_ReadShared`（[CHI-cache-actions.sm:1545-1571](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm#L1545)）：

```cpp
enqueue(reqOutPort, CHIRequestMsg, request_latency) {
    prepareRequest(tbe, CHIRequestType:ReadShared, out_msg);
    out_msg.Destination.add(mapAddressToDownstreamMachine(tbe.addr));
    out_msg.dataToFwdRequestor := false;
    allowRequestRetry(tbe, out_msg);
}
```

- `Send_ReadNoSnpDMT`（HNF 向内存发请求，
  [CHI-cache-actions.sm:1596-1613](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm#L1596)）：

```cpp
enqueue(reqOutPort, CHIRequestMsg, request_latency) {
    prepareRequest(tbe, req, out_msg);
    out_msg.Destination.add(mapAddressToDownstreamMachine(tbe.addr));
    out_msg.dataToFwdRequestor := true;
    allowRequestRetry(tbe, out_msg);
}
```

在 CHI 中 `Destination.add(...)` 把单个目标 `MachineID` 写入 `NetDest` 位图。

#### gdb 调用栈：L1 icache -> HNF

断点 `AbstractController::mapAddressToDownstreamMachine`：

```text
Breakpoint: AbstractController::mapAddressToDownstreamMachine(
    this=0x55555b3c8510, addr=320, mtype=MachineType_NUM)
    at src/mem/ruby/slicc_interface/AbstractController.cc:436

#0 gem5::ruby::AbstractController::mapAddressToDownstreamMachine(...)
#1 gem5::ruby::CHI::Cache_Controller::Send_ReadShared(...)
     at build/ARM/mem/ruby/protocol/CHI/Cache_Controller.cc:4567
#2 gem5::ruby::CHI::Cache_Controller::doTransitionWorker(...)
#3 gem5::ruby::CHI::Cache_Controller::doTransition(...)
#4 gem5::ruby::CHI::Cache_Controller::wakeup(...)
```

`addr=320` 即 `0x140`。生成的 `Cache_Controller.cc:4567` 对应源文件
`CHI-cache-actions.sm:1568`。

另一个调用点 `_checkResourceAvailable` 在判断
`DestinationAvailable` 时也会调用同一个映射函数
（generated `Cache_Controller.cc:12964`，源位置
[CHI-cache-funcs.sm:1509-1511](../src/mem/ruby/protocol/chi/CHI-cache-funcs.sm#L1509)）：

```cpp
MachineID dest := mapAddressToDownstreamMachine(addr);
DPRINTF(RubySlicc, "Checking %s for addr %#x dest %s\n", ...);
return destsWaitingRetry.isElement(dest) == false;
```

因此“节流检查”和“真正发送”使用同一份地址映射结果。

#### gdb 调用栈：HNF directory -> memory

```text
Breakpoint: Send_ReadNoSnpDMT(this=0x55555b1f5c10, ..., addr=320)
    at build/ARM/mem/ruby/protocol/CHI/Cache_Controller.cc:4625
  -> doTransitionWorker -> doTransition -> wakeup

然后断点 mapAddressToDownstreamMachine：
#0 AbstractController::mapAddressToDownstreamMachine(this=0x55555b1f5c10,
     addr=320, mtype=MachineType_NUM)
#1 CHI::Cache_Controller::Send_ReadNoSnpDMT(...)
     at build/ARM/mem/ruby/protocol/CHI/Cache_Controller.cc:4652
#2 CHI::Cache_Controller::doTransitionWorker(...)
```

同一个 `0x140` 地址：L1 用 `downstreamAddrMap` 映射到 `Cache-0`（HNF），
HNF 再用自己的 `downstreamAddrMap` 映射到 `Memory-0`（SNF）。

### 2.6 实际运行日志：NetDest 与交换机路由

运行：

```sh
build/ARM/gem5.opt \
  --debug-flags=RubySlicc,RubyNetwork,ProtocolTrace \
  --debug-file=/tmp/chi_trace.log \
  /tmp/chi_hello.py
```

#### L1 icache 发 ReadShared 到 HNF

```text
333: board.cache_hierarchy.core_clusters.icache:
     CHI-cache-funcs.sm:1510: Checking DestinationAvailable for addr 0x140 dest Cache-0
333: board.cache_hierarchy.core_clusters.icache:
     CHI-cache-actions.sm:... SendReadShared BUSY_BLKD>BUSY_INTR [0x140, line 0x140]

666: PerfectSwitch-1: Message: [CHIRequestMsg:
     addr = [0x140, line 0x140]
     type = ReadShared requestor = Cache-2 ...
     Destination = [NetDest (20) ... 1 0 0 ... 0 ... ]]
666: PerfectSwitch-1: Enqueuing net msg from inport[0][0] to outport [3][0].
1332: PerfectSwitch-3: Message: [CHIRequestMsg:
     addr = [0x140, line 0x140]
     type = ReadShared requestor = Cache-2 ...
     Destination = [NetDest (20) ... 1 0 0 ... 0 ... ]]
1332: PerfectSwitch-3: Enqueuing net msg from inport[2][0] to outport [0][0].
1665: Throttle-3: [... ] board.cache_hierarchy.directory.reqIn
```

可以看到：

- 协议层先输出 `dest Cache-0`；
- 消息的 `Destination` 是 `NetDest` 位图，其中对应 `Cache-0` 的 bit 被置位；
- 网络层只根据 `Destination` 选端口：`PerfectSwitch-1` 选 outport 3，
  下一跳 `PerfectSwitch-3` 选 outport 0，最终进入 `directory.reqIn`；
  全程不再读取 `0x140` 做地址路由。

#### HNF 发 ReadNoSnp 到 Memory

```text
2331: board.cache_hierarchy.directory:
      CHI-cache-funcs.sm:1510: Checking DestinationAvailable for addr 0x140 dest Memory-0
2331: board.cache_hierarchy.directory:
      CHI-cache-actions.sm:... SendReadNoSnpDMT BUSY_BLKD>BUSY_INTR [0x140, line 0x140]

2664: PerfectSwitch-3: Message: [CHIRequestMsg:
      addr = [0x140, line 0x140]
      type = ReadNoSnp requestor = Cache-0 ...
      Destination = [NetDest (20) ... 0 0 0 ... 1 ... ]]
2664: PerfectSwitch-3: Enqueuing net msg from inport[0][0] to outport [3][0].
3330: PerfectSwitch-2: Message: [... same Destination ...]
3330: PerfectSwitch-2: Enqueuing net msg from inport[3][0] to outport [0][0].
3663: Throttle-2: [... ] board.cache_hierarchy.memory_controllers.reqIn
```

`Destination` 的 bit 从 HNF (`Cache-0`) 变成 memory (`Memory-0`)，
网络报文仍然是按 `NetDest` 路由，最后进入 `memory_controllers.reqIn`。

#### 网络层的数据结构交互

`SimplePt2Pt`
（[simple_pt2pt.py](../src/python/gem5/components/cachehierarchies/ruby/topologies/simple_pt2pt.py)）
为每个控制器创建一个 `Switch`，两两之间建 `SimpleIntLink`。
`Topology::createLinks`
（[Topology.cc:120-220](../src/mem/ruby/network/Topology.cc#L120)）
先用 `shortest_path` 计算拓扑距离，再对每个交换机对调用
`shortest_path_to_node()` 生成该链路负责的 `NetDest` 集合，
通过 `SimpleNetwork::makeInternalLink` /
`makeExtOutLink` 传给每个交换机的 `addOutPort`。

运行时：

1. `PerfectSwitch::operateMessageBuffer`
   （[PerfectSwitch.cc:184-230](../src/mem/ruby/network/simple/PerfectSwitch.cc#L184)）
   取出 `Message`；
2. 调 `BaseRoutingUnit::route`，在 `WeightBased::findRoute`
   （[WeightBased.cc:107-127](../src/mem/ruby/network/simple/routing/WeightBased.cc#L107)）
   中：

   ```cpp
   NetDest msg_dsts = msg.getDestination();
   for (auto &link : m_links) {
       const NetDest &dst = link->m_routing_entry;
       if (msg_dsts.intersectionIsNotEmpty(dst)) {
           out_links.emplace_back(msg_dsts.AND(dst), link->m_link_id);
           msg_dsts.removeNetDest(dst);
       }
   }
   ```

   即把多目标 `NetDest` 拆成多条链路分别负责的子集；
3. `PerfectSwitch` 按拆分结果发送，若一份消息对应多个目标则
   `clone()`，并把每条副本的 `Destination` 改成该链路负责的子集
   （[PerfectSwitch.cc:255-270](../src/mem/ruby/network/simple/PerfectSwitch.cc#L255)）。

### 2.7 响应与 snoop：按记录的 MachineID，不再按地址查

CHI 的响应、数据回传和 snoop 目标大多来自协议状态/已记录的
`MachineID`：

- `CHI-mem.sm` 返回数据给请求者：
  `out_msg.Destination.add(tbe.requestor);`
  （[CHI-mem.sm:541-542](../src/mem/ruby/protocol/chi/CHI-mem.sm#L541)）
  或写入目的控制器
  `out_msg.Destination.add(tbe.destination);`
  （[CHI-mem.sm:623](../src/mem/ruby/protocol/chi/CHI-mem.sm#L623)）；
- snoop 目标由 `dir_owner` / `dir_sharers` 或转发请求者决定
  （[CHI-cache-actions.sm:1896-1905](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm#L1896)）。

日志里也能看到返回数据消息的目标变化，例如：

```text
25236738: PerfectSwitch-2: Message: [CHIDataMsg:
          addr = [0x2ec0, line 0x2ec0]
          type = CompData_UC responder = NULL-0
          Destination = [NetDest (20) ... 0 0 1 ... ]]
```

这里 `Destination` 的目标是 L1（`Cache-2` 等），网络仍只按位图转发。

### 2.8 全局地址表：Network::addressToNodeID

除控制器本地的 `downstreamAddrMap` 外，还有一种面向全局
`MachineType` 的查找：

[Network::Network 构造函数](../src/mem/ruby/network/Network.cc#L120-L140)
在 init 时遍历所有 `ext_links` 上的 `AbstractController`：

```cpp
const AddrRangeList &ranges = abs_cntrl->getAddrRanges();
if (!ranges.empty()) {
    MachineID mid = abs_cntrl->getMachineID();
    AddrMapNode addr_map_node = { .id = mid.getNum(), .ranges = ranges };
    addrMap.emplace(mid.getType(), addr_map_node);
}
```

运行时 [Network::addressToNodeID](../src/mem/ruby/network/Network.cc#L237)：

```cpp
NodeID Network::addressToNodeID(Addr addr, MachineType mtype)
{
    const auto &matching_ranges = addrMap.equal_range(mtype);
    for (auto it = matching_ranges.first; it != matching_ranges.second; it++) {
        AddrMapNode &node = it->second;
        for (AddrRange &range : node.ranges) {
            if (range.contains(addr))
                return node.id;
        }
    }
    return m_ruby_system->MachineType_base_count(mtype);
}
```

`AbstractController::mapAddressToMachine(addr, mtype)`
（[AbstractController.cc:426-431](../src/mem/ruby/slicc_interface/AbstractController.cc#L426)）
把结果包装成 `MachineID{mtype, node}`。经典 Ruby 协议中
cache 找 Directory、`RubyPort` atomic 访问找 Directory/Memory
走这个入口；CHI 里 MiscNode 的查找也使用它
（[CHI-cache-funcs.sm:864-866](../src/mem/ruby/protocol/chi/CHI-cache-funcs.sm#L864)）。

## 3. 两条路径对照

```text
Classic / XBar:
  CPU/cache 发出 Packet(物理地址)
    -> CoherentXBar::recvTimingReq            (coherent_xbar.cc:149)
    -> findPort(pkt)                          (coherent_xbar.cc:162)
    -> BaseXBar::findPort(pkt->getAddrRange()) (xbar.cc:334)
    -> portMap.contains(addr_range)           (xbar.cc:341, AddrRangeMap)
    -> memSidePorts[PortID]->sendTimingReq
  响应:
    -> routeTo[pkt->req] 记录来源端口         (coherent_xbar.cc:344)
    -> CoherentXBar::recvTimingResp 查 routeTo (coherent_xbar.cc:447-497)
    -> 原 CPU-side 端口

CHI / Ruby:
  地址在 L1/HNF 控制器中查本地 downstreamAddrMap
    -> mapAddressToDownstreamMachine(addr)    (AbstractController.cc:434)
    -> 返回 MachineID(如 Cache-0 / Memory-0)
    -> out_msg.Destination.add(MachineID)     (CHI-cache-actions.sm:1568/1609 等)
    -> Message 进入 Network
    -> PerfectSwitch::operateMessageBuffer    (PerfectSwitch.cc:184)
    -> WeightBased::findRoute(NetDest)        (WeightBased.cc:107)
    -> 选出 outport，改写/克隆 Destination 后 enqueue
    -> 下一跳 Switch，直到目标控制器 reqIn
  返回数据/snoop:
    -> 使用消息里记录的 requestor/responder/dir_owner 等 MachineID
```

## 4. 复现实验命令

临时配置（未修改仓库源码）：

- `/tmp/xbar_memtest.py`：1 个 `MemTest`，两个 `SimpleMemory`
  `[0:0x200000]` 和 `[0x200000:0x800000]`，`base_addr_1=0x100000`，
  `base_addr_2=0x400000`；
- `/tmp/chi_hello.py`：ARM `SimpleBoard` + `PrivateL1CacheHierarchy` +
  `SingleChannelDDR3_1600(32MiB)`，运行
  `tests/test-progs/hello/bin/arm/linux/hello`。

XBar 调试日志：

```sh
build/ARM/gem5.opt \
  --debug-flags=AddrRanges,CoherentXBar \
  --debug-file=/tmp/xbar_memtest.log \
  /tmp/xbar_memtest.py
```

XBar gdb 调用栈：

```sh
gdb -q -batch \
  -ex "break 'gem5::BaseXBar::findPort(gem5::AddrRange, gem5::Packet*)'" \
  -ex 'run /tmp/xbar_memtest.py' \
  -ex 'bt 7' -ex 'info args' \
  --args build/ARM/gem5.opt
```

CHI 调试日志：

```sh
build/ARM/gem5.opt \
  --debug-flags=RubySlicc,RubyNetwork,ProtocolTrace \
  --debug-file=/tmp/chi_trace.log \
  /tmp/chi_hello.py
```

CHI gdb 调用栈：

```sh
gdb -q -batch \
  -ex "break 'gem5::ruby::CHI::Cache_Controller::Send_ReadNoSnpDMT(gem5::ruby::CHI::Cache_TBE*&, gem5::ruby::CHI::Cache_CacheEntry*&, unsigned long)'" \
  -ex 'run /tmp/chi_hello.py' \
  -ex 'bt 8' -ex 'info args' \
  -ex "break 'gem5::ruby::AbstractController::mapAddressToDownstreamMachine(unsigned long, gem5::ruby::MachineType) const'" \
  -ex 'continue' -ex 'bt 9' -ex 'info args' \
  --args build/ARM/gem5.opt
```

clangd/LSP 查询：

```sh
lsp definition --file src/mem/xbar.cc --line 334 --symbol findPort
lsp references --file src/mem/xbar.hh --line 350 --symbol findPort
lsp hover      --file src/mem/xbar.hh --line 319 --symbol portMap
lsp references --file src/mem/ruby/slicc_interface/AbstractController.cc \
               --line 434 --symbol mapAddressToDownstreamMachine
lsp hover      --file src/mem/ruby/slicc_interface/AbstractController.hh \
               --line 482 --symbol downstreamAddrMap
```

## 5. 关键文件索引

| 文件 | 作用 |
| --- | --- |
| [src/mem/xbar.hh](../src/mem/xbar.hh) / [xbar.cc](../src/mem/xbar.cc) | `BaseXBar`、`AddrRangeMap portMap`、`findPort`、`recvRangeChange` |
| [src/mem/coherent_xbar.cc](../src/mem/coherent_xbar.cc) | 一致性 xbar：`findPort`、`routeTo`、snoop |
| [src/mem/noncoherent_xbar.cc](../src/mem/noncoherent_xbar.cc) | 非一致性 xbar 路由 |
| [src/base/addr_range_map.hh](../src/base/addr_range_map.hh) | 地址区间 interval tree |
| [src/mem/ruby/slicc_interface/AbstractController.cc](../src/mem/ruby/slicc_interface/AbstractController.cc) | `downstreamAddrMap` 构建、`mapAddressToDownstreamMachine`、`mapAddressToMachine` |
| [src/mem/ruby/network/Network.cc](../src/mem/ruby/network/Network.cc) | 全局 `addrMap`、`addressToNodeID` |
| [src/mem/ruby/common/NetDest.hh](../src/mem/ruby/common/NetDest.hh) | `NetDest` 位图目标集合 |
| [src/mem/ruby/network/simple/PerfectSwitch.cc](../src/mem/ruby/network/simple/PerfectSwitch.cc) / [WeightBased.cc](../src/mem/ruby/network/simple/routing/WeightBased.cc) | Simple network 按 `NetDest` 选链路、拆多播 |
| [src/mem/ruby/protocol/chi/CHI-cache-actions.sm](../src/mem/ruby/protocol/chi/CHI-cache-actions.sm) | CHI 发送请求时填 `Destination` |
| [configs/ruby/CHI_config.py](../configs/ruby/CHI_config.py) / [CHI.py](../configs/ruby/CHI.py) | HNF 交错地址区间、`downstream_destinations` 拓扑配置 |
