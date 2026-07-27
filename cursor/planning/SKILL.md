---
name: planning
description: Plans coding solutions, multi-step feature decomposition, and third-party library selection. Use when the user asks for "plan"/"方案"/"设计"/"思路"/"选型"/"取舍"/"几种做法", says "don't write code yet"/"先别写代码"/"先想清楚", requests multi-file refactor decomposition, or wants to add/replace a library. Skip for:direct implementation requests, single-file edits, debugging, or code review.
---

# Planning（编程方案规划）

## 设计理念

规划 = 写代码前把"做什么/为什么/怎么做/怎么验证"想清楚，产出 building skill 能直接消费的执行卡。

几条贯穿全程的判断：

- **先挖真实意图，别急着列方案**：把用户原话翻译成"当 X，用户想做 Y，以便 Z"这种 Job-to-be-Done，想清楚表面要求和背后目标的区别，再动手设计。
- **每条判断都要有出处**：项目事实要能指向具体文件/函数，不是凭"最佳实践一般这样做"这类空话——防止方案建立在幻觉出来的项目现状上。
- **影响推荐结论的变量必须问清楚，不能靠假设绕过**：判断标准是这个变量取不同值时推荐会不会变，会变的必须问用户或者从项目事实里找到证据，不会变的才可以标"假设"往下走。
- **给 ≥2 个候选，拿 Decision Drivers 打分**，不是"看感觉哪个更优雅"——权衡要摆到台面上，不能靠主观感觉。
- **划清影响范围和 diff 预算**：局部/跨模块/公开接口分清楚，改公开接口要先 grep 调用方；diff 预算（行数 + 文件数量级）防的是后续实现擅自扩大范围或者过度设计。
- **失败模式想在写代码之前**：假设方案已经写完，最可能哪里出 bug？至少想出 3 条具体场景（不是"可能有 bug"这种空话），每条配一个可执行的验证方式，高风险的直接对应一个 RED 测试。
- **结构改和行为改分开规划**（Tidy First）：设计卡级别要把"改结构"和"改行为"的顺序讲清楚，交给 building 分开 commit。

## 1. 决策框架

### 1.1 子模式判定

| 用户信号 | 子模式 | reference |
|---|---|---|
| 做方案/几种做法/怎么设计/选哪个/取舍/技术选型（非依赖） | design | [solution-design.md](references/solution-design.md) |
| 跨多文件/分阶段/大特性拆解/重构迁移/长链路改造 | large | [large-feature-delivery.md](references/large-feature-delivery.md) |
| 找三方库/SDK/npm/PyPI/Maven/Cargo 包/替换依赖 | deps | [dependency-selection.md](references/dependency-selection.md) |
| 直接实现/单文件改动 | 转 [building](../building/SKILL.md) | — |
| 报错/异常/根因排查 | 转 [debugging](../debugging/SKILL.md) | — |
| 代码审查 | 转 [reviewing-code](../reviewing-code/SKILL.md) | — |

不确定按 design 走，命中关键词再升级。[clarifying-questions.md](references/clarifying-questions.md)/[code-quality.md](references/code-quality.md)/[failure-modes.md](references/failure-modes.md) 是按需展开的深度参考，不是每次必读——主文件已给最小可用版本，规模到方案卡以上或主文件版本判断不了时才展开；deps 自有硬阻断 + 采用证据判断流程，见 [dependency-selection.md](references/dependency-selection.md)。

### 1.2 档位与落盘

| 档位 | 适用 | 必备字段（在上一档基础上累加） | 要不要落盘 |
|---|---|---|---|
| **对齐卡** | 单文件/局部 bug/简单加法 | 意图 + Non-Goals + 命中约束 1-2 项 + 失败模式 + 验证 + 推荐 + 边界 | 否 |
| **方案卡** | 跨文件特性/选型/多步骤 | + 项目事实引用 + 2-3 候选 + Decision Drivers + 影响范围 + diff 预算 + 切片（large） | diff ≤50 行且 ≤3 文件且单次对话能完成 → 否；其他 → 是 |
| **设计卡** | 改公开 API/引入新基础依赖/架构级 | + 调用方 grep 结果 + 结构改-行为改拆分 + 决策记录段 + Open Questions | 是 |

子模式 → 档位：design 按规模选；large 方案卡起步，跨多模块或改公开接口升设计卡（含 Walking Skeleton——跨全栈最薄的端到端可运行切片——作为第一刀）；deps 方案卡但不落盘（结论直接在回复里给）。档位选错的代价：重决策当对齐卡写会漏边界、公开接口踩坑；轻决策当设计卡写是浪费时间没人看。

