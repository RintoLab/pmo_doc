# 领域模型

## 0. 先看"没有什么"

这套模型里**没有** `users`、`api_tokens`、`project_members`、`organizations`、`roles`。前提是 **MVP 阶段只有一个使用者**（见 [decisions D6](decisions.md)），"人"这个维度不存在。这带来一系列字段缺失，请在读下面每个实体时留意：

| 常规系统会有 | 我们有什么替代 |
|---|---|
| `author_id`（谁写的） | `actor_kind`：`:ai` / `:human` |
| `assignee_id`（谁负责） | 无。任务不记录领取人 |
| `approver_id`（谁批的） | 无。只记录"某个人类操作者批了" |
| `created_by` | `inserted_at` + `actor_kind` |
| 角色权限矩阵 | 单一部署级共享 Token，权限全平 |

`actor_kind` 只区分"这是 AI 干的还是人干的"，因为这个区分对流程有意义（AI 声明处理批注 vs 人确认解决），而"哪个人"对流程无意义。

---

## 1. ER 总图

```mermaid
erDiagram
    projects ||--o{ documents : ""
    projects ||--o{ project_repos : ""
    projects ||--o{ iterations : ""
    projects ||--o{ tasks : ""
    projects ||--o{ conversations : ""
    projects ||--o{ webhook_endpoints : ""
    projects ||--o{ knowledge_notes : ""

    documents ||--o{ documents : "parent_id"
    documents ||--o{ document_versions : ""
    documents ||--o{ blocks : ""
    documents ||--o{ annotations : ""
    documents ||--o{ review_rounds : ""
    documents ||--o{ document_links : "from/to"

    document_versions ||--o{ block_revisions : ""
    blocks ||--o{ block_revisions : ""
    blocks ||--o{ current_blocks : "快照"
    blocks ||--o{ annotations : ""

    annotations ||--o{ annotation_replies : ""
    review_rounds ||--o{ review_comments : ""
    review_rounds }o--|| document_versions : "针对的版本"

    iterations ||--o{ tasks : ""
    tasks ||--o{ tasks : "parent_id"
    tasks ||--o{ task_dependencies : "depends_on"
    tasks ||--o{ task_sources : ""
    task_sources }o--|| blocks : "溯源"

    conversations ||--o{ conversation_messages : ""
    conversations }o--o| annotations : "annotation scope"
    conversations }o--o| documents : "document scope"

    notification_events }o--|| projects : ""
```

---

## 2. 项目与代码仓库

### `projects`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `name` | string | |
| `slug` | string | 唯一，用于 URL 与 CLI 引用 |
| `description` | text | 项目概览，会作为 AI 上下文注入的一部分 |
| `status` | enum | `:active` / `:archived` |
| `agent_model` | string \| nil | 覆盖全局默认模型；nil 表示用全局配置 |
| `agent_thinking_level` | enum \| nil | `:off` / `:low` / `:medium` / `:high` / `:max`；nil 用全局 |
| `inserted_at` / `updated_at` | | |

### `project_repos`

只读代码仓库配置。一个项目可以配多个仓库（前后端分离等）。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `name` | string | 挂载到 agent 工作区时的目录名 |
| `git_url` | string | |
| `branch` | string | 默认跟踪的分支 |
| `credential_ref` | string \| nil | 指向部署环境的凭据名，**不存明文** |
| `last_synced_at` | utc_datetime \| nil | |
| `last_sync_error` | text \| nil | |
| `sync_status` | enum | `:pending` / `:ok` / `:failed` |

**不变量**：仓库始终只读。系统不向这些仓库写入任何东西，不建分支、不提交。

---

## 3. 文档与版本

详细机制见 [03-doc-versioning.md](03-doc-versioning.md)，这里只列结构。

### `documents`

自由文档树，`parent_id` 自引用。不区分文档类型——文档即项目管理的全部要素。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `parent_id` | ULID \| nil | nil 表示项目根下的顶层文档 |
| `title` | string | |
| `slug` | string | 项目内唯一 |
| `position` | fractional index | 同级排序 |
| `status` | enum | `:draft` / `:in_review` / `:baselined` |
| `current_version_id` | ULID \| nil | 最新版本；nil 表示刚建还没有任何内容 |
| `baseline_version_id` | ULID \| nil | 最近一次定稿的版本 |
| `tags` | array of string | 自由标签，供浏览用（不是类型系统） |
| `archived_at` | utc_datetime \| nil | |

**状态语义**：

- `:draft` —— 没有进行中的评审轮次。默认状态
- `:in_review` —— 有一个 `:open` 的评审轮次。**此状态下 AI 仍可修改文档**（人可能一边评审一边让 AI 调整），这会让本轮的评审目标版本过期
- `:baselined` —— 最新版本 == `baseline_version_id`，即当前内容已定稿。一旦有新版本产生，自动回到 `:draft`

轮次做出决策后（三态任一），该轮次不再是 `:open`，文档随之离开 `:in_review`——`:approved` 去 `:baselined`，其余两态回 `:draft`。完整联动表见 [04](04-review-flow.md)。

**不变量**：

