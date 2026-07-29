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
      # cgroup 只用来分组，好一次杀干净整棵进程树
      # 注意：不配 --cgroup-controller，不设任何资源限额
      "--cgroup-path", "pmo/agent/#{runner_id}",
      "--",
      "pi", "--mode", "rpc", "--session-dir", session_dir
    ]
  ]
)
```

### 为什么要 MuonTrap：只剩两条理由，但都成立

原设计给的理由（"防孤儿 pi 持续调用 API，是账单级问题" + "cgroup 资源限额"）**两条都不成立**，2026-07-29 重新评估后换成了下面这两条。旧理由为什么错，见 [D12](decisions.md) 的重估段。

#### 理由一：pi 会产生孙子进程，裸 Port 管不到

pi 是 coding agent，**自带 `bash` 工具**，所以它下面是一棵进程树。

而 Unix 的默认语义是：**父进程死不会连带杀死子进程**——子进程被重新挂到 PID 1 名下继续跑。没有级联终止这回事。

平时在终端里 Ctrl-C 能杀干净，靠的是**另一套机制**：tty 驱动给整个**前台进程组**发信号，pi 和它拉起的 `grep` 都在同一个组里。而我们这边：

| 条件 | 终端里手动跑 | `Port.open` spawn |
|---|---|---|
| 有控制终端（tty） | 有 | **没有** |
| 关闭时发信号 | tty 广播给整个进程组 | **Erlang 只关管道，不发任何信号** |

所以"手动跑没问题"这个经验**不能外推到我们的场景**——那是 tty 给的，不是父子关系给的。

#### 理由二：MuonTrap 的 wrapper 是独立进程，能覆盖 BEAM 硬崩溃

这一条是自己写代码补不上的：

| 场景 | MuonTrap | 自己写 `setsid` + 杀进程组 |
|---|---|---|
| Runner 正常终止 | ✓ | ✓ |
| Runner 崩溃被 supervisor 重启 | ✓ | ✓（`terminate/2` 里做） |
| **整个 BEAM 被 SIGKILL** | **✓**——muontrap 是独立进程，管道一断它自己动手 | **✗**——清理代码根本没机会跑 |

要自己覆盖最后一行，就得再造一个监护进程——那就是在重写 MuonTrap。

### cgroup 只用来分组，不设资源限额

**明确不做 CPU / 内存限制**（2026-07-29 决定）。但 cgroup 有两个用途，只用其中一个：

| cgroup 的用途 | 用不用 |
|---|---|
| 设资源限额（`cpu.max` / `memory.max`） | **不用** |
| 纯粹做**进程分组**，好一次把整棵树杀干净 | **用**——这正是理由一要的 |

所以 `--cgroup-path` 要配（建组），`--cgroup-controller` 与任何限额参数都不配。

**MuonTrap 的进程树回收就是 cgroup 实现的**，两者不是独立能力——没有 cgroup 时它退化为只杀直接子进程。这一点决定了下面的注意事项。

### 两个必须知道的前提

| 前提 | 影响 |
|---|---|
| **cgroup 需要 Linux + 写权限** | 容器里要 cgroup 委派或特权。拿不到时 MuonTrap 退化为只杀直接子进程，孙子进程仍可能逃逸。见 [Q19](10-open-questions.md) |
| **macOS 没有 cgroup** | 开发机上行为与生产不一致。**不要在 mac 上验证进程树回收**，会得到假的结论 |

**退化时可以接受吗**：可以。按 [§8](#8-代码仓库)，pi 只跑只读探索命令（`read` / `grep`），逃逸的都是短命、自限的进程，不是常驻服务。影响是"一个 `grep -r` 多跑几十秒"，不是资源泄漏。所以拿不到 cgroup 委派不阻塞上线，只是少一层保障。

### MuonTrap 不负责的事：状态恢复

这两件事必须分开看，混起来会得出"MuonTrap 对 pi 不合适"的错误结论：

| 关心的问题 | 由谁解决 |
|---|---|
| Runner 死了，pi 及其 bash 子进程会不会赖着不走 | **MuonTrap**（cgroup 分组回收，见上一节） |
| Runner 重启后，之前聊到一半的上下文还在不在 | **pi 的 session 文件**（`switch_session` 重挂，见下文「崩溃与恢复」） |

**为什么不能让 pi 进程活过 BEAM 重启**：pi 的 RPC 是 **stdio 协议**，stdin/stdout 天然绑定在开 Port 的那个父进程上。BEAM 一重启，管道就没了，新起的 Runner 没有任何办法"接回"一个还活着的 pi 进程（除非在 pi 外面套一层 socket 代理，那是另一个工程）。

所以模型只有一种：**进程随 Runner 生死，上下文靠 session 恢复。** MuonTrap 保证前半句不留尾巴，`switch_session` 保证后半句不丢内容。两者是叠加关系，不是二选一。

真正没定的不是"用不用 MuonTrap"，而是**被打断的那一轮怎么收尾**——见 [Q15](10-open-questions.md)。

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

**MVP 不设溢出数量上限**（2026-07-29 决定）。理由：并发来自人的交互，而只有一个人——同时推进三五篇文档已经是上限，不存在需要排队的场景。硬设一个数字只会在真触发时变成莫名其妙的阻塞。

所以上面调度策略的第 5 步（"已达上限 → 入队"）**在 MVP 里不会发生**，但代码路径保留：`queue_position` 的推送机制留着，日后要限流时只需把上限从"无穷"改成一个数。

**空闲 TTL 保留**——不回收的话 Runner 数会随文档数单调增长，每个都常驻内存。TTL 给个宽松默认（如 30 分钟）即可，不必调参。

**池按 `project_id` 分组，不按 agent actor 细分。** 一个项目可以有多个 AI actor（见 [D18](decisions.md)），但 Runner 不必一个 actor 一个——pi 支持运行时 `set_model`，system prompt 随 session 走，所以同一个 Runner 可以靠 `switch_session` + `set_model` 服务不同 persona 的会话。**前提是切换开销足够小**，否则常驻 Runner 省下的冷启动会被频繁切换吃掉。这条并入 [Q8](10-open-questions.md) 的实测项。

**为什么单人使用也需要溢出**：MVP 只有一个使用者（见 [decisions D6](decisions.md)），但并发依然存在——**一个人可以并行推进多篇文档**：踢完文档 A 的生成任务，不等它跑完就去讨论文档 B，A 还在后台产出。这正是"后台长跑"（下文）作为一等特性的直接结果。所以溢出不是为多人准备的，是为一个人的并行工作流准备的。

**同一个道理在任务侧也成立**：实际干活的是 AI，人可以同时推进多个任务。所以任务排程的并行度**不是 1**——见 [05 §9](05-task-management.md)。这两处必须保持一致，否则甘特图会把一个能多线并行的人排成串行。

同理，`queue_position` 推给前端的"前面还有 N 个"，在单人场景下指的是**你自己排在前面的请求**。

### 崩溃与恢复

pi 侧的 session 是 **append-only JSONL 文件**，持久化在 `--session-dir` 指向的项目专属目录。因此：

- Runner 崩溃**不丢会话历史**
- 重启后用 `switch_session` 带上 `conversations.pi_session_id` 即可恢复上下文
- 可以用 `get_entries` 的 `since` 参数增量同步，把 pi 侧新增的条目补写到 `conversation_messages`（用 `pi_entry_id` 对齐，避免重复）

### 被打断那一轮怎么收尾：重启 session 后重发最后一次 prompt

**策略已定**（2026-07-29）：崩溃时正在流式输出的那一轮会在 session 文件里留下一条半截的 assistant 消息。恢复动作是——

```
1. switch_session 挂回 conversations.pi_session_id
2. 重新做一次上下文预注入（此时文档已是最新状态）
3. 把 conversation_messages 里最后一条 :user 消息重新发一遍
```

不需要新字段，最后一次 prompt 从 `conversation_messages` 取即可。

**为什么重发是安全的**，而不是"可能重复写文档"：

| 担心 | 为什么不成立 |
|---|---|
| 半截那轮已经调过 block ops，重跑会重复提交 | **上面第 2 步会重新注入**。重发时 AI 看到的是**已经包含它上次改动**的最新文档，它不会再改一遍——就像人重新看一眼发现已经改好了 |
| `base_version` 会不会打架 | 不会。AI 拿到的就是最新版本号 |
| 半截的 assistant 消息留在历史里 | 留着无妨，它是真实发生过的。UI 上标为"已中断"即可 |

**关键前提是恢复流程里的第 2 步。** 注入是**按会话**做的（见 §7），不是每轮自动重来——所以幂等性不是白来的，它靠的是恢复路径上这次显式重注。**实现时这一步不能省**，省了 AI 就会基于崩溃前的旧视图重跑一遍。

**进程要冷启动一次**（耗时待实测，见 [Q8](10-open-questions.md)），这是恢复的唯一实际代价。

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
| `:annotation` | 针对某条批注单开 | 讨论完可归档 | 该批注全部锚点 block 及邻近上下文 + 该批注的讨论历史 |

**不变量**（见 [02](02-domain-model.md)）：

- 一篇文档在 `:document` scope 下最多一个 `:active` 会话
- 一条批注在 `:annotation` scope 下最多一个 `:active` 会话

### 为什么批注要能单开会话

某条批注涉及需要来回澄清的技术决策时，在文档主会话里讨论会有两个问题：污染主会话的上下文，以及**主会话的上下文里压着整篇文档**（讨论一个细节却带着全文，容易让 AI 跑偏）。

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

**HTTP 与 Channel 同时支持，背后是同一套 handler。**（2026-07-29 定）

原设计是"先做 HTTP，Channel 列为待定的可选增强"。改为两个都做，因为**它们的差别只在传输层**：

```
extension ──HTTP──┐
                  ├──→ 同一个 BlockOps handler ──→ 同一套校验与事务
