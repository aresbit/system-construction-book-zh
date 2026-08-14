# 第5章: 底层设备 I/O：MMC、串行与 SPI (Low-Level Device I/O: MMC, Serial & SPI)

> 原课程: System Construction, ETH Zürich, Autumn 2019
> 主讲: Felix Friedrich, Paul Reed
> 本章基于 syscon05: 底层设备 I/O：MMC、串行与 SPI

## 一、本章概要 (Overview)

### 1.1 核心问题与动机

前四章我们搭起了 CPU、内存、异常与中断的全部基础设施，但一个内核如果无法读写磁盘、无法从键盘/串口取输入、无法点亮一个 LED，它只是一座孤岛。操作系统与真实世界交互的**唯一**途径就是设备（device）——而设备几乎都不在 CPU 的核心寄存器堆里，而是挂在外设总线上。本章要回答三个层层递进的问题：

1. **软件如何与硬件对话？** —— 设备以什么方式暴露给 CPU？答案是内存映射寄存器（memory-mapped register）：外设寄存器被编址进 CPU 的地址空间，软件"读寄存器/写寄存器"就是在跟设备对话。
2. **位（bit）如何在线路上传输？** —— 一次一个 bit 的串行传输（serial transmission）是板外通信的主流。我们要理解串行的分类学（方向、主从、同步性），并吃透三种代表性协议：**UART**（异步、自定时、点对点）、**SPI**（同步、显式时钟、主从高速）、**MMC/SD 卡**（基于 SPI 与专用总线之上的命令/响应块存储协议）。
3. **如何驱动设备而不浪费 CPU？** —— 轮询（polling）与中断（interrupt）两种交互方式的定量取舍，以及 FIFO（先入先出缓冲）如何用"批量搬运"调和两者。

### 1.2 与前后的逻辑关系

- **承前**：第 4 章建立的异常/中断基础设施在本章迎来第一个真实用户——UART 的中断驱动驱动（interrupt-driven driver）。中断不是抽象概念，而是"设备有数据了，来搬运"这一事件的载体。
- **启后**：第 6 章把单核问题推广到 SMP，驱动必须可重入（reentrant）、寄存器访问必须原子；GPIO/MMC 是后续系统启动时挂载文件系统、驱动网络栈、加载模块的物理前提。第 9、10 章的自研系统里，设备 I/O 收敛为几个内存映射寄存器 + 一个轮询标志位——本章的模型将直接复用。

**素材与修复说明**：讲义 syscon05 为 PPT 转文本，大量时序图与引脚图只剩图注。凡涉及具体寄存器地址、驱动时序、命令编码处，本章按 BCM2835 ARM Peripherals 手册、SD Physical Layer Simplified Specification、MAX7219 数据手册恢复，并在文中标注"（据手册补全）"。

---

## 二、核心概念与数学基础 (Core Concepts & Math)

### 2.1 内存映射 I/O (Memory-Mapped I/O)

**定义**：外设（peripheral）的寄存器被映射进处理器的物理地址空间，成为一个个"假内存单元"。软件对某个地址的**读**，就是在采样设备状态或清除设备标志；对某个地址的**写**，就是在触发设备动作或改变其配置。设备驱动（device driver）的实质，就是"对着正确的地址，按正确的顺序，读写正确的位"。

**为什么用内存映射而不是独立 I/O 空间？** RISC 处理器（如 ARM）没有 x86 那样的 `IN`/`OUT` 专用 I/O 指令，而是**统一编址**（unified address space）：外设、内存、片内 SRAM 都在同一个地址空间里。这带来三个好处：

1. **指令复用**：`LOAD`/`STORE` 即可访问设备，无需专门的 I/O 指令集与特权机制；
2. **保护复用**：MMU 的分页权限、页表属性可以直接作用于外设区域（如把设备页标记为"用户态不可访问"）；
3. **别名复用**：同一外设可以用不同"别名"映射呈现不同缓存属性。

代价是**缓存污染**：设备寄存器是"有副作用的内存"，必须被标记为不可缓存（device memory），否则 CPU 的缓存与编译器会合并、重排、消除访问。语言层面用 `volatile` 表达，硬件层面用页表属性表达。

BCM2835（Raspberry Pi 1）的外设基址在 `0x20000000`（Pi 2/3 为 `0x3F000000`，Pi 4 为 `0xFE000000`）。本章相关外设：

| 外设 | 基址偏移（相对 0x20000000） | 说明 |
|---|---|---|
| GPIO | `0x200000` | 通用输入输出：引脚功能、置位/清零/读取、上下拉 |
| UART (PL011) | `0x201000` | 通用异步收发 |
| SPI0 | `0x204000` | 同步串行接口主机（本章与作业 5 主角） |
| EMMC (SD 主机控制器) | `0x300000` | SD/MMC 卡主机控制器 |

**访问的"契约"**（写驱动时必须时刻牢记）：

- **读 = 采样或副作用**：读状态寄存器返回当前状态；读某些状态寄存器会同时**清除**对应标志（"读即清"，read-to-clear）。驱动必须知道哪个寄存器读了会清哪个标志。
- **写 = 触发**：写数据寄存器即开始一次传输；写控制寄存器即改配置。
- **顺序敏感**：设备寄存器的访问有隐含顺序（如"先置 TA 再写 FIFO"），编译器和 CPU 都不能随意重排。`volatile` 只禁止编译器优化，硬件层面还需依赖总线事务的原子性（单次 APB 总线事务写一个 32 位字，对设备是原子的）。

### 2.2 串行通信分类学 (Taxonomy of Serial Communication)

并行总线（很多根线同时传多个 bit）在板内、片内很普遍，但一旦走出芯片，就面临引脚成本、布线面积、信号偏移（skew）、串扰（crosstalk）的急剧恶化。因此**板外主流一律串行**——USB、PCIe、SATA、以太网、本章的 UART/SPI/MMC 都是串行。串行把速度的赌注押在"提高时钟频率"而非"增加线数"上。串行链路按三个正交维度分类：

**维度一：信号方向（directionality）**

| 类型 | 含义 |
|---|---|
| 单工 (Simplex) | 单向：一端只能发，另一端只能收 |
| 半双工 (Half-Duplex) | 双方都能收发，但**同一时刻只能一个方向**（共享一根信号线或收发互斥） |
| 全双工 (Full-Duplex) | 双方可**同时**收发（两套独立方向） |

**维度二：控制拓扑（master/slave）**：主从（master-slave）架构中，主设备发起所有传输、提供时钟、管理仲裁；从设备只能响应。多主（multi-master）架构则允许多个主设备轮流拿总线（如 I2C、CAN），需要仲裁（arbitration）机制解决冲突。

**维度三：同步性（synchrony）**：

- **同步传输 (synchronous)**：主机额外提供一根时钟线（clock），数据线的每一位与时钟边沿对齐，从机按时钟采样。时钟即节拍，无需双方各自定时。SPI、I2C 属于此类。
- **异步传输 (asynchronous)**：没有时钟线，双方各自用独立时钟，靠**起始位（start bit）触发**并在位单元中点采样。UART 属于此类。

总线类型速览（源自讲义表格，据各协议规范补全备注）：

| 总线 | 线数(+GND) | 方向性 | 同步性 | 典型距离 | 典型速度 | 拓扑 |
|---|---|---|---|---|---|---|
| RS-232 | 2/4–7 | 全双工 | 异步 | 10 m | 115kbps–1Mbps | 点对点，抗干扰差 |
| RS-485 | 2/4 | 半/全双工 | 异步 | 1000 m | 数 Mbps | 差分信号，抗干扰强 |
| SPI | 4(+Vcc) | 全双工 | 同步 | 数 cm | 10 Mbps+ | 主-多从，片选 |
| I2C | 2(+Vcc) | 半双工 | 同步 | 数 m | 100kbps–3Mbps | 寻址式多主 |
| 1-Wire | 1 | 半双工 | 时隙式同步 | 数十 m | 15/125kbps | 主-多从，寄生供电 |
| USB 2.0 | 2(+Vcc) | 半双工 | 异步 | 数 m | 12Mbit/480Mbit | 差分，等时/批量/中断传输 |

### 2.3 UART：帧格式、波特率与采样时机 (Frame, Baud Rate and Sampling)

**UART（Universal Asynchronous Receiver/Transmitter，通用异步收发）**：把字节组织成"帧"逐位发送，**最低位（LSB）在前**。帧格式可配置：数据位 5/6/7/8 位、校验位（奇/偶/无）、停止位 1/1.5/2 位，波特率从 75 到 115200 bps 及以上。最常用的是 **8-N-1**（8 数据位、无校验、1 停止位）。

**负逻辑与起始位**（RS-232 电平）：逻辑 1（mark，空闲态）= −3V 至 −15V；逻辑 0（space）= +3V 至 +15V。**空闲时线路保持负电平**；发送一个字节前，发送端把线路拉高为正电平，产生一个下降沿——这个从 mark 到 space 的跳变就是**起始位（start bit）**，它既是"我要开始发数据了"的信号，又是**接收端本地时钟的同步点**。数据位之后是**停止位（stop bit）**，线路回到负电平（mark），标志帧结束并给接收端留出复位时间。

