# skill-hub

个人 Claude Code / Cursor skills 仓库。仓库是唯一编辑入口，本地 skill 目录通过软链接或复制指向这里。

## 目录结构

```text
skill-hub/
  cursor/                 # skill 源码，也是 npx 安装源
    _template/            # 新建 skill 的空白模板，不安装、不链接
    planning/
    building/
    ...
  bin/install.mjs         # npx 复制安装脚本
  scripts/link_skills.py  # 本地软链接管理脚本
  Makefile                # 常用命令入口
```

`bin/install.mjs` 会自动发现 `cursor/` 下所有包含 `SKILL.md` 的目录，不维护安装列表。新增或删除 skill 后无需改脚本。

## 安装（npx）

把 `cursor/` 下的 skill 平铺复制到本地 skill 目录：

```bash
# Claude Code · 用户级 → ~/.claude/skills/<skill>/
npx -y --package=git+https://github.com/ayxworxfr/skill-hub.git skill-hub --force

# Claude Code · 项目级 → <cwd>/.claude/skills/<skill>/
npx -y --package=git+https://github.com/ayxworxfr/skill-hub.git skill-hub --project --force

# Cursor · 用户级 → ~/.cursor/skills/<skill>/
npx -y --package=git+https://github.com/ayxworxfr/skill-hub.git skill-hub --cursor --force

# Cursor · 项目级 → <cwd>/.cursor/skills/<skill>/
npx -y --package=git+https://github.com/ayxworxfr/skill-hub.git skill-hub --cursor --project --force
```

| 参数 | 作用 |
|---|---|
| 默认 | 写入用户级 Claude 目录 |
| `--project` | 改写到当前工作目录 |
| `--cursor` | 改写到 `.cursor/skills/` 而非 `.claude/skills/` |
| `--force` | 覆盖已存在同名 skill 目录（默认遇冲突跳过） |

升级：重跑同一条命令并加 `--force`。

本地克隆仓库后也可以直接复制安装：

```bash
make install          # Claude Code 用户级
make install-cursor   # Cursor 用户级
```

复制安装和软链接二选一；本机开发建议用下面的软链接，改完即时生效。

## 本地开发：软链接同步

仓库维护者建议用软链接，修改 skill 后无需重新安装：

```bash
make link-dry-run   # 预览变更
make link           # 创建/修复 ~/.cursor/skills 和 ~/.claude/skills
make unlink         # 只删除指向本仓库的链接
```

默认处理 `cursor` 和 `claude`，也可以只处理一个：

```bash
make link PLATFORMS=cursor
make link PLATFORMS="cursor claude"
```

自定义 home 目录：

```bash
CURSOR_SKILLS_HOME="$HOME/.cursor/skills" make link PLATFORMS=cursor
CLAUDE_SKILLS_HOME="$HOME/.claude/skills" make link PLATFORMS=claude
```

`make link` 会自动清理指向本仓库、但仓库里已不存在的旧链接；同名真实目录被替换前会备份到 `~/.skill-hub-backups/<timestamp>/`。

Windows 下目录软链接失败时会自动改用 directory junction。

## 推荐搭配

本仓库的 skill 负责通用工作流；复杂需求可以叠加下面两个外部集合。

### superpowers

完整开发方法论：需求发散、写计划、TDD、系统化调试、代码评审、收尾、并行 agent。

```bash
# Claude Code + Cursor
npx skills add obra/superpowers -g -a claude-code -a cursor --skill '*' -y
```

- 通用目录（Cursor 直接读取）：`~/.agents/skills/<skill>/`
- Claude Code 链接：`~/.claude/skills/<skill>`
- 锁文件：`~/.agents/.skill-lock.json`
- 常用 skill：`brainstorming`、`writing-plans`、`executing-plans`、`test-driven-development`、`systematic-debugging`、`verification-before-completion`

> `skills` CLI 会对部分 superpowers skill 标 medium risk；安装前先看 [skills.sh/obra/superpowers](https://skills.sh/obra/superpowers) 的 security review。

如果全局安装后 Claude Code 目录里没有出现链接（`skills` CLI 的已知问题），手动补：

```bash
ln -sfn "$HOME/.agents/skills/<skill>" "$HOME/.claude/skills/<skill>"
```

Cursor 直接读通用目录，不需要额外链接。

### compound-engineering

大需求 SDD 插件，提供 `/ce-*` 系列命令。

```bash
# 首次使用先添加市场
claude plugin marketplace add EveryInc/compound-engineering-plugin
claude plugin install compound-engineering@compound-engineering-plugin
```

- 插件缓存：`~/.claude/plugins/cache/compound-engineering-plugin/compound-engineering/<version>/`
- 市场克隆：`~/.claude/plugins/marketplaces/compound-engineering-plugin/`
- 启用记录：`~/.claude/settings.json` 的 `enabledPlugins`

大需求流程：

```mermaid
flowchart LR
    B["/ce-brainstorm<br/>定做什么"] --> P["/ce-plan<br/>写方案"]
    P --> DR{"/ce-doc-review<br/>方案评审"}
    DR -->|改| P
    DR -->|通过| W["/ce-work<br/>按方案编码"]
    W --> CR{"/ce-code-review<br/>代码评审"}
    CR -->|改| W
    CR -->|通过| C["合入"]
    C --> K["/ce-compound<br/>沉淀经验"]
```

| 步骤 | 用法 |
|---|---|
| 讨论需求 | `/ce-brainstorm <需求描述或 PRD 路径>`，需求已清楚可跳过 |
| 写方案 | `/ce-plan <需求文档路径>` |
| 评审方案 | `/ce-doc-review docs/plans/<文件>.md` |
| 编码 | `/ce-work docs/plans/<文件>.md` |
| 代码评审 | `/ce-code-review`；加 `apply:local` 直接按评审结果改 |
| 沉淀经验 | `/ce-compound`，只在踩坑或原理解被推翻时用 |

### 场景速查

| 场景 | 推荐 Skill | 来源 |
|---|---|---|
| 讨论需求、写方案 | `ce-brainstorm`、`ce-plan` | compound-engineering |
| 方案评审 | `ce-doc-review` | compound-engineering |
| 编码 | `ce-work` | compound-engineering |
| 代码评审 | `ce-code-review` | compound-engineering |
| 修 bug | `ce-debug` | compound-engineering |
| 文档去 AI 腔 | `ce-noslop` | compound-engineering |
| 经验沉淀 | `ce-compound` | compound-engineering |
| 需求发散、TDD、系统化调试 | `brainstorming`、`test-driven-development`、`systematic-debugging` | superpowers |
| 计划、执行、收尾 | `writing-plans`、`executing-plans`、`verification-before-completion` | superpowers |

## 维护约定

1. 新增 skill：在 `cursor/` 下建 `skill-name/SKILL.md`，`make link` 会自动发现。
2. `_template/` 仅作模板，不参与链接和安装。
3. 修改 skill 后直接在仓库提交，本地客户端通过链接实时读取。
4. 不再使用的 skill 直接删目录，再跑一次 `make link` 清理本地旧链接。
