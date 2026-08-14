# 第10章: 自研多处理器系统：SystemBau 与数据流 (Custom Multi-Processor: SystemBau & Dataflow)

> 原课程: System Construction, ETH Zürich, Autumn 2019
> 主讲: Felix Friedrich, Paul Reed
> 本章基于 syscon13: 自研多处理器系统（案例 4）；课程读本 SystemBau.Oberon

## 一、本章概要 (Overview)

### 1.1 核心问题与动机

前面第 6–8 章我们研究的是**通用**多处理器：对称多处理（SMP）、共享内存、缓存一致性协议、锁与无锁同步、内存模型。那一套方案的痛点在本章讲义的开篇被直接摆上桌面：

1. **缓存一致性（cache coherence）的代价**：要让所有核看到一致的内存视图，硬件必须运行一致性协议（无效化、目录、监听总线），协议流量随核数增长，性能难以预测；
2. **共享内存的通信瓶颈（bottleneck）**：所有核抢同一条总线、同一组内存控制器，延迟与吞吐都随竞争恶化；
3. **线程同步的开销**：锁、原子操作、上下文切换把"同步"变成性能黑洞。

结果就是两个"难"：**难预测**（程序性能与数据竞争、调度、缓存状态耦合）与**难扩展**（设计难以扩展到大规模多核）。再加上操作系统层的固有负担——时间分片（中断、上下文切换、线程同步）、内存共享（页表、管程 monitor）——一条路走到黑并不划算。

本章的答案是一个**反其道而行之**的方案：既然共享内存多核那么贵，那就不共享内存；既然通用多核那么难预测，那就**为应用定制**。我们把目光转向**数据流（dataflow）应用**——这类应用天然适合并行：流式并行（流水线 pipelining）、任务并行（并行执行）、数据并行（向量计算、循环级并行）。SystemBau（也称 Active Cells 项目，ETH 自研的"可配置计算系统"）的思路是：

> 把整个系统用**一个高层程序**描述，程序由一个个**单元（cell）**组成，单元之间用**消息传递（message passing）**经 FIFO 通道连接；然后一个工具链把这份描述**混合编译**成"软核处理器上的机器码 + 定制硬件（HDL）+ 片上网络互连"，一键烧进 FPGA——即"**Custom System on Button Push**"（按一下按钮生成定制系统）。

本章的案例正是本书最后一个案例：**自研多处理器系统 SystemBau**。它给出的不是"又一个共享内存 OS"，而是一整套**可编程模型 + 编译器/综合器 + 硬件库 + 模拟器**，让你把数据流应用直接映射成异构 SoC。读完本章，你应该能回答：多核系统为什么难做？消息传递为什么更适合数据流？数据流图如何形式化？应用如何一步步映射到硬件？

### 1.2 与前后的逻辑关系

- **承前**：第 9 章（读本 SystemBau.RISC / 讲义 syscon12）自研了单处理器 RISC + Project Oberon，证明了"从零构建是可行且有益的"。本章把它**推广到多处理器**：每个 cell 本质上是"一个小型 Oberon 系统"——隔离的运行环境、私有内存、无特权级、无中断。而读本 SystemBau.Oberon 提供了 Oberon 语言与单处理器基线（内存映射、模块表、"模块.命令"执行），正是 Active Cells 语言（Oberon 家族）与"无操作系统"哲学的语境。
- **承前（并发理论）**：第 7–8 章的形式化（互斥、线性化、happens-before、内存模型）在本章被**有意识地放弃**——SystemBau 用"无共享内存"从根上消除了这些问题的存在空间。这是对前章方法论的**对照与反思**，而非简单叠加。
- **启后**：这是本书最后一章。它把全部主题收束为一个命题：**系统软件的最高形态也许不是"为共享硬件做仲裁的操作系统"，而是"把应用本身编译成专用硬件"**——硬件综合、数据流、消息传递、可配置计算成为新的系统构建路径。

**素材与修复说明**：讲义 syscon13 为 PPT 转文本，编码位图、电路图与 NoC 图大量残缺；课程读本 SystemBau.Oberon 实为"Project Oberon on RISC"讲稿（单处理器基线）。凡涉及 TRM 指令编码、NoC 拓扑数值、公式推导处，本章按 Wirth《Experiments in Computer System Design》、Attiya & Welch《Distributed Computing》、Herlihy & Shavit《The Art of Multiprocessor Programming》及讲义上下文恢复，并标注"（据……补全）"。

---

## 二、核心概念与数学基础 (Core Concepts & Math)

### 2.1 两种并发模型的形式化：共享内存 vs 消息传递

先建立两个抽象的并发模型，再做严格对比。

**定义（共享内存模型 SM）**：$$N$$ 个进程 $$P_1, \dots, P_N$$，共享一组原子对象（寄存器、计数器、队列）。进程通过**原子读/写**或**读-修改-写**（如 compare-and-swap，CAS）访问这些对象；正确性以**线性化**（每个对象操作在某一时刻原子生效）度量。硬件上需要缓存一致性协议或原子指令支撑。

**定义（消息传递模型 MP）**：$$N$$ 个进程，**每个进程只拥有私有状态**；进程间不共享任何存储，只通过**通道（channel）**上的原语通信：
- $$send(m)$$：把消息 $$m$$ 送入通道；
- $$receive()$$：从通道取出一条消息（空则阻塞）。

SystemBau 采用的就是 MP 的一种具体形态（带缓冲 FIFO 通道 + 阻塞接收/异步发送）。我们要回答两个问题：**表达力是否等价？代价差多少？**

#### 2.1.1 表达力：无故障下的双向模拟

**定理 1（MP 可模拟 SM）**：若不考虑故障，$$N$$ 个 MP 进程能模拟 $$N$$ 个 SM 进程。做法：把每一条有向通道实现为一个受互斥保护的 FIFO 缓冲；$$send$$ 变成"上锁、入队、解锁"，$$receive$$ 变成"上锁、出队、解锁"。只要 FIFO 不空/不满，语义完全一致。

**定理 2（SM 可模拟 MP）**：$$N$$ 个 SM 进程（外加 1 个**管理者**进程 $$M$$）能模拟 $$N$$ 个 MP 进程。做法：$$M$$ 独占全部共享存储与通道缓冲，其他进程对通道的读写都变成发给 $$M$$ 的请求-应答消息。读 = 一对请求/应答（2 次消息），写 = 1 次消息。

**结论（无故障时）**：两种模型**表达力等价**——任何一个能在共享内存上写的并发算法，都能改成消息传递版本，反之亦然。这是分布式计算的经典结果。所以 SystemBau"放弃共享内存"不是表达力损失，而是**工程与性能取舍**（见下）。

#### 2.1.2 表达力：故障下的不对称——MP 造不出原子寄存器

等价的假象在"允许故障"时被打破，这也是消息传递系统最深的一条不变量：

**定理 3（寄存器不可用消息传递实现）**：在允许**一个进程崩溃**的消息传递系统中，不存在**线性化**的单写单读寄存器实现。

**证明（不可区分性论证，据 Attiya & Welch 补全）**：反设存在实现。寄存器初值 $$u$$，写者 $$W$$，读者 $$R$$。构造执行 ①：$$W$$ 执行一次 $$write(v)$$，随后向 $$R$$ 发送"写已完成"的消息，但 $$W$$ 在发送后崩溃、消息丢失。$$R$$ 从未收到该消息，其状态与"消息从未被发送"的初始世界不可区分，因此 $$R$$ 读到旧值 $$u \neq v$$。构造执行 ②：$$W$$ 未崩溃，写完成消息**尚在途中**，$$R$$ 在消息到达前发出读请求——$$R$$ 的状态与执行 ① 完全相同（消息未影响它），于是也读到 $$u$$。但线性化要求：写一旦完成（执行 ② 中写已生效），其后的所有读必须返回 $$v$$。矛盾。∎

直觉：**消息传递里不存在"写入即全体可见"的原子时刻**。每个观察者只能通过它实际收到的消息推断世界状态，而消息可能被延迟、乱序或丢失；没有缓存一致性硬件替你制造那个全局原子切面。要让消息传递实现共享内存，必须额外假设（可靠投递、故障检测、同步回合），而这些假设正是 SystemBau **刻意不做的**。

#### 2.1.3 代价对比：一致性协议 vs 显式消息

即便忽略故障，两者的**每比特通信代价**也完全不同。共享内存一次"跨核写"实际包含：

$$C_{\text{SM}} = C_{\text{原子写}} + C_{\text{一致性事务}} + \underbrace{C_{\text{伪共享重写}}}_{\text{可选但常见}}$$

- 写一个缓存行到其他核共享的位置，要发无效化（invalidate）或更新（update）消息；监听总线上一次广播的成本随核数增长；
- **伪共享（false sharing）**：两个核各改同一缓存行内的不同字，导致整行反复无效化——这是共享内存独有的开销，与程序逻辑无关；
- 缓存一致性与调度、中断耦合，**最坏情况延迟难以界定**，实时系统不敢用。