**为什么在"位单元中点"采样？** 接收端没有时钟线，它必须用自己的本地时钟去猜测每一位落在哪里。它唯一可靠的参考是起始位下降沿：检测到下降沿后，等待半个位周期（到达第一位中点），此后每过一个位周期采样一次。**中点采样**的意义在于：位单元边沿处有信号跳变、振铃与抖动（jitter），而位单元中点的信号最"安顿"、噪声容限最大——这正是眼图（eye diagram）里"眼睛"张开最大的地方。

**中点采样把时钟容限放宽到 ±2.5%**（第一性推导）：设帧长 $$L$$ 位（含起始位与停止位），标称位周期为 $$T$$。接收端在起始位下降沿同步本地时钟，之后在每个位单元中点采样。设收发两端时钟相对标称的误差分别为 $$\varepsilon_t$$ 与 $$\varepsilon_r$$，均以 $$\varepsilon$$ 为界。从同步点到最后一根数据位的中点，大约经过 $$L$$ 个位周期，采样时钟相对输入数据的累计相位偏移最坏为：

$$\Delta \phi \approx 2\varepsilon \cdot L \cdot T$$

中点采样要求偏移不超过半个位周期（±T/2），因此正确接收的条件为：

$$2\varepsilon L < \frac{1}{2} \;\Longrightarrow\; \varepsilon < \frac{1}{4L}$$

对 8-N-1 帧（$$L=10$$）：$$\varepsilon < \frac{1}{40} = 2.5\%$$。也就是说，即便双方晶振各自偏 2%、方向相反，累计 4% 也仍在 5% 的容限内——**中点采样把异步传输从"不可能"变成"便宜可行"**。反之，若在边沿采样，容限会缩小到接近零。这解释了为什么所有串行协议要么显式带时钟线（SPI），要么过采样取中点（UART），二者必居其一。

**波特率生成**：UART 内部用 $$M=16$$ 倍过采样时钟驱动。发送端把系统时钟经分频器降到目标波特率：

$$R_{\text{baud}} = \frac{f_{\text{clk}}}{M \cdot D_{\text{div}}}, \qquad D_{\text{div}} = \left\lfloor \frac{f_{\text{clk}}}{M \cdot R_{\text{baud}}} + \frac{1}{2} \right\rfloor$$

以 $$f_{\text{clk}} = 250\ \text{MHz}$$、$$R_{\text{baud}} = 115200$$ 为例：$$D_{\text{div}} = \lfloor 135.63 + 0.5 \rfloor = 136$$，实际波特率 $$250\times10^6 / (16 \times 136) \approx 114{,}889$$，偏差 0.27%，远小于上面推导的 2.5% 容限。分频器取整产生的残余误差必须落在容限内——这是驱动初始化时唯一要"算对"的数。

**有效负载吞吐**：一帧共 $$1 + D + P + S$$ 位（起始 + 数据 + 校验 + 停止），其中只有 $$D$$ 位是有效数据：

$$R_{\text{payload}} = R_{\text{baud}} \cdot \frac{D}{1 + D + P + S}$$

8-N-1 时系数为 $$8/10 = 0.8$$：$$115200 \times 0.8 = 92160$$ 数据位/秒 $$= 11520\ \text{B/s}$$。帧格式里"浪费"的 20% 就是异步协议为自定时付出的开销——没有时钟线，就得靠起始位 + 停止位把每帧"包起来"。

**流控（flow control）**：发送端可能快过接收端（尤其接收端还在忙别的）。两种手段：**硬件流控**用 RTS/CTS 两根握手线（RTS = Request To Send，CTS = Clear To Send），接收端缓冲将满时拉低 CTS，发送端必须停发；**软件流控**用 XON/XOFF 字符混在数据流里。流控的本质是"在数据路径之外，开一条反向的节流通道"。

### 2.4 SPI：时钟极性 (CPOL) 与相位 (CPHA)

**SPI（Serial Peripheral Interface）** 是 Motorola 命名并推广的四线同步串行总线：

- **SCLK**：串行位率时钟（Serial bit-rate Clock），由主机产生；
- **MOSI**：主机输出/从机输入（Master Output, Slave Input）；
- **MISO**：主机输入/从机输出（Master Input, Slave Output）；
- **SS**：片选（Slave Select），低有效，每个从机一根。

**双移位寄存器全双工**：主机与从机各有一个移位寄存器（shift register），首尾相接成环——主机的 MOSI 接从机寄存器输入，从机的 MISO 接主机寄存器输入。每来一个时钟沿，两边的寄存器各移入对方发来的 bit、移出自己要发的 bit。8 个时钟后，两个寄存器内容互换完毕。这就是 SPI **天然全双工**的原因：传输一个字节时，主机的字节送到了从机，从机的字节也同时回到了主机。

```
         MOSI ──────────────────▶  从机移位寄存器
主机移位寄存器 ──┐                       ▲
   ▲          └────────────────────── MISO
   └──── SCLK（主机时钟）────▶
```

**为什么需要 CPOL 和 CPHA？** 同步串行里，数据在时钟边沿附近变化，采样也必须发生在时钟边沿附近。"数据何时切换、何时采样"必须主从双方一致，否则采样时刻落在数据翻转点上就会采错。SPI 用两个位约定时序：

- **CPOL（Clock Polarity，时钟极性）**：空闲电平。CPOL=0 时时钟空闲为低、活动为高；CPOL=1 时相反。从机在片选无效期间按空闲电平判断"有没有时钟"，极性不符会在片选释放时看到"虚假边沿"而误移位。
- **CPHA（Clock Phase，时钟相位）**：在**第几个边沿采样**。CPHA=0 在第一个边沿（leading edge）采样；CPHA=1 在第二个边沿（trailing edge）采样。数据在**另一个边沿**切换，从而保证采样边沿到来时数据已经稳定。

四种模式（CPOL, CPHA）组合：

| 模式 | CPOL | CPHA | 空闲电平 | 数据切换沿 | 采样沿 |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 低 | 下降沿 | 上升沿（第一个边沿） |
| 1 | 0 | 1 | 低 | 上升沿 | 下降沿（第二个边沿） |
| 2 | 1 | 0 | 高 | 上升沿 | 下降沿（第一个边沿） |
| 3 | 1 | 1 | 高 | 下降沿 | 上升沿（第二个边沿） |

**采样窗口的直觉**：每一位在线上有一个"数据窗口"（半个周期内电平有效、其余时间可能正在翻转），协议的全部工作就是让**采样点落在数据窗口内部、且留出半个周期的裕量**。以模式 0 为例：数据在下降沿切换，新的 bit 在整个低半周期内保持稳定，上升沿（采样沿）到来时数据已建立了整整半个周期——建立时间（setup time）= T/2。模式 1 则把切换与采样的角色互换，效果对称。**驱动选哪种模式完全取决于从机规格**：MAX7219 数据手册要求"在时钟上升沿锁存数据、空闲时钟为低"，即模式 0（作业 5 明确要求按手册第 5 页时序表设定 CPOL/CPHA）。

**SPI 时钟分频**（BCM2835 SPI0，据手册补全）：主机时钟由 APB 时钟（$$f_{\text{APB}} = 250\ \text{MHz}$$）经整数分频得到：

$$f_{\text{SCLK}} = \frac{f_{\text{APB}}}{\text{CDIV}} \quad (\text{CDIV} \ge 2), \qquad \text{CDIV} = 0 \Rightarrow f_{\text{SCLK}} = 32768\ \text{Hz}$$

作业 5 用 $$\text{CDIV} = 250$$ 得到 1 MHz。为什么不能一味调高？三个瓶颈：**从机规格上限**、**线路带宽**（杜邦线/松散接触会反射、振铃，时钟过快采到毛刺）、**驱动节拍**。SPI 的哲学是"时钟多快，主机说了算"，但主机必须为**最慢的一环**让步。

### 2.5 MMC/SD：块协议、块寻址与 CRC

**MMC（MultiMedia Card）/ SD（Secure Digital）** 是低成本的持久存储方案——本质是带控制器的固态闪存（flash memory）卡。它自成一个总线系统：1 个主机（bus master）+ N 张卡（从机），命令与数据都是**串行同步**传输。卡内部有一整套寄存器：OCR（操作条件）、CID（卡标识，128 位）、RCA（相对卡地址，16 位）、DSR、CSD（卡特定数据）、SCR、SSR、CSR，以及一块由卡内控制器管理的闪存核心（memory core）。

**为什么按"块"（block，512 字节）读写？** 四个相互支撑的理由：

1. **闪存物理特性**：NAND 闪存以页（page）为读写单位、以块（block）为擦除单位，底层就不支持任意字节粒度的高效写；
2. **文件系统惯例**：512 字节正是传统硬盘扇区（sector）尺寸，文件系统可以直接映射；
3. **开销摊薄**：每次传输要付"命令 + 响应 + 数据令牌 + CRC"的协议开销，块越大每字节分摊越少；
4. **按块校验**：每块带独立的 CRC/ECC，错误定位到块粒度。

**块寻址把 32 位地址扩展到 2 TiB**：命令的参数是 32 位**块地址**，每块 512 字节（$$2^9$$）：

$$C_{\max} = 2^{32} \times 2^9\ \text{B} = 2^{41}\ \text{B} = 2\ \text{TiB}$$

若用 32 位**字节寻址**，上限只有 4 GiB——这就是 SDHC 及更大容量卡必须改用块寻址的根本原因。代价是：想改块里的一个字节，必须"读整块 → 改 → 写整块"（read-modify-write）。

