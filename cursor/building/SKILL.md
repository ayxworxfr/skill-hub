---
name: building
description: Implements code changes, writes tests, applies config-driven changes (YAML/JSON/env/feature flag), or runs Tidy First structural cleanup. Use when the user says "implement"/"add"/"write tests"/"补一下"/"改一下"/"按现有风格"/"加个 feature flag"/"先 tidy 一下"/"按计划开做", or asks for ordinary feature work. Skip for:bug debugging, code review, refactor-only, frontend design, git operations, or plan-only requests.
---

# Building（编码执行）

## 设计理念

把"做改动"收敛为可验证交付：消费 planning 的执行卡作为任务契约，先读现有模式再动手，做最小完整实现，用证据（命令 + 结果）证明做完了，不是嘴上说完了。

几条贯穿全程的判断：

- **先读再写**：动手前 grep/read 实际文件，找到现有同类实现、调用方、测试方式，不凭记忆假设项目长什么样。
- **完整实现，不是能跑就行**：任务契约里的关键分支都要覆盖，失败路径要显式处理——happy path only、try-catch 吞错、silent default 都是没做完，不是"做完了但简化了"。
- **不做无谓抽象**：重复 ≥3 处、这组数据业务上有名字、当前有 ≥2 个真实变种，才值得抽象；否则直接写最直白的实现。"为未来扩展"预留的抽象层是负债不是资产，下一个真实需求出现时再加。
- **结构改和行为改分开**（Tidy First）：抽函数/改名/删 dead code 这类不改行为的整理，和真正改行为的实现分成不同 commit，各自能独立验证、独立回退。
- **失败模式先想清楚，High 级先写红测试**：有 planning 给的失败模式表，对应 High 级先写会失败的测试再实现，看到红变绿才算完成对应那一条。
- **验证要有证据**：跑了什么命令、结果是什么，写清楚；说不清楚就是没验证，不能说"应该没问题"。

## 1. 决策路由

### 1.1 是否走 building

| 任务类型 | 走哪 |
|---|---|
| 新增/修改业务逻辑、脚本、工具函数、模块能力 | building |
| 写新测试/为 bug 补回归/为重构建立行为保护 | building |
| 改字段名、模型名、provider、目录、文件格式、构建配置、feature flag | building |
| 在 feature/fix 前做结构整理（抽函数/改名/删 dead code） | building |
| 报错、异常结果、根因排查 | [debugging](../debugging/SKILL.md) |
| 只要方案或架构取舍 | [planning](../planning/SKILL.md) |
| 行为不变的结构整理且跨多文件/大重构 | [refactoring](../refactoring/SKILL.md) |
| 前端 UI/布局/组件设计 | [designing-frontend](../designing-frontend/SKILL.md) |
| 代码审查 | [reviewing-code](../reviewing-code/SKILL.md) |
| 提交、push、PR | [git-safety](../git-safety/SKILL.md) |

### 1.2 子模式

| 用户信号 | 子模式 | reference |
|---|---|---|
| 实现/新增功能/补能力/改业务逻辑/写脚本/工具函数 | feature | （主文件，TDD 时叠加 writing-tests.md） |
| 写测试/加回归/覆盖 X 行为/补单元测试/集成测试 | test | [writing-tests.md](references/writing-tests.md) |
| 改 YAML/JSON/env/feature flag/路径/构建配置/模型/provider | config | [config-changes.md](references/config-changes.md) |
| Tidy 一下/先整理结构/抽函数/改名/删 dead code（不改行为） | tidy | [tidy.md](references/tidy.md) |

一个任务可能跨多个子模式，tidy 必须先于 feature，分别 commit。

改动 ≤10 行、单文件、无逻辑分支变化、无新依赖/接口、不涉及敏感文件或 git 提交——这类小改动可以跳过下面 §2 的完整流程直接做；不确定就按完整流程走。

### 1.3 要不要拆并行

任务契约里有 ≥2 个互相独立、无强依赖的切片/文件/模块，且预期改动 >100 行或 >3 个文件：用 AskQuestion 问一次，选项是"并行（dispatch 到多个子 agent 同时做）"还是"串行"。单文件小改动、单元间有强依赖（B 要等 A 落地）、用户已表态时不用问，直接串行。并行时每个子 agent 拿自己的单元契约独立做，主 agent 负责合并、跑统一验证、按 tidy → feature 顺序提交。

## 2. 执行流程

### 2.1 任务契约

planning 给了执行卡：把 Goals/Non-Goals/diff 预算/项目事实/调用方 grep/失败模式/结构改-行为改顺序当硬约束，不二次设计。没给卡且任务跨多文件或改公开接口：回 planning 补一份再回来。没给卡且是简单任务：自己写清楚目标/非目标/输入输出/diff 预算/验收这五项再动手。

### 2.2 读现有模式

动手前至少看一遍：入口文件和直接调用方、被改逻辑的上下游数据流、相邻测试/配置/类型定义/错误处理方式、项目已有同类实现和命名习惯、依赖来源（package.json/requirements.txt/go.mod 等 lockfile 里确认库真的存在）。

