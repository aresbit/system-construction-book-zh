# 第9章: 自研单处理器系统：RISC 与 Project Oberon (Custom Single-Processor: RISC & Project Oberon)

> 原课程: System Construction, ETH Zürich, Autumn 2019
> 主讲: Felix Friedrich, Paul Reed
> 本章基于 syscon12: 自研单处理器系统补充材料（FPGA 软硬件协同设计）+ SystemBau.RISC: 从零设计的 RISC 处理器

## 一、本章概要 (Overview)

本章是全书"四大精读案例"中的**案例 3**：从逻辑门开始，自建一台完整的图形工作站系统。与第 1 章介绍的 Lilith、Ceres 不同，这次我们不买现成处理器，而是在一片**现场可编程门阵列 (FPGA)** 上自己设计指令集、自己写编译器、自己写操作系统——也就是 Niklaus Wirth 的 **Project Oberon**。在"所有权梯度"（见第 1 章 3.2 节）上，它把"未掌控的隐藏层"压缩到几乎为零：直到硅片，一切都是你的。

本讲开篇引用两句话，为整章定下基调：

> "软件在体积与迟钝上逐渐超越硬件。"——[Reiser, Addison-Wesley, 1991]（*The Oberon System*）
>
> "软件变慢的速度，比硬件变快的速度更快。"——[Wirth, IEEE Computer, 1995]（*A Plea for Lean Software*）

这两句话合起来是本章的核心动机：**与其寄望于更快的硬件来掩盖臃肿的软件，不如把系统做小、做精、做到能被一个人完整理解。** Project Oberon 的整个技术栈（编译器、操作系统、处理器）加在一起只有几万行代码，这正是"完全托管的简单系统"的极致标本。

本章要讲的三件事（对应素材的两部分）：

1. **为什么从零构建**（SystemBau.RISC 第一部分）：动机、代价、FPGA 平台的资源模型。
2. **RISC 处理器**（SystemBau.RISC 第二部分）：Wirth RISC 的指令集哲学、指令编码、数据通路，以及"为 Oberon 编译器优化指令集"的协同设计——这是第 1 章 M-code / Lilith 思想的直接后继。
3. **软硬件协同设计**（syscon12 补充材料）：用有限硬件资源灵活实现"标准硬件功能"的三个工作示例——PS/2 鼠标硬件驱动、SPI 通信、纯硬件的 VGA 显示（用 ETH 自研硬件描述语言 Lola 编写）。以及"在自己的系统上编译自己的编译器"（自举）。

与前后章节的关系：第 8 章在 A2 多核上完成了并发理论的最后一块拼图；本章离开"商用硬件"，进入"自研硬件"。第 10 章在此基础上进入自研多处理器 SystemBau。所以第 9、10 章是"从消费者到设计者"的复位——**芯片不再是系统的天花板，指令集与微架构本身也是系统软件的一部分。**

## 二、核心概念与数学基础 (Core Concepts & Math)

### 2.1 从零构建：动机与代价 (Why Build from Scratch)

[Wirth & Gutknecht, Springer, 1992] 的 Project Oberon 是一个完整的单处理器个人电脑：硬件（RISC 处理器）、操作系统（Oberon OS）、编译器（Oberon 编译器）三者一同设计、一同交付。它"不是玩具"：完整、自举、可日用。为什么要在商用系统"足够好"的时候从零开始？本讲的答案分成两组，本身就是一次冲突域取位（见第 1 章 2.5 节）：

| 从零构建的理由 | 从零构建的代价 |
|---|---|
| 设计清晰：一眼看清该在哪里扩展、修 bug | 重复造轮子 ("reinventing the wheel") |
| 灵活：只基于问题领域与经验，没有"包袱" | 需要更多底层知识 |
| 减少依赖、增加掌控、减少意外 | 第一次做，工作量可能更大 |
| 按时按预算交付，成为竞争优势 | 有被低估的风险（容易想当然） |
| 在 IoT、医疗等场景中"知道里面是什么"（可信、安全） | 组件选择受限，不适合短线项目 |

值得注意最后一条"信任/安全"理由：当系统里运行着医疗设备或物联网固件时，"知道每一层里面到底是什么"本身就是安全需求。这正是"完全托管"在现代的意义——不信任黑盒。

所有权梯度回顾（对照第 1 章 3.2 节的表）：

| 案例 | 你拿到的 | 你自建的 |
|---|---|---|
| 1 Minos | 现成 ARM 芯片 | 内核、驱动、调度 |
| 2 A2 | 现成 x86 多核 | 内核、同步、GC |
| **3 RISC** | **FPGA 逻辑门** | **处理器、指令集、编译器、图形 OS** |
| 4 SystemBau | FPGA 逻辑门 | 处理器 + 片上网络 + 编译器 |

### 2.2 FPGA：可配置硬件的资源模型 (Configurable Hardware)

**现场可编程门阵列 (FPGA)** 不是"运行程序的 CPU"，而是一片可以按比特流 (bitstream) 重新布线、重新配置的逻辑电路。它的基本构件：

- **查找表 (look-up table, LUT)**：实现一个布尔函数（真值表）。一个 $$n$$ 输入的 LUT 本质是 $$2^n$$ 位的 SRAM，可以例化 $$2^{2^n}$$ 个不同的布尔函数：
$$
\#F_n = 2^{2^{n}}, \qquad n = 4 \implies \#F_4 = 2^{16} = 65536
$$
  即一个 4 输入 LUT 能实现任意 4 输入布尔函数。
- **D 型触发器 (D-type flip-flop, DFF)**：从一个时钟到下一个时钟保存 1 位状态。通常一个"逻辑单元 (logic cell, LC)" = LUT + DFF + 进位逻辑。
- **布线资源 (routing)**：把各单元连接起来（含全局时钟等专用布线）。
- **块 RAM (block RAM, BRAM)**：存放组织化的数据。
- **硬核 (hard cores)**：SPI / I2C / 内存接口硬核、JTAG 控制接口。
- **DSP 单元**：乘加 (multiply-accumulate) 等。

典型资源量级（本课程的板子）：Lattice iCE40HX4K-tq144，**7680 个 LUT**、128 Kbit BRAM，价格约 6 美元；而高端 Xilinx Ultrascale XCVU440 有 250 万 LUT、约 77000 美元。RISC0 核（处理器 + 定时器 + SPI）只占约 **3K LUT、850 个触发器**——所以一片几美元的芯片就能装下一台完整的自研计算机。

**硬件/软件边界被重新划分。** 传统上只有固件给硬件以"人格"，创新掌握在少数大公司手里；可配置硬件把"设计自己硬件"的能力平民化，催生了新的**软硬件协同设计 (software/hardware co-design)** 学科。代价是：软硬件交界处的知识不再是可选项，而是竞争优势的必要条件。

### 2.3 RISC 与 CISC 之辩：译码代价与语义鸿沟 (RISC vs CISC)

**精简指令集计算机 (RISC)** 不是"指令更少"，而是**指令更规整、形状固定、译码简单、每条指令消耗可预测的时钟**。把它与 CISC 对立起来，可以用三把尺子量化：

**第一把尺子：语义鸿沟。** 回顾第 1 章 2.2 节的定义：一门语言 $$L$$ 与一台机器 $$M$$ 之间的语义鸿沟是执行程序 $$P$$ 所需的机器指令数与语言级构件数之比：
$$
G(L, M) = \frac{N_{\text{instr}}(P)}{N_{\text{lang}}(P)}
$$
鸿沟越大，编译/解释工作越重。RISC 用"足够丰富的寻址方式 + 寄存器 + 立即数"把常见高级语言构形压缩到 1–2 条指令（见 2.7 节），在不动用复杂译码的前提下把鸿沟做薄。

**第二把尺子：译码代价。** 设指令 $$I_i$$ 的译码时间为 $$t_{\text{decode}}(I_i)$$，平均译码延迟为：
$$
\bar{T}_{\text{decode}} = \frac{1}{N} \sum_{i=1}^{N} t_{\text{decode}}(I_i)
$$
- **固定长度指令（RISC）**：取指即 PC 增 1（一次常量增量，不需要等待译码结果），译码是纯组合函数 $$D: \{0,1\}^{32} \to \text{control}$$，$$t_{\text{decode}}(I) = t_0$$ 常数。PC 更新与译码并行，无串行依赖。
- **变长指令（CISC）**：指令长度 $$L(I)$$ 本身是译码产物，于是 $$PC \leftarrow PC + L(I)$$ 产生"先译码、后回写 PC"的串行依赖；前缀解析与操作码映射需要更多级逻辑。平均译码延迟变大，且需要预译码 (predecode) 阶段或微码 ROM。

**第三把尺子：代码密度。** 固定 32 位指令每条占 4 字节，密度天然低（Thumb 等 16 位子集能把密度提到约 65%）。CISC/变长编码密度更高，但换来的是第二把尺子上的损失。这是一条帕累托前沿：**密度与译码简单性不可兼得**，RISC 选择站在"译码简单"一端，用寄存器 + 编译器去补偿密度（编译器为常用构形生成短序列，见 2.7 节）。

