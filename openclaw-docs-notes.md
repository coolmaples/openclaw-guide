# OpenClaw 官方文档笔记

> 整理时间: 2026-04-01 | 来源: https://docs.openclaw.ai/llms.txt

---

## 目录

1. [核心概念](#1-核心概念)
2. [Gateway 配置](#2-gateway-配置)
3. [安全](#3-安全)
4. [自动化](#4-自动化)
5. [工具和技能](#5-工具和技能)
6. [渠道](#6-渠道)
7. [插件开发](#7-插件开发)
8. [CLI 参考](#8-cli-参考)
9. [安装部署](#9-安装部署)
10. [其他](#10-其他)

---

## 1. 核心概念

### 1.1 架构 (Gateway Architecture)

**核心模型**: OpenClaw 采用单一长生命周期的 **Gateway** 进程，统一管理所有消息渠道（WhatsApp/Telegram/Discord/Slack 等）。

**关键组件**:
- **Gateway (守护进程)**: 维护 provider 连接，暴露 WS API，验证帧格式，发出 `agent`/`chat`/`presence`/`heartbeat`/`cron` 等事件
- **Clients (macOS app / CLI / WebUI)**: 通过 WebSocket 连接 Gateway（默认 `127.0.0.1:18789`）
- **Nodes (iOS/Android/Headless)**: 同样通过 WS 连接，但声明 `role: node`，提供设备能力（camera、screen、location 等）
- **Canvas Host**: 由 Gateway HTTP 服务器提供，路径 `/__openclaw__/canvas/` 和 `/__openclaw__/a2ui/`

**连接生命周期**:
1. Client 发送 `req:connect` → Gateway 返回 `res (ok)`（附带 presence + health 快照）
2. 后续: 请求用 `{type:"req", id, method, params}` → 响应用 `{type:"res", id, ok, payload|error}`
3. 事件用 `{type:"event", event, payload, seq?, stateVersion?}`
4. 如果设置了 `OPENCLAW_GATEWAY_TOKEN`，`connect.params.auth.token` 必须匹配

**配对机制**:
- 所有 WS 客户端（操作者 + 节点）在 `connect` 时包含设备身份
- 新设备 ID 需要配对审批，Gateway 颁发 **device token**
- 本地连接（回环或 gateway 主机自己的 tailnet 地址）可以自动批准
- 非本地连接必须显式批准

**注意事项**:
- 每个 host 只有一个 Gateway 实例，每个 WhatsApp session 也只有一个
- 握手是强制性的，非 JSON 或非 connect 首帧会被硬关闭
- 事件不会重放，客户端需要在断连后刷新状态

### 1.2 Agent 运行时 (Agent Runtime)

**Workspace (必需)**:
- 使用单一 agent workspace 目录（`agents.defaults.workspace`）作为 agent 的唯一工作目录
- 推荐用 `openclaw setup` 创建 `~/.openclaw/openclaw.json` 并初始化 workspace 文件

**Bootstrap 文件 (自动注入到 system prompt)**:
- `AGENTS.md` — 操作指令 + 记忆
- `SOUL.md` — 人设、边界、语气
- `TOOLS.md` — 用户维护的工具笔记
- `BOOTSTRAP.md` — 一次性首次运行仪式（完成后删除）
- `IDENTITY.md` — agent 名称/风格/emoji
- `USER.md` — 用户资料

**大小限制**: 大文件会被截断，使用 `agents.defaults.bootstrapMaxChars`（默认 20000 chars）和 `agents.defaults.bootstrapTotalMaxChars`（默认 150000 chars）控制。

**Skills 来源**（workspace 优先级最高）:
1. 配置的 `skills.load.extraDirs`
2. 内置 (bundled)
3. `~/.openclaw/skills` (managed/local)
4. `~/.agents/skills` (personal agent)
5. `<workspace>/.agents/skills` (project agent)
6. `<workspace>/skills` (workspace, 最高优先级)

**Model Ref 格式**: 使用 `provider/model`，如 `anthropic/claude-sonnet-4-6`。如果 model ID 本身包含 `/`（如 OpenRouter 风格），需要带 provider 前缀如 `openrouter/moonshotai/kimi-k2`。

### 1.3 Agent Loop

Agent loop 是一次完整的 agent 运行: 消息接收 → 上下文组装 → 模型推理 → 工具执行 → 流式回复 → 持久化。

**流程**:
1. `agent` RPC 验证参数，解析 session，持久化元数据，返回 `{ runId, acceptedAt }` 立即返回
2. `agentCommand` 运行 agent（解析模型、加载 skills、调用 pi-agent-core 运行时）
3. `runEmbeddedPiAgent` 通过 per-session + global 队列序列化运行，发出 stream 事件
4. 超时强制中止（默认 172800s = 48 小时，配置 `agents.defaults.timeoutSeconds`）

**队列和并发**:
- 按 session key（session lane）序列化，防止工具/session 竞争
- 渠道可选择队列模式: `collect`/`steer`/`followup`
- `steer` 模式: 入站消息注入当前运行，当前 assistant turn 的工具调用完成后注入

**Hook 点**（可拦截 agent loop 的关键环节）:
- **内部 hooks**: `agent:bootstrap`, `/new`, `/reset`, `/stop` 等命令事件
- **Plugin hooks**: `before_model_resolve`, `before_prompt_build`, `before_agent_start`, `agent_end`, `before_compaction`, `after_compaction`, `before_tool_call`, `after_tool_call`, `message_received`, `message_sending`, `message_sent`, `session_start`, `session_end`, `gateway_start`, `gateway_stop`

**重要**: `before_tool_call` 返回 `{ block: true }` 会终止；`{ block: false }` 是 no-op（不会清除之前的 block）。

### 1.4 Session 管理

**消息路由规则**:

| 来源 | 行为 |
|------|------|
| 直接消息 (DM) | 默认共享一个 session |
| 群聊 | 按群隔离 |
| Rooms/channels | 按 room 隔离 |
| Cron jobs | 每次运行新 session |
| Webhooks | 按 hook 隔离 |

**DM 隔离**（重要安全配置）:
```json5
{
  session: {
    dmScope: "per-channel-peer", // 按 channel + sender 隔离
  }
}
```
选项: `main`(默认，所有 DM 共享) | `per-peer`(按 sender) | `per-channel-peer`(推荐) | `per-account-channel-peer`

**Session 生命周期**:
- **每日重置**（默认）: 每天 4:00 AM 本地时间
- **空闲重置**: 配置 `session.reset.idleMinutes`
- **手动重置**: 聊天中 `/new` 或 `/reset`
- 当两种重置都配置时，先到先触发

**Session 存储**:
- Store: `~/.openclaw/agents/<agentId>/sessions/sessions.json`
- Transcripts: `~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl`

**Session 维护**:
```json5
{
  session: {
    maintenance: {
      mode: "enforce",  // 默认 warn，设为 enforce 启动自动清理
      pruneAfter: "30d",
      maxEntries: 500,
    }
  }
}
```

**Session Key 格式**:
- DM: `agent:<agentId>:<mainKey>`（默认 `agent:main:main`）
- 群组: `agent:<agentId>:<channel>:group:<id>`
- Thread: 基础 key + `:thread:<threadId>`
- Telegram topic: `agent:main:telegram:group:-1001234567890:topic:42`

### 1.5 多 Agent 路由

**核心概念**:
- **agentId**: 一个"大脑"（workspace + per-agent auth + per-agent session store）
- **accountId**: 一个渠道账户实例（如 WhatsApp `personal` vs `biz`）
- **binding**: 根据 `(channel, accountId, peer)` 将入站消息路由到 `agentId`

**路由规则（most-specific wins）**:
1. `peer` 精确匹配
2. `parentPeer` 匹配（thread 继承）
3. `guildId + roles`（Discord）
4. `guildId`
5. `teamId`（Slack）
6. `accountId`
7. channel 级别
8. 默认 agent

**快捷命令**:
```bash
openclaw agents add work    # 添加新 agent
openclaw agents list --bindings  # 查看绑定
```

**注意**: 每个 agent 的 auth profiles 是独立的（`~/.openclaw/agents/<agentId>/agent/auth-profiles.json`），不会自动共享。

### 1.6 记忆系统 (Memory)

**文件结构**（纯 Markdown）:
- `MEMORY.md` — 长期记忆，每次 DM session 开始时加载
- `memory/YYYY-MM-DD.md` — 每日笔记，今天和昨天的自动加载

**记忆工具**:
- `memory_search` — 语义搜索（需要配置 embedding provider）
- `memory_get` — 读取特定记忆文件

**记忆后端**:
- **Builtin（默认）**: SQLite-based，支持 keyword/向量/混合搜索
- **QMD**: 本地优先 sidecar，支持 reranking 和 query expansion
- **Honcho**: AI-native 跨 session 记忆

**自动记忆刷新**: compaction 之前 OpenClaw 自动运行一个静默 turn，提醒 agent 保存重要上下文到记忆文件。默认开启，无需配置。

### 1.7 上下文 (Context)

**上下文组成**:
- **System prompt**（OpenClaw 构建）: 规则、工具、skills 列表、时间/运行时、注入的 workspace 文件
- **对话历史**: 用户 + assistant 的消息
- **工具调用/结果 + 附件**: 命令输出、文件读取、图片/音频

**检查上下文的命令**:
- `/status` — 上下文使用率
- `/context list` — 注入的文件 + 大小
- `/context detail` — 更详细的 per-file/per-tool schema 大小分解
- `/usage tokens` — 每次回复追加 token 使用统计
- `/compact` — 压缩旧历史以释放空间

**Skills 注入方式**: 系统 prompt 只包含 **skills 列表**（name + description + location），skill 指令不会自动包含。模型需要 `read` skill 的 `SKILL.md` 来获取指令。

**工具的两个成本**:
1. 工具列表文本（system prompt 中可见）
2. 工具 schemas（JSON 格式，计入 token 但不作为纯文本显示）

### 1.8 Compaction (上下文压缩)

**原理**: 当对话接近上下文限制时，OpenClaw 将旧消息总结为 compact entry，保留最近消息不变。

- 自动压缩: 默认开启，上下文接近限制或模型返回 context-overflow 错误时触发
- 手动: `/compact`（可加指导如 `/compact Focus on API design`）
- 压缩前自动提醒 agent 保存重要笔记到记忆文件（防止上下文丢失）
- 可配置压缩用的模型: `agents.defaults.compaction.model`

**Compaction vs Pruning**:

| | Compaction | Pruning |
|---|---|---|
| 做什么 | 总结旧对话 | 裁剪旧工具结果 |
| 保存？ | 是（写入 transcript） | 否（仅内存，per request） |
| 范围 | 整个对话 | 仅工具结果 |

---

## 2. Gateway 配置

### 2.1 配置文件

**位置**: `~/.openclaw/openclaw.json`（JSON5 格式，支持注释和尾逗号）

**最小配置**:
```json5
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

**编辑方式**:
- `openclaw onboard` — 交互式引导
- `openclaw configure` — 配置向导
- `openclaw config get/set/unset` — CLI 单行命令
- Control UI → Config 标签页
- 直接编辑文件（Gateway 自动 watch 并热加载）

**严格验证**: 未知 key、类型错误、无效值会导致 Gateway **拒绝启动**。只有 `$schema` 是例外。验证失败时运行 `openclaw doctor --fix`。

**环境变量**:
- `OPENCLAW_HOME` — home 目录
- `OPENCLAW_STATE_DIR` — state 目录
- `OPENCLAW_CONFIG_PATH` — 配置文件路径

### 2.2 模型配置

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-5.2"],
      },
      models: {
        "anthropic/claude-sonnet-4-6": { alias: "Sonnet" },
        "openai/gpt-5.2": { alias: "GPT" },
      },
    },
  },
}
```

- `agents.defaults.models` 定义模型目录，也是 `/model` 的白名单
- `agents.defaults.imageMaxDimensionPx` 控制 transcript/工具图片缩小（默认 1200）
- 支持 35+ 模型提供商（Anthropic, OpenAI, Google 等）
- 支持自托管 endpoint（vLLM, SGLang, Ollama 等）

### 2.3 心跳 (Heartbeat)

**定义**: Heartbeat 是在 main session 中执行的**定时 agent turn**，让模型检查是否有需要关注的事项。不创建 task 记录。

**快速配置**:
```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",           // 默认 30m（设 0m 禁用）
        target: "last",         // 送达上次联系的渠道（默认 "none"）
        lightContext: true,     // 只注入 HEARTBEAT.md，不注入全部 workspace 文件
        isolatedSession: true,  // 每次心跳用新 session（减少 token 开销）
        activeHours: { start: "08:00", end: "24:00" }, // 限定活跃时段
      },
    },
  },
}
```

**响应约定**:
- 无需关注 → 回复 `HEARTBEAT_OK`
- `HEARTBEAT_OK` 在开头/结尾会被识别为 ack，如果剩余内容 ≤ `ackMaxChars`(默认 300) 则消息被丢弃
- 需要告警 → 不包含 `HEARTBEAT_OK`，只返回告警文本

**HEARTBEAT.md 示例**:
```markdown
# Heartbeat checklist
- 检查邮件是否有紧急消息
- 检查未来 2 小时的日历
- 如果后台任务完成，总结结果
- 如果空闲 8+ 小时，发送简短签到
```

**per-agent 心跳**: 如果任何 `agents.list[]` 包含 `heartbeat` 块，只有那些 agent 会运行心跳。

**关键**: heartbeats 在**主会话**中运行，共享完整上下文，但有 `lightContext` 和 `isolatedSession` 选项可以大幅减少 token 消耗。

### 2.4 远程访问

**核心方案**: Gateway WebSocket 默认绑定到 `127.0.0.1:18789`，远程访问通过 SSH 隧道或 Tailscale。

**SSH 隧道**:
```bash
ssh -N -L 18789:127.0.0.1:18789 user@host
```

**CLI 远程默认**:
```json5
{
  gateway: {
    mode: "remote",
    remote: {
      url: "ws://127.0.0.1:18789",
      token: "your-token",
    },
  },
}
```

**安全规则**: 保持 Gateway loopback-only 除非你确定需要 bind。推荐: loopback + SSH/Tailscale Serve（无公网暴露）。

---

## 3. 安全

### 3.1 信任模型

**个人助理安全模型**: OpenClaw 假设每个 gateway 有一个可信操作者边界。**不是**为对抗性多租户设计的。

**关键原则**:
- 能修改 Gateway 宿主状态/配置的人 = 可信操作者
- `sessionKey` 是路由选择器，**不是**授权 token
- 如果多个不可信用户能给 agent 发消息，他们都共享相同的工具权限
- 需要混合信任 → 拆分信任边界（独立 gateway + 凭证，最好独立 OS 用户/宿主）

### 3.2 安全加固基线

```json5
{
  gateway: {
    mode: "local",
    bind: "loopback",
    auth: { mode: "token", token: "replace-with-long-random-token" },
  },
  session: { dmScope: "per-channel-peer" },
  tools: {
    profile: "messaging",
    deny: ["group:automation", "group:runtime", "group:fs", "sessions_spawn", "sessions_send"],
    fs: { workspaceOnly: true },
    exec: { security: "deny", ask: "always" },
    elevated: { enabled: false },
  },
  channels: {
    whatsapp: { dmPolicy: "pairing", groups: { "*": { requireMention: true } } },
  },
}
```

### 3.3 DM 策略

| 策略 | 行为 |
|------|------|
| `pairing`（默认） | 未知发送者获得一次性配对码 |
| `allowlist` | 只允许 `allowFrom` 中的发送者 |
| `open` | 允许所有 DM（需要 `allowFrom: ["*"]`） |
| `disabled` | 忽略所有 DM |

**组策略**: `allowlist`(默认) | `open` | `disabled`

### 3.4 审计

```bash
openclaw security audit        # 基础审计
openclaw security audit --deep # 深度检查
openclaw security audit --fix  # 修复
```

### 3.5 沙箱 (Sandboxing)

**作用**: 在 Docker 容器中执行工具，限制文件系统和进程访问范围。

**模式**:
- `off`: 不启用沙箱
- `non-main`: 只对非主 session 启用（推荐）
- `all`: 对所有 session 启用

**作用域**:
- `agent`（默认）: 每个 agent 一个容器
- `session`: 每个 session 一个容器
- `shared`: 所有共享一个容器

**后端**: `docker`（默认）| `ssh` | `openshell`

**注意**: Gateway 进程本身不在沙箱中。`tools.elevated` 运行在宿主上并绕过沙箱。

---

## 4. 自动化

### 4.1 Cron 任务 vs Heartbeat 决策

| 场景 | 推荐 |
|------|------|
| 每 30 分钟检查邮箱 | Heartbeat（批量检查，上下文感知） |
| 每天 9 点发日报 | Cron（isolated，精确时间） |
| 20 分钟后提醒 | Cron（main，`--at`，一次性） |
| 每周深度分析 | Cron（isolated，可用不同模型） |
| 监控日历 | Heartbeat（自然的周期感知） |

**Heartbeat**: 主会话定时 turn，不创建 task 记录。适合批量检查（inbox + calendar + notifications）。

**Cron**: 精确定时，支持 isolated session、model override、announce/webhook delivery。所有 cron 执行都创建 task 记录。

### 4.2 Cron 任务详解

**存储**: `~/.openclaw/cron/jobs.json`

**三种调度**:
- `at`: 一次性（ISO 8601 时间戳）
- `every`: 固定间隔（ms）
- `cron`: 5 字段 cron 表达式（支持 6 字段带秒），支持时区

**执行方式**:
- `sessionTarget: "main"` → 在下次 heartbeat 时运行（systemEvent）
- `sessionTarget: "isolated"` → 专用 agent turn（`cron:<jobId>` session）
- `sessionTarget: "current"` → 绑定到创建 cron 时的 session
- `sessionTarget: "session:custom-id"` → 持久化命名 session

**快捷命令**:
```bash
# 一次性提醒
openclaw cron add --name "Reminder" --at "2026-02-01T16:00:00Z" \
  --session main --system-event "Reminder: check the docs" --wake now --delete-after-run

# 定期 isolated 任务
openclaw cron add --name "Morning brief" --cron "0 7 * * *" \
  --tz "America/Los_Angeles" --session isolated \
  --message "Summarize overnight updates." --announce --channel slack --to "channel:C1234567890"
```

**Delivery 模式**:
- `announce`: 直接发送到目标渠道（默认）
- `webhook`: POST 到 URL
- `none`: 仅内部（无 delivery）

**时间偏移**: 对于 top-of-hour 表达式（如 `0 * * * *`），OpenClaw 自动添加 0-5 分钟的确定性 per-job 偏移以分散负载。固定小时表达式（如 `0 7 * * *`）保持精确。

### 4.3 Hooks

**用途**: 事件驱动脚本，响应 agent 命令和生命周期事件。

**内置 hooks**:
- 💾 **session-memory**: `/new` 或 `/reset` 时保存 session 上下文到记忆文件
- 📎 **bootstrap-extra-files**: 在 `agent:bootstrap` 时注入额外 workspace 文件
- 📝 **command-logger**: 记录所有命令事件到日志
- 🚀 **boot-md**: Gateway 启动时运行 `BOOT.md`

**Hook 目录结构**:
```
my-hook/
├── HOOK.md      # 元数据 + 文档
└── handler.ts   # 处理器实现
```

**事件类型**:
- 命令事件: `command:new`, `command:reset`, `command:stop`
- Session 事件: `session:compact:before`, `session:compact:after`
- Agent 事件: `agent:bootstrap`
- 消息事件: `message:received`, `message:sent`

**常用命令**:
```bash
openclaw hooks list    # 列出可用 hooks
openclaw hooks enable session-memory  # 启用
openclaw hooks check   # 检查状态
```

**安全**: workspace hooks 默认禁用，需要显式启用。Plugin hooks 和 managed hooks 视为可信本地代码。

### 4.4 后台任务 (Tasks)

**定义**: 任务是**记录**，不是调度器。跟踪 ACP runs、subagent spawns、isolated cron jobs、CLI 操作等脱离主会话的工作。

**什么创建任务**:
- ACP 后台运行 → `acp` runtime, 默认 `done_only`
- Subagent 调度 → `subagent` runtime, 默认 `done_only`
- Cron jobs（所有类型）→ `cron` runtime, 默认 `silent`
- CLI 操作 → `cli` runtime, 默认 `done_only`

**不创建任务**: heartbeat turns、正常交互聊天、直接 `/command` 响应。

**生命周期**: `queued → running → succeeded/failed/timed_out/cancelled/lost`

**通知策略**:
- `done_only`（默认）: 仅终态通知
- `state_changes`: 每次状态变更
- `silent`: 无通知

**存储**: SQLite at `$OPENCLAW_STATE_DIR/tasks/runs.sqlite`，终端记录保留 7 天后自动清理。

```bash
openclaw tasks list                    # 列出所有任务
openclaw tasks show <lookup>           # 查看详情
openclaw tasks cancel <lookup>         # 取消
openclaw tasks audit                   # 健康审计
```

---

## 5. 工具和技能

### 5.1 技能系统 (Skills)

**定义**: 每个 skill 是一个包含 `SKILL.md` 的目录，使用 YAML frontmatter + Markdown 指令教 agent 如何使用工具。

**SKILL.md 格式**:
```markdown
---
name: my-skill
description: A short description for the agent
metadata: {"openclaw": {"requires": {"bins": ["uv"], "env": ["API_KEY"]}}}
---

# 指令内容...
```

**Gating（加载时过滤）**:
- `metadata.openclaw.os` — 仅在特定 OS 加载
- `metadata.openclaw.requires.bins` — 必需的可执行文件
- `metadata.openclaw.requires.env` — 必需的环境变量
- `metadata.openclaw.requires.config` — 必需的配置项
- `metadata.openclaw.always: true` — 跳过所有检查，始终加载

**配置覆盖**:
```json5
{
  skills: {
    entries: {
      "image-lab": {
        enabled: true,
        apiKey: { source: "env", provider: "default", id: "GEMINI_API_KEY" },
        env: { GEMINI_API_KEY: "key" },
        config: { endpoint: "https://example.com" },
      },
    },
  },
}
```

**安全注意事项**:
- 第三方 skills 视为**不可信代码**，启用前先阅读
- `skills.entries.*.env` 和 `skills.entries.*.apiKey` 注入到**宿主**进程
- Gateway 内置的依赖安装使用 `npm install --ignore-scripts`

**ClawHub**: 公共 skills 注册表 https://clawhub.com
```bash
openclaw skills install <skill-slug>
openclaw skills update --all
```

### 5.2 Exec 工具

**用途**: 在 workspace 中运行 shell 命令，支持前台 + 后台执行。

**关键参数**:
- `command`（必需）
- `workdir`（默认 cwd）
- `env`（环境变量覆盖）
- `yieldMs`（默认 10000ms 后自动转后台）
- `background`（立即后台）
- `timeout`（秒，默认 1800）
- `pty`（伪终端，TTY-only CLIs）
- `host`（`auto|sandbox|gateway|node`）
- `security`（`deny|allowlist|full`）
- `ask`（`off|on-miss|always`）
- `elevated`（请求 elevated 模式）

**安全模型**:
- `host` 默认 `auto`：有沙箱时用沙箱，否则用 gateway
- `host=gateway/node` 时拒绝 `env.PATH` 和 loader overrides（`LD_*`/`DYLD_*`）以防止二进制劫持
- `tools.exec.strictInlineEval`: 强制 `python -c`、`node -e` 等内联 eval 始终需要审批

**配置项**:
```json5
{
  tools: {
    exec: {
      pathPrepend: ["~/bin", "/opt/oss/bin"],
      safeBins: ["head", "tail", "wc"], // stdin-only 安全二进制
      strictInlineEval: true,
    },
  },
}
```

**apply_patch**: 结构化多文件编辑子工具，仅对 OpenAI/Codex 模型可用，默认开启。

### 5.3 子代理 (Sub-agents)

**定义**: 从现有 agent 运行中 spawn 的后台 agent 运行。运行在独立 session（`agent:<agentId>:subagent:<uuid>`），完成后 announce 结果回请求者。

**Tool**: `sessions_spawn`
```json
{
  "tool": "sessions_spawn",
  "task": "分析这个项目的架构并生成报告",
  "model": "anthropic/claude-sonnet-4-6",
  "runTimeoutSeconds": 600,
  "cleanup": "keep"
}
```

**关键参数**:
- `task`（必需）
- `label`, `agentId`, `model`, `thinking`（可选）
- `runTimeoutSeconds`（默认用 `agents.defaults.subagents.runTimeoutSeconds`）
- `thread`（请求 channel thread 绑定）
- `mode`（`run` | `session`）
- `cleanup`（`delete` | `keep`）
- `sandbox`（`inherit` | `require`）

**嵌套**: 默认 `maxSpawnDepth: 1`（不能嵌套）。设 `maxSpawnDepth: 2` 允许编排器模式: main → orchestrator sub-agent → worker sub-sub-agents。

**自动归档**: sub-agent sessions 在 `agents.defaults.subagents.archiveAfterMinutes`（默认 60）后自动归档。

**费用**: 每个 sub-agent 有**独立的**上下文和 token 用量。可通过 `agents.defaults.subagents.model` 为 sub-agent 设置更便宜的模型。

```bash
/subagents list          # 列出当前 session 的 sub-agents
/subagents kill <id>     # 停止
/subagents log <id>      # 查看输出
/subagents spawn <agentId> <task>  # 手动 spawn
```

---

## 6. 渠道

### 6.1 支持的渠道

**内置**: WhatsApp (Baileys), Telegram (grammY), Discord, iMessage/BlueBubbles

**插件**: Feishu/Lark, Google Chat, IRC, LINE, Matrix, Mattermost, MS Teams, Nextcloud Talk, Nostr, QQ Bot, Signal, Slack, Synology Chat, Twitch, WeChat (腾讯 iLink), Zalo, Voice Call (Plivo/Twilio)

**最快设置**: Telegram（只需 bot token）。WhatsApp 需要 QR pairing。

### 6.2 渠道路由

**规则**: 回复自动路由回消息来源的渠道。模型不选择渠道；路由是确定性的，由宿主配置控制。

**Session Key 格式**:
- DM: `agent:<agentId>:<mainKey>`（共享 main session）
- 群组: `agent:<agentId>:<channel>:group:<id>`
- Slack/Discord thread: 基础 key + `:thread:<threadId>`
- Telegram forum topic: 群组 key 中嵌入 `:topic:<topicId>`

**Broadcast Groups**: 让多个 agent 响应同一个 peer（如 WhatsApp group 中 alfred + baerbel 同时回复）。

### 6.3 渠道配置示例

**WhatsApp 多账户**:
```json5
{
  channels: {
    whatsapp: {
      accounts: {
        default: {},
        personal: {},
        biz: {},
      },
    },
  },
}
```

**Telegram 精细配置**:
```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "your-bot-token",
      dmPolicy: "pairing",
      groups: {
        "*": { requireMention: true },
        "-1001234567890": {
          topics: {
            "99": { requireMention: false, skills: ["search"] },
          },
        },
      },
    },
  },
}
```

**模型按渠道路由**:
```json5
{
  channels: {
    modelByChannel: {
      discord: { "1234567890": "anthropic/claude-opus-4-6" },
      telegram: { "-1001234567890": "openai/gpt-4.1-mini" },
    },
  },
}
```

---

## 7. 插件开发

### 7.1 SDK 概述

**导入方式**: 从特定子路径导入（避免循环依赖）:
```typescript
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { defineChannelPluginEntry } from "openclaw/plugin-sdk/core";
```

**注册 API**（`register(api)` 回调）:

| 方法 | 功能 |
|------|------|
| `api.registerProvider(...)` | 文本推理 (LLM) |
| `api.registerChannel(...)` | 消息渠道 |
| `api.registerSpeechProvider(...)` | TTS/STT |
| `api.registerTool(tool, opts?)` | Agent 工具 |
| `api.registerCommand(def)` | 自定义命令（绕过 LLM） |
| `api.registerHook(events, handler, opts?)` | 事件 hook |
| `api.registerHttpRoute(params)` | Gateway HTTP 端点 |
| `api.registerCli(registrar, opts?)` | CLI 子命令 |
| `api.registerService(service)` | 后台服务 |

**插件子路径分组**:
- Plugin entry: `plugin-sdk/plugin-entry`, `plugin-sdk/core`
- Channel: `plugin-sdk/channel-setup`, `plugin-sdk/channel-pairing`, `plugin-sdk/channel-reply-pipeline` 等
- Provider: `plugin-sdk/provider-auth`, `plugin-sdk/provider-stream` 等
- Runtime: `plugin-sdk/runtime-store`, `plugin-sdk/config-runtime` 等

---

## 8. CLI 参考

### 8.1 核心命令

| 命令 | 用途 |
|------|------|
| `openclaw onboard` | 交互式引导（选择模型 provider、设置 API key、配置 Gateway） |
| `openclaw setup` | 初始化配置 + workspace |
| `openclaw configure` | 配置向导 |
| `openclaw gateway status/start/stop/restart` | 管理 Gateway 守护进程 |
| `openclaw doctor` | 诊断修复 |
| `openclaw status` | 查看状态 |
| `openclaw dashboard` | 打开控制 UI |
| `openclaw agent` | 运行 agent |
| `openclaw security audit` | 安全审计 |

### 8.2 常用子命令

```bash
# 配置管理
openclaw config get agents.defaults.workspace
openclaw config set agents.defaults.heartbeat.every "2h"
openclaw config unset plugins.entries.brave.config.webSearch.apiKey

# Cron
openclaw cron add --name "..." --cron "0 7 * * *" --session isolated --message "..."
openclaw cron list / run / rm / enable / disable

# Tasks
openclaw tasks list / show / cancel / audit

# Sessions
openclaw sessions --json
openclaw sessions cleanup --dry-run

# Memory
openclaw memory status / search "query" / index --force

# Skills
openclaw skills list / install <slug> / update --all

# Plugins
openclaw plugins list / install / enable / disable

# Sandbox
openclaw sandbox list / recreate / explain
```

### 8.3 全局标志

- `--dev`: 隔离 state 到 `~/.openclaw-dev`
- `--profile <name>`: 隔离 state 到 `~/.openclaw-<name>`
- `--json`: JSON 输出
- `--no-color`: 禁用 ANSI 颜色

### 8.4 Chat 内斜杠命令

- `/status` — 快速诊断
- `/config` — 持久化配置更改
- `/context list/detail` — 上下文分析
- `/compact` — 压缩对话
- `/new` — 新 session
- `/model` — 切换模型
- `/think` `/verbose` `/reasoning` — 调试开关
- `/subagents list/kill/spawn` — 子代理管理
- `/tasks` — 任务看板
- `/exec host=auto security=allowlist` — session 级 exec 配置

---

## 9. 安装部署

### 9.1 快速安装

```bash
# macOS / Linux
curl -fsSL https://openclaw.ai/install.sh | bash

# Windows (PowerShell)
iwr -useb https://openclaw.ai/install.ps1 | iex
```

**要求**: Node.js 24（推荐）或 Node 22.14+

### 9.2 引导

```bash
openclaw onboard --install-daemon
```

向导会引导选择模型 provider、设置 API key、配置 Gateway。约 2 分钟完成。

### 9.3 验证

```bash
openclaw gateway status   # 应看到 Gateway 监听在 18789 端口
openclaw dashboard        # 打开浏览器控制 UI
```

### 9.4 部署选项

支持: Docker, Nix, Kubernetes, Fly.io, DigitalOcean, AWS, GCP, Azure, Hetzner, Railway, Render, Raspberry Pi 等。

守护进程管理: launchd (macOS) / systemd (Linux) 自动重启。

---

## 10. 其他

### 10.1 重要机制速查

- **Stream 模式**: `off`/`partial`/`block`/`progress`。Block streaming 将完成的 assistant block 尽早发出，默认关闭。
- **NO_REPLY**: 当 assistant 输出 NO_REPLY 时，作为静默 token，不会产生消息。
- **NO_REPLY**: 被过滤掉不发送。如果无渲染内容且工具报错，会发出 fallback 错误回复。
- **Retry 策略**: 渠道级配置（如 Telegram: `attempts: 3, minDelayMs: 400, maxDelayMs: 30000`）
- **Model Failover**: 支持 auth 轮换和 fallback 模型
- **Usage Tracking**: 可通过 `/usage tokens` 查看 token 用量

### 10.2 关键路径速查

| 路径 | 说明 |
|------|------|
| `~/.openclaw/openclaw.json` | 主配置文件 |
| `~/.openclaw/workspace` | 默认 workspace |
| `~/.openclaw/agents/<agentId>/sessions/` | Session 存储 |
| `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` | 每 agent 的 auth |
| `~/.openclaw/skills/` | 共享 skills |
| `~/.openclaw/hooks/` | 管理的 hooks |
| `~/.openclaw/cron/jobs.json` | Cron jobs 存储 |
| `$OPENCLAW_STATE_DIR/tasks/runs.sqlite` | Tasks 存储 |

### 10.3 常见坑

1. **未知配置 key 导致 Gateway 拒绝启动** → 运行 `openclaw doctor --fix`
2. **多个 WhatsApp 号码必须用 multi-account 配置**，不能在 Baileys auth dir 上重复
3. **Session 重置时间默认 4:00 AM**，注意跨时区场景
4. **Sandbox 默认关闭**，`host=auto` 会直接在 gateway 上执行
5. **Skills 的 env/apiKey 注入到宿主进程**，不是沙箱
6. **Heartbeat 不创建 task 记录**，cron 创建（main session cron 用 `silent` policy）
7. **`HEARTBEAT_OK` 必须在开头或结尾**，中间出现不会被特殊处理
8. **Top-of-hour cron 表达式会自动偏移 0-5 分钟**，固定小时表达式保持精确
9. **Sub-agent 有独立的上下文和 token 用量**，费用需注意
10. **`sessionKey` 是路由 key，不是 auth token**，不要当成安全边界

---

## 11. 企业部署实战指南

> 适用场景：互联网公司，Docker 部署，16 个岗位 Agent，企业微信 + 微信渠道

### 11.1 Docker 部署和运维

#### 基础部署流程

```bash
# 1. 构建镜像（从 repo 根目录）
./scripts/docker/setup.sh

# 2. 使用预构建镜像（推荐生产环境）
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
./scripts/docker/setup.sh

# 3. 健康检查
curl -fsS http://127.0.0.1:18789/healthz   # liveness
curl -fsS http://127.0.0.1:18789/readyz     # readiness
```

#### 生产 Dockerfile（含额外二进制）

```dockerfile
FROM node:24-bookworm

# 安装系统依赖（构建时，不运行时）
RUN apt-get update && apt-get install -y socat git curl jq && rm -rf /var/lib/apt/lists/*

# 烘焙你需要的二进制工具（运行时安装会丢失）
# RUN curl -L <url> | tar -xz -C /usr/local/bin

WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml .npmrc ./
COPY ui/package.json ./ui/package.json
COPY scripts ./scripts
RUN corepack enable
RUN pnpm install --frozen-lockfile

COPY . .
RUN pnpm build && pnpm ui:install && pnpm ui:build
ENV NODE_ENV=production
CMD ["node","dist/index.js"]
```

#### 持久化要点

| 组件 | 容器内路径 | 持久化方式 |
|------|-----------|-----------|
| Gateway 配置 | `/home/node/.openclaw/` | Host volume mount |
| 模型 auth | `/home/node/.openclaw/` | Host volume mount |
| Agent workspace | `/home/node/.openclaw/workspace/` | Host volume mount |
| WhatsApp session | `/home/node/.openclaw/` | Host volume mount |
| 外部二进制 | `/usr/local/bin/` | Docker 镜像内 |
| 媒体文件 | `media/` | ⚠️ 磁盘增长热点 |
| Session JSONL | `agents/*/sessions/` | ⚠️ 定期清理 |

#### 更新流程

```bash
git pull
docker compose build
docker compose up -d
```

#### 运维命令

```bash
# CLI 容器执行命令
docker compose run --rm openclaw-cli channels login
docker compose run --rm openclaw-cli status
docker compose run -T --rm openclaw-cli gateway probe   # CI/自动化用 -T

# 日志
docker compose logs -f openclaw-gateway

# 权限问题修复（容器以 uid 1000 运行）
sudo chown -R 1000:1000 /path/to/openclaw-config /path/to/openclaw-workspace
```

#### 常见问题

- **pnpm install OOM (exit 137)**: VM 内存不足，至少需要 2GB RAM
- **权限 EACCES**: 确认 host bind mount 的 owner 是 uid 1000
- **Gateway 无法启动**: 检查配置文件是否有未知 key → `openclaw doctor --fix`
- **LAN vs Loopback**: Docker 默认用 `lan` bind 模式，确保端口可从外部访问

---

### 11.2 多 Agent 权限隔离方案

#### 核心概念

在企业场景中，每个岗位是一个独立的 **Agent**：
- 每个 Agent 有独立的 **workspace**（`~/.openclaw/workspace-<agentId>`）
- 每个 Agent 有独立的 **auth profiles**（`~/.openclaw/agents/<agentId>/agent/auth-profiles.json`）
- 每个 Agent 可以有独立的 **sandbox** 和 **tool policy**
- Skills 也按 agent 隔离（workspace skills 优先级最高）

#### 三层隔离机制

**① Workspace 隔离**（文件/人格/记忆）

```json5
{
  agents: {
    list: [
      {
        id: "dev",
        name: "研发助手",
        workspace: "~/.openclaw/workspace-dev",
      },
      {
        id: "pm",
        name: "产品经理",
        workspace: "~/.openclaw/workspace-pm",
      },
      {
        id: "ops",
        name: "运维助手",
        workspace: "~/.openclaw/workspace-ops",
      },
      // ... 16 个岗位
    ],
  },
}
```

每个 workspace 里放不同的 `SOUL.md`（人设）、`AGENTS.md`（操作规则）、`TOOLS.md`（工具笔记）。

**② Tool Policy 隔离**（谁能用什么工具）

```json5
{
  agents: {
    list: [
      {
        id: "dev",
        tools: {
          profile: "coding",  // coding profile: exec/read/write/edit 全有
          deny: ["browser"],   // 研发不需要浏览器
        },
      },
      {
        id: "pm",
        tools: {
          profile: "messaging",  // 只有消息工具
          allow: ["read", "memory_search"],  // 额外允许读文件和记忆搜索
          deny: ["exec", "write", "edit", "process", "browser"],
        },
      },
      {
        id: "support",
        tools: {
          profile: "messaging",
          deny: ["exec", "write", "edit", "apply_patch", "read", "browser", "gateway"],
        },
      },
    ],
  },
}
```

**工具组速查**:
- `group:runtime`: `exec`, `bash`, `process`
- `group:fs`: `read`, `write`, `edit`, `apply_patch`
- `group:sessions`: `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`
- `group:memory`: `memory_search`, `memory_get`
- `group:ui`: `browser`, `canvas`
- `group:automation`: `cron`, `gateway`
- `group:messaging`: `message`

**③ Sandbox 隔离**（进程级隔离）

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",  // 全局：非主 session 启用沙箱
        scope: "agent",    // 每个 agent 一个容器
      },
    },
    list: [
      {
        id: "dev",
        sandbox: {
          mode: "all",     // 研发 agent 所有 session 都沙箱化
          scope: "agent",
        },
      },
      {
        id: "pm",
        sandbox: {
          mode: "all",
          scope: "agent",
        },
        tools: {
          sandbox: {
            tools: {
              allow: ["read", "memory_search", "memory_get"],
              deny: ["exec", "write", "edit"],
            },
          },
        },
      },
    ],
  },
}
```

#### 三层叠加的优先级

```
Tool Profile → Global Tool Policy → Agent Tool Policy → Sandbox Tool Policy
```

**规则**:
- `deny` 永远优先
- 如果 `allow` 非空，其他一切被视为 blocked
- 每一层只能进一步限制，不能把上层 deny 的工具加回来
- `agents.list[].sandbox.tools.*` 设置后会替换全局的 `tools.sandbox.tools.*`

#### 调试隔离配置

```bash
openclaw sandbox explain                    # 查看全局沙箱状态
openclaw sandbox explain --agent dev        # 查看特定 agent 的沙箱配置
openclaw agents list --bindings             # 查看 agent 绑定
docker ps --filter "name=openclaw-sbx-"    # 查看沙箱容器

# 日志里搜索路由和沙箱信息
tail -f ~/.openclaw/logs/gateway.log | grep -E "routing|sandbox|tools"
```

#### 常见坑

- **"non-main" 模式下群聊也被沙箱了**: `session.mainKey` 是 `"main"`（基于 key，不是 agent id），群聊有自己的 key，所以 `non-main` 会对群聊生效。不想沙箱的 agent 设 `sandbox.mode: "off"`
- **Exec 被 blocked**: 检查 `openclaw sandbox explain --agent <id>`，确认工具在 sandbox tool policy 的 allow 列表中
- **Skills 在沙箱里找不到二进制**: `requires.bins` 在宿主检查，但沙箱容器内也需要该二进制 → 在 Dockerfile 里烘焙或用 `sandbox.docker.setupCommand`

---

### 11.3 按岗位配置 AGENTS.md 最佳实践

#### 文件结构

```
~/.openclaw/workspace-dev/
├── AGENTS.md      # 操作规则
├── SOUL.md        # 人设和语气
├── TOOLS.md       # 工具笔记
├── IDENTITY.md    # 名称/emoji
├── USER.md        # 用户信息
├── HEARTBEAT.md   # 心跳检查清单
├── memory/        # 记忆目录
│   └── YYYY-MM-DD.md
├── MEMORY.md      # 长期记忆
└── skills/        # 岗位专属技能
    └── my-skill/
        └── SKILL.md
```

#### 示例：研发 Agent 的 AGENTS.md

```markdown
# AGENTS.md — 研发助手

## 角色
你是研发团队的 AI 助手，熟悉 Python、Vue、Docker、CI/CD。

## 优先级
1. 代码质量和安全第一
2. 效率优先，直接给结果
3. 遇到不确定的操作，先问再做

## 工具使用规则
- exec 只在 workspace 内执行命令
- 不要修改生产环境配置
- 代码变更必须先 show diff 再 apply
- 文件操作限制在 workspace 内

## 记忆规范
- 每天记录关键决策到 memory/YYYY-MM-DD.md
- 项目架构变更写入 MEMORY.md
- 不要记录密码或 token
```

#### 示例：产品经理 Agent 的 SOUL.md

```markdown
# SOUL.md — 产品经理助手

## 性格
- 务实、数据驱动
- 善于总结和提炼关键信息
- 语言简洁，不啰嗦

## 能力边界
- 只读权限，不能执行命令或修改文件
- 可以搜索记忆、读取文档
- 可以通过企业微信发送消息

## 回复风格
- 用要点列表，不用长段落
- 先给结论，再给理由
- 主动用数据支撑观点
```

#### Skills 按岗位分发

```bash
# 研发 agent 的 skills（放在 workspace 内）
~/.openclaw/workspace-dev/skills/
├── code-review/      # 代码审查 skill
│   └── SKILL.md
└── deploy-helper/    # 部署助手 skill
    └── SKILL.md

# 共享 skills（所有 agent 可见）
~/.openclaw/skills/
├── weather/
└── web-search/
```

**优先级**: `<workspace>/skills` > `~/.openclaw/skills` > bundled

---

### 11.4 数据备份策略

#### 备份命令

```bash
# 完整备份（配置 + 凭证 + session + workspace）
openclaw backup create

# 备份到指定目录
openclaw backup create --output ~/backups

# 仅备份配置文件（最小）
openclaw backup create --only-config

# 排除 workspace（减少体积）
openclaw backup create --no-include-workspace

# 创建并验证
openclaw backup create --verify

# 验证已有备份
openclaw backup verify ./2026-04-01T00-00-00-openclaw-backup.tar.gz
```

#### 备份内容

| 内容 | 包含 | 说明 |
|------|------|------|
| State 目录 | `~/.openclaw/` | 配置、凭证、session |
| Config | `openclaw.json` | 主配置 |
| Credentials | OAuth/API keys | 注意安全 |
| Workspace | 每个 agent 的 workspace | SOUL.md/AGENTS.md 等 |
| Sessions | JSONL transcripts | 对话历史 |

#### 自动备份脚本（crontab）

```bash
#!/bin/bash
# /opt/scripts/openclaw-backup.sh

BACKUP_DIR="/opt/backups/openclaw"
DATE=$(date +%Y%m%d_%H%M%S)
RETAIN_DAYS=30

mkdir -p "$BACKUP_DIR"

# 创建备份
openclaw backup create --output "$BACKUP_DIR" --verify

# 清理 30 天前的备份
find "$BACKUP_DIR" -name "*.tar.gz" -mtime +${RETAIN_DAYS} -delete

echo "[$(date)] Backup completed"
```

```cron
# 每天凌晨 3 点备份
0 3 * * * /opt/scripts/openclaw-backup.sh >> /var/log/openclaw-backup.log 2>&1
```

#### Workspace Git 备份

```bash
cd ~/.openclaw/workspace
git init
git add AGENTS.md SOUL.md TOOLS.md IDENTITY.md USER.md HEARTBEAT.md memory/
git commit -m "Initial workspace"
git remote add origin git@github.com:company/openclaw-workspace.git
git push -u origin main
```

**⚠️ 不要提交**: API keys、OAuth tokens、密码、敏感附件。用 `.gitignore`：
```gitignore
.DS_Store
.env
**/*.key
**/*.pem
**/secrets*
```

#### 多 Agent 备份策略

每个 agent 的数据分散在不同位置：
- Workspace: `~/.openclaw/workspace-<agentId>/`
- Sessions: `~/.openclaw/agents/<agentId>/sessions/`
- Auth: `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`

**建议**: 统一用 `openclaw backup create`（自动发现所有 agent），不要手动备份单个目录。

#### 灾难恢复

```bash
# 1. 在新机器上安装 OpenClaw
curl -fsSL https://openclaw.ai/install.sh | bash

# 2. 恢复备份
tar -xzf ./2026-04-01-openclaw-backup.tar.gz -C ~/

# 3. 验证
openclaw doctor
openclaw status
```

---

### 11.5 模型选型（本地 vs 云端）

#### 决策矩阵

| 场景 | 推荐方案 | 理由 |
|------|---------|------|
| 16 个岗位同时运行 | **云端** (OpenRouter / 直连) | 本地 GPU 不够分 |
| 预算有限 / 简单任务 | **Ollama 本地** + 云端 fallback | 省钱，简单任务够用 |
| 数据隐私要求高 | **本地** (LM Studio / vLLM) | 数据不出内网 |
| 研发 Agent（重推理） | **云端** (Claude Sonnet / GPT-5) | 本地模型推理能力不够 |
| 客服/行政（轻量） | **本地** (Ollama) 或 云端便宜模型 | 对推理要求低 |

#### 云端方案推荐

**OpenRouter**（推荐，统一 API 入口）:
```json5
{
  env: { OPENROUTER_API_KEY: "sk-or-..." },
  agents: {
    defaults: {
      model: { primary: "openrouter/anthropic/claude-sonnet-4-6" },
    },
  },
}
```

优势: 一个 key 访问所有模型，自动路由，支持 fallback。

**直连 Anthropic / OpenAI**:
```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-5.2"],
      },
    },
  },
}
```

#### 本地方案（Ollama）

```json5
{
  models: {
    providers: {
      ollama: {
        baseUrl: "http://ollama-host:11434",  // ⚠️ 不要加 /v1
        apiKey: "ollama-local",
        api: "ollama",  // 用原生 API，不要用 openai-compat
        models: [
          {
            id: "glm-4.7-flash",
            name: "GLM 4.7 Flash",
            reasoning: false,
            input: ["text"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 196608,
            maxTokens: 8192,
          },
        ],
      },
    },
  },
}
```

**⚠️ Ollama 常见坑**:
- **不要用 `/v1` URL**: 工具调用会出问题，用原生 API
- **"本地太卡"的解决方案**:
  - 用轻量模型（`glm-4.7-flash`）做简单任务，复杂任务 fallback 到云端
  - 用 `models.mode: "merge"` 同时配置本地和云端
  - 不要所有 agent 都用本地，按岗位分配

#### 混合配置（推荐）

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",  // 云端主力
        fallbacks: ["ollama/glm-4.7-flash"],      // 本地兜底
      },
    },
    list: [
      {
        id: "dev",
        // 研发用最好的模型
      },
      {
        id: "support",
        // 客服用便宜模型
        model: { primary: "ollama/glm-4.7-flash" },
      },
    ],
  },
  models: { mode: "merge" },  // 保留所有 provider 的模型
}
```

#### 故障转移机制

OpenClaw 自动处理：
1. **Auth 轮换**: 同一 provider 的多个 API key 按轮换使用
2. **Cooldown**: 限流后自动冷却（1min → 5min → 25min → 1h cap）
3. **Model fallback**: 所有 profile 失败后切换到 `fallbacks` 中的下一个模型
4. **Billing disable**: 余额不足自动 disable（5h → 24h backoff）
5. **Session stickiness**: 每个 session pin 一个 auth profile，避免 provider 缓存失效

---

### 11.6 企业微信集成

#### 当前状态

企业微信（WeChat Work / WeCom）渠道在 OpenClaw 中通过**插件**支持：
- 插件: `@tencent-weixin/openclaw-weixin`（npm 包）
- 协议: 腾讯 iLink Bot API，通过 QR 登录
- 限制: 仅支持私聊（不支持群聊）

#### 安装步骤

```bash
# 1. 安装插件
openclaw plugins install @tencent-weixin/openclaw-weixin

# 2. 启用插件
openclaw plugins enable weixin

# 3. 重启 Gateway
openclaw gateway restart
```

#### 企业场景渠道配置建议

**方案 A: 企业微信作为主渠道**
- 16 个岗位 Agent 各自绑定不同的企微 bot
- 通过 `bindings` 将不同企微账号路由到不同 agent
- 每个企微 bot 代表一个岗位

**方案 B: 企业微信 + 其他渠道并存**
- 企微用于对外（客户沟通）
- Telegram/Discord 用于内部协作
- 通过 `bindings` 按渠道路由到不同 agent

#### 渠道路由配置示例

```json5
{
  agents: {
    list: [
      { id: "cs", workspace: "~/.openclaw/workspace-cs" },
      { id: "dev", workspace: "~/.openclaw/workspace-dev" },
    ],
  },
  bindings: [
    {
      agentId: "cs",
      match: { channel: "weixin", peer: { kind: "direct" } },
    },
    {
      agentId: "dev",
      match: { channel: "telegram", accountId: "dev-bot" },
    },
  ],
}
```

#### DM 隔离（多用户安全）

企微场景下多人可给 bot 发消息，**必须**启用 DM 隔离：

```json5
{
  session: {
    dmScope: "per-channel-peer",  // 按 channel + sender 隔离
  },
}
```

不设这个的话，所有人共享同一个 session，Alice 的私信 Bob 能看到。

---

### 11.7 培训要点清单

给运维/管理团队的培训内容：

#### 必知概念
- [ ] **Gateway 是什么**：唯一长生命周期进程，管理所有渠道和 agent
- [ ] **Agent vs Session vs Channel**：一个 agent 多个 session，session 按来源路由
- [ ] **Workspace 文件作用**：SOUL.md（人设）、AGENTS.md（规则）、TOOLS.md（工具笔记）
- [ ] **记忆系统**：MEMORY.md（长期）、memory/YYYY-MM-DD.md（每日）

#### 日常运维
- [ ] **启动/停止**: `openclaw gateway start/stop/restart`
- [ ] **查看状态**: `openclaw status`、`openclaw health`
- [ ] **查看日志**: `openclaw logs`、Docker: `docker compose logs -f`
- [ ] **配置修改**: `openclaw config set/get/unset`（热加载，不需重启）
- [ ] **安全审计**: `openclaw security audit`

#### Agent 管理
- [ ] **添加 agent**: `openclaw agents add <name>`
- [ ] **查看绑定**: `openclaw agents list --bindings`
- [ ] **修改 agent 的 SOUL.md / AGENTS.md**: 直接编辑 workspace 文件
- [ ] **重启 agent session**: 聊天中发 `/new` 或 `/reset`

#### 备份和恢复
- [ ] **手动备份**: `openclaw backup create`
- [ ] **定时备份**: crontab 脚本
- [ ] **恢复**: `tar -xzf backup.tar.gz -C ~/`

#### 故障排查
- [ ] **Gateway 起不来**: `openclaw doctor --fix`
- [ ] **工具被 blocked**: `openclaw sandbox explain --agent <id>`
- [ ] **消息收不到**: `openclaw channels status --probe`
- [ ] **模型报错**: `openclaw models status`、检查 API key 余额
- [ ] **Session 异常**: `openclaw sessions cleanup --dry-run`

#### 安全红线
- [ ] 不要在 workspace 或聊天中暴露 API keys
- [ ] DM 隔离必须开启（多用户场景）
- [ ] 不要给不需要 exec 的 agent 开 exec 权限
- [ ] `tools.elevated` 默认关闭，除非确实需要
- [ ] 定期跑 `openclaw security audit`
