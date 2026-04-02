# OpenClaw 权限隔离 & 数据备份 — 系统学习指南

> 面向场景：Docker Compose 部署，容器内 `/home/node/.openclaw` → 宿主机 `/home/x/openclaw`
> 整理时间：2026-04-02 | 来源：OpenClaw 官方文档 + 实战笔记

---

## 目录

1. [权限隔离：三层防线](#1-权限隔离三层防线)
   - 1.1 [Workspace 隔离](#11-workspace-隔离)
   - 1.2 [Tool Policy 隔离](#12-tool-policy-隔离)
   - 1.3 [Sandbox 隔离](#13-sandbox-隔离)
2. [三层叠加的优先级规则](#2-三层叠加的优先级规则)
3. [Docker 环境下的特殊注意事项](#3-docker-环境下的特殊注意事项)
4. [数据备份](#4-数据备份)
   - 4.1 [备份命令](#41-备份命令)
   - 4.2 [备份内容清单](#42-备份内容清单)
   - 4.3 [Docker 环境备份实操](#43-docker-环境备份实操)
   - 4.4 [自动备份方案](#44-自动备份方案)
   - 4.5 [灾难恢复](#45-灾难恢复)
5. [Elevated Mode（越狱逃生通道）](#5-elevated-mode越狱逃生通道)
6. [调试和验证命令](#6-调试和验证命令)
7. [常见坑和排错](#7-常见坑和排错)
8. [16 岗位企业配置模板](#8-16-岗位企业配置模板)

---

## 1. 权限隔离：三层防线

OpenClaw 的权限隔离由三层组成，每一层只能进一步**限制**，不能把上层 deny 的东西加回来。

```
┌─────────────────────────────────────────────────┐
│  第一层：Workspace 隔离（文件/人格/记忆/技能）    │
├─────────────────────────────────────────────────┤
│  第二层：Tool Policy 隔离（谁能用什么工具）       │
├─────────────────────────────────────────────────┤
│  第三层：Sandbox 隔离（进程级，Docker 容器）      │
└─────────────────────────────────────────────────┘
```

---

### 1.1 Workspace 隔离

**作用：** 文件级别隔离，每个 agent 有独立的工作目录、人格、记忆、技能。

**配置位置：** `openclaw.json` → `agents.list[].workspace`

```json5
{
  agents: {
    list: [
      {
        id: "dev",
        name: "研发助手",
        workspace: "~/.openclaw/workspace-dev",  // 容器内：/home/node/.openclaw/workspace-dev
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
    ],
  },
}
```

**每个 workspace 包含：**

```
~/.openclaw/workspace-<agentId>/
├── AGENTS.md      # 操作规则（这个 agent 怎么干活）
├── SOUL.md        # 人设和语气
├── TOOLS.md       # 工具笔记（环境特定配置）
├── IDENTITY.md    # 名称/emoji
├── USER.md        # 用户信息
├── HEARTBEAT.md   # 心跳检查清单
├── MEMORY.md      # 长期记忆
├── memory/        # 每日记忆
│   └── YYYY-MM-DD.md
└── skills/        # 岗位专属技能（最高优先级）
    └── my-skill/
        └── SKILL.md
```

**Skills 加载优先级（从低到高）：**

1. 内置 (bundled)
2. `~/.openclaw/skills`（共享）
3. `~/.openclaw/workspace/skills`（全局 workspace）
4. `<workspace>/skills`（agent 专属，**最高优先级**）

**Docker 映射：** 宿主机 `/home/x/openclaw` → 容器内 `/home/node/.openclaw`，所以你在宿主机操作 `/home/x/openclaw/workspace-dev/` 就等于操作容器内的 workspace。

---

### 1.2 Tool Policy 隔离

**作用：** 控制每个 agent 能使用哪些工具（exec、read、write、browser 等）。

#### 工具 Profile（预设模板）

| Profile | 包含的工具 | 适用场景 |
|---------|-----------|---------|
| `coding` | exec, read, write, edit, process, browser... | 研发 agent |
| `messaging` | message, sessions_* | 客服/行政 agent |
| `custom` | 自定义 | 灵活配置 |

#### allow / deny 精细控制

```json5
{
  agents: {
    list: [
      {
        id: "dev",
        tools: {
          profile: "coding",          // 基础能力：全功能开发
          deny: ["browser"],           // 研发不需要浏览器
        },
      },
      {
        id: "pm",
        tools: {
          profile: "messaging",        // 基础：只有消息
          allow: ["read", "memory_search"],  // 额外允许读文件和记忆搜索
          deny: ["exec", "write", "edit", "apply_patch", "process", "browser"],
        },
      },
      {
        id: "cs",
        tools: {
          profile: "messaging",
          deny: ["exec", "write", "edit", "apply_patch", "read", "browser", "gateway"],
        },
      },
    ],
  },
}
```

#### 工具组速查（`group:*` 快捷写法）

| Group | 包含工具 |
|-------|---------|
| `group:runtime` | `exec`, `bash`, `process` |
| `group:fs` | `read`, `write`, `edit`, `apply_patch` |
| `group:sessions` | `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `session_status` |
| `group:memory` | `memory_search`, `memory_get` |
| `group:ui` | `browser`, `canvas` |
| `group:automation` | `cron`, `gateway` |
| `group:messaging` | `message` |
| `group:nodes` | `nodes` |
| `group:openclaw` | 所有内置 OpenClaw 工具 |

**用法示例：**

```json5
{
  tools: {
    sandbox: {
      tools: {
        allow: ["group:runtime", "group:fs", "group:sessions", "group:memory"],
      },
    },
  },
}
```

#### Tool Policy 8 层过滤链

完整的工具过滤顺序（每层只能**进一步限制**）：

```
1. Tool Profile（tools.profile / agents.list[].tools.profile）
2. Provider Tool Profile（tools.byProvider[provider].profile）
3. Global Tool Policy（tools.allow / tools.deny）
4. Provider Tool Policy（tools.byProvider[provider].allow/deny）
5. Agent-specific Tool Policy（agents.list[].tools.allow/deny）
6. Agent Provider Policy（agents.list[].tools.byProvider[provider].allow/deny）
7. Sandbox Tool Policy（tools.sandbox.tools / agents.list[].tools.sandbox.tools）
8. Subagent Tool Policy（tools.subagents.tools）
```

**核心规则：**
- **`deny` 永远优先**
- 如果 `allow` 非空，其他一切被视为 blocked
- 每一层只能进一步限制，**不能把上层 deny 的工具加回来**
- `/exec` 命令不能绕过 tool policy

---

### 1.3 Sandbox 隔离

**作用：** 进程级别隔离，工具在 Docker 容器中执行，而不是宿主机。

#### 三个关键参数

**mode（何时启用沙箱）：**

| 值 | 行为 |
|----|------|
| `"off"` | 不沙箱，一切在宿主机运行 |
| `"non-main"` | 非主 session 才沙箱（默认推荐） |
| `"all"` | 所有 session 都沙箱 |

> ⚠️ `"non-main"` 是基于 `session.mainKey`（默认 `"main"`），**不是 agent id**。群聊/频道有自己的 key，所以会被沙箱化。

**scope（多少个容器）：**

| 值 | 行为 |
|----|------|
| `"session"` | 每个 session 一个容器（最隔离） |
| `"agent"` | 每个 agent 一个容器（推荐） |
| `"shared"` | 所有共享一个容器 |

**workspaceAccess（沙箱能看到什么）：**

| 值 | 行为 |
|----|------|
| `"none"` | 看不到宿主 workspace，用沙箱自己的工作区 |
| `"ro"` | workspace 以只读方式挂载到 `/agent` |
| `"rw"` | workspace 以读写方式挂载到 `/workspace` |

#### 完整配置示例

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",          // 主 session 不沙箱，其他都沙箱
        scope: "agent",            // 每个 agent 一个容器
        workspaceAccess: "rw",     // 沙箱内可以读写 workspace
        backend: "docker",         // 用 Docker 做沙箱
        docker: {
          network: "none",         // 默认无网络（安全）
          // network: "bridge",    // 需要网络时打开
          binds: [                 // 额外挂载目录
            "/home/x/project-source:/source:ro",
          ],
        },
      },
    },
    list: [
      {
        id: "dev",
        sandbox: {
          mode: "all",             // 研发 agent：所有 session 都沙箱
          scope: "agent",
          docker: {
            network: "bridge",    // 研发需要网络下载依赖
            binds: ["/home/x/project:/project:rw"],
          },
        },
      },
      {
        id: "pm",
        sandbox: {
          mode: "all",
          scope: "agent",
          workspaceAccess: "ro",   // 产品经理只读
        },
        tools: {
          allow: ["read", "memory_search", "memory_get"],
          deny: ["exec", "write", "edit"],
        },
      },
    ],
  },
}
```

#### 沙箱构建

首次使用前需要构建沙箱镜像：

```bash
# 基础镜像（轻量）
scripts/sandbox-setup.sh

# 常用工具镜像（curl, jq, node, python3, git）
scripts/sandbox-common-setup.sh
```

设置镜像：

```json5
{
  agents: {
    defaults: {
      sandbox: {
        docker: {
          image: "openclaw-sandbox-common:bookworm-slim",
        },
      },
    },
  },
}
```

---

## 2. 三层叠加的优先级规则

```
Tool Profile → Global Tool Policy → Agent Tool Policy → Sandbox Tool Policy
```

**实际效果举例：**

```
全局: tools.profile = "coding"（全功能）
Agent: agents.list["pm"].tools.deny = ["exec", "write"]
Sandbox: tools.sandbox.tools.allow = ["read"]

→ PM agent 沙箱内只能用 read（exec 被 Agent 层 deny，write 也被 deny）
→ 即使全局是 coding profile，PM 也用不了 exec
```

**核心原则：**
1. `deny` 永远优先于 `allow`
2. `allow` 非空时，其他工具默认 blocked
3. 每层只能进一步限制，不能放松上层限制
4. `agents.list[].sandbox.tools.*` 设置后会**替换**全局的 `tools.sandbox.tools.*`（不合并！）

---

## 3. Docker 环境下的特殊注意事项

### 3.1 文件权限

容器以 `node` 用户（**uid 1000**）运行。如果宿主机 bind mount 的 owner 不是 1000，会出现 EACCES 错误。

```bash
# 修复权限（在宿主机执行）
sudo chown -R 1000:1000 /home/x/openclaw
```

### 3.2 容器内 vs 宿主机路径

| 对象 | 容器内路径 | 宿主机路径（你的情况） |
|------|-----------|---------------------|
| OpenClaw 状态 | `/home/node/.openclaw/` | `/home/x/openclaw/` |
| 配置文件 | `/home/node/.openclaw/openclaw.json` | `/home/x/openclaw/openclaw.json` |
| Agent workspace | `/home/node/.openclaw/workspace-<id>/` | `/home/x/openclaw/workspace-<id>/` |
| Session 记录 | `/home/node/.openclaw/agents/<id>/sessions/` | `/home/x/openclaw/agents/<id>/sessions/` |
| Auth 凭证 | `/home/node/.openclaw/agents/<id>/agent/auth-profiles.json` | `/home/x/openclaw/agents/<id>/agent/auth-profiles.json` |

### 3.3 沙箱套娃

你的 OpenClaw 已经跑在 Docker 容器里了。如果再开启 agent sandbox，就是：
- Gateway 容器（主容器）→ Agent sandbox 容器（沙箱容器）
- 沙箱容器需要访问 Docker socket：`/var/run/docker.sock`

```json5
// docker-compose.yml 或 docker-compose.extra.yml
{
  services: {
    "openclaw-gateway": {
      volumes: [
        "/home/x/openclaw:/home/node/.openclaw",
        "/var/run/docker.sock:/var/run/docker.sock",  // 沙箱需要
      ],
    },
  },
}
```

> ⚠️ **安全警告：** 挂载 `docker.sock` 等于给了容器宿主机控制权。只在信任的环境这样做。

### 3.4 CLI 执行命令

```bash
# 在宿主机通过 docker compose 执行
docker compose run --rm openclaw-cli status
docker compose run --rm openclaw-cli sandbox explain
docker compose run --rm openclaw-cli backup create
docker compose run --rm openclaw-cli agents list --bindings

# 或者 exec 进容器
docker compose exec openclaw-gateway bash
```

---

## 4. 数据备份

### 4.1 备份命令

```bash
# 完整备份（配置 + 凭证 + session + workspace）
openclaw backup create

# 备份到指定目录
openclaw backup create --output ~/backups

# 创建并验证完整性
openclaw backup create --verify

# 仅备份配置文件（最小体积）
openclaw backup create --only-config

# 排除 workspace（减少体积）
openclaw backup create --no-include-workspace

# 验证已有备份
openclaw backup verify ./2026-04-01T00-00-00-openclaw-backup.tar.gz

# 预览备份内容（不实际创建）
openclaw backup create --dry-run --json
```

**Docker 环境执行：**
```bash
docker compose run --rm openclaw-cli backup create --output /home/node/.openclaw/backups --verify
```

备份文件会写到容器内，因为映射到了宿主机，所以你在 `/home/x/openclaw/backups/` 就能找到。

### 4.2 备份内容清单

| 内容 | 路径 | 说明 |
|------|------|------|
| 主配置 | `openclaw.json` | 所有配置项 |
| Agent 凭证 | `agents/<id>/agent/auth-profiles.json` | OAuth / API keys |
| Session 记录 | `agents/<id>/sessions/*.jsonl` | 对话历史 |
| Workspace 文件 | `workspace-<id>/*` | SOUL.md / AGENTS.md / memory 等 |
| Cron 配置 | `cron/` | 定时任务 |
| 插件配置 | `plugins/` | 已安装插件 |

> ⚠️ 备份包含 **API keys 和 OAuth tokens**，备份文件要妥善保管！

### 4.3 Docker 环境备份实操

**方案 A：通过 openclaw-cli 备份（推荐）**

```bash
# 创建备份目录
mkdir -p /home/x/openclaw/backups

# 执行备份
docker compose run --rm openclaw-cli backup create \
  --output /home/node/.openclaw/backups \
  --verify

# 查看备份
ls -lh /home/x/openclaw/backups/
```

**方案 B：直接打包宿主机目录（更彻底）**

```bash
#!/bin/bash
# /home/x/scripts/openclaw-backup.sh

BACKUP_DIR="/home/x/backups/openclaw"
DATE=$(date +%Y%m%d_%H%M%S)
RETAIN_DAYS=30
SOURCE="/home/x/openclaw"

mkdir -p "$BACKUP_DIR"

# 停止 Gateway（确保数据一致性）
cd /path/to/openclaw-repo && docker compose stop openclaw-gateway

# 打包
tar -czf "$BACKUP_DIR/openclaw-${DATE}.tar.gz" \
  -C /home/x \
  openclaw/

# 重启 Gateway
cd /path/to/openclaw-repo && docker compose start openclaw-gateway

# 清理旧备份
find "$BACKUP_DIR" -name "*.tar.gz" -mtime +${RETAIN_DAYS} -delete

echo "[$(date)] Backup completed: openclaw-${DATE}.tar.gz"
```

> 💡 **方案 B 的好处：** 不依赖 OpenClaw 自身，即使 OpenClaw 挂了也能恢复。

**方案 C：Git 版本管理 workspace 文件**

```bash
cd /home/x/openclaw/workspace
git init
git add AGENTS.md SOUL.md TOOLS.md IDENTITY.md USER.md HEARTBEAT.md memory/ MEMORY.md
git commit -m "Initial workspace"
git remote add origin git@github.com:company/openclaw-workspace.git
git push -u origin main
```

**`.gitignore`：**
```gitignore
.DS_Store
.env
**/*.key
**/*.pem
**/secrets*
**/auth-profiles.json
```

### 4.4 自动备份方案

**crontab 配置：**

```cron
# 每天凌晨 3 点备份
0 3 * * * /home/x/scripts/openclaw-backup.sh >> /var/log/openclaw-backup.log 2>&1
```

**带通知的备份脚本（可选）：**

```bash
#!/bin/bash
BACKUP_DIR="/home/x/backups/openclaw"
DATE=$(date +%Y%m%d_%H%M%S)
RETAIN_DAYS=30
COMPOSE_DIR="/path/to/openclaw-repo"  # docker-compose.yml 所在目录

mkdir -p "$BACKUP_DIR"

# 执行备份
cd "$COMPOSE_DIR"
docker compose run --rm openclaw-cli backup create \
  --output /home/node/.openclaw/backups --verify

RESULT=$?

if [ $RESULT -eq 0 ]; then
    # 清理旧备份
    find "$BACKUP_DIR" -name "*.tar.gz" -mtime +${RETAIN_DAYS} -delete
    echo "[$(date)] ✅ Backup succeeded"
else
    echo "[$(date)] ❌ Backup FAILED!"
    # 可以在这里加告警：发邮件、发企微消息等
fi
```

### 4.5 灾难恢复

```bash
# 1. 在新机器上安装 Docker + OpenClaw
#    按官方文档走 Docker 部署流程

# 2. 停止新部署的 Gateway
cd /path/to/openclaw-repo && docker compose stop openclaw-gateway

# 3. 解压备份（覆盖新部署的数据）
tar -xzf /home/x/backups/openclaw-20260402_030000.tar.gz -C /home/x/

# 4. 修复权限
sudo chown -R 1000:1000 /home/x/openclaw

# 5. 启动 Gateway
cd /path/to/openclaw-repo && docker compose up -d

# 6. 验证
docker compose run --rm openclaw-cli doctor
docker compose run --rm openclaw-cli status
docker compose run --rm openclaw-cli agents list --bindings
```

---

## 5. Elevated Mode（越狱逃生通道）

当 agent 在沙箱中时，`elevated` 模式允许 `exec` 命令绕过沙箱直接在宿主机执行。

> ⚠️ **只影响 `exec` 命令**，不能绕过 tool policy 的 allow/deny。

### 配置

```json5
{
  tools: {
    elevated: {
      enabled: true,                    // 开启 elevated
      allowFrom: {
        weixin: ["o9cq801HinIDEYgHZtsAVC0whXIc"],  // 允许哪些用户使用
      },
    },
  },
}
```

### 使用方式

| 指令 | 效果 |
|------|------|
| `/elevated on` | 在宿主机执行，保留 exec 审批 |
| `/elevated full` | 在宿主机执行，**跳过** exec 审批 |
| `/elevated off` | 回到沙箱内执行 |
| `/elevated` | 查看当前状态 |

**内联用法：** `/elevated on run the deploy script`

### 安全建议

- 默认关闭（`enabled: false`）
- 只给信任的用户开白名单
- 生产环境建议用 `on`（保留审批），不要用 `full`
- 定期审计 elevated 使用记录

---

## 6. 调试和验证命令

```bash
# 查看全局沙箱状态
openclaw sandbox explain

# 查看特定 agent 的沙箱配置
openclaw sandbox explain --agent dev

# 查看特定 session 的沙箱状态
openclaw sandbox explain --session agent:main:main

# JSON 格式输出（方便程序解析）
openclaw sandbox explain --json

# 查看 agent 绑定关系
openclaw agents list --bindings

# 查看沙箱容器
docker ps --filter "name=openclaw-sbx-"

# 查看沙箱容器日志
docker logs openclaw-sbx-<agentId>

# 查看 Gateway 日志中的路由和沙箱信息
tail -f /home/x/openclaw/logs/gateway.log | grep -E "routing|sandbox|tools"

# 安全审计
openclaw security audit
openclaw security audit --deep

# 健康检查
openclaw doctor
openclaw doctor --fix
```

**Docker 环境执行：**
```bash
docker compose run --rm openclaw-cli sandbox explain --agent dev
docker compose run --rm openclaw-cli agents list --bindings
docker compose run --rm openclaw-cli security audit --deep
```

---

## 7. 常见坑和排错

### 7.1 "non-main" 模式下群聊被沙箱

**现象：** 群聊中的 agent 无法 exec

**原因：** `"non-main"` 基于 `session.mainKey`，群聊有自己的 key ≠ `"main"`

**解决：** 不想沙箱的 agent 设 `sandbox.mode: "off"`

### 7.2 Tool blocked by sandbox tool policy

**现象：** `exec` 被 blocked

**排查：**
```bash
openclaw sandbox explain --agent <id>
```

**解决（选一个）：**
- 关闭沙箱：`agents.list[].sandbox.mode = "off"`
- 在沙箱内允许：`agents.list[].tools.sandbox.tools.allow` 加入 `"exec"`
- 或从 deny 列表移除：`agents.list[].tools.sandbox.tools.deny` 移除 `"exec"`

### 7.3 Docker EACCES 权限错误

**原因：** 宿主机 bind mount 的 owner 不是 uid 1000

**解决：**
```bash
sudo chown -R 1000:1000 /home/x/openclaw
```

### 7.4 沙箱内找不到工具二进制

**原因：** 默认沙箱镜像很精简，没有 node/python/git 等

**解决：**
```bash
# 用带常用工具的镜像
scripts/sandbox-common-setup.sh
```

或在配置中设置 setupCommand：
```json5
{
  agents: {
    defaults: {
      sandbox: {
        docker: {
          setupCommand: "apt-get update && apt-get install -y curl jq git python3",
          network: "bridge",  // setupCommand 需要网络
        },
      },
    },
  },
}
```

### 7.5 sandbox.scope="shared" 时 per-agent binds 被忽略

**原因：** `scope: "shared"` 时，只有全局 binds 生效，per-agent binds 被忽略

**解决：** 需要不同挂载的 agent 用 `scope: "agent"`

---

## 8. 16 岗位企业配置模板

以之前笔记中的 16 个岗位为例，给出完整配置：

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",
        scope: "agent",
        workspaceAccess: "rw",
        backend: "docker",
        docker: {
          image: "openclaw-sandbox-common:bookworm-slim",
          network: "none",  // 默认无网络
        },
      },
    },
    list: [
      // 🔧 开发类岗位 — 全功能 coding
      {
        id: "dev", name: "研发助手",
        workspace: "~/.openclaw/workspace-dev",
        tools: { profile: "coding", deny: ["browser"] },
        sandbox: { mode: "all", docker: { network: "bridge" } },
      },
      {
        id: "dev-lead", name: "研发经理",
        workspace: "~/.openclaw/workspace-dev-lead",
        tools: { profile: "coding" },
        sandbox: { mode: "all", docker: { network: "bridge" } },
      },
      // 📋 管理类岗位 — 只读 + 消息
      {
        id: "ceo", name: "CEO 助手",
        workspace: "~/.openclaw/workspace-ceo",
        tools: {
          profile: "messaging",
          allow: ["read", "memory_search", "memory_get", "sessions_list", "sessions_history"],
          deny: ["exec", "write", "edit", "browser"],
        },
      },
      {
        id: "pm", name: "产品经理",
        workspace: "~/.openclaw/workspace-pm",
        tools: {
          profile: "messaging",
          allow: ["read", "memory_search", "memory_get"],
          deny: ["exec", "write", "edit", "browser"],
        },
        sandbox: { workspaceAccess: "ro" },
      },
      // 🔍 测试/运维 — 特定工具
      {
        id: "qa", name: "测试助手",
        workspace: "~/.openclaw/workspace-qa",
        tools: { profile: "coding", deny: ["write", "edit", "browser"] },
        sandbox: { mode: "all", docker: { network: "bridge" } },
      },
      {
        id: "ops", name: "运维助手",
        workspace: "~/.openclaw/workspace-ops",
        tools: { profile: "coding" },
        sandbox: { mode: "all", docker: { network: "bridge" } },
      },
      // 💰 财务/销售/客服 — 纯消息
      {
        id: "finance", name: "财务助手",
        workspace: "~/.openclaw/workspace-finance",
        tools: {
          profile: "messaging",
          allow: ["read"],
          deny: ["exec", "write", "edit", "browser", "gateway"],
        },
      },
      {
        id: "sales", name: "销售助手",
        workspace: "~/.openclaw/workspace-sales",
        tools: { profile: "messaging", deny: ["exec", "write", "edit", "browser", "gateway"] },
      },
      {
        id: "cs", name: "客服助手",
        workspace: "~/.openclaw/workspace-cs",
        tools: {
          profile: "messaging",
          deny: ["exec", "write", "edit", "apply_patch", "read", "browser", "gateway"],
        },
      },
      // ... 其他岗位类似
    ],
  },

  // 渠道路由
  bindings: [
    {
      agentId: "dev",
      match: { channel: "weixin", peer: { kind: "direct", id: "dev-user-id" } },
    },
    {
      agentId: "cs",
      match: { channel: "weixin", peer: { kind: "group", id: "cs-group-id" } },
    },
  ],

  // 安全设置
  session: {
    dmScope: "per-channel-peer",  // 多用户场景必须开启
  },
  tools: {
    elevated: {
      enabled: false,  // 默认关闭，按需开启
    },
  },
};
```

---

## 快速参考卡

| 你想做什么 | 配置位置 | 示例值 |
|-----------|---------|--------|
| 隔离 agent 文件 | `agents.list[].workspace` | `"~/.openclaw/workspace-dev"` |
| 限制工具 | `agents.list[].tools.deny` | `["exec", "write"]` |
| 只读 agent | `agents.list[].tools.allow` | `["read"]` |
| 沙箱化 agent | `agents.list[].sandbox.mode` | `"all"` |
| 每 agent 一个容器 | `agents.list[].sandbox.scope` | `"agent"` |
| 沙箱内允许 exec | `agents.list[].tools.sandbox.tools.allow` | `["exec"]` |
| 挂载外部目录 | `sandbox.docker.binds` | `["/data:/data:ro"]` |
| 关闭沙箱网络 | `sandbox.docker.network` | `"none"` |
| 备份所有数据 | CLI | `openclaw backup create --verify` |
| 查看沙箱状态 | CLI | `openclaw sandbox explain` |
| DM 隔离 | `session.dmScope` | `"per-channel-peer"` |

---

_最后更新：2026-04-02 | 适用 OpenClaw 最新版本_
