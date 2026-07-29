# 领域模型

## 0. 先看"没有什么"

这套模型里**没有** `api_tokens`、`project_members`、`organizations`、`roles`、权限矩阵。前提是 **MVP 阶段只有一个人类使用者**（见 [decisions D6](decisions.md)），**认证与授权**这个维度不存在。

**但"参与者"这个维度是存在的，而且比"人"更宽。** 模型里有 `actors` 表（见 §2），人和 AI 都是其中一行。这不是身份体系——**没有密码、没有 token、没有权限**，认证仍然是单一部署级共享 Token。它存在的理由与"谁有权限"无关，而是：**不同的 AI agent 需要各自的模型、thinking level、system prompt 与注入配方**，这些配置必须有地方挂。

| 常规系统会有 | 我们有什么替代 |
|---|---|
| `author_id`（谁写的） | `actor_id` + `actor_kind`（`:ai` / `:human`） |
| `assignee_id`（谁负责） | 无。任务不记录领取人（[D9](decisions.md)）——虽然 `actors` 让它随时可加 |
| `approver_id`（谁批的） | `review_rounds.decided_by_actor_id` |
| 登录、角色、权限矩阵 | **仍然没有**。单一部署级共享 Token，权限全平 |

**`actor_id` 与 `actor_kind` 同时保留，它们回答不同问题**：`actor_id` 说"具体是谁"，`actor_kind` 说"是 AI 还是人"。后者不是冗余——流程规则依赖的是**类别**而非个体（"AI 只能把批注推到 `:addressed`，确认权在人手里"），把它冗余在事件行上，校验不变量时不必回表 join。

---

## 1. ER 总图

