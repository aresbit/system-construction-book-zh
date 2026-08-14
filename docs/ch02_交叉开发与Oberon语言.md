# 第2章: 交叉开发与 Oberon 语言 (Cross-Development & the Oberon Language)
> 原课程: System Construction, ETH Zürich, Autumn 2019
> 主讲: Felix Friedrich, Paul Reed
> 本章基于 syscon02: 交叉开发、编程语言与运行时支持 (Cross Development, Programming Language and Runtime Support)

## 一、本章概要 (Overview)

上一章(第1章)从 ETH 的历史讲起: 从 Lilith 到 Ceres 再到 Oberon, 勾勒出"完全受管理的简单系统"这一课程主线。本章把镜头拉近到两个实际问题:

1. **在裸机(Raspberry Pi)上, 我们如何构建并部署软件?** 目标机没有操作系统、没有文件系统、没有调试器(连不上 JTAG), 那开发流程如何组织? 答案是**交叉开发 (cross-development)**: 宿主机负责编辑、编译、链接、发送命令, 目标机只负责运行; 两者之间通过 **UART 串口**连接, 目标机从 **SD 卡**启动一个迷你内核 Minos。
2. **用什么语言写内核?** 答案是一个专门为系统构建设计的语言 **Oberon**: Pascal 家族、模块化且**独立编译 (separate compilation)**、**强类型 (strongly typed)**、整体高层, 同时通过一个叫 **SYSTEM** 的**伪模块 (pseudo-module)** 打开一个受控的底层口子。

本章同时回答一个看似"反直觉"的问题: **为什么一个可读、可验证、能跑起整颗内核的编译器只需约 3000 行代码, 而 gcc/llvm 需要数百万行?** 以及**为什么"没有程序, 只有模块"** 这一设计能让软件做到"增量部署"——改一个模块, 编译、上传、装载, 不重启整机。

**与前后章节的逻辑关系**: 第1章给出课程蓝图与历史背景; 本章确立贯穿全书的**语言工具**与**构建/部署工作流**——后续第3章的启动序列、第4章的异常中断、第5章的设备 I/O, 全部以本章的模块系统、SYSTEM 伪模块、命令解释器与串口下载为承载。理解了模块=编译单元=装载单元=部署单元, 后面的每一颗"部件"都是往里挂的新模块。

## 二、核心概念与数学基础 (Core Concepts & Math)

### 2.1 交叉开发: 宿主机与目标机的分工

**交叉开发 (cross-development)**: 在资源充足的宿主机 (host) 上编写与构建软件, 生成的目标代码在另一台资源受限的目标机 (target) 上运行。交叉编译 (cross-compilation) 指的是编译器运行在宿主机、但生成**目标机指令集 (ISA)** 的机器码。

为什么不能直接在树莓派上开发? 因为此刻它是**裸机**: 没有文件系统、没有命令行 shell、没有足够内存运行编译器、也没有调试通道。目标机唯一的"生命信号"是 GPIO 上的一颗 LED(见练习一"Sign of Life")。因此构建的一切都在宿主机完成, 目标机只做一件事——运行。

```
                   宿主机 (Host, 开发机)                    目标机 (Target, Raspberry Pi)
   +-------------------------------------------+    UART     +-------------------------------+
   |  程序编辑器  (Program Editor)              |  ◄──────►  |  Minos 操作系统               |
   |  交叉编译器  (Cross Compiler, -p=Minos)    |  命令/模块   |   命令解释器 (Command Interp.) |
   |  链接器      (Linker, MinosLinker)         |  下载       |   Log 日志                    |
   |  命令对话框  (Dialog, Zeus.Cmd ...)        |  (115200)   |   可动态装载的模块           |
   +-------------------------------------------+             +-------------------------------+
                          |  SD 卡 (FAT): 启动时由 VideoCore 加载 kernel.img 到 0x8000
                          ▼
                 交叉编译产物 → kernel.img / .arm 对象文件
```

分工的"为什么": 所有**需要资源的操作**(文本编辑、语法分析、寄存器分配、链接、符号表)放在宿主机; 所有**只能就地执行的操作**(与真实硬件交互)放在目标机。传输通道是串口: 慢(115200 波特), 但**简单、可靠、几乎不可能接错方向之外的东西**, 对教学足够。练习二特别提醒: 用 USB 转 TTL 线连接时 RX/TX 是 3.3V 电平, 接反会物理烧毁线缆和板子——交叉开发的另一半是"对着 BCM2835 手册查引脚"。

**构建环路 (edit → compile → link → transfer → run)**: 一次迭代的闭环在宿主机完成前三步, 目标机完成最后一步。这个环路的"步长"直接决定开发体验——这也是下一节增量部署的动机。

### 2.2 独立编译、符号文件与链接

**模块 (module) 是 Oberon 唯一的程序单元**: "There is no 'program' in Oberon. There are modules." 模块同时是**编译单元、装载单元、部署单元**。这三者合一, 是本章最核心的洞见。

模块可以包含**命令 (command)**。命令是无参导出的过程, 可以由宿主机通过串口按名字调用。模块可以**静态链接 (statically linked)** 进内核映像, 也可以**动态加载 (dynamically linked/loaded)** 到运行中的内核。

**独立编译 (separate compilation)** 如何工作? 编译模块 A 时, 编译器产生两个文件:

- **符号文件 (symbol file) A.smb**: A 的**接口 (interface)**——导出的类型、常量、过程签名。这是编译其它模块时唯一需要看到的东西。
- **对象文件 (object file) A.arm**: A 的**代码与数据**, 加上一段**修复链 (fixup chain)** 元数据, 记录"哪些地方引用了外部模块的符号, 链接/装载时需要重写"。

编译模块 B(`IMPORT A`)时, 编译器**只读 A.smb**, 不知道 A 的实现细节。这带来两个性质:

1. **增量编译**: 改动 A 的实现(不碰接口), 只需重编译 A, B 不用重编译。
2. **接口一致性需要显式机制保证**: B 编译时看到的 A 接口, 与装载时实际的 A 接口必须一致。

机制是**指纹 (fingerprint)**。编译 A 时对 A 的接口做哈希, 得到 $$F(A)$$; 编译 B 时把 $$F(A)$$ 连同 A 的名字一起记进 B 的符号文件/对象文件。链接或装载时核对:

$$\text{ok} \iff F_{\text{current}}(A) = F_{\text{recorded in } B}(A)$$

一旦 A 的接口(名字、签名、类型布局)变化, 指纹必然变化, 依赖它的 B 立即被检出"版本不匹配", 而不是等到运行时神秘崩溃。这是"独立编译 + 动态装载"安全的基石。