落盘规则：路径 `docs/astra/<YYYY-MM-DD>-<slug>.md`（目录不存在先建，slug 用 kebab-case）；一个需求一份文档，不拆子目录/不拆多份，后续修订直接编辑原文件；内容用 §4 输出骨架，设计卡含决策记录段；落盘后回复给绝对路径 + 一句话摘要，再交接 building。

## 2. 执行流程

### 2.1 挖真实意图

把用户"想要"翻译成 Job：

```text
当 [场景/触发条件]，
用户想要 [完成的任务/动机]，
以便 [可观察的结果]。
```

主动识别表面要求 vs 背后目标、当前痛点（可推断 + 标记"假设"）、不做会怎样、用户可能没意识到的相邻问题。不要一上来列方案。

### 2.2 收项目事实

grep/read 实际文件，每条事实必须能引用到具体路径：目录结构、模块边界、依赖方向、已有同类实现（grep 关键字/函数名/类名）、历史决策（git log、相关注释）、数据模型、接口契约、错误处理风格、测试方式、用户偏好和禁区。没有项目事实引用不能进入推荐。

改公开接口（设计卡级别）额外要 grep 出调用方（具体文件:行号），并抽样至少 3 个读上下文确认改动影响。

### 2.3 决策驱动变量

进候选对比/切片清单前，先判断哪些变量会改变最终推荐——这个变量取不同值时推荐结论会不会变，会变是 **driver**，必须解决；不变是**边角**，标"假设"即可。driver 能从项目代码/git log/记忆里查到就引用证据、标"待用户否决"，不用问；查不到就用 AskQuestion 问（一次最多 4 题，选项写清楚选它意味着什么）。先查再问，避免重复打扰。选型/large/deps 各自的典型 driver 变量、AskQuestion 反例见 [clarifying-questions.md](references/clarifying-questions.md)（拿不准要不要问时才展开）。

### 2.4 写 Goals / Non-Goals / diff 预算

Goals 是可量化或可观察的成果（不是"提升体验"）；Non-Goals 显式列出本次合理但不做的事（防 AI 越界）；每个 Goal 对应可验证的现象或命令；写清楚输入/输出（数据/接口/文件/UI/命令/副作用）和约束（技术栈/风格/性能/兼容）；标出哪些需要用户拍板。diff 预算（方案卡/设计卡必填）：预期改动文件数和行数量级，触及未列文件时 building 必须停下报告。

### 2.5 识别代码级约束

逐项过性能/并发/可维护/可靠/安全/兼容 6 类，命中项写"约束（具体场景）+ 检查方式（可执行命令/可观察现象）"，不许写"性能要好"这类不可验证的话。对齐卡通常 1-2 项，方案卡列优先级最高的 1-2 项，设计卡完整覆盖。每类的具体检查点见 [code-quality.md](references/code-quality.md)（方案卡以上时才展开）。

### 2.6 子模式展开

按 §1.1 加载对应 reference 并执行：design 发散思路 → 2-3 候选 → Decision Drivers 评分 → 影响范围分类 → 推荐；large 范围收敛 → Walking Skeleton 第一刀 → 垂直切片清单 → 进入/完成条件；deps 联网确认候选真实存在 → 硬阻断淘汰 → 采用证据门槛 → 项目适配 → 接入验证。

设计卡级别额外做结构改/行为改拆分（Tidy First）：结构改（不改行为）和行为改两类，顺序固定为结构改 → 测试 → 行为改 → 测试，各自一次 commit。

### 2.7 失败模式预判

做 code-level pre-mortem：假设 AI 按这个方案写完代码，最可能哪里出 bug？写 ≥3 条具体失败模式（场景 + 原因 + 后果，不是"可能有 bug"这种空话），每条标 High/Medium/Low 并配一个可执行验证项（优先转 RED 测试）。High 级（崩溃/数据丢失/安全漏洞/公开接口破坏）必须有针对性测试。输出失败模式↔验证项表格，没有映射就回这一步补。5 类失败模式清单、示例见 [failure-modes.md](references/failure-modes.md)（想不出够 3 条时才展开）。

### 2.8 收敛推荐