**命令格式与 CRC**（据 SD Physical Layer Spec 补全）：命令是 48 位帧：

| 位 | 字段 | 说明 |
|---|---|---|
| 47 | 起始位 | 固定 0 |
| 46 | 传输位 | 1 = 主机到卡 |
| 45..40 | 命令索引 | 6 位（如 CMD17 = 读单块） |
| 39..8 | 参数 | 32 位（块地址等） |
| 7..1 | CRC7 | 覆盖位 47..8 |
| 0 | 结束位 | 固定 1 |

卡以响应（response）回复：同样 48 位，只是方向相反、携带卡状态。**为什么命令要带 CRC？** SPI 没有应答（ACK）机制——主机把命令发出去后，唯一的反馈就是卡的响应。若命令在线上被噪声破坏（比如块地址翻转了一位），卡可能把数据写到错误的块上——这是数据破坏级别的灾难，而不仅仅是丢包。CRC 是主机用来确认"卡收到的命令就是我要发的命令"的唯一手段。命令用的 **CRC7** 生成多项式为：

$$g_{\text{CRC7}}(x) = x^7 + x^3 + 1$$

7 位 CRC 能检测帧内所有单 bit 错误与长度 ≤ 7 的突发错误——对 48 位短帧足够。数据块则是 512 字节，需要更强的 **CRC16**（CCITT 多项式 $$x^{16} + x^{12} + x^5 + 1$$）来捕捉更长的突发错误。**注意**：CRC 只能"检测"不能"修复"；闪存内部的 ECC（纠错码）负责修复比特翻转，而总线上的 CRC 负责检测传输错误。检测到 CRC 错误时，主机策略通常是"重试"，多次失败则把卡标记为坏卡。

**两种总线模式与吞吐率**：SD 卡可用两种接口访问——**SD 模式**（原生，1 根 CMD 线 + 4 根数据线 DAT0–DAT3）和 **SPI 模式**（借用 SPI 的四根线，只有 1 根数据线）。数据吞吐率：

$$R_{\text{data}} = f_{\text{CLK}} \cdot \frac{W}{8}, \qquad W = \begin{cases} 1 & \text{SPI 模式} \\ 4 & \text{SD 4 位模式} \end{cases}$$

时钟 25 MHz 时：SPI 模式 3.125 MB/s，SD 4 位模式 12.5 MB/s。**SD 模式贵在速度（4 线并行，短距离同步总线无需担心偏移），SPI 模式贵在兼容**：SPI 是几乎所有微控制器都有的外设，哪怕没有专用 SD 主机控制器也能用 SPI 读写 SD 卡——作业 5 之后继续用 SPI 驱动 SD 卡正是这个思路。SPI 模式还省掉了卡寻址（CS 片选即选择，单卡挂线），代价是没有 RCA 机制、吞吐只剩 1/4。

SD 模式与 SPI 模式的引脚复用（据讲义引脚图补全）：

| 引脚 | SD 模式功能 | SPI 模式功能 |
|---|---|---|
| DAT2 | 数据位 2 | 未用 |
| DAT3 | 数据位 3 | CS（片选） |
| CMD | 命令/响应 | DI（MOSI） |
| VDD | 电源 | 电源 |
| CLK | 时钟 | CLK |
| GND | 地 | GND |
| DAT0 | 数据位 0 | DO（MISO） |
| DAT1 | 数据位 1 | 未用 |

### 2.6 轮询 vs 中断：一个量化取舍模型 (Polling vs Interrupts)

驱动设备有两种基本交互：**轮询（polling）**——忙等/定时检查设备状态位；**中断（interrupt）**——设备就绪时通过异常机制唤醒内核。二者不是教条，可以量化比较。

设设备事件到达率为 $$\lambda$$（单位时间事件数），一次轮询检查的成本为 $$c_p$$（读状态寄存器 + 分支，约几个到几十个周期），一次中断投递的成本为 $$c_i$$（中断进入/退出、保存/恢复现场、分发，通常数百到上千周期，$$\gg c_p$$）。若轮询频率为 $$f_p$$，则单位时间开销：

$$C_{\text{poll}} = f_p \cdot c_p \qquad(\text{持续轮询}), \qquad C_{\text{irq}} = \lambda \cdot c_i$$

若要求最坏情况响应延迟不超过 $$L_{\max}$$，则轮询频率必须满足 $$f_p \ge 1/L_{\max}$$。把 $$f_p$$ 取到最小可行值，轮询更优的条件是：

$$\lambda > \frac{c_p}{c_i} \cdot \frac{1}{L_{\max}}$$

直觉：**事件密集（$$\lambda$$ 大）时，轮询每事件的成本 $$c_p$$ 远小于中断的 $$c_i$$，且省去上下文切换延迟，轮询更划算；事件稀疏（$$\lambda \to 0$$）时，轮询哪怕空闲也在烧 $$f_p \cdot c_p$$ 的 CPU，而中断空闲成本为零**。更精确地说：轮询的固定开销（$$f_p c_p$$）不随事件率下降，中断的开销则随事件率正比下降——因此事件越稀疏，中断的优势越大。

实践中的调和者是 **FIFO + 触发阈值（trigger level）**：硬件 FIFO 先攒数据，达到阈值（如 16 深 FIFO 攒到 8 字节）才产生一次中断。这样中断率从 $$\lambda$$ 降到 $$\lambda / \text{阈值}$$，等于用硬件缓冲换取"批量搬运"，把 $$c_i$$ 摊薄到多个字节上——UART 驱动正是这么做的（见 3.6 节）。

---

## 三、算法与实现 (Algorithms & Implementation)

### 3.1 读写字寄存器的基本原语

驱动代码永远只通过一套**位操作原语**访问寄存器。BCM2835 的 Platform 模块把"内存映射寄存器 + 位集合"封装成五个操作：

| 原语 | 语义 | 用途 |
|---|---|---|
| `WriteWord(r, w)` | $$[r] \leftarrow w$$ | 整体写一个 32 位字 |
| `ReadWord(r)` | 返回 $$[r]$$ | 整体读一个 32 位字 |
| `WriteBits(r, s)` | $$[r] \leftarrow s$$ | 把位集合写成寄存器（如功能选择） |
| `ReadBits(r)` | 返回位集合 | 读状态寄存器的若干位 |
| `SetBits(r, s)` | $$[r] \leftarrow [r] \cup s$$ | 置位，其余位不变 |
| `ClearBits(r, s)` | $$[r] \leftarrow [r] \cap \neg s$$ | 清位，其余位不变 |
| `ClearAndSetBits(r, m, s)` | $$[r] \leftarrow ([r] \cap \neg m) \cup s$$ | 用掩码 $$m$$ 替换为 $$s$$，其余位不变 |

其中 `ClearAndSetBits` 是最常用的"读改写"安全形式：给定掩码 $$m$$（要替换哪些位）与新值 $$s$$（这些位的新值），一次完成"清掩码位 + 置新值"。设备寄存器的位往往独立控制不同功能，**逐位修改而不动其他位**是驱动正确性的基本要求。

**写驱动的两条铁律**：

1. **所有寄存器访问必须 `volatile`**：告诉编译器和 CPU"这次访问有副作用，不能缓存、不能合并、不能重排"；
2. **按设备要求的状态机顺序访问**：寄存器操作有严格的先后约束（如 SPI 的 TA 必须在写 FIFO 之前置位），任何一步错了，时序就对不上。

### 3.2 GPIO：引脚配置、置位/清零与上下拉

**GPIO（General Purpose Input/Output，通用输入输出）**是 SoC 引脚的软件接口。每个引脚先要**配置功能**（GPFSEL 寄存器），再决定作输入还是输出，然后才能读写。BCM2835 的关键寄存器（据手册补全）：

| 寄存器 | 功能 |
|---|---|
| `GPFSEL0/1/...` | 功能选择：每 10 个引脚一组，每引脚 3 位，选 输入(0) / 输出(1) / 复用功能 0–5 |
| `GPSET0/1` | 置位：写 1 置高对应引脚（**只写，不读不改其他位**） |
| `GPCLR0/1` | 清零：写 1 拉低对应引脚 |
| `GPLEV0/1` | 电平读取：读引脚当前电平 |
| `GPPUD` + `GPPUDCLK0/1` | 上拉/下拉配置的两相握手 |

**为什么要有独立的 SET 和 CLR 寄存器，而不是一个可读写的输出寄存器？** 关键在**原子性**。若输出是一个可读写的寄存器 $$O$$，要把引脚 b 置高必须做"读-改-写"（read-modify-write）：`O := O OR (1<<b)`。这个序列不是原子的——如果中断处理程序与主程序同时操作不同引脚，二者各读旧值、各自写回，其中一个的修改会**丢失**（lost update）。而 `GPSET0`/`GPCLR0` 是**只写**寄存器：写 `GPSET0 = (1<<b)`，硬件在总线事务内把引脚 b 置高，**无需读、不影响其他位、天然原子**。置位/清零的语义是"写 1 才动作"，把"修改某个位"从"读改写三拍"压缩成"一拍"。这是嵌入式系统里极常见的硬件技巧：**用只写副寄存器实现无锁的单比特更新**。

**上拉/下拉的两相握手**（为什么这么别扭？）：上下拉电阻的配置是全局共享的（BCM2835 只有 3 种设置：无/上拉/下拉），而 GPPUDCLK 寄存器选择"哪些引脚接收这个设置"。所以流程必须分两步：

