# 两类讨论、批注迭代与定稿审批

## 1. 核心区分：两类讨论

这是本设计最容易被实现者混淆的地方。系统里有**两种性质完全不同的讨论**，它们不共用一张表、不共用一个生命周期、不在同一个位置展示。

| | 评审轮次内讨论 | 独立批注 |
|---|---|---|
| **目标** | 推动文档改到可以定稿 | 留下观点、疑问、提醒 |
| **生命周期** | 随轮次结束而关闭归档，**不作为文档的长期附属信息** | 长期挂在 block 上，直到被解决 |
| **载体** | `review_rounds` + `review_comments` | `annotations` + `annotation_replies` |
| **展示位置** | 评审面板内；轮次归档后默认折叠 | 文档视图侧边栏，常驻 |
| **是否阻塞定稿** | 本轮的决策就是定稿动作本身 | 不阻塞（默认允许带未解决批注定稿，但会警示） |
| **沉淀** | 轮次收尾时可勾选提炼为 `knowledge_notes` | 本身即记录，无需额外沉淀 |
| **能否单开 AI 会话** | 可以（针对整轮 feedback） | 可以（针对单条批注） |

### 为什么要分

如果把两者混成一个评论流，文档会越用越脏：**"这版的第三段太啰嗦"这种过程性意见，在文档定稿后毫无价值，但它会永久占据文档的评论区**，把真正值得长期留存的意见（"这里的方案依赖 X 团队的排期，需要持续关注"）淹没掉。

这个区分是从 plannotator 学来的——它的标注是**一轮一轮**的，不是持续留在文件上的评论流（见 [01](01-references.md)）。

---

## 2. 独立批注

### 状态机

```mermaid
stateDiagram-v2
    [*] --> open : 人提出批注
    open --> addressed : AI 改了对应 block 并声明已处理
    addressed --> resolved : 人确认
    addressed --> open : 人驳回（改得不对）
    open --> obsolete : 锚点 block 被删除
    addressed --> obsolete : 锚点 block 被删除
    resolved --> [*]
    obsolete --> [*]
```

| 状态 | 含义 |
|---|---|
| `:open` | 待处理 |
| `:addressed` | AI 声明已处理，附 `addressed_note` 说明改了什么、在哪个版本改的 |
| `:resolved` | 人确认处理到位 |
| `:obsolete` | 锚点 block 已被删除，批注失去附着对象 |

**关键设计**：AI 只能把批注推到 `:addressed`，**不能自己标 `:resolved`**。确认权在人手里。这防止 AI 自说自话地宣布问题已解决。

### 锚定机制

批注挂在 `block_id` 上。因为 block id 一经创建永不变更（见 [03](03-doc-versioning.md)），批注锚点**不会因为 AI 改了内容而失效**：

| 情况 | 批注怎么办 |
|---|---|
| 锚点 block 内容被 `update` | 批注**保持原状态**。block id 没变，批注仍然指向正确的位置 |
| 锚点 block 被 `move` | 批注跟着走，无需处理 |
| 锚点 block 被 `delete` | 批注 → `:obsolete`，用 `anchor_quote` 展示"原文曾经是什么" |

`anchor_quote` 存的是**提批注时 block 内容的快照**，配合 `anchor_version_id`，用来回答"我当初是针对什么内容提的这条批注"。这在 block 被反复改写后很重要——批注正文说"这段太啰嗦"，但那段早已面目全非，没有快照就读不懂了。

### AI 处理批注的流程

```mermaid
sequenceDiagram
    participant H as 人
    participant S as PMO 服务端
    participant A as pi agent

    H->>S: 在 block 上提批注（3 条）
    H->>S: 触发"让 AI 处理批注"
    S->>A: prompt（预注入：文档全部 block + 3 条未解决批注）
    A->>S: pmo_get_blocks（确认最新版本）
    A->>S: pmo_apply_block_ops(base_version, ops)
    S-->>A: 201 新版本
    A->>S: pmo_resolve_annotation(id, note) × 3
    S-->>H: Channels 推送 + Webhook 外推
    H->>S: 逐条确认（→ resolved）或驳回（→ open）
```