消息传递一次通信是**显式**的：

$$C_{\text{MP}} = C_{\text{拷贝}} + C_{\text{握手}} + H_{\text{hops}} \cdot C_{\text{一跳}}$$

每比特都要"打包、拷贝、投递"，但**没有隐性流量**：没有无效化风暴、没有伪共享、没有总线广播。更重要的是**可预测性**：数据流的每个 cell 只与邻居通信，流量由图的拓扑固定，延迟上界可以算出来——这是硬实时（ECG、医学监控、OCT 图像处理）的命根子。

**设计推理链**（把"无共享内存"推导到底）：

| 共享内存多核的问题 | SystemBau 的应对 | 推导 |
|---|---|---|
| 缓存一致性 | 每 cell 私有内存，**无全局内存** | 无一致性协议 → 无无效化流量 |
| 锁/原子同步 | 通道通信，**无互斥量** | 无共享对象 → 无临界区 → 无死锁 |
| 调度器/上下文切换 | 每 cell 一个控制线程，**无处理器共享** | 每 cell 独占核 → 无时间片 → 无中断 |
| 内存保护/分页 | 结构上隔离，**无 MMU** | 私有内存即保护 |
| 操作系统 | **无操作系统** | 上述五条消掉后，OS 无事可做 |

这个推理链是本章的方法论核心：**不是"把 OS 做进多核"，而是"通过模型选择让 OS 失去存在的必要"**。

### 2.2 数据流 (Dataflow)：把计算表达为图

SystemBau 面向的应用是数据流应用。本小节给出完整的形式化。

#### 2.2.1 数据流图的定义

**定义（数据流图）**：有向图 $$G = (V, E)$$。

- 顶点 $$v \in V$$ 是**角色（actor）**：一个可重复执行的计算单元（对应 SystemBau 里的 cell 或 engine）；
- 边 $$e \in E$$ 是**有向通道**，携带**令牌（token）**——带数据值的流元素（对应 FIFO）；
- 每个角色 $$v$$ 有入度 $$d_v$$、出度 $$k_v$$，并定义**点火规则（firing rule）**$$R_v \subseteq \mathbb{N}^{d_v}$$：当入边 $$e_1, \dots, e_{d_v}$$ 上的令牌数向量 $$(n_1, \dots, n_{d_v})$$ 满足 $$R_v$$ 时，$$v$$ 可以**点火（fire）**：从每条入边消耗指定数量的令牌，计算，向每条出边产生指定数量的令牌。

令牌的产生与消费定义了计算之间的**因果依赖**：一个令牌被产生，才可能被消费；消费它的那次点火，依赖那次产生。这层依赖是一个**偏序**（见 2.2.3）。

#### 2.2.2 Kahn 进程网络（KPN）：确定性的最小不动点

SystemBau 的 cell 网络本质上是一个 **Kahn 进程网络（Kahn Process Networks，KPN）**：每个 cell 是一个顺序进程，进程之间用**无界 FIFO** 通信。KPN 的经典结果是**确定性**——无论调度器怎么安排，输出都唯一。我们来严格推导它。

**流的域**：设 $$S$$ 为令牌的集合。一个**流**是 $$S$$ 上的（有限或无限）序列。定义**前缀偏序** $$\subseteq$$：$$x \subseteq y$$ 当且仅当 $$x$$ 是 $$y$$ 的前缀（$$y$$ 以 $$x$$ 开头）。这个偏序的方向是"知道的越来越多"。

**进程即单调函数**：把每个进程 $$P$$ 视为一个函数，把各输入流映射到输出流：

$$f_P : S^{\infty} \to S^{\infty}, \qquad x \subseteq x' \;\Longrightarrow\; f_P(x) \subseteq f_P(x')$$

即**单调性（monotonicity）**：给进程更多输入前缀，它只可能产生更多的输出前缀，绝不会"反悔"已产生的前缀。一个顺序进程在读取有限前缀后产出的输出，不会因后续输入而改变——这正是单调性的含义。

**KPN = 方程组**：整个网络是若干方程的联立：

$$y_i = f_i(x_{i,1}, \dots, x_{i,m_i}), \qquad i = 1, \dots, m$$

其中每个输入 $$x_{i,j}$$ 要么是**外部输入流**，要么是某个内部流 $$y_k$$（经 FIFO 反馈）。所有 $$f_i$$ 单调（若含"只读有限前缀才产出"的进程，还是**连续**的：$$f(\bigsqcup_k a_k) = \bigsqcup_k f(a_k)$$，其中 $$\bigsqcup$$ 是前缀并）。把全部方程合成一个映射

$$\Phi : (S^{\infty})^{m} \to (S^{\infty})^{m},$$

**定理（Kahn，最小不动点）**：$$\Phi$$ 单调且连续，故由 Knaster–Tarski 定理，$$\Phi$$ 存在**唯一最小不动点**

$$\mu\Phi = \bigsqcup_{k \ge 0} \Phi^{k}(\bot),$$

其中 $$\bot = (\epsilon, \dots, \epsilon)$$ 是"全部空流"。任何**公平调度**（每个最终有输入的进程最终都会被调度）都收敛到 $$\mu\Phi$$。**因此网络的语义与调度无关——确定性**。

这条定理就是 SystemBau 敢"不写操作系统、不管调度"的理论根基：调度交给硬件（FIFO + 背压）之后，**只要不破坏公平性，结果不会变**。代价是需要 FIFO 无界（或足够大），见 2.2.5 的有界缓冲讨论。

#### 2.2.3 事件偏序与 token 流

把一次运行看成一组**事件（event）**：每次点火是一个事件。定义关系 $$\to$$：

- 若令牌 $$t$$ 由点火 $$f_1$$ 产生、由点火 $$f_2$$ 消费，则 $$f_1 \to f_2$$（数据依赖）；
- 同一角色的两次点火按执行顺序全序排列（进程顺序执行）；
- $$\to$$ 自反传递闭包仍是偏序（网络无"因果环"时）。

这个偏序给出了数据流程序的**两层并行性**：

- **宽度（width）**＝偏序的最大反链大小——同一时刻可并行点火的角色数，对应**任务并行/流水线并行**；
- **深度（depth）**＝最长链长度——关键路径，决定**延迟**。

**定义（关键路径）**：设每次点火 $$f$$ 的耗时 $$t(f)$$，关键路径长度

$$L_{\text{crit}} = \max_{\text{链 } f_1 \to \cdots \to f_r} \sum_{j=1}^{r} t(f_j),$$

它是延迟的下界。对**无环**数据流图，任何拓扑序都是合法执行；对**有环**图（KPN 允许反馈），则必须用 2.2.2 的不动点语义。SystemBau 的绝大多数应用（信号链）是无环流水线，于是偏序退化为简单的级间依赖，可以直接当硬件流水线实现。

#### 2.2.4 流水线吞吐量的推导

**定义（线性流水线）**：$$k$$ 级角色 $$1, \dots, k$$ 串成一条链，级 $$i$$ 对每个数据项的服务时间 $$t_i$$。设第 $$n$$ 个数据项在级 $$i$$ 的完成时刻 $$e_{i,n}$$。级间有缓冲（FIFO）时，级 $$i$$ 在第 $$n$$ 项上要等两件事：上一项 $$n-1$$ 离开本级（本级忙），以及第 $$n$$ 项到达本级（上游完成）。于是有递推

$$e_{i,n} = \max(e_{i,n-1},\; e_{i-1,n}) + t_i, \qquad e_{0,n} = 0.$$

令瓶颈时间 $$\tau = \max_i t_i$$。归纳可得稳态解（忽略首项瞬态）：

$$e_{k,n} = n\,\tau + \sum_{i=1}^{k} t_i + O(1),$$

由此得出两个量：

- **延迟（latency）**：首项走完全程，$$T_{\text{lat}} = \sum_{i=1}^{k} t_i$$；
- **吞吐量（throughput）**：稳态下每 $$\tau$$ 完成一项，$$\text{thr} = 1/\tau = 1 / \max_i t_i$$。

吞吐只由**最慢一级**决定，与级数 $$k$$ 无关；增加级数只加延迟、不加吞吐（但可摊薄每级工作量从而减小 $$\tau$$）。这是流水线并行最重要的工程直觉：**把热点拆细，让瓶颈级的 $$t_i$$ 下降，整体吞吐才上升**。把系统从 $$p=1$$ 个串行角色拆成 $$k$$ 级流水线，若每级工作量均衡（$$t_i \approx T/k$$），则 $$T_{\text{lat}} \approx T$$、$$\text{thr} \approx k/T$$——吞吐线性提升，见 2.3 的加速比公式（无 Amdahl 串行比例，因为流水线启动后各级都在干活）。

#### 2.2.5 有界缓冲与背压（Backpressure）

KPN 假设无界 FIFO。SystemBau 的硬件只有**有界 FIFO**，靠 AXI4 流的 **TVALID/TREADY 握手**实现**背压**：消费者忙时拉低 TREADY，生产者被节流。这个机制对语义是安全的（仍是单调推进），但引入两个新问题：吞吐率匹配与死锁。