**编译与链接的关系**: 编译把**语言**翻译成**机器码 + 重定位信息**(编译器只关心"一个模块内部")。链接把多个模块的代码与数据**拼成一个可执行映像, 并解析跨模块引用**(链接器只关心"模块之间")。在 Oberon 里这两个阶段被刻意解耦: 静态链接用 `Linker.Link` 产出内核映像; 动态装载则在运行时由内核的 `Modules` 模块解析引用——两者复用同一个对象文件格式与修复链机制。**关键点: 独立编译解决"模块各自怎样生成", 链接解决"模块之间怎样接上"; 指纹保证"接上的两半确实是同一接口"**。

### 2.3 强类型、类型守卫与运行时类型描述符

**强类型 (strongly typed)**: 类型信息在编译期尽可能被静态检查(赋值、下标、实参/形参匹配), 在运行期仍有补充——**类型测试 (type test)** 与**类型守卫 (type guard)** 允许在继承树上安全地向下转型。

Oberon 的类型系统以**指针 + 记录**为骨干:

```
T    = POINTER TO RECORD ... END      (* 基类型 *)
T1   = POINTER TO RECORD (T) ... END  (* 扩展 T *)
T2   = POINTER TO RECORD (T) ... END
T11  = POINTER TO RECORD (T1) ... END (* 扩展 T1 *)
```

每个实例在数据区带一个**类型标记 (tag)**(图中为地址 -4 处的字), 指向该类型的**类型描述符 (type descriptor)**。描述符是一个定长数组:

$$TDesc = \text{ARRAY } 3 \text{ OF LONGINT}, \quad \text{ext}[i] = \text{基类型在层级 } i+1 \text{ 的描述符}$$

即从根算起: 根为第 1 层, `ext[0]` 指向第 1 层(根)的描述符, `ext[1]` 指向第 2 层, `ext[2]` 指向第 3 层。对 T11 的实例, 其描述符为:

```
  T11 类型描述符(模块数据区)                T11 实例(堆)
  +-----------------------+                +----------+
  | ext[0] = TDesc(T)     |                | 字段 ... |  +0
  | ext[1] = TDesc(T1)    |   tag  ──────► | tag      |  -4
  | ext[2] = TDesc(T11)   |                +----------+
  +-----------------------+
```

**类型测试 (type test) `t IS S`** 为什么是 O(1)? 因为描述符数组按层级直接索引, 编译器知道 S 的层级 $$d(S)$$, 于是:

$$t \ \text{IS}\ S \iff (t \neq \text{NIL}) \wedge \big( \text{tag}(t).\text{ext}[d(S)-1] = \text{desc}(S) \big)$$

即一次内存读 + 一次比较。讲义给出的编译伪代码正是如此(`CMP t, 0` 先排除 NIL, 再比较对应 ext 槽):

```
CMP t, 0                        ; t = NIL?  (NIL IS 任何类型都假)
CMP t.tag.ext[2], adr(T11)      ; t IS T11 ?  (ext[2] = 第3层)
CMP t.tag.ext[1], adr(T1)       ; t IS T1  ?  (ext[1] = 第2层)
CMP t.tag.ext[1], adr(T2)       ; t IS T2  ?  (ext[1] = 第2层, T11 实例为假)
```

验证: T11 实例的 ext[0..2] = [desc(T), desc(T1), desc(T11)]。`t IS T1` 比较 ext[1] == desc(T1), 真; `t IS T2` 比较 ext[1] == desc(T2), 假。全部正确。

**设计取舍**: 用定长数组换 O(1) 类型测试, 代价是**层级深度有上限**(这里固定为 3, 与图例恰好匹配; 实际实现按最大深度定大小)。若用单链表 ext 链, 测试需沿链走 $$O(d)$$ 步。对"层级浅、但测试极频繁"(如编译器里的类型分发)的工作负载, 常数时间的测试明显更优。**超深槽位必须为 NIL**, 否则较浅实例的 `t IS S`(S 更深)会读到垃圾——描述符初始化时把超出自身层级的槽清零即可。

**类型守卫 (type guard)**: `t(T11)` 是类型守卫: 若 t 实际不是 T11 则触发陷阱 (trap), 否则把静态类型收窄为 T11, 之后的字段访问(`t(T11).priority`)是安全的。`WITH t: T11 DO ... END` 是"测试 + 守卫"的组合。对比 C: 向下转型用裸 `(T11*)t`, 没有运行期检查; Oberon 用类型守卫把"运行时确认"变成一等语言特性。

### 2.4 伪模块 SYSTEM: 高层语言中的受控底层口子

Oberon 是高层语言——没有裸指针算术、数组自动检查边界、没有显式内存地址。但系统编程**必须**读写寄存器、访问物理地址、操纵栈指针。这怎么调和?

答案是**伪模块 SYSTEM (pseudo-module)**。它不是真正编译/链接出来的模块, 而是**编译器内置的一个"可信模块"**: 调用 `SYSTEM.PUT(a, x)` 时编译器直接发射一条存指令, `SYSTEM.GET(a)` 发射一条取指令。SYSTEM 提供的功能:

- **直接内存访问**: `SYSTEM.PUT(a, x)`、`SYSTEM.GET(a)`(及按宽度的 `PUT8`/`PUT16`/`PUT32`/`PUT64` 与对应的 `GET8`/`GET16`/`GET32`/`GET64`)、`SYSTEM.MOVE(src, dst, len)`。
- **数据类型**: `SYSTEM.BYTE`。
- **类型强制转换 (type cast, 与类型转换不同)**: `b := SYSTEM.VAL(a, t)`——把 a 的**位模式**解释为类型 t, 不做任何数值/语义转换。
- **寄存器访问**: `SYSTEM.GetStackPointer()` / `SYSTEM.SetStackPointer(sp)`、帧指针同理。
- **ARM 特定**: `SYSTEM.LNK()`、`SYSTEM.SETLR(x)`、`SYSTEM.LDPSR(b,x)`、`SYSTEM.STPSR(b,x)`(读/写程序状态寄存器)。

**为什么说它是"受控的"口子?** 三点推理:

1. **显式性**: 不安全操作全部必须显式写出 `SYSTEM.` 前缀, 代码审查时一眼可见; 而非像 C 那样任何指针都能解引用, 不安全操作淹没在普通代码里。
2. **局部性**: 底层访问被"关"在 SYSTEM 这一个边界里, 模块主体保持类型安全。`SYSTEM.VAL` 是唯一的"换皮"操作, 其余代码的强类型检查全部保留。
3. **可替代性**: 即使不用 SYSTEM, 还有两条更底层的通道——`CODE ... END` 内联汇编块、以及 `POINTER {UNSAFE}`(见 2.4 与第四章)。但它们都需要显式声明。语言设计的哲学是: **默认安全, 显式地、局部地、有标记地放弃安全**。