为什么 RISC 在同样硅片上能更快？因为译码省下来的晶体管与逻辑深度被投入了数据通路：更大的寄存器堆、更快的 ALU、更深的流水线。用临界路径公式看：
$$
T_{\min} = t_{\text{cq}} + t_{\text{comb}} + t_{\text{setup}}, \qquad f_{\max} = \frac{1}{T_{\min}}
$$
固定形状的指令让 $$t_{\text{comb}}$$（译码 + 数据通路组合延迟）最短、最可预测，于是 $$f_{\max}$$ 更高；同时每指令周期数 (CPI) 收敛到接近 1，吞吐 ≈ $$f_{\max} \times \frac{1}{CPI}$$ 双向受益。

### 2.4 Wirth RISC 指令集：寄存器、寻址与编码 (The RISC Instruction Set)

本课程的处理器 **RISC0** 是 Paul Reed 在 Lattice FPGA 上实现的 Wirth RISC（Wirth 的 RISC 最初是《Compiler Construction》课程的 32 位虚拟机目标）。它的设计要点（对照 RISC5 参考实现）：

- **16 个通用 32 位寄存器** R0–R15；R15 由硬件固定为**链接寄存器 (link register)**（branch-and-link 自动写回），编译器约定 R14 = 栈指针 SP、R13 = 静态基址 SB（全局变量基址）、R12 = 模块表指针 MT（见 4.1 节汇编注释）。
- **Harvard 结构**：指令存储器与数据存储器分离（RISC0 为 2K 字数据 RAM + 独立指令存储器）。
- **16 条算术/逻辑指令**（寄存器-寄存器与寄存器-立即数两种形态），加**装载/存储（字与字节）**与**条件分支（含分支-链接）**，8 个条件及其相反，标志位 **NZCV**。
- **桶形移位器 (barrel shifter)**：一条指令内完成任意位移/循环移位（见 2.6 节）。
- **硬件浮点**是可选项（本课程 RISC0 省略，仅整数）。

**指令编码**。所有指令为固定 32 位，按用途分四种格式（字段均取自权威参考实现 RISC5）：

```text
格式 0  寄存器-寄存器:
 31 30 29 28 |27     24|23     20|19     16|15          0
 p=0 q=0     |   ra    |   rb    |   op    |   rc(仅bit3:0)  立即数(=0)
             |  目标    |  源B    |  操作    |   源C(bit3:0)

格式 1  寄存器-立即数:
 31 30 29 28 |27     24|23     20|19     16|15          0
 p=0 q=1 u=0 |   ra    |   rb    |   op    |      im(16位)
             v: 1=符号扩展

格式 2  装载/存储（内存寻址: 基址+偏移, 无内存操作数）:
 31 30 29 28 |27     24|23     20|19              0
 op Ldr/Str |   ra    |   rb    |     off(20位)
 u=0 装载    v: 1=字节
 u=1 存储

格式 3  分支:
 31 30 29 28 |27     24|23              0
 p=1 q=1     |  cond  |     off(24位)
 u=0 寄存器间接  v=1=分支-链接(R15:=PC+1)
 u=1 PC相对(PC:=PC+1+off)   cond 的 bit27=取反
```

对应到 ORG.Mod（Oberon 编译器的代码生成器）里，四条发射例程给出了完全一致的字段布局：`Put0` 把 `a` 放 [27:24]、`b` 放 [23:20]、`op` 放 [19:16]、寄存器 `c` 放 [3:0]；`Put1` 置 bit30（立即数）并用 `v`（bit28）做负数符号扩展；`Put2` 把 `op=Ldr(8)/Str(10)` 放 [31:28]、`off` 放 [19:0]；`Put3` 把 `op+12` 放 [31:28]、`cond` 放 [27:24]、`off` 放 [23:0]。

**16 条算术/逻辑指令**（格式 0/1）：

| op | 助记符 | 语义 | op | 助记符 | 语义 |
|---|---|---|---|---|---|
| 0 | MOV | 传送/装载立即数 | 8 | ADD | 加（可带进位） |
| 1 | LSL | 逻辑左移 | 9 | SUB | 减（可带借位；CMP 别名） |
| 2 | ASR | 算术右移 | 10 | MUL | 乘（u 选有/无符号） |
| 3 | ROR | 循环右移 | 11 | DIV | 除（余数入辅助寄存器 H） |
| 4 | AND | 位与 | 12 | FAD | 浮点加（可选硬件） |
| 5 | ANN | 与反（B & ~C） | 13 | FSB | 浮点减（可选） |
| 6 | IOR | 位或 | 14 | FML | 浮点乘（可选） |
| 7 | XOR | 位异或 | 15 | FDV | 浮点除（可选） |

寻址方式刻意极少：寄存器、立即数、基址+偏移（装载/存储专用），没有内存操作数、没有自动增量、没有复杂索引。**所有运算都发生在寄存器之间，内存只经由显式的装载/存储**——这是 RISC 的 load/store 原则，也正符合"指令集为编译器优化"的设计（编译器总能生成两三条小指令完成复杂访问，见 2.7 节）。

**8 个条件及其相反。** 分支条件的编码是"3 位条件选择 + bit27 取反"，于是 8 个条件每个都有一个相反版本（这正是"8 conditions and their opposite"）：

| cc | 条件 (ins[27]=0) | 语义 | 相反 (ins[27]=1) |
|---|---|---|---|
| 0 | MI（N） | 结果为负 | PL |
| 1 | EQ（Z） | 相等 | NE |
| 2 | CS（C） | 无符号进位（≥） | CC |
| 3 | VS（OV） | 有符号溢出 | VC |
| 4 | LS（C∨Z） | 无符号≤ | HI |
| 5 | LT（S=N⊕OV） | 有符号< | GE |
| 6 | LE（S∨Z） | 有符号≤ | GT |
| 7 | AL（1） | 恒真 | 恒假 |

条件逻辑的核心式：
$$
S = N \oplus OV, \qquad \text{cond} = \text{ins}[27] \oplus f(\text{cc})
$$
其中 $$f(0)=N,\ f(1)=Z,\ f(2)=C,\ f(3)=OV,\ f(4)=C\lor Z,\ f(5)=S,\ f(6)=S\lor Z,\ f(7)=1$$。比较被折叠成算术：编译器发射一条 `SUB`（CMP）设置标志，随后一条 `BC`（branch-conditional）按关系译码跳转——正好是第 1 章 4.1 节 ARM 谓词化的表兄弟。

**标志位与进位/溢出的数学。** 标志 NZCV 由每次写寄存器时更新；对 ADD/SUB，硬件按下式推导进位与溢出。对最高位全加器，设输入 $$x,y$$、进位输入 $$c_{\text{in}}$$：
$$
s = x \oplus y \oplus c_{\text{in}}, \qquad c_{\text{out}} = xy \lor c_{\text{in}}(x \oplus y)
$$
于是无符号进位 $$C = c_{\text{out}}$$，有符号溢出：
$$
V = c_{\text{out}} \oplus c_{\text{in}}
$$
RISC5 的硬件实现正是用"结果符号 sa、操作数符号 sb/sc"的组合逻辑同时给出 $$C$$ 与 $$OV$$（见 3.2 节代码）。这就是比较、分支与条件执行全部正确性的根源：**一条算术指令同时交付数值与标志，比较不消耗额外指令。**

**一个编码实例。** 课程幻灯片给出的示例是 `ADD R1 R0 42`。按格式 1（寄存器-立即数）编码：p=0, q=1, u=0, v=0（42 非负，无需符号扩展），ra=1, rb=0, op=8, im=42：
$$
\underbrace{0100}_{31:28} \underbrace{0001}_{27:24} \underbrace{0000}_{23:20} \underbrace{1000}_{19:16} \underbrace{0000000000101010}_{15:0} = \text{0x4108002A}
$$
- `ROR R0 R0 12`（循环右移 12）→ `0100_0000_0000_0011_0000_0000_0000_1100` = 0x4003000C；
- `MOV R1 R0 -60`（负数立即数，置 v 符号扩展）→ 0x5100FFC4；
- `STR R0 R1 0`（写内存映射端口，格式 2，Str=10）→ 0xA0100000。

### 2.5 寄存器机 vs 栈机；寄存器窗口 vs 平面寄存器 (Registers, Stacks, Register Windows)

第 1 章 2.3 节讲过的 M-code / Lilith 是**栈机**：操作数压栈、指令弹出操作再压回结果，硬件直接执行中间代码。本课程的 RISC 走**寄存器机**路线。两者在访存流量上的差别可以精确比较。以表达式 $$a + b + c$$（$$a,b,c$$ 为局部变量）为例：

| 栈机（M-code 风格） | 寄存器机（RISC） |
|---|---|
| LDL a；LDL b；ADD；LDL c；ADD；STL a | LDR R0, SP, a；LDR R1, SP, b；ADD R2, R0, R1；LDR R1, SP, c；ADD R2, R2, R1；STR R2, SP, a |
| 6 条指令，其中 6 次栈访问（压栈/弹栈），需经内存或顶层栈寄存器 | 6 条指令，中间结果全部在寄存器堆，内存访问只发生在显式 load/store |