- `baseline_version_id` 只能前移，不能回退
- `current_version_id` 指向的版本的 `document_id` 必须等于自身 `id`
- 删除文档时，其子文档必须先处理（不做级联删除，避免误删整棵子树）

### `document_versions`

线性版本链。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `document_id` | ULID | |
| `number` | integer | 从 1 递增，项目内按文档唯一 |
| `base_version_id` | ULID \| nil | 上一个版本；第一个版本为 nil |
| `actor_kind` | enum | `:ai` / `:human`（人只能通过系统动作间接产生版本，如批注导致的清理） |
| `conversation_id` | ULID \| nil | 由哪次 AI 会话产生 |
| `summary` | text | 本次改动的一句话说明，由调用方提供 |
| `approved_at` | utc_datetime \| nil | 非 nil 表示这个版本被定稿过 |
| `inserted_at` | | |

**不变量**：

- `number` 严格连续递增，无空洞
- `base_version_id` 必须是 `number - 1` 的那个版本（线性链，不允许分叉）
- 版本一经创建**不可修改**，只有 `approved_at` 例外

### `blocks`

block 是文档正文的最小单位，也是批注锚点与任务溯源的锚点。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | **一经创建永不变更**，跨版本稳定 |
| `document_id` | ULID | |
| `kind` | enum | `:heading` / `:paragraph` / `:list` / `:code` / `:table` / `:quote` |
| `created_in_version_id` | ULID | 哪个版本引入了它 |
| `deleted_in_version_id` | ULID \| nil | 哪个版本删除了它；nil 表示仍存在 |

**注意 `blocks` 表不存内容**。内容在 `block_revisions` 里按版本存。`blocks` 只是 block 身份的注册表。

### `block_revisions`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `block_id` | ULID | |
| `version_id` | ULID | |
| `op` | enum | `:insert` / `:update` / `:delete` / `:move` |
| `content` | text \| nil | `:delete` 时为 nil |
| `position` | fractional index \| nil | `:insert` / `:move` 时有值 |
| `heading_level` | integer \| nil | 仅 `kind == :heading` |

**不变量**：一个 `(block_id, version_id)` 最多一条记录——同一个版本里对同一个 block 不能有两个操作。

### `current_blocks`

当前正文的物化快照，读路径不做版本回放。

| 字段 | 类型 |
|---|---|
| `document_id` | ULID |
| `block_id` | ULID |
| `kind` | enum |
| `content` | text |
| `position` | fractional index |
| `heading_level` | integer \| nil |

**不变量**：`current_blocks` 必须与 `current_version_id` 严格一致，二者在同一事务内更新。

---

## 4. 两类讨论

这是本设计需要特别注意的区分，详见 [04-review-flow.md](04-review-flow.md)。

### `annotations` —— 独立批注（长期）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `document_id` | ULID | |
| `block_id` | ULID | 锚点 |
| `anchor_quote` | text | 提批注时 block 内容的快照，用于 block 被删后展示上下文 |
| `anchor_version_id` | ULID | 提批注时文档的版本 |
| `body` | text | 批注正文 |
| `status` | enum | `:open` / `:addressed` / `:resolved` / `:obsolete` |
| `addressed_note` | text \| nil | AI 声明处理时附的说明 |
| `addressed_in_version_id` | ULID \| nil | AI 在哪个版本处理的 |
| `resolved_at` | utc_datetime \| nil | |

### `annotation_replies`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `annotation_id` | ULID | |
| `actor_kind` | enum | `:ai` / `:human` |
| `body` | text | |
| `inserted_at` | | |

### `review_rounds` —— 评审轮次

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `document_id` | ULID | |
| `version_id` | ULID | 本轮评审针对的版本 |
| `previous_round_id` | ULID \| nil | 上一轮，用于展示"相对上轮改了什么" |
| `status` | enum | `:open` / `:approved` / `:changes_requested` / `:dismissed` |
| `decision_note` | text \| nil | 决策时的说明；`changes_requested` 时即 feedback 摘要 |
| `decided_at` | utc_datetime \| nil | |
| `archived_at` | utc_datetime \| nil | 轮次归档时间，归档后讨论默认折叠 |

**不变量**：一个文档同时最多一个 `:open` 的轮次。

### `review_comments` —— 轮次内讨论（短期）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `review_round_id` | ULID | |
| `block_id` | ULID \| nil | 可以挂 block，也可以是针对整轮的整体意见 |
| `actor_kind` | enum | `:ai` / `:human` |
| `body` | text | |
| `promoted_to_note_id` | ULID \| nil | 若被沉淀为经验条目，指向 `knowledge_notes` |
| `inserted_at` | | |

**生命周期**：随轮次归档而折叠，**不作为文档的长期附属信息展示**。

### `knowledge_notes` —— 经验沉淀

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `title` | string | |
| `body` | text | |
| `source_kind` | enum | `:review_comment` / `:manual` |
| `source_document_id` | ULID \| nil | |
| `tags` | array of string | |

**MVP 范围**：可以创建、可以列出、可以在页面上翻阅。**不做检索**——检索引擎属于后置的知识库能力（见 [09](09-architecture.md)）。