1. 写 `GPPUD` 选择方向（无/上拉/下拉）；
2. 等待约 150 个时钟周期让配置生效；
3. 写 `GPPUDCLK0` 置位目标引脚；
4. 等待 150 个时钟周期；
5. 清 `GPPUD`（写 0）；
6. 清 `GPPUDCLK0`。

"先设全局方向，再逐个引脚打卡"的设计节省了每个引脚一个寄存器的硬件，代价是驱动要按协议等待。这个"共享配置 + 引脚时钟选择"的模式在 SoC 里很常见。

### 3.3 bit-banging：用 GPIO 手工造时钟

**位操作模拟（bit-banging，逐字译"位锤"，术语表定名"位操作模拟"）**：完全不使用 SPI 控制器，而是用普通 GPIO 引脚、由软件一条指令一条指令地产生 SPI 时序。算法极简单（详见 4.3 节代码）：对每个 bit——置/清 MOSI → 延时半周期 → 时钟拉高 → 延时半周期 → 时钟拉低。

**为什么 bit-banging 慢？** 三点：

1. **每 bit 要执行多条指令**：置数据位、两次延时、两次翻转时钟，仅指令开销就有几十个周期；
2. **延时粒度受定时器限制**：`Kernel.MicroWait(HalfClock)` 的最小精度通常在几百纳秒到几微秒量级，决定了时钟上限。半周期 0.5 µs → 时钟 1 MHz；半周期 1 µs → 500 kHz；
3. **CPU 被完全占用**：驱动一边算一边造时序，无法同时做别的事。

因此 bit-banging 实用上限约在 1 MHz 附近，且**时序抖动大**（每次翻转间隔因分支/缓存而不均匀）。

**为什么还要学它？** 三点价值：一是**可移植**——任何有 GPIO 的芯片都能 bit-banging，不依赖具体 SPI 外设；二是**调试利器**——协议的所有细节都在你眼前，逻辑分析仪都不用看就能定位；三是**理解硬件控制器**——控制器无非把这段循环硬件化（每 bit 一个时钟周期、FIFO 代替指令流）。**硬件控制器 SPI** 则把这个循环交给专用外设：软件只负责"往 FIFO 里倒数据、等状态位"，移位、时序、全双工回读都由硬件完成，速度可达 10 Mbps 以上，且 CPU 每 bit 成本趋近于零。**bit-banging 与硬件控制器是同一个协议的两端实现，区别只在于"循环在 CPU 里跑"还是"循环在硬件里跑"。**

### 3.4 硬件 SPI 控制器的传输状态机

BCM2835 的 SPI0 用三个寄存器暴露：`SPI_CS`（控制/状态）、`SPI_FIFO`（16 深收发共用 FIFO）、`SPI_CLK`（分频）。一次单字节全双工传输是一个**六步状态机**（作业 5 明确列出，讲义 171 页有对应代码）：

```
置 TA ──▶ 轮询 TXD ──▶ 写 FIFO ──▶ 读 FIFO ──▶ 轮询 DONE ──▶ 清 TA
(片选拉低)  (等TX有空间) (启动移位)   (全双工回读)  (等传输结束)  (片选拉高)
```

每一步的"为什么"：

1. **置 TA**：TA（Transfer Active）为 1 时控制器拉低片选、开始产生 SCLK。片选必须由 TA 管理——这就是"从机何时被选中"的硬件实现；
2. **轮询 TXD**：TXD 置位表示 TX FIFO 还有空间可写。写满了会怎样？控制器**暂停时钟**等软件腾位——时钟不等人，但 FIFO 满了时钟就等；
3. **写 FIFO**：写数据到 TX FIFO 即触发移位。注意一个字节会**立即**从 MOSI 发出；
4. **读 FIFO**：这是**全双工的必然**——同一时刻从 MISO 收回的字节也进了 RX FIFO，不读走 RX 就会溢出、拖垮传输。对纯写操作（如 MAX7219），这个字节是"垃圾"，但仍必须读掉；
5. **轮询 DONE**：DONE 置位表示最后一次移位完成、总线回到空闲；
6. **清 TA**：片选拉高，一次事务结束。

**为什么 FIFO 是"16 深"而不是 1 字节？** 1 字节 FIFO 意味着每传一个字节，CPU 都要精确地在"时钟暂停"前赶到——硬件必须为慢 CPU 等待，浪费带宽。16 深 FIFO 让 CPU 可以**成批倒数据**：连续传输时，CPU 一口气填满 FIFO，硬件自顾自移位，CPU 有空闲干别的。**FIFO 是"CPU 与线速解耦"的最小手段**——这是后续 DMA 思想的雏形。

### 3.5 MMC/SD 卡初始化状态机与块读写时序

**卡识别（Card Identification）状态机**（据讲义 181 页状态图与 SD 规范补全，下为 SD 模式）：上电后，卡从 `idle` 状态出发，主机依次发送一串命令，把卡从一个状态推进到下一个状态：

```
上电/复位 → idle ──CMD0──▶ idle ──CMD8──▶ (协商接口, 区分 SDv1/v2)
  ──ACMD41──▶ (OCR busy 轮询, 电压窗口就绪) ──CMD2──▶ (卡回 CID)
  ──CMD3──▶ standby (卡回 RCA, 获得相对卡地址)
  ──CMD7(RCA)──▶ transfer (选中, 可传数据)
  ──CMD17/18/24/25──▶ 数据读写
```

- **CMD0 (GO_IDLE_STATE)**：把卡复位进 idle。SPI 模式下先拉低 CS，再发至少 74 个时钟"唤醒"，然后发 CMD0；
- **CMD8 (SEND_IF_COND)**：协商接口电压与接口类型，用返回值区分 SDv1 与 SDv2；
- **ACMD41 (SD_SEND_OP_COND)**：协商电压窗口；卡的 OCR 的 busy 位在初始化完成前一直为 0，主机**轮询 busy 位直到置 1**；
- **CMD2 (ALL_SEND_CID)**：卡返回 128 位 CID（制造商标识、序列号等），主机据此登记每张卡；
- **CMD3 (SEND_RELATIVE_ADDR)**：卡生成并返回 16 位 RCA——SD 模式下多卡同总线就靠 RCA 寻址；卡进入 `standby`；
- **CMD7 (SELECT_CARD)**：用 RCA 选中一张卡，进入 `transfer` 态，之后才能传数据。

**块读写时序（SPI 模式）**（据讲义 180 页时序图补全）：

- **读单块（CMD17）**：主机发 CMD17（参数 = 块地址）→ 卡回 **R1 响应** → 卡发 **数据令牌 0xFE** + 512 字节数据 + 2 字节 **CRC16**。读多块（CMD18）则在每块间重复"令牌 + 数据 + CRC"，用 **CMD12（STOP_TRANSMISSION）** 中止。
- **写单块（CMD24）**：主机发 CMD24 → 卡回 R1 → 主机发 **0xFE + 512 字节 + CRC16** → 卡回 **数据响应令牌**（0x05 = 接受等）→ 卡把 **DO 拉低表示 busy**，直到闪存编程完成才释放。写多块（CMD25）在每块间重复该序列，同样以 CMD12 结束。

**为什么写有"busy"而读没有？** 读是纯数据流，卡准备好就连续吐；写要把数据**真正写进闪存**，闪存编程是毫秒级操作，卡必须通知主机"我在忙"。busy 信号（DO 持续为低）就是硬件层面的"写完成门闩"。这再次说明：**协议里的每个握手信号都对应一个物理现实**——闪存擦写慢，就得有等待机制。

### 3.6 UART 驱动：两级缓冲与中断触发

UART 驱动的经典结构是**两级缓冲**（讲义 185 页）：

```
应用层 ──in/out──▶ 驱动层(发送缓冲/接收缓冲) ◀─▶ 硬件 FIFO ◀─▶ 发送/接收线路
                              ▲                           ▲
                              └────── 中断(触发阈值) ──────┘
```

- **应用层 ↔ 驱动缓冲**：应用把字节交给驱动缓冲（通常是一个环形缓冲 ring buffer），应用从不直接碰硬件；
- **驱动缓冲 ↔ 硬件 FIFO**：中断处理程序在硬件 FIFO 达到触发阈值时被唤醒，一次性**搬空/填满** FIFO；
- **硬件 FIFO ↔ 线路**：UART 硬件逐位收发。

**为什么硬件 FIFO + 触发阈值？** 见 2.6 节：把"每字节一次中断"变成"每阈值字节一次中断"，中断率除以缓冲深度。16 深 FIFO、阈值 8 → 中断率降为 1/8。

**接收超时（receive timeout）中断**：接收端有个天然难题——它不知道字节流何时结束。若串口"一滴一滴"地来字节（每来一个不满阈值），触发阈值永远达不到，缓冲就会无限期挂着。于是 UART 额外提供**超时中断**：线路空闲超过规定时长（一般等于 4 个字符间隔）且 FIFO 非空时触发，驱动据此把**残余字节**搬走。超时中断解决的是"不知道流何时结束"的信息缺失问题。

中断处理程序的标准形态（详见 4.6 代码）：