**两段率匹配引理**：设 $$A \to B$$，服务时间 $$t_A, t_B$$，中间缓冲 $$b$$。

- 若 $$t_A < t_B$$（A 快）：A 自由运行时每 $$t_B$$ 净增 $$t_B/t_A - 1$$ 个令牌，缓冲填满后 A 被背压到平均速率 $$1/t_B$$。缓冲 $$b \ge 1$$ 即保证 B **永不饥饿**，稳态吞吐 $$= 1/t_B$$；
- 若 $$t_A > t_B$$（B 快）：缓冲几乎保持空，B 每周期都要等 A，稳态吞吐 $$= 1/t_A$$。

合起来：

$$\text{thr}(A \to B) = \frac{1}{\max\{t_A, t_B\}},$$

与 2.2.4 的瓶颈公式一致（对多级由归纳推广）。**结论：有界缓冲不改变稳态吞吐，只吸收瞬态突发；代价是让快的生产者周期性空转（被背压）**——空转是硬件层面"免费"的（握手直接让 TREADY 拉低），无需调度器。

**循环有界缓冲的死锁**：KPN 无界时无死锁；换成有界 FIFO 后，若存在一个环 $$v_1 \to v_2 \to \cdots \to v_r \to v_1$$，且环上每条边缓冲都同时**填满**（每个消费者都被下游占满反压、每个生产者都无法入队），网络死锁——所有进程互相等待。判定与避免：

- 环上所有缓冲之和至少为 $$1$$ 时，若每个进程至少能消费并产生，则存在"推进方向"不变量，可证不卡死（这是**数据流无死锁的充分条件**：每个环节点都有一个可读 token 或可写空位）；
- 工程上更稳妥：SystemBau 的设计**尽量无环**（信号链天然无环），有反馈的应用（如自适应滤波）则按 2.2.2 的最小不动点语义解释，并给足够深的 FIFO。

### 2.3 并行扩展性与效率 (Speedup & Efficiency)

数据流图映射到多核后能赚多少？用经典的加速比定律量化。

**Amdahl 定律**：设串行比例 $$s$$（$$0 \le s \le 1$$），并行比例 $$1-s$$。$$p$$ 个处理单元时，并行部分被 $$p$$ 除：

$$T_p = s\,T_1 + \frac{(1-s)\,T_1}{p}, \qquad S(p) = \frac{T_1}{T_p} = \frac{1}{s + (1-s)/p}.$$

$$\lim_{p \to \infty} S(p) = \frac{1}{s}.$$

**这就是共享内存多核"扩展不了"的数学原因**：只要程序里有固定比例的串行段（同步、合并、I/O、一致性流量都算），加速比就有硬上限。对 SystemBau 的数据流应用，串行比例 $$s$$ 接近 0（每个 cell 独立跑、只有级间耦合），理论上 $$S(p) \approx p$$。

**效率（efficiency）**：定义加速比除以单元数：

$$E(p) = \frac{S(p)}{p} = \frac{1}{s\,p + 1 - s}.$$

Amdahl 下 $$E(p) \to 0$$（当 $$s > 0$$）；这提示大机器上固定问题的规模受限。

**Gustafson 定律（规模可扩展）**：问题规模随 $$p$$ 线性增长（"大机器算大问题"），串行部分仍为 $$s\,W$$，并行部分为 $$(1-s)\,p\,W$$：

$$S_{\text{scaled}}(p) = \frac{s\,W + (1-s)\,p\,W}{s\,W + (1-s)\,W} = s + (1-s)\,p.$$

规模可扩展时加速比随 $$p$$ 线性增长——这正是数据流/流式处理"多吃数据不吃亏"的性质：OCT 要处理的图像行 $$x$$、列 $$y$$ 都可以按数据切分，$$s$$ 很小。

**负载均衡（load balancing）**：并行部分能否吃满，取决于任务如何分配到 $$p$$ 个 cell。设总工作量 $$W = \sum_j w_j$$，最大单项 $$w_{\max} = \max_j w_j$$，完成时间（makespan）$$T_p$$。下界

$$T_p \ge \max\left\{\frac{W}{p},\; w_{\max}\right\}.$$

**贪心表调度（greedy list scheduling）**——每次把新任务派给当前负载最小的 cell——有经典上界：

$$T_{\text{greedy}} \le \frac{W}{p} + w_{\max}.$$

**证明**：设最后被调度的任务 $$j$$ 在时刻 $$\tau$$ 开工。它在开工时被派给了当时负载最小的 cell $$k$$，故 $$k$$ 的负载 $$L_k \le (W - w_j)/p$$（否则所有 cell 负载都大于 $$(W-w_j)/p$$，和超过 $$W - w_j$$，与 $$j$$ 尚未被调度矛盾）。于是

$$T = \tau + w_j = L_k + w_j \le \frac{W - w_j}{p} + w_j \le \frac{W}{p} + w_{\max}. \quad \blacksquare$$

当任务粒度细（$$w_{\max} \ll W/p$$）时，$$T_{\text{greedy}} \approx W/p$$，效率 $$E \approx 1$$；当个别大任务主导时，$$T \approx w_{\max}$$，扩展性受限于最大任务。**工程启示：数据流映射时要按瓶颈级拆任务，让 $$w_{\max}$$ 小**（对应 2.2.4 的"拆细热点"）。

### 2.4 片上网络 (NoC)：拓扑、延迟与吞吐

"多处理器怎么连"是个拓扑问题。SystemBau 的方案是**应用定制拓扑**（每个 CONNECT 生成专用点对点 FIFO，无路由器），但理解它的取舍需要先分析通用拓扑的数学。本节对比三种经典拓扑：总线（bus）、环（ring）、二维网格（mesh）。

**统一模型**：$$N$$ 个节点，每条链路带宽 $$B$$（每秒令牌数），单位跳延迟 $$L_h$$（路由器 + 导线）。随机均匀流量（每源每目标等概率）。

#### 2.4.1 平均跳数（hop count）

**总线**：所有节点共享介质，任意两点一跳：$$H_{\text{bus}} = 1$$，但共享介质串行化所有传输。

**环（双向）**：固定源，到距离 $$d$$ 与 $$N-d$$ 的目标取较近者。对偶数 $$N$$，各距离的重数依次为 $$2,2,\dots,2,1$$（最后一个是 $$N/2$$）：

$$H_{\text{ring}} = \frac{1}{N^{2}} \sum_{i,j} \min\{\lvert i-j \rvert,\; N - \lvert i-j \rvert\}
= \frac{2 \cdot \sum_{d=1}^{N/2 - 1} d + N/2}{N} = \frac{N}{4}.$$

（推导：$$2(1+\dots+k) = k(k+1)$$，$$k = N/2 - 1$$，加 $$N/2$$ 得 $$(N/2-1)N/2 + N/2 = N^{2}/4$$，除以 $$N$$ 即 $$N/4$$。）单向环则 $$H = N/2$$。

**二维网格（$$n \times n$$，$$N = n^{2}$$）**：先算一条直线上的平均距离。两随机点 $$x, y \in \{1,\dots,n\}$$ 的期望曼哈顿距离在单维上是

$$\bar{d} = \frac{1}{n^{2}} \sum_{x=1}^{n}\sum_{y=1}^{n} \lvert x - y \rvert = \frac{n^{2}-1}{3n} \approx \frac{n}{3}.$$

两维独立相加：

$$H_{\text{mesh}} = 2\,\bar{d} \approx \frac{2n}{3} = \frac{2}{3}\,\sqrt{N}.$$

#### 2.4.2 双分带宽（Bisection Bandwidth）

把网络切成大致相等的两半，横跨切面的链路数 × 带宽就是**双分带宽** $$B_b$$——它上界了任何横跨两半的流量速率。

| 拓扑 | 切面横跨链路数 | 双分带宽 $$B_b$$ |
|---|---|---|
| 总线 | 1 | $$B$$ |
| 环 | 2 | $$2B$$ |
| $$n\times n$$ 网格 | $$n$$ | $$n\,B = \sqrt{N}\,B$$ |

#### 2.4.3 每节点可持续吞吐量

均匀随机流量下，每个节点以注入率 $$\lambda$$ 发包；每个包以概率约 $$1/2$$ 横跨切面（源、目标各半）。横跨速率 $$= N\lambda/2$$ 必须不超过双分带宽：

$$\frac{N\,\lambda}{2} \le B_b \quad\Longrightarrow\quad \lambda \le \frac{2\,B_b}{N}.$$

代入上表：

- 总线：$$\lambda \lesssim 2B/N$$；
- 环：$$\lambda \lesssim 4B/N$$（与"每包平均 $$N/4$$ 跳、总链路容量 $$NB$$"的独立估计 $$4B/N$$ 一致）；
- 网格：$$\lambda \lesssim 2B/\sqrt{N}$$。