**驳回的语义**：批注回到 `:open`，`addressed_note` 保留在历史里，人可以追加一条 `annotation_replies` 说明"为什么这样改不行"。下一轮注入给 AI 的上下文会包含这些往返记录。

### 针对单条批注单开会话

某条批注需要深入讨论时（比如涉及一个需要来回澄清的技术决策），可以为它单独开一个 AI 会话（`conversations.scope == :annotation`）。

优势是**上下文聚焦**：只注入目标 block 及其邻近上下文 + 这条批注的讨论历史，而不是整篇文档。既省 token，也让 AI 不跑偏（见 [06](06-agent-integration.md)）。

讨论完后会话可归档；若讨论结论需要改文档，AI 在这个会话里同样调 block ops 提交。

---

## 3. 评审轮次

### 一轮是什么

一轮 = **「AI 提交某个版本 → 人评审 → 做决策」** 的完整循环。轮次绑定具体的 `version_id`。

```mermaid
stateDiagram-v2
    [*] --> open : 发起评审（针对 v4）
    open --> approved : 通过 → 文档定稿
    open --> changes_requested : 要求修改（带 feedback）
    open --> dismissed : 关闭本轮，不推进
    changes_requested --> [*] : AI 迭代后可发起新一轮（针对 v5）
    approved --> [*]
    dismissed --> [*]
```

三态决策直接对应 plannotator 的 `approved` / `annotated` / `dismissed`（见 [01](01-references.md)）：

| 决策 | 含义 | 后续 |
|---|---|---|
| `:approved` | 通过，文档定稿 | `baseline_version_id` 前移，文档 → `:baselined` |
| `:changes_requested` | 要求修改，`decision_note` 承载 feedback 摘要 | AI 继续迭代，改完发起新一轮 |
| `:dismissed` | 关闭本轮，不推进也不定稿 | 文档回到 `:draft`，可以随时重新发起 |

**不变量**：一个文档同时最多一个 `:open` 的轮次。

### 与文档状态的联动

`documents.status`（见 [02](02-domain-model.md)）随轮次变化：

| 动作 | `documents.status` |
|---|---|
| 发起评审轮次 | `:draft` → `:in_review` |
| 决策 `:approved` | → `:baselined` |
| 决策 `:changes_requested` | → `:draft`（AI 继续迭代） |
| 决策 `:dismissed` | → `:draft` |
| `:baselined` 状态下产生新版本 | → `:draft`（见 [03](03-doc-versioning.md) 的副作用） |

注意 `:in_review` 状态下 **AI 仍然可以修改文档**——`changes_requested` 之前人就可能一边评审一边让 AI 调整。这会让本轮的评审目标版本过期，见下文。

### 评审时看什么

- **第一轮**：展示全文
- **后续轮**：展示 `previous_round.version` → `current_round.version` 的 **block 级 diff**（借鉴 plannotator 的 Plan Diff）
- **定稿后再改**：可以看"相对上次 baseline 改了什么"

这是评审效率的关键。第五轮评审时人不该被迫重读全文，只看这一轮改动的那几个 block 就够了。

### 轮次内讨论

`review_comments` 可以挂在具体 block 上，也可以是针对整轮的整体意见（`block_id` 为 nil）。

**生命周期**：轮次做出决策后归档（`archived_at`），讨论**默认折叠，不显示在文档视图里**。归档不等于删除——数据保留，可以展开回看某轮当时讨论了什么。

### 评审目标版本过期

`review_rounds.version_id` 绑定的是具体版本。如果评审进行中 AI 又改了文档（`changes_requested` 后的正常迭代就是这样），这一轮的评审目标就过期了。

页面必须**清晰表达**这个状态：「你正在评审 v4，文档当前是 v5」，并提供"针对 v5 重新发起一轮"的动作。不要静默地把评审对象换成最新版——那会让人以为自己批的是刚看过的内容。

### 收尾：沉淀为经验