1. 读**掩码中断状态**（Masked Interrupt Status，MIS）——只读"已使能且已发生"的中断；
2. 若接收中断或接收超时挂起 → 把 RX FIFO 搬空进接收缓冲（顺带统计溢出）；
3. 若发送中断挂起 → 从发送缓冲给 TX FIFO 补货，补完即停；
4. 重新使能中断（很多外设的共享中断入口要求处理完显式重开）。

**发送方向的"启动问题"**：中断驱动发送有个鸡生蛋的问题——TX 中断只在 FIFO 空了才产生，但第一次发送时 FIFO 已经空、中断可能不会再来（若中断是"FIFO 空"边沿触发）。所以发送路径的第一步常常是**主动写第一个字节**，或者显式使能 TX 中断"诱惑"硬件报一次。这是写中断驱动外设最容易踩的坑之一。

---

## 四、代码实现 (Code)

### 4.1 寄存器访问原语：Oberon 版 Platform 与 C 版对照

Oberon 用**位集合（SET）**表达寄存器位，代码高度可读；C 用 `volatile` 指针 + 位运算。两者是同一个内存映射模型的两种面孔。

```oberon
(* ================================================================
   Platform —— 对 BCM2835 内存映射寄存器的底层访问原语。
   寄存器以 32 位物理地址编址; 访问一律经内存读写指令。
   （基址/寄存器偏移/位定义据 BCM2835 ARM Peripherals 手册补全）
   ================================================================ *)
MODULE Platform;

CONST
  PERI_BASE* = 20000000H;              (* 外设基址 (RPi 1 / BCM2835) *)
  GPIO_BASE* = PERI_BASE + 200000H;    (* GPIO 寄存器基址 *)
  UART_BASE* = PERI_BASE + 201000H;    (* PL011 UART 基址 *)
  SPI0_BASE* = PERI_BASE + 204000H;    (* SPI0 控制器基址 *)

  (* ---- GPIO 寄存器偏移 (相对 GPIO_BASE) ---- *)
  GPFSEL0*    = GPIO_BASE + 00H;       (* 功能选择 0: 引脚 0..9 *)
  GPFSEL1*    = GPIO_BASE + 04H;       (* 功能选择 1: 引脚 10..19 *)
  GPSET0*     = GPIO_BASE + 1CH;       (* 置位 0: 写 1 置高引脚 0..31 *)
  GPCLR0*     = GPIO_BASE + 28H;       (* 清零 0: 写 1 拉低引脚 0..31 *)
  GPLEV0*     = GPIO_BASE + 34H;       (* 电平读取 0 *)
  GPPUD*      = GPIO_BASE + 94H;       (* 上拉/下拉方向 (0无/1上/2下) *)
  GPPUDCLK0*  = GPIO_BASE + 98H;       (* 上拉/下拉引脚时钟 0 *)

  (* ---- SPI0 寄存器偏移 (相对 SPI0_BASE) ---- *)
  SPI_CS*     = SPI0_BASE + 00H;       (* 控制/状态 *)
  SPI_FIFO*   = SPI0_BASE + 04H;       (* 收发数据 FIFO (16 深) *)
  SPI_CLK*    = SPI0_BASE + 08H;       (* 时钟分频 CDIV (位 0..11) *)

  (* ---- SPI_CS 关键位 ---- *)
  CS0*        = 0;                     (* 片选选择 0/1 *)
  CPHA*       = 2;                     (* 时钟相位 *)
  CPOL*       = 3;                     (* 时钟极性 *)
  CLEAR*      = 4;                     (* 清 FIFO: 位4与位5同时写1 *)
  TA*         = 7;                     (* Transfer Active: 置位即开始传输 *)
  REN*        = 12;                    (* Read Enable: 置位则 MOSI 变输入(半双工读), 复位默认置位! *)
  TXD*        = 18;                    (* TX FIFO 有空间可写 = 1 *)
  RXD*        = 19;                    (* RX FIFO 有数据可读 = 1 *)
  DONE*       = 20;                    (* 传输完成 = 1 *)

  (* ---- PL011 UART 寄存器偏移 (相对 UART_BASE) ---- *)
  UART_DR*    = UART_BASE + 00H;       (* 数据寄存器: 读=收, 写=发 *)
  UART_FR*    = UART_BASE + 18H;       (* 标志寄存器 *)
  UART_IBRD*  = UART_BASE + 24H;       (* 波特率整数分频 *)
  UART_FBRD*  = UART_BASE + 28H;       (* 波特率小数分频 *)
  UART_LCRH*  = UART_BASE + 2CH;       (* 线控: 字长/校验/停止位/FIFO使能 *)
  UART_CR*    = UART_BASE + 30H;       (* 控制: UART/发送/接收使能 *)
  UART_IFLS*  = UART_BASE + 34H;       (* 中断 FIFO 触发阈值 *)
  UART_IMSC*  = UART_BASE + 38H;       (* 中断掩码设置 *)
  UART_MIS*   = UART_BASE + 40H;       (* 掩码中断状态 (只读) *)
  UART_ICR*   = UART_BASE + 44H;       (* 中断清除 (写 1 清) *)

  (* ---- UART_FR 关键位 ---- *)
  RXD_FR*     = 4;                     (* RX FIFO 空 (数据位可用 = 非空) *)
  TXD_FR*     = 5;                     (* TX FIFO 满 (空间可用 = 未满) *)
  (* ---- UART_MIS 关键位 ---- *)
  TXMIS*      = 1;                     (* 发送中断 (TX FIFO 低于阈值) *)
  RXMIS*      = 4;                     (* 接收中断 (RX FIFO 达到阈值) *)
  RTIM*       = 6;                     (* 接收超时中断 (线路空闲且 FIFO 非空) *)

(* 读改写原语: s/m 是位集合, 例如 {CPOL, CPHA} 表示位 2 与位 3 *)
PROCEDURE WriteWord*(addr: LONGINT; w: LONGINT);      (* [addr] := w *)
PROCEDURE ReadWord*(addr: LONGINT): LONGINT;           (* 返回 [addr] *)
PROCEDURE WriteBits*(addr: LONGINT; s: SET);           (* [addr] := s *)
PROCEDURE ReadBits*(addr: LONGINT): SET;               (* 返回 [addr] 作位集合 *)
PROCEDURE SetBits*(addr: LONGINT; s: SET);             (* [addr] := [addr] ∪ s *)
PROCEDURE ClearBits*(addr: LONGINT; s: SET);           (* [addr] := [addr] ∩ ¬s *)
PROCEDURE ClearAndSetBits*(addr: LONGINT; m, s: SET);  (* [addr] := ([addr] ∩ ¬m) ∪ s *)

END Platform.
```

C 版的核心差异在于 `volatile` 与内联函数：

```c
/* 内存映射寄存器访问的 C 视角 (BCM2835) */
#define PERI_BASE  0x20000000u          /* RPi 1 外设基址 */
#define GPIO_BASE  (PERI_BASE + 0x200000u)
#define SPI0_BASE  (PERI_BASE + 0x204000u)

/* volatile 至关重要: 告诉编译器"这次访问有副作用", 
   不可缓存、不可合并、不可删除、不可重排。 */
static volatile uint32_t *gpio = (volatile uint32_t *)GPIO_BASE;
static volatile uint32_t *spi  = (volatile uint32_t *)SPI0_BASE;

/* 寄存器偏移以"字"为单位 (地址偏移除 4) */
#define GPFSEL0     (0x00u >> 2)
#define GPSET0      (0x1Cu >> 2)
#define GPCLR0      (0x28u >> 2)
#define GPLEV0      (0x34u >> 2)
#define SPI_CS      (0x00u >> 2)
#define SPI_FIFO    (0x04u >> 2)

/* 置位/清零是"只写"寄存器: 写 1 才动作, 原子, 不影响其他位 */
static inline void gpio_set(int pin)   { gpio[GPSET0] = (1u << pin); }
static inline void gpio_clr(int pin)   { gpio[GPCLR0] = (1u << pin); }
static inline uint32_t gpio_read(int pin) {
    return (gpio[GPLEV0] >> pin) & 1u;
}
```

### 4.2 GPIO 配置：功能选择与上下拉 (Oberon)