对比之下: 汇编语言的"口子"是唯一的——一切皆裸; C 的"口子"无处不在——指针即地址; Oberon 把不安全集中到 SYSTEM 一个名字下, 让"审核者只需要盯住一个模块"。

### 2.5 数学推导: 位字段提取恒等式

系统编程最常见的位操作是"从寄存器字中提取一段位"。讲义给出 `i DIV 10000H MOD 100H` 并注释为"提取 i 的位 20..27"。这里藏着一个值得严格证明的恒等式(并需修正一处讲义笔误, 见下)。

设无符号整数 $$x$$ 的二进制展开为

$$x = \sum_{i=0}^{n-1} b_i\, 2^{i}, \qquad b_i \in \{0, 1\}$$

右移 $$a$$ 位(DIV 等价于整除)得到

$$\left\lfloor \frac{x}{2^{a}} \right\rfloor = \sum_{i=a}^{n-1} b_i\, 2^{i-a}$$

再对 $$2^{b}$$ 取模, 所有 $$i-a \ge b$$ 的项被丢弃, 只剩:

$$\left\lfloor \frac{x}{2^{a}} \right\rfloor \bmod 2^{b} \;=\; \sum_{i=a}^{a+b-1} b_i\, 2^{i-a}$$

这正是**位 $$a$$ 到 $$a+b-1$$ 组成的一段二进制数的值**。即:

$$\text{"提取位 } a..a+b-1 \text{"} = (x \ \text{DIV}\ 2^{a}) \ \text{MOD}\ 2^{b}$$

对应到讲义例子: 要提取位 20..27, 应取 $$a=20, b=8$$, 即 `i DIV 100000H MOD 100H`(因为 $$2^{20} = 100000_{16}$$, $$2^{8} = 100_{16}$$)。讲义转录写的是 `10000H`(=$$2^{16}$$, 提取位 16..23), 与注释"位 20..27"不符——按学科惯例恢复为 `100000H` 并在此标注。

### 2.6 数学推导: 串行链路传输时间与位翻转比特率

**串行传输时间**: UART 的 8N1 帧格式 = 1 起始位 + 8 数据位 + 无校验 + 1 停止位, 共 10 个位时隙。在波特率 $$R$$(bit/s)下, 传输 $$N$$ 字节耗时

$$T = \frac{10\,N}{R}, \qquad \text{有效数据率} = \frac{8}{10}R = 0.8\,R$$

代入练习场景(波特率 115200):

$$T = \frac{10 \times 1024}{115200} \approx 88.9\,\text{ms} \quad (\text{1 KiB 模块})$$

**增量部署 vs 整体刷写**: 若每次改一个约 300 字节的小模块, 串口下发约 26 ms; 若改一处就要整体重刷 20 KB 内核, 约 1.7 s。数量级差异不大, 但增量方案**不需要重新烧卡、不需要重启**, 对"改一个 bug 立刻验证"的调试环路是质变——这正是模块=部署单元的实际收益。

**SPI 位翻转 (bit-banging) 的比特率上界**: SPI 模块用软件翻转 GPIO 模拟时钟, 每个位周期至少两次等待(`HalfClock = 100\,\mu s`): 一次数据建立、一次时钟沿。故位周期下界

$$R_{\text{spi}} \le \frac{1}{2 \cdot \text{HalfClock}} = \frac{1}{2 \times 100\,\mu\text{s}} = 5\,\text{kbit/s}$$

注释"very conservative"即此意: 留足余量, 保证在任何 CPU 频率下时序都成立; 实际可用示波器调小 HalfClock。

### 2.7 修复链: 指令字自指成链表

对象文件里, 跨模块引用(外部调用)如何被记住? 最朴素的做法是维护一张独立的"重定位表"。而 Oberon 的修复链用一个**零额外内存**的技巧: **把指令字本身改写成链表节点**。

外部调用在编译时先填成一个**占位指令**, 其字被重写为打包的修复信息:

$$\text{instr} = (\text{op} \ll 20) \ \text{OR}\ (\text{pno} \ll 16) \ \text{OR}\ \text{next}$$

- 低 16 位 `next`: 下一条修复位置的字偏移(0 = 链尾);
- 中间位 `pno`: 被调用过程/模块在导入表或入口表中的序号;
- 高位 `op`: 修复操作码(如 `opBL` 表示"这是分支链接调用")。

装载/链接时遍历:`next := instr MOD 10000H`(取低 16 位)、`pno := instr DIV 10000H MOD 100H`、`op := instr DIV 100000H MOD 100H`。需标注: 讲义此处位宽(`pno` 用 `MOD 100H` 与 `op` 用 `DIV 100000H MOD 100H` 在位 20..23 重叠)转录可能不精确; **精粹是"复用指令字做链表指针", 省去独立的修复表, 对象文件更紧凑**——对从串口下载模块的嵌入式场景很要紧。真实位宽以实现为准(例如 pno 用 4 位即可容纳模块内过程序号)。

## 三、算法与实现 (Algorithms & Implementation)

### 3.1 从源码到内核: 练习一的构建流水线

练习一(assignment01)展示了最小构建环路的完整命令序列(在 `oberon` shell 中):

```
Compiler.Compile -p=ARM RPI.MinimalLED.Mod      (1) 交叉编译(生成 ARM 代码)
Linker.Link     -p=RPI MinimalLED               (2) 静态链接出内核映像 kernel.img
FoxARMInstructionSet.Disassemble kernel.img     (3) 反汇编, 核对生成的机器码
exit
```

或一键执行 `./oberon execute MakeMinimalLED.txt`。随后把 `kernel.img` 拷入 SD 卡 FAT 分区, 插入断电的树莓派, 上电, 看 LED。

**时序与推理**:

1. **SD 卡启动**: 树莓派的 VideoCore GPU 固件从第一个 FAT 分区找到 `kernel.img`, 载入地址 **0x8000**, 然后 ARM 从 0x8000 开始执行(0x8000 是 RPi2 的预定义加载地址与入口点)。
2. **为什么分两步(编译 + 链接)?** 编译只处理"MinimalLED 这一个模块", 链接才把它拼成"以 0x8000 为入口的可启动映像"。练习一第 2 部分(Blinkenlights)故意给一个"看似能亮、实际不闪"的程序, 让学生反汇编链接产物、读懂映像布局后自己补上缺失的循环/延时——直观体会"链接后映像里有什么"。
3. **为什么反汇编?** 目标是裸机, 无法上调试器; 反汇编是"看编译器到底生成了什么"的唯一窗口。这呼应练习目的: 认识 ARM 汇编的边界, 学会读技术手册(BCM2835)。