**量级对比**：总线与环的每节点吞吐按 $$1/N$$ 衰减，网格按 $$1/\sqrt{N}$$ 衰减——**维度越高的拓扑扩展性越好**，这正是大规模 NoC 用网格/高维拓扑的原因。

**端到端延迟**：$$T_{\text{e2e}} = H \cdot L_h + T_{\text{queue}}$$。环 $$T \sim N L_h$$，网格 $$T \sim \tfrac{2}{3}\sqrt{N}\,L_h$$。对实时数据流，**延迟按拓扑几何增长而非线性增长**是压倒性的选择理由。

#### 2.4.4 SystemBau 的选择：无路由器，点对点流

SystemBau **没有**通用路由网络。它的"NoC"是**应用定制的点对点互连**：每一条 `CONNECT` 都综合出一根专用的 AXI4 流（`TVALID/TREADY`）导线，中间只有 FIFO，没有路由决策：

- 好处：每跳延迟最小（无路由器转发），吞吐不受他节点干扰（专用导线），拓扑与应用图一致；
- 代价：导线不是共享的，跨图复用只能靠"应用就是图"本身；图的规模受 FPGA 布线资源限制。

**AXI4 流握手吞吐量**：一条带宽 $$w$$ 位、时钟 $$f$$ 的 AXI4 流，当发送方在占比 $$\alpha$$ 的周期拉高 `TVALID`、接收方在占比 $$\beta$$ 的周期拉高 `TREADY` 时，数据在两者**同时**为高的周期传输。若两信号统计独立，稳态数据率

$$\lambda = f \cdot w \cdot P(\text{TVALID} \wedge \text{TREADY}) = f \cdot w \cdot \alpha\,\beta.$$

背压即 $$\beta < 1$$：慢接收方拉低 `TREADY`，传输被推迟，$$\lambda$$ 相应下降——与 2.2.5 的率匹配公式吻合（$$\lambda = 1/\max\{t_A,t_B\}$$）。

### 2.5 硬件积木：Tiny Register Machine (TRM)

多核的"核"用什么？SystemBau 的软核是 **TRM（Tiny Register Machine，微型寄存器机）**——由 Dr. Ling Liu 与 Niklaus Wirth 发明的极简 FPGA 处理器。

**体系结构（据讲义 + Wirth《Experiments in Computer System Design》补全）**：

- **哈佛结构（Harvard architecture）**：指令存储器与数据存储器物理分离；
- **两级流水线**：取指（IF）→ 执行（EX）；
- 数据存储器：$$d \times 512/256$$ 个 32 位字（Xilinx / Lattice 板分别取 512/256）；
- 程序存储器：$$i \times 1024/256$$ 条 18/16 位指令；
- 寄存器堆：**$$2 \times 8$$ 个 32 位寄存器**，其中 7 个通用寄存器（GPR）、1 个寄存器 $$H$$ 专存乘积的高 32 位，另有 4 个条件寄存器 $$C, N, V, Z$$（进位/负/溢出/零）；
- **无缓存（no caches）**、无 MMU——数据流应用里每个 cell 私有内存，不需要缓存一致性，缓存省掉正好。

**指令集（机器语言）**：18/16 位定长指令，三类（编码位图按讲义恢复）：

| 类型 | 功能 | 位域（18 位，位 17..0） | 说明 |
|---|---|---|---|
| (a) 寄存器运算 | 算术/逻辑 | `op(4) Rd(3) 0 imm(10)` 或 `op(4) Rd(3) 1 <子类型> Rs(3)` | 立即数零扩展；寄存器操作数模式 |
| (b) 装载/存储 | load/store | `op(4) Rd(3) [1] off(8) Rs(3)` | 偏移零扩展（地址 = Rs + off） |
| (c) 分支 | 跳转 | `1110 cond(4) off(10)`（条件分支，偏移符号扩展）；`1111 off(14)`（Branch-and-Link） | 条件：$$C/N/V/Z$$ 的布尔组合 |

**TRM 变体**：

- **FTRM**：带浮点单元（FPU）；
- **VTRM**（Dan Tecu 硕士论文）：带向量处理单元，支持 $$8 \times 8$$ 字寄存器，可配或不配 FPU；
- **可软件配置指令宽度**（Stefan Koster, 2015）：14/16/18/20/22 位可调。

**资源成本**（讲义实验数据，Lattice iCE40 HX4K，7680 个逻辑单元）：

- 一个 TRM 约占总逻辑单元的 **22%**（LBs）、块 RAM 的 **10%**；
- 一个 FIFO 约 **1%**（LBs）+ **7%**（BRAMs）。

因此"多少核"取决于 FPGA：讲义实测 Virtex-5 LX50T 可放 **30** 个 TRM（逻辑利用率 96%），Virtex-6 可放大到 **500** 个——核是"便宜量又足"的积木，瓶颈在互连布线，这正是 NoC/定制互连成为核心设计问题的原因。

---

## 三、算法与实现 (Algorithms & Implementation)

### 3.1 从单处理器到多处理器：动机与实验路线

SystemBau 的演化分两步（讲义 4.1 节）。

**第一步：在既有单核上堆多核**。先有 TRM12——在 FPGA 上放 12 个 TRM 的初代多核实验，两种互连：

- **TRM12 Bus**：12 个核分两列，每列共享一条总线，配出向/入向仲裁器（outbound/inbound arbiter）——这是"总线共享"路线，继承了单总线瓶颈；
- **TRM12 Ring**：6+6 个核排成两个环，环间由网络控制器（$$N_i$$）衔接，配 RS232 收发器、定时器、LCD、LED——这是"环形 NoC"路线。

这两次实验回答了"为什么不能用共享总线堆多核"：总线仲裁是全局串行点，核越多仲裁争用越剧烈。TRM 本身也暴露出"通用核"的浪费——大量信号处理只需乘加，用通用 ALU 跑纯属浪费逻辑与功耗。**结论：通用多核不是终点，异构 + 定制互连才是。**

### 3.2 Active Cells 编程模型：cell 与 net

**传统 HW/SW 协同设计（HW/SW co-design）** 把系统切成两块：程序用 C/C++ 跑在微控制器上，系统专用硬件用 HDL 描述、综合进 FPGA，两套工具链（编译 + 综合）分别维护。**Active Cells 的愿景是把两者统一成一个模型**：

> **系统 = 一个高层程序（One Program）→ 一个工具链（One Toolchain）→ 一个可编程硬件（FPGA）**。

**定义（cell）**：一个 cell 是"一个正在运行的隔离进程的作用域与环境"，包含：
- **集成控制线程（integrated control thread）**：一段顺序执行逻辑（跑在 TRM 软核上）或一个预置计算单元（engine）；
- **通信端口（communication ports）**：非类型化的入/出端口，经 FIFO 与外界交换令牌。

**定义（net / cellnet）**：通信 cell 组成的网络，cell 之间用**通道（channel）**（即 FIFO）连接。可层次化组合：一个 cellnet 可以当作一个大 cell 再用（见 3.3）。

**三个原语（消息传递的核心，见 4.1 全表）**：

- 阻塞接收：`x << p`——从端口 $$p$$ 取一个令牌存入 $$x$$，空则阻塞；
- 异步发送：`p << expr`——把表达式结果作为令牌送入端口 $$p$$，**不等待接收方就绪**（FIFO 吸收突发，满了才背压）；
- 连接：`CONNECT(a.po, b.pi, depth)`——在端口间建立指定深度（可选）的 FIFO。

`<<` 的方向语义统一为"左侧是目标"：`x << p` 是"从 $$p$$ 流进 $$x$$"（接收），`p << x` 是"$$x$$ 流进 $$p$$"（发送）。

**设计后果（Consequences）**——这是本模型最深刻的地方，与共享内存世界一刀两断：

| 后果 | 消除的系统功能 |
|---|---|
| 无全局内存（No global memory） | 无缓存一致性、无伪共享、无 MMU |
| 无处理器共享（No processor sharing） | 无调度器、无时间片、无上下文切换 |
| 无特定处理器的怪癖（No processor peculiarities） | 程序可移植到任意软核/引擎 |
| 无预定义拓扑（No predefined topology） | NoC 随应用定制，无路由器 |
| 无中断（No interrupts） | 无中断处理、无 ISR、无嵌套优先级 |
| **→ 无操作系统（No operating system）** | 上述五条消掉后，OS 无事可做 |

每一步都对应 2.1.3 推理链中的一个环节：这是"**模型选择消灭问题**"的教科书示范——不是优化 OS 的性能，而是让 OS 变得不必要。

**配置属性（Properties）**：cell 的声明可带属性，同时影响硬件综合与软件代码生成。例如 `{Processor=TRM, FPU, DataMemory=2048, BitWidth=18}` 指示：这个 cell 用 TRM 软核、带 FPU、2048 字数据内存、18 位指令宽度。对应"可配置处理器"：FPU/向量单元/乘法器开关、指令宽度、数据/程序内存容量全部按需综合（讲义"Configurable Processor on PL"界面）。