```oberon
(* ---------------------------------------------------------------
   通用辅助: 把引脚 pin 设置为功能 func (0=输入, 1=输出, 2..=复用)。
   GPFSEL 每 10 引脚一个寄存器, 每引脚 3 位:
     GPFSEL0 管理引脚 0..9,  GPFSEL1 管理引脚 10..19, 依此类推。
   --------------------------------------------------------------- *)
PROCEDURE SetPinFunction(pin, func: INTEGER);
  VAR r: LONGINT; shift: INTEGER;
BEGIN
  r     := Platform.GPFSEL0 + (pin DIV 10) * 4;   (* 定位寄存器 *)
  shift := (pin MOD 10) * 3;                       (* 该引脚 3 位的位置 *)
  (* 先清这 3 位, 再写入功能码, 其余位保持不变 *)
  Platform.ClearAndSetBits(r,
      {shift, shift + 1, shift + 2},               (* 掩码 m: 本引脚那 3 位 *)
      {shift + func MOD 8})                        (* 新值 s: 功能码放入 *)
END SetPinFunction;

(* ---------------------------------------------------------------
   GPIO 引脚初始化示例: pin 21 作输出, pin 20 作输入 (带下拉)。
   --------------------------------------------------------------- *)
PROCEDURE GpioInit*;
  VAR tmp: LONGINT;
BEGIN
  SetPinFunction(21, 1);       (* 输出模式: 点亮 LED *)
  SetPinFunction(20, 0);       (* 输入模式: 读按键 *)

  (* 下拉配置的两相握手 (据 BCM2835 手册):
     1. 选方向: GPPUD = 2 (下拉)  2. 等 150 周期
     3. 打卡:   GPPUDCLK0 置位引脚 20  4. 等 150 周期
     5. 清方向  6. 清打卡 *)
  Platform.WriteBits(Platform.GPPUD, {1});          (* 方向 = 下拉 (位1置位) *)
  Kernel.MicroWait(150);                            (* 等待配置生效 *)
  Platform.WriteBits(Platform.GPPUDCLK0, {20});     (* 把配置"打"到引脚20 *)
  Kernel.MicroWait(150);
  Platform.WriteBits(Platform.GPPUD, {});           (* 恢复默认: 无方向 *)
  Platform.WriteBits(Platform.GPPUDCLK0, {});       (* 释放引脚时钟 *)

  Platform.WriteBits(Platform.GPSET0, {21});        (* 拉高 LED *)
  IF 20 IN Platform.ReadBits(Platform.GPLEV0) THEN  (* 读按键电平 *)
    (* 按键按下: 引脚 20 读到 1 *)
  END
END GpioInit;
```

### 4.3 bit-banging SPI：逐位手工造时序 (Oberon，讲义 169 页原码)

```oberon
(* ---------------------------------------------------------------
   位操作模拟 SPI 主机 (模式 0: CPOL=0, CPHA=0)。
   完全用 GPIO 引脚产生 SCLK/MOSI/SS 时序, 不碰 SPI 控制器。
   引脚定义 (示例): MOSI=10, CLOCK=11, SS=8 (BCM2835 空闲引脚)。
   --------------------------------------------------------------- *)
CONST
  MOSI   = 10;        (* 主机输出, 从机输入 *)
  CLOCK  = 11;        (* 串行时钟, 主机产生 *)
  SS     = 8;         (* 片选, 低有效 *)
  HalfClock = 500;    (* 半周期 500 ns -> 时钟 1 MHz (上限由延时精度决定) *)

(* 逐位发送一个字节, MSB 在前 *)
PROCEDURE SendByte(data: INTEGER);
  VAR i: INTEGER;
BEGIN
  FOR i := 7 TO 0 BY -1 DO                 (* 最高位 7 到最低位 0 *)
    IF ODD(ASH(data, -i)) THEN             (* ASH 右移 i 位, ODD 取最低位 = 第 i 位 *)
      Platform.WriteBits(Platform.GPSET0, {MOSI})   (* 该位为 1: 置高 MOSI *)
    ELSE
      Platform.WriteBits(Platform.GPCLR0, {MOSI})   (* 该位为 0: 拉低 MOSI *)
    END;
    Kernel.MicroWait(HalfClock);           (* 半周期: 建立时间, 让数据稳定 *)
    Platform.WriteBits(Platform.GPSET0, {CLOCK});   (* 时钟上升沿: 从机采样 *)
    Kernel.MicroWait(HalfClock);           (* 半周期: 保持时间 *)
    Platform.WriteBits(Platform.GPCLR0, {CLOCK})    (* 时钟下降沿: 主机切换下一 bit *)
  END
END SendByte;
```

**逐行解读**：`ASH(data, -i)` 是算术右移 i 位，`ODD` 测试结果最低位——合起来就是"取出 data 的第 i 位"。数据位先放到 MOSI 上，等半周期（建立时间，保证从机采样沿到来时电平已稳定），然后时钟拉高（从机在上升沿采样），再等半周期，时钟拉低（主机准备下一位）。`MicroWait` 是最低时序约束的体现：**半周期必须大于从机的最小建立/保持时间与线路稳定时间**。

**为什么慢？** 每位要 2 次 GPIO 写 + 2 次延时调用，仅延时就是 1 µs/位，加上调用开销，8 位约 16 µs，即约 60 kbit/s；把 HalfClock 压到 200 ns 也到不了 2 MHz，且抖动严重。而硬件控制器每 bit 只要 1 个时钟周期（几十 ns）——**同样的协议，循环在 CPU 里与循环在硬件里，速度差两个数量级**。

### 4.4 硬件控制器 SPI：单字节传输 (讲义 171 页原码) 与批量 Write

```oberon
(* ---------------------------------------------------------------
   硬件控制器 SPI0 单字节全双工传输 (轮询方式, 讲义 171 页原码)。
   六步状态机: TA -> 轮询TXD -> 写FIFO -> 读FIFO -> 轮询DONE -> 清TA
   --------------------------------------------------------------- *)
PROCEDURE Transfer(data: INTEGER): INTEGER;
  VAR junk: INTEGER;
BEGIN
  (* 1. 置 Transfer Active: 片选拉低, 时钟开始 *)
  Platform.SetBits(Platform.SPI_CS, {Platform.TA});

  (* 2. 轮询 TXD: 等 TX FIFO 腾出空间 *)
  REPEAT UNTIL Platform.TXD IN Platform.ReadBits(Platform.SPI_CS);

  (* 3. 写 TX FIFO (启动本次移位); 全双工: 同时读走 RX 收到的字节。
        对纯写场景, 这个读回值是"垃圾", 但必须读掉以免 RX FIFO 溢出 *)
  Platform.WriteWord(Platform.SPI_FIFO, data);
  junk := Platform.ReadWord(Platform.SPI_FIFO);

  (* 4. 轮询 DONE: 等本次传输完成 *)
  REPEAT UNTIL Platform.DONE IN Platform.ReadBits(Platform.SPI_CS);

  (* 5. 清 Transfer Active: 片选拉高, 一次传输结束 *)
  Platform.ClearBits(Platform.SPI_CS, {Platform.TA});
  RETURN junk
END Transfer;
```

C 版完全同构，便于对照：

```c
/* C 版 SPI0 单字节全双工传输 (BCM2835) */
uint32_t spi0_transfer(uint32_t data) {
    volatile uint32_t *CS   = spi + SPI_CS;     /* 控制/状态 */
    volatile uint32_t *FIFO = spi + SPI_FIFO;   /* 收发 FIFO */

    *CS |= (1u << 7);                    /* TA = 1: 开始传输, 片选拉低 */
    while (!(*CS & (1u << 18))) ;        /* 轮询 TXD: 等 TX FIFO 有空间 */
    *FIFO = data;                        /* 写 TX FIFO -> 硬件开始移位 */
    uint32_t rx = *FIFO;                 /* 读走 RX FIFO (全双工回读) */
    while (!(*CS & (1u << 20))) ;        /* 轮询 DONE: 等传输完成 */
    *CS &= ~(1u << 7);                   /* TA = 0: 片选拉高 */
    return rx;
}
```

**批量写**（作业 5 的 `SPI.Write` 重构）：连续传多个字节时，FIFO 的 16 深度让 CPU 不必在字节间等待 DONE——只要 TX FIFO 有空间就继续喂，全双工读回照常丢进 `junk`：

```oberon
(* 发送 buf[0..n-1], 全双工轮询方式 *)
PROCEDURE Write*(buf: ARRAY OF CHAR; n: INTEGER);
  VAR i, junk: INTEGER;
BEGIN
  Platform.SetBits(Platform.SPI_CS, {Platform.TA});     (* 片选拉低, 传输开始 *)
  FOR i := 0 TO n - 1 DO
    REPEAT UNTIL Platform.TXD IN Platform.ReadBits(Platform.SPI_CS);  (* 等可写 *)
    Platform.WriteWord(Platform.SPI_FIFO, ORD(buf[i]));  (* 喂一字节 *)
    junk := Platform.ReadWord(Platform.SPI_FIFO);        (* 全双工读回(丢弃) *)
  END;
  REPEAT UNTIL Platform.DONE IN Platform.ReadBits(Platform.SPI_CS);   (* 等末字节结束 *)
  Platform.ClearBits(Platform.SPI_CS, {Platform.TA});    (* 片选拉高 *)
END Write;
```

### 4.5 SPI 驱动初始化 + MAX7219 显示驱动 (作业 5)