### 3.2 完整 Minos 内核构建: MakeMinos

练习二(assignment02)的构建更完整。Minos 内核由约 20 个模块组成, 构建分三步(`./oberon execute MakeMinos.txt`):

```
(1) 交叉编译 Minos 全部模块(产生紧凑、专为 Minos 设计的对象文件格式):
    Compiler.Compile -p=Minos  Minos/RPI.Platform.Mod Minos/ARM.FPE64.Mod
        Minos/ARM.Builtins.Mod Minos/Heaps.Mod Minos/RPI.UartMin.Mod
        Minos/RPI.Kernel.Mod Minos/Utils.Mod Minos/Strings.Mod
        Minos/Device.Mod Minos/RPI.Uart.Mod Minos/Log.Mod
        Minos/SerialLog.Mod Minos/OFS.Mod Minos/OFSRamVolumes.Mod
        Minos/Tools.Mod Minos/Modules.Mod Minos/Minos.Mod
        Minos/Out.Mod Minos/In.Mod

(2) 生成内核入口之前的引导代码(裸汇编, 设初始栈):
    Compiler.Compile -p=ARM Minos/RPI.MinimalInit.Mod
    Linker.Link -p=RPI --fileName=minimalinit.img MinimalInit

(3) 把引导代码与所有 Minos 模块链接成最终内核映像:
    MinosLinker.Link minimalinit.img 108000H kernel.img OFSRamVolumes SerialLog Minos
```

**每一步的职责与推理**:

- **步骤(1)用 `-p=Minos` 而(2)用 `-p=ARM`**: 编译器是同一套代码的多后端(Fox 编译器约 5 万行, 支持多目标), `-p` 选择目标平台。Minos 后端产出的对象文件格式特意做得很紧凑简单, 便于运行时装载(见 2.7 的修复链)。
- **步骤(2)的 `MinimalInit`**: 这段代码在**任何模块体执行之前**运行: 设置初始栈指针、把内核从 0x8000 **拷贝到 0x108000**、跳转到内核起始地址。为什么拷贝? 因为 0x8000 是 GPU 装载区, 内核需要搬到自己的稳定地址 0x108000, 而 RPi2 内存基址之上还有 GPU 保留区, 0x108000 避开之。
- **步骤(3)的 `MinosLinker.Link minimalinit.img 108000H kernel.img ...`**: 参数依次是引导映像、内核装载地址、输出文件名、**要静态链接进内核的模块名**。`OFSRamVolumes SerialLog Minos` 是内核的"根"模块——它们的导入被递归拉入, 构成内核的完整模块闭包。`~` 是命令结束标记。
- **可执行命令/脚本**: 这些步骤都可合并为 `MakeMinos.txt` 脚本逐行执行; 独立成行则便于在 `oberon` shell 中逐步调试。**为何用文本脚本?** Oberon shell 把"命令序列"作为一等对象, 构建过程本身可复用、可版本化——与 Makefile 异曲同工, 但无需新工具。

### 3.3 模块装载与激活流程

命令 `M.P` 的激活流程(讲义流程图转写):

```
调用 M.P (P 为 M 的无参导出过程)
        |
        v
   M 已加载?
    /     \
  是       否
  |         |
  v         v
执行 M.P   加载 M; 递归加载并初始化 M 的所有导入模块;
           (先执行被导入者的模块体, 再执行 M.Body)
           执行 M.P
```

三条规则及其"为什么":

1. **模块按需加载 (loaded on demand)**: 只有命令被调用、或某模块被导入时才加载。内核启动时只静态加载内嵌的模块(它们在映像里, 属于"已加载")。
2. **模块体 (module body) 在加载时执行一次且仅一次**: 模块的初始化(校准、配置 GPIO)放在 `BEGIN ... END SPI;` 处。依赖顺序由导入关系决定——被导入者先初始化, 保证任何模块在其导入者运行前就绪。这是"构造顺序即导入顺序"的简单化策略。
3. **修改的模块只有重新加载才生效**: 装载是"替换"语义。调试环路因此变成: 宿主机重编译 → 串口下发新模块 → 装载 → 观察, 而不用重启内核。**这使"改一行→验证"的反馈延迟压缩到串口传输量级(见 2.6)**。

### 3.4 模块卸载与引用计数 (assignment02)

练习二的核心任务: 给 Minos 的 `Modules` 模块补上 `Unload`。卸载约束(讲义):

> 模块 M 可卸载, 当且仅当: (a) 不存在已加载模块导入 M, 且 (b) M 未被静态链接进内核。

算法伪代码:

```
PROCEDURE Unload(CONST name: ARRAY OF CHAR);
  M := 沿 root 链表查找名为 name 的已加载模块;
  IF M = NIL THEN 报错; RETURN END;
  IF 存在已加载模块 N 且 N 导入了 M THEN 拒绝卸载 END;
  IF M 被静态链接进内核 THEN 拒绝卸载 END;
  把 M 从 root 链表中摘除;
  FOR M 导入的每个模块 P DO
     P 的引用计数递减;  IF 计到 0 且 P 可卸载 THEN 递归卸载 P END
  END;
  (* 内存不可回收, 本课程忽略 —— 注释: "Please ignore the fact that memory
     cannot be de-allocated" *)
END Unload;
```

**设计难点与推理**(讲义提示两个问题):

1. **数据结构没为"谁导入了我"做准备**: `Modules.Module` 记录里没有反向导入列表。直接给记录加字段, 会**改变模块记录的二进制布局**——而链接器与运行时装载器是**独立编译的宿主机程序**, 它们按固定布局解释对象文件。改布局 = 必须同步改链接器。**为什么不改?** 改链接器意味着所有已存在的内核映像与工具链全部作废, 代价过高。
2. **替代方案(讲义提示藏在 `Modules.Mod` 注释里)**: 在 `Modules` 模块内部维护一张**并行的侧表 (side table)**——例如把模块名哈希到它导入了哪些模块、又被谁导入, 全部放在 `Modules` 自己的数据区, 不碰 `Module` 记录的布局。这样装载器/链接器无需任何改动。**原则: 公共二进制格式冻结, 新功能在各自模块内部消化。**

引用计数的"为什么": 卸载 M 前必须让 M 的依赖链完整。若 P 只被 M 导入, M 卸载后 P 无引用, 也应一并卸载(否则泄漏); 若 P 还被其它模块导入, 则 P 的引用计数不归零, 保持存活。计数语义 = "还有谁在用我", 与引用计数垃圾回收同构, 只是作用对象是模块而非堆对象。

### 3.5 修复链的装载期执行

静态链接与动态装载共享同一段修复逻辑(取自 `Modules` 模块):