**引擎（Engine）**：与软核 cell 相对，引擎是**预构建的硬件组件**，实例化即"接线"成电路——如 `Merger`（多入一出的合并器）、`UART 收发`、`I2S 采样`、`PWM`、`RGB`。软核 cell 跑软件逻辑，引擎 cell 是计算单元，二者在同一 net 里地位对等（都是 cell，都经端口通信）。

### 3.3 层次化组合与部署：terminal / non-terminal cellnet

**终端 cellnet（terminal cellnet，部署单元）**：最外层、不再被复用为组件、直接映射为 bitstream 的 cellnet。例（讲义 3.7 节）：

```
Network* = CELLNET
VAR  detector: PitchDetector;  tx: Engines.UartTx;  rx: Engines.UartRx;
     sampler: I2SSampler;      rgb: RGB;
BEGIN
  NEW(detector); NEW(tx{...}); NEW(rx{...}); NEW(rgb); NEW(sampler);
  CONNECT(detector.uartOut, tx.input);            (* 无深度 = 默认 FIFO *)
  CONNECT(rx.output, detector.uartIn, 8);         (* 深度 8 的 FIFO *)
  CONNECT(sampler.output, detector.i2s);
  CONNECT(detector.colorOut, rgb.input, 1);       (* 深度 1 *)
END Network;
```

**非终端 cellnet（非终端）**：可复用组件，带端口与**端口委托（DELEGATE）**——把外层 cellnet 的端口"接到"内部 cell 的端口上，作为整件对外：

```
I2SSampler = CELLNET (output: PORT OUT);
VAR i2s: Engines.I2S; sampler: Engines.Sampler; biasCorrector: Engines.BiasCorrector;
BEGIN
  NEW(i2s); NEW(sampler); NEW(biasCorrector);
  CONNECT(i2s.output, sampler.input);
  CONNECT(sampler.output, biasCorrector.input);
  DELEGATE(output, biasCorrector.output);   (* 把本组件的 output 委托给内部末端 *)
END I2SSampler;
```

**组合性与利用率**：终端 cellnet（如"采样器→调音器"示例）综合后给出设备利用率报告，例如 Lattice iCE40 HX4K-tq144：

| 场景 | ICESTORM_LC（逻辑单元） | ICESTORM_RAM |
|---|---|---|
| PWMTester | 1840 / 7680 = 23% | 3 / 32 = 9% |
| Candle | 1949 / 7680 = 25% | 3 / 32 = 9% |
| Sampler | 2099 / 7680 = 27% | 4 / 32 = 12% |
| Tuner | 4134 / 7680 = 53% | 7 / 32 = 21% |

层次化让"硬件"也能像软件一样**增量组装与复用**：I2SSampler 被 Network 复用，Network 又嵌套其他 cellnet。

### 3.4 混合编译 (Hybrid Compilation)：一个工具链，三种产物

一个 cellnet 程序里混着三种成分，各自走不同的编译路径：

| Code body（代码体） | Role（角色） | Compilation method（编译方法） |
|---|---|---|
| Cell（软核） | 程序逻辑（Program logic） | 软件编译（Software Compilation）→ TRM/ARM 机器码 |
| Cell（引擎） | 计算单元（Computation unit） | 硬件生成（Hardware Generation）→ HDL 例化 |
| Cell Net（网络） | 体系结构（Architecture） | 硬件编译（Hardware Compilation）→ 互连 HDL |

整体流程：**前端（Frontend）** 把 Oberon 家族源模块编译成中间代码；**后端（Backend）** 依赖分析后生成两路输出——HDL 代码（引擎 + 互连，交给 FPGA 厂商工具）与指令代码（TRM 内核 / ARM 内核的机器码），最终合并成 bitstream。

**实现方案的三个演进**（讲义的取舍分析）：

1. **多后端硬编码**（每块目标板一个后端）：简单，但冗余、不灵活、难扩展；
2. **cellnet 解释器后端**（目标板由数据描述）：可扩展、不冗余，但不简单，且**静态配置限制灵活性**；
3. **可执行 + HDL 运行时（Executables + HDL Runtime）**：源程序编译成可执行对象，由"硬件库可执行文件 + 组件库可执行文件"驱动 HDL 运行时生成位流——**可扩展、不冗余、更简单，而且"模拟即执行"**（simulation becomes execution）。讲义最终采用方案 3。

**扩展性：定义组件与平台**。用户可注册自己的硬件组件（Oberon 规范 + Verilog/SystemVerilog 实现，见 4.8）与目标平台（FPGA 器件 + 引脚 + 工具链，见 4.9），再经一个构建命令一键出位流：

```
AcHdlBackend.Build --target="ZyboBoard" -p="Vivado" CRBM.TestCellnet ~
```

### 3.5 应用 → 硬件映射的推理 (Software-to-Hardware Map)

把 2.2 的形式化落地成设计流程，推理链如下：

1. **把应用写成数据流图**：信号/数据流向决定图的拓扑——每个算子是一个 cell（软核或引擎），每条数据依赖是一条带 FIFO 的通道。图几乎总是无环流水线（2.2.4 的吞吐公式直接适用），必要时加反馈环（2.2.2 的不动点语义解释）。
2. **确定 cell 的类型**：逻辑/控制密集的算子 → TRM 软核（软件编译，灵活）；计算密集的算子（乘加、FFT 蝶形、sigmoid）→ 引擎（硬件生成，快）；I/O 边界（UART/I2S/PWM）→ 预置引擎。
3. **映射到器件**：cell 布局 + FIFO 布线，按 2.4 的拓扑分析选互连（SystemBau 用点对点 AXI4 流，省路由器）；用资源报告核对利用率（2.5 的 TRM≈22%、FIFO≈1% 估算核数上限）。
4. **综合出 bitstream**：混合编译（3.4）把软核代码、引擎 HDL、互连 HDL 合成一个位流，一键烧入。
5. **验证**：3.4 方案 3 里"模拟即执行"——同一个可执行对象既能仿真又能上板，缩短验证环路。

**三个案例佐证这条链**（讲义数据，据此整理）：

**案例 1：ECG 心电监护（关注点：资源与功耗）**。12 个 TRM 的流水线（UART→FIFO→波形处理→QRS 检测→HRV 分析→疾病分类→LCD），Virtex-5 LX50T 上：12 TRM、13859 LUT（48%）、52 BRAM（86%）、12 DSP（25%）、**TRM 平均负载 < 5% @116 MHz**——通用核在信号链里几乎闲着，绝大多数工作交给引擎。功耗对比（预配置 TRM12 固定架构 vs Active Cells 动态定制）：

| 方案 | 静态功耗 | 动态功耗 |
|---|---|---|
| 预配置（"TRM12"） | 3.44 W | 0.59 W |
| Active Cells 动态配置 | 0.50 W | 0.58 W |

节省：$$(3.44 - 0.50)/3.44 \approx 86\%$$。**省的是"用不到的通用逻辑"的静态功耗**——这是"为应用定制硬件"最直观的收益。

**案例 2：无创连续血压监护（关注点：开发周期）**。ARM 跑带 GUI 的主机 OS（A2），Zynq PL 跑传感器控制与医疗算法，手环上有传感器与电机。开发周期表：

| 步骤 | 医疗监护 | OCT（全量） |
|---|---|---|
| 软件编译 | 4 s | 2 s |
| 硬件实现 | 20 min | 20 min |
| 流打补丁（全部） | 2 min | — |
| 流打补丁（典型） | 12 s | — |
| 部署 | 11 s | 16 s |

**"改一条数据流边"只需 12 秒**（重新布线/重综合局部），而重新做整个硬件实现要 20 分钟——层次化 + 局部综合是热部署的基础。

**案例 3：OCT（光学相干断层扫描，关注点：性能）**。核心是逐行/逐列的 z 轴处理：非均匀采样（$$\lambda_i \to f_i$$ 重采样）、色散补偿、（逆）FFT。**由引擎主导、数据流驱动**。实测（Zynq 7000 XC7Z020，色散补偿组件）：4 例化的简单 OCT 达 8.3 GFlops、峰值 32 GFlops。性能与资源对照：

| | 医疗监护 | 简单 OCT | OCT | 感知机 ANN |
|---|---|---|---|---|
| 架构 | Spartan 6 | Zynq 7000 | Zynq 7000 | Zynq 7000 |
| 资源 | 28% LUT, 80% BRAM, 24% DSP | 11% LUT, 7% BRAM, 15% DSP | 17% LUT, 22% BRAM, 31% DSP | 83% LUT, 13% BRAM, 21% DSP |
| 时钟 | 58 MHz | 118 MHz | 50 MHz | 147 MHz |
| 输入带宽 | 1.25 Mbit/s | 236 MWords/s | 50 MWords/s | 9.6 Gbit/s |
| 性能 | — | 8.3 GFlops（4 例化） | 4.3 GFlops | 4.9 GFlops |
| 功耗 | ≈ 2 W | ≈ 5 W | ≈ 5 W | 2.1 W |

