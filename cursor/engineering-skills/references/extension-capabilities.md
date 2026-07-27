# 扩展能力（Scripts / Hooks / Plugins / 其他）

写 skill 不止能写 markdown。用哪种能力、什么时候用，判断已经在主文件 §2.5 的信号表里做完——本文件不重复判断，只讲每种能力"是什么、怎么落地、常踩什么坑"。

## 全景图

```
┌────────────────────────────────────────────────────────────┐
│                       Plugin（容器）                       │
│  bundle 一组扩展，通过 marketplace 安装/分发                │
│  .claude-plugin/plugin.json + marketplace.json             │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐ │
│  │  Skills  │ Commands │  Hooks   │  Agents  │   MCP    │ │
│  │ 知识/流程 │ /xxx 命令│ 生命周期 │ 子 Agent │ 外部接入 │ │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘ │
└────────────────────────────────────────────────────────────┘
                              ↑
                Skills 内部还能用：
                - scripts/   可执行脚本（deterministic）
                - references/ 按需加载文档
                - assets/    模板/静态资源
                - 动态注入   skill 里写 !`cmd` 内联命令输出
```

## 一、Scripts（脚本）

Skill 目录下 `scripts/` 中的可执行文件，AI 按 SKILL.md 指引调用，把输出读进上下文。核心判定：**能用代码 deterministic 解决的，不让 AI 自己用 token 算**——解析结构化数据、排序统计、批量改名、跑 lint/测试、算 hash/diff、校验 schema 都属于这类；业务判断和设计取舍仍是 AI 强项，不要写死成脚本。

收益：结果稳定（无随机偏差）、省 token（脚本输出 1KB vs AI 自己生成可能耗 5K-20K）、可单独跑单测。

```
my-skill/
├── SKILL.md
└── scripts/
    └── extract_form_fields.py
```

SKILL.md 里显式指引调用，并说明输出格式：

```markdown
### Step 2: 提取字段

执行：`python scripts/extract_form_fields.py <pdf_path>`

脚本输出 JSON 数组，每个元素含 `name`, `type`, `required` 三字段。读取后再做下一步。
```

必备元素：路径在 SKILL.md 里显式标出（不让 AI 猜）、列出依赖（`requirements.txt` 或 `pip install ...`）、给出输入输出契约、写清失败处理路径（exit 非 0 时 AI 怎么办）、跨平台注意 Windows/Unix shell 差异。

**目录规范（强制）**：运行逻辑一律放 `scripts/` 一级子目录，SKILL.md 和 hook command 只引用路径，不内联超过 3 行的执行逻辑——嵌脚本 = AI 复读浪费 token + 改逻辑要改两处；JSON 里塞多行 Python 是转义地狱，不可调试不可单测。

常踩的坑：在 SKILL.md 里贴 50 行 Python 让 AI 复读（应该放 `scripts/foo.py` 然后调用）；脚本散在 skill 根目录而非 `scripts/` 子目录；脚本依赖外部 API key 但没在 SKILL.md 说明；脚本写死路径不接受参数。

## 二、Hooks（生命周期钩子）

挂在 Claude Code 生命周期事件上的 shell 命令。**不是 skill 的一部分**，配置在 `.claude/settings.json`（用户级）或 plugin 的 `hooks/` 目录。核心区别：skill 是建议（probabilistic，靠 AI 遵守），hook 是闸（deterministic，退出码硬拦）。规则"必须严格执行不能漏"时，问自己能不能转成 hook。

常用事件：`UserPromptSubmit`/`PreToolUse`/`PermissionRequest`（可 block）、`PostToolUse`/`PostToolUseFailure`/`Notification`（不可 block，仅通知）、`Stop`（可强制继续）、`SessionStart`/`SessionEnd`/`PreCompact`/`PostCompact`/`Setup`（生命周期两端）。退出码协议：`0` 放行，`1` 警告但继续，`2` 阻断（PreToolUse 拦工具、Stop 强制继续）。

