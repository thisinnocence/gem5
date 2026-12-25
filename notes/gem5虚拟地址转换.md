# gem5 虚拟地址转换:ARM MMU、TLB 与硬件页表遍历

源码基线:`a7c8753b3d`(当前 HEAD 只是在之后提交了笔记)。

构建配置:`build/ARM/gem5.opt`(gem5 25.1.0.1)。

本文证据来源:

- 源码静态阅读,结合 `clangd` / `lsp` 的 hover、definition、references;
- SE 模式:ARM `starter_se.py` 单核 O3 运行 `hello`,
  `--debug-flags=MMU,TLB,PageTableWalker`;
- 全系统/裸机:自编译 AArch64 `bm_mmu.elf`,
  `configs/example/arm/baremetal.py --cpu minor/atomic --semi-enable`,
  同一组 `MMU,TLB,PageTableWalker` 调试标志;
- `gdb`:在 `MMU::translateSe`、`MMU::getTE`、`TLB::lookup`、
  `WalkUnit::doLongDescriptor` 的实际断点栈。

先给出最重要的结论:

| 运行模式 | 入口函数 | 是否使用硬件 TLB/TableWalker | 物理地址怎么得到 |
| --- | --- | --- | --- |
| SE(syscall emulation) | `MMU::translateSe` | **否** | `Process::pTable->lookup(vaddr)` 查 `EmulationPageTable` |
| FullSystem,MMU off | `translateMmuOff` | **否** | `paddr = vaddr`,只设置内存属性 |
| FullSystem,MMU on | `translateFs -> translateMmuOn` | **是** | TLB hit 直接用;miss 触发 `TableWalker` 遍历页表 |

这解释了一个很容易踩的坑:

> `configs/example/arm/starter_se.py` 是 SE 模式;它没有走 ARM 硬件 TLB 和页表遍历器,
> 只是 `Process` 的软件页表查找。要看真正的 ARM MMU/TLB/TableWalker,
> 需要 FullSystem(例如 ARM 裸机或 Linux)并把 `SCTLR.M` 打开。

---

## 1. 一张图看懂两条路径

```mermaid
flowchart TD
    A[CPU 访存 Request] --> B{FullSystem?}
    B -->|SE| C[MMU::translateSe]
    C --> D[Process::pTable->lookup]
    D --> E[req->setPaddr]
    B -->|FS| F[translateTiming / translateAtomic -> translateFs]
    F --> G{SCTLR.M ?}
    G -->|0| H[translateMmuOff: PA = VA]
    G -->|1| I[translateMmuOn -> getResultTe -> getTE]
    I --> J{TLB lookup hit?}
    J -->|hit| K[权限检查 / 内存属性]
    J -->|miss| L[TableWalker::walk -> WalkUnit]
    L --> M[fetchDescriptor -> doLongDescriptor / 短描述符]
    M --> N[insertTableEntry -> TLB insert]
    N --> I
    K --> O[set paddr -> finalizePhysical]
```

两条路径的共同终点都是:`Request` 的 `paddr` 被设置,后续 cache/memory
使用物理地址;区别是:

- SE:直接查进程软件页表,延迟固定为 0;
- FS:先查 TLB,miss 后由 `TableWalker` 逐级读页表项,并插入 TLB;
  时序模式下 miss 会返回 `delay=true`,CPU 等 `Translation::finish`。

---

## 2. ARM 虚拟地址转换基础

### 2.1 页表层级和粒度

AArch64 常见 4KB 粒度下的层级:

```text
VA[47:39]  -> L0 表项(可选)
VA[38:30]  -> L1 表项
VA[29:21]  -> L2 表项
VA[20:12]  -> L3 表项
VA[11:0]   -> 页内偏移
```

不同粒度的页表项偏移在
[`src/arch/arm/pagetable.cc`](../src/arch/arm/pagetable.cc) 中:

- `V8PageTableOps4k`:L0/L1/L2/L3,walk bits 39/30/21/12;
- `V8PageTableOps16k`:walk bits 47/36/25/14;
- `V8PageTableOps64k`:walk bits 47/42/.../16;
- `V7LPageTableOps`:AArch32 短描述符/LPAE 风格。

对应 `TlbEntry` 的 `N` 字段就是页大小位数:

- 4KB 页:`N = 12`;
- 2MB block:`N = 21`;
- 1GB block:`N = 30`。

### 2.2 关键 ARM 寄存器

| ARM 寄存器/字段 | 作用 | gem5 里在哪里读 |
| --- | --- | --- |
| `TTBR0/TTBR1`、`TTBR0_EL2/EL3` | 页表基址 | `MMU::CachedState::updateMiscReg`,`TableWalker::walk` |
| `TCR/TTBCR` | 地址范围 `T0SZ/T1SZ`、粒度、起始 level、内存属性 | `updateMiscReg`,`WalkUnit::processWalkAArch64` |
| `MAIR` | 内存属性索引 | `memAttrsAArch64` |
| `SCTLR.M` | MMU 使能位 | `translateFs` 里判断 `sctlr.m` |
| `SCTLR.C/I` | data/instruction cache 使能,也影响页表 walk 的 cacheability | `WalkUnit::uncacheableWalk` |
| `SCTLR.AFE/WXN` | Access Flag、Write-Xor-Execute | `checkPermissions64` / walker |
| `SCR_EL3`、`HCR_EL2` | 安全状态、虚拟化、stage 2 控制 | `updateMiscReg` |
| `ASID` | 区分不同地址空间 | `TlbEntry::asid`,TLB lookup key |
| `VMID` | 区分虚拟机 | stage 2 TLB key |
| `TTBR` 的低位 ASID | TTBR0/TTBR1 携带 ASID | `updateMiscReg` 从 TTBR 中取出 |