一般地，对一棵表达式树，栈机每个二元操作至少要经过"弹出两操作数、压回一结果"的路径（至多一两个顶层操作能被顶层寄存器吸收），内存/栈流量随操作数规模线性增长；寄存器机把中间结果放在寄存器堆里，流量只取决于**活跃值个数**是否超过寄存器堆容量。设需要 $$r$$ 个同时活跃的值，寄存器堆可用 $$R=11$$ 个（R0–R11），则溢出次数 $$s = \max(0, r - R)$$，代价：
$$
\text{spill cost} = 2 \cdot s \ \text{(存一次、再取一次，各一次访存)}
$$
Oberon 的表达式通常 $$r \le 4$$，所以 $$s=0$$，寄存器机在表达式求值上做到**零额外访存**，而栈机每个操作都跨内存接口。

**寄存器窗口 (register window)** 是另一类 RISC（如 SPARC）为加速过程调用而设的机制：把寄存器堆分成若干窗口，每次调用/返回切换窗口，避免把被调用者寄存器压栈/弹栈。它的量化账：

- 面积：设 $$N_{\text{win}}$$ 个窗口、每窗口 $$W$$ 个寄存器，面积与平面寄存器堆之比约
$$
\frac{N_{\text{win}} \times W \times 32}{16 \times 32}
$$
（SPARC 为 128+ 寄存器，是 16 个平面寄存器的 8 倍。）
- 收益：每次调用省下约 $$2W$$ 次访存（保存 + 恢复）。
- 代价：窗口深了要触发**窗口溢出/下溢陷阱**（overflow/underflow trap），把老窗口存进内存——恰恰是窗口想省掉的访存，在递归深时原样奉还。

Wirth RISC 的取舍非常清晰：**16 个平面寄存器 + 编译器管理的按需保存**。因为 Oberon 编译器精确知道每个过程的活跃寄存器集合（通常 0–3 个），每次调用只存"确实活的"那几个：
$$
\text{每次调用代价} \approx 2k \ \text{访存}, \quad k = \text{平均存活被调用者保存寄存器数} \ll W
$$
当 $$k < W/2$$ 时窗口是净亏的。这是一次教科书式的"简化设计推理"：**不为低概率的深递归场景，预先支付一块大寄存器堆的硅片代价。** 编译器信息（k 很小）直接否决了硬件机制（窗口）。

### 2.6 桶形移位器与计数器：组合深度 vs 时钟周期 (Barrel Shifter and Counters)

**桶形移位器**一次组合地完成任意 k 位的移位/旋转，而不是逐位串行。RISC5 把旋转量拆成 $$k = k_0 + 4k_1 + 16k_2$$（$$k_0,k_1 \in [0,3]$$，$$k_2 \in \{0,1\}$$），用三级多路选择器（按 1、4、16 的增量）完成：
$$
T_{\text{rot}} \le 3 \cdot t_{\text{mux}} \ll \mathbb{E}[k] \cdot T_{\text{clk}} = 15.5\,T_{\text{clk}}
$$
对比串行移位寄存器（每拍移一位）要 $$k$$ 拍。这就是第 4 章 MAX7219 驱动里 `ROR` 敢被随手用来做"频率分频"和"查表取位"的原因——旋转在硬件里只是一次组合操作。

**计数器**是另一处"组合深度 vs 时钟"的取舍（本讲上机练习 1c/1d 专门对比）。行波计数器 (ripple counter) 把每一级的 DFF 输出接到下一级时钟，位与位串行翻转：
$$
T_{\text{ripple}} \approx \sum_{i=1}^{n} t_{\text{stage},i} \sim n \cdot t, \qquad f_{\text{max, ripple}} \approx \frac{1}{n \cdot t}
$$
同步计数器 (synchronous counter) 所有位在同一时钟沿更新，进位链在单个周期内组合完成：
$$
f_{\text{max, sync}} = \frac{1}{t_{\text{cq}} + n \cdot t_{\text{carry}} + t_{\text{setup}}}
$$
同步计数器每条进位链多占一块进位 LUT，但最高时钟频率高一个数量级（且输出无毛刺）。上机练习里把 Blinky 从同步改成行波后"资源下降、时序变差"，正是这条公式的物理体现——**省下的资源与丢掉的频率之间的交换率，是冲突域在计数器上的又一次投影。**

### 2.7 编译器与指令集协同设计 (Compiler/ISA Co-design)

第 1 章的 Lilith 教给我们的核心是：让编译器中间代码*成为*硬件指令，从根上消灭解释器那一层。Wirth RISC 是同一思想的第二代——只不过这次编译器直接面向寄存器机指令集，不再有中间栈代码。逐条看 Oberon 编译器（ORG.Mod）实际发射的模式，指令集的每个特征都对应一个高概率的编译产物：

| 指令/特征 | 编译器用途（来自 ORG.Mod 发射模式） |
|---|---|
| LDR/STR 基址+偏移 | 局部变量经 SP：`Put2(Ldr, RH, SP, x.a + frame)`；全局变量经 SB：`Put2(Ldr, RH, SB, x.a)`；记录字段、数组元素各一条指令 |
| ADD/SUB 带 16 位立即数 | 常量加法、步进、指针偏移 `x + k`；`Cmp` 是 SUB 的别名，用于比较后置标志 |
| MOV 立即数（含 u 高位形态） | 32 位常数分两条 MOV 拼装：`Put1a` 对超 16 位常量自动拆成 `Mov+U`（高半）`+ Ior`（低半） |
| AND/ANN/IOR/XOR | Oberon 的 SET 类型（集合位运算）直接映射 |
| BC + 标志 | 关系比较 `=  #  <  <=  >  >=` 由 relmap 映射到 EQ/NE/LT/LE/GT/GE，一条 CMP + 一条 BC |
| BL / BR 7, LNK | 过程调用/返回，R15 硬件链接；`Put3(BLR, cond, ...)` 兼作陷阱入口 |
| ROR | 位操作（MAX7219 的 `Map`/`ShowHex32` 全靠它） |
| 字节装载/存储（v 位） | CHAR/BYTE 数据（RISC0 练习刻意只用 INTEGER） |
| MUL/DIV（可选硬件） | 整数乘除不再调库函数 |

**协同设计的收益**在 2.3 节的框架里可以精确表述：因为指令集形状与编译器发射模式一一对应，语义鸿沟 $$G(L,M)$$ 小、译码 $$t_{\text{decode}}$$ 固定、每条算术指令 1 拍完成，所以**编译器可以假设"算术即单拍"**，代码生成器就变成简单的"把 AST 翻译成固定模板"而无需做深度窥孔优化。编译器简单 → 编译器可以小 → 编译器可以自举（见 3.6 节）。这就是"指令集为 Oberon 编译器优化"的完整因果链。

## 三、算法与实现 (Algorithms & Implementation)

### 3.1 FPGA 开发流程：综合、布局、时序 (FPGA Toolchain)

FPGA 上"写软件"（这里指 HDL）与写普通软件完全不同：**一切都是并行的、有独立的时钟概念、受资源总量约束**。硬件描述语言 (HDL) 用于文本化描述数字电路，同一份源码既可仿真又可综合。商业例子是 (System)Verilog、VHDL；ETH 自研的有 **Lola** 与 Active Cells。

从 HDL 到比特流的流水线：

1. **综合 (synthesis)**：把 HDL 翻译成由门与连线组成的逻辑网表 (netlist)。
2. **工艺映射 (technology mapping)**：映射到具体芯片家族的逻辑单元（如 iCE40 的 LC）。
3. **布局 (placement)**：把单元放到目标芯片的物理位置。
4. **布线 (routing)**：连接各已布局单元。
5. **比特流生成 (bitstream)**：编码成配置芯片的位流。
6. **时序分析 (timing analysis)**：检查所有延迟是否满足要求——这是最后一关也是最重要的"编译器报告"。

本课程用完全开源的工具链：`yosys`（综合）、`arachne-pnr`（布局布线）、`icepack` + `dfu-util`（比特流与下载）、`icetime`（时序）。一次典型的"纯硬件点灯"流程（Blinky 练习）：

```text
yosys -p 'synth_ice40 -blif blinky.blif' Blinky.v        # 综合到网表
arachne-pnr -d 8k -P tq144:4k -o blinky.asc -p Blinky.pcf blinky.blif  # 布局布线
icepack blinky.asc blinky.dfu && dfu-util -D blinky.dfu  # 打包并烧录
icetime -d hx8k -P tq144:4k -p Blinky.pcf blinky.asc     # 时序检查
```

关键教训（本讲反复强调）：**实际的最高频率是设计的一部分，不是工具设定的。** `icetime` 估算最长传播路径、给出全设计的最高频率，但你的设计必须自己去满足目标时钟——工具只是裁判，不是教练。每条组合路径都要满足：
$$
T_{\min} = t_{\text{cq}} + t_{\text{comb}} + t_{\text{setup}}
$$
而 $$t_{\text{comb}}$$ 取决于你如何组织逻辑（见 2.6 节的计数器对比）。

### 3.2 RISC0 数据通路与执行时序 (Datapath and Cycle Timing)

RISC0 的核心是一条极简单周期数据通路（参考 RISC5 实现）：程序计数器 **PC**、指令寄存器 **IR**、16×32 寄存器堆 **R**、ALU + 桶形移位器、标志寄存器 **NZCV**、辅助寄存器 H（存放除法余数），以及指令/数据存储接口。译码是纯组合逻辑：

