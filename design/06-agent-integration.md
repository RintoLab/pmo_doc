# Pi Agent 集成

我们不自研 AI agent，而是在服务器上部署 [Pi coding agent](https://pi.dev)，通过它的 RPC 模式集成。这份文档写清楚集成的每个环节，以及核实过的协议细节与陷阱。

---

## 1. 为什么是 pi

| 需求 | pi 的对应能力 |
|---|---|
| 程序化驱动，无 TUI | `pi --mode rpc`，stdio 上的 JSONL 协议 |
| 会话持久化与恢复 | append-only JSONL session 文件，`--session-dir` 可指定 |
| 自定义工具 | TypeScript extension 注册 |
| 打断与追加指令 | `abort` / `steer` / `follow_up` 命令 |
| 读真实代码 | 本身就是 coding agent，自带 read / grep / bash |
| 多模型 | 20+ provider，`set_model` 可运行时切换 |

代价是 pi 的两个设计取向要我们自己兜住：**没有 MCP**（自定义工具只能走 extension）、**没有权限弹窗**（假定跑在容器里）。

---

## 2. RPC 协议要点

启动：`pi --mode rpc [--session-dir DIR] [--provider P] [--model M]`

### 命令（写 stdin）

| 命令 | 用途 |
|---|---|
| `prompt` | 发送用户输入，可带 `streamingBehavior`（`steer` / `followUp`） |
| `steer` | agent 执行中插入指令，在当前工具调用完成后送达 |
| `follow_up` | 排队消息，等 agent 空闲后处理 |
| `abort` | 中止当前操作 |
| `get_state` | 查配置、模型、是否在流式输出、队列情况 |
| `new_session` / `switch_session` | 新建 / 切换会话 |
| `set_model` | 切换 provider / model |
| `set_thinking_level` | `off` ~ `max` |
| `get_entries` | 增量拉取会话条目（支持 `since`） |

所有命令支持可选 `id` 字段做请求响应关联，响应里带回同一个 `id`。

### 事件（读 stdout）

| 事件 | 用途 |
|---|---|
| `agent_start` / `agent_end` / `agent_settled` | 生命周期标记 |
| `turn_start` / `turn_end` | 一个推理+工具循环 |
| `message_update` | 流式增量（`text_start` / `text_delta` / `text_end`、thinking、tool call） |
| `tool_execution_start` / `_update` / `_end` | 工具调用生命周期 |
| `queue_update` | steering / follow-up 队列变化 |
| `compaction_start` / `_end` | 上下文压缩 |
| `auto_retry_start` / `_end` | 瞬时错误重试 |

`message_update` 的 `text_delta` 是我们推给前端做打字机效果的数据源。

### JSONL 解析陷阱（重要）

pi 的文档明确要求：**只按 `\n` 切分**记录，并特别警告 Node 的 `readline` 不合规（它会在 U+2028 等 Unicode 分隔符处切分）。

**Elixir 侧的结论**：

```elixir
# 正确：binary 模式，自己缓冲切分
Port.open({:spawn_executable, path}, [:binary, :exit_status, args: [...]])

# 错误：不要用这些
[{:packet, :line}]   # 长行会被截断
[{:line, 4096}]      # 同上，超长行被切成多条
```

原因：我们的 prompt 会把整篇文档全文注入，加上可能的 base64 图片，**超长行是必然的**，不是边界情况。必须在 GenServer 里维护一个缓冲区，收到数据后按 `"\n"` 分割，最后一段留在缓冲里等下次。

---

## 3. 进程管理：MuonTrap + Port

### 用 MuonTrap，但不用 `MuonTrap.Daemon`

**核实结果**：`MuonTrap.Daemon` 是**单向**的——stdout 只走 Logger（`:log_level` / `:log_transform` 等选项），**没有任何 stdin 写入函数**。它设计用于单向的进程监管，无法承载 RPC 的双向协议。

正确用法是 `MuonTrap.muontrap_path/0` 拿到 muontrap 包装二进制，自己开 Port：

```elixir
port = Port.open(
  {:spawn_executable, MuonTrap.muontrap_path()},
  [
    :binary,
    :exit_status,
    args: [
      "--delay-to-sigkill", "500",
      # Linux 上可选：cgroup 资源限制
      "--cgroup-controller", "memory",
      "--cgroup-path", "pmo/agent/#{runner_id}",
      "--",
      "pi", "--mode", "rpc", "--session-dir", session_dir
    ],
    env: credential_env
  ]
)
```

### MuonTrap 给了我们什么

| 保证 | 为什么关键 |
|---|---|
| **BEAM 侧进程死，OS 进程一定跟着死**（SIGTERM → `--delay-to-sigkill` 后 SIGKILL） | 常驻 + 溢出模型下，Runner 崩溃/重启绝不能留下一堆孤儿 pi 进程持续调用 API 烧钱 |
| cgroup 资源限制（Linux） | 给单个 agent 的 CPU / 内存设上限，防止一个跑飞的会话拖垮整机 |

**这解决的正是我们最怕的问题。** 裸 `Port.open` 在 BEAM 异常退出时会留下孤儿进程；对一个会持续消耗付费 API 的子进程来说，这不是"资源泄漏"级别的问题，而是账单级别的问题。

---

## 4. OTP 结构

```
Pmo.Agent.Supervisor
├── Pmo.Agent.Registry            (Registry, keys: :unique)
├── Pmo.Agent.RunnerSupervisor    (DynamicSupervisor)
│   ├── Runner{project_a, :resident}
│   ├── Runner{project_a, :overflow_1}
│   └── Runner{project_b, :resident}
└── Pmo.Agent.PoolManager         (GenServer：调度、溢出决策、空闲回收)
```

### `Pmo.Agent.Runner`

一个 GenServer 包一个 muontrap-wrapped pi Port。状态：

| 字段 | 用途 |
|---|---|
| `port` | Port 引用 |
| `buffer` | JSONL 切分缓冲区（未完整的最后一行） |
| `pending` | `%{request_id => from}`，命令响应关联 |
| `current_session` | 当前 pi session id |
| `streaming?` | 是否在输出中 |
| `conversation_id` | 当前服务的会话 |
| `idle_since` | 空闲起始时间，用于回收判断 |

职责：

- 序列化命令写 stdin（一行一个 JSON + `\n`）
- 读 stdout，缓冲切分，解析事件
- 把 `message_update` 的 delta 广播到 `conversation:<id>` Channel
- 把 `tool_execution_*` 事件记录到 `conversation_messages.tool_calls`
- Port 退出时（`:exit_status`）通知 PoolManager 并终止自己

### `Pmo.Agent.PoolManager`

调度策略：

```
请求到来（project_id, conversation_id）:
  1. 找该项目的常驻 Runner
  2. 若常驻空闲 → 用它
  3. 若常驻忙 → 找空闲的溢出 Runner
  4. 若没有空闲溢出 Runner 且未达上限 → 起一个新的溢出 Runner
  5. 若已达上限 → 入队，向前端推"排队中，前面还有 N 个"
```

- **常驻**：每项目恒定 1 个，不因空闲而回收（保证首次响应快）
- **溢出**：按需启动，空闲超过 TTL 后回收
- 上限与 TTL 的具体取值待定（见 [10](10-open-questions.md)）

**为什么单人使用也需要溢出**：MVP 只有一个使用者（见 [decisions D6](decisions.md)），但并发依然存在——**一个人可以并行推进多篇文档**：踢完文档 A 的生成任务，不等它跑完就去讨论文档 B，A 还在后台产出。这正是"后台长跑"（下文）作为一等特性的直接结果。所以溢出不是为多人准备的，是为一个人的并行工作流准备的。

同理，`queue_position` 推给前端的"前面还有 N 个"，在单人场景下指的是**你自己排在前面的请求**。

### 崩溃与恢复

pi 侧的 session 是 **append-only JSONL 文件**，持久化在 `--session-dir` 指向的项目专属目录。因此：

- Runner 崩溃**不丢会话历史**
- 重启后用 `switch_session` 带上 `conversations.pi_session_id` 即可恢复上下文
- 可以用 `get_entries` 的 `since` 参数增量同步，把 pi 侧新增的条目补写到 `conversation_messages`（用 `pi_entry_id` 对齐，避免重复）

### 打断

用户在页面上点"停止" → `abort` 命令。已经提交的 block ops 不回滚——那是已经落库的版本，撤销要靠新的反向 ops（见 [03](03-doc-versioning.md)）。

### 后台长跑

**允许用户发起后离开页面**，agent 在后台继续产出。这是这个系统的基本工作方式，不是边缘场景：

- Runner 不因为 Channel 断开而中止
- 产出落库后触发 `notification_events` → Webhook 外推（见 [07](07-notifications.md)）
- 用户回来时通过 `get_entries` / `conversation_messages` 补齐错过的输出

---

## 5. 会话模型

### 两种 scope

| scope | 绑定 | 生命周期 | 注入内容 |
|---|---|---|---|
| `:document` | 一篇文档一个**默认长期会话** | 定稿时归档，下次讨论新起 | 项目概览 + 文档全部 block + 未解决批注 + 本轮 feedback + 代码仓库路径 |
| `:annotation` | 针对某条独立批注单开 | 讨论完可归档 | 目标 block 及邻近上下文 + 该批注的讨论历史 |

**不变量**（见 [02](02-domain-model.md)）：

- 一篇文档在 `:document` scope 下最多一个 `:active` 会话
- 一条批注在 `:annotation` scope 下最多一个 `:active` 会话

### 为什么批注要能单开会话

某条批注涉及需要来回澄清的技术决策时，在文档主会话里讨论会有两个问题：污染主会话的上下文，以及每轮都要注入整篇文档（浪费 token 且容易让 AI 跑偏）。

单开会话后只注入目标 block 附近的内容，**聚焦且省 token**。

### 会话与 pi session 的映射

`conversations.pi_session_id` ↔ pi 侧的 session。Runner 服务不同会话时用 `switch_session` 切换。

`--session-dir` 指向**项目专属目录**（如 `/var/pmo/sessions/<project_id>/`），这样常驻 Runner 与溢出 Runner 共享同一份会话存储，切换会话时不会找不到文件。

---

## 6. extension 工具集 = block API 的封装

### 核心立场：AI 从不接触文档文件

**文档不在文件系统上。** pi 自带的 `read` / `write` / `edit` 工具对文档**完全无效**。文档只以 API 资源形式存在，AI 只能通过下面这组工具操作它。

这不是"限制 AI"，而是把 AI 的写入收敛到唯一守门点上——乐观锁、批注联动、任务溯源、版本记录，全都挂在这个入口上（见 [03](03-doc-versioning.md)）。

### 工具面

| 工具 | 参数 | 返回 |
|---|---|---|
| `pmo_list_docs` | — | 文档树（id、title、status、current_version） |
| `pmo_get_blocks` | `doc_id` | block 列表（id、kind、content、position）+ `current_version` |
| `pmo_apply_block_ops` | `doc_id`、`base_version`、`ops[]` | 新版本号，或 `409 stale_document` + diff |
| `pmo_resolve_annotation` | `annotation_id`、`note` | 批注状态变为 `:addressed` |
| `pmo_create_tasks` | `document_id`、`tasks[]`（含层级、依赖、估时、来源 block） | 创建的任务 id 列表，或成环错误 |

`ops` 的格式见 [03](03-doc-versioning.md)。

**后置工具（MVP 不实现）**：`pmo_search(query)` —— 项目内检索。因为知识库检索能力降级后置（见 [09](09-architecture.md)），这个工具在 MVP 阶段不提供，或只做基于 `LIKE` 的简易匹配。**注入策略不依赖它**——预注入的内容由文档树关系明确决定，不是搜出来的。

### 传输方式

**默认走 HTTP 内部 API。** 理由：

- 请求响应语义天然匹配工具调用（工具要同步拿到结果）
- 无状态，鉴权简单（一个 Bearer header）
- extension 实现极简，一个 `fetch` 就够

**备选是 Phoenix Channel 长连**，仅当需要**服务端主动向 agent 侧推事件**时才引入——例如"人刚刚驳回了这一轮，让 agent 立即知道并调整"。

MVP 先做 HTTP。Channel 列为可选增强，列入[待定问题](10-open-questions.md)。

### 鉴权

每次会话签发**短期 scoped token**，限定：

- 项目范围（只能操作这个项目的资源）
- 操作范围（能改哪些文档、能不能建任务）
- 有效期（会话生命周期 + 缓冲）

**pi 没有权限弹窗机制**，agent 想调什么工具就调什么工具。越权只能靠 token scope 与服务端校验兜住——所以每个工具端点都必须独立校验 token 的 scope，不能假定"能调到这个工具就说明有权限"。

### extension 的部署

装在服务器的 `.pi/extensions/`（项目级）或 `~/.pi/agent/extensions/`（全局）。extension 需要知道：

- PMO 内部 API 的 base URL（环境变量注入）
- 当前会话的 scoped token（环境变量注入，Runner 启动时按会话设置）

---

## 7. 上下文预注入

**策略已定：服务端预注入，不靠 agent 自主探索文档。**

理由：确定性。让 AI 自己去 `pmo_list_docs` + `pmo_get_blocks` 探索，它可能读错文档、可能漏读、可能反复读同一份浪费 token。预注入保证每轮它看到的东西是我们决定的。

### `:document` 会话每轮注入什么

```
1. 项目概览          projects.description
2. 当前文档全部 block  每块前标 <!-- block:01HXXX... -->
3. 未解决独立批注清单   status in [:open]，含 anchor_quote 与 body
4. 本轮评审 feedback   review_rounds.decision_note（若有）
5. 代码仓库挂载路径     /workspace/<repo_name>，提示可用 read/grep 探索
```

block id 标记是关键——AI 必须知道每段的 id 才能提 `update` op。

### `:annotation` 会话每轮注入什么

```
1. 目标 block 及邻近上下文（前后各 N 块）
2. 该批注的 body 与全部 annotation_replies
3. 文档标题与所在位置（让 AI 知道这段在整体中的角色）
```

### 常驻会话的上下文膨胀问题

预注入 + 长期会话有个必然的副作用：**会话历史里会累积多份文档全文快照**。三个应对手段一起用：

| 手段 | 做法 |
|---|---|
| 版本声明 | 每次注入的块带版本号，并明确声明"以最新注入为准，此前注入的版本已作废" |
| auto compaction | 开启 pi 的自动上下文压缩 |
| 定稿即换会话 | 文档定稿时归档 `:document` 会话，下次讨论 `new_session`。**定稿是天然的分界点** |

第三条最有效——定稿意味着一个阶段的共识已经达成，之前的往返讨论对下个阶段没有价值。

### 注入内容也要落库

每轮注入的内容记为一条 `conversation_messages`（`role == :system_injection`）。用途是事后排查："AI 当时看到了什么？" 没有这个记录，AI 行为异常时无法定位是模型问题还是注入问题。

---

## 8. 代码仓库

### 同步

- Oban 定时任务 + 可选的 git webhook 触发
- `git clone --bare` + 定期 `fetch`
- 从 bare 仓库 checkout 一个 worktree，**以只读方式**挂进 agent 工作目录 `/workspace/<repo_name>`
- 同步状态与错误记在 `project_repos`（`sync_status` / `last_sync_error`）

### agent 怎么用

用 pi 自带的 `read` / `grep` / `bash`（只读命令）探索代码。**这是保留 coding agent 属性的唯一用途**——用真实代码提升计划质量与估时准确度。

### 严格只读

系统**不向这些仓库写入任何东西**：不建分支、不提交、不推送。代码审核明确是非目标（见 [00](00-overview.md)）。

---

## 9. 安全

pi 的设计前提是"跑在容器里"——它没有权限确认机制。我们必须自己把边界画出来：

| 层 | 措施 |
|---|---|
| 进程隔离 | agent 跑在容器内 |
| 文件系统 | 代码仓库只读挂载；session 目录可写；无其他挂载 |
| 资源 | MuonTrap cgroup 限 CPU / 内存 |
| 生命周期 | MuonTrap 保证 BEAM 死则进程死 |
| 网络 | 出网范围收紧到 LLM provider + PMO 内部 API |
| 数据写入 | 只能通过 scoped token 调 block ops API，服务端逐个端点校验 scope |

---

## 10. pi 凭据与模型配置

这一块核实过 pi 的实际机制，分两级设计。

### pi 的凭据机制（已核实）

**优先级**：

```
1. 运行时 override（--api-key 等 CLI flag）
2. 环境变量（ANTHROPIC_API_KEY / OPENAI_API_KEY / …）
3. ~/.pi/agent/auth.json
```

**OAuth**：多数 provider（Anthropic / Google / OpenAI）走 **PKCE** 浏览器握手，GitHub Copilot 走 **device flow**。两者都由交互式 `/login` 命令触发。

**`auth.json` 自带文件锁**处理并发访问——这对我们是利好：常驻 Runner 与多个溢出 Runner 共享同一份 `auth.json` 是安全的。

**硬约束**：**RPC 模式没有交互式命令**，所以 `/login` 在 RPC 下不可用。这决定了下面的分级方案。

### 基线（一定支持）：目标机器自管

凭据完全由服务器上的 pi 配置管理，PMO 不介入。运维在服务器上先跑一次 `pi` 交互登录，之后 PMO 启动的 Runner 直接复用 `auth.json`。

`agent_credentials` 表里以 `kind == :external` 记一条占位声明，仅用于在页面上展示"这个 provider 由外部管理"。

### MVP 内配置：API key

PMO 提供 API key 配置界面：

- 存 `agent_credentials`（`kind == :api_key`，`api_key` 加密存储）
- Runner 启动时以**环境变量**注入（或 `--api-key` flag）
- **这条路完全不依赖 pi 的内部文件格式**，是最稳的

### OAuth：MVP 做引导式

不自己实现 OAuth。做法：

- 页面给出"在服务器上执行 `pi` 并完成登录"的操作指引
- **探测** `~/.pi/agent/auth.json` 的存在性与 token 过期时间，展示登录状态（已登录 / 未登录 / 即将过期）
- 过期时通过 Webhook 告警

### 增强项（期望但有风险）

在 PMO 内直接完成 device OAuth 并写入 `auth.json`。

**风险**：耦合 pi 的私有文件格式与锁协议。`auth.json` 不是公开 API，pi 升级即可能失效。列入[待定问题](10-open-questions.md)。

### 模型配置

| 层级 | 配置 |
|---|---|
| 全局 | 默认 provider + model + thinking level |
| 项目级 | `projects.agent_model` / `agent_thinking_level` 覆盖全局；nil 表示继承 |

运行时通过 `set_model` / `set_thinking_level` 命令生效。

**不做用量计量**——已知缺口。pi 的 assistant 消息里带 `usage`（input / output / cacheRead / cacheWrite / cost），数据是有的，只是我们不采集入库。如果日后要做，接入点就在 Runner 处理 `message_update` 事件的地方。
