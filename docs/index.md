# 系统构建：ETH 苏黎世联邦理工学院中译版

> **原课程**：System Construction 2019，ETH Zürich（苏黎世联邦理工学院）
> **主讲**：Felix Friedrich, Paul Reed
> **时间**：2019 年秋季学期（Autumn Semester 2019）
> **本书**：由原课程讲义（slides）与课程读本（SystemBau.Oberon / SystemBau.RISC）翻译整理而成，数学与推理逻辑尽量完整，代码（Oberon / 汇编 / C）在保留原意的基础上补充严谨的逐行注释。

## 课程定位

本课程的目标是：**从零构建自定义系统软件的能力**。不满足于"会调 API"，而是理解背后每一层的真实机制——从指令集、启动序列、异常处理，到内存管理、并发原语、多处理器同步。课程的核心方法是**精读案例**：

1. **嵌入式系统**：基于模型直升机自动驾驶仪的安全关键、容错监控系统
2. **多处理器操作系统**：Active Oberon / A2——为对称多处理器（SMP）设计的通用操作系统
3. **自研单处理器系统**：Project Oberon——在 FPGA 上从逻辑门开始构建的 RISC 处理器 + 图形工作站操作系统与编译器
4. **自研多处理器系统**：SystemBau——异构片上系统（SoC），面向数据流应用的消息传递大规模并行架构

**前置知识**：Systems Programming 与计算机体系结构（栈帧是什么？中断如何工作？虚拟内存的概念？）。参考书：Bryant & O'Hallaron《Computer Systems: A Programmer's Perspective》、Patterson & Hennessy《Computer Organization and Design》。

## 章节目录

| 章节 | 主题 | 素材 |
|---|---|---|
| [ch01](ch01_系统构建导论.md) | 系统构建导论：从 Lilith 到 Oberon | syscon01 |
| [ch02](ch02_交叉开发与Oberon语言.md) | 交叉开发、构建部署与 Oberon 语言 | syscon02 |
| [ch03](ch03_系统启动.md) | 系统启动：从复位到内核 | syscon03 |
| [ch04](ch04_异常与中断.md) | 异常与中断处理 | syscon04 |
| [ch05](ch05_底层设备IO.md) | 底层设备 I/O：MMC、串行与 SPI | syscon05 |
| [ch06](ch06_多处理器操作系统A2.md) | 多处理器操作系统：A2 与 SMP | syscon06 |
| [ch07](ch07_多处理器编程.md) | 多处理器编程：进度保证与同步 | syscon07 |
| [ch08](ch08_无锁内存系统.md) | 无锁内存系统：线性化与内存模型 | syscon08 |
| [ch09](ch09_自研单处理器RISC.md) | 自研单处理器系统：RISC 与 Project Oberon | syscon12 + SystemBau.RISC |
| [ch10](ch10_自研多处理器SystemBau.md) | 自研多处理器系统：SystemBau 与数据流 | syscon13 + SystemBau.Oberon |

## 练习

课程每周三下午有 2 小时上机（assignment01–08, 11），覆盖：裸机 GPIO/串口、MMC 驱动、Oberon 模块、A2 多线程、无锁数据结构等。各章末尾的练习部分对应相应作业，含提示与设计思路。

## 本书特色

- **数学完整**：并发理论（线性化、内存模型、进度保证、一致性）、体系结构（流水线、缓存一致性）、网络（片上网络拓扑）等公式与定义从第一性原理推导。
- **推理详细**：不只给结论，还给出"为什么"——从复位向量到内核主循环的每一条路径、异常处理的时序、锁 vs 无锁的取舍、RISC 指令集与编译器的协同设计。
- **代码严谨**：Oberon / 汇编 / C 示例代码在保留原课程语义的前提下，补充类型、边界处理与逐行注释。

## 延伸资源

- 课程主页：<https://lec.inf.ethz.ch/syscon/2019/>
- Active Oberon / A2：<http://a2.inf.ethz.ch>
- Project Oberon（Wirth）：<http://www.inf.ethz.ch/personal/wirth/ProjectOberon/>
- 编译器构建（Wirth）：<http://www.inf.ethz.ch/personal/wirth/CompilerConstruction/>
- 术语对照：[glossary.md](glossary.md)
