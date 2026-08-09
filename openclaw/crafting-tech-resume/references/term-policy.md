# 术语取舍细则

文首 TOC：

- [1. 判定规则](#1-判定规则)
- [2. 建议保留](#2-建议保留)
- [3. 建议砍掉或改写](#3-建议砍掉或改写)
- [4. 写法示例](#4-写法示例)

## 1. 判定规则

对每个英文 / 专有名词问三问，任一否 → 砍或改中文：

1. 面试官能不能据此判断你做过这类系统？
2. 删掉后这句话是否立刻变空？
3. 同段是否已经有 ≥3 个同类术语？（有则再加会疲劳）

**密度建议**：自我评价整段英文术语 ≤ 6 个；单条「主要工作」≤ 3 个。

## 2. 建议保留

| 领域 | 保留 | 原因 |
|---|---|---|
| 架构 | Clean Architecture、模块化 DDD、依赖注入、Ports & Adapters | 表达设计能力，辨识度高 |
| AI | Tool Loop / Agent Loop、RAG、HITL、Skills、渐进式披露、ChatPipeline | AI 岗核心信号 |
| 后端 | Hertz、JWT、RBAC、SSE、Redis 扇出、OpenTelemetry | 工程落地证据 |
| 安全 | Argon2id、JTI 黑名单 | 比空喊「安全可靠」硬 |
| 栈名 | Go、Python、MySQL、Redis、FastAPI、Docker | 扫读定位用 |

同一概念全文统一一个写法（如全文用 Tool Loop，不要混 Agent Tool Loop / 工具循环三套）。

## 3. 建议砍掉或改写

| 原文 | 问题 | 改写 |
|---|---|---|
| fail-closed / wrap_external / injection-guard | 实现细节，简历刺眼 | 无回调则拒绝执行；外部内容隔离；降低 Prompt 注入风险 |
| prepare → stream / ActiveRun / bootstrap.Container | 代码符号，非能力信号 | 统一编排流水线；本地持有任务；依赖集中注入 |
| thinking / vision / reasoning_effort 清单 | 枚举疲劳 | 按模型能力驱动前端控件 |
| WaitGroup、策略模式（自我评价里） | 颗粒度太细 | 放项目「主要工作」，或面试口述 |
| 「组合优先」「从 A 演进到 B」 | 改造叙事，非终态能力 | 直接写终态：模块化 DDD + 依赖注入 |

## 4. 写法示例

**差**：实现 RunRegistry：进程内 ActiveRun + Redis 扇出，支持多 Worker SSE / HITL / 取消（术语过密）

**好**：多 Worker 运行管理：本地持有任务，经 Redis 扇出状态，支持 SSE 订阅、HITL 与取消（保留 SSE / HITL / Redis，砍内部类名）