**案例 4：ANN 感知机（数据流落地的极致）**。一个感知机层被拆成流水：权重输入 → 乘加（InnerProdFlt，LUT 点积）→ 累加 → Sigmoid（LUT 查表 + 定点/小数拆分）。图中每个 "+"/"×" 都是一个引擎 cell，数据从输入端口一路流到输出——**神经网络的每一层都是一条 AXI4 流水线**，这是后来神经网络加速器（TPU/NPU）的雏形思想。

**结论**（讲义 365 页）：Active Cells = 可配置计算的计算模型与工具链。四个收益——**可配置互连 → 简单计算 + 省电**；**嵌入任务引擎 → 高性能**；**混合编译 → 快速开发**；**后端执行 → 灵活的扩展性**。

---

## 四、代码实现 (Code)

### 4.1 消息传递原语总表

`<<` 是唯一的通信操作符，方向语义"左侧为目标"。FIFO 深度与端口宽度在声明/连接处指定。

| 原语 | 语义 | 阻塞性 / 时机 |
|---|---|---|
| `x << p` | 从端口 `p` 接收一个令牌存入变量 `x` | **阻塞**：`p` 的 FIFO 空则等待（2.2.5 背压的消费者侧） |
| `p << expr` | 把表达式 `expr` 的值作为令牌送入端口 `p` | **异步**：不等待接收方就绪；FIFO 满则硬件背压节流 |
| `CONNECT(a.po, b.pi, d)` | 在 `a.po` 与 `b.pi` 之间建立深度 `d` 的 FIFO 通道（`d` 省略取默认） | 编译/综合期，生成一条 AXI4 流 |
| `NEW(c)` | 实例化一个 cell（软核/引擎） | 编译/综合期 |
| `DELEGATE(out, c.out)` | 把外层 cellnet 的端口 `out` 委托给内部 cell `c` 的输出端口 | 编译期，层次化接线 |

`CONNECT` 是数据流图到硬件的"边"，`NEW` 是"顶点"，`DELEGATE` 是"封装"——三个原语完整覆盖了 2.2.1 数据流图的构造。

### 4.2 BernoulliSampler：阻塞接收 + 异步发送（cell 的范式）

来自讲义 4.2 节，是一个 cell 的完整范式：

```oberon
type
  BernoulliSampler* = cell (probIn: port in; valOut: port out);
    (* 声明一个 cell 类型：
       - "port in"/"port out" 声明两个非类型化通信端口；
       - 星号 * 表示导出（对其他模块可见），与 Oberon 模块导出语法一致 *)
var
  r: Random.Generator;   (* 随机数生成器：cell 的私有状态，仅本 cell 可见 *)
  p: real;               (* 最近一次从输入端口收到的概率值 *)
begin
  new(r);                              (* 初始化随机数生成器（cell 的一次性启动代码） *)
  loop                                 (* 无限服务循环：这是 cell 的"控制线程" *)
    p << probIn;                       (* 【阻塞接收】从 probIn 取一个概率 p；
                                          若 probIn 的 FIFO 空，本 cell 在此等待（2.2.5） *)
    valOut << r.Bernoulli(p);          (* 【异步发送】计算伯努利采样结果并送入 valOut；
                                          不等待接收方，FIFO 吸收突发 *)
  end
end BernoulliSampler;
```

**逐行推理**：`loop ... end` 是无条件循环——cell 一旦实例化就永不退出，这与"每 cell 一个控制线程、无进程调度"的模型一致（没有 `exit`/`halt`，cell 生命周期 = 系统生命周期）。`p << probIn` 的**阻塞**是数据流同步的全部：消费者自动跟随生产者节奏，无需锁。`valOut << ...` 的**异步**使生产者不被接收方拖慢（除非 FIFO 满）。这一收一发的节奏，正是 2.2.4 流水线吞吐公式的软件体现。

### 4.3 Controller：用属性定制处理器

cell 属性同时指导硬件综合与软件生成：

```oberon
type
  Controller = cell {Processor=TRM, FPU, DataMemory=2048, BitWidth=18}
                    (in: port in (64); result: port out);
    (* 属性 { ... }：
       Processor=TRM   → 本 cell 实例化为 TRM 软核（软件编译到 TRM 机器码）
       FPU             → 软核带浮点单元（FTRM 变体，2.5 节）
       DataMemory=2048 → 数据存储器 2048 字
       BitWidth=18     → 指令宽度 18 位
       (in: port in (64)) → 输入端口宽度 64 位（每个令牌 64 位） *)
  ...
begin
  (* ... controller action ... *)      (* cell 控制逻辑体，同 4.2 范式 *)
end Controller;
```

**为什么属性是"第一等"的？** 属性同时影响硬件综合（指令宽度、FPU 有无、内存容量）与软件生成（数据宽度、指令编码），让**同一份源码**针对不同资源约束生成不同电路——这是"可配置计算"的编译时体现，对应 2.5 的"可配置处理器"。

### 4.4 Merger：引擎 cell（多入一出）

引擎是预构建电路，cell 声明里用 `{Engine, ...}` 指定：

```oberon
type
  Merger = cell {Engine, inputs=1}
      (ind: array inputs of port in; outd: port out);
    (* {Engine, inputs=1}：本 cell 不是软核，而是例化预构建的"合并器"硬件；
       ind: array inputs of port in → 一组输入端口（数量由属性 inputs 决定） *)
var
  data: longint;          (* 数据缓冲：单字就够，因为引擎流水化搬移 *)
begin
  loop
    for i := 0 to len(in)-1 do      (* len(in) = 输入端口个数 = inputs *)
      data << ind[i];               (* 轮流阻塞接收每个输入（按序） *)
      outd << data;                 (* 转发到唯一输出 *)
    end
  end
end Merger;
```

**语义推理**：Merger 把多个输入流**轮询合流**成一个输出流。`{Engine}` 表示这整段逻辑被**综合成硬件状态机**而非编译成软核指令——对"简单、固定、热路径"的逻辑，引擎省掉取指/译码，延迟从若干时钟降到 1 拍，功耗大幅下降（3.5 案例 1 的 86% 即此）。**软核与引擎的选择本身是硬件/软件权衡**：灵活 vs 快。

### 4.5 Network：终端 Cellnet（部署单元）

```oberon
Network* = CELLNET
  (* 终端 cellnet：直接映射为 bitstream 的部署单元（3.3） *)
VAR
  detector: PitchDetector;      (* 用户 cell：音高检测（含 I2S 采样→偏置校正→流处理） *)
  tx : Engines.UartTx;          (* 预置引擎：UART 发送 *)
  rx: Engines.UartRx;           (* 预置引擎：UART 接收 *)
  sampler: I2SSampler;          (* 复用组件：I2S 采样器（非终端 cellnet，见 4.6） *)
  rgb: RGB;                     (* 预置引擎：RGB LED 驱动 *)
BEGIN
  NEW( detector );              (* 实例化所有 cell（图顶点） *)
  NEW( tx {ClkDivisorWidth=16, InitClkDivisor=434, CtsPortUnused=1});
                                (* UART 时钟分频属性：16 位分频器、初值 434
                                   （434 = 50MHz/(16×115200) 附近的取整），CTS 线不用 *)
  NEW( rx {ClkDivisorWidth=16, InitClkDivisor=434, RtsPortUnused=1});
  NEW( rgb );
  NEW( sampler );
  CONNECT(detector.uartOut, tx.input);        (* 检测结果 → UART 发送 *)
  CONNECT(rx.output, detector.uartIn, 8);     (* 串口输入 → 检测器，深度 8 FIFO *)
  CONNECT(sampler.output, detector.i2s);      (* 采样器 → 检测器 I2S 输入 *)
  CONNECT(detector.colorOut, rgb.input, 1);   (* 检测的颜色结果 → RGB，深度 1 FIFO *)
END Network;
```

**逐行推理**：`NEW` 的顺序与 `CONNECT` 无关——cellnet 的语义是**声明式**的，编译器做依赖分析与布局，程序员只描述"谁连谁"。FIFO 深度是仅有的调度提示：`rx→detector` 深度 8 缓冲串口突发，`detector→rgb` 深度 1（颜色信号节流）。`UartRx` 输出接进 cellnet 内、`UartTx` 输入来自 cellnet 内，但这两者还有**外部物理端口**（芯片引脚），由目标平台规范映射（见 4.9）。

### 4.6 I2SSampler：层次化非终端 Cellnet + 端口委托

```oberon
I2SSampler = CELLNET (output: PORT OUT);
  (* 非终端 cellnet：声明一个对外输出端口 output（可被上层复用） *)
VAR
  i2s: Engines.I2S;                 (* I2S 音频接口引擎（采集串行音频） *)
  sampler: Engines.Sampler;         (* 采样引擎 *)
  biasCorrector: Engines.BiasCorrector;  (* 偏置校正引擎 *)
BEGIN
  NEW( i2s );
  NEW( sampler );
  NEW( biasCorrector );
  CONNECT(i2s.output, sampler.input);          (* I2S → 采样 → 校正：内部三级流水 *)
  CONNECT(sampler.output, biasCorrector.input);
  DELEGATE(output, biasCorrector.output);
    (* 端口委托：把本组件的 output 端口"接到"内部 biasCorrector 的输出端口，
       对外呈现为 I2SSampler 的一个端口——封装成可复用的大 cell *)
END I2SSampler;
```