### `document_links`

| 字段 | 类型 | 说明 |
|---|---|---|
| `from_document_id` | ULID | |
| `to_document_id` | ULID | |
| `from_block_id` | ULID \| nil | 引用发生在哪个 block |

**MVP 范围**：只建表、只在文档内容里检测到引用时写入。**不建能力**——不做引用图谱页面、不做反向链接导航。为后置的知识库预留。

---

## 5. 任务与迭代

详见 [05-task-management.md](05-task-management.md)。

### `iterations`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `name` | string | |
| `starts_on` / `ends_on` | date | 时间盒 |
| `status` | enum | `:planned` / `:active` / `:closed` |
| `goal` | text \| nil | |

**不变量**：一个项目同时最多一个 `:active` 迭代。

### `tasks`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `parent_id` | ULID \| nil | 子任务层级 |
| `iteration_id` | ULID \| nil | 至多归属一个迭代 |
| `title` | string | |
| `body` | text \| nil | |
| `status` | enum | `:todo` / `:in_progress` / `:pending_review` / `:done` / `:cancelled` |
| `estimate` | decimal \| nil | 估时（小时）或 story point，单位项目内统一 |
| `estimate_kind` | enum | `:given`（AI 或人给的）/ `:inferred`（中位数推算） |
| `weight` | decimal \| nil | 权重覆盖；nil 时用 `estimate` |
| `source_changed_at` | utc_datetime \| nil | 来源 block 变更时打的标记 |
| `position` | fractional index | 看板列内排序 |

**注意**：**没有 `assignee_id`**。`:blocked` **不是**存储的状态，而是由依赖推导出来的展示态。

### `task_dependencies`

| 字段 | 类型 |
|---|---|
| `task_id` | ULID |
| `depends_on_id` | ULID |

**不变量**：有向无环。写入时做成环检测。

### `task_sources`

| 字段 | 类型 | 说明 |
|---|---|---|
| `task_id` | ULID | |
| `document_id` | ULID | |
| `block_id` | ULID | |
| `version_id` | ULID | 分解时文档的版本 |

一个任务可以对应多个 block（多对多）。

---

## 6. AI 会话

详见 [06-agent-integration.md](06-agent-integration.md)。

### `conversations`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `scope` | enum | `:document` / `:annotation` |
| `document_id` | ULID \| nil | `:document` scope 时必填 |
| `annotation_id` | ULID \| nil | `:annotation` scope 时必填 |
| `pi_session_id` | string | pi 侧的 session id |
| `status` | enum | `:active` / `:archived` |
| `last_activity_at` | utc_datetime | |

**不变量**：

- 一个文档在 `:document` scope 下最多一个 `:active` 会话（"一篇文档一个默认对话"）
- 一条批注在 `:annotation` scope 下最多一个 `:active` 会话
- 文档定稿后，其 `:document` 会话被归档，下次讨论新起一个（控制上下文膨胀）

### `conversation_messages`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `conversation_id` | ULID | |
| `role` | enum | `:user` / `:assistant` / `:tool_result` / `:system_injection` |
| `content` | text | |
| `tool_calls` | jsonb \| nil | 结构化记录 agent 调了哪些工具、参数、结果 |
| `pi_entry_id` | string \| nil | 对应 pi session 的 entry id，便于增量同步 |
| `inserted_at` | | |

`:system_injection` 记录服务端每轮预注入的上下文，便于事后排查"AI 当时看到了什么"。

---

## 7. 通知与凭据

详见 [07-notifications.md](07-notifications.md) 与 [06-agent-integration.md](06-agent-integration.md)。

### `webhook_endpoints`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID \| nil | nil 表示全局订阅所有项目 |
| `url` | string | |
| `secret` | binary | HMAC 签名密钥，加密存储 |
| `subscribed_events` | array of string | 订阅的事件类型；空数组表示全订阅 |
| `template` | enum | `:raw` / `:slack` / `:feishu` / `:wecom` |
| `enabled` | boolean | |

### `notification_events`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `event` | string | 事件类型，如 `document.version_created` |
| `payload` | jsonb | |
| `occurred_at` | utc_datetime | |

**注意**：事件**无论有没有 webhook 订阅都落库**。这是"webhook 配置缺失导致事件静默丢失"的唯一补救线索（见 [10](10-open-questions.md)）。

### `webhook_deliveries`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `notification_event_id` | ULID | |
| `webhook_endpoint_id` | ULID | |
| `status` | enum | `:pending` / `:delivered` / `:failed` |
| `attempts` | integer | |
| `last_response_code` | integer \| nil | |
| `last_error` | text \| nil | |

### `agent_credentials`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `provider` | string | `anthropic` / `openai` / `google` / … |
| `kind` | enum | `:api_key`（PMO 管）/ `:external`（目标机器 pi 配置自管） |
| `api_key` | binary \| nil | 加密存储；`:external` 时为 nil |
| `is_default` | boolean | |
| `enabled` | boolean | |

`:external` 类型的记录只是个占位声明——"这个 provider 的凭据由服务器上的 pi 配置管理，PMO 不介入"，用于在页面上展示登录状态探测结果。