```
WHILE (fixloc # 0) DO
   SYSTEM.GET(pbase + fixloc*4, instr);   (* 读出占位指令字 *)
   next := instr MOD 10000H;              (* 下一修复位置 *)
   pno  := instr DIV 10000H MOD 100H;     (* 目标过程/模块序号 *)
   op   := instr DIV 100000H MOD 100H;    (* 修复操作, 如 opBL *)
   ...                                    (* 查导入表/入口表, 重写指令 *)
   fixloc := next;
END;
```

流程: 对象文件头部给出 `Fixuproot`(链头); 每步读出一个"节点"(指令字), 提取目标信息, 把该位置**重写为真正的分支/调用指令**(如 ARM 的 `BL`), 然后沿 `next` 前进, 直到 0。**为什么在指令字里直接打包而非单独表?** 空间(嵌入式下载)与实现简单。代价: 修复完成前该位置是"伪指令", 期间不可执行——但链接/装载是串行的原子步骤, 无并发访问, 成立。

### 3.6 引导映像 (Bootfile) 与启动时序

**Bootfile**: 内核模块层次**静态链接**而成的单个映像, 带预定义加载地址与入口点(RPi2 为 0x8000), 在宿主机由"bootlinking"命令生成。映像头部含**最小初始化设置**(栈指针等), 头部之下依次是引导代码、各模块代码与数据。

**启动时序(与第3章衔接)**:

1. 上电, VideoCore(GPU)从 SD 卡 FAT 分区读 `kernel.img`, 载入 0x8000。
2. ARM 从 0x8000 执行 `MinimalInit`: 设栈 → 把内核拷贝到 0x108000 → 跳转。
3. 内核装载器依导入顺序执行各模块体(`{OPENING}` 过程在最前, `{CLOSING}` 过程在所有模块体之后)。
4. 内核进入命令解释器循环, 等待宿主机经串口发来的命令(`Zeus.Cmd ...`)。

**宿主机命名呼应**: Zeus(宙斯)是宿主端, Minos(米诺斯)是目标端——神话里米诺斯是宙斯之子, 喻意"宿主机发号施令, 目标机听令执行"。这层命名也点出本章的权力结构: **构建的一切决定权在宿主机**。

## 四、代码实现 (Code)

### 4.1 MODULE SPI: 位翻转串行外设(逐行注释)

讲义示例。省略号处(常量 `SELECT`/`SCLK`/`MOSI` 与过程 `WriteByte`)依 BCM2835 手册(SPI0 位于 GPIO 7..11, 复用功能 0)与位翻转惯例补全, 标注 `<<恢复>>`。

```
(* ================================================================
   MODULE SPI -- Raspberry Pi 2 SPI 接口 (Bit-banging 位翻转实现)
   ------------------------------------------------------------------
   不用硬件 SPI 外设, 完全靠软件翻转 GPIO 引脚来模拟 SPI 时序。
   ================================================================ *)
MODULE SPI;
IMPORT Platform, Kernel;   (* Platform: 树莓派 GPIO 寄存器封装(SetBits/
                              ClearAndSetBits/WriteBits 等);
                              Kernel: 内核服务, 如微秒级等待 MicroWait *)

CONST
   HalfClock = 100;        (* 半个时钟周期 = 100 微秒, 极保守的取值;
                              位翻转的时序完全由软件等待撑出, 必须留余量 *)
   SCLK  = {11};           (* <<恢复>> 时钟线 = GPIO 11 *)
   MOSI  = {10};           (* <<恢复>> 数据线 = GPIO 10 (主出从入) *)
   SELECT = {8};           (* <<恢复>> 片选线 = GPIO 8 (CE0), 低电平有效 *)

PROCEDURE SetGPIOs;        (* 把用到的引脚配置成 GPIO 输出模式 *)
BEGIN
   (* GPFSEL0 的位 21..29 恰好覆盖 GPIO 7,8,9(每个 GPIO 用 3 位)。
      先整体清零 {21..29}, 再置 {21,24}: 即 GPIO7 = 001、GPIO8 = 001
      (输出), GPIO9 = 000(输入)。*)
   Platform.ClearAndSetBits(Platform.GPFSEL0, {21..29},{21,24});
   (* GPFSEL1 的位 0..5 覆盖 GPIO 10,11; 置 {0,3} 使两者为输出(001)。 *)
   Platform.ClearAndSetBits(Platform.GPFSEL1, {0..5},{0,3});
END SetGPIOs;

(* 导出的过程(名字带 *): 可被其它模块 IMPORT SPI 后调用;
   无参导出过程还可作为命令由内核按名字调用 *)
PROCEDURE Write* (CONST a: ARRAY OF CHAR);
VAR i: SIZE;               (* SIZE: 无符号下标/长度类型 *)
BEGIN
   Kernel.MicroWait(HalfClock);                  (* 建立时间: 片选先就位 *)
   Platform.WriteBits(Platform.GPCLR0, SELECT);  (* 拉低片选 -> 开始传输 *)
   Kernel.MicroWait(HalfClock);
   FOR i := 0 TO LEN(a)-1 DO                     (* 逐字节写数据 *)
      WriteByte(a[i]);                           (* 每 bit 翻转一次时钟 *)
   END;
   Kernel.MicroWait(HalfClock);
   Platform.WriteBits(Platform.GPSET0, SELECT);  (* 拉高片选 -> 结束传输 *)
END Write;

(* <<恢复>> 发送单个字节: MSB 先行; 每比特: 置数据位 -> 时钟上升 -> 时钟下降。
   接收方(MISO)时序对称, 本实现只写不读。 *)
PROCEDURE WriteByte(b: CHAR);
VAR j: INTEGER;
BEGIN
   FOR j := 7 TO 0 BY -1 DO                     (* 从最高位 7 到最低位 0 *)
      IF ODD(ORD(b) DIV (1 SHL j)) THEN         (* 提取第 j 位(见 2.5 恒等式) *)
         Platform.WriteBits(Platform.GPSET0, MOSI)   (* 1: 置高数据线 *)
      ELSE
         Platform.WriteBits(Platform.GPCLR0, MOSI)   (* 0: 拉低数据线 *)
      END;
      Kernel.MicroWait(HalfClock);              (* 数据稳定 *)
      Platform.WriteBits(Platform.GPSET0, SCLK);(* 时钟上升沿: 从机采样 *)
      Kernel.MicroWait(HalfClock);
      Platform.WriteBits(Platform.GPCLR0, SCLK);(* 时钟下降沿, 准备下一位 *)
   END
END WriteByte;

BEGIN                        (* 模块体: 模块被加载时执行一次且仅一次 *)
   SetGPIOs;                 (* 初始化引脚, 之后再无多余动作 *)
END SPI.
```