轮次做决策时，可以勾选若干条 `review_comments` →「沉淀为经验」→ 生成 `knowledge_notes` 记录（`source_kind == :review_comment`，`promoted_to_note_id` 回指）。

用途：那些**超出本文档范围的通用教训**（"以后所有涉及数据迁移的方案都要写回滚步骤"）不该跟着轮次一起被折叠掉。

**MVP 范围**：经验条目可创建、可列出、可翻阅。**不做检索**——检索属于后置的知识库能力（见 [09](09-architecture.md)）。

---

## 4. 定稿

### 签收规则：点通过即可

因为 MVP 只有一个使用者（见 [decisions D6](decisions.md)），定稿规则退化为最简形式：

- 点「通过」，文档即定稿
- 不需要指定审批人、不需要签收人、不记录是谁批的
- 只记录 `decided_at` 与 `decision_note`

**单人场景下定稿的意义不是"获得他人批准"，而是给自己设一个检查点**——把"这一版我认可了"这件事显式记录下来，从此有了 baseline，后续改动都能回答"相对上次认可的版本改了什么"。这也是参考对象 plannotator 的用法：它本身就是单人工具，一轮一轮评审是自我检查的仪式（见 [01](01-references.md)）。

代价是没有任何门槛防止误操作——手滑点了通过就定稿了。引入第二个使用者时，这里是第一个需要加固的地方（见 [09](09-architecture.md) 演进路径第三步）。

### 定稿做了什么

```
1. review_round.status → :approved，填 decided_at
2. document_version.approved_at → now
3. document.baseline_version_id → 该版本
4. document.status → :baselined
5. 归档该文档的 :document scope 会话（控制上下文膨胀，见 06）
6. 归档本轮讨论；处理勾选的经验沉淀
7. 落 notification_events（document.baselined）→ Webhook 外推
```

第 5 步值得注意：**定稿是会话的天然分界点**。定稿后下次讨论新起一个 pi session，避免常驻会话把整个项目历史都拖在上下文里。

### 定稿之后

- 文档**可以继续改**。版本号继续线性递增，`documents.status` 自动回到 `:draft`
- `baseline_version_id` **保持指向上次定稿的版本**，因此随时可以看"相对上次定稿改了什么"
- `baseline_version_id` **只能前移**，不能回退到更早的版本

### 未解决批注下能否定稿

**默认允许，但显式警示**：发起定稿时若存在 `:open` 或 `:addressed` 状态的独立批注，页面列出这些批注并要求二次确认。

理由：独立批注的性质是"长期观点"，其中一部分（如"需要持续关注 X 团队排期"）本来就不该阻塞定稿。硬性阻塞会逼人为了定稿而草率地把批注标 resolved，反而破坏批注的价值。

这条是设计判断，列入 [待定问题](10-open-questions.md) 供复议。

---

## 5. 完整流程串起来

```mermaid
sequenceDiagram
    participant H as 人（Web）
    participant S as PMO
    participant A as pi agent
    participant W as Webhook

    H->>S: 在文档默认会话里描述需求
    S->>A: prompt（预注入项目概览 + 空文档）
    A->>S: pmo_apply_block_ops → v1
    S->>W: document.version_created
    S-->>H: Channels 流式输出 + 版本就绪

    H->>S: 发起评审（针对 v1）
    S->>W: review.round_opened
    H->>S: 提 3 条轮次内讨论 + 2 条独立批注
    H->>S: 决策 changes_requested（feedback）

    S->>A: prompt（预注入 v1 全文 + feedback + 2 条批注）
    A->>S: pmo_apply_block_ops → v2
    A->>S: pmo_resolve_annotation × 2
    S->>W: document.version_created / annotation.addressed

    H->>S: 确认 2 条批注 → resolved
    H->>S: 发起评审（针对 v2，展示 v1→v2 diff）
    H->>S: 决策 approved + 勾选 1 条讨论沉淀为经验
    S->>W: document.baselined
    Note over S: baseline 前移；会话归档；经验入库

    H->>S: 触发任务分解
    S->>A: prompt（预注入 v2 定稿全文）
    A->>S: pmo_create_tasks
    S->>W: tasks.created
```
