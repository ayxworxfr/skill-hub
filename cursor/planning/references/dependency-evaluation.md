# Evaluation Checklist

deps 子模式的评估维度详解 + 各语言查证命令 + 供应链工具。流程入口和输出模板见 SKILL.md 同级链接的 `dependency-selection.md`。

## 核心原则

Stars 是弱信号，不是质量结论。依赖选型要综合维护活跃度、安全姿态、社区采用、许可证、文档质量和项目适配成本。

## 评估维度

| # | 维度 | 检查什么 | 风险信号 |
|---|---|---|---|
| 1 | 功能匹配 | 是否解决核心需求（不是相邻问题）、覆盖关键边界场景、支持当前语言/框架/运行时 | 功能过窄需拼多个包 / 过度宽泛难裁剪 |
| 2 | 维护活跃度 | 最近 commit/release 时间、release 频率、issue 是否有人回应、changelog 是否清晰 | 12 个月以上无 release 且 issue 堆积；archived/deprecated |
| 3 | 社区和采用 | stars/下载量趋势、被知名项目使用情况、issue 质量 | 只看 stars 不看趋势——曝光≠健康，小众但维护稳定可优于大而废弃的库 |
| 4 | 维护者和治理 | 贡献者数量、是否单维护者、是否有组织/公司支持、贡献指南 | 单维护者+无 release+issue 堆积；maintainer 突然更换无说明 |
| 5 | 安全和供应链 | 已知 CVE、`SECURITY.md`、OpenSSF Scorecard、install/postinstall 脚本是否可疑 | high/critical 漏洞未修；包名与官方不一致疑似 typosquatting |
| 6 | 许可证 | 是否有 LICENSE、是否 OSI 常见许可证（MIT/Apache/BSD 风险低，GPL/AGPL 需结合分发方式评估） | 无 LICENSE 不推荐直接引入；GPL/AGPL 必须提示用户确认 |
| 7 | 工程质量 | 文档/示例是否清楚、测试和 CI、类型支持、semver 是否可信、bundle size | 文档稀薄、API 频繁破坏性变更 |
| 8 | 项目适配 | 是否与已有依赖重复、是否符合当前框架/目录结构、是否需要 adapter、迁移和退出路径 | 强侵入项目架构、无退出路径 |

各语言具体查证命令见下方"各语言查证命令"，跨语言工具见"OpenSSF / 供应链工具"。

## 各语言查证命令

### JavaScript / TypeScript

```bash
npm view <package> version time license dependencies peerDependencies repository
npm view <package> maintainers dist-tags
npm audit
```

辅助页：npm package 页（版本/发布时间/weekly downloads/maintainers）、GitHub repo（stars/issues/PR/release/CI/license）、npm trends（下载趋势）。

### Python

```bash
python -m pip index versions <package>
pip audit
```

辅助页：PyPI（版本/发布时间/Python version/license/project links）、GitHub repo（维护/issue/CI/测试）。

### Java / JVM

- Maven Central 页：版本、发布时间、groupId/artifactId、签名
- GitHub / GitLab：维护和文档
- 安全：OWASP Dependency-Check、Snyk、OSV、deps.dev
- 许可证：pom metadata、LICENSE

### Rust

```bash
cargo audit
cargo tree
```

辅助页：crates.io（版本/downloads/owners/dependencies）、docs.rs（文档生成是否成功）、GitHub（维护和 issue）、RustSec advisory database。

### Go

```bash
go list -m -versions <module>
govulncheck ./...
```

辅助页：pkg.go.dev（文档/import path/版本）、GitHub（维护/release/issues）、OSV。

## OpenSSF / 供应链工具

跨语言通用：

- OpenSSF Scorecard：维护、安全策略、许可证、依赖更新、CI、分支保护等评分
- deps.dev：依赖、漏洞、项目健康信息
- OSV.dev：开源漏洞数据库
- Snyk / Socket.dev / Aikido：安全和供应链风险
- SBOM：CycloneDX、SPDX，用于记录依赖树

## 使用原则

- 工具结果是证据，不是唯一结论。
- 包管理器数据和源码仓库都要看，防止包名仿冒或 fork 混淆。
- 有高风险安全或许可证问题时，总分再高也不能直接推荐。
- 无法运行本地命令时，说明未验证项，不要伪造结果。

## 建议评分

| 维度 | 权重 |
|---|---|
| 功能匹配 | 20 |
| 维护活跃度 | 20 |
| 安全和供应链 | 20 |
| 项目适配 | 15 |
| 社区和采用 | 10 |
| 工程质量 | 10 |
| 许可证 | 5 |

评分只用于辅助决策，不得用单一总分掩盖关键阻断风险（无 LICENSE、未修 critical CVE、archived 等）。