**工程细节**: `CONST a: ARRAY OF CHAR` 是开放数组参数, 调用者可传任意长度字符串; 用 `LEN(a)` 取长度, 不依赖固定上限。`Platform` 把"写寄存器"抽象成 `WriteBits(reg, bits)`(置位)/`ClearAndSetBits(reg, clear, set)`(清零+置位), 使模块逻辑与寄存器地址解耦——**设备驱动分两层**: 寄存器封装(Platform)与协议逻辑(SPI), 后者可移植。

### 4.2 MODULE Timer: 命令即无参导出过程

```
MODULE Timer;                      (* 计时器模块: 演示"命令"这一语言机制 *)
IMPORT Kernel, Out := Log;         (* 导入重命名: Out 是 Log 的别名 *)
VAR global: INTEGER;               (* 模块级变量: 供命令之间传递状态 *)
    factor: REAL;                  (* 换算系数: tick 数 -> 秒(校准得到) *)

   PROCEDURE Start*(VAR ticks: INTEGER);
   BEGIN ticks := Kernel.GetTicks();  (* 记录当前 tick 计数
                                         (讲义源稿写作 time, 应为参数 ticks) *)
   END Start;

   PROCEDURE Step*(VAR ticks: INTEGER): REAL;
   VAR previous: INTEGER;
   BEGIN previous := ticks;
         ticks := Kernel.GetTicks();       (* 取第二次采样 *)
         RETURN (ticks - previous) * factor (* 两次采样间的秒数(REAL) *)
   END Step;

   (* 无参导出过程 -> 自动成为命令: 内核/宿主机可按名字调用 *)

   PROCEDURE Tick*;               (* 命令: 开始计时 *)
   BEGIN Start(global);
   END Tick;

   PROCEDURE Tock*;               (* 命令: 停止并打印 *)
   BEGIN Out.String("elapsed seconds: ");
         Out.Real(Step(global), 20);   (* 以 20 个字符宽输出实数 *)
         Out.Ln;
   END Tock;

   PROCEDURE Calibrate;           (* 未导出: 模块私有, 测出 factor *)
   BEGIN (* ... 测量真实频率后写 factor ... *)
   END Calibrate;

BEGIN Calibrate();                (* 模块体: 加载时校准一次 *)
END Timer.
```

**推理**: `VAR` 参数(按引用)让 `Start`/`Step` 与调用方共享同一变量; `factor` 是 `REAL`, `(ticks-previous)*factor` 自动提升为 REAL——**类型转换显式而算术提升规则简单**, 是"可 3000 行编译器"的语言设计前提之一。`Tick`/`Tock` 无参, 于是 `Zeus.Cmd Timer.Tick` 就能在串口命令行执行它们——**命令 = 语言对"远程过程调用"的最简实现**。

### 4.3 底层访问三件套: SYSTEM.PUT / 位集合 / 状态寄存器

```
(* 没有汇编的底层访问: SYSTEM.PUT 直接写内存映射寄存器。
   点亮 GPIO21 上的 LED —— 所谓"Let there be light"(Sign of Life)。 *)
PROCEDURE LetThereBeLight;
CONST GPSET0 = 03F20001CH;     (* BCM2835 GPIO 置位寄存器地址 *)
BEGIN
   SYSTEM.PUT(GPSET0, {21});   (* 向该地址写位集合 {21}: 置位 GPIO21 *)
END LetThereBeLight;
```

位集合 `{21}` 是一个 `SET`, 在 32 位机器上就是一个字, 第 21 位为 1。`SYSTEM.PUT` 把该字写入内存映射地址——**一条 `str` 指令的事, 但用高层语法写出**, 类型检查仍把关: `GPSET0` 是常量地址, `{21}` 是 SET, 两个类型都合法。

```
(* 用位集合操作 ARM CPSR, 打开中断使能。
   顺带展示位集合的一族运算。 *)
PROCEDURE EnableIRQs*;
VAR cpsr: SET;
BEGIN SYSTEM.STPSR( 0, cpsr );  (* STore PSR: 把 CPSR(寄存器 0)读出到 cpsr *)
      cpsr := cpsr - {7};       (* 清除第 7 位: CPSR 位 7 = I, IRQ 禁用位 *)
      SYSTEM.LDPSR( 0, cpsr );  (* LoaD PSR: 把 cpsr 写回 CPSR *)
END EnableIRQs;
```

**位集合 (SET) 一族的运算与数学意义**: 集合即位掩码, 运算符与集合论一一对应:

- `s := {0,2,5}` 构造含位 0,2,5 的集合(整数值 $$2^0+2^2+2^5 = 37$$);
- `s + {1,3,5}` 并入 = 位或; `s - {1,2,3}` 差 = 位与非;
- `s * {1..6}` 交 = 位与; `INCL(s,5)` / `EXCL(s,8)` 单元素并入/剔除;
- `SHL(s,3)` 左移、`ROL(s,2)` 循环左移、`SHR(s,3)` 右移。

`EnableIRQs` 的推理: 位 7 是 ARM CPSR 的 I(IRQ disable)位, `cpsr - {7}` 即"去掉禁用位"= 允许 IRQ。读-改-写的三步(`STPSR` → 算术 → `LDPSR`)是"小心地动状态寄存器"的标准姿势: **先读原值, 只改目标位, 再写回**, 绝不整体覆盖——其它位(如处理器模式、FIQ 位)必须原样保留。此外 `i DIV 10H` 右移 4 位、`i MOD 10H` 取低 4 位、`ODD(i)` 测试位 0, 都是 2.5 恒等式的直接应用。

### 4.4 MODULE MinimalLED: 内联汇编与 OPENING/CLOSING

练习一的手写 ARM 汇编版本, 展示 `CODE ... END` 内联汇编块与两个特殊旗标:

```
MODULE MinimalLED;
IMPORT SYSTEM;                (* 写内联汇编需要 IMPORT SYSTEM *)

(* {OPENING}: 被链接到内核映像最开头的过程, 即内核入口点 *)
PROCEDURE {OPENING} Entry;
CODE                          (* 内联汇编块 *)
     ldr r0, [gpio]           ; 从 gpio 标号处取基地址 0x3f200000 到 r0
     mov r1, #8               ; r1 = 8 = 二进制 1000(置第 3 位)
     str r1, [r0,#8]          ; 写 0x3f200000+8 = GPFSEL0: GPIO2 配成输出
     mov r1, #0x200000        ; r1 = 2^21(第 21 位)
     str r1, [r0, #0x1c]      ; 写 0x3f200000+0x1c = GPSET0: 置位 GPIO21
     b end                    ; 跳过下面的内嵌数据
     gpio: d32 0x3f200000     ; 数据: GPIO 外设基地址
     end:
END Entry;

(* {CLOSING}: 在所有模块体执行之后被链接的收尾过程 *)
PROCEDURE {CLOSING} Exit;
CODE
     end:
     b end                    ; 空转死循环: 内核到此已无事可做
END Exit;
END MinimalLED.
```