```oberon
(* ================================================================
   SPI.Mod —— SPI0 控制器驱动 (作业 5 重构)。
   目标从机: MAX7219 (8 位 7 段 LED 驱动), 接口时序: 模式 0。
   时钟: APB = 250 MHz, CDIV = 250 -> SCLK = 1 MHz。
   ================================================================ *)
MODULE SPI;

  IMPORT Platform, Kernel;

  CONST
    CDIV = 250;         (* f_SCLK = 250 MHz / 250 = 1 MHz *)

  (* ---- (a) 配置 GPIO: 把引脚 7..11 设为 SPI0 的复用功能 0 ----
     BCM2835 上 SPI0 = 功能 0, 引脚分配:
       CE1=7, CE0=8, MISO=9, MOSI=10, SCLK=11。
     引脚 7..9 在 GPFSEL0, 引脚 10..11 在 GPFSEL1。 *)
  PROCEDURE SetGPIOs*;
  BEGIN
    (* 引脚 7,8,9: 在 GPFSEL0 的第 21..29 位 (每引脚 3 位) *)
    Platform.ClearAndSetBits(Platform.GPFSEL0,
        {21, 22, 23, 24, 25, 26, 27, 28, 29},   (* 掩码: 引脚7,8,9 的 9 位 *)
        {});                                     (* 全清 0 = 功能 0 *)
    (* 引脚 10,11: 在 GPFSEL1 的第 0..5 位 *)
    Platform.ClearAndSetBits(Platform.GPFSEL1,
        {0, 1, 2, 3, 4, 5},                     (* 掩码: 引脚10,11 的 6 位 *)
        {});                                     (* 全清 0 = 功能 0 *)
  END SetGPIOs;

  (* ---- (b) 初始化控制器 ----
     关键: 清 REN (位 12)。复位默认把 REN 置位, 使 MOSI 变成输入
     (半双工"读"模式), 不配对则主机一个字都发不出去。 *)
  PROCEDURE Init*;
  BEGIN
    (* 时钟分频: CDIV = 250 -> 1 MHz *)
    Platform.WriteWord(Platform.SPI_CLK, CDIV);

    (* 极性/相位按 MAX7219 手册第 5 页时序表: CPOL=0, CPHA=0 (模式 0)。
       同时清 REN、清 LEN(LoSSI 使能, 复位可能置位), 其余位保持。 *)
    Platform.ClearAndSetBits(Platform.SPI_CS,
        {Platform.CPOL, Platform.CPHA, Platform.REN, Platform.LEN}, {});

    (* 复位收发 FIFO: CLEAR 两位同时写 1 再清 0 *)
    Platform.SetBits(Platform.SPI_CS, {Platform.CLEAR, Platform.CLEAR + 1});
    Platform.ClearBits(Platform.SPI_CS, {Platform.CLEAR, Platform.CLEAR + 1});
  END Init;

END SPI.
```

```oberon
(* ================================================================
   MAX7219.Mod —— 8 位 7 段数码管驱动 (作业 5)。
   指令 = 16 位字: [位15..8 寄存器地址][位7..0 数据], MSB 先发。
   片选 CS 上升沿把刚移入的 16 位锁存并解释为命令。
   可级联: DOUT 接下一片 DIN, 逐片"透传", 共享一条 SPI 总线。
   ================================================================ *)
MODULE MAX7219;

  IMPORT SPI;

  CONST
    RegDig0      = 01H;   (* 数字寄存器 0..7: 显示数据 *)
    RegDecode    = 09H;   (* 解码模式: 0 = 不解码 (直接用段码) *)
    RegIntensity = 0AH;   (* 亮度 0..15 *)
    RegScanLimit = 0BH;   (* 扫描位数: 0..7 -> 1..8 位 *)
    RegShutdown  = 0CH;   (* 0 = 关显示, 1 = 正常 *)
    RegTest      = 0FH;   (* 0 = 正常, 1 = 测试(全段点亮) *)

    (* 0..F 的 7 段码 (bit0..6 = 段 a..g) *)
    Seg: ARRAY 16 OF INTEGER = {
      07EH, 030H, 06DH, 079H, 033H, 05BH, 05FH, 070H,   (* 0 1 2 3 4 5 6 7 *)
      07FH, 07BH, 077H, 01FH, 04EH, 03DH, 04FH, 047H    (* 8 9 A b C d E F *)
    };

  (* 发一条 16 位命令: 高字节 = 寄存器地址, 低字节 = 数据 *)
  PROCEDURE Send*(reg, data: INTEGER);
    VAR w: ARRAY 2 OF CHAR;
  BEGIN
    w[0] := CHR(reg MOD 100H);          (* 高字节先发 (MSB first) *)
    w[1] := CHR(data MOD 100H);
    SPI.Write(w, 2)
  END Send;

  (* 显示测试: 0F00H 关, 0F01H 开 —— 验证 SPI 通路的最小命令 *)
  PROCEDURE TestMode*;    BEGIN Send(RegTest, 1); END TestMode;
  PROCEDURE NormalMode*;  BEGIN Send(RegTest, 0); END NormalMode;

  (* 上电初始化 *)
  PROCEDURE Init*;
  BEGIN
    Send(RegTest, 0);      (* 关测试模式 *)
    Send(RegScanLimit, 7); (* 扫描 8 位 *)
    Send(RegDecode, 0);    (* 不解码: 直接写段码 *)
    Send(RegIntensity, 8); (* 中等亮度 *)
    Send(RegShutdown, 1)   (* 正常工作 *)
  END Init;

  (* 在 8 位显示器上以十六进制显示 32 位整数的位模式 *)
  PROCEDURE ShowHex*(v: LONGINT);
    VAR i, d: INTEGER; b: SET;
  BEGIN
    b := SYSTEM.VAL(SET, v);   (* 把 32 位位模式重释为位集合, 免去符号问题 *)
    FOR i := 7 TO 0 BY -1 DO
      d := 0;                  (* 逐位拼出第 i 个十六进制位 (4i..4i+3) *)
      IF 4 * i     IN b THEN INC(d, 8) END;
      IF 4 * i + 1 IN b THEN INC(d, 4) END;
      IF 4 * i + 2 IN b THEN INC(d, 2) END;
      IF 4 * i + 3 IN b THEN INC(d, 1) END;
      Send(i + 1, Seg[d])      (* 写入数字寄存器 1..8 (左高位) *)
    END
  END ShowHex;

END MAX7219.
```

### 4.6 中断驱动的 UART 驱动 (讲义 185 页 UARTHandler + 重构)

```oberon
(* ================================================================
   UART.Mod —— PL011 中断驱动收发 (示意; 按讲义结构重构)。
   两级缓冲: 驱动环形缓冲 <-> 16 深硬件 FIFO <-> 线路。
   中断触发阈值: RX FIFO 达阈值 -> 搬空; 接收超时 -> 搬走残余;
   TX FIFO 低于阈值 -> 补货。
   ================================================================ *)
MODULE UART;

  IMPORT Platform, Kernel;

  TYPE
    Uart* = POINTER TO UartDesc;
    UartDesc = RECORD
      (* 接收环形缓冲: 中断处理写入, 应用读取 *)
      rbuf: ARRAY 256 OF CHAR; rHead, rTail, rCount, rOverflow: INTEGER;
      (* 发送环形缓冲: 应用写入, 中断处理读取 *)
      sbuf: ARRAY 256 OF CHAR; sHead, sTail, sCount: INTEGER
    END;

  (* 应用读接口: 非阻塞, 返回是否有字节 *)
  PROCEDURE Available*(u: Uart): BOOLEAN;
  BEGIN RETURN u.rCount > 0 END Available;

  PROCEDURE ReadByte*(u: Uart): CHAR;
  BEGIN
    DEC(u.rCount);
    u.rHead := (u.rHead + 1) MOD 256;
    RETURN u.rbuf[u.rHead]   (* 注意: 真正实现应先判空 *)
  END ReadByte;

  (* ---- 中断处理: 把硬件 FIFO 与驱动缓冲对接 ---- *)
  PROCEDURE UARTHandler(uart: Uart);
    VAR pending: SET;
  BEGIN
    pending := Platform.ReadBits(Platform.UART_MIS);   (* 掩码中断状态 *)

    IF (Platform.RXMIS IN pending) OR (Platform.RTIM IN pending) THEN
      EmptyFIFO(uart);      (* 接收 FIFO 达阈值 或 接收超时 -> 全部搬空 *)
    END;

    IF Platform.TXMIS IN pending THEN
      FillFIFO(uart);       (* 发送 FIFO 有空间 -> 补货 *)
    END;

    Kernel.EnableIRQ(Platform.UartInstallIrq, TRUE)   (* 重开该中断 *)
  END UARTHandler;

  (* 把硬件 RX FIFO 里所有字节搬进接收缓冲。
     必须"搬空"而非"搬一个": 否则阈值一达到又会立刻触发, 中断风暴 *)
  PROCEDURE EmptyFIFO(u: Uart);
    VAR ch: CHAR;
  BEGIN
    WHILE Platform.RXD_FR IN Platform.ReadBits(Platform.UART_FR) DO
      (* RXD_FR=0 表示 FIFO 非空; 用 IN 测试即"有数据可取" *)
      ch := CHR(Platform.ReadWord(Platform.UART_DR));
      IF u.rCount < 256 THEN               (* 缓冲有空间: 入队 *)
        u.rbuf[u.rTail] := ch;
        u.rTail := (u.rTail + 1) MOD 256;
        INC(u.rCount)
      ELSE
        INC(u.rOverflow)                   (* 缓冲满: 丢弃并计数 *)
      END
    END
  END EmptyFIFO;

  (* 硬件 TX FIFO 有空间就尽量填满 (填到空/满为止) *)
  PROCEDURE FillFIFO(u: Uart);
  BEGIN
    WHILE (u.sCount > 0)
      AND (Platform.TXD_FR IN Platform.ReadBits(Platform.UART_FR)) DO
      Platform.WriteWord(Platform.UART_DR, ORD(u.sbuf[u.sHead]));
      u.sHead := (u.sHead + 1) MOD 256;
      DEC(u.sCount)
    END
  END FillFIFO;

  (* 应用发送接口: 入队; 若缓冲由空变非空, 开启 TX 中断接管后续搬运 *)
  PROCEDURE SendByte*(u: Uart; ch: CHAR);
  BEGIN
    WHILE u.sCount = 256 DO Kernel.MicroWait(1) END;  (* 满则忙等 (示意) *)
    u.sbuf[u.sTail] := ch;
    u.sTail := (u.sTail + 1) MOD 256;
    INC(u.sCount);
    IF u.sCount = 1 THEN                    (* 发送启动: 见 3.6 的"启动问题" *)
      Kernel.EnableIRQ(Platform.UartInstallIrq, TRUE)
    END
  END SendByte;

  (* 初始化: 115200 baud, 8-N-1, 使能 RX/TX 中断 *)
  PROCEDURE Init*(u: Uart);
    VAR divisor, frac: LONGINT;
  BEGIN
    (* 波特率: 16x 过采样, 分频 = f_clk / (16 * 115200)。以 250 MHz 为例:
       divisor = 250000000 DIV (16*115200) = 135, 余数进位到小数分频 *)
    divisor := 250000000 DIV (16 * 115200);
    frac    := ((250000000 MOD (16 * 115200)) * 64) DIV (16 * 115200);
    Platform.WriteWord(Platform.UART_IBRD, divisor);
    Platform.WriteWord(Platform.UART_FBRD, frac);

    Platform.ClearBits(Platform.UART_CR, {0});    (* 配置前关 UART *)
    Platform.WriteBits(Platform.UART_LCRH, {5, 4, 6});
    (* 位5,4 = 8 位字长, 位6 = 使能 FIFO *)
    Platform.WriteBits(Platform.UART_IFLS, {3});  (* RX 阈值 8/16, 见手册 *)
    Platform.SetBits(Platform.UART_IMSC, {Platform.RXMIS, Platform.RTIM, Platform.TXMIS});
    Platform.SetBits(Platform.UART_CR, {0, 8, 9});(* 使能 UART/发送/接收 *)

    Kernel.InstallHandler(Platform.UartInstallIrq, u);
    Kernel.EnableIRQ(Platform.UartInstallIrq, TRUE)
  END Init;

END UART.
```