```verilog
// RISC5 / RISC0 参考：指令字段抽取与译码
wire p, q, u, v, w;                 // 顶层字段（p=bit31, q=bit30, u=bit29, v=bit28, w=bit16）
wire [3:0] op, ira, irb, irc;       // 操作码与寄存器字段（各 4 位）
wire [2:0] cc;                      // 条件选择
wire [15:0] imm;  wire [19:0] off;  wire [23:0] offL;

assign p = ins[31];  assign q = ins[30];  assign u = ins[29];  assign v = ins[28];
assign cc  = ins[26:24];  assign ira = ins[27:24];  assign irb = ins[23:20];
assign op  = ins[19:16];  assign irc = ins[3:0];
assign imm = ins[15:0];   assign off = ins[19:0];   assign offL = ins[23:0];

// 指令分类
assign MOV = ~p & (op == 0);  assign LSL = ~p & (op == 1);  ...  assign ADD = ~p & (op == 8);
assign LDR = p & ~q & ~u;  assign STR = p & ~q & u;  assign BR = p & q;

// 分支条件（8 条件 + 取反）
assign S = N ^ OV;
assign cond = ins[27] ^
  ((cc == 0) & N | (cc == 1) & Z | (cc == 2) & C | (cc == 3) & OV |
   (cc == 4) & (C|Z) | (cc == 5) & S | (cc == 6) & (S|Z) | (cc == 7));

// 停顿条件：内存访问、乘除单元、外部视频 DMA
assign stall = stallL | stallM | stallD | stallX;
assign stallL = (LDR|STR) & ~stall1;

// PC 与写回（边沿触发）
assign nxpc = PC + 1;
assign pcmux = ~rst ? StartAdr :
  stall ? PC :
  (BR & cond & u)   ? offL[21:0] + nxpc :   // PC 相对分支
  (BR & cond & ~u)  ? R[ins[3:0]][23:2] : nxpc;  // 寄存器间接分支
always @ (posedge clk) begin
  PC   <= pcmux;
  IR   <= stall ? IR : codebus;      // 停顿期间保持当前指令
  R[ira0] <= regwr ? regmux : A;     // 写回寄存器堆（iRa0=BR?15:LNK）
  N <= regwr ? regmux[31] : N;  Z <= regwr ? (regmux == 0) : Z;
end
```

**执行时序**（每条指令的平均周期数模型）：

| 指令类别 | 周期数 | 说明 |
|---|---|---|
| 算术/逻辑、分支 | 1 | 单周期完成 |
| 装载/存储 LDR/STR | 2 | 第 1 拍给出地址，第 2 拍数据就位（`stallL`） |
| MUL / DIV | 多拍 | 独立乘/除单元自锁存，忙时 `stallM`/`stallD` |
| 总线竞争（视频 DMA） | 1 | 视频控制器窃取代码总线周期时 `stallX` |

用停顿概率 $$\{P_i\}$$ 与停顿长度 $$\{L_i\}$$ 计算有效吞吐：
$$
IPC_{\text{eff}} = \frac{1}{1 + \sum_{i} P_i L_i}
$$
乘除在 RISC0 上比较罕见（编译器只在确实需要时发射），所以 $$P_{\text{MUL}} L_{\text{MUL}}$$ 项很小；大多数程序 $$IPC_{\text{eff}} \approx 1$$。**RISC0 走"单周期 + 显式停顿"而非深流水线**，换来的是译码/控制逻辑的极小面积与可预测时序——这正符合 2.6 节"简化设计推理"的精神。

**内存映射 I/O (memory-mapped I/O)。** 外设被映射到地址空间顶部的一块保留区（RISC5Top 中 `ioenb = (adr[23:6] == 18'h3FFFF)` 译码，`iowadr = adr[5:2]` 选端口）。课程 RISC0 用负数取址：端口基址在 `0FFFFFFC0H`（即 -64），于是 LED 在 -60、SPI 数据在 -48、SPI 控制在 -44。它们对应的端口号（与参考实现的端口表一致）：

| iowadr | 读（输入） | 写（输出） |
|---|---|---|
| 0 | 毫秒计数器 | — |
| 1 | 开关/按键 | **LED**（课程 RISC0 地址 -60） |
| 2 | RS-232 数据 | RS-232 数据（启动） |
| 3 | RS-232 状态 | RS-232 控制 |
| 4 | **SPI 数据（接收）** | **SPI 数据（启动发送）**（地址 -48） |
| 5 | **SPI 状态（就绪位 bit0）** | **SPI 控制（片选/速度）**（地址 -44） |
| 6 | PS/2 键盘 | — |
| 7 | 鼠标 | — |
| 8 | GPIO 数据 | GPIO 数据 |
| 9 | GPIO 三态控制 | GPIO 三态控制 |

端口 4 与 5 共址异义：**写 = 控制，读 = 状态**。这正是 SPI 软硬件分工的关键（见 3.3 节）。

### 3.3 SPI：把"标准硬件"做简单——硬件只放移位寄存器 (SPI, Simplified)

SPI 是现代低引脚数的同步串行通道（一条时钟 SCLK、一条出 MOSI、一条进 MISO、每设备一条片选 SS）。本课程 RISC0 的 SPI 设计哲学是：**硬件只做最无聊、最不能出错的部分——一个收发共用的移位寄存器；其余全部交给软件。** 从 RISC5Top 与 SPI.v 看，控制信号（片选、速度）由软件写控制端口操纵，软件轮询就绪位等待传输完成，传输结束后读回数据。于是：

- **芯片选择、协议帧格式（前导、命令/数据区分）、16 位 vs 32 位分组**——全是软件的活；
- RISC0 的 SPI 因此"比典型 ARM SoC 的 SPI 简单得多"：没有复杂的 DMA、环形缓冲、中断状态机；
- 代价是每次传输都要软件参与（轮询而非硬件中断/DMA）。

**软件 SPI（bit-banging）与硬件 SPI 的代价对比**（把"标准硬件"做在软件里的自由度问题）：

$$
\text{bit-bang 每 32 位字代价} \approx 32 \times 4 = 128\ \text{条指令}
$$
$$
\text{硬件移位寄存器每 32 位字代价} \approx O(1)\ \text{条指令（写数据 + 轮询就绪）}
$$

硬件 SPI 的时钟是独立分频的（SPI.v 里 fast = clk/3，slow = clk/64，25MHz 下约 8.3MHz / 400KHz），而 bit-bang 受 CPU 时钟与指令数约束。**省下的是 CPU 周期，付出去的是几百个 LUT**；当你有 7680 个 LUT 而 CPU 时间宝贵时，这是笔合算的买卖。反过来，第 5 章在 ARM 上对 MMC/SD 用的正是 bit-bang（没有合适硬件 SPI 时用 GPIO 模拟）——这就是"用软件实现标准硬件功能"的另一面：**灵活性的代价是速度，可移植性的代价是简单。** 同一条产品线，软硬件分工的位置是可以移动的。

### 3.4 PS/2 鼠标：软硬件分工的再划分 (Software/Hardware Co-design: the Mouse)

**标准软件驱动路径。** 典型的 PS/2（或 USB）鼠标工作方式中，软硬件各司其职：

1. 硬件把串行数据接收进移位寄存器；
2. 移动包按"起始位 + 8 数据位 + 奇偶位 + 停止位"逐字节传输；
3. 每个字节的接收完成**中断处理器**，处理器把字节存入缓冲区；
4. 软件解释数据包并更新鼠标指针位置；
5. 软件必须保证缓冲区不会满——**这在实践中真的会溢出**（见下面的账）。

数据率账：PS/2 每字节 11 位（start + 8 数据 + parity + stop），3 字节一包；标准报告率最高约 100 包/秒，即 300 字节/秒。参考实现里 16 字节 FIFO 能撑：
$$
\text{FIFO 容纳时长} \approx \frac{16\ \text{字节}}{300\ \text{字节/秒}} \approx 53\ \text{ms}
$$
如果 GUI 忙（重绘、磁盘、网络）超过约 50ms 没读鼠标，缓冲就满、包就丢、指针就"跳"。而软件驱动每个包要处理 **3 个字节级中断**（每个包 3 字节）——每秒最多 300 次中断，仅仅是鼠标。

**硬件驱动方案（MouseP）**：受 Wirth 的 MouseX 直接正交编码接口启发，把**整个 3 字节 PS/2 数据包**接收进一个 32 位移位寄存器，只挑出需要的位、丢弃其余（奇偶校验位直接扔掉），硬件持续累加 x/y 位移并报告当前鼠标位置给软件。它甚至通过**预装载移位寄存器**来自动发送 F4 初始化字节（"开始上报"命令），后续还扩展支持微软滚轮键使能。软件从此不再看到任何中断、不再管理缓冲区——只在需要指针位置时读一次端口。**中断率从每包 3 次降为 0，缓冲及其溢出病理从设计上被消灭。**