```mermaid
erDiagram
    actors ||--o{ document_versions : "actor_id"
    actors ||--o{ annotations : ""
    actors ||--o{ annotation_replies : ""
    actors ||--o{ review_rounds : "decided_by"
    actors ||--o{ conversations : "由哪个 agent 驱动"
    projects }o--o| actors : "default_agent"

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

    annotations ||--o{ annotation_anchors : ""
    annotation_anchors }o--|| blocks : "锚定"
    annotations ||--o{ annotation_replies : ""
    review_rounds ||--o{ annotations : "在哪轮提出"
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

## 2. 参与者

### `actors`

**人和 AI 共用一张表。** 这不是身份体系——没有密码、没有 token、没有角色、没有权限字段。它是**参与者注册表**，回答两件事：某个动作是谁做的；以及（对 AI 而言）这个"谁"是怎么配置的。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID \| nil | nil 表示全局可用；有值表示项目专属 persona |
| `kind` | enum | `:human` / `:ai` |
| `name` | string | 展示名。人可以叫"我"，AI 可以叫"架构师""文案""估时" |
| `description` | text \| nil | 这个 persona 适合干什么，给人看的 |
| `enabled` | boolean | |
| **以下仅 `:ai` 有值** | | |
| `provider` | string \| nil | 用哪个 provider。**凭据不在这里**——由目标机器上的 pi 自己解析（见 [D16](decisions.md)） |
| `model` | string \| nil | |
| `thinking_level` | enum \| nil | `:off` / `:low` / `:medium` / `:high` / `:max` |
| `system_prompt` | text \| nil | 这个 persona 的固有指令，拼在预注入之前 |
| `injection_profile` | jsonb \| nil | 覆盖预注入配方（哪些段注入、注入多少邻近上下文）；nil 用默认配方 |

**为什么 AI 要当参与者建模，而不是继续用 `projects.agent_model` 一个字段**：

一个项目里需要的不是"一个 AI"，而是**几个配置不同的 AI**。写方案要高 thinking + 强模型，改错别字用便宜模型就够，估时又需要另一套 system prompt 让它别乐观。这些差异挂在项目上表达不了——项目只有一份配置。挂在 `actors` 上，选择哪个 agent 讨论这篇文档就变成"选一个参与者"，和"选一个人来讨论"是同一个动作。

**不变量**：

- MVP 阶段 `kind == :human` 的行**只有一条**（单人使用）。这条约束是数据现状，不是 schema 限制——出现第二个人时直接插一行
- `actors` 里**不出现任何认证字段**。加登录能力时新建 `credentials` / `sessions` 表关联过来，不污染这张表（见 [D6](decisions.md)）
- `kind == :human` 的行，AI 配置字段全为 nil

**这不构成对 D6 的推翻**：D6 排除的是**认证、授权、角色、权限矩阵**，那些仍然一个都没有。`actors` 提供的是"署名与配置"，属于 D6 里"加身份是可加性的"那张表中已经预告过的第一步（`actor_label` → 结构化的参与者）。

---

## 3. 项目与代码仓库

### `projects`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `name` | string | |
| `slug` | string | 唯一，用于 URL 与 CLI 引用 |
| `description` | text | 项目概览，会作为 AI 上下文注入的一部分 |
| `status` | enum | `:active` / `:archived` |
| `default_agent_actor_id` | ULID \| nil | 新会话默认用哪个 AI actor；nil 用全局默认 |
| `inserted_at` / `updated_at` | | |

**变更说明**：原先的 `agent_model` / `agent_thinking_level` 两个字段**已移除**，模型与 thinking level 现在挂在 `actors` 上。项目只负责指定"默认用哪个 agent"。

### `project_repos`

只读代码仓库配置。一个项目可以配多个仓库（前后端分离等）。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `name` | string | 挂载到 agent 工作区时的目录名 |
| `git_url` | string | |
| `branch` | string | 默认跟踪的分支 |
| `credential_id` | ULID \| nil | 指向 `repo_credentials`；nil 表示公开仓库 |
| `incoming_webhook_secret` | binary \| nil | 校验 push 事件用，加密存储。见下 |
| `last_synced_at` | utc_datetime \| nil | |
| `last_sync_error` | text \| nil | |
| `sync_status` | enum | `:pending` / `:ok` / `:failed` |

**不变量**：仓库始终只读。系统不向这些仓库写入任何东西，不建分支、不提交。

### `repo_credentials`

原先 `credential_ref` 写的是"指向部署环境的凭据名"，这是个占位，没说清楚凭据从哪来、怎么配。补上：

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `name` | string | 展示名 |
| `kind` | enum | `:deploy_key` / `:token` / `:external` |
| `secret` | binary \| nil | 加密存储：SSH 私钥或 token；`:external` 时为 nil |
| `username` | string \| nil | `:token` 走 HTTPS 时的用户名占位 |
| `known_hosts` | text \| nil | `:deploy_key` 走 SSH 时的主机公钥，**必填以免关掉校验** |
| `ca_bundle` | text \| nil | 自建 Gitea 用自签证书时的 CA |

**首选 `:deploy_key`（只读部署密钥）**，GitHub 和 Gitea 的概念与配置方式一致，一套机制吃两个平台。理由不是省事，而是**只读由平台强制**：

| 方案 | 只读怎么保证 | 影响范围 | 适用 |
|---|---|---|---|
| **`:deploy_key`**（首选） | **平台侧强制**——部署密钥建的时候就勾"只读" | 单个仓库 | GitHub / Gitea 都支持，语义相同 |
| `:token` | 靠 token scope（GitHub fine-grained PAT 可限仓库 + 只读 contents；Gitea access token 可选 scope） | 取决于 scope，classic PAT 会过宽 | HTTPS 出网、不便用 SSH 时 |
| `:external` | 不由 PMO 管，交给部署环境的 SSH agent / credential helper | 未知 | 已有成熟凭据管理时 |

这和 [D10](decisions.md)「严格只读」是同一件事的两半：D10 是**我们不写**，deploy key 是**我们写不了**。后者才是结构性保证。

**注意 `:token` 的额外代价**：token 挂在某个账号上，账号权限变动会连带影响同步；deploy key 不绑账号。

### 怎么拿到只读凭据

#### GitHub 私有仓库

**首选：部署密钥（Deploy key）**

1. 本地生成一对密钥：`ssh-keygen -t ed25519 -C "pmo-<repo>" -f pmo_<repo>`。**不要设 passphrase**——PMO 无人值守，输不了密码
2. 仓库页 → **Settings → Deploy keys → Add deploy key**
3. 粘贴 `.pub` 内容，**"Allow write access" 保持不勾**
4. 私钥存进 `repo_credentials.secret`（`kind = :deploy_key`）

只读由平台强制，作用域就这一个仓库，不绑账号。

**备选：细粒度 PAT（Fine-grained personal access token）**

1. **Settings → Developer settings → Personal access tokens → Fine-grained tokens**
2. Repository access 选 **Only select repositories**，勾上目标仓库
3. Repository permissions → **Contents: Read-only**（Metadata 会自动带成 Read-only）
4. 设过期时间——GitHub 强制有上限，**到期要换，运维要记得**

**不要用 classic PAT**：它的 `repo` scope 是**读写**，而且覆盖你能访问的**全部**仓库，范围大得离谱。

#### Gitea

**首选：部署密钥**

1. 仓库 → **设置 → 部署密钥 → 添加部署密钥**
2. **"启用写入权限"保持不勾**

概念与操作和 GitHub 一致，所以一套机制吃两个平台。

**备选：访问令牌（注意版本）**

较新的 Gitea 支持**作用域令牌**：用户设置 → 应用 → 生成令牌，勾选 `read:repository`。

⚠️ **较老版本的 Gitea 令牌是账号级全权限的，没有"只读"这个选项**——那种情况下**只能用部署密钥**。具体从哪个版本开始支持 scope，**部署前核实自己的 Gitea 版本**。

#### 无论哪种：pi 都拿不到它们

**因为拉代码不是 pi 的活**——Oban 持有凭据并 fetch，pi 只读导出的普通文件，不执行 git、不知道 remote 是谁。

凭据平时只在这张表里加密躺着，fetch 时才解密到内存与短命的 git 子进程，用完即删。**pi 运行时它根本不在磁盘上。** 详见 [06 §9](06-agent-integration.md)。

### 两个方向的凭据不要混

| 方向 | 用什么 | 存哪 |
|---|---|---|
| **PMO → 代码平台**（拉代码） | deploy key / token | `repo_credentials` |
| **代码平台 → PMO**（push 事件触发同步） | 平台侧配 webhook 时约定的 secret，PMO 校验签名 | `project_repos.incoming_webhook_secret` |

第二个方向此前**模型里完全没有**——[06 §8](06-agent-integration.md) 提到"可选的 git webhook 触发"，但没有地方存校验密钥。这是补上的缺口，不是新增能力。注意它和 `webhook_endpoints`（PMO 往外推通知）方向相反，别复用同一张表。

---

## 4. 文档与版本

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
| `position` | fractional index | 同级排序（文档树内） |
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
- **文档不可删除。** 只能归档（填 `archived_at`）

### 文档只能归档，不能删除

**没有删除文档这个操作**，API 层面不提供。理由：

| 如果允许删除 | 会怎样 |
|---|---|
| 有任务溯源到它的 block | `task_sources` 悬空，任务失去依据 |
| 有批注锚在它的 block 上 | 批注失去附着对象 |
| 有子文档 | 要么级联删（可能误删整棵子树），要么强制先处理（很烦） |
| 有 `document_links` 指向它 | 引用断裂 |

这些问题**在"只归档"的前提下全部消失**——数据还在，引用照常解析，只是默认不显示。这和 [block 的墓碑语义](#删除是墓碑不是清除)是同一个思路：**这个系统里的东西只会淡出，不会消失**。

归档的语义：

- 默认不出现在文档树里，可切换"显示已归档"
- 仍可通过直链访问，内容与历史完整
- 子文档**不级联归档**——各归各的，因为"这篇过期了"不代表它下面的都过期了
- 归档的文档**可以取消归档**（`archived_at` 置回 nil），这也是它比删除好的地方之一

### `document_versions`

线性版本链。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `document_id` | ULID | |
| `number` | integer | 从 1 递增，项目内按文档唯一 |
| `base_version_id` | ULID \| nil | 上一个版本；第一个版本为 nil |
| `actor_id` | ULID | 哪个参与者产生的——**对 AI 而言这就是"哪个 agent persona 写的"** |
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
| `kind` | enum | `:heading` / `:paragraph` / `:list` / `:code` / `:table` / `:quote` / `:image` |
| `created_in_version_id` | ULID | 哪个版本引入了它 |
| `deleted_in_version_id` | ULID \| nil | 哪个版本删除了它；nil 表示仍存在 |
| `last_position` | fractional index \| nil | **被删那一刻的位置快照**；未删除时为 nil。见下 |

**注意 `blocks` 表不存内容**。内容在 `block_revisions` 里按版本存。`blocks` 只是 block 身份的注册表。

### 删除是墓碑，不是清除

**`blocks` 的行永不物理删除**，`block_revisions` 的历史也永不清除。`delete` op 做的只是给 `deleted_in_version_id` 填值。

| 叫法 | 准不准 |
|---|---|
| "孤儿 block" | 不准。它仍然属于这篇文档，只是不在当前正文里 |
| **"墓碑（tombstone）"** | 准。身份还在、历史还在、位置还在，只是不参与当前渲染 |

必须软删的三个理由：

1. **历史回放要它**。渲染版本 N 需要那个版本里所有 block；行没了就回放不出来
2. **批注不能悬空**。`annotation_anchors.block_id` 指向它，删行会让 `:obsolete` 批注失去锚点对象
3. **任务溯源不能断**。`task_sources.block_id` 同理

**被删的 block 出现在**：历史版本回放、版本 diff（作为删除项）、`:obsolete` 批注的上下文。**不出现在**：`current_blocks`、当前正文渲染、AI 的预注入内容。

### 怎么记住它们的位置

位置**本来就可以从 `block_revisions` 回放出来**——把到目标版本为止所有 `:insert` / `:move` 的 position 应用一遍即可。所以这不是"记不住"的问题，是"每次都要重算一遍历史"的问题。

`blocks.last_position` 就是这笔账的缓存：删除时从 `current_blocks` 把 position 拷过来。

**为什么这个快照仍然有意义**——这是 fractional index 的一个好性质：它是**可比较的**，不是数组下标。一个已删 block 的旧 position 拿去和现存 block 的 position 比大小，仍然能回答"它当年落在现在的哪两块之间"，一次二分就够，不必回放历史。

```
已删 block 的 last_position = 0.375
当前正文：  A(0.25)  B(0.5)  C(0.75)
→ 它当年在 A 和 B 之间
```

**降级行为**：如果它当年的邻居也被删光、周围内容被整体重写，这个定位会逐渐失真——**它是尽力而为的锚，不是精确坐标**。展示时该说"大约在这里"，配合 `annotations.anchor_quote` 一起给上下文。真要精确，回放历史版本，那条路一直是通的。

**不做"恢复"**：AI 之后又写了一段一模一样的内容，那是**新 block、新 id**，不是墓碑复活。`deleted_in_version_id` 一旦填上就不再改。否则 block 的生命周期会变成可循环的，`created_in_version_id` 的语义随之崩掉。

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

### `attachments` —— 图片与附件

**文档里可以有图**（`blocks.kind == :image`）。图片本体不进数据库，存对象存储，表里只存引用。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `storage_key` | string | 对象存储里的键 |
| `content_type` | string | `image/png` 等 |
| `byte_size` | integer | |
| `checksum` | string | 用于去重 |
| `uploaded_by_actor_id` | ULID | |

**`:image` block 的 `content` 存什么**：一个 JSON——`{attachment_id, alt}`。`alt` 是必需的，因为它是**注入给 AI 时唯一能读的东西**（见下）。

**批注也能配图**。`annotations` 与 `annotation_replies` 通过 `body` 里的引用语法带附件，用于"截图说明问题"这个高频场景。

#### 注入给 AI 的策略：默认只给 alt

pi 的 RPC 协议支持 image 内容（base64），但**默认不把图片注入给 AI**：

| | 代价 |
|---|---|
| 注入图片 | token 成本高得多，且会长期占着会话上下文 |
| 只注入 `alt` | AI 看不到图的内容，但知道"这里有一张图，讲的是 X" |

默认走后者。真需要 AI 看图时（比如批注贴了一张报错截图），在**那一轮**显式带上，不进长期会话的预注入。

这条与 [D13](decisions.md)（服务端预注入）一致：注入什么由服务端决定，图片属于"按需追加"而不是"默认带上"。

---

## 5. 讨论

**只有一类讨论。** 原设计分成"评审轮次内讨论"与"独立批注"两张表，已合并——见 [D8](decisions.md) 与 [04](04-review-flow.md)。

### `annotations` —— 唯一的讨论载体

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `document_id` | ULID | |
| `review_round_id` | ULID \| nil | **在哪一轮评审中提出的**；nil = 不在评审过程中提的 |
| `actor_id` | ULID | 谁提的 |
| `actor_kind` | enum | `:ai` / `:human`（冗余，便于不 join 就校验流程规则） |
| `anchor_version_id` | ULID | 提出时文档的版本 |
| `body` | text | 正文 |
| `status` | enum | `:open` / `:addressed` / `:resolved` / `:obsolete` / `:swept` |
| `addressed_note` | text \| nil | AI 声明处理时附的说明 |
| `addressed_in_version_id` | ULID \| nil | AI 在哪个版本处理的 |
| `resolved_at` | utc_datetime \| nil | |
| `swept_in_round_id` | ULID \| nil | 被哪次纯净化清掉的 |
| `promoted_to_note_id` | ULID \| nil | 若被沉淀为经验条目，指向 `knowledge_notes` |
| `promoted_to_document_id` | ULID \| nil | 若被转为增补文档，指向新建的 `documents`（见 [04 §5](04-review-flow.md)） |
| `inserted_at` | | |

**`review_round_id` 记的是"在哪一轮提出的"，不是归属。** 轮次结束不会带走这条意见——它一直活到被解决或被纯净化清除。这个字段的用途是筛选与注入：评审面板要能只看本轮提的，AI 注入 feedback 时要知道哪些属于当前这一轮。

`:swept` 是**纯净化**清掉的（见 [04](04-review-flow.md)）——不是"处理好了"，是"这一版翻篇了"。和 `:resolved` 的区别：`:resolved` 说这条意见被满足了，`:swept` 只说它不再显示。

### `annotation_anchors` —— 锚点 0 到 N 个

| 字段 | 类型 | 说明 |
|---|---|---|
| `annotation_id` | ULID | |
| `block_id` | ULID | |
| `anchor_quote` | text | 提出时**这个 block** 内容的快照 |
| `position` | integer | 在这条批注里的序号，保证展示顺序稳定 |

**锚点数量决定了这条意见的层级**：

| 锚点数 | 含义 | 展示在 |
|---|---|---|
| **0** | 针对整篇文档或整轮评审的整体意见（"这一版方向不对"） | 文档级 / 评审面板顶部 |
| **1** | 针对某一段 | 该 block 旁 |
| **N** | 针对连续或不连续的几段（"这三段整体逻辑不通"） | 覆盖这几个 block |

零锚点这一档是合并两类讨论后必须支持的——原先只有 `review_comments` 能表达"不挂在任何 block 上的整体意见"。

**记的是 block 集合，不是"从 A 到 B"的范围。** block 的顺序会因为 `move` 而变化，范围锚点在重排之后可能圈进无关内容，甚至首尾颠倒。显式列出 block id 不受重排影响。

**失效规则**（对应 [04](04-review-flow.md) 的锚定机制）：

| 情况 | 批注怎么办 |
|---|---|
| **部分**锚点 block 被 `delete` | **仍然有效**，标记"部分锚点已失效"，被删的那几段用 `anchor_quote` 展示原文 |
| **全部**锚点 block 被 `delete` | → `:obsolete` |
| 锚点 block 被 `update` / `move` | 不受影响（block id 不变） |
| 本来就是**零锚点** | 与 block 无关，永不 `:obsolete` |

**切分粒度不因此改变**：block 仍按段落切分。放粗切分会损害 block 级 diff 的精度，而放开锚点不影响存储模型——**批注是挂在 block 上的引用，不是 block 的一部分**。详见 [03 §1](03-doc-versioning.md) 与 [D19](decisions.md)。

### `annotation_replies`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `annotation_id` | ULID | |
| `actor_id` | ULID | |
| `actor_kind` | enum | `:ai` / `:human`（冗余，便于不 join 就校验流程规则） |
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
| `decided_by_actor_id` | ULID \| nil | 谁做的决策 |
| `decided_at` | utc_datetime \| nil | |
| `swept_at` | utc_datetime \| nil | 这一轮是否执行过纯净化，见 [04](04-review-flow.md) |
| `archived_at` | utc_datetime \| nil | 轮次归档时间，归档后讨论默认折叠 |

**不变量**：一个文档同时最多一个 `:open` 的轮次。

### `review_comments` 已删除

原先的轮次内讨论表**不再存在**。它承载的两样东西各自有了去处：

| 原本靠 `review_comments` 表达 | 现在 |
|---|---|
| 在评审过程中提的意见 | `annotations.review_round_id` 有值 |
| 不挂 block 的整轮整体意见 | `annotation_anchors` 为零条 |
| 随轮次自动折叠 | **没有了**——统一由定稿时的纯净化清算 |

第三行是这次合并**唯一真正失去的东西**，代价与缓解见 [04](04-review-flow.md) §1。

### `knowledge_notes` —— 经验沉淀

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `title` | string | |
| `body` | text | |
| `source_kind` | enum | `:annotation` / `:manual` |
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

## 6. 任务与迭代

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
| `estimate_optimistic` | decimal | 最小估计（O） |
| `estimate_likely` | decimal | 最可能（M） |
| `estimate_pessimistic` | decimal | 最大估计（P） |
| `estimate` | decimal | **推导值** `(O + P + 4M) / 6`，不由调用方直接写 |
| `estimate_confirmed` | boolean | 这组估时是否被人确认过；默认 false |
| `weight` | decimal \| nil | 权重覆盖；nil 时用 `estimate` |
| `started_at` | utc_datetime \| nil | 进入 `:in_progress` 时打，算实际耗时与进行中进度 |
| `completed_at` | utc_datetime \| nil | 进入 `:done` 时打 |
| `forked_from_id` | ULID \| nil | 迭代滚动时从哪个老任务 fork 而来 |
| `source_changed_at` | utc_datetime \| nil | 来源 block 变更时打的标记 |
| `position` | fractional index | **迭代内全局优先序**。看板列内按它排，CPM 就绪队列也按它排——拖卡片就是在调优先级（见 [05 §9](05-task-management.md)）。注意作用域是迭代不是列，否则换列时顺序会丢 |

**估时是三点估算**（见 [05 §3](05-task-management.md)）：AI 必须给出 O / M / P 三个值，`estimate` 由公式推导。不确定度 `σ = (P − O) / 6` 可随时算出，不单独存。

**原 `estimate_kind` 字段已删除**——那是"中位数推算"方案的产物，三点估算下不存在"缺估时"，换成 `estimate_confirmed`。

**注意**：**没有 `assignee_id`**。

**两处状态是推导的，不存储**：

| 推导态 | 规则 |
|---|---|
| `:blocked` | `:todo` 且有未完成上游 |
| **有子任务的任务（容器）的 `status`** | 全部子任务完成 → `:done`；任一在进行 → `:in_progress`；否则 `:todo` |

第二条意味着**父任务不可领取、不可拖拽、不上看板**——它是容器不是工作单元（见 [05 §2](05-task-management.md)）。

**`parent_id` 不影响看板呈现**——看板上是扁平的**叶子任务**卡片，有子任务的容器不上板。层级去 WBS 视图与甘特图看（见 [05 §7/§8/§9](05-task-management.md)）。

**基础假设：任务是原子的。** 一旦开始就一口气做到提交，中途不暂停、不分段——所以**没有 `:paused` 状态**。`started_at` / `completed_at` 之所以能当工时用，靠的就是这条。做不到一次做完的任务应当**裂解**（见 [D21](decisions.md)），而不是挂起。详见 [05 §2](05-task-management.md)。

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

## 7. AI 会话

详见 [06-agent-integration.md](06-agent-integration.md)。

### `conversations`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | ULID | |
| `project_id` | ULID | |
| `scope` | enum | `:document` / `:annotation` |
| `document_id` | ULID \| nil | `:document` scope 时必填 |
| `annotation_id` | ULID \| nil | `:annotation` scope 时必填 |
| `actor_id` | ULID | **由哪个 AI actor 驱动**——决定这个会话用什么模型、thinking level、system prompt 与注入配方 |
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
| `usage` | jsonb \| nil | pi 报的用量：`input` / `output` / `cacheRead` / `cacheWrite` / `cost`。仅 `:assistant` 消息有值 |
| `pi_entry_id` | string \| nil | 对应 pi session 的 entry id，便于增量同步 |
| `inserted_at` | | |

`:system_injection` 记录服务端预注入的上下文，便于事后排查"AI 当时看到了什么"。注入是**按会话**做的（会话开始 + 若干事件触发的重注），不是每轮一条——所以一个会话里通常只有少数几条，每条对应一个明确的触发事件（见 [06 §7](06-agent-integration.md)）。

`usage` 挂在消息上而不是独立建表——用量天然属于产生它的那条消息，挂在这里就自动能按会话 / 文档 / 项目 / actor 聚合。**`cost` 是 pi 按公开单价估算的，不是账单真相**，可用于横向比较，不可用于对账（见 [06 §11](06-agent-integration.md)）。

---

## 8. 通知与凭据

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

**注意**：事件**无论有没有 webhook 订阅都落库**，但**投递只看事件发生那一刻的订阅情况，不补发**（见 [07 §8](07-notifications.md)）。落库是为了历史回看与团队化时加站内通知的增量路径，不是给漏推兜底。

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

### `agent_credentials` 已删除

**MVP 不存储任何 LLM provider 凭据**（见 [D16](decisions.md)、[06 §10](06-agent-integration.md)）。凭据完全由目标机器上的 pi 自管，PMO 既不配置也不探测，因此没有要存的东西。

`actors` 上的 `credential_id` 字段一并删除——actor 只声明 `provider` / `model`，凭据由 pi 按 provider 自己解析。

**注意仓库凭据 `repo_credentials`（§3）不受影响**，那是 PMO 自己拉代码要用的，必须由 PMO 持有。两者是不同方向的凭据，别混。
