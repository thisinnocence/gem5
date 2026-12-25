# gem5 流水线:ARM O3 乱序流水线与 Minor 顺序流水线

源码基线:`a7c8753b3d`(当前 HEAD 只是在之后提交了笔记)。

构建配置:`build/ARM/gem5.opt`(gem5 25.1.0.1),ARM `starter_se.py`,
使用 `--cpu o3` 和 `--cpu minor`,运行
`tests/test-progs/hello/bin/arm/linux/hello`。

本文证据来源:

- 源码静态阅读,结合 `clangd` / `lsp` 的 hover、definition、references;
- `build/ARM/gem5.opt` 运行 ARM O3,开启 `O3PipeView`,得到每一条指令的
  `fetch/decode/rename/dispatch/issue/complete/retire` 时间线;
- 同一份 ARM `hello` 在 O3 和 Minor 下的 `stats.txt`;
- Minor 开启 `MinorCPU,Fetch,Decode`,查看 `Fetch1/Fetch2/Decode` 日志;
- `gdb` 断点抓取 O3 `Commit::tick` 和 Minor `Execute::evaluate` 的运行时栈。

---

## 1. 先说结论

ARM `starter_se.py` 里的 `--cpu o3` 不是某一个固定 ARM 核,而是
`O3_ARM_v7a_3` 配置下的通用乱序 CPU 模型;
`--cpu minor` 是通用顺序 CPU 模型。

| 维度 | O3(`O3_ARM_v7a_3`) | Minor(`MinorCPU`) |
| --- | --- | --- |
| 类型 | 乱序执行、顺序提交 | 顺序取指、顺序执行、顺序提交 |
| 主要阶段 | BAC/Fetch、Decode、Rename、IEW、Commit | Fetch1、Fetch2、Decode、Execute(内含 Commit) |
| 指令窗口 | ROB 40 项、IQ 32 项、LQ/SQ 16/16 | 没有 ROB/物理寄存器重命名;用 in-flight 队列 |
| 发射/提交宽度 | 取指/译码/重命名 3,调度 6,发射/写回/提交 8 | 取指/译码/发射/提交约 2 |
| 默认频率 | 4GHz | 4GHz |
| 分支预测 | `O3_ARM_v7a_BP` | `TournamentBP` |
| 代表 ARM 核 | 粗略类比 Cortex-A72/A76 这类乱序核 | 粗略类比 Cortex-A53/A55 这类顺序核 |

两者共用同一套 ARM ISA 解码器和缓存/内存系统,但流水线组织完全不同。

---

## 2. O3:五个流水级和 TimeBuffer

### 2.1 总体结构

```mermaid
flowchart LR
    F[BAC + Fetch<br/>取指、分支预测、生成 DynInst] -->|FetchStruct| D[Decode<br/>译码、宏指令/微码]
    D -->|DecodeStruct| R[Rename<br/>寄存器重命名、分配 ROB/IQ/LSQ]
    R -->|RenameStruct| I[IEW<br/>Dispatch/Issue/Execute/Writeback]
    I -->|IEWStruct| C[Commit<br/>顺序退休、异常、释放资源]
    C -->|TimeStruct squash/redirect/free| F
    C -->|free ROB/IQ/LSQ| R
    I -->|squash 请求| C
```

O3 的核心文件:

- [`src/cpu/o3/cpu.cc:368-400`](../src/cpu/o3/cpu.cc#L368-L400):
  `CPU::tick()` 依次调用 `bac.tick()`、`fetch.tick()`、`decode.tick()`、
  `rename.tick()`、`iew.tick()`、`commit.tick()`。
- [`src/cpu/o3/cpu.hh:421-495`](../src/cpu/o3/cpu.hh#L421-L495):
  五个阶段对象,以及 `timeBuffer`、`fetchQueue`、`decodeQueue`、
  `renameQueue`、`iewQueue`。
- [`src/cpu/o3/bac.hh:65-90`](../src/cpu/o3/bac.hh#L65-L90):
  BAC = Branch and Address Calculation,负责分支预测和下一 PC 计算;
  解耦前端时,它也可以作为单独的流水级。
- [`src/cpu/o3/comm.hh`](../src/cpu/o3/comm.hh):
  `TimeStruct`、`FetchStruct`、`DecodeStruct`、`RenameStruct`、
  `IEWStruct` 定义阶段之间传递的结构。

### 2.2 为什么用 TimeBuffer,而不是函数调用

O3 不是按顺序在一个大函数里一路调用“取指->译码->执行”,
而是每一级在每个周期读取上一周期写入的时间缓冲:

```cpp
// src/cpu/o3/cpu.cc:380-398(简化)
bac.tick();
fetch.tick();
decode.tick();
rename.tick();
iew.tick();
commit.tick();

timeBuffer.advance();
fetchQueue.advance();
decodeQueue.advance();
renameQueue.advance();
iewQueue.advance();
```

`timeBuffer` 是反向通信(Commit/IEW 发给前面的 squash、停顿、释放资源信号);
`fetchQueue/decodeQueue/renameQueue/iewQueue` 是前向通信(指令流，以及最终写回结果)。

这样做的效果:

- 一个阶段这一周期只看到上一周期末写入的数据,天然模拟流水线寄存器;
- 每级可以独立“运行/阻塞/清空”,不需要把整条流水线写成一个大状态机;
- 通过配置 `fetchToDecodeDelay`、`decodeToRenameDelay`、`renameToIEWDelay`、
  `iewToCommitDelay` 等，模拟不同深度;
- 通过 `forwardComSize`、`backComSize` 配置前向/后向通信缓冲大小。

ARM `O3_ARM_v7a_3` 的默认延迟:

| 参数 | 值 |
| --- | --- |
| `fetchToDecodeDelay` | 3 |
| `decodeToRenameDelay` | 2 |
| `renameToIEWDelay` | 1 |
| `iewToCommitDelay` | 1 |
| `commitToFetchDelay` | 1 |
| `forwardComSize` / `backComSize` | 5 / 5 |

配置文件在
[`configs/common/cores/arm/O3_ARM_v7a.py:163-204`](../configs/common/cores/arm/O3_ARM_v7a.py#L163-L204)。

---

## 3. O3 五个阶段分别做什么

### 3.1 BAC + Fetch:取指与分支预测

相关代码:

- [`src/cpu/o3/fetch.cc:821-840`](../src/cpu/o3/fetch.cc#L821-L840):
  `Fetch::tick()`。
- [`src/cpu/o3/fetch.cc:930-960`](../src/cpu/o3/fetch.cc#L930-L960):
  从 Commit 收到 squash 或 trap 信号时调用 `squashFromCommit()`。
- [`src/cpu/o3/fetch.cc:1140-1210`](../src/cpu/o3/fetch.cc#L1140-L1210):
  正常取指循环,按 `fetchWidth`、`fetchQueueSize` 生成指令。
- [`src/cpu/o3/fetch.cc:1004-1030`](../src/cpu/o3/fetch.cc#L1004-L1030):
  `Fetch::buildInst()` 创建 `DynInst`,分配全局 sequence number。

Fetch 的主要动作:

1. 检查后端传来的 squash、trap、stall 信号;
2. 处理中断和线程状态;
3. 通过分支预测器得到下一取指地址;
4. 向 I-cache/ITLB 发取指请求;
5. 把取回的 ARM 指令解码成 StaticInst,包装成 `DynInst`,写入
   `fetchQueue`;
6. 如果本周期没有有效工作,可能进入 idle,让 CPU 调度器停止 tick。

Fetch 不是“把所有指令一次取完”,而是每周期只取 `fetchWidth` 条左右,
并且 `fetchQueueSize=32` 限制前向缓冲深度。

O3 的 `DynInst` 会保存:

- `staticInst`(ARM ISA 的具体指令语义);
- `seqNum`(全局顺序号,ROB/分支/访存排序都靠它);
- 源/目的寄存器;
- 是否已发射、已执行、已提交、是否 squash;
- PC、fault、prediction 信息等。

### 3.2 Decode:译码和宏指令拆分

相关代码:

- [`src/cpu/o3/decode.cc:562-590`](../src/cpu/o3/decode.cc#L562-L590):
  `Decode::tick()`。
- [`src/cpu/o3/decode.cc:592-630`](../src/cpu/o3/decode.cc#L592-L630):
  `Decode::decode()` 处理 Running/Blocked/Unblocking 状态。
- [`src/cpu/o3/decode.cc:636-760`](../src/cpu/o3/decode.cc#L636-L760):
  `Decode::decodeInsts()` 真正做译码、宏指令/微码展开和分支处理。

Decode 的工作方式与 Fetch 类似:

- 从 `fromFetch` 时间缓冲读出指令;
- 最多处理 `decodeWidth=3` 条;
- 如果遇到 ARM 宏指令,展开成微码/微操作,或把微码交给后续阶段;
- 译码阶段也能解析部分分支(例如无条件分支),并向前/向后发送分支信息;
- 如果 Rename 忙,Decode 会进入 Blocked,向 Fetch 传回停顿。

ARM 的一个实际现象:同一个程序在 O3 和 Minor 下都出现
`numInsts=5020`、`numOps=5825`,说明指令和微操作数量并不总是一比一。
复杂 ARM 指令、系统调用或宏指令会被拆成多个 op。

### 3.3 Rename:寄存器重命名、分配 ROB/IQ/LSQ

相关代码:

- [`src/cpu/o3/rename.cc:480-532`](../src/cpu/o3/rename.cc#L480-L532):
  `Rename::rename()` 的 Running/Blocked/Unblocking 状态机。
- [`src/cpu/o3/rename.cc:535-660`](../src/cpu/o3/rename.cc#L535-L660):
  `Rename::renameInsts()` 计算可用资源并逐条重命名。
- [`src/cpu/o3/rename.cc:1047-1130`](../src/cpu/o3/rename.cc#L1047-L1130):
  `renameSrcRegs()` / `renameDestRegs()`。
- [`src/cpu/o3/rename.cc:1279-1340`](../src/cpu/o3/rename.cc#L1279-L1340):
  `checkStall()` 和 `readFreeEntries()`。

这是 O3 跟顺序流水线差别最大的阶段。

Rename 先计算本周期能处理多少条:

```cpp
// src/cpu/o3/rename.cc:558-597(简化)
int free_rob_entries = calcFreeROBEntries(tid);
int free_iq_entries  = calcFreeIQEntries(tid);
int min_free_entries = min(free_rob_entries, free_iq_entries);
if (min_free_entries <= 0) {
    blockThisCycle = true;
    block(tid);
    return;
}
```

然后对每条指令检查 load/store 队列:

```cpp
// src/cpu/o3/rename.cc:637-655(简化)
if (inst->isLoad() && calcFreeLQEntries(tid) <= 0) break;
if ((inst->isStore() || inst->isAtomic()) &&
    calcFreeSQEntries(tid) <= 0) break;
```

资源够时,Rename 做三件事:

1. **源寄存器改名**:把源逻辑寄存器映射到当前物理寄存器;
2. **目的寄存器改名**:从 FreeList 分配一个新的物理寄存器,并更新
   RenameMap;
3. **分配 ROB 表项**:给指令一个 ROB 项,同时为 load/store 分配 LQ/SQ
   表项(实际在 IEW dispatch 时进入 LSQ);
4. 把重命名后的指令发往 IEW(经过 `renameToIEWDelay`)。

Rename 维护 history buffer / rename map,提交时会释放旧映射,
squash 时会回滚到旧映射。统计中的
`rename.ROBFullEvents`、`IQFullEvents`、`LQFullEvents`、`SQFullEvents`
就是“在这个资源上卡住了”。

### 3.4 IEW:调度、发射、执行、写回

IEW 是 Issue/Execute/Writeback 的缩写,代码集中在
[`src/cpu/o3/iew.cc`](../src/cpu/o3/iew.cc)。

- [`src/cpu/o3/iew.cc:842-940`](../src/cpu/o3/iew.cc#L842-L940):
  `IEW::dispatch()` / `dispatchInsts()`,把 Rename 送来的指令放入
  Instruction Queue 和 Load/Store Queue。
- [`src/cpu/o3/iew.cc:1138-1230`](../src/cpu/o3/iew.cc#L1138-L1230):
  `IEW::executeInsts()`,从 IQ 取出本周期要执行的指令,执行功能单元,
  处理访存指令。
- [`src/cpu/o3/iew.cc:1380-1427`](../src/cpu/o3/iew.cc#L1380-L1427):
  `IEW::writebackInsts()`,唤醒依赖指令,更新 scoreboard,把完成指令送入
  commit 队列。
- [`src/cpu/o3/iew.cc:1430-1468`](../src/cpu/o3/iew.cc#L1430-L1468):
  `IEW::tick()`,每个周期的总入口。
- [`src/cpu/o3/iew.cc:473-519`](../src/cpu/o3/iew.cc#L473-L519):
  `squashDueToBranch()` / `squashDueToMemOrder()`,IEW 发现分支预测错误或
  访存乱序时向后端请求 squash。

IEW tick 的顺序大致是:

```text
ldstQueue.tick()          // 处理 LSQ 的地址翻译、cache 请求、写回
sortInsts()               // 按周期/线程整理从 Rename 来的指令
for fu_pool: processFreeUnits()
for tid:
    checkSignalsAndUpdate(tid)   // 处理 squash/stall
    dispatch(tid)                // 放入 IQ/LSQ
if not squashing:
    executeInsts()        // 发射并执行
    writebackInsts()      // 唤醒依赖、scoreboard 完成
    instQueue.scheduleReadyInsts()
    issueToExecQueue.advance()
```

可以把它理解成:

- **IQ** = 等待发射的指令池;
- **功能单元** = 真正执行算术/分支/访存的硬件;
- **LSQ** = 访存指令的地址、cache 请求、store buffer;
- **scoreboard** = 物理寄存器是否已经就绪;
- **writeback** = 告诉后面“这个目的寄存器好了”。

### 3.5 Commit:顺序退休与异常处理

相关代码:

- [`src/cpu/o3/commit.cc:600-665`](../src/cpu/o3/commit.cc#L600-L665):
  `Commit::tick()`。
- [`src/cpu/o3/commit.cc:746-896`](../src/cpu/o3/commit.cc#L746-L896):
  `Commit::commit()`,先处理 trap/squash,再尝试提交。
- [`src/cpu/o3/commit.cc:899-1108`](../src/cpu/o3/commit.cc#L899-L1108):
  `Commit::commitInsts()`,从 ROB 头开始按顺序提交。
- [`src/cpu/o3/commit.cc:1111-1165`](../src/cpu/o3/commit.cc#L1111-L1165):
  `Commit::commitHead()`,检查异常、非投机指令、store 写回等。

Commit 的规则是:**只能从 ROB 头按程序顺序退休**。
ROB 中某条指令即使早就执行完了,如果它前面还有一条长延迟 load 或分支
没完成,它也只能等。这正是 O3 “乱序执行、顺序提交”的核心约束。

Commit 做的事情:

1. 如果有 trap、TC squash、squash-after、IEW 报告的分支/访存 squash,
   先清空 ROB 中指定 seqNum 之后的所有指令;
2. 检查 ROB 头指令是否 `readyToCommit`;
3. 若指令有 fault,生成 trap,回滚到异常边界;
4. 提交普通指令:更新 PC、misc 寄存器、store 状态;
5. 释放 ROB 表项和旧物理寄存器映射,向后级发送 free 资源数量;
6. 每周期最多提交 `commitWidth` 条。

`ROB` 的实现见
[`src/cpu/o3/rob.cc:193-260`](../src/cpu/o3/rob.cc#L193-L260):
`insertInst()` 把指令从尾巴插入,`retireHead()` 从头部退休;
[`src/cpu/o3/rob.cc:300-320`](../src/cpu/o3/rob.cc#L300-L320)
的 `doSquash()` 按 sequence number 清理错误路径指令。

---

## 4. ROB、IQ、LSQ 的分工

| 结构 | 保存什么 | 满时会怎样 |
| --- | --- | --- |
| ROB | 所有已重命名但未提交的指令,按程序顺序排成队列 | Rename 收到 `ROBFullEvents`,阻塞前级 |
| IQ | 已重命名、等待发射的指令,按操作类型/依赖组织 | Rename 收到 `IQFullEvents`,阻塞前级 |
| LQ | load 的地址、数据、翻译状态 | Rename 阻塞;IEW 可能 `lsqFullEvents` |
| SQ | store 的地址、数据、写回状态 | Rename 经常 `SQFullEvents`;store 未完成 |
| RenameMap | 逻辑寄存器 -> 当前物理寄存器 | 没有空闲物理寄存器时阻塞 |
| Scoreboard | 物理寄存器是否就绪 | 决定 IQ 中指令能否发射 |

O3 的指令生命周期可以简化为:

```text
Fetch 建 DynInst(seqNum)
  -> Decode 译码/展开
  -> Rename 分配 ROB/IQ/LQ/SQ、重命名寄存器
  -> IEW dispatch 入 IQ/LSQ
  -> IQ 等依赖和功能单元,issue
  -> execute 完成,可能产生 cache/内存请求
  -> writeback 唤醒依赖、置 scoreboard
  -> Commit 从 ROB 头按顺序退休
```

注意:Renamed 指令和实际 LSQ 项之间不是一步完成:
Rename 只检查 LQ/SQ 余量,真正插入 LSQ 是在 IEW dispatch 阶段。
因此 Rename 计算“空闲 LQ/SQ”时会扣除已经发给 IEW 但还没有 dispatch 的
数量,代码在
[`src/cpu/o3/rename.cc:1240-1250`](../src/cpu/o3/rename.cc#L1240-L1250)。

---

## 5. 分支预测错误和 squash

这是 O3 最需要理解的“控制流修复”过程。

### 5.1 IEW 发现错误

IEW 执行到分支时,比较真实目标和预测目标;如果错误:

- [`IEW::squashDueToBranch()`](../src/cpu/o3/iew.cc#L473-L494)
  写入:
  - `toCommit->squash[tid] = true`;
  - `toCommit->squashedSeqNum[tid] = inst->seqNum`;
  - `toCommit->pc[tid] = 重定向后的 PC`;
  - `toCommit->mispredictInst[tid] = inst`;
  - `includeSquashInst = false`(错误路径不包含分支本身)。

### 5.2 Commit 广播 squash

[`Commit::commit()`](../src/cpu/o3/commit.cc#L786-L845)
看到 `fromIEW->squash` 后:

1. 比较 `squashedSeqNum` 与 `youngestSeqNum`,避免旧 squash 覆盖新 squash;
2. 调 `rob->squash(squashed_inst, tid)`;
3. 设置 `toIEW->commitInfo[tid].squash = true`、
   `doneSeqNum`、`pc`、`mispredictInst` 等;
4. 向 Fetch/Decode/Rename/IEW 广播,让所有阶段清理 seqNum 之后的指令;
5. Fetch 在
   [`src/cpu/o3/fetch.cc:930-960`](../src/cpu/o3/fetch.cc#L930-L960)
   收到 `fromCommit` 的 squash 后调用 `squashFromCommit()`,从正确 PC 重新取指。

此时 Rename 需要回滚 RenameMap,释放错误路径分配的物理寄存器;
IEW 需要清理 IQ/LSQ 中错误路径;
Commit 需要逐周期清理 ROB。因此分支预测错误成本通常远大于一个普通分支。

### 5.3 为什么 O3 统计会有“执行数 > 提交数”

O3 hello 运行中:

- `fetchStats0.numInsts = 13209`
- `decode.decodedInsts = 11654`
- `rename.renamedInsts = 10305`
- `iew.executedInsts` 约 7567(`executeStats0.numInsts`)
- `commitStats0.numInsts = 5020`

中间多出来的指令主要是错误路径或其他原因被 squash 的指令;
`commit.commitSquashedInsts = 3196`,
`rename.undoneMaps = 4742`。这不是“执行了更多程序”,而是投机执行后被清理。

---

## 6. Minor:顺序流水线

Minor 的源码在 [`src/cpu/minor/`](../src/cpu/minor/)。
它与 O3 最大的区别是:**没有寄存器重命名,没有 ROB,没有乱序发射**;
指令按程序顺序流过 Fetch1 -> Fetch2 -> Decode -> Execute,
Execute 内部先 commit 再 issue 下一条。

### 6.1 流水级和 latch

[`src/cpu/minor/pipeline.cc:60-80`](../src/cpu/minor/pipeline.cc#L60-L80)
定义阶段之间的 latch:

| latch | 方向 | 含义 |
| --- | --- | --- |
| `f1ToF2` | Fetch1 -> Fetch2 | 取回的指令行 |
| `f2ToF1` | Fetch2 -> Fetch1 | 分支预测反馈 |
| `f2ToD` | Fetch2 -> Decode | 取出的指令 |
| `dToE` | Decode -> Execute | 译码/展开后的微操作 |
| `eToF1` | Execute -> Fetch1 | Execute 真正发现的分支/异常 |

每个 latch 的默认延迟是 1 周期(`params.fetch1ToFetch2ForwardDelay` 等);
`BaseMinorCPU.py:327-445` 定义这些参数。

### 6.2 Pipeline::evaluate 的顺序

```cpp
// src/cpu/minor/pipeline.cc:125-146(简化)
cpu.tick();
execute.evaluate();
decode.evaluate();
fetch2.evaluate();
fetch1.evaluate();
// advance latches
f1ToF2.evaluate();
f2ToF1.evaluate();
f2ToD.evaluate();
dToE.evaluate();
eToF1.evaluate();
```

注意它**倒着**调用阶段:先 Execute,再 Decode,再 Fetch2,最后 Fetch1。
注释解释这样可以让后面阶段在同一周期产生的 0 时间偏移信号,
立刻被前面阶段看到。这样 Execute 发现的分支能在当前周期通过 `eToF1`
影响 Fetch,而不必等到下一周期。

### 6.3 各阶段

- **Fetch1**([`fetch1.cc:576-700`](../src/cpu/minor/fetch1.cc#L576-L700)):
  维护取指队列,向 ITLB/I-cache 发请求;收到分支反馈后换 stream;
  它支持多个在途 fetch,并检查返回的 cache line。
- **Fetch2**([`fetch2.cc:240-340`](../src/cpu/minor/fetch2.cc#L240-L340)):
  从 Fetch1 行中提取指令,调用 ARM 解码器,按 `fetch2InputBufferSize`
  和项目宽度输出;同时更新分支预测器。
- **Decode**([`decode.cc:128-230`](../src/cpu/minor/decode.cc#L128-L230)):
  把 ARM 宏指令拆成微操作,按 `decodeInputWidth` 打包;
  如果输入不是宏指令则直接通过。
- **Execute**([`execute.cc:543-660`](../src/cpu/minor/execute.cc#L543-L660),
  [`execute.cc:1096-1480`](../src/cpu/minor/execute.cc#L1096-L1480),
  [`execute.cc:1491-1570`](../src/cpu/minor/execute.cc#L1491-L1570)):
  Evaluate 中先做 commit,再按顺序 issue 到功能单元;
  Load/Store 进入 LSQ;分支通过 `tryToBranch()` 产生 `BranchData`;
  Execute 负责计算结果、提交、产生 finally branch 信号。

Minor 没有独立 Commit 类,`Execute` 同时负责发射、执行和提交。
它的“乱序”只体现在允许提前把访存地址发到 LSQ(`executeAllowEarlyMemoryIssue`),
但指令的提交和分支解析仍然按顺序。

### 6.4 Minor 的统计特点

ARM `hello` 在 Minor 下:

- `numCycles = 98716`
- `commitStats0.numInsts = 5020`
- `IPC = 0.050853`,`CPI = 19.664542`
- `fetchStats0.numInsts = 10568`
- `executeStats0.numDiscardedOps = 1336`
- `branchPred.condIncorrect = 380`
- `branchPred.BTBMispredicted = 240`

O3 同一程序:

- `numCycles = 65608`
- `numInsts = 5020`
- `IPC = 0.076515`,`CPI = 13.069323`

这个简单 `hello` 的 IPC 都低,主要是因为程序很小,启动、系统调用、
内存/缓存未命中占比高;不能拿它代表 ARM 核在计算密集程序上的 IPC,
但能看出 O3 在这个负载上比 Minor 少约 33% 周期。

---

## 7. ARM 运行打印

### 7.1 O3 的 O3PipeView

运行:

```bash
build/ARM/gem5.opt \
  --debug-flags=O3PipeView \
  --debug-file=/tmp/o3_pipeview.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 1 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello
```

日志中每条指令会打印:

```text
O3PipeView:fetch:80750:0x00008154:0:2:  mov   fp, #0
O3PipeView:decode:81500
O3PipeView:rename:82000
O3PipeView:dispatch:82250
O3PipeView:issue:82250
O3PipeView:complete:82500
O3PipeView:retire:149250:store:0
```

这里时钟是 4GHz,1 周期 = 250 ticks。对照:

| 事件 | tick | 相对 fetch 的周期 | 对应配置 |
| --- | --- | --- | --- |
| fetch | 80750 | 0 | `Fetch` |
| decode | 81500 | +3 周期 | `fetchToDecodeDelay=3` |
| rename | 82000 | +2 周期 | `decodeToRenameDelay=2` |
| dispatch | 82250 | +1 周期 | `renameToIEWDelay=1` |
| issue | 82250 | 同周期 | IQ/dispatch |
| complete | 82500 | +1 周期 | 功能单元延迟 |
| retire | 149250 | 很晚 | 等待 ROB 头、顺序提交 |

`complete` 到 `retire` 间隔 267 个周期,是因为 O3 虽然可以提前执行,
但提交必须等 ROB 中更老的指令(比如分支、访存或系统调用指令)先退休。
这就是“乱序执行,顺序提交”的直接证据。

日志总共约 109,536 行,15,648 条 fetch/retire 记录;
说明 `O3PipeView` 是按每条动态指令的每个流水阶段来打印的。

### 7.2 Minor 的 Fetch1/Fetch2/Decode 日志

运行:

```bash
build/ARM/gem5.opt \
  --debug-flags=MinorCPU,MinorExecute,Fetch,Decode \
  --debug-file=/tmp/minor_dbg.log \
  configs/example/arm/starter_se.py \
  --cpu minor --num-cores 1 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello
```

可以看到:

```text
250:   cpus.fetch1: Fetching from thread 0
250:   cpus.fetch1: Inserting fetch into the fetch queue ... addr: 0x8140 ...
250:   cpus.fetch1: Submitting ITLB request
250:   cpus.fetch1: Got ITLB response
250:   cpus.fetch1: Issued fetch request to memory ...
79250: cpus.fetch2: Setting new PC value: (0x8150=>0x8154)...
79250: cpus.fetch2: Offering MachInst to decoder addr: 0x8150
79250: cpus.decoder: Decode: Decoded ldr instruction: 0xe59fc024
79500: cpus.decode: Passing on inst: ... pc: 0x8150 (ldr)
```

这体现了 Minor 的流水线顺序:

1. Fetch1 发 ITLB 请求并取 cache line;
2. Fetch2 从 line 中提取指令并送译码器;
3. Decode 把译码结果送入 Execute;
4. 因为 latch 延迟默认 1 周期,每个阶段在日志里错开一个周期。

日志约 323,534 行,`Fetch` 标记 2,760 次、`Decode` 标记 10,568 次。
(这里 `Decode` 也包含 Fetch2 调用 decoder 的解码日志;要区分
`cpus.decode` 阶段的 `Passing on inst` 和 `cpus.decoder` 的指令译码。)

### 7.3 关键 stats 汇总

| 统计 | O3 | Minor |
| --- | ---: | ---: |
| `simTicks` | 16,401,750 | 24,679,000 |
| `numCycles` | 65,608 | 98,716 |
| committed instructions | 5,020 | 5,020 |
| committed ops | 5,825 | 5,825 |
| IPC | 0.076515 | 0.050853 |
| CPI | 13.069323 | 19.664542 |
| fetch insts | 13,209 | 10,568 |
| decoded insts | 11,654 | 10,568 |
| renamed insts | 10,305 | 无(无 rename) |
| executed insts | 7,567 | 5,020 |
| branch mispredicts | commit 422 / IEW 441 | `condIncorrect 380` |
| squashed insts | commit 3196 | `numDiscardedOps=1336` |
| ROB/IQ/LSQ stalls | ROBFull 37、IQFull 4、LQ 17、SQ 1723 | 无 ROB/Rename 概念 |

在 fetch 自身的状态统计中,`icacheWaitResponse` 占 34.52%(7,384 个周期);
它相对 CPU 总周期 65,608 的比例是 11.25%。这说明即使有乱序执行,
取指仍经常被 I-cache 响应卡住。
Rename 的 `SerializeStall` 占 19.73%,因为 `hello` 里系统调用/串行指令
会让流水线等待 ROB 清空。

这些数字说明:分析流水线不能只看“宽度”和“ROB 大小”;
真正的瓶颈常常来自**取指、分支、访存和串行化指令**。

---

## 8. gdb 和 clangd 证据

### 8.1 O3:Commit::tick 调用栈

```bash
gdb -q -batch \
  -ex 'break src/cpu/o3/commit.cc:600' \
  -ex 'run configs/example/arm/starter_se.py --cpu o3 --num-cores 1 --mem-channels 1 tests/test-progs/hello/bin/arm/linux/hello' \
  -ex 'bt 8' \
  --args build/ARM/gem5.opt
```

关键栈:

```text
#0 gem5::o3::Commit::tick(...) at src/cpu/o3/commit.cc:601
#1 gem5::o3::CPU::tick(...) at src/cpu/o3/cpu.cc:390
#2 std::function<void()>::operator()
#3 gem5::EventFunctionWrapper::process(...) at src/sim/eventq.hh:1162
#4 gem5::EventQueue::serviceOne(...)
#5 gem5::doSimLoop(...)
```

这证明 O3 的流水线推进是事件队列调用 `CPU::tick()`,
再由 `CPU::tick()` 调 `Commit::tick()`;并不是每个周期都有一条独立事件
直接调用 Commit,而是整个 CPU 一个整体 tick 事件。

### 8.2 Minor:Execute::evaluate 调用栈

```bash
gdb -q -batch \
  -ex 'break src/cpu/minor/execute.cc:1491' \
  -ex 'run configs/example/arm/starter_se.py --cpu minor --num-cores 1 --mem-channels 1 tests/test-progs/hello/bin/arm/linux/hello' \
  -ex 'bt 8' \
  --args build/ARM/gem5.opt
```

关键栈:

```text
#0 gem5::minor::Execute::evaluate(...) at src/cpu/minor/execute.cc:1492
#1 gem5::minor::Pipeline::evaluate(...) at src/cpu/minor/pipeline.cc:133
#2 gem5::Ticked::processClockEvent(...) at src/sim/ticked_object.cc:65
```

注意 `Pipeline::evaluate()` 在 line 133 先调用 `execute.evaluate()`,
正好符合源码中的“倒序执行阶段”设计。

### 8.3 clangd / LSP

本次查询并核对了:

```bash
lsp hover --file src/cpu/o3/cpu.cc --line 368 --symbol tick
lsp references --file src/cpu/o3/rename.cc --line 535 --symbol renameInsts
lsp hover --file src/cpu/o3/iew.cc --line 1430 --symbol tick
lsp hover --file src/cpu/o3/commit.cc --line 600 --symbol tick
lsp hover --file src/cpu/minor/pipeline.cc --line 125 --symbol evaluate
lsp references --file src/cpu/minor/execute.cc --line 1491 --symbol evaluate
```

结果:

- `CPU::tick()` 的 hover 说明它“Tick CPU, calling tick() on each stage”;
- `Rename::renameInsts` 的引用显示 `Rename::tick()` 在 518/520 行调用它;
- `IEW::tick()` 的 hover 说明它会让 Dispatch、IQ、LSQ、Execute、Writeback
  各运行一周期;
- `Commit::tick()` 的 hover 说明它尝试提交指令;
- `Pipeline::evaluate` 的引用显示 `execute.cc:1491` 的 `Execute::evaluate()`
  被 `pipeline.cc:133` 调用。

---

## 9. ARM 芯片经验与容易误解的点

1. **O3 的“乱序”不等于“乱序提交”**。
   乱序只发生在 Rename 之后、Commit 之前。ROB 头永远按程序顺序退休;
   这也是为什么 `O3PipeView` 里某条指令 `complete` 很早但 `retire` 很晚。

2. **Rename 不是简单换个寄存器号**。
   它要同时维护:
   - 物理寄存器 FreeList;
   - 逻辑->物理 RenameMap;
   - 历史映射(用于 squash 回滚);
   - ROB/IQ/LQ/SQ 资源检查。
   任何一项满了都会向前级反压。

3. **Fetch 的带宽不是瓶颈时,瓶颈可能在后端资源**。
   本次 hello 中 O3 的 `SQFullEvents=1723` 远大于 `ROBFullEvents=37`,
   说明 store queue 才是这个负载里更常见的 Rename 阻塞原因。

4. **Minor 没有 ROB/Rename,但仍要处理分支和访存顺序**。
   Minor 在 Execute 中用 `BranchData` 和 `streamSeqNum/predictionSeqNum`
   标记路径;错误路径指令通过 stream 编号被丢弃,LSQ 负责访存顺序。
   它没有 O3 的“投机重命名 + ROB 退休”机制。

5. **ARM 宏指令/微操作会影响前端**。
   同一条 ARM 指令可能拆成多个 op;O3 和 Minor 都统计
   `numInsts` 和 `numOps`。Decode 阶段的宏指令展开会影响 Fetch2/Decode
   的实际吞吐。

6. **`O3_ARM_v7a_3` 是参数配置,不是真实 ARM 核的逐周期复刻**。
   它借鉴 ARM 的缓存、分支预测器和乱序参数,但源码模型是通用的
   `ArmO3CPU` + `O3CPU` 参数集。分析 ARM 芯片时,可把它当作
   “一个参数化乱序核”;分析真实 Cortex-A72/A76 或 A53/A55 需要结合
   它们的实际流水级数、发射队列、重命名资源和分支预测器。

7. **统计中的 `numCycles` 包含空闲/等待**。
   小程序的 IPC 很低并不表示模型性能差,而是工作负载启动、系统调用、
   缓存和 DRAM 延迟占比高。要看计算吞吐应该用计算密集 workload,
   并同时看 `fetch/decode/rename/iew/commit` 各阶段状态及 stall 原因。

---

## 10. 复现命令与源码索引

### 10.1 编译与运行环境

```sh
# 已有 ARM 构建
ls build/ARM/gem5.opt

# O3 + O3PipeView
build/ARM/gem5.opt \
  --debug-flags=O3PipeView \
  --debug-file=/tmp/o3_pipeview.log \
  configs/example/arm/starter_se.py \
  --cpu o3 --num-cores 1 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello

# Minor + Fetch/Decode 日志
build/ARM/gem5.opt \
  --debug-flags=MinorCPU,MinorExecute,Fetch,Decode \
  --debug-file=/tmp/minor_dbg.log \
  configs/example/arm/starter_se.py \
  --cpu minor --num-cores 1 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello

# 统计
build/ARM/gem5.opt -d /tmp/o3_pipe_stats \
  configs/example/arm/starter_se.py --cpu o3 --num-cores 1 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello

build/ARM/gem5.opt -d /tmp/minor_pipe_stats \
  configs/example/arm/starter_se.py --cpu minor --num-cores 1 --mem-channels 1 \
  tests/test-progs/hello/bin/arm/linux/hello
```

### 10.2 关键源码索引

| 内容 | 文件 |
| --- | --- |
| O3 总 tick 和阶段顺序 | [`src/cpu/o3/cpu.cc:368-400`](../src/cpu/o3/cpu.cc#L368-L400) |
| O3 阶段对象/TimeBuffer | [`src/cpu/o3/cpu.hh:421-495`](../src/cpu/o3/cpu.hh#L421-L495) |
| BAC 分支与地址计算 | [`src/cpu/o3/bac.hh:65-90`](../src/cpu/o3/bac.hh#L65-L90) |
| Fetch | [`src/cpu/o3/fetch.cc:821-840`](../src/cpu/o3/fetch.cc#L821-L840), [`src/cpu/o3/fetch.cc:930-960`](../src/cpu/o3/fetch.cc#L930-L960) |
| Decode | [`src/cpu/o3/decode.cc:562-590`](../src/cpu/o3/decode.cc#L562-L590) |
| Rename | [`src/cpu/o3/rename.cc:535-660`](../src/cpu/o3/rename.cc#L535-L660) |
| IEW | [`src/cpu/o3/iew.cc:1430-1468`](../src/cpu/o3/iew.cc#L1430-L1468) |
| Commit | [`src/cpu/o3/commit.cc:600-665`](../src/cpu/o3/commit.cc#L600-L665) |
| ROB | [`src/cpu/o3/rob.cc:193-260`](../src/cpu/o3/rob.cc#L193-L260) |
| Minor 流水线和 latch | [`src/cpu/minor/pipeline.cc:60-168`](../src/cpu/minor/pipeline.cc#L60-L168) |
| Minor Fetch1/Fetch2/Decode/Execute | [`src/cpu/minor/fetch1.cc:576-700`](../src/cpu/minor/fetch1.cc#L576-L700), [`src/cpu/minor/fetch2.cc:240-340`](../src/cpu/minor/fetch2.cc#L240-L340), [`src/cpu/minor/decode.cc:128-230`](../src/cpu/minor/decode.cc#L128-L230), [`src/cpu/minor/execute.cc:1491-1570`](../src/cpu/minor/execute.cc#L1491-L1570) |
| O3 ARM 参数 | [`configs/common/cores/arm/O3_ARM_v7a.py:163-204`](../configs/common/cores/arm/O3_ARM_v7a.py#L163-L204) |
| Minor 参数 | [`src/cpu/minor/BaseMinorCPU.py:327-445`](../src/cpu/minor/BaseMinorCPU.py#L327-L445) |
| 相关前文 | [`gem5缓存一致性.md`](gem5缓存一致性.md) |
| 相关前文 | [`gem5虚拟地址转换.md`](gem5虚拟地址转换.md) |
| 相关前文 | [`gem5总线路由.md`](gem5总线路由.md) |