这里的取舍完美呼应 2.1 节的"灵活实现标准硬件"：**把协议状态机从软件搬到硬件，成本是几十个触发器，收益是确定性（无丢包、无中断风暴）。** 而 PS/2 这种"窄、慢、结构固定"的协议，恰恰是硬件化的最佳候选（详见 4.5 节的逐行代码）。

### 3.5 VGA 与 Lola：纯硬件的显示输出 (VGA Timing and the Lola Worked Example)

视频信号怎么产生？VGA（模拟）逐像素输出 RGB 强度与两个同步脉冲；HDMI（数字）把像素与时钟打包成差分串行流。本讲的"工作示例"用一个**完全在硬件里实现的应用**展示 VGA：用 ETH 自研的硬件描述语言 **Lola**（Wirth 设计）逐步搭出：

1. 生成水平/垂直同步与固定图案；
2. 建立仿真测试台（VIDExTest.v）；
3. 加边框与光标；
4. 输入 I2S 音频数据存入 BRAM；
5. 把 BRAM 数据显示出来（波形）。

**时序数学。** 三个版本共享同一组时钟分频，这是 800×600 @ 60Hz 的变体（像素时钟 65MHz）：

$$
f_H = \frac{65 \times 10^{6}}{1344} \approx 48.4\ \text{kHz}, \qquad f_V = \frac{48.4 \times 10^{3}}{806} \approx 60.0\ \text{Hz}
$$
即每行 1344 个像素（含消隐）、每帧 806 行（含回扫），水平同步在 `1048 <= hcnt < 1184` 激活（136 个像素），垂直同步在 `771 <= vcnt < 777` 激活（6 行）。消隐用粗略比较实现：`hcnt >= 1024` 或 `vcnt >= 768` 时 RGB 强制为 0（"够用即可"的最小硬件，不做精确的 800×600 消隐边界）。边框把实际画面限定在 512×384 区域，光标是一条由 `fcnt`（每帧加一）驱动的竖线，沿水平方向扫描。完整代码与逐行注释见 4.6 节。

**Lola 的语言要素**（在代码注释里用到）：`->` 是"则"、`:` 是"否则"（三元），`#` 是不等于，`&` 与、`|` 或、`~` 非；`REG(clk)` 声明由 clk 驱动的寄存器；`MODULE(... IN ...; OUT ...)` 定义端口；外部模块用 `^` 引用（如 PLL、BRAM）。**Lola 与软件语言差异极大：一切并行、有独立的时间概念、受资源约束**——但它比 Verilog 更贴近"寄存器传输级"的直觉。

### 3.6 自举：在自己的系统上编译自己的编译器 (Self-hosting)

Project Oberon 的灵魂是**自举 (self-hosting)**：操作系统和编译器都用 Oberon 写成，而 Oberon 编译器又运行在这台 RISC 上编译它自己。回到第 1 章 2.3 节的不动点表述：
$$
C^{(n+1)} = \text{compile}\left(\text{source}(C), C^{(n)}\right)
$$
当 $$C$$ 的源文本稳定后，迭代到达不动点，语言-编译器-操作系统-处理器形成封闭自洽的闭环。本课程的过渡步骤也很具体：先在 PC 上交叉编译（`bin/oberon compile Blinky.Mod` 产出 `Blinky.Mod.v`，喂给 yosys 综合出机器码放进 ROM），再逐步把整套工具搬上机器——"吃自己的狗粮"（eating your own dogfood，微软的说法）。

自举对系统提出两个硬要求，Project Oberon 都满足：

- **语言足够强**：能表达编译器（递归、记录、数组、动态分配、独立编译/模块）；
- **系统足够小**：编译器几千行、OS 上万行，一个人能通读——这是"完全托管"标准 $$V \le B \approx 10^4$$（第 1 章 2.4 节）的又一次兑现。

启动时，复位向量 `StartAdr` 指向合成 ROM（synthetic ROM，用 BRAM 初始化的只读指令存储器），引导代码把 Oberon 系统装入；此后编译器、文件系统、图形界面全部在这台自研处理器上运行。**每一个层的正确性都由上一层在自己身上验证**——这是"精读案例"教学法能成立的根本原因：没有黑盒，任何一行都可以定位、修改、重放。

## 四、代码实现 (Code)

本节按"从汇编到高层"的顺序给出代码：先是指令编码与汇编片段（印证 2.4 节），然后是一个独立 Oberon 模块（Blinky）、一个 SPI 七段显示驱动（MAX7219，软硬件协同的 Oberon 侧）、硬件 SPI 移位寄存器（Verilog）、PS/2 鼠标硬件驱动（Verilog，逐行注释），最后是 Lola 写的 VGA 波形显示。代码均保留原课程语义，注释为中文。

### 4.1 指令编码速查与汇编片段 (Instruction Encoding and Assembly)

下面的汇编片段按 ORG.Mod 的发射模式重构，展示"全局变量自增并驱动 LED"如何被翻译成 RISC 指令。寄存器约定：**R15 = LNK**（链接）、**R14 = SP**、**R13 = SB**（静态基址/全局变量基址）、R12 = MT，R0–R11 为通用寄存器。

```asm
;==== Oberon: SYSTEM.PUT(LED, ROR(z, 12) MOD 2) 的编译器风格产物 ============
loop:  LDR  R0, SB, zOff        ; R0 := z          （全局变量经静态基址 SB；格式2）
       ROR  R0, R0, 12          ; R0 := ROR(R0,12) （桶形移位器单指令；把 z 的 bit12 搬到 bit0）
       AND  R0, R0, 1           ; R0 := R0 & 1     （MOD 2，取出该位；格式1 立即数）
       MOV  R1, 0, -60          ; R1 := -60        （LED 端口地址；负数立即数置 v 做符号扩展）
       STR  R0, R1, 0           ; mem[R1+0] := R0  （内存映射 I/O 写端口；格式2，Str=10）
       LDR  R0, SB, zOff        ; R0 := z
       ADD  R0, R0, 1           ; R0 := R0 + 1     （z := z+1；格式1）
       STR  R0, SB, zOff        ; z := R0
       BC   7, loop             ; 无条件跳回 loop   （cond=7 恒真，PC 相对）
```

```asm
;==== 过程调用与返回：链接寄存器 R15 ================================
       BL   SomeProc            ; R15 := PC+1;  PC := PC+1+off （分支-链接；格式3，u=1,v=1）
       ...
SomeProc:
       SUB  SP, SP, locSize     ; 分配栈帧
       STR  LNK, SP, 0          ; 保存返回地址（R15 -> 栈顶）
       ...                      ; 过程体（局部变量经 SP+偏移访问）
       LDR  LNK, SP, 0          ; 恢复返回地址
       ADD  SP, SP, locSize     ; 回收栈帧
       BR   7, LNK              ; PC := R15（寄存器间接分支；u=0, cond=7 恒真）
```

编码对照（印证 2.4 节的实例）：

```text
ADD R1 R0 42      ->  0100_0001_0000_1000_0000_0000_0010_1010  (0x4108002A)
ROR R0 R0 12      ->  0100_0000_0000_0011_0000_0000_0000_1100  (0x4003000C)
MOV R1 R0 -60     ->  0101_0001_0000_0000_1111_1111_1100_0100  (0x5100FFC4)  ; v=1 符号扩展
STR R0 R1 0       ->  1010_0000_0001_0000_0000_0000_0000_0000  (0xA0100000)
```

### 4.2 Blinky.Mod：独立 Oberon 模块 (Standalone Module for ROM)

这是 RISC0 的"Hello, world"——一个烧进 ROM、直接运行、让 LED 闪烁的独立模块。`MODULE*` 的 `*` 在课程工具链里标记"独立 (standalone) 模块"：无导入、代码可放入合成 ROM、变量位于低地址。启动序列（编译器自动生成，见 ORG.Mod 的 RISC-0 分支）为：一条无条件分支跳过紧随其后的变量区，然后用 `MOV` 初始化静态基址 SB 与栈指针 SP。

```oberon
MODULE* Blinky;               (* 独立模块：无导入，可直接烧入 ROM 运行 *)
  IMPORT SYSTEM;

  CONST LED = -60;            (* LED 端口地址：-60 = 0FFFFFFC4H（内存映射 I/O 负数取址）*)

  VAR z: INTEGER;             (* 计数变量；RISC-0 编译模式下变量位于低地址（VarOrg0=0）*)

BEGIN
  (* 启动代码由编译器自动生成，不在本源中出现：
     code[0] = 无条件分支，跳过后面的变量区；
     MOV SB, 0, VarOrg0   静态基址 SB 指向变量区基址；
     MOV SP, 0, StkOrg0   （= -64）栈指针初始化。 *)
  REPEAT
    z := z + 1;                          (* 计数器递增 *)
    SYSTEM.PUT(LED, ROR(z, 12) MOD 2)    (* 取 z 的第 12 位驱动 LED：ROR 一次完成 4096 分频 *)
  UNTIL FALSE                            (* 永不退出；REPEAT 之后的终止代码不会被执行 *)
END Blinky.
```

要点：

