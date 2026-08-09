---
name: crafting-tech-resume
description: >-
  Crafts and polishes Chinese tech resumes for backend and AI engineering roles.
  Enforces scannable resume tone (not blog), high-signal term density, verifiable
  metrics, final-state architecture wording, and a fixed project section structure.
  USE WHEN user says 写简历、润色简历、完善自我评价、加项目经历、优化简历、
  简历太一般、tech resume, or asks to turn project notes or a repo into resume bullets.
  Do not use for blog posts, cover-letter prose, generic docs, or non-resume writing.
---

# Crafting Tech Resume

## Core Principle

简历是**扫读仪器**，不是叙事博客。每句话只回答三问之一：你是谁、你做成过什么、结果能否核对。

审美默认：

1. **终态 > 演进史**：写「现在具备什么」，不写「从 A 改造成 B」
2. **术语有配额**：只留有辨识度的高信号词；实现细节与代码符号移出简历
3. **材料是证据不是结论**：README / 旧简历 / 口述都要过判断，不照抄卖点句
4. **一份稿靠排序双投**：投 AI / Go 用项目顺序解决，不写两套人格化自我评价

## 子模式判定

| 用户信号 | 子模式 | 加载 |
|---|---|---|
| 润色 / 优化整份或自我评价+技能+项目 | **rewrite** | [section-templates.md](references/section-templates.md) + [term-policy.md](references/term-policy.md) + [anti-patterns.md](references/anti-patterns.md) |
| 加一条项目 / 把仓库或口述写成项目经历 | **add-project** | 同上；先摸清真实能力再落笔 |
| 审现有简历 / 太一般 / 术语太多 / 像博客 | **audit** | [anti-patterns.md](references/anti-patterns.md) + [term-policy.md](references/term-policy.md)；先给问题清单再改 |

不确定时走 **rewrite**。

## 强制流程

### 1. 锁定目标岗与素材

- 列出投递方向：AI / Go 后端 / 双投
- 列出可用素材：旧简历路径、口述要点、相关仓库路径
- 缺年限 / 语言归属 / 关键数字口径 → **先问用户**，不猜、不写「推断」进正文

### 2. 抽信号（add-project / 有仓库时必做）

- 扫模块目录与 README，只提取**真实存在的能力**
- 列出 5-8 条候选亮点 → 压成 3-5 条「主要工作」
- 丢弃营销句（转化率、360° 视图、「行业一流」）

### 3. 套固定结构

对照 [section-templates.md](references/section-templates.md) 输出：

- 自我评价：身份句 + 分方向证据段
- 专业技能：按维度一行
- 项目：`技术栈` → `项目描述` → `主要工作` → `项目成果`

### 4. 术语配额

按 [term-policy.md](references/term-policy.md) 执行：

- 自我评价英文术语 ≤ 6；单条主要工作 ≤ 3
- 保留：Clean Architecture、DDD、Tool Loop / Agent Loop、RAG、HITL、Skills、JWT、RBAC、SSE 等
- 砍掉：fail-closed、wrap_external、ActiveRun、bootstrap.Container、能力枚举清单

### 5. 反模式清扫

对照 [anti-patterns.md](references/anti-patterns.md) 删除：

- 博客修辞、投递旁白、演进叙事
- 虚高百分比、无口径「极大提升」
- 职责 / 实现 / 成果三重复

### 6. 排序与交付

- 双投：按目标岗重排项目，不重写人格
- 直接改用户指定文件；无路径则输出完整可粘贴文本
- 交付前过一遍下方「禁止输出」表

## 术语原则（摘要）

完整表见 [term-policy.md](references/term-policy.md)。主文件只记三条：

1. 能证明「做过这类系统」→ 留
2. 删了句子变空 → 留
3. 同段已挤 → 优先留更稀缺的那个（如 HITL 优于再堆一个内部类名）

## 禁止输出

| 禁止 | 替代动作 |
|---|---|
| 博客腔 / 「不是…而是…」/ 面试旁白 | 改成事实句：做成什么、在什么约束下、结果是什么 |
| 「从 A 架构演进为 B」 | 写终态能力与模块边界 |
| 虚高准确率 / 「提升 XX%」无口径 | 删掉，或换成用户确认过的前后对比 |
| 把 README 卖点整段搬进简历 | 只保留真实模块与工程机制 |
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

- **rewrite**：可输出整份或用户指定区间；结构必须符合骨架
- **add-project**：只新增一条 `## 项目`，并说明插入位置（相对哪条之前/之后）
- **audit**：先输出「问题清单（≤8 条）」，再输出修改后文本；未改处标明「未改」
