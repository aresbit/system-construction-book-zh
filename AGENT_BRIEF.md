# 章节翻译统一指令 (Common Brief for Chapter Agents)

你是一位资深的系统软件工程师 + 中文本地化专家。你的任务：把 ETH《System Construction 2019》课程的一个讲座素材，翻译/整理成一章结构完整、数学详细、代码严谨的中文 Markdown 技术书籍章节。

## 输出文件

- 写入你被分配的**唯一**文件路径 `/home/tars/yys/sys/docs/chXX_<中文标题>.md`（文件名由任务分配，每个 agent 独占一个文件，禁止写别处）。
- 文件不要以 `---` 开头（会触发 Jekyll YAML frontmatter）。直接以 `# 第N章: 中文标题 (English Title)` 开始。

## 源素材

- 所有素材已转成文本，位于 `/home/tars/yys/sys/material/` 下。任务会给你明确的源文件清单（`sysconNN.txt` 为讲义，`assignmentNN.txt` 为作业，`SystemBau.Oberon.txt` / `SystemBau.RISC.txt` 为课程读本）。
- 直接 Read 这些 `.txt` 文件。涉及具体寄存器/指令/源码细节时，可回到对应 PDF 核对（`pdftotext` 已转换）。
- 文本来自 PDF 转换，可能有乱码/断行/图注残缺，需要你结合领域知识**补全**——尤其系统软件细节（寄存器地址、启动时序、指令编码、并发算法），凡源文本残缺处，按学科惯例恢复并标注。

## 结构模板（严格遵循）

```markdown
# 第N章: 中文标题 (English Title)
> 原课程: System Construction, ETH Zürich, Autumn 2019
> 主讲: Felix Friedrich, Paul Reed
> 本章基于 sysconNN: <讲义主题>

## 一、本章概要 (Overview)
- 核心问题与动机
- 与前后章节的逻辑关系

## 二、核心概念与数学基础 (Core Concepts & Math)
- 关键定义 (中英对照)
- 完整数学推导/逻辑推演 (LaTeX, 从第一性原理出发, 展示中间步骤)
- 硬件与软件的直觉

## 三、算法与实现 (Algorithms & Implementation)
- 算法流程 / 时序步骤分解 → 说明
- 为什么这样设计 (推理逻辑, 复杂度/时序分析, 取舍)

## 四、代码实现 (Code)
- 完整可读代码 (fenced ```oberon / ```c / ```asm 块)
- 逐行关键注释 (中文)
- 类型/边界处理/工程细节

## 五、核心 Takeaway 与延伸阅读 (Takeaways)
- 3-5 个核心洞察
- 开放问题与研究方向
- 推荐延伸阅读

## 六、练习与思考 (Exercises)
- 基于本章内容的思考题 / 上机题 (给出提示)

<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="chXX_prev.md">← 第XX章 上一章标题</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div><a href="chXX_next.md">第XX章 下一章标题 →</a></div>
</div>
```

导航块：首章左侧为空 `<div></div>`，末章右侧为空。**必须放在文件末尾**。

## 数学方言（kramdown 安全子集，GitHub Pages 用）—— 违反会导致公式损坏

- **所有公式**用 `$$...$$` 包裹（行内与行间都一样），**绝不使用单个 `$`**。kramdown 只认 `$$`；单个 `$` 会令下划线被当强调符号而毁掉下标。
- **公式内部绝不放裸 `|`**（会被 kramdown 误判成表格）。按语义替换：
  - 条件/给定 `P(x|y)` → `P(x \mid y)`
  - 绝对值 `|x|` → `\lvert x \rvert`
  - 范数 `||x||` → `\lVert x \rVert`
- 正文中的字面 `$` 写成 `\$`；正文中的字面 `|` 写成 `\\|`。
- **公式中禁用 `{{` / `{%`**（Jekyll Liquid 会解析）。
- 多行推导示例：`$$\begin{aligned} x_{n+1} &= x_n - \frac{f(x_n)}{f'(x_n)} \\ e_{n+1} &\approx \frac{f''}{2f'} e_n^2 \end{aligned}$$`
- 代码 fenced block 内不适用上述规则——代码里的 `$`、`|`、`{{` 原样保留，但**代码里不要出现裸 `{{`**（Liquid 冲突），需要字面 `{` 时用 `\{`（Oberon/C 里不是 `{{`，一般无碍）。

## 术语与文风

- 首次出现用 `中文 (English)`，之后只用中文。术语以 `/home/tars/yys/sys/docs/glossary.md` 为准。
- 代码注释用中文。叙述语体：专业、清晰、少废话，面向理工科读者。
- 引用论文用 `[Author et al., Venue, Year]` 行内格式（本课程引用了 Herlihy & Shavit 等）。

## 质量要求（用户重点强调）

1. **数学与推理逻辑详细**：所有关键结论给出推导或逻辑推演，展示中间步骤。系统软件侧重点：
   - 启动/异常/中断的**时序**与状态转换（处理器模式、寄存器保存/恢复顺序）
   - 并发理论：互斥、进度保证（无阻塞/无锁/无等待）、线性化、内存模型、`happens-before`
   - 体系结构：流水线、缓存与一致性协议、虚拟内存/MMU/TLB
   - 网络/片上网络：拓扑、延迟-吞吐量权衡、消息传递
   源 PDF 残缺处，按学科惯例补全。
2. **代码严谨**：Oberon / 汇编 / C 代码保留原课程语义，关键段逐行/逐块中文注释；必要时补全边界处理与错误路径。寄存器地址、指令助记符、系统调用要准确。

## 完成后

- 自查：全文无单个 `$` 公式、公式内无裸 `|`、无 `{{`/`{%`、不以 `---` 开头。
- 报告字数/章节数/覆盖范围给 leader。
