# 术语表 (Glossary)

> 全书术语唯一真源。各章翻译必须与本表保持一致：中文术语 (English) 首次出现时中英对照，之后可只用中文。

## 系统基础与体系结构

| English | 中文 | 说明 |
|---|---|---|
| system construction | 系统构建 | 课程名 |
| bare metal programming | 裸机编程 | 无操作系统直接操作硬件 |
| kernel | 内核 | |
| boot / bootstrapping | 启动 / 引导 | |
| system startup | 系统启动 | |
| cross-development | 交叉开发 | |
| cross compiler | 交叉编译器 | |
| linker / linking | 链接器 / 链接 | |
| target platform | 目标平台 | |
| host platform | 宿主平台 | |
| instruction set / ISA | 指令集 / 指令集体系结构 | |
| RISC (reduced instruction set) | RISC（精简指令集） | |
| processor mode | 处理器模式 | 如用户态/内核态 |
| supervisor mode | 特权模式 | |
| user mode | 用户模式 | |
| register | 寄存器 | |
| stack frame | 栈帧 | |
| trap / exception / interrupt | 陷阱 / 异常 / 中断 | |
| interrupt handler / ISR | 中断处理程序 | |
| memory management unit (MMU) | 内存管理单元 | |
| translation lookaside buffer (TLB) | 旁路转换缓冲（TLB） | |
| virtual memory | 虚拟内存 | |
| cache / cache coherence | 缓存 / 缓存一致性 | |
| pipeline | 流水线 | |
| FPGA | 现场可编程门阵列（FPGA） | |
| SoC (system-on-chip) | 片上系统 | |
| single-processor / multiprocessor | 单处理器 / 多处理器 | |
| symmetric multiprocessing (SMP) | 对称多处理（SMP） | |
| heterogeneous | 异构的 | |

## 操作系统与并发

| English | 中文 | 说明 |
|---|---|---|
| module | 模块 | Oberon 等语言的基本编译单元 |
| command | 命令 | |
| process / thread | 进程 / 线程 | |
| scheduler / scheduling | 调度器 / 调度 | |
| context switch | 上下文切换 | |
| reentrancy | 可重入性 | |
| concurrency | 并发 | |
| parallelism | 并行 | |
| lock | 锁 | |
| mutex | 互斥量 | |
| spinlock | 自旋锁 | |
| lock-free | 无锁 | |
| wait-free | 无等待 | |
| progress guarantee | 进度保证 | |
| obstruction-free | 无阻塞 | |
| compare-and-swap (CAS) | 比较并交换（CAS） | |
| linearizability | 线性化 | |
| memory model | 内存模型 | |
| critical section | 临界区 | |
| deadlock / livelock | 死锁 / 活锁 | |
| atomic operation | 原子操作 | |
| memory barrier / fence | 内存屏障 | |

## 底层设备与硬件接口

| English | 中文 | 说明 |
|---|---|---|
| UART | UART（通用异步收发） | |
| serial connection | 串行连接 | |
| SPI | SPI 接口 | |
| GPIO | 通用输入输出（GPIO） | |
| MMC / SD card | MMC / SD 卡 | |
| bit banging | 位操作模拟（bit-banging） | |
| register map | 寄存器映射 | |
| memory-mapped I/O | 内存映射 I/O | |
| peripheral | 外设 | |
| watchdog | 看门狗 | |
| device driver | 设备驱动 | |
| DMA | 直接内存访问（DMA） | |

## 语言与工具

| English | 中文 | 说明 |
|---|---|---|
| Oberon | Oberon | 编程语言，保留英文 |
| Active Oberon / A2 | Active Oberon / A2 | 保留英文 |
| Modula-2 | Modula-2 | 保留英文 |
| Pascal | Pascal | 保留英文 |
| type guard / type test | 类型守卫 / 类型测试 | |
| strongly typed | 强类型 | |
| separate compilation | 独立编译 | |
| pseudo-module SYSTEM | 伪模块 SYSTEM | |
| garbage collection | 垃圾回收 | |
| self-hosting | 自举（self-hosting） | |
| toolchain | 工具链 | |
| linker script | 链接脚本 | |
| symbol table | 符号表 | |

## 并发理论（数学）

| English | 中文 | 说明 |
|---|---|---|
| sequential consistency | 顺序一致性 | |
| happens-before | happens-before 关系 | |
| total order / partial order | 全序 / 偏序 | |
| mutual exclusion | 互斥 | |
| consensus | 共识 | |
| FLP impossibility | FLP 不可能性 | |
| memory latency / bandwidth | 内存延迟 / 带宽 | |
| cache line | 缓存行 | |
| false sharing | 伪共享 | |
| granularity | 粒度 | |
| fault tolerance | 容错 | |
| recovery / rollback | 恢复 / 回滚 | |
| dataflow | 数据流 | |
| message passing | 消息传递 | |
| actor model | 角色模型 | |

## 网络与通信

| English | 中文 | 说明 |
|---|---|---|
| Ethernet | 以太网 | |
| packet | 数据包 | |
| protocol | 协议 | |
| latency / throughput | 延迟 / 吞吐量 | |
| router / switch | 路由器 / 交换机 | |
| NoC (network-on-chip) | 片上网络（NoC） | |