典型用法：PreToolUse 阻止 AI 写 `.env`/`package-lock.json`；PostToolUse 在 Edit 后自动跑 prettier；Stop hook 提交前强制跑测试，防止"已完成"的偷懒。示例：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "python3 -c \"import json,sys; d=json.load(sys.stdin); p=d.get('tool_input',{}).get('file_path',''); sys.exit(2 if any(x in p for x in ['.env','.git/']) else 0)\""
      }]
    }]
  }
}
```

skill 不能直接装 hook，但可以在正文里给配置建议，引导用户手动加，或打包成含 hook 的 plugin。

常踩的坑：hook command 字段内联多行 Python/shell（转义地狱，抽到 `scripts/`，hook 只调用）；在 hook 里写 200 行业务逻辑（不可调试，复杂逻辑回 skill 让 AI 处理）；用 skill 表达"绝不允许 X"这类硬规则却不配 hook（取决于 AI 自觉，等于没约束）。

## 三、Plugins（插件容器）

把 skills + commands + hooks + agents + MCP servers 打包成一个可分发单元，通过 marketplace 安装（`/plugin marketplace add ...` / `/plugin install ...`）。

```
my-plugin/
├── .claude-plugin/plugin.json   # 必需：name, version, description
├── skills/<name>/SKILL.md
├── commands/deploy.md
├── hooks/pre-commit.sh
├── agents/reviewer.md
├── .mcp.json
└── README.md
```

单个 skill 个人用直接放 `~/.claude/skills/` 即可，不用打包。命中以下任一才打包成 plugin：需要配套 hook 强阻断、需要外部 MCP server、团队多人共用要一致安装、跨项目复用要版本控制、要发布到社区。收益：原子安装、`plugin.json.version` 可 pin、hook 不污染用户全局 settings.json。

常踩的坑：一组 skill + hook 散在多个目录让团队各自配置（会漂移，应打包成 plugin）。

## 四、Subagents（子 Agent）

`.claude/agents/<name>.md`，独立 Claude 实例，自带 system prompt、工具限制（`allowed-tools`）、模型选择、隔离的 context 窗口。适合：用便宜模型做只读 review、并行跑多个任务（skill 本身不能并行）、限制工具权限。通用知识/流程仍然用 skill，不是 subagent 的强项。

与 skill 的关系是正交的：subagent 可以在自己的定义里声明加载某个 skill；skill 也可以通过 `Agent` 工具把子任务派给指定 subagent。

## 五、MCP Servers（外部接入）

把外部数据/API/数据库暴露成 Claude 可调的 tool。适合查数据库、调 Slack/Linear/Jira、做跨会话状态持久化；本地文件读写或一次性 shell 调用不需要 MCP，直接用 Read/Write/Bash。

skill 里直接引用 MCP 工具名即可，skill 负责描述工作流，MCP 负责提供能力：

```markdown
### Step 2: 拉取数据

调用 MCP 工具 `postgres__query`：`SELECT ... FROM ...`
```

常踩的坑：skill 里硬编码外部 API 调用而不是配 MCP server（凭空调用大概率失败或过期）。

## 六、Slash Commands（斜杠命令）

`.claude/commands/<name>.md`，用户输入 `/<name>` 直接执行，frontmatter 同 skill。区别在触发方式：skill 是 AI 自动判断触发，command 是用户主动敲。`/review`、`/deploy`、`/migrate` 这类用户主动启动的固定流程用 command；"什么时候该 review、怎么 review"这类背景知识用 skill。

## 七、Dynamic Context Injection（动态注入）

skill 内容里写 `` !`命令` ``，加载时被替换成命令输出，在 AI 看到内容之前执行：

```markdown
## 当前上下文

最近改动：
!`git diff HEAD --stat`
```

适合需要"当前 git 状态"这类动态信息的场景，比让 AI 自己跑命令更稳（保证一定执行、保证内容在上下文最前）。注意：命令延迟会拖慢 skill 加载，命令失败会让内容残缺，不要用超过 2 秒的慢命令。

## 组合使用的常见反模式

| 反模式 | 后果 | 替代 |
|---|---|---|
| 给 AI 自己重新实现已有 CLI 工具的逻辑 | 结果不准 | 直接调命令、读输出 |
| 单 skill 散在多个目录，让团队各自配 hook | 配置漂移、不一致 | 打包 plugin，走 marketplace 一次装齐 |
| 用 markdown 表达"必须严格执行"的硬规则 | 靠 AI 自觉，失效率不为零 | 转 PreToolUse/Stop hook |