extension ─Channel┘
```

| | HTTP | Channel |
|---|---|---|
| 工具调用（请求响应） | ✓ 天然匹配 | ✓ 也能做 |
| **服务端主动推事件给 agent** | ✗ 做不到 | **✓ 这是它存在的理由** |
| 鉴权 | 一个 Bearer header | 连接时握手一次 |
| extension 实现 | 一个 `fetch` | 一个 socket 客户端 |

**Channel 解决的具体场景**：人刚驳回了这一轮，或者文档被另一个 Runner 改了——agent 需要**立刻知道**，而不是白干一段活之后在下一次 `pmo_apply_block_ops` 撞 409 才发现。

**共用 handler 是这条能成立的前提**。传输是两条，业务逻辑必须是一份——否则就变成两套校验，[D2](decisions.md)「唯一写入面」这个保证就破了。实现时 handler 不能感知自己是被谁调起来的。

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

理由：确定性。让 AI 自己去 `pmo_list_docs` + `pmo_get_blocks` 探索，它可能读错文档、可能漏读、可能反复读同一份浪费 token。预注入保证它看到的东西是我们决定的。

### 粒度是会话，不是轮次

**上下文在会话开始时组装并注入一次，之后的来回对话不重复注入**——那些内容已经在 pi 的 session 历史里了。

重新组装是**事件驱动**的，触发点就这几个：

| 触发 | 为什么必须重注 |
|---|---|
| 会话创建 | 起点 |
| **崩溃恢复**（`switch_session` 之后） | 期间文档可能已变，不重注 AI 就基于旧视图动手。**这一步不能省**，[Q15](10-open-questions.md) 的重发幂等性靠的就是它 |
| 新一轮评审 feedback 到达 | 新信息，AI 没见过 |
| 新批注提交 | 同上 |
| 文档被**其它会话 / 其它 Runner** 改动 | 否则 AI 手上的 `base_version` 已过期，提交必撞 409 |

普通的一问一答**不触发**。AI 若想主动确认最新状态，随时可以调 `pmo_get_blocks`——那是逃生口，不是常规路径。

**实现时最容易搞错的就是这个粒度**：写成每轮注入，成本白白翻几倍且上下文迅速被重复快照撑爆；写成只在创建时注入一次，AI 会在文档已变的情况下继续按旧视图工作。**按上表的事件触发**。

### `:document` 会话注入什么

```
1. 项目概览          projects.description
2. 当前文档全部 block  每块前标 <!-- block:01HXXX... -->
3. 未解决批注清单     status in [:open]，含各锚点的 anchor_quote 与 body
                    零锚点的整体意见单列一段（它不属于任何 block）