- `ROR(z, 12) MOD 2` 把计数器的第 12 位移到最低位再取出，等价于对循环频率做 $$2^{12}=4096$$ 分频，而硬件只需一条 ROR 指令——这正是 2.6 节桶形移位器的用武之地。
- 终止代码"未使用但被保留"：编译器照常为 `REPEAT ... UNTIL FALSE` 之后发射代码，只是永远不会执行到。
- 编译产物 `Blinky.Mod.v` 是一条条 Verilog 里的 ROM 初始化字（机器码），交给 yosys 综合后随比特流烧入。

### 4.3 MAX7219.Mod：SPI 七段显示驱动 (SPI Co-design, Oberon Side)

这段代码来自上机练习 2c/2d，完整展示"硬件只做移位寄存器、软件管一切"的 SPI 协作：软件在控制端口选片、写数据、轮询就绪位、取消片选；显示内容用 `ROR` 查表。**RISC0 只允许 INTEGER**，因此全部用 32 位整数（不出现 BYTE/CHAR）。

```oberon
MODULE MAX7219;   (* SPI 驱动的 8 位 7 段显示（MAX7219）。RISC0 上只用 INTEGER *)
  IMPORT SYSTEM;

  CONST spiData = -48;    (* SPI 数据端口（-48 = 0FFFFFFD0H；写=启动发送，读=接收）*)
        spiCtrl = -44;    (* SPI 控制/状态端口（-44 = 0FFFFFFD4H；写=控制，读=就绪位）*)

  (* SendCmd：向 MAX7219 发送一个 16 位命令字。MAX7219 帧格式：
     bits[15:12] 任意，bits[11:8] 寄存器地址，bits[7:0] 数据。 *)
  PROCEDURE SendCmd(cmd: INTEGER);
  BEGIN
    SYSTEM.PUT(spiCtrl, 5);              (* 选中显示并选择 16 位帧模式（片选 + 时钟档）*)
    SYSTEM.PUT(spiData, cmd);            (* 写入数据：硬件移位寄存器开始发送 *)
    REPEAT UNTIL SYSTEM.BIT(spiCtrl, 0); (* 轮询就绪位：读控制端口 bit0 = 传输完成 *)
    SYSTEM.PUT(spiCtrl, 0)               (* 取消选中（片选拉高）*)
  END SendCmd;

  (* Init：上电初始化 MAX7219 的 5 个控制寄存器 *)
  PROCEDURE Init;
  BEGIN
    SendCmd(0F00H);   (* 寄存器 0FH：关闭显示测试 *)
    SendCmd(0A08H);   (* 寄存器 0AH：亮度 8 *)
    SendCmd(0B07H);   (* 寄存器 0BH：扫描限制 7（点亮全部 8 位）*)
    SendCmd(0C01H);   (* 寄存器 0CH：退出关断、正常工作 *)
    SendCmd(0900H)    (* 寄存器 09H：不使用 BCD 解码，直接驱动段 *)
  END Init;

  (* Map：数字 0..15 的 7 段位图。四个 8 位段码打包进一个 32 位字，
     用 ROR 循环右移把目标段码移到低字节，再 MOD 100H 取出。 *)
  PROCEDURE Map(digit: INTEGER): INTEGER;
    VAR m: INTEGER;
  BEGIN
    IF digit < 4 THEN m := 796D307EH     (* 高字节起依次是 3,2,1,0 的段码 *)
    ELSIF digit < 8 THEN m := 705F5B33H  (* 7,6,5,4 *)
    ELSIF digit < 12 THEN m := 1F777B7FH (* B,A,9,8 *)
    ELSE m := 474F3D4EH                  (* F,E,D,C *)
    END;
    RETURN ROR(m, digit MOD 4 * 8) MOD 100H
    (* digit MOD 4 * 8 = 0/8/16/24：ROR 后目标段码落在低 8 位；MOD 100H 取出 *)
  END Map;

  (* SetDigit：把十六进制值 hex（0..15）显示到第 pos 位（pos=0 为最右位）*)
  PROCEDURE SetDigit(pos, hex: INTEGER);
  BEGIN
    SendCmd((pos + 1) * 100H + Map(hex))  (* MAX7219 数字寄存器地址 = 位置 + 1 *)
  END SetDigit;

  (* ShowHex32：把 32 位值显示为 8 位十六进制（练习 2d）*)
  PROCEDURE ShowHex32(v: INTEGER);
    VAR i, hex: INTEGER;
  BEGIN
    FOR i := 0 TO 7 DO
      hex := ROR(v, i * 4) MOD 10H;      (* 用 ROR 提取第 i 个十六进制位（也可用移位）*)
      SetDigit(7 - i, hex)               (* 高位在左：第 0 位显示最高 4 位 *)
    END
  END ShowHex32;

  (* 闪烁示例（练习 2c）：把 ROR(z,12) MOD 2 同时喂给 LED 与显示测试寄存器 0FH *)
  (* SendCmd(0F00H + ROR(z, 12) MOD 2) —— 0FH 寄存器数据位为 1 时全段点亮 *)
END MAX7219.
```

工程要点：

- **共址异义**：`spiCtrl` 写 = 控制（片选、速度），读 = 状态（就绪位 bit0）。`SYSTEM.PUT(spiCtrl, 5)` 的 5 对应"选中片选 0 + 快速时钟"（参考实现里 bit[1:0] 为低有效片选、bit2 为 fast）。
- **`Map` 的打包技巧**：`ROR(m, digit MOD 4 * 8) MOD 100H` 用一条旋转 + 一次掩码就从 4 个打包段码中取出目标，正是 2.6 节桶形移位器"旋转即查表"的实战。
- 轮询而非中断：SPI 传输期间 CPU 忙等（`REPEAT UNTIL`），对 8 位 7 段显示这种低频外设完全够用——这是"简单优先"的又一次取位。

### 4.4 SPI.v：硬件 SPI 移位寄存器 (Hardware Side: Shift-Register SPI)

硬件侧只有 32 个触发器 + 分频器。注意：**收发共用同一个移位寄存器**，字节总是 MSB 在前，但快速模式下 32 位字是 LSByte 在前（见拼接逻辑）。该代码为 Wirth/Reed 的 Project Oberon 原版，注释为中文。

```verilog
`timescale 1ns / 1ps
// Motorola Serial Peripheral Interface (SPI) —— PDR 23.3.12 / 16.10.13
// 发送/接收一个字（快速：clk/3）或一个字节（慢速：clk/64）
// 25MHz 下分别约 8.33MHz 与 400KHz（慢速用于 SD 卡初始化）
// 注意：字节总是 MSB 在前；但快速模式下 32 位字是 LSByte 在前

module SPI(
  input clk, rst,
  input start, fast,
  input [31:0] dataTx,
  output [31:0] dataRx,
  output reg rdy,          // 就绪：1 = 空闲/完成，0 = 忙
  input MISO, output MOSI, output SCLK);

wire endbit, endtick;
reg [31:0] shreg;          // 32 位移位寄存器：发送与接收共用
reg [5:0] tick;            // 位时钟分频计数器
reg [4:0] bitcnt;          // 已发送位计数