### 4.7 极简内存映射 SPI：SystemBau 读本的"最小契约"

SystemBau 读本（课程读本，见材料 SystemBau.Oberon.txt）演示了内存映射 I/O 的**最小形态**：两个寄存器就够驱动一个 SPI 从机——一个写数据触发、一个读状态轮询：

```oberon
(* SystemBau 板上极简轮询 SPI 从机驱动。
   内存映射寄存器 (负数偏移 = 从地址空间高端的相对寻址):
     spiData: 写 = 发一个字节并启动传输; 读 = 取回上一个字节
     spiCtrl: 位 0 = 传输完成标志 *)
CONST
  spiData = -48;
  spiCtrl = -44;

(* 发送一个字节, 阻塞直到完成。整个协议就是"写触发 + 读轮询"。 *)
PROCEDURE SPI(n: INTEGER);
BEGIN
  SYSTEM.PUT(spiData, n);               (* 写寄存器 -> 硬件自动开始移位 *)
  REPEAT UNTIL SYSTEM.BIT(spiCtrl, 0)   (* 轮询完成标志 *)
END SPI;
```

这段代码浓缩了本章的全部要点：**设备 = 地址空间里的几个寄存器；驱动 = 对着正确地址做正确的写触发与读轮询**。从 4.1 节的 BCM2835 全套外设，到这里的两个寄存器，模型完全一致——只是规模不同。

---

## 五、核心 Takeaway 与延伸阅读 (Takeaways)

### 5.1 核心洞察

1. **设备 I/O 的本质是"把寄存器当内存访问"**：外设编址进统一地址空间，写触发动作、读采样状态。整个驱动层（GPIO、SPI、UART、MMC）都建立在一组位操作原语上，唯一的技术要求是 `volatile`（不可缓存、不可重排）。

2. **串行协议是三个维度上的取舍**：方向（单/半/全双工）、控制（主从/多主）、同步（显式时钟/自定时）。UART 用"起始位 + 中点采样"换掉时钟线，SPI 用显式时钟换高速，MMC/SD 在串行之上加命令-响应 + CRC 换可靠性。**没有万能协议，只有匹配场景的取舍**。

3. **采样时机是所有串行协议的命门**：UART 靠中点采样把时钟容限放宽到 ±2.5%（推导：$$\varepsilon < 1/(4L)$$）；SPI 靠 CPOL/CPHA 把采样边沿嵌进数据窗口。驱动配置的每一个"极性/相位/波特率"参数，本质上都是在调采样时序。

4. **块是存储协议的自然单位**：512 字节块 + 块寻址 + 每块 CRC/ECC，让 32 位地址寻 2 TiB、让错误定位到块、让开销摊薄——代价是小粒度读写必须"读-改-写"整块。

5. **轮询 vs 中断不是教条**：事件密集时轮询每事件开销小，事件稀疏时中断空闲成本为零（量化条件见 2.6 节）；FIFO + 触发阈值用"批量搬运"调和两者，而硬件控制器与 bit-banging 是同一协议在"硬件循环"与"CPU 循环"两端的实现。

### 5.2 开放问题与研究方向

- **高速串行的时钟数据恢复（CDR）**：超过几 GHz 后，显式时钟线成本过高，接收端要从数据流本身恢复时钟（嵌入式时钟，embedded clock），配合锁相环（PLL）与眼图均衡——USB/PCIe/SATA 都走这条路；
- **直接内存访问（DMA）**：FIFO 只解耦了"字节级"搬运，DMA 把"整块"搬运也交给硬件，CPU 只在传输完成中断一次——EMMC 控制器就依赖 DMA；
- **存储的可靠性工程**：闪存的损耗均衡（wear leveling）、ECC、坏块管理、闪存转换层（FTL）都藏在 SD 卡内部控制器里——"持久存储"远不只是"能写盘"；
- **中断工程**：中断聚合（interrupt coalescing）、MSI-X、中断亲缘性（affinity）在多核下的重分配，是第 6 章 SMP 的延伸。

### 5.3 推荐延伸阅读

- Broadcom，*BCM2835 ARM Peripherals* 手册——本章所有寄存器地址的权威来源（第 10 章 SPI、GPIO、UART）；
- SD Group，*SD Physical Layer Simplified Specification*——SD 命令集、状态机、CRC 的完整定义；
- SanDisk，*SD Card Product Manual*——块读写时序图（讲义 180 页图表出处）；
- Maxim Integrated，*MAX7219 Datasheet*——SPI 从机时序表与寄存器定义（作业 5 目标芯片）；
- Patterson & Hennessy，*Computer Organization and Design*——设备 I/O 章节（DMA、中断、内存映射 I/O）；
- Bryant & O'Hallaron，*CS:APP*——`volatile`、内存模型与系统级 I/O。

---

## 六、练习与思考 (Exercises)

**1. SPI 接线与驱动（作业 5 核心）**：阅读 BCM2835 手册 §10 与 RPi 引脚图，把 MAX7219 接到 SPI0（引脚 7–11），实现 `SPI.SetGPIOs`、`SPI.Init`、`SPI.Write`，用 `MAX7219.TestMode`/`NormalMode`（命令 `0F00H`/`0F01H`）验证通路。**提示**：别忘了清 REN 位（复位默认置位会让 MOSI 变输入）；CPOL/CPHA 按 MAX7219 手册第 5 页时序表设置；时钟别超过 1 MHz（杜邦线）。

**2. bit-banging 对照**：实现 4.3 节的 bit-banging 发送，与硬件控制器版对比发送同样字节数的耗时与 CPU 占用。**提示**：用 `Kernel.GetOSTimer()` 计时；估算每 bit 的指令数，解释 bit-banging 的 1 MHz 上限从何而来。

**3. 推导练习**：若把 UART 帧改为 7 数据位 + 偶校验 + 2 停止位（7-E-2），在 57600 baud 下的有效负载吞吐是多少 B/s？此时的中点采样时钟容限变成多少（帧长 L 变长，容限收窄）？**提示**：$$R_{\text{payload}} = R_{\text{baud}} \cdot D/(1+D+P+S)$$；$$\varepsilon < 1/(4L)$$。

**4. 块寻址的代价**：为什么读一个 2 字节的 FAT 表项也要读整块 512 字节？讨论：一个每次只读 2 字节的文件系统在 SD 卡上会遇到什么性能问题，又该如何缓解（缓冲、按块缓存、按块预读）？

**5. 进阶（作业 5 选做）**：用 20 ms 周期任务把内核计时器 `Kernel.GetOSTimer()` 的十六进制值实时显示在 8 位数码管上。**提示**：需要把 32 位值拆成 8 个十六进制位，见 `MAX7219.ShowHex`；周期任务与串行驱动要避免同时碰 SPI 控制器。

**6. 轮询成本估算**：一台 115200 baud、8-N-1 的 UART，无 FIFO 时接收端必须每 8.68 µs 取走一个字节。若轮询一次检查耗时约 0.5 µs，驱动一个串口要占多少 CPU 时间？据此解释：为什么"加了 16 深 FIFO 后，中断驱动才是可行方案"。

**7. 思考题（协议设计）**：SPI 没有应答机制、没有中断——靠什么保证正确性？如果 SPI 总线上挂了多个从机而片选线接错（两个从机同时被选中），会发生什么？提示从 MISO 三态与数据冲突角度回答。

<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="ch04_异常与中断.md">← 第4章 异常与中断处理</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div><a href="ch06_多处理器操作系统A2.md">第6章 多处理器操作系统：A2 与 SMP →</a></div>
</div>