4. 本轮评审 feedback   review_rounds.decision_note（若有）
5. 代码仓库挂载路径     /workspace/<repo_name>，提示可用 read/grep 探索
```

block id 标记是关键——AI 必须知道每段的 id 才能提 `update` op。

**重注时带上版本号**，并声明"以本次注入为准，此前注入的版本已作废"。一个会话里通常只有一两份快照，但重注确实会产生第二份，这句声明消除歧义。

### `:annotation` 会话注入什么

```
1. 该批注全部锚点 block 及邻近上下文（前后各 N 块）
2. 该批注的 body 与全部 annotation_replies
3. 文档标题与所在位置（让 AI 知道这段在整体中的角色）
```

### 长会话的上下文膨胀

按会话注入之后，**膨胀的主因不再是重复快照，而是对话往返本身**（加上少量重注）。两个手段：

| 手段 | 做法 |
|---|---|
| auto compaction | 开启 pi 的自动上下文压缩 |
| **定稿即换会话** | 文档定稿时归档 `:document` 会话，下次讨论 `new_session`。**定稿是天然的分界点** |

第二条最有效——定稿意味着一个阶段的共识已经达成，之前的往返讨论对下个阶段没有价值。

早前版本还列了第三条"版本声明作废旧注入"作为**膨胀对策**，那是把它当成"每轮都注入"的补救。现在版本声明仍然要写（见上），但它的作用是**消除歧义**，不是控制膨胀。

### 注入内容要落库

每次注入的内容记为一条 `conversation_messages`（`role == :system_injection`）。用途是事后排查："AI 当时看到了什么？" 没有这个记录，AI 行为异常时无法定位是模型问题还是注入问题。

**按会话注入让这个记录更有用了**：一个会话里只有少数几条 `:system_injection`，每一条都对应一个明确的触发事件，排查时能直接看出"它是在哪个时点、基于什么视图开始工作的"。

---

## 8. 代码仓库

### 同步

- Oban 定时任务 + 可选的 git webhook 触发
- `git clone --bare` + 定期 `fetch`
- **从 bare 仓库导出一份纯文件快照**（`git archive` 或等价手段）到 `/workspace/<repo_name>`，agent 只读
- 同步状态与错误记在 `project_repos`（`sync_status` / `last_sync_error`）

**注意第三步是导出快照，不是 checkout worktree。** 这是刻意的：worktree 会带 `.git`，而 `.git/config` 里的 `remote.origin.url` 在 HTTPS+token 方式下**可能内嵌凭据**。pi 有 `bash`，一个 `cat .git/config` 就拿到了。

导出快照的代价是 agent 看不到 git 历史（`git log` / `git blame` 用不了）。**可以接受**——按 [D10](decisions.md)，它读代码是为了提升计划质量与估时，不需要历史。真需要历史时另想办法，不要为此把 `.git` 放进去。

### agent 怎么用

用 pi 自带的 `read` / `grep` / `bash`（只读命令）探索代码。**这是保留 coding agent 属性的唯一用途**——用真实代码提升计划质量与估时准确度。

### 严格只读

系统**不向这些仓库写入任何东西**：不建分支、不提交、不推送。代码审核明确是非目标（见 [00](00-overview.md)）。

---

## 9. 安全

pi 的设计前提是"跑在容器里"——它没有权限确认机制。我们必须自己把边界画出来：

| 层 | 措施 |
|---|---|
| 进程隔离 | 整个服务端跑在一个容器里。**容器是部署单元，不是 agent 的隔离边界**——pi 与 Phoenix 同处一个命名空间 |
| 文件系统 | 代码仓库只读挂载；session 目录可写；无其他挂载 |
| 资源 | **不设单 agent 限额**（明确取舍）。跑飞的 agent 会与 Phoenix 抢资源，只有整容器级上限兜底 |
| 生命周期 | MuonTrap 用 cgroup 分组回收整棵进程树，覆盖到 BEAM 硬崩溃 |
| 网络 | 出网范围收紧到 LLM provider + PMO 内部 API |
| 数据写入 | 只能通过 scoped token 调 block ops API，服务端逐个端点校验 scope |

### 仓库凭据：pi 从来就拿不到，因为它不拉代码

**分工从 [D10](decisions.md) 起就是这样**，这里只是把它说透：

| | 持有 token | 职责 |
|---|---|---|
| **Oban / Phoenix** | ✓ | `git fetch` → 导出快照 |
| **pi** | ✗ | 只读 `/workspace` 里的**普通文件**，不执行 git、不知道 remote 是谁 |

pi 从来不该拿到仓库凭据，因为**拉代码根本不是它的活**。剩下要做的只是：别让 token 意外出现在它视野里。

#### 威胁是什么：pi 把 token 读出来发给 LLM

**不是"有人入侵服务器"**——按 [09](09-architecture.md) 这是台专用机，上面除了 PMO 没别的东西。

真正的风险是：**pi 读到 token，然后把它写进文档、日志或对话，于是发到 LLM provider 那边去了**。泄露的后果很具体——拿到只读 token 的人可以完整拷走代码。

所以对策不是"防住一个攻击者"，而是"**别让它出现在一个 coding agent 自然会看的地方**"。

#### 根本办法：让 token 的生命周期与 pi 的运行错开

拉代码（要 token）和 pi 运行，**时间上本来就是分开的**——Oban 定时 fetch，pi 想跑就跑。所以：

| 时刻 | token 在哪 |
|---|---|
| 平时 | **只在 Postgres 里加密躺着**（`repo_credentials.secret` + `PMO_ENCRYPTION_KEY`） |
| fetch 时 | 解密进 BEAM 内存 → 临时文件（0600，`/workspace` 之外）或 git 子进程的 env |
| fetch 完 | **立刻删** |
| **pi 运行时** | **磁盘上、任何长期进程的 env 里，都没有它** |

**这比"靠权限拦住 pi"更根本——拦不拦得住不重要，因为东西不在那儿。**

#### 三条必须做到的

| # | 做法 | 堵住什么 |
|---|---|---|
| 1 | **导出快照，不给 `.git`**（见 §8） | `.git/config` 的 `remote.origin.url` 在 HTTPS+token 下可能内嵌凭据。**这是 pi 最自然会去看的地方**，风险最高 |
| 2 | **Runner 的 env 用显式白名单**，不继承父进程环境 | `env` 是调试时很自然的命令。`DATABASE_URL`、部署 Token 同理，一并挡在外面 |
| 3 | **密钥临时文件放 `/workspace` 之外，用完即删** | pi 探索代码时不会走出工作区 |

**为什么这就够**：pi 是 coding agent——它会 `cat` 探索路径上的文件、会跑 `env`，但**不会主动去翻 `/proc/<其它进程>/environ`**，那不是探索代码的行为。上面三条恰好覆盖了它自然会碰到的全部位置。

#### 明确不做：容器隔离与 OS 用户分离

两者都评估过，**对当前威胁模型是过度设计**：

| 方案 | 多挡住什么 | 代价 |
|---|---|---|
| 每项目 / 每 Runner 一容器 | pi 看不到服务器其它数据——**但专用机上没有其它数据** | 跨容器就用不了 `Port.open`，MuonTrap 的死亡保证要重做；Phoenix 还得挂 docker socket，**那才是真的安全倒退** |
| pi 换 OS 用户运行 | 多挡一条 `/proc/<pid>/environ` | **与 MuonTrap 冲突**——跨用户不能发信号，回收只能指望 cgroup。为一条低概率路径引入一个已知冲突 |

顺带说明：容器的**运行开销**其实很小（namespace + cgroup，不是虚拟机），五个容器谈不上负载。**真正的代价在进程管理**，不在资源。

#### 可选加固：用 ssh-agent 代替密钥文件

想把 fetch 那几秒的窗口也去掉，可以把 deploy key 加载进 ssh-agent 而不是落临时文件。

**key 进了 agent 就无法被提取**——pi 最多能用它 clone 一个它本来就能读的仓库，**拿不走**。这正对上"别人拿到 token 能拷贝我的项目"这个关切。

不是必须的，但成本不高。

---

## 10. pi 凭据与模型配置

**MVP 结论：凭据完全由目标机器上的 pi 自管，PMO 一概不介入。**（2026-07-29 收窄，见 [D16](decisions.md)）

原设计分了四档——基线自管 / PMO 内配 API key / OAuth 引导式探测 / auth.json 导入或页面驱动登录。现在只保留第一档，**其余全部移出 MVP**。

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

### MVP 唯一方案：目标机器自管

凭据完全由服务器上的 pi 配置管理。运维在那台机器上跑一次 `pi` 交互登录（或配好环境变量 / API key），之后 PMO 启动的 Runner **直接复用 pi 自己的凭据解析链**（CLI flag → 环境变量 → `~/.pi/agent/auth.json`）。

**PMO 不做的事**（逐条列出，防止实现时又长出来）：

| 不做 | 原因 |
|---|---|
| API key 配置界面 | 服务器上配环境变量就够了，加个界面只是把同一件事换个地方做 |
| `agent_credentials` 表 | **表已删除**。PMO 不持有任何凭据，也就没有要存的东西 |
| `actors.credential_id` | **字段已删除**。actor 只声明 provider / model，凭据由 pi 按 provider 自己解析 |
| 探测 `auth.json` 展示登录状态 | 这是 MVP 里唯一还依赖 pi 私有文件格式的地方，砍掉之后**格式风险归零** |
| 页面驱动 OAuth / 导入 auth.json | 见下方「移出 MVP 的部分」 |

**这个收窄最大的收益是：MVP 完全不碰 `auth.json` 的私有格式。** [Q4](10-open-questions.md) 的全部风险（格式稳定性、文件锁、refresh token 语义）在 MVP 阶段一次性消失。

**代价：凭据出问题只能靠 agent 调用失败来暴露。**

没有了状态探测，PMO 不知道凭据是否有效、是否即将过期。所以**错误暴露必须做好**，这是这个取舍附带的硬要求：

- Runner 收到 provider 的认证类错误时，**不能只在日志里记一句**——要落 `notification_events` 并 Webhook 外推
- 页面上的会话要显示明确的失败原因（"provider 认证失败，请检查服务器上的 pi 凭据"），而不是笼统的"AI 服务不可用"
- 这条与 [D5](decisions.md) 的已知缺口（AI 不可用时文档完全无法修改）叠加——凭据过期会直接让系统不可用，所以提示必须指向正确的排查位置

### 移出 MVP 的部分

以下都**不在 MVP 排期内**，但结论保留在 [Q4](10-open-questions.md) 里，日后要做时不必重新推演：

| 方案 | 状态 |
|---|---|
| 异地登录后搬运 `auth.json` | 可行，是 device flow 的正规用法。属于**运维操作**而非 PMO 功能——现在就能这么干，只是没有页面帮忙 |
| `auth.json` 导入入口 | 后置。省掉 SSH，但依赖私有格式 |
| PMO 内跑 device flow | 后置，性价比最低 |
| 页面驱动 pi 交互式登录 | 后置。另有 PKCE 的 localhost 回调在远程驱动下根本不成立这个硬限制 |

**注意「异地登录」这条现在仍然可用**——它不需要 PMO 做任何事，人在自己机器上登录完把 `auth.json` 拷到服务器即可。移出 MVP 的只是"PMO 提供页面帮你做这件事"。

**不要和另一件事混淆**：这里说的全部是 **pi 对 LLM provider 的凭据**。人与客户端**对 PMO 的认证**是另一回事，走部署级共享 Token（见 [D6](decisions.md)、[08](08-api-and-clients.md)），两者不共用凭据、不互相替代。

### 模型配置

**配置挂在 agent actor 上，不挂在项目上**（见 [D18](decisions.md)）：

| 层级 | 配置 |
|---|---|
| actor 级 | `actors.provider` / `model` / `thinking_level` / `system_prompt` / `injection_profile` |
| 项目级 | `projects.default_agent_actor_id`——新会话默认用哪个 actor |
| 全局 | actor 上为 nil 的字段回落到全局默认 |

一个项目可以有多个 AI actor（"架构师""文案""估时"），各自模型与 prompt 不同。开会话时选一个，记在 `conversations.actor_id` 上。

运行时通过 `set_model` / `set_thinking_level` 命令生效。

**注意 actor 上没有凭据字段**——它只声明用哪个 provider / model，凭据由 pi 按 provider 自己解析（见上）。

### 系统不预设默认 provider / model / thinking level

**这些全部由 actor 配置决定，系统不内置推荐值**（2026-07-29 定）。

原设计把"默认用哪个 provider / model""thinking level 给多少"列为待定问题，打算做基准测试后定一组默认值。**取消**——`actors` 表出现之后这个问题就不成立了：配置本来就该是每个 persona 各自的选择，由使用者按用途配（写方案的用强模型高 thinking，改错别字的用便宜的），系统替他挑一个"通用默认值"既不准也没必要。

全局默认层仍然保留，但那是**兜底不是推荐**——actor 没配时有个东西能跑起来而已。

### pi 版本不锁定

**不做版本锁定，由人工管理升级。**

代价要写明：**pi 的 RPC 协议在版本间没有兼容性承诺**，升级可能改事件结构、改命令参数。所以升级 pi **不是运维操作，是需要验证的变更**——升级前应在非生产环境跑一遍完整闭环（生成文档 → 处理批注 → 分解任务），确认事件解析与工具调用都还正常。

这条风险由人承担，系统不做兼容层、不做协议版本协商。

---

## 11. 用量计量

**做。** pi 的 assistant 消息里本来就带 `usage`，采集它只是多存一个字段。

### 数据从哪来

Runner 处理 `message_update` 事件时，assistant 消息携带：

```
input / output / cacheRead / cacheWrite / cost
```

直接落到 `conversation_messages.usage`（jsonb，见 [02](02-domain-model.md) §7）。**不建独立的用量表**——用量天然属于产生它的那条消息，挂在消息上就自动获得了按会话 / 文档 / 项目 / actor 聚合的能力，不需要额外维护关联。

### 能回答什么

| 问题 | 怎么算 |
|---|---|
| 这篇文档聊到定稿花了多少 | 按 `conversation_id` 聚合，再按 `document_id` 上卷 |
| 这个项目这个月花了多少 | 按 `project_id` + 时间窗聚合 |
| **哪个 agent persona 花得多** | 按 `conversations.actor_id` 聚合 |

第三行和 [D18](decisions.md) 结合得很好：多 persona 之后，"高 thinking 的架构师 agent 到底值不值这个价"变成一个能用数据回答的问题，而不是感觉。

### 两条边界

**`cost` 是 pi 算的估算值，不是账单真相。** provider 的实际计费涉及阶梯定价、缓存折扣、批量折扣等，pi 只能按公开单价估。所以它可以用来**横向比较**（哪个 persona 贵、哪篇文档烧得多），**不能用来对账**。页面上要标明这是估算。

**只记录，不管控。** 不做预算上限、不做超额拦截、不做配额。那是另一类功能——需要拦截点、需要策略配置、需要"超了之后怎么办"的产品决策。**顺手统计和成本管控是两件事**，这里只做前者。