**层次化 = 数据流图的模块化**。`DELEGATE` 是唯一把"内部"暴露到"外部"的机制，配合 4.5 的 `Network` 复用 `I2SSampler`，得到三层的图：引擎级（I2S/Sampler/校正）→ 组件级（I2SSampler）→ 系统级（Network）。每一层都是 2.2.1 的一个合法数据流图，且外层只是内层的"端口合并"。

### 4.7 SimpleNetwork：一个最小的"加法器"端到端系统

讲义 366 页的"映射到硬件"例子（`Sum` 为累加 cell，源码按语义重建，标注）：

```oberon
SimpleNetwork* = CELLNET
VAR
  sum: Sum;                       (* 累加 cell：把输入累加并回显（重建） *)
  inOut: InOut;                   (* 输入/输出桥接 cell：把串口字符与数据流互转（重建） *)
  tx : Engines.UartTx;
  rx: Engines.UartRx;
BEGIN
  NEW( tx {ClkDivisorWidth=16, InitClkDivisor=434, CtsPortUnused=1});
  NEW( rx {ClkDivisorWidth=16, InitClkDivisor=434, RtsPortUnused=1});
  NEW( sum );
  NEW( inOut );
  CONNECT(rx.output, inOut.uartIn, 8);      (* 串口接收 → inOut，深度 8 *)
  CONNECT(inOut.uartOut, tx.input, 8);      (* inOut → 串口发送，深度 8 *)
  CONNECT(sum.out, inOut.in, 8);            (* 累加结果 → inOut 数据通道 *)
  CONNECT(inOut.out, sum.in, 8);            (* inOut 回送 → sum 输入（构成反馈环，见下） *)
END SimpleNetwork;
```

（据讲义图"rx→fifo→inOut→fifo→sum→fifo→inOut→fifo→tx"与注释重建。）其中 `Sum` 的累加器范式（重建示例）：

```oberon
type
  Sum = cell (in: port in; out: port out);
var
  acc: longint;                       (* 累加器状态：cell 私有内存 *)
begin
  acc := 0;
  loop
    acc := acc + (in <<) ;            (* 阻塞接收一个值并累加（Oberon 读端口表达式） *)
    out << acc;                       (* 异步发送当前累加和 *)
  end
end Sum;
```

**反馈环的处理**：`inOut → sum → inOut` 构成 2.2.2 意义下的有环数据流——`inOut` 从串口收一个值送给 `sum`，`sum` 把累加和送回 `inOut` 显示，构成一个"读-加-显"的对话。这正是有界 FIFO 下必须小心死锁的地方（2.2.5）：此环每个周期恰好消耗并产生 1 个令牌，两段 FIFO（深度 8）任一段都不会同时满，故不卡死。**这一句 CONNECT 顶得上共享内存方案里"锁 + 条件变量 + 生产者/消费者"一整段代码。**

### 4.8 组件规范：用 Oberon 描述 HDL 组件（可扩展性）

用户自定义硬件组件 = Oberon 规范 + Verilog 实现，二者经"名称/端口/属性"绑定：

```oberon
module Gpo;                                  (* 组件规范：General Purpose Output *)
import Hdl := AcHdlBackend;                  (* 硬件后端库（别名 Hdl） *)
var c: Hdl.Engine;                            (* 引擎描述对象 *)
begin
  new(c, "Gpo", "Gpo");                        (* 注册引擎：HDL 模块名 "Gpo" *)
  c.SetDescription("General Purpose Output ...");  (* 描述，供工具/文档使用 *)
  c.SupportedOn("*");                          (* 可在任意器件上综合（可移植） *)
  c.NewProperty("DataWidth", "DW",
               Hdl.NewInteger(32),
               Hdl.IntegerPropertyRangeCheck(1, Hdl.MaxInteger));
      (* 定义参数 DataWidth → Verilog 参数 DW（默认 32，范围检查 [1, MaxInteger]） *)
  c.NewProperty("InitState", "InitState",
               Hdl.NewBinaryValue("0H"), nil);
      (* 定义参数 InitState（默认二进制 0H） *)
  c.SetMainClockInput("aclk");                 (* 主时钟端口 aclk *)
  c.SetMainResetInput("aresetn", Hdl.ActiveLow);  (* 主复位 aresetn，低有效 *)
  c.NewAxisPort("input", "inp", Hdl.In, 8);    (* AXI4 流输入端口：逻辑名 input，硬件名 inp *)
  c.NewExternalHdlPort("gpo", "gpo", Hdl.Out, 8); (* 外部 HDL 端口：接到芯片引脚 *)
  c.NewDependency("Gpo.v", true, false);       (* 依赖文件 Gpo.v（必须，合成时包含） *)
  c.AddPostParamSetter(Hdl.SetPortWidthFromProperty("inp", "DW"));
  c.AddPostParamSetter(Hdl.SetPortWidthFromProperty("gpo", "DW"));
      (* 配置动作：根据属性 DataWidth 动态设置端口位宽（DW → inp/gpo 宽度） *)
  Hdl.hwLibrary.AddComponent(c);               (* 注册进全局硬件库 *)
end Gpo.
```

对应 Verilog 骨架（据讲义 `module Gpo #(parameter DW=8 …)` 补全）：

```verilog
module Gpo
  #(parameter integer DW = 8)          /* 位宽参数，由 Oberon 属性 DataWidth 注入 */
   (input aclk, input aresetn,         /* 主时钟、低有效复位（SetMainClockInput/ResetInput） */
    input [DW-1:0] inp,                /* AXI4 流输入数据（NewAxisPort "inp"） */
    output reg [DW-1:0] gpo);          /* 输出到引脚（NewExternalHdlPort "gpo"） */
  always @(posedge aclk or negedge aresetn)
    if (!aresetn) gpo <= {DW{1'b0}};
    else gpo <= inp;                   /* 直通：输入一拍后输出（可按需改逻辑） */
endmodule
```

**推理**：把"硬件组件"提升为**语言级可注册对象**——描述（文档）、属性（参数）、端口（AXI4/外部）、依赖（源文件）、配置动作（后处理器）都是数据，可被综合工具程序化处理。这是"扩展性"的实现机制：不 hack 工具链，而是给工具链提供稳定的组件协议。

### 4.9 目标平台规范：Basys2Board

平台规范把 cellnet 的**外部端口**映射到**真实芯片引脚**，并给出时钟/复位：

```oberon
module Basys2Board;                          (* 目标平台规范 *)
import Hdl := AcHdlBackend, AcXilinx;
var t: Hdl.TargetDevice;
    pldPart: AcXilinx.PldPart;               (* Xilinx PLD 器件 *)
    ioSetup: Hdl.IoSetup;
    pin: Hdl.IoPin;
begin
  new(pldPart, "XC3S100E-4CP132");          (* FPGA 器件：Spartan-3E XC3S100E *)
  pldPart.SetJtagChainIndex(0);              (* JTAG 链编号 0 *)
  new(t, "Basys2Board", pldPart);            (* 定义目标设备 *)

  new(pin, Hdl.In, "B8", "LVCMOS33");       (* 引脚 B8，3.3V LVCMOS，输入 *)
  t.NewExternalClock(pin, 50000000, 50, 0); (* 外部时钟 50 MHz，占空比 50%，相移 0 *)
  t.SetSystemClock(t.clocks.GetClockByName("ExternalClock0"), 1, 1);
      (* 用该时钟作系统时钟，倍频/分频均为 1 *)
  new(pin, Hdl.In, "G12", "LVCMOS33");
  t.SetSystemReset(pin, true);               (* 该引脚作为系统复位（低有效） *)

  new(ioSetup, "Gpo_0");                     (* 为组件实例 Gpo_0 建 I/O 映射 *)
  ioSetup.NewIoPort("gpo", Hdl.Out, "U16,E19,U19,V19", "LVCMOS33");
      (* 组件输出端口 gpo 映射到 4 个引脚 U16/E19/U19/V19 *)
  t.AddIoSetup(ioSetup);
  Hdl.hwLibrary.AddTarget(t);                (* 注册目标平台 *)
end Basys2Board.
```

**推理**：器件（part）、系统时钟/复位、引脚映射、工具链（build 命令的 `--target`）全部数据化。换一块板 = 换一个平台模块，cellnet 源码零改动——这是"系统 = 高层程序"愿景的最后一块拼图。

### 4.10 读本对照：Oberon 单处理器基线（SystemBau.Oberon）

读本 SystemBau.Oberon 回顾的正是第 9 章的单处理器 Oberon 系统。它提供 Active Cells 的两层语境：**语言**与**"无 OS"哲学**。