**逐条推理**: `ldr r0, [gpio]` 而非 `mov r0, #0x3f200000`, 因为 ARM 的立即数不能一次编码这么大的常量——先把它作为字面量放在代码区(`d32`), 用 `ldr` 相对加载, 这叫 **literal pool** 技巧。GPFSEL0 的位 0..2 是 GPIO2 的功能选择(001 = 输出), `str` 写入值 8 即把 GPIO2 设为输出; 0x1c 处是 GPSET0, 置第 21 位点亮 GPIO21。**`{OPENING}` / `{CLOSING}` 的语义**: 链接器把 OPENING 过程放在映像开头、CLOSING 放在模块体序列之后, 从而在**任何模块体运行之前/之后**插入裸机初始化与收尾——这是"内核怎么知道自己该干什么"的引导契约, 与 3.6 的启动时序衔接。

### 4.5 MODULE TestLED: UNSAFE 指针

用 `POINTER {UNSAFE}` 把整个 GPIO 寄存器区映射成记录, 以类型化字段访问代替裸地址:

```
MODULE TestLED;
IMPORT SYSTEM;

CONST GPIO = 03F200000H;          (* BCM2835 外设基地址(树莓派 2) *)
VAR
   gpio: POINTER {UNSAFE} TO RECORD   (* UNSAFE: 与 ADDRESS 赋值兼容,
                                         C 式裸指针; 不被垃圾回收跟踪 *)
      GPFSEL: ARRAY 6 OF SET;         (* 6 个功能选择寄存器, 每个 32 位 *)
      res0: ADDRESS;                  (* 布局对齐填充, 与手册一致 *)
      GPFSET: ARRAY 2 OF SET;         (* GPIO 置位寄存器 *)
      ...
   END;

  PROCEDURE SwitchOnLED;
  BEGIN
     gpio.GPFSEL[2] := {3};       (* GPFSEL2 位 0..2 = GPIO20: 001 输出 *)
     gpio.GPFSET[0] := {21};      (* GPSET0 第 21 位: GPIO21 置 1, LED 亮 *)
  END SwitchOnLED;

BEGIN
   gpio := GPIO;                  (* 把裸地址常数赋给 UNSAFE 指针: 唯一的"桥" *)
   SwitchOnLED;
END TestLED.
```

**与汇编版的对比**: 同一件事(点亮 LED), 汇编版在寄存器位级别手工拼字段; 这里把寄存器区当作**一个类型化的结构体**, 编译器负责字段偏移(GPFSEL 数组下标、记录布局), 可读性大幅提升, 且下标/类型仍受检查。**UNSAFE 指针的代价**: 不参与垃圾回收、无边界保证、`gpio := GPIO` 把任意整数当指针——所以必须显式标注, 提醒读者"此处放弃了语言的安全承诺"。

### 4.6 类型声明与继承(逐行注释)

```
(* 类型声明: 记录与指针的惯用法 *)
TYPE
   Device      *= POINTER TO DeviceDesc;   (* 引用类型(指针), 赋值传递引用 *)
   DeviceDesc* = RECORD                     (* 值类型(记录) *)
      id*: INTEGER;                         (* 导出字段 *)
      Open*:  PROCEDURE (dev: Device);      (* 过程类型字段: 多态入口 *)
      Close*: PROCEDURE (dev: Device);
      next*: Device;                        (* 指向下一条, 形成链表 *)
   END;

   TrapHandler* = PROCEDURE(type, adr, fp: INTEGER; VAR res: INTEGER);
                                            (* 带签名的过程类型:
                                               异常处理程序的统一接口 *)
   NumberType*  = REAL;                     (* 类型别名 *)
   DeviceName*  = ARRAY DeviceNameLength OF CHAR;   (* 数组类型 *)
   Data*        = POINTER TO ARRAY OF CHAR;         (* 动态数组指针类型 *)
```

**继承 + 类型测试/守卫(讲义 Task 例子, 逐行注释)**:

```
TYPE
   Task* = POINTER TO TaskDesc;              (* 任务: 引用类型 *)
   TaskDesc* = RECORD
      proc: PROCEDURE (me: Task);            (* 该任务要执行的例程 *)
      next: Task;                            (* 任务链表中的后继 *)
   END;

   PeriodicTask* = POINTER TO PeriodicTaskDesc;      (* 周期任务: 扩展 Task *)
   PeriodicTaskDesc* = RECORD (TaskDesc)     (* (TaskDesc) 表示继承 *)
      priority: LONGINT;                     (* 调度优先级 *)
      interval: LONGINT;                     (* 执行间隔(毫秒) *)
   END;

VAR task: Task;
...
IF task IS PeriodicTask THEN ... END;        (* 类型测试: 运行期判定 *)
IF task(PeriodicTask).priority = 1 THEN ... END;
                                             (* 类型守卫: 若不匹配则陷阱,
                                                之后安全访问扩展字段 *)
WITH task: PeriodicTask DO                   (* 测试 + 守卫的组合:
   ...                                       (* 在此块内 task 的静态类型
                                               收窄为 PeriodicTask *)
ELSE ... END;
```

**为什么这样设计**: 设备 `Device` 用"记录 + 过程字段"实现**结构化多态**(不用继承也能分派); 任务用继承扩展出周期任务; 类型测试/守卫让运行期**安全地**分辨子类型——编译器把 `IS` 编译成 2.3 节的一次比较, 把守卫编译成测试 + 收窄, 无需手动类型转换, 也杜绝 C 里裸指针强转的未定义行为。

### 4.7 编译与链接示意(对象文件格式)

```
 编译示意图:
   A.mod ──Compiler.Compile──► A.smb (符号文件: 接口 + 指纹 110110011)
                              ► A.arm (对象文件: 代码与数据 + 修复链)
   B.mod(IMPORT A) ──► 编译时读 A.smb ──► B.smb 记录 A 的指纹 110110011
                                        ► B.arm (代码与数据)

 链接示意图:
   A.arm + B.arm ──Linker──► 内核映像 kernel.img
   B.arm 记录: "编译 B 时, A 的指纹 = 110110011"
   链接/装载时核对: 当前 A 的指纹 == 110110011? 不等则版本错误。

 二进制对象文件格式(A.arm):
   Header : Name | Key | Fixuproot        (名字 / 模块键 / 修复链头)
   Imports: (Name | Offset)*              (导入的模块)
   Commands:(Name | Offset)*              (可作命令的无参导出过程)
   Entries: (Name | Offset)*              (导出的过程与变量入口)
   Datasize                              (数据区大小)
   Codesize                              (代码区大小)
   Data/Code                             (数据与代码, 含被占用的修复字)
```