assign endtick = fast ? (tick == 2) : (tick == 63);   // 每位的周期数（分频）
assign endbit  = fast ? (bitcnt == 31) : (bitcnt == 7);// 字/字节结束
assign dataRx  = fast ? shreg : {24'b0, shreg[7:0]};  // 返回 32 位或 8 位数据
assign MOSI    = (~rst | rdy) ? 1 : shreg[7];         // 空闲拉高；否则发送最高位
assign SCLK    = (~rst | rdy) ? 0 : fast ? endtick : tick[5]; // 时钟产生

always @ (posedge clk) begin
  tick   <= (~rst | rdy | endtick) ? 0 : tick + 1;
  rdy    <= (~rst | endtick & endbit) ? 1 : start ? 0 : rdy;  // 完成置就绪，启动清零
  bitcnt <= (~rst | start) ? 0 : (endtick & ~endbit) ? bitcnt + 1 : bitcnt;
  shreg  <= ~rst ? -1 : start ? dataTx : endtick ?
    // 每个位周期移入 MISO、移出最高位；拼接同时做字节内/字节间顺序调整，
    // 兼容快速模式 "LSByte 在前" 的语义，使收发位流与 32 位字对齐。
    {shreg[30:24], MISO, shreg[22:16], shreg[31], shreg[14:8],
     shreg[23], shreg[6:0], (fast ? shreg[15] : MISO)} : shreg;
end
endmodule
```

软件侧（4.3 节）与这里的接口天衣无缝：`start` 由写数据端口产生，`rdy` 出现在状态端口 bit0，`fast`/片选来自控制端口。**协议的一切"含义"都留在软件里，硬件只承诺"串进/串出 32 位"这一件事。**

### 4.5 MouseP.v：PS/2 鼠标硬件驱动 (PS/2 Mouse Driver in Hardware)

这是软硬件协同设计的巅峰示例（源：Project Oberon `SourcesVerilog/MouseP.v`，PDR 14.10.2013 / 8.9.2015）。它把整个 3 字节 PS/2 数据包接收进单个 32 位移位寄存器，只挑需要的位、丢弃奇偶校验位，并靠**预装载移位寄存器**自动发送 F4 初始化命令。逐行注释如下（源中的位复制算子按语义展开为显式拼接，以兼容 Jekyll Liquid 的解析）。

```verilog
`timescale 1ns / 1ps // PS/2 Logitech 鼠标 —— PDR 14.10.2013 / 8.9.2015
module MouseP(
  input clk, rst,
  inout msclk, msdat,      // PS/2 时钟与数据（双向，因为要发初始化字节）
  output [27:0] out);      // 鼠标状态：run + 3 按键 + 10 位 x + 10 位 y

 reg [9:0] x, y;           // 10 位有符号位置计数器（累加移动增量）
 reg [2:0] btns;           // 左/中/右三个按键
 reg Q0, Q1, run;          // 同步器 + 下降沿检测 + 运行态
 reg [31:0] shreg;         // 32 位移位寄存器：接收整个 3 字节包
 wire shift, endbit, reply;
 wire [9:0] dx, dy;        // 本次移动增量

// 3 3 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1 1 1                  位号
// 1 0 9 8 7 6 5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0
// ===============================================================
// p y y y y y y y y 0 1 p x x x x x x x x 0 1 p Y X t s 1 M R L 0 normal
// ---------------------------------------------------------------
// p ----响应字节---- 0 1 --F4回显------ 1 1 1 1 1 1 1 1 1 1 1      init
// ---------------------------------------------------------------
// p = 奇偶校验（忽略）；X, Y = 溢出；s, t = x, y 符号位
// 位 0 = 起始位；位 1..3 = L/R/M 按键；位 4 = 1；位 5/6 = x/y 符号；
// 位 7/8 = x/y 溢出；位 12..19 = x 增量；位 23..30 = y 增量

 // 需要先发送 F4 命令（开始上报）：把"起始位 + F4 + 奇偶位 + 停止/空闲"预装载进移位寄存器
 localparam InitBuf = 32'b11111111111111111111110_11110100_0;
 //   bit31:10 = 1（停止位 + 空闲高电平），bit9 = 0（F4 偶校验），
 //   bit8:1 = 11110100（F4，低位在前发送），bit0 = 0（起始位）
 assign msclk = ~rst ? 0 : 1'bz;       // 复位时强制拉低时钟，然后释放
 assign msdat = ~run & ~shreg[0] ? 0 : 1'bz; // 未运行且待发位为 0 时驱动数据线低
 assign shift = Q1 & ~Q0;              // 下降沿检测：每个位周期移一位
 assign reply = ~run & ~shreg[11];     // 检测到 F4 回显字节的起始位
 assign endbit = run & ~shreg[0];      // 运行态下起始位回到 bit0 = 整包已收齐
 // 增量 dx/dy：符号位扩展到 10 位；若溢出则饱和为 0（取不到就不再移动）
 assign dx = {shreg[5], shreg[5], shreg[7] ? 8'b0 : shreg[19:12]};
 assign dy = {shreg[6], shreg[6], shreg[8] ? 8'b0 : shreg[30:23]};
 assign out = {run, btns, 2'b0, y, 2'b0, x};  // 28 位：1+3+2+10+2+10

 always @ (posedge clk) begin
   run <= rst & (reply | run);         // 收到 F4 回显后进入运行态
   Q0 <= msclk; Q1 <= Q0;              // 两级同步，检测 msclk 下降沿
   shreg <= ~rst ? InitBuf             // 复位：预装载 F4 初始化字节
     : (endbit | reply) ? -1           // 包结束或回显开始：清成全 1（空闲）
     : shift ? {msdat, shreg[31:1]}    // 下降沿：右移，移入数据位
     : shreg;
   x <= ~rst ? 0 : endbit ? x + dx : x;// 包收齐时累加 x 增量
   y <= ~rst ? 0 : endbit ? y + dy : y;
   btns <= ~rst ? 0 : endbit ? {shreg[1], shreg[3], shreg[2]} : btns; // L,M,R
 end
endmodule
```

这段代码把 3.4 节的全部论点浓缩进 30 行：

- **整个包进一个寄存器**：不需要字节缓冲、不需要 FIFO、不需要中断——软件只在需要时读 `out`。
- **丢弃奇偶校验**：`p` 位从未被使用，硬件直接忽略，省下逻辑。
- **发送 F4 靠预装载**：`InitBuf` 在复位时就是一条"已经打好包的命令"，随移位寄存器自然发送——连"发送命令"的状态机都省了。
- 相比软件驱动（3 字节/包 × 中断 + 53ms 缓冲窗口），这里**中断次数为 0**，溢出病理从物理上不存在。这就是"把标准硬件做进硬件"的完整示例。

（Wirth 更早的 MouseX 走的是另一条路：不做协议，直接把鼠标的正交编码器 (quadrature) 信号喂进硬件计数器，靠相位序列判定 x/y 方向——连 PS/2 协议都不要了。两种方案共享同一哲学：**让硬件持续、确定性地产出位置，让软件永远不用等数据。**）

### 4.6 VIDExample.Lola：纯硬件的 VGA 波形显示 (VGA in Lola)

完整版本把 I2S 音频输入收进移位寄存器、存入 512×8 BRAM，再用像素时钟把它画成波形（即"示波器"）。前两级演进：版本 0 只输出同步与固定图案，版本 1 加边框（白色）与光标（一条水平扫描竖线）。Lola 语法：`->` 则 / `:` 否则、`#` 不等于、`REG(clk)` 时钟寄存器、外部模块用 `^`。

```lola
MODULE VIDExample( (* PDR 3.12.19 —— 纯硬件 VGA 波形显示 *)
  IN OSCIN: BIT;               (* 100MHz 晶振 *)
  OUT I2Sen, I2Sclk, I2Sws: BIT; IN I2Sdin: BIT;  (* I2S 音频输入 *)
  OUT hsync, vsync: BIT; RGB: [3] BIT);   (* VGA 显示 *)

TYPE
  PLL = MODULE(IN refclkin: BIT; OUT globalclkout: BIT) ^;  (* 外部 PLL 模块 *)
  BRAM512x8 = MODULE(IN wclk, rclk, wr, rd: BIT;
    IN wadr, radr: [9] BIT; IN wdata: BYTE; OUT rdata: BYTE) ^;  (* 512x8 块 RAM *)

VAR
  pll: PLL; bram: BRAM512x8;   (* 实例：锁相环 100MHz -> 65MHz，音频采样缓冲 *)
  clk, hend, vend, blank, border, pixel, display, cursor: BIT;
  value: BYTE; row, col: [9] BIT; capture: BIT;

REG(clk)                        (* 以下寄存器由 65MHz 时钟驱动 *)
  hcnt: [11] BIT; vcnt: [10] BIT; fcnt: [9] BIT; hsr, vsr: BIT;
  scnt: [10] BIT; inshr: [18] BIT;   (* I2S 采样移位寄存器与位计数 *)

BEGIN pll(OSCIN, clk);          (* 100MHz -> 65MHz 像素时钟 *)
  hend := (hcnt = 1344-1);      (* 每行 1344 像素：65MHz/1344 = 48.4KHz 行频 *)
  vend := (vcnt = 806-1);       (* 每帧 806 行：48.4KHz/806 = 60.0Hz 帧频 *)
  hcnt := hend -> 0 : hcnt + 1; (* 行计数器：到行尾回零，否则加一 *)
  vcnt := hend -> vend -> 0 : vcnt + 1 : vcnt;  (* 帧计数器（行尾时走）*)
  fcnt := hend & vend -> fcnt + 1 : fcnt;       (* 每帧加一：BRAM 写地址/光标 *)
  hsync := ~hsr;                (* 水平同步：低有效 *)
  hsr := (hcnt = 1048) | hsr & (hcnt # 1184);   (* 置位 1048，保持到 1184 *)
  vsync := ~vsr;                (* 垂直同步：低有效 *)
  vsr := (vcnt = 771) | vsr & (vcnt # 777);     (* 置位 771，保持到 777 *)
  blank := hcnt.10 | (vcnt.9 & vcnt.8);         (* 粗略消隐：hcnt>=1024 或 vcnt>=768 *)
  col := hcnt[9:1];             (* 画面列坐标（0..511）*)
  border := (col = 0) | (col = 511) | (vcnt[9:1] = 0) | (vcnt[9:1] = 383);
  row := {vcnt.8 ^ vcnt.7, vcnt.7, ~vcnt[6:0]};  (* 行坐标，用于波形纵向比较 *)
  display := vcnt.9 ^ (vcnt[8:7] # 0);          (* 限定在画面下半区 *)
  cursor := (col = fcnt);       (* 光标：随 fcnt 每帧左移的竖线 *)
  RGB := blank -> 0             (* 消隐 => 黑 *)
    : border -> 7               (* 边框 => 白（RGB=111）*)
    : pixel -> cursor -> 1 : {1'1, row.8, 0'1} : 0;  (* 波形/光标着色 *)
  scnt := scnt + 1; I2Sen := 1;
  I2Sclk := scnt.3; I2Sws := scnt.9;  (* I2S 位时钟 = clk/16 = 4.06MHz；字选择 = clk/1024 *)
  inshr := (scnt[3:0] = 0FH) -> {inshr[16:0], I2Sdin} : inshr;  (* 每位周期移入一位 *)
  capture := (scnt = 018FH);          (* 每 400 个 clk 捕获一次 8 位采样 *)
  bram(clk, clk, capture, 1'1, fcnt, hcnt[9:1], inshr[17:10], value);
  pixel := display & (value >= row[8:1]);  (* 采样值超过行坐标 => 该点点亮 *)
END VIDExample.
```

这段代码同时示范了 Lola 的三件本领：**纯组合赋值**（`hsync := ~hsr`）、**寄存器下一态**（`hcnt := hend -> 0 : hcnt + 1`）、**外部模块例化**（PLL、BRAM）。它输出的是一台"音频示波器"：I2S 采样被写进 BRAM（每帧写一个槽位），下一帧再按列读出并与行坐标比较，把幅度画成波形。所有这些都是纯硬件、无软件参与。

配套的开源流程（Lola → Verilog → 比特流）在本讲给出，与 3.1 节的工具链一致：

```text
./L2V VIDExample.Lola && yosys -q -p 'synth_ice40 -blif videxample.blif' \
  VIDExample.Lola.v PLL.v BRAM512x8.v && \
  arachne-pnr -d 8k -P tq144:4k -o videxample.asc -p VIDExample.pcf videxample.blif \
  && icepack videxample.asc videxample.dfu && dfu-suffix -a videxample.dfu \
  && dfu-util -D videxample.dfu
icetime -d hx8k -P tq144:4k -p VIDExample.pcf videxample.asc
```

## 五、核心 Takeaway 与延伸阅读 (Takeaways)

### 核心洞察

1. **精简的收益是平方级的，且可以直接从硬件做起。** 第 1 章的"交互数 $$\sim V^2/2$$"在这里有了新主角：Wirth 用"指令集形状固定、译码简单、每条指令单拍"换来 $$f_{\max}$$ 与 CPI 的双向胜利。RISC 不是"指令少"，而是"把复杂度预算花在数据通路上"。

2. **指令集是编译器的接口，不是供应商的菜单。** RISC0 的每个寻址方式、每条算术指令、链接寄存器、条件码都对应 ORG.Mod 里真实发射的高频模式。Lilith 用栈机消灭解释器；RISC 用寄存器机让编译器变成"无怪癖的翻译器"。协同设计的一致性决定了两者都极其简单。

3. **软硬件边界是可以移动的，移动的依据是确定性而非惯性。** PS/2 鼠标从"3 次中断/包 + 53ms 缓冲窗口"变成"0 中断、无缓冲"；SPI 把"除了移位寄存器以外的一切"留在软件。标准硬件功能（SPI、PS/2、VGA）都可以按你的资源预算重新划分软硬件分工——FPGA 让这个选择廉价到可以逐字节谈判。

4. **简化设计推理：先量化再否决机制。** 寄存器窗口被否决不是因为窗口不好，而是因为编译器数据（平均存活寄存器 $$k \ll W/2$$）证明它净亏。行波计数器被选进练习，是为了让你亲手看到"省资源换频率"的交换率。**任何"高级机制"都应该过一遍这笔账。**

5. **自举把设计意图变成运行时约束。** 编译器在 RISC 上编译自己，操作系统用它管理的语言书写自己——于是"每个华而不实的特性都会被实践当场淘汰"。从逻辑门到编译器，每一层的正确性都长在上一层身上：这就是"完全托管的简单系统"为何既是最小、又是最可信的系统。

### 开放问题与研究前沿

- **协同设计的极限再次出现**：指令集越贴合 Oberon，就越难通用。FPGA 软核（RISC-V、本课 RISC）让"为语言定制硬件"的尝试成本趋近于零——能否自动搜索"编译器感知的微架构"（从程序特征自动综合指令集）？
- **硬件化的边界**：PS/2 硬件化成功是因为协议窄、慢、固定。何时该把协议搬进硬件，何时留在软件（bit-bang）？能否形式化"确定性收益 vs 硅片成本"的判据？
- **单周期 vs 深流水**：RISC0 用单周期 + 停顿换简单。对给定工作负载，最优的"流水线深度 × 停顿逻辑"在哪里？这与第 10 章 SystemBau 的数据流式设计是另一条路线。
- **"足够好"的硬件**：VGA 的粗略消隐（1024 而非 800）说明硬件可以接受"差不多"。当显示误差可容忍时，简化到什么程度开始肉眼可见？

### 延伸阅读

- [Wirth & Gutknecht, Springer, 1992]（修订版 2013）*Project Oberon: The Design of an Operating System and a Compiler*——本章（及案例 3）的圣经，含 RISC 指令集与 Oberon 编译器全文。
- [Wirth, IEEE Computer, 1995] *A Plea for Lean Software*——"软件变慢快于硬件变快"与极简主义的原始宣言。
- [Reiser, Addison-Wesley, 1991] *The Oberon System*——本章开篇引文出处。
- [Patterson & Hennessy, Morgan Kaufmann, 2013] *Computer Organization and Design*——RISC 与流水线的标准教材。
- Project Oberon 源码（Verilog/Lola/Oberon）：<https://inf.ethz.ch/personal/wirth/ProjectOberon/>；Wirth 的编译器构建讲义 <https://inf.ethz.ch/personal/wirth/CompilerConstruction/>。

## 六、练习与思考 (Exercises)

**1.（上机）Blinky-Verilog 到 Heartbeat。** 按练习 1a/1b：编译 `Blinky.v`，布局布线，记录资源与 `icetime` 时序；改成"心跳"（把计数频率加倍，再让计数器多加两位、仅当最高两位为 1 才亮），重测资源与时序，观察"加功能"的代价。

**2.（上机）行波计数器对比。** 练习 1c/1d：把 Heartbeat 改成行波计数器（每位由前一位的输出来时钟，只 bit0 用 OSCIN），用 `generate` 展开。对比同步/行波实现的资源与最高频率，用 2.6 节的公式解释你测到的差异。提示：注意 `icetime` 报的路径长度随计数位数线性增长。

**3.（上机）RISC0 + BAT。** 练习 2a/2b：综合带基础保障测试 (BAT) 的 RISC0，记录资源与时序，回答"为什么这没问题"；再用 `bin/oberon compile Blinky.Mod` 产出 `Blinky.Mod.v`，去掉 TEST，综合出带 Oberon 点灯程序的机器码。提示：BAT 是一段自检程序，检查每条指令执行后寄存器/内存是否正确。

**4.（上机）SPI 七段显示。** 练习 2c/2d：按 4.3 节的 MAX7219 流程实现 `SendCmd`（选片 → 写数据 → `REPEAT UNTIL SYSTEM.BIT(spiCtrl, 0)` → 取消片选），初始化控制寄存器，再用 `Map` + `ROR` 把 32 位十六进制显示出来。思考：`SendCmd(0F00H + ROR(z, 12) MOD 2)` 为什么能同时闪 LED 和整屏？提示：0FH 是 MAX7219 的显示测试寄存器，数据位为 1 时全段点亮。

**5.（上机）裁剪指令集。** 练习 2f：用 `bin/oberon decode MAX7219.rsc` 查看实际用到的指令，把 RISC0 中未使用的指令硬件（在 RISC0.v 里注释掉）删除，对比资源。提示：先猜哪些指令不会被用到，再让工具告诉你答案；删除会产生警告，但工具会"做正确的事"。

**6.（推理）编码一致性。** 用 2.4 节的格式手算 `SUB R2 R1 1`、`LDB R0 R1 4`（字节装载）、`BL 100` 的 32 位编码，再对照 ORG.Mod 的 `Put1`/`Put2`/`Put3` 公式验证。提示：LDB 是 Ldr 加 v 位（bit28）；负数立即数要置 v 符号扩展。

**7.（推理）软硬件分工。** 对比 3.3 节与 3.4 节：为什么 SPI 选择"硬件只做移位寄存器"，而 PS/2 鼠标选择"硬件吃掉整个协议"？各自的关键变量（数据率、缓冲病理、中断率）是什么？如果鼠标报告率升到 1000 包/秒，软件驱动的缓冲窗口还剩多少？

**8.（设计）寄存器窗口再评估。** 假设给 RISC0 加上 8 窗口 × 8 寄存器的寄存器窗口，重做 2.5 节的账：面积、每次调用省下的访存、深递归的陷阱代价。什么工作负载下窗口才值得？提示：画一张"平均存活寄存器数 k 对净收益"的曲线。

**9.（思考）为什么 ROR？** 4.2/4.3 节反复用 `ROR(z, 12)` 做分频和查表。如果指令集只有 LSL（逻辑左移）没有 ROR，`ROR(z,12) MOD 2` 要怎么写才等值？提示：循环右移等价于一次左移加一次右移的拼接，但要多条指令；这正是硬件提供 ROR 的理由。

**10.（综合）从逻辑门到编译器。** 用一句话链条描述"你按下鼠标按键"到"屏幕上指针变化"在你所设计的 RISC0 + Oberon 系统里经过了哪些层（4.5 节硬件鼠标 → 内存映射端口 → Oberon 模块 → 图形子系统 → 屏幕）。提示：找出每一层的"接口契约"是什么。

<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="ch08_无锁内存系统.md">← 第8章 无锁内存系统</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div><a href="ch10_自研多处理器SystemBau.md">第10章 自研多处理器 SystemBau →</a></div>
</div>
