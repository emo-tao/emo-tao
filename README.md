# 你好，我是 emo-tao 👋

我关注机械设计和工程研究，把读论文、写论文、画图、做设计评审和汇报时反复用到的步骤整理成 **Codex Skills**。

## [工程论文写作与科研绘图](https://github.com/emo-tao/paper-and-figure-skills)

**“方案 B 在所有载荷下的位移都更小。”能这样写进摘要吗？**

| 示例数据 · 载荷与位移 | 结论能写到哪一步？ |
| :---: | :--- |
| [![载荷与位移示例，100 N 时两组数据的大小关系反转](https://raw.githubusercontent.com/emo-tao/paper-and-figure-skills/main/examples/demo-zh.png)](https://github.com/emo-tao/paper-and-figure-skills/tree/main/examples) | 25、50、75 N 时，B 的位移确实更小。到了 **100 N**，B 为 **0.48 mm**，比 A 大 **0.05 mm**。<br><br>我用这组示例数据演示怎样收窄结论、保留反例，并把图画到论文的实际栏宽。<br><br>[跟着案例走一遍](https://github.com/emo-tao/paper-and-figure-skills/tree/main/examples) · [下载数据](https://github.com/emo-tao/paper-and-figure-skills/blob/main/examples/load-displacement.csv) · [查看绘图脚本](https://github.com/emo-tao/paper-and-figure-skills/blob/main/skills/scientific-figure-making/scripts/paper_plot.py) |

**5 个独立 Skill**　[论文构思](https://github.com/emo-tao/paper-and-figure-skills/tree/main/skills/tech-paper-template) · [起草与修改](https://github.com/emo-tao/paper-and-figure-skills/tree/main/skills/paper-writer) · [主图设计](https://github.com/emo-tao/paper-and-figure-skills/tree/main/skills/figure-designer) · [数据绘图](https://github.com/emo-tao/paper-and-figure-skills/tree/main/skills/scientific-figure-making) · [投稿前检查](https://github.com/emo-tao/paper-and-figure-skills/tree/main/skills/pre-submission-reviewer)

另附 [ARS-Codex 3.24.2 稿件检查补丁](https://github.com/emo-tao/paper-and-figure-skills/tree/main/integrations/academic-research-suite)。以上为第三方项目的非商业改编与适配，[原作者、两份参考指南及分项许可](https://github.com/emo-tao/paper-and-figure-skills/blob/main/NOTICE.md)均已列出。

## 设计评审时，哪些问题容易漏掉？

| [dfm-assembly · 装配路径与检修](https://github.com/emo-tao/dfm-assembly) | [dfm-injection-molding · 注塑件审查](https://github.com/emo-tao/dfm-injection-molding) |
| --- | --- |
| [![抽屉移动途中与限位块发生干涉](https://raw.githubusercontent.com/emo-tao/dfm-assembly/main/examples/section.svg)](https://github.com/emo-tao/dfm-assembly) | [![导向槽的名义尺寸与最不利组合](https://raw.githubusercontent.com/emo-tao/dfm-injection-molding/main/examples/section.svg)](https://github.com/emo-tao/dfm-injection-molding) |
| **抽屉两端都放得下，为什么推到一半会卡住？** 沿路径找出干涉区间，调整装配顺序，再检查批头能否退出。 | **槽宽处处为正，型芯就能退出吗？** 比较名义尺寸和公差极限下的投影净距，找出要复核的侧壁。 |
| [抽屉装配示例](https://github.com/emo-tao/dfm-assembly/blob/main/examples/drawer.json) · [路径计算脚本](https://github.com/emo-tao/dfm-assembly/blob/main/scripts/check_path.py) | [导向槽示例](https://github.com/emo-tao/dfm-injection-molding/blob/main/examples/guide-slot.json) · [截面计算脚本](https://github.com/emo-tao/dfm-injection-molding/blob/main/scripts/check_draft.py) |

这两个示例都能用 Python 标准库独立复算。示例采用假设尺寸，分别用长方体直线平移和二维直壁截面筛查风险。实际零件还需要结合三维模型和试装或试模结果判断。

## 做工程汇报，选哪一款？

| [engineering-ppt · 工程评审与技术汇报](https://github.com/emo-tao/engineering-ppt) | [ysu-ppt · 工科汇报助手](https://github.com/emo-tao/ysu-ppt) |
| --- | --- |
| [![工程评审版的封面、方案对比与偏差复核](https://raw.githubusercontent.com/emo-tao/engineering-ppt/main/examples/preview.png)](https://github.com/emo-tao/engineering-ppt) | [![工科汇报版的主图、方案对比与结构演进](https://raw.githubusercontent.com/emo-tao/ysu-ppt/main/examples/preview.png)](https://github.com/emo-tao/ysu-ppt) |
| **方案评审、设计复核、试验汇报**。深青配橙色，无院校标识。用图表解释选型依据、装配偏差和验证计划。 | **课程设计、文献汇报、项目答辩**。蓝白配色，按章节串起问题、方案、计算和结论。 |
| [下载 PowerPoint 空白模板](https://github.com/emo-tao/engineering-ppt/raw/refs/heads/main/assets/engineering.potx) · [设计复核示例](https://github.com/emo-tao/engineering-ppt/blob/main/examples/verification/outline.json) | [课程设计示例](https://github.com/emo-tao/ysu-ppt/blob/main/examples/course/outline.json) · [项目答辩示例](https://github.com/emo-tao/ysu-ppt/blob/main/examples/defense/outline.json) |

两款都提供 16 种可编辑版式。每页讲稿和出处分开写入 PowerPoint 备注。调换页序后，直接从最终文稿导出逐页讲稿。

## 论文阅读、文献管理和桌面任务

| 遇到的问题 | 可以试试 |
| --- | --- |
| 论文说误差降低了 20%，和谁比、在哪些工况下成立？ | [工程论文自适应阅读](https://github.com/emo-tao/engineering-paper-reader) · 回到公式、图表与对照条件，区分原文结论和复算结果 |
| Zotero 能划词翻译，整篇译文却找不到？ | [Zotero 文献工作流](https://github.com/emo-tao/zotero-research-workflow) · 分步检查插件、翻译服务、文件输出和附件关联 |
| 桌面任务显示已完成，交付的文件真的能用吗？ | [DeepSeek Harness 控制](https://github.com/emo-tao/deepseek-harness-control) · 在 Windows 上查看指定会话的进度，核对产物和验收条件 |

各仓库的 README 包含安装方式与示例。欢迎在对应项目的 Issues 里分享可复现的问题，附上脱敏后的输入和预期结果。

## 上游项目与其他常用工具

下表保留 10 个 Skill 的原项目入口。论文写作和绘图的改动见上方合集，原版安装说明和许可见各自仓库。

| 用途 | 原项目 | Skill |
| --- | --- | --- |
| 建模、装配与工程图 | [wzyn20051216 / solidworks-automation-skill](https://github.com/wzyn20051216/solidworks-automation-skill/tree/500c26a64f36498f305079582e447c87417a7dca) | `solidworks-automation` |
| 提取、拆分与合并 PDF | [Anthropic / skills](https://github.com/anthropics/skills/tree/main/skills/pdf) | `pdf` |
| 研究规划、文献综述与审稿 | [Imbad0202 / academic-research-skills-codex](https://github.com/Imbad0202/academic-research-skills-codex/tree/v3.24.2/skills/academic-research-suite) | `academic-research-suite` |
| 检索、筛选与对比论文 | [marciob / skill-research-papers](https://github.com/marciob/skill-research-papers/tree/main/research-papers) | `research-papers` |
| 绘制论文数据图 | [ChenLiu-1996 / figures4papers](https://github.com/ChenLiu-1996/figures4papers/tree/main/scientific-figure-making) | `scientific-figure-making` |
| 示意图复绘、配图、论文写作与投稿检查 | [HKUSTDial / Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills/tree/4bd3fef393e5ffc891c74309a5ef6c5ad3ad12c8/skills) | `drawio-reconstruction`、`figure-designer`、`tech-paper-template`、`paper-writer`、`pre-submission-reviewer` |