[`src/arch/arm/mmu.cc:1450-1515`](../src/arch/arm/mmu.cc#L1450-L1515)
展示了 `updateMiscReg` 如何从当前 EL/TranslationRegime 选择
`SCTLR_EL1/EL2/EL3`、`TCR_EL1/EL2/EL3`、TTBR、ASID。

### 2.3 描述符的几种类型

AArch64 长描述符(`LongDescriptor`)在
[`src/arch/arm/table_walker.hh`](../src/arch/arm/table_walker.hh) 中定义,
核心类型:

| 描述符 type | 含义 | TableWalker 动作 |
| --- | --- | --- |
| `Invalid` | 无效项 | 生成 Translation Fault |
| `Table` | 指向下一级页表 | `nextDescAddr()` 后继续 `fetchDescriptor` |
| `Block` | L1/L2 大块映射(1GB/2MB) | `insertTableEntry`,填 TLB |
| `Page` | L3 4KB 页 | `insertTableEntry`,填 TLB |

表项中的关键位:

- `AF`(Access Flag):为 0 时,若 `SCTLR.AFE=1`,会产生 Access Flag Fault;
  gem5 里当前主要是直接产生 fault,而不是自动置位回写
  ([`src/arch/arm/table_walker.cc:1999-2010`](../src/arch/arm/table_walker.cc#L1999-L2010));
- `AP[2:1]` / `AP` 和 `PXN/UXN` / `WXN`:权限与可执行性;
- `SH`、`AttrIndx`:内存属性,决定 `TlbEntry` 的 `shareable/innerAttrs/outerAttrs/mtype`;
- 物理地址高位要检查 `physAddrRange`,否则 Address Size Fault。

AArch32 还有 L1/L2 短描述符(`L1Descriptor`、`L2Descriptor`),对应
`V7LPageTableOps` 和 `doL1Descriptor/doL2Descriptor`。

---

## 3. SE 模式:软件页表,不走 TLB

### 3.1 `ArmProcess` 用的是 `EmulationPageTable`

[`src/arch/arm/process.cc:65-73`](../src/arch/arm/process.cc#L65-L73):

```cpp
ArmProcess::ArmProcess(...)
    : Process(params,
              new EmulationPageTable(params.name, params.pid, PageBytes),
              objFile),
      arch(_arch)
{
    fatal_if(params.useArchPT, "Arch page tables not implemented.");
}
```

也就是说:

- ARM SE 的 `Process` 使用 `EmulationPageTable`;
- 如果配置 `useArchPT=true`,会直接 fatal;
- 因此 SE 模式下根本没有 ARM 硬件页表项遍历。

### 3.2 `MMU::translateSe`

[`src/arch/arm/mmu.cc:322-365`](../src/arch/arm/mmu.cc#L322-L365):

```cpp
Process *p = tc->getProcessPtr();
if (const auto pte = p->pTable->lookup(vaddr); !pte) {
    return std::make_shared<GenericPageTableFault>(vaddr_tainted);
} else {
    req->setPaddr(pte->paddr + p->pTable->pageOffset(vaddr));
    if (pte->flags & EmulationPageTable::Uncacheable)
        req->setFlags(Request::UNCACHEABLE);
    return finalizePhysical(req, tc, mode);
}
```

这里做了几件事:

1. `updateMiscReg` 更新当前 CPSR/EL/安全状态;
2. AArch64 地址先 `purifyTaggedAddr`(去掉 MTE tag 等);
3. 做对齐检查(除非 `SCTLR.A=0` 且 `AllowUnaligned`);
4. 直接查 `Process::pTable`;
5. 设置 `paddr` 和 `UNCACHEABLE` 标志;
6. `finalizePhysical` 处理 m5op 地址等。

注意:**这里没有 `TLB::lookup`、没有 `TableWalker::walk`、没有 `tlbi` 权限检查**。
它依赖 `Process` 在装载/系统调用阶段维护的软件映射。

### 3.3 SE 运行打印

命令:

```bash
build/ARM/gem5.opt \
  -d /tmp/se_mmu_stats \
  --debug-flags=MMU,TLB,PageTableWalker \
  --debug-file=/tmp/se_mmu.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 1 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello
```

日志:

```text
0: system.cpu_cluster.cpus.mmu: MMU variables changed!
0: mmu: Translation returning delay=0 fault=0
...
16395000: mmu: Translation returning delay=0 fault=0
```

`stats.txt` 里:

```text
mmu.dtb.readHits                    0
mmu.dtb.readMisses                  0
mmu.dtb.inserts                     0
mmu.itb.instHits                    0
mmu.itb.instMisses                  0
mmu.itb.inserts                     0
mmu.walker.walks                    0
mmu.walker.instructionWalksS1       0
mmu.walker.dataWalksS1              0
```

这组零值不是 bug,而是 SE 模式的正常结果:
TLB 和 TableWalker 在这个路径上不参与。

### 3.4 gdb:SE 下的 `translateSe`

```bash
gdb -q -batch \
  -ex "break src/arch/arm/mmu.cc:354" \
  -ex 'run configs/example/arm/starter_se.py --cpu o3 --num-cores 1 --mem-channels 1 tests/test-progs/hello/bin/arm/linux/hello' \
  -ex 'bt 9' \
  --args build/ARM/gem5.opt
```

抓到的栈:

```text
#0 MMU::translateSe(...) at src/arch/arm/mmu.cc:354
#1 MMU::translateFunctional(...) at src/arch/arm/mmu.cc:1282
#2 MMU::translateFunctional(...) at src/arch/arm/mmu.cc:1260
#3 BaseMMU::MMUTranslationGen::translate(...) at src/arch/generic/mmu.cc:163
#4 TranslationGenConstIterator::update(...)
#5 TranslatingPortProxy::tryWriteBlob(...)
```

这里是在进程加载/写入内存时走 functional translation,
但路径仍然是 `translateSe` 直接查 `Process::pTable`;
`mode=Write`,`vaddr=32768`,没有 TLB 相关帧。

---

## 4. FullSystem:TLB + TableWalker 的主路径

### 4.1 `translateTiming` / `translateComplete`

[`src/arch/arm/mmu.cc:1288-1339`](../src/arch/arm/mmu.cc#L1288-L1339):

```cpp
void
MMU::translateTiming(const RequestPtr &req, ThreadContext *tc,
    Translation *translation, Mode mode, ArmTranslationType tran_type,
    bool stage2)
{
    auto& state = updateMiscReg(tc, tran_type, stage2);
    translateComplete(req, tc, translation, mode, tran_type, stage2, state);
}
```

`translateComplete`:

```cpp
if (FullSystem)
    fault = translateFs(req, tc, mode, translation, delay, true, tran_type,
        false, state);
else
    fault = translateSe(req, tc, mode, translation, delay, true, state);

if (translation && ... ) {
    if (!delay)
        translation->finish(fault, req, tc, mode);
    else
        translation->markDelayed();
}
```

关键点:

- `translateTiming` 调 `translateFs` 时 `timing=true`;
- 如果 TLB miss,`delay=true`,调用 `translation->markDelayed()`,
  CPU 不会马上拿到物理地址;
- TableWalker 完成页表遍历并填 TLB 后,会再次调用
  `mmu->translateTiming(...)`,这次 TLB hit,`delay=false`,
  调用 `translation->finish(...)`,CPU 继续访存。

而 `translateAtomic` 调 `translateFs` 时 `timing=false`,
`assert(!delay)`;TableWalker 用同步/atomic descriptor fetch,
必须当场完成。

### 4.2 `translateFs`:MMU off/on 与地址净化

[`src/arch/arm/mmu.cc:1147-1231`](../src/arch/arm/mmu.cc#L1147-L1231):

- AArch64 先 `purifyTaggedAddr`(处理 TBI/MTE 等 tag);
- 检查对齐、`SCTLR.A`;
- 判断 `vm` 和 `SCTLR.M`:
  - `MMU off`:走 `translateMmuOff`,直接把 `vaddr` 当 `paddr`;
  - `MMU on`:走 `translateMmuOn`。

`translateMmuOff` 在
[`src/arch/arm/mmu.cc:1004-1077`](../src/arch/arm/mmu.cc#L1004-L1077):
设置临时 `TlbEntry` 属性、`STRICT_ORDER`、security bit、地址范围检查,
最后 `testAndFinalize(req, tc, mode, nullptr, state)`。

`translateMmuOn` 在
[`src/arch/arm/mmu.cc:1079-1144`](../src/arch/arm/mmu.cc#L1079-L1144):

```cpp
Fault fault = getResultTe(&te, req, tc, mode, translation, timing,
                          functional, &mergeTe, state);
if (!isCompleteTranslation(te) && (fault == NoFault))
    delay = true;
if (isCompleteTranslation(te)) {
    setAttr(te->attributes);
    ...
    req->setPaddr(te->pAddr(vaddr));
    ...
    fault = testAndFinalize(req, tc, mode, te, state);
}
```

### 4.3 `getTE`:TLB hit 就直接用,miss 才启动 walker

[`src/arch/arm/mmu.cc:1681-1738`](../src/arch/arm/mmu.cc#L1681-L1738):

```cpp
*te = lookup(vaddr, state.asid, state.vmid, ss, false,
             false, regime, state.isStage2, mode);

if (!isCompleteTranslation(*te)) {
    ...
    fault = walker->walk(req, tc, state.asid, state.vmid, mode, translation,
                         timing, functional, ss, ipaspace, tran_type,
                         state.stage2DescReq, state.isStage2, *te);
    if (timing || fault != NoFault)
        return fault;
    *te = lookup(...);
    assert(*te);
}
```

因此:

- TLB hit:直接返回完整 `TlbEntry`,不触发 TableWalker;
- TLB miss:把 `req`、`asid`、`vmid`、`mode`、`Translation *` 交给
  `TableWalker::walk`;
- 时序模式:立刻返回,`delay=true`;
- 原子/功能模式:同步完成 walk,再次 lookup TLB,断言一定命中。

### 4.4 `getResultTe`:stage 1 和 stage 2

[`src/arch/arm/mmu.cc:1740-1810`](../src/arch/arm/mmu.cc#L1740-L1810):

- 正常先拿 stage 1 TLB entry,做 stage 1 权限检查;
- 如果 `state.stage2Req`,创建 `Stage2LookUp` 做 IPA->PA 的 stage 2 查找,
  并把 stage1/stage2 合并成最终 `mergeTe`;
- 如果已经是 stage 2 翻译,直接取 `s2_te`,做 `HAP` 权限检查。

这就是 ARM 虚拟化里的两阶段:

```text
stage 1: VA  -> IPA  (guest 页表)
stage 2: IPA -> PA   (hypervisor 页表)
```

Stage 2 的 `hap` 权限在 `checkPermissions64` 的 `s2PermBits64` 中检查,
见 [`src/arch/arm/mmu.cc:646-719`](../src/arch/arm/mmu.cc#L646-L719)。

---

## 5. ARM TLB:两级结构、lookup 和匹配

### 5.1 默认 TLB 结构

[`src/arch/arm/ArmMMU.py:96-115`](../src/arch/arm/ArmMMU.py#L96-L115):

```python
l2_shared = ArmTLB(
    entry_type="unified", size=1280, assoc=5, partial_levels=["L2"]
)
itb = ArmTLB(entry_type="instruction", next_level=Parent.l2_shared)
dtb = ArmTLB(entry_type="data", next_level=Parent.l2_shared)
stage2_itb = Param.ArmTLB(ArmStage2TLB(entry_type="instruction"), ...)
stage2_dtb = Param.ArmTLB(ArmStage2TLB(entry_type="data"), ...)
```

[`src/arch/arm/ArmTLB.py:69-91`](../src/arch/arm/ArmTLB.py#L69-L91):

- `ArmTLB` 默认 64 项、全相联(`assoc` 默认等于 `size`);
- 使用 `LRURP` 替换策略;
- `l2_shared` 是统一 TLB,1280 项、5 路;
- `partial_levels=["L2"]` 表示可以缓存 L2 级的**部分翻译**(walk cache);
- `stage2_itb/stage2_dtb` 默认 32 项,用于 IPA->PA。

### 5.2 lookup:按页大小、安全状态、ASID/VMID 匹配

`TLB::lookup` 在
[`src/arch/arm/tlb.cc:148-205`](../src/arch/arm/tlb.cc#L148-L205)。
它遍历 `observedPageSizes`,从小到大匹配:

```cpp
for (const auto &page_size : observedPageSizes) {
    lookup_data.pageSize = page_size;
    if (retval = table.accessEntry(lookup_data); retval)
        break;
}
```

注释说明:从小到大匹配是为了优先完整翻译而不是部分翻译。
同时按 mode 统计 `instHits/instMisses/readHits/readMisses/writeHits/writeMisses`。

`TLB::multiLookup` 在
[`src/arch/arm/tlb.cc:207-228`](../src/arch/arm/tlb.cc#L207-L228):

```cpp
TlbEntry* te = lookup(lookup_data);
if (te) {
    checkPromotion(te, lookup_data.mode);
} else {
    if (auto tlb = static_cast<TLB*>(nextLevel())) {
        te = tlb->multiLookup(lookup_data);
        if (te && ... ) insert(lookup_data, *te);
    }
}
```

也就是说:

- 先查本 TLB(ITLB/DTLB);
- 再查 `l2_shared`;
- 命中 l2 后回填 L1 TLB;
- `checkPromotion`:instruction TLB hit 被 data 访问命中,或反过来,
  会把 entry 提升成 `unified`。

### 5.3 `TlbEntry` 的匹配与地址计算

[`src/arch/arm/pagetable.hh:245-455`](../src/arch/arm/pagetable.hh#L245-L455)
定义了 `TlbEntry` 字段:

```text
pfn, size, vpn, N, asid, vmid, ss, regime, type,
ap, hap, xn, pxn, nonCacheable, shareable, partial, valid
```

`match()` 检查:

```cpp
valid && matchAddress(key) && key.ss == ss
&& checkRegime(key.targetRegime)
&& (ignoreAsn || global || key.asn == asid)
&& (!useVMID || key.vmid == vmid)
```

`matchAddress()` 支持普通查找和范围查找:
`key.size != 0` 时用于 range lookup,否则用 `[page_addr, page_addr + size]`。

`pAddr()`:

```cpp
return (pfn << N) | (va & size);
```

例如:

- 4KB 页,N=12,`size=0xfff`;
- 2MB block,N=21,`size=0x1fffff`;
- 1GB block,N=30,`size=0x3fffffff`。

### 5.4 insert 和 partial entry

`TLB::insert` 在
[`src/arch/arm/tlb.cc:243-260`](../src/arch/arm/tlb.cc#L243-L260):

```cpp
TlbEntry *victim = table.findVictim(lookup_data);
*victim = entry;
table.insertEntry(lookup_data, victim);
table.invalidatePrev(victim);
observedPageSizes.insert(entry.N);
stats.inserts++;
```

注意:`observedPageSizes` 是惰性集合;
TLB 用 `Table::findEntry` 先查上一次命中的 `prev`,以优化局部性
([`src/arch/arm/tlb.cc:73-92`](../src/arch/arm/tlb.cc#L73-L92))。

`multiInsert` 只在 partial entry 被配置为 walk cache 时插入部分翻译;
`l2_shared` 的 `partial_levels=["L2"]` 就是让 TableWalker 可以在 walk 途中
缓存 L2 级结果,下次同一 L2 区域的 VA 不用从 L1 重新走起。

---

## 6. TableWalker:一次硬件页表遍历的完整过程

### 6.1 结构

[`src/arch/arm/ArmMMU.py:64-93`](../src/arch/arm/ArmMMU.py#L64-L93)
定义了 `ArmTableWalker`:

- 8 个 `ArmWalkUnit`:
  - 4 个 stage 1:instruction/data/unified/unified;
  - 4 个 stage 2:instruction/data/unified/unified;
- 2 个功能 walk unit:`walk_unit_func_s1`、`walk_unit_func_s2`;
- 每个 `WalkUnit` 有独立的 `stateQueues[L0..L3]` 和 descriptor event。

`TableWalker::walk` 在
[`src/arch/arm/table_walker.cc:144-345`](../src/arch/arm/table_walker.cc#L144-L345):

1. 检查 `inCompletionWalks`,防止同一 VA 重入;
2. 统计 `instructionWalksS1/S2`、`dataWalksS1/S2`;
3. 新建 `WalkerState`:
   - 记录 `vaddr_tainted`、净化后的 `vaddr`;
   - 读 `CPSR`、`SCR`、`SCTLR`、`TCR/TTBCR`、`TTBR`、`HCR` 等;
   - 判断长描述符(`aarch64 || HCR/EL2 || stage2 || longDescFormatInUse`);
4. 选择可用 `WalkUnit`:
   - 如果 `busyOnSamePage(...)`,挂到 `pendingQueue`;
   - 否则 `walk_unit->walk(curr_state)`。

### 6.2 `WalkUnit::walk`:按架构分派

[`src/arch/arm/table_walker.cc:735-750`](../src/arch/arm/table_walker.cc#L735-L750):

```cpp
if (state->aarch64)
    fault = processWalkAArch64(state);
else if (longDescFormatInUse(state->tc) || state->el == EL2 ||
         isStage2)
    fault = processWalkLPAE(state);
else
    fault = processWalk(state);
```

三个路径:

- `processWalk`:AArch32 短描述符(L1/L2);
- `processWalkLPAE`:AArch32 LPAE / EL2 / stage2;
- `processWalkAArch64`:AArch64 长描述符。

### 6.3 `processWalkAArch64`:选 TTBR/TCR、算 descriptor 地址

[`src/arch/arm/table_walker.cc:1061-1315`](../src/arch/arm/table_walker.cc#L1061-L1315):

- 根据 `TranslationRegime` 选择 `TTBR0_EL3/TTBR0_EL2/TTBR0_EL1` 或
  `VTTBR_EL2/VSTTBR_EL2`;
- 根据 VA 高位选择 TTBR0/TTBR1(EL1&0 时);
- 根据 `TCR.T0SZ/T1SZ`、`TG0/TG1` 计算起始 level、granule 和 VA 范围;
- 检查 `s1TxSzFault`、`checkVAOutOfRange`;
- 调 `walkAddresses(curr_state, ttbr, tg, tsz, pa_range)` 得到
  `{table_addr, desc_addr, start_lookup_level}`;
- 如果 `walkEntry.valid` 是之前缓存的 partial entry,可以跳过部分级;
- 最后 `fetchDescriptor(...)` 发起第一次页表项读。

`walkAddresses` 在
[`src/arch/arm/table_walker.cc:1317-1365`](../src/arch/arm/table_walker.cc#L1317-L1365)。
它利用 `PageTableOps` 根据 level 计算 index,并复用 walk cache 中的
`walkEntry`。

### 6.4 `fetchDescriptor`:页表项也是普通内存请求

[`src/arch/arm/table_walker.cc:2346-2417`](../src/arch/arm/table_walker.cc#L2346-L2417):

```cpp
RequestPtr req = std::make_shared<Request>(desc_addr, num_bytes, flags,
                                           port->requestorId());
req->taskId(context_switch_task_id::DMA);
...
if (curr_state->timing) {
    port->sendTimingReq(req, data, clockPeriod(), event);
} else if (!curr_state->functional) {
    port->sendAtomicReq(req, data, clockPeriod());
    (this->*doDescriptor)(curr_state);
} else {
    port->sendFunctionalReq(req, data);
    (this->*doDescriptor)(curr_state);
}
```

关键点:

- 页表项读请求带 `Request::PT_WALK`;
- 如果 `SCTLR.C=0` 或 `TCR.IRGN/ORGN=0`,加 `UNCACHEABLE`;
- 安全状态加 `SECURE`;
- 时序模式用 `sendTimingReq`,请求完成后再触发 `event`;
- 原子/功能模式同步读取并继续处理;
- 所以页表遍历的延迟也会经过 **cache + memory system**,
  不是"读一个内存立即返回"。

`TableWalker::Port` 本身是 `QueuedRequestPort`,把 `TableWalkerState`
挂在 packet 的 `senderState` 上,响应时调用
[`src/arch/arm/table_walker.cc:587-600`](../src/arch/arm/table_walker.cc#L587-L600)
处的 `handleResp`,再调度对应事件。

### 6.5 `doLongDescriptor`:解析一个 L0/L1/L2/L3 表项

[`src/arch/arm/table_walker.cc:1944-2097`](../src/arch/arm/table_walker.cc#L1944-L2097):

```cpp
switch (curr_state->longDesc.type()) {
  case Invalid:
      fault = TranslationLL + lookupLevel;
      break;
  case Block:
  case Page:
      // 检查 address size / AF
      insertTableEntry(curr_state, curr_state->longDesc, true);
      break;
  case Table:
      // 更新 hierarchical permission bits
      // next_desc_addr = nextDescAddr(vaddr)
      // 可选 insertPartialTableEntry
      lookupLevel++;
      fetchDescriptor(next_desc_addr, ...);
      break;
}
```

几个细节:

- 遇到 `Table`:
  - 更新 `rwTable/userTable/xnTable/pxnTable` 层级权限;
  - 如果 `mmu->hasWalkCache()`,调用 `insertPartialTableEntry`
    把当前级结果插入 TLB;
  - 继续取下一级描述符。
- 遇到 `Block/Page`:
  - 检查 `checkAddrSizeFaultAArch64`;
  - 如果 `af()==0`,产生 Access Flag Fault;
  - 否则 `insertTableEntry` 生成 `TlbEntry` 并 `mmu->insert(te, mode, isStage2)`。
- 遇到 `Invalid`:产生 Translation Fault。

`insertTableEntry` 在
[`src/arch/arm/table_walker.cc:2498-2577`](../src/arch/arm/table_walker.cc#L2498-L2577):

```cpp
te.valid = true;
te.asid = curr_state->asid;
te.vmid = curr_state->vmid;
te.N = descriptor.offsetBits();
te.vpn = curr_state->vaddr >> te.N;
te.size = (1 << te.N) - 1;
te.pfn = descriptor.pfn();
...
te.lookupLevel = descriptor.lookupLevel;
te.regime = curr_state->regime;
...
mmu->insert(te, curr_state->mode, isStage2);
```

### 6.6 timing 模式:为什么日志里会有 `delay=1`

在 FullSystem timing 模式下:

1. CPU 发起访存,`MMU::translateTiming` -> `translateFs`;
2. `getTE` TLB miss -> `TableWalker::walk`;
3. `getTE` 调 `walker->walk` 后立刻返回;
4. `translateMmuOn` 看到 `!isCompleteTranslation(te)`,设置 `delay=true`;
5. `translateComplete` 调用 `translation->markDelayed()`;
6. TableWalker 逐级读 descriptor,`fetchDescriptor` 通过 timing port 发出请求;
7. 最后一级 `doLongDescriptorWrapper` 插入 TLB,然后再次调用
   `mmu->translateTiming(...)`;
8. 这次 TLB hit,`translateComplete` 调 `translation->finish(...)`,
   CPU 继续执行。

在原子 CPU 下,`timing=false`,步骤 6 用 `sendAtomicReq` 同步读,
`getTE` 在返回前完成 walk,所以 `Translation returning delay=0`。

---

## 7. 权限检查与异常

### 7.1 AArch64 权限检查

`MMU::checkPermissions64` 在
[`src/arch/arm/mmu.cc:575-679`](../src/arch/arm/mmu.cc#L575-L679)。
核心:

- 读取当前 EL/regime/security state;
- 如果是 stage2,调用 `s2PermBits64` 检查 `hap`(Hypervisor Access Permission);
- 否则调用 `s1PermBits64` 检查 `ap` 和间接权限;
- 生成:
  - `PrefetchAbort`(取指失败,PC 作为 fault 地址);
  - `DataAbort`(数据访问失败,vaddr 作为 fault 地址);
- fault 类型带 `PermissionLL + te->lookupLevel`,并在某些场景
  标注 stage2/OVA 信息。

AArch32 路径在
[`src/arch/arm/mmu.cc:388-565`](../src/arch/arm/mmu.cc#L388-L565),
还包含 domain DACR 检查、`AP` 3-bit 检查、`SCTLR.AFE` 等。

### 7.2 典型异常来源

| 异常 | 触发点 |
| --- | --- |
| Alignment Fault | 非对齐访问(device memory / `SCTLR.A`) |
| Translation Fault | descriptor valid=0,或页表边界外 |
| Access Flag Fault | descriptor `AF=0` 且 `SCTLR.AFE=1` |
| Permission Fault | AP/HAP/PXN/UXN/WXN/PAN 检查失败 |
| Address Size Fault | 输出物理地址超出 `physAddrRange` 或 VA 范围错误 |
| Domain Fault | AArch32 DACR domain 检查失败 |
| Prefetch Fault | 取指权限/不可缓存预取等 |

`MMU::testAndFinalize` 在
[`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) 中先检查测试接口和权限,
再调 `finalizePhysical`;`finalizePhysical` 处理 m5op 地址的本地访问器。

---

## 8. 运行实测:SE 与 FullSystem 的差异

### 8.1 SE 运行(`starter_se.py`)

命令见第 3.3 节。结果:

- `hello` 运行到 `16401750` ticks;
- `mmu.dtb/itb/l2_shared` 的 hits/misses/inserts 全部为 0;
- `mmu.walker.walks` 为 0;
- 日志中大量 `Translation returning delay=0 fault=0`;
- 只有 `MMU variables changed!` 和 `Translation returning` 等 MMU 日志。

结论:**SE 模式下 ARM 硬件 TLB 和 TableWalker 完全不参与**。
`starter_se.py` 的"虚拟地址转换"是 `Process::pTable` 软件查找,
不要用它来观察 ARM page table walk。

### 8.2 FullSystem 裸机实验

为了真正触发 `translateFs -> TLB -> TableWalker`,构造一个最小
AArch64 裸机 ELF,运行在 `configs/example/arm/baremetal.py` 下:

```bash
build/ARM/gem5.opt \
  --debug-flags=MMU,TLB,PageTableWalker \
  --debug-file=/tmp/bm_mmu.log \
  configs/example/arm/baremetal.py \
  --kernel /tmp/bm_mmu.elf \
  --semi-enable \
  --cpu atomic
```

同样可以用 `--cpu minor` 观察 timing 模式。

裸机程序启动在 EL3(secure),先构造页表:

- L1 表物理地址 `0x101000`;
- L2 表物理地址 `0x102000`;
- `L1[0] = 0x102003`:指向 L2 表(Table descriptor);
- `L2[0] = 0x701`:2MB block,VA 0x0 -> PA 0x0(覆盖代码/页表所在 bootmem);
- `L1[1] = 0x701`:1GB block,VA 0x40000000 -> PA 0x0(用于制造不同 VA);
- 设置:
  - `TTBR0_EL3 = 0x101000`;
  - `TCR_EL3 = 0x23519`:
    `T0SZ=25`(39-bit VA)、4KB granule、IRGN0/ORGN0=1、SH0=3、PS=2(40-bit PA);
  - `MAIR_EL3 = 0xFF`(Attr0 normal WB WA);
  - `SCTLR_EL3 |= M | C | I`,即把 `0x30c50830` 改成 `0x30c51835`;
  - `dsb sy; isb`,使 MMU 生效。

核心汇编片段:

```asm
// x0 = 0x101000 (L1 table), x2 = 0x102000 (L2 table)
orr x1, x2, #0x3       // L1[0] = 0x102003 (Table)
str x1, [x0]
ldr x3, =0x701         // AF=1, SH=3, Block type=01
str x3, [x0, #8]       // L1[1] = 1GB block VA 0x40000000 -> PA 0
str x3, [x2]           // L2[0] = 2MB block VA 0 -> PA 0

msr ttbr0_el3, x0
ldr x5, =0x23519
msr tcr_el3, x5
movz x6, #0xFF
msr mair_el3, x6
mrs x7, sctlr_el3
ldr x15, =0x1005       // M + C + I
orr x7, x7, x15
msr sctlr_el3, x7
dsb sy
isb

movz x8, #0x4000, lsl #16   // VA 0x40000000
ldr x10, [x8]                // 触发 data TableWalker walk
```

`0x701` 的位含义:

```text
bit[1:0] = 01      block descriptor
bit[10]  = 1       AF (Access Flag)
bit[9:8] = 11      SH = inner shareable
AttrIndx = 0       MAIR attr0
```

`0x102003` 的位含义:

```text
bit[1:0] = 11      table descriptor
output addr = 0x102000
```

### 8.3 运行日志:tick 701500 的 instruction walk

`--cpu minor` 下:

```text
701500: mmu: translateFs addr 0x40, mode 2, st2 0,
        sctlr 0x30c51835 ...
701500: mmu: Translating VA=0x40 context=65535
701500: mmu: TLB Miss: Starting hardware table walker for 0x40(65535:0)
701500: walker: creating new instance of WalkerState
701500: walk_units0: Beginning table walk for address 0x40, TCR: 0x23519
701500: walk_units0: - Selecting TTBR0_EL3 (AArch64)
701500: walk_units0: Fetching descriptor at address: 0x101000 stage2Req: 0
701500: mmu: Translation returning delay=1 fault=0
747500: walk_units0: calling doLongDescriptor for vaddr:0x40
747500: walk_units0: L1 descriptor for 0x40 is 0x102003 (AArch64)
747500: walk_units0: Analyzing L1 descriptor: 0x102003, type: 1
747500: walk_units0: L1 descriptor points to L2 descriptor at: 0x102000 (s)
747500: walk_units0: Inserting Table descriptor into TLB
747500: walk_units0: - N:30 pfn:0x102000 size:0x3fffffff ...
747500: walk_units0: Fetching descriptor at address: 0x102000 stage2Req: 0
793500: walk_units0: calling doLongDescriptor for vaddr:0x40
793500: walk_units0: L2 descriptor for 0x40 is 0x701 (AArch64)
793500: walk_units0: Analyzing L2 descriptor: 0x701, pxn:0, xn:0,
        ap:0, piindex:0, af:1, type:2
793500: walk_units0: Inserting Block descriptor into TLB
793500: walk_units0: - N:21 pfn:0 size:0x1fffff ...
793500: mmu.itb: Inserting entry: 0, asn 65535, ppn 0,
        size:0x1fffff ... regime:EL3
793500: walk_units0: calling translateTiming again
793500: mmu: Translation returning delay=0 fault=0
```

可以看到:

1. 第一次 `translateTiming` 发现 TLB miss,`delay=1`,CPU 等待;
2. L1 descriptor 是 `0x102003`(Table),插入 partial L2 表项;
3. 取 L2 descriptor `0x701`(Block),插入完整 TLB 项;
4. 再次 `translateTiming`,TLB hit,`delay=0`,完成。

### 8.4 tick 935000 的 data walk 和 TLB hit

```text
935000: mmu: translateFs addr 0x40000000, mode 0 ...
935000: mmu: TLB Miss: Starting hardware table walker for 0x40000000
935000: walk_units1: Beginning table walk ... TCR: 0x23519
935000: walk_units1: Fetching descriptor at address: 0x101008 ...
935000: mmu: Translation returning delay=1 fault=0
939000: walk_units1: L1 descriptor for 0x40000000 is 0x701 (AArch64)
939000: walk_units1: Inserting Block descriptor into TLB
939000: mmu.dtb: Inserting entry: 0x40000000, asn 65535, ppn 0,
        size:0x3fffffff ... regime:EL3
939000: walk_units1: calling translateTiming again
939000: dtb: Accessing entry: 0x40000000, asn 65535 ...
939000: mmu: Translation returning delay=0 fault=0
985250: mmu: translateFs addr 0x40001000, mode 1 ...
985250: dtb: Accessing entry: 0x40000000, asn 65535 ...
```

这里 `0x40001000` 没有再触发 walker,而是 hit 同一个 1GB block 的 DTLB 项;
这就是 TLB 覆盖范围的作用。

### 8.5 统计结果

`--cpu minor`(timing 模式):

```text
simTicks 1,042,500
simInsts 33
mmu.dtb.inserts                  2
mmu.dtb.hits                     5
mmu.dtb.misses                   2
mmu.itb.inserts                  1
mmu.itb.hits                     9
mmu.itb.misses                   1
mmu.l2_shared.inserts            2
mmu.l2_shared.hits               1
mmu.l2_shared.misses             2
walker.instructionWalksS1        1
walker.dataWalksS1               1
walker.walksLongDescriptor       2
walker.walksLongTerminatedAtLevel::Level1  1
walker.walksLongTerminatedAtLevel::Level2  1
walker.pageSizes::2MiB           1
walker.pageSizes::1GiB           1
walker.walks                     2
```

`--cpu atomic`:

```text
simTicks 8,000
simInsts 33
mmu.dtb.hits     4
mmu.dtb.misses   2
mmu.itb.hits    13
mmu.itb.misses   1
walker.walks     2
```

两次实验都完成了 1 次 instruction walk 和 1 次 data walk;
minor 模式下多了 timing 延迟(每次 descriptor fetch 需要等事件返回),
所以总 tick 更大。

---

## 9. gdb 证据

### 9.1 `MMU::getTE` 到 `translateTiming` 的完整栈

断点 `src/arch/arm/mmu.cc:1724`(优化后落在 1729):

```text
#0 MMU::getTE(...) at src/arch/arm/mmu.cc:1729
#1 MMU::getResultTe(...) at src/arch/arm/mmu.cc:1775
#2 MMU::translateMmuOn(...) at src/arch/arm/mmu.cc:1093
#3 MMU::translateFs(...) at src/arch/arm/mmu.cc:1219
#4 MMU::translateComplete(...) at src/arch/arm/mmu.cc:1317
#5 MMU::translateTiming(...) at src/arch/arm/mmu.cc:1296
#6 MMU::translateTiming(...) at src/arch/arm/mmu.hh:227
#7 gem5::minor::Fetch1::fetchLine(...) at src/cpu/minor/fetch1.cc:197
```

参数:

```text
mode = Execute
timing = true
state.isStage2 = false
state.aarch64 = true
```

说明第一次取指 TLB miss 走到 `getTE`,再调用 TableWalker。

### 9.2 `TLB::lookup` 的调用栈

```text
#0 TLB::lookup(...) at src/arch/arm/tlb.cc:150
#1 TLB::multiLookup(...) at src/arch/arm/tlb.cc:210
#2 MMU::lookup(...) at src/arch/arm/mmu.cc:1670
#3 MMU::getTE(...) at src/arch/arm/mmu.cc:1703
#4 MMU::getResultTe(...) at src/arch/arm/mmu.cc:1775
...
lookup_data.va = 64
lookup_data.asn = 65535
lookup_data.mode = Execute
```

和日志 `TLB Miss ... for 0x40(65535:0)` 完全对应:
`0x40 = 64`,`asn=65535`。

### 9.3 `WalkUnit::doLongDescriptor`

```text
#0 WalkUnit::doLongDescriptor(...) at src/arch/arm/table_walker.cc:1945
#1 WalkUnit::doLongDescriptorWrapper(L1) at src/arch/arm/table_walker.cc:2300
#2 EventFunctionWrapper::process(...)
#3 EventQueue::serviceOne(...)
```

变量:

```text
curr_state->vaddr_tainted = 64 (0x40)
curr_state->longDesc.lookupLevel = L1
curr_state->longDesc.data = 1056771 = 0x102003
curr_state->mode = Execute
```

说明 `0x102003` 正是 L1 表项,Table descriptor,指向 L2 表。

### 9.4 SE 模式 gdb

```text
#0 MMU::translateSe(...) at src/arch/arm/mmu.cc:354
#1 MMU::translateFunctional(...) at src/arch/arm/mmu.cc:1282
#2 MMU::translateFunctional(...) at src/arch/arm/mmu.cc:1260
#3 BaseMMU::MMUTranslationGen::translate(...)
#4 TranslatingPortProxy::tryWriteBlob(...)
```

这条栈没有 `TLB::lookup`,也没有 `TableWalker::walk`;
和 SE 日志中 `mmu.walker.walks=0` 互相印证。

### 9.5 clangd/LSP

查询:

```bash
lsp hover --file src/arch/arm/mmu.cc --line 323 --symbol translateSe
lsp definition --file src/arch/arm/mmu.cc --line 1288 --symbol translateTiming
lsp references --file src/arch/arm/table_walker.cc --line 1944 --symbol doLongDescriptor
```

LSP 结果:

- `MMU::translateSe` 的定义在 `mmu.cc:322`;
- `MMU::translateTiming` 定义在 `mmu.cc:1288`;
- `doLongDescriptor` 的引用包括:
  - `processWalkLPAE` 的 descriptor event(`table_walker.cc:995`);
  - `processWalkAArch64` 的 descriptor event(`table_walker.cc:1312`);
  - 长描述符 Table 项的下一级 fetch(`table_walker.cc:2089`);
  - 包装器 `doLongDescriptorWrapper`(`table_walker.cc:2300`)。

---

## 10. ARM 实战经验与易错点

### 10.1 先确认是 SE 还是 FullSystem

- `starter_se.py` / `SimpleBoard.set_se_binary_workload()` 默认是 SE;
- SE 的 `ArmProcess` 使用 `EmulationPageTable`,
  `MMU::translateSe` 不走硬件 TLB/TableWalker;
- 想观察 TableWalker,必须用 FullSystem(裸机/Linux),并打开 `SCTLR.M`;
- 如果看到 `Translation returning delay=0` 且 TLB/walker 统计全 0,
  先检查是不是还在 SE 模式。

### 10.2 `TCR_EL3/EL1` 不是只设 `T0SZ`

构造 AArch64 页表时至少要保证:

- `TTBR0_ELx` 低 12 位对齐(4KB 粒度);
- `TCR_ELx.T0SZ` 决定 VA 位数,也决定从哪一级开始;
- `TG0` 选择 granule(4KB/16KB/64KB);
- `IRGN0/ORGN0` 决定页表 walk 是否 cacheable;
- `PS/IPS` 决定物理地址范围,要和 `phys_addr_range_64` 匹配;
- `MAIR` 的 AttrIndx 要与 descriptor 的 AttrIndx 对应;
- `SCTLR.M` 打开后才走 `translateMmuOn`;
- `AF` 位必须为 1,否则 `SCTLR.AFE=1` 时会产生 Access Flag Fault。

裸机实验里设置 `TCR_EL3=0x23519` 后,日志打印:

```text
Beginning table walk for address 0x40, TCR: 0x23519
```

说明 TableWalker 确实从 `TCR_EL3` 读取了粒度/范围信息。

### 10.3 为什么一次 walk 会有 `delay=1` 和后续 `translateTiming`

timing 模式下:

1. `translateTiming` 返回时 TLB 还没填,所以 `delay=1`;
2. `TableWalker` 在事件循环里异步读 descriptor;
3. 最后一级 descriptor 填入 TLB 后,TableWalker 再次调用
   `mmu->translateTiming`;
4. 这次 TLB hit,`delay=0`,调用 `translation->finish`。

因此不能用"第一次 translateTiming 是否返回 paddr"判断翻译失败;
要配合 `delay` 或 TLB 统计来看。

### 10.4 TLB 的 `N` 和 `vpn` 不是同一个概念

- `N` 是页大小位数(12/21/30...);
- `vpn = vaddr >> N`;
- `size = (1<<N)-1`;
- `pAddr = (pfn << N) | (va & size)`。

所以同一个 VA 可能命中不同大小的 TLB entry;
`TLB::lookup` 按 `observedPageSizes` 从小到大匹配,
优先选择更具体的完整翻译。

### 10.5 Stage 2 的 HAP 与 Stage 1 的 AP 不要混淆

- stage 1 用 `AP` / `PXN` / `UXN` / `WXN`;
- stage 2 用 `HAP` / `XN` / `PXN`;
- stage 2 的 TLB 是单独的 `stage2_itb/stage2_dtb`;
- `getResultTe` 先 stage1 再 stage2,失败时会把 fault 标注
  `S1PTW`/`OVA` 等信息。

### 10.6 `TableWalker` 也会经过 cache

`fetchDescriptor` 发出的 `Request` 带 `PT_WALK` 标志;
它仍然走正常的 cache/memory 路径(除非设置了 `UNCACHEABLE`)。
因此:

- TableWalker 的延迟受 cache 命中影响;
- 页表项的 `SCTLR.C`、`TCR.IRGN/ORGN`、`HCR.CD` 会影响是否 uncacheable;
- 在 timing 模式下,第一次 descriptor fetch 可能比后续慢很多。
- `TableWalker::Port` 是 `QueuedRequestPort`,页表请求也有自己的
  request/retry 流控。

### 10.7 不要把 `TlbEntry` 和 `CacheBlk` 混在一起

- `TlbEntry`:VA->PA 的翻译缓存,key 含 `vpn/asid/vmid/ss/regime/size`;
- `CacheBlk`:数据/指令 cache 的一致性状态,key 是物理 cache line。

TLB 是在 cache 之前参与地址转换的;cache 看到的是 `Request::paddr`。

---

## 11. 复现实验命令

### 11.1 SE 模式日志

```bash
build/ARM/gem5.opt \
  -d /tmp/se_mmu_stats \
  --debug-flags=MMU,TLB,PageTableWalker \
  --debug-file=/tmp/se_mmu.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 1 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello
```

### 11.2 FullSystem 裸机实验

编译一个 AArch64 裸机 ELF(需要 `aarch64-linux-gnu-gcc`),例如:

```bash
aarch64-linux-gnu-gcc -nostdlib -nostartfiles -static \
  -Wl,-Ttext=0x0 -o /tmp/bm_mmu.elf /tmp/bm_mmu.S
```

运行:

```bash
build/ARM/gem5.opt \
  -d /tmp/bm_mmu_minor_out \
  --debug-flags=MMU,TLB,PageTableWalker \
  --debug-file=/tmp/bm_mmu_minor.log \
  configs/example/arm/baremetal.py \
  --kernel /tmp/bm_mmu.elf \
  --semi-enable \
  --cpu minor
```

原子模式把 `--cpu` 改成 `atomic`。

### 11.3 gdb

```bash
gdb -q -batch \
  -ex 'break src/arch/arm/mmu.cc:1724' \
  -ex 'run configs/example/arm/baremetal.py --kernel /tmp/bm_mmu.elf --semi-enable --cpu minor' \
  -ex 'bt 10' \
  --args build/ARM/gem5.opt
```

```bash
gdb -q -batch \
  -ex "break 'gem5::ArmISA::WalkUnit::doLongDescriptor(gem5::ArmISA::TableWalker::WalkerState*)'" \
  -ex 'run configs/example/arm/baremetal.py --kernel /tmp/bm_mmu.elf --semi-enable --cpu minor' \
  -ex 'bt 12' \
  --args build/ARM/gem5.opt
```

### 11.4 clangd/LSP

```bash
lsp hover --file src/arch/arm/mmu.cc --line 323 --symbol translateSe
lsp definition --file src/arch/arm/mmu.cc --line 1288 --symbol translateTiming
lsp references --file src/arch/arm/table_walker.cc --line 1944 --symbol doLongDescriptor
```

---

## 12. 代码索引

| 主题 | 文件 | 关键行 |
| --- | --- | --- |
| SE 软件页表 | [`src/arch/arm/process.cc`](../src/arch/arm/process.cc) | `65-73` |
| SE 翻译入口 | [`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) | `322-365` |
| `translateTiming` / `translateComplete` | [`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) | `1288-1339` |
| `translateFs` | [`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) | `1147-1231` |
| `translateMmuOff/On` | [`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) | `1004-1144` |
| `getTE` | [`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) | `1681-1738` |
| `getResultTe` | [`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) | `1740-1810` |
| `checkPermissions64` | [`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) | `575-679` |
| `CachedState::updateMiscReg` | [`src/arch/arm/mmu.cc`](../src/arch/arm/mmu.cc) | `1450-1515` |
| TLB 参数 | [`src/arch/arm/ArmMMU.py`](../src/arch/arm/ArmMMU.py) | `64-115` |
| ArmTLB 默认项 | [`src/arch/arm/ArmTLB.py`](../src/arch/arm/ArmTLB.py) | `69-91` |
| TLB lookup/multiLookup | [`src/arch/arm/tlb.cc`](../src/arch/arm/tlb.cc) | `148-228` |
| TLB insert | [`src/arch/arm/tlb.cc`](../src/arch/arm/tlb.cc) | `243-260` |
| TlbEntry 字段/匹配/pAddr | [`src/arch/arm/pagetable.hh`](../src/arch/arm/pagetable.hh) | `245-455` |
| 页表层级操作 | [`src/arch/arm/pagetable.cc`](../src/arch/arm/pagetable.cc) | `151-260` |
| TableWalker::walk | [`src/arch/arm/table_walker.cc`](../src/arch/arm/table_walker.cc) | `144-345` |
| WalkUnit::walk | [`src/arch/arm/table_walker.cc`](../src/arch/arm/table_walker.cc) | `735-750` |
| AArch64 walk | [`src/arch/arm/table_walker.cc`](../src/arch/arm/table_walker.cc) | `1061-1315` |
| fetchDescriptor | [`src/arch/arm/table_walker.cc`](../src/arch/arm/table_walker.cc) | `2346-2417` |
| doLongDescriptor | [`src/arch/arm/table_walker.cc`](../src/arch/arm/table_walker.cc) | `1944-2097` |
| insertTableEntry | [`src/arch/arm/table_walker.cc`](../src/arch/arm/table_walker.cc) | `2498-2577` |
| walk wrapper 再翻译 | [`src/arch/arm/table_walker.cc`](../src/arch/arm/table_walker.cc) | `2286-2344` |
| 相关前文 | [`gem5缓存一致性.md`](gem5缓存一致性.md) | — |
| 相关前文 | [`gem5主存控制器.md`](gem5主存控制器.md) | — |