**语言语境**：cellnet 程序是 Oberon 家族的扩展（`type`/`var`/`begin`/`module`/`*` 导出/`NEW` 全部沿用）。读本强调 Oberon 的三原则："as simple as possible, not simpler"（Einstein）、严格不要花哨（no bells and whistles）、**用一本书讲清楚整个系统**——Active Cells 把这三条从单处理器搬到了多处理器：cell 就是"微型 Oberon"，`NEW(cell)` 就是 Oberon 的 `NEW`。

**内存映射语境**（读本原表，据此整理为图）——单处理器 Oberon 把"系统区/模块/堆/显存/I/O"全部装进一维地址空间，**没有 MMU、没有用户/特权级**：

```
地址            用途                                  大小
000000H - 0000FFH  系统区（含模块表 module table）      256 B
000100H - 07FFFFH  模块代码区 + 栈                      512 K
080000H - 0E7EFFH  堆（heap，含 GC 管理）               425 K
0E7F00H - 0FFEFFH  视频帧缓冲（framebuffer）            96 K
0FFFC0H - 0FFFFFH  内存映射 I/O（毫秒钟/LED/SPI/PS2…）  64 B
```

"无保护"在单处理器上是务实选择（省 MMU 硬件）；在 SystemBau 上被**结构性地重新发明**——每个 cell 的"私有内存"不是靠 MMU 挡出来的，而是**硬件上就不存在共享地址空间**（2.1.3 推理链）。换句话说：单处理器 Oberon 用"一个程序独享机器"消掉了保护问题；SystemBau 用"N 个 cell 各享一份机器"消掉了共享问题。两条路殊途同归，都导向**没有操作系统**。

**执行模型语境**：读本的核心机制是"`Module.Command [params]` 从任意可见文本执行"——模块是部署单元、命令是入口。cellnet 继承了这个"模块/命令"模型：终端 cellnet 是部署单元，构建命令（`AcHdlBackend.Build ... CRBM.TestCellnet ~`）就是它的"Command"。**从单核到多核，模块化的部署单元哲学没变，变的只是目标从"内存映像"变成了"位流"。**

---

## 五、核心 Takeaway 与延伸阅读 (Takeaways)

### 5.1 核心洞察

1. **多核的困难是共享内存的困难，不是并行的困难**。缓存一致性、伪共享、锁、同步开销全部源于"共享"；SystemBau 用"无全局内存 + 消息传递"从结构上消除它们。共享内存和消息传递在无故障时**表达力等价**（定理 1、2），区别在代价与可预测性（2.1.3）。
2. **消息传递造不出原子寄存器**（定理 3）：允许崩溃时，MP 无法实现线性化寄存器，因为没有"写入即全体可见"的原子切面。这反过来说明 SystemBau 选择的正确性——它从不需要那个切面。
3. **数据流是"确定性 + 可预测性能"的编程模型**：KPN 的最小不动点定理（2.2.2）保证与调度无关的确定性；流水线吞吐由瓶颈级决定（2.2.4），率匹配与背压由 TVALID/TREADY 握手机制化（2.2.5）。
4. **"无 OS"不是不做系统软件，而是让系统软件变成编译器**。调度、同步、内存管理、中断处理全部被"模型选择"吸收：cell 独占核、FIFO 背压代替调度器、私有内存代替 MMU、阻塞接收代替中断。系统构建的重心从"运行时的 OS"转移到"编译时的综合"。
5. **为应用定制硬件是量级级收益**：ECG 案例静态功耗降 86%（去掉用不到的通用逻辑），OCT 达 8.3–32 GFlops，"改一条流 12 秒"热部署，ANN 层直接综合成 AXI4 流水线。定制 vs 通用的取舍由应用的数据流结构决定——**先写图，再选核/引擎，最后布互连**。

### 5.2 开放问题与研究方向

- **规模与布线**：点对点定制互连在核数增长时受布线资源限制（Virtex-5 约 30 TRM，Virtex-6 约 500）。何时必须退回"路由器式 NoC + 网格拓扑"（2.4 的 $$1/\sqrt{N}$$ 规律），何时保持点对点？
- **动态重配置**：实现方案 3 的"流打补丁 12 秒"是局部综合，但完全动态的部分重配置（partial reconfiguration）仍是开放工程（时序、功耗、一致性）。
- **有环数据流的死锁与调试**：KPN 最小不动点理论漂亮，但有界 FIFO + 反馈环的死锁检测、缓冲容量自动定界仍是难题（2.2.5 只给了充分条件）。
- **语言与工具的收敛**：Active Cells 的组件/平台"数据化"（4.8/4.9）预示了"硬件即程序"的方向；与 HLS（高层次综合）、领域专用语言、以及后来神经网络加速器（TPU 的脉动阵列即数据流）的演进同源。
- **异构与共享的混合**：SystemBau 的 Zynq 上 ARM（PS）仍跑 A2 OS、与 PL 的 cellnet 经 AXI4 互连——"共享内存世界"与"消息传递世界"如何优雅共存（语义、内存模型、一致性）没有统一答案。

### 5.3 推荐延伸阅读

- Kahn，*The Semantics of a Simple Language for Parallel Programming*（IFIP 1974）——KPN 最小不动点确定性的原始出处；
- Attiya & Welch，*Distributed Computing: Fundamentals, Simulations, and Advanced Topics*——定理 3（寄存器不可实现）的严谨表述；
- Herlihy & Shavit，*The Art of Multiprocessor Programming*——共享内存同步原语与一致性的完整理论（对应第 6–8 章）；
- Wirth，*Experiments in Computer System Design*（ETH Technical Report 2010）——TRM 与单处理器 Oberon 的第一手资料；
- Dally & Towles，*Principles and Practices of Interconnection Networks*——NoC 拓扑、双分带宽、路由与延迟模型的权威教材；
- Lee & Parks，*Dataflow Process Networks*（Proc. IEEE 1995）——数据流进程网络的形式化综述；
- Dennis，*Data Flow Supercomputers*（Computer 1980）——静态数据流图与点火规则的经典表述。

---

## 六、练习与思考 (Exercises)

**1. 模型对比推导**：把"N 个进程共享一个计数器并做 `FetchAndIncrement`"分别用共享内存（CAS 循环）与消息传递（管理者 cell）实现，估算 N=8 时两者的同步开销比（一致性事务 vs 每操作 2 条消息）。**提示**：用 2.1.3 的 $$C_{\text{SM}}$$/$$C_{\text{MP}}$$ 公式；讨论 8 个进程同时自旋时的总线争用。

**2. 定理 3 的推广**：论证"多读单写寄存器"在单崩溃故障下同样不可用消息传递实现（提示：把读者换成两个、让崩溃的写者把不同消息发给不同读者）。**提示**：不可区分性论证的关键是"读者只能看到它收到的消息"。

**3. KPN 确定性验证**：给出两个进程 $$P_1$$：读入流 $$a$$，每个令牌转发两遍；$$P_2$$：读入流 $$b$$，把相邻两个令牌求和输出。写出方程组并求其最小不动点的前几个前缀，验证不同调度顺序下输出前缀一致。**提示**：先写出单调性验证，再用 2.2.2 的 $$\Phi^{k}(\bot)$$ 迭代。

**4. 流水线设计**：一条 4 级流水线，服务时间 $$t = (3, 5, 2, 4)$$。求吞吐量、延迟；若把第 2 级拆成两段 (2,3)，新吞吐与延迟是多少？**提示**：$$\tau = \max t_i$$，$$T_{\text{lat}} = \sum t_i$$。

**5. NoC 数值**：N=64 节点，比较总线、双向环、8×8 网格在均匀流量下的平均跳数、双分带宽、每节点吞吐上限（设每链路带宽 1 GWords/s）。**提示**：$$H_{\text{ring}}=N/4$$，$$H_{\text{mesh}}=\tfrac{2}{3}\sqrt{N}$$，$$\lambda \le 2B_b/N$$。

**6. 背压与死锁**：给 4.7 的 SimpleNetwork 反馈环画一个"缓冲占用随周期数"的表格，论证深度 8 的 FIFO 为何不会死锁；若把两段 FIFO 深度都改成 0（无缓冲直连），环上还会推进吗？**提示**：每周期每环消耗/产生各 1 令牌，总占用守恒。

**7. 上机（若环境允许）**：用讲义描述的 cell 语言，写一个 `PitchDetector` 的 cellnet 变体：输入 8 个采样的均值滤波 + 阈值比较，输出 0/1 方波。**提示**：均值滤波用滑动窗口 cell（`window << x; out << (acc/8)`），注意 2.2.4 的吞吐匹配与 FIFO 深度。

**8. 综合讨论**：把 3.5 案例 1（ECG）的 86% 静态功耗节省拆成两部分——"去掉用不到的通用逻辑"与"定制互连省掉总线仲裁"，各占多少？如果你在共享内存多核上做同样的 ECG 应用，性能与功耗分别会怎样？**提示**：从 2.1.3 的一致性流量与 2.5 的资源占比入手。

<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="ch09_自研单处理器RISC.md">← 第9章 自研单处理器系统：RISC 与 Project Oberon</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div></div>
</div>