**为什么对象文件需要这么多"目录"**: 装载器要能在不知道源码的情况下回答: 它导入谁(链接依赖)、暴露哪些命令(命令解释器注册表)、哪些入口可被外部引用(符号表)、数据/代码各占多大(内存布局)。`Key`(模块键)与 `Fingerprint` 一起构成"这是哪个版本的哪个模块"的身份信息。

## 五、核心 Takeaway 与延伸阅读 (Takeaways)

**核心洞察**:

1. **模块 = 编译单元 = 装载单元 = 部署单元**。Oberon 没有程序只有模块; 模块既可静态链接成内核又可动态加载。三者合一使"改一处、编译一处、上传一处、不重启"成为可能——增量部署不是特性, 而是体系结构自然推论。
2. **独立编译的安全由"接口契约 + 指纹"保证**。符号文件是接口, 指纹是版本标记; 编译期读接口、装载期验指纹, 把"版本不匹配"提前到装载时报错, 而不是运行期崩溃。这是模块化系统的关键工程点。
3. **SYSTEM 伪模块是"受控的底层口子"**。高层语言默认安全, 需要裸访问时通过 SYSTEM(或 `CODE`/`{UNSAFE}`)显式、局部、有标记地放弃安全; 审核者只需盯住 SYSTEM。这与 C"处处不安全"形成对照, 也与 RISC 的精简哲学同构——把能力集中、把默认收严。
4. **强类型 + 运行期类型守卫是裸机安全的支柱**。编译期静态检查消掉整类错误(下标、类型); 类型描述符按层级索引使类型测试 O(1); 类型守卫让向下转型安全、显式。3000 行编译器能成立的前提正是语言故意做小做简。
5. **交叉开发的分工原则: 资源在宿主机, 时序在目标机**。宿主机负责一切构建与符号管理, 目标机只运行; UART 是脐带, SD 卡是胎盘。构建环路(编辑→编译→链接→下载→运行)的步长决定开发体验——这是系统软件工程的元问题。

**开放问题与研究方向**:

- 动态装载的边界: 除指纹外, 运行期装载的类型安全还能怎样加强(例如在类型描述符上做运行时验证)?
- 模块卸载后的内存回收: 本课程"忽略内存不能释放"; 引入 GC 后模块卸载如何与 GC 协作?
- 编译器规模之辩: 在保持单遍、可读的前提下, 语言还能加多少特性而不膨胀(见 Wirth 对 Oberon07 的删减)?
- 交叉开发的自动化: MakeMinos 用文本脚本驱动; 更复杂的构建图如何表达依赖(与 Make/Ninja 的对比)?

**延伸阅读**:

- N. Wirth, *Compiler Construction* [Wirth, ETH, 2017] —— 3000 行编译器的全部细节。
- N. Wirth & J. Gutknecht, *Project Oberon* [Wirth/Gutknecht, 1992/2013] —— 模块装载与修复链(ORG.Mod / Modules.Mod)的完整实现。
- *Oberon Language Report (Draft 2019)* [课程文档] —— 本章语言的权威定义。
- *BCM2835 ARM Peripherals Technical Manual* [Broadcom, 2012] —— GPIO/SPI/UART 寄存器手册。
- R. E. Bryant, D. R. O'Hallaron, *Computer Systems: A Programmer's Perspective* [CS:APP, 3rd ed.] —— 链接、栈帧、位运算的通用基础。

## 六、练习与思考 (Exercises)

**练习一: 汇编点亮 LED(对应 assignment01 第 1 部分)**
用 ARM 汇编把 GPIO 21 配成输出并置位, 编译链接成 `kernel.img` 拷入 SD 卡, 上电验证 LED 亮。
提示: GPIO 引脚号**不等于**扩展排针号, 查 BCM2835 手册与 pinout 图; 编译链接命令见 3.1。思考: 为什么 `mov r0, #0x3f200000` 不能直接写? (对比 4.4 的 literal pool)

**练习二: Blinkenlights(assignment01 第 2 部分)**
讲义给出的闪烁程序"看似正确却不闪"。编译链接后反汇编 `kernel.img`, 找出缺失的东西并修补, 使 LED 真正闪烁。
提示: 观察反汇编产物里的控制流——程序有没有"回到开头重新执行"的路径? 有没有任何延时? 试估计每秒执行的指令数, 并解释你观察到的现象(答案与"没有时钟源/没有循环"有关)。

**练习三: 动态装载 Hello World(assignment02 第 1 部分)**
写 `Hello.Mod`, 用 `Out.String`/`Out.Ln` 打印 "Hello World"; `Compiler.Compile -p=Minos Hello.Mod`, 再经串口 `Zeus.Cmd Hello.World` 执行——**不要链接进内核映像**。
提示: 建立串口连接(`V24.Map`/`Zeus.Connect`), 用 `Zeus.Cmd Minos.ShowModules` 验证链路。思考: 为什么这条命令能"凭空"执行一个运行时才下载的模块? 它与"命令注册表 + 动态装载"机制有何关系?

**练习四: 实现模块卸载(assignment02 第 2 部分)**
在 `Modules` 模块补全 `Unload(name)`: 仅当无已加载模块导入 M 且 M 未被静态链接时才卸载, 并调整被导入模块的引用计数。用 `Minos.Unload <moduleName>` 验证。
提示: `root` 是已加载模块链表头; 不要改 `Modules.Module` 记录布局(那会迫使改链接器, 为什么?), 在 `Modules` 内用侧表维护导入关系(源码里以 `STUDENT` 注释给出提示位置)。思考: 引用计数与"内存不能回收"并存时, 卸载的语义还完整吗?

**思考题 A**: `SYSTEM.PUT(GPSET0, {21})` 与 C 中 `*(volatile uint32_t*)0x3F20001C = (1<<21)` 有何本质区别? Oberon 为什么认为前者"更安全"? 编译器可以据此做哪些 C 做不了的检查?

**思考题 B**: 若某模块 A 的接口新增一个导出过程(签名变化), 已编译的模块 B 在装载时会发生什么? 依赖指纹机制解释, 并说明这正是"独立编译"能长期成立的原因。

**思考题 C**: 3000 行编译器 vs gcc/llvm 数百万行, 差异中哪些是"故意不做"、哪些是"无力做到"? 如果让你给 Oberon07 加一个特性, 它会立刻把编译器推到多大规模?

<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="ch01_系统构建导论.md">← 第1章 系统构建导论</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div><a href="ch03_系统启动.md">第3章 系统启动 →</a></div>
</div>