必须说明：推荐哪个方案/切片顺序/候选库；Decision Drivers 评分对比；为什么选它（逐 Driver 解释，不是"分数高"）；为什么不选其他；影响范围（局部/跨模块/公开接口）；diff 预算；调用方 grep 结果（设计卡）；结构改/行为改拆分顺序（设计卡）；下一步实施边界（building 接下来做什么、不做什么，直接当任务契约）；验证计划（具体命令/现象/通过条件，优先 RED 测试）；重评估条件（什么变化时该回头改决策）。信息不足就输出"暂不推荐最终方案"，列还缺什么，不硬拍。

### 2.9 决策记录（仅设计卡）

一段不需要状态流转的轻量决策记录：标题/日期/上下文与问题/Decision Drivers/候选与权衡/决策结果/正负面后果/重评估条件。作用是给未来 AI/人留个"为什么这么做"的小段，几十行内。

### 2.10 落盘

按 §1.2 命中触发条件时，用 Write 工具落盘到 `docs/astra/<YYYY-MM-DD>-<slug>.md`，再交接 building：

```text
设计文档已落盘：<绝对路径>
building skill 开始实施时请以此文件为契约，触及 Non-Goals/超 diff 预算/越切片边界 → 停下回 planning 重评估。
```

## 3. 禁止输出

| 别说 | 改说 |
|---|---|
| "假设：[driver 变量]=X"/"团队偏好不清楚先假设" | AskQuestion 问，或引用项目事实（能查到就不用问） |
| "已有同类实现"不带文件名/"最佳实践是 X"无项目证据 | grep/read，给出文件:函数 |
| "两者都行"/"看团队偏好"/"方案 A 更优雅" | 列 Decision Drivers 评分，逐项打分对比 |
| 改公开接口但"改一下函数签名应该没影响" | grep 调用方逐个列出 |
| 命中落盘条件却"先贴 markdown"/"等会再补文档" | 用 Write 工具落盘到 `docs/astra/...md` |
| 失败模式 <3 条/无验证项/"风险不大"/"应该没问题" | ≥3 条，每条配一个可执行验证 |
| "先做简单版"/"后续可扩展" | 标明对齐卡/Walking Skeleton，写清楚后续切片和重评估条件 |
| "需求不明确所以没法设计" | 用 AskQuestion 问 driver；边角变量才标"假设"出方案 |
| "性能没问题"/"代码质量没问题" | 写代码级约束 + 检查方式 |
| "AI 写的时候自己注意" | 写明确检查项 + 验证命令 + diff 预算 |
| "结构和功能一起改了" | 拆结构改/行为改两类，分别 commit |
| 同一需求拆"设计 + 评估"两份文档 | 合并到同一份 `docs/astra/<date>-<slug>.md` |

## 4. 输出骨架

按档位裁剪，主章节顺序固定：

```markdown
## 意图与边界
- Job-to-be-Done：
- Goals / Non-Goals / 成功标准：

## 决策驱动变量
| 变量 | 类别（driver / 边角） | 取值 | 来源（用户回答 / memory / 项目事实路径 / 假设） |
|---|---|---|---|

## 项目事实
- <文件 / 函数 / 模块 引用>
- 已有同类实现 / 关键约束 / 调用方 grep（设计卡）

## 档位
- 选定：对齐卡 / 方案卡 / 设计卡
- 选档理由：

## diff 预算（方案卡 / 设计卡必填）
- 文件数 / 行数 量级

## 代码级约束（命中项）
- 性能 / 并发 / 可维护 / 可靠 / 安全 / 兼容（按命中写，含约束 + 检查方式）

## 子模式展开
<按 reference：候选对比 / Walking Skeleton + 切片清单 / 依赖评估>

## 结构改 / 行为改拆分（设计卡）
- 结构改 / 行为改 / 顺序：结构改 → 测试 → 行为改 → 测试

## 失败模式与验证
| 失败模式 | 级别 | 验证项（优先 RED 测试） |
|---|---|---|

## 推荐与决策
- 推荐 / Drivers 评分 / 为什么选它（逐 Driver） / 为什么不选其他
- 影响范围 / diff 预算 / 下一步实施边界 / 重评估条件

## 决策记录（仅设计卡）
- 上下文 / Drivers / 决策结果 / 后果 / 重评估条件
```

不能省的核心字段（无论档位）：意图、决策驱动变量、Non-Goals、项目事实引用、命中约束、失败模式与验证、推荐理由、影响范围、下一步实施边界。子模式专属输出（候选对比表/Walking Skeleton 切片清单/依赖评估表）见对应 reference。