### 2.3 实施

跟随项目现有代码风格和目录结构；删除已失效旧逻辑，不注释保留废代码（保留有意义的现有注释）；不写占位函数/空分支/伪实现；新注释只解释不明显的业务约束或关键判断。

要不要抽象，按顺序问：这段逻辑重复了 ≥3 处吗？这组数据/状态业务上有名字吗？当前有 ≥2 个真实变种吗？——都没命中就维持现状，别抽象；命中了具体抽什么、什么信号提示"抽多了"，以及依赖该接具体还是接抽象、副作用该不该从计算逻辑摘出去，见 [code-craftsmanship.md](references/code-craftsmanship.md)。

函数 >20 行、嵌套 >3 层、参数 >4 个、单文件核心逻辑 >100 行——这些是复杂度信号，先判断是新功能本身复杂（正常，往下切片）还是历史欠账（先走 tidy 子模式清一遍再实现）。

feature 子模式额外要求：覆盖任务契约里的全部关键分支；失败模式表里 High 级先写会失败的测试再写实现；失败路径显式处理，不吞错、不 silent default；边界条件（空、null、空集合、超大、并发、时序）显式处理或显式拒绝；改了公开接口，调用方 grep 出来的每个位置都要验证过。

### 2.4 拆 commit

结构改（tidy 产物，不改 user-visible 行为）和行为改（feature/test/config 产物）分开 commit，顺序固定：结构改 → 跑测试通过 → 行为改 → 跑新测试通过。message 用 `tidy:`/`feat:`/`fix:`/`test:`/`config:` 区分。plan 卡如果指定了顺序，按卡执行。

### 2.5 验证

按 [verifying](../verifying/SKILL.md) 选最小有效验证：失败模式表里 High 级测试现在变绿；相关单元测试/集成测试；lint/typecheck/build；调用方 grep 出来的位置编译/类型检查通过；必要时手动复现或做文件/输出对比。每条验证写清楚跑了什么命令、结果是什么；没法验证的地方写清楚原因和剩余风险，不要略过不提。

## 3. AI 常见反模式

命中任一，说明这段实现没做完，回去改，不算完成（`reviewing-code` 的 `scan_review_signals.py` 按下表编号扫描 diff 候选信号，编号不要改）：

| # | 反模式 | 触发信号 | 怎么改 |
|---|---|---|---|
| R1 | hallucination | import/API/库不存在 | grep lockfile/实际安装确认，找不到就停下问 |
| R2 | silent fake success | happy path only/try-catch 吞错/silent default/return None 掩盖 | 加显式分支处理失败路径，查清楚为什么数据会异常，修根因，不是糊住 |
| R3 | scope creep | 触及 diff 预算外的文件/Non-Goals 里的事 | 停下报告，不擅自扩大范围 |
| R4 | over-engineering | 加"未来扩展点"/提前抽象 | 删掉，等下一个真实需求出现时再加 |
| R5 | inconsistent edit | 改公开接口未同步调用方 | grep 调用方逐个改完验证 |
| R7 | 改测试让代码通过 | 改测试断言以适配新代码 | 反过来：先确认测试断言对，再改代码 |

## 4. 禁止输出

| 别说 | 改说 |
|---|---|
| "先做一个简单版"/"常见场景可以用了" | 交付完整实现，或明确说阻塞在哪，对照验收列出覆盖和未覆盖的路径 |
| "其他保持不变"/"应该没问题" | 列出没改动的范围，给验证命令和实际结果 |
| "结构和功能一起改了" | 拆结构改/行为改两次 commit，先 tidy 再 feature |
| "我直接并行/串行帮你做了" | 按 §1.3 的判断问一次，把选择权交给用户 |
| "AI 自己看着办" | 写明确的检查项和验证命令 |

子模式独有的禁止项见对应 reference 末尾。

## 5. 输出骨架

```markdown
## 子模式
- <feature / test / config / tidy，多选时按出现顺序>

## 任务契约
- 来自执行卡：<对齐卡 / 方案卡 / 设计卡 / 切片 ID>，或自写
- 目标 / 非目标 / 输入 / 输出 / 验收：
- diff 预算：<文件数> / <行数>

## 实施
- 改了什么行为：
- 复用的项目模式：<具体文件:函数>
- 删除 / 适配的旧逻辑：
- 调用方 grep 验证（改公开接口时）：

## 失败模式与测试
- 引用失败模式表：F-1, F-3
- 对应测试 + 现在状态：绿 / 仍红（说明）

## commit 拆分
- 结构改（tidy）：commit 1, 2 ...
- 行为改（feat / fix / config）：commit 3, 4 ...

## 验证
- 已运行：<命令>
- 结果：
- 覆盖路径 / 未验证：

## 残留
- <未验证项 / 越界检测 / 风险；没有就写"无">
```

子模式追加片段：test / config / tidy 各自见对应 reference 末尾"输出片段"，feature 无独立追加。不能省的核心字段：任务契约、实施、验证、残留。
