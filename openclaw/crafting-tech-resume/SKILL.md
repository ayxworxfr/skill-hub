---
name: crafting-tech-resume
description: >-
  Crafts and polishes Chinese tech resumes for backend and AI engineering roles.
  Enforces scannable resume tone (not blog), cohesive whole-section rewrites
  instead of bolted-on bullets, selective professional terminology, verifiable
  metrics, final-state wording, and tight formatting without parenthetical clutter.
  USE WHEN user says 写简历、润色简历、完善自我评价、加项目经历、优化简历、
  简历太一般、一体成文、tech resume, or asks to turn project notes or a repo into
  resume bullets. Do not use for blog posts, cover-letter prose, generic docs,
  or non-resume writing.
---

# Crafting Tech Resume

## Core Principle

简历是**扫读仪器**，不是叙事博客，也不是讲解稿。每句话只回答三问之一：你是谁、你做成过什么、结果能否核对。

审美默认：

1. **一体成文**：任何增补、润色都必须重写相关段落为整体，禁止在旧文末尾拼接新子弹
2. **专业术语润色**：用有含金量的术语提升辨识度，但受配额约束；不是堆砌名词
3. **终态 > 演进史**：写「现在具备什么」，不写「从 A 改造成 B」
4. **材料是证据不是结论**：README / 旧简历 / 设计长文 / 口述都要过判断，不照抄
5. **版式干净**：短句、少修饰；正文避免括号与解释性夹注；标点统一

## 子模式判定

| 用户信号 | 子模式 | 加载 |
|---|---|---|
| 润色 / 优化整份或自我评价+技能+项目 | **rewrite** | [section-templates.md](references/section-templates.md) + [term-policy.md](references/term-policy.md) + [anti-patterns.md](references/anti-patterns.md) |
| 加一条项目 / 把仓库或口述写成项目经历 | **add-project** | 同上；先摸清真实能力再落笔 |
| 审现有简历 / 太一般 / 术语太多 / 像博客 / 太啰嗦 | **audit** | [anti-patterns.md](references/anti-patterns.md) + [term-policy.md](references/term-policy.md)；先给问题清单再改 |

不确定时走 **rewrite**。

## 强制流程

### 1. 锁定目标岗与素材

- 列出投递方向：AI / Go 后端 / 双投
- 列出可用素材：旧简历路径、口述要点、相关仓库路径
- 缺年限 / 语言归属 / 关键数字口径 → **先问用户**，不猜、不写「推断」进正文

### 2. 抽信号（add-project / 有仓库时必做）

- 扫模块目录与 README，只提取**真实存在的能力**
- 列出 5-8 条候选亮点 → 压成 3-5 条「主要工作」
- 丢弃营销句、设计长文里的讲解性段落

### 3. 整段重写为整体

对照 [section-templates.md](references/section-templates.md)：

- 改自我评价 → 重写整段自我评价
- 改某个项目 → 重写该项目「描述 + 主要工作 + 成果」三块，使新亮点嵌进能力面，而不是多贴两条
- 描述、工作、成果信息分工，禁止三处讲同一件事

### 4. 术语润色与配额

按 [term-policy.md](references/term-policy.md) 执行：

- 先定能力面，再选术语点缀；禁止先堆术语再补句子
- 自我评价英文术语 ≤ 6；单条主要工作 ≤ 3
- 保留高信号词；砍实现细节与代码符号

### 5. 反模式与版式清扫

对照 [anti-patterns.md](references/anti-patterns.md) 删除：

- 博客修辞、讲解腔、投递旁白、演进叙事
- 拼接堆砌、括号夹注、啰嗦从句
- 虚高百分比、职责 / 实现 / 成果三重复

### 6. 排序与交付

- 双投：按目标岗重排项目，不重写人格
- 直接改用户指定文件；无路径则输出完整可粘贴文本
- 交付前通读改动段落：是否像一篇完整简历条文，而不是补丁列表
- 过一遍下方「禁止输出」表

## 术语原则（摘要）

完整表见 [term-policy.md](references/term-policy.md)。主文件只记四条：

1. 能证明「做过这类系统」→ 留
2. 删了句子变空 → 留
3. 同段已挤 → 优先留更稀缺的那个
4. 术语服务于句子，句子不服务于术语清单

## 禁止输出

| 禁止 | 替代动作 |
|---|---|
| 博客腔 / 讲解腔 / 「不是…而是…」/ 面试旁白 | 改成事实句：做成什么、约束是什么、结果是什么 |
| 在旧项目条文末尾硬拼新亮点 | 重写该项目描述与工作条目，使新能力进入同一能力面 |
| 「从 A 架构演进为 B」 | 写终态能力与模块边界 |
| 括号夹注、引号解释、破折号旁白 | 拆成短句或删掉附属说明 |
| 虚高准确率 / 无口径「提升 XX%」 | 删除，或换成用户确认过的前后对比 |
| 把 README / 设计长文卖点搬进简历 | 只保留真实模块与工程机制 |
| 「其余保持不变」却改了结构 | 输出完整相关段落，或列出未改章节名 |
| 「应该没问题 / 大致专业了」 | 按反模式表逐项勾掉后再交付 |

## 输出骨架

```text
# 自我评价
...

# 专业技能
- ...

# 项目经历

## <项目名>
技术栈：...

项目描述：...

主要工作：
1. ...
2. ...

项目成果：
1. ...
2. ...
```

子模式差异：

- **rewrite**：输出整份或完整重写的目标区间；禁止只给「新增几条」补丁
- **add-project**：新增一条完整 `## 项目`；若同时改自我评价，自我评价也整段重写
- **audit**：先输出「问题清单（≤8 条）」，再输出修改后完整段落；未改章节标明「未改」
