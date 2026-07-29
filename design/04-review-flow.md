# 批注、评审迭代与定稿审批

## 1. 只有一类讨论

**系统里的讨论只有一种：批注。** 无论是"这版第三段太啰嗦"这种推动当前版本改好的过程意见，还是"这里依赖 X 团队排期，要持续关注"这种想长期留着的观点，都是同一张表里的一行。

原设计把它们分成两类（`review_comments` 与 `annotations`），已推翻，见 [D8](decisions.md)。

### 一条批注的三个可变维度

不分类不等于没有差别，差别改由**字段**表达，而不是由**表**表达：

| 维度 | 取值 | 表达什么 |
|---|---|---|
| **锚点数量** | 0 / 1 / N 个 block | 0 = 针对整篇或整轮的整体意见；1 = 针对某段；N = 针对这几段 |
| **`review_round_id`** | 有值 / nil | 有值 = 在某轮评审过程中提的；nil = 平时随手提的 |
| **`status`** | open / addressed / resolved / obsolete / swept | 走到哪一步了 |

原来"这条属于哪一类"的判断，现在拆成了这三个维度的组合。**提意见的人不需要预先判断它是过程性的还是长期的**——那个判断留到定稿时的纯净化再做（见 §5）。

### 为什么不再分

原本分表是为了防止**文档越用越脏**：过程性意见在定稿后毫无价值，却会永久占据评论区，把值得留存的意见淹没。这个洞察来自 plannotator——它的标注是**一轮一轮**的，不是持续留在文件上的评论流（见 [01](01-references.md)）。

问题在于，**分表把判断压在了提意见的那一刻，而那恰恰是最难判断的时刻**：刚发现一个问题时，你还不知道它是这一版的噪音还是会长期成立的观点。

[§5 纯净化](#5-纯净化定稿时清空批注)把这个判断挪到定稿时——那时回头看一目了然。**"变脏"这个原始问题被直接解决之后，分表就不再有存在理由了。**

### 合并失去了什么

**唯一真正的损失是自动折叠。** 原先轮次内讨论随轮次决策自动收起，不需要人管；现在所有批注都活到定稿纯净化为止。在 `changes_requested` 之后到下次定稿之间，侧栏会比原设计更挤。

**缓解手段是展示策略，不是数据模型**：

- 默认折叠 `:addressed` 的（AI 说改好了，等人确认）
- 默认折叠 `review_round_id` 指向已关闭轮次的
- `:obsolete`（锚点全没了）与 `:swept` / `:resolved` 默认隐藏，可展开回看

这些都是查询与 UI 的事，随时可调，不像分表那样锁死在结构里。

---

## 2. 批注

### 状态机

```mermaid
stateDiagram-v2
    [*] --> open : 人提出批注
    open --> addressed : AI 改了对应 block 并声明已处理
    addressed --> resolved : 人确认
    addressed --> open : 人驳回（改得不对）
    open --> obsolete : 全部锚点 block 被删除
    addressed --> obsolete : 全部锚点 block 被删除
    open --> swept : 定稿时纯净化
    addressed --> swept : 定稿时纯净化
    resolved --> [*]
    obsolete --> [*]
    swept --> [*]
```

| 状态 | 含义 |
|---|---|
| `:open` | 待处理 |
| `:addressed` | AI 声明已处理，附 `addressed_note` 说明改了什么、在哪个版本改的 |
| `:resolved` | 人确认处理到位 |
| `:obsolete` | **全部**锚点 block 已被删除，批注失去附着对象 |
| `:swept` | 定稿时被纯净化清掉——不是"解决了"，是"这一版翻篇了"。见 §5 |

**关键设计**：AI 只能把批注推到 `:addressed`，**不能自己标 `:resolved`**。确认权在人手里。这防止 AI 自说自话地宣布问题已解决。

### 锚定机制

**一条批注可以锚定 0 到 N 个 block**（`annotation_anchors`，见 [02](02-domain-model.md) §5）：

| 锚点数 | 用途 |
|---|---|
| **0** | 针对整篇文档或整轮评审的整体意见（"这一版方向不对"） |
| **1** | 针对某一段 |
| **N** | 针对几段（"这三段整体逻辑不通"），可以不连续 |

零锚点这一档是合并两类讨论后必须支持的——原先只有 `review_comments` 能表达不挂 block 的整体意见。

因为 block id 一经创建永不变更（见 [03](03-doc-versioning.md)），批注锚点**不会因为 AI 改了内容而失效**：

| 情况 | 批注怎么办 |
|---|---|
| 锚点 block 内容被 `update` | 批注**保持原状态**。block id 没变，批注仍然指向正确的位置 |
| 锚点 block 被 `move` | 批注跟着走，无需处理 |
| **部分**锚点 block 被 `delete` | 批注**仍然有效**，标记"部分锚点已失效"，被删的那几段用 `anchor_quote` 展示原文 |
| **全部**锚点 block 被 `delete` | 批注 → `:obsolete` |
| 本来就是**零锚点** | 与 block 无关，永不 `:obsolete` |

部分失效不降级为 `:obsolete`，因为意见本身通常还成立——"这三段逻辑不通"在其中一段被删之后，剩下两段的关系往往仍是问题。

**锚点记的是 block 集合，不是"从 A 到 B"的范围。** block 顺序会因 `move` 变化，范围锚点在重排后可能圈进无关内容甚至首尾颠倒；显式列出 id 不受影响。

`anchor_quote` 逐锚点存**提批注时该 block 内容的快照**，配合 `anchor_version_id`，用来回答"我当初是针对什么内容提的这条批注"。这在 block 被反复改写后很重要——批注正文说"这段太啰嗦"，但那段早已面目全非，没有快照就读不懂了。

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

### 评审过程中提的批注

在一轮评审里提的意见，就是 `review_round_id` 有值的普通批注（见 §1）。锚点可以是 0 个（针对整轮）、1 个或多个 block。

**它们不随轮次消失。** 轮次决策后 `archived_at` 只归档轮次本身；批注继续存在，因为下一轮 AI 还要靠它们知道该改什么。真正的清理发生在定稿时的纯净化（见 §5）。

评审面板按 `review_round_id` 筛出本轮的意见；文档侧栏则显示这篇文档上所有未关闭的批注，不分轮次。**同一批数据，两个视角。**

### 评审目标版本过期

`review_rounds.version_id` 绑定的是具体版本。如果评审进行中 AI 又改了文档（`changes_requested` 后的正常迭代就是这样），这一轮的评审目标就过期了。

页面必须**清晰表达**这个状态：「你正在评审 v4，文档当前是 v5」，并提供"针对 v5 重新发起一轮"的动作。不要静默地把评审对象换成最新版——那会让人以为自己批的是刚看过的内容。

### 收尾：沉淀为经验

轮次做决策时，可以勾选若干条批注 →「沉淀为经验」→ 生成 `knowledge_notes` 记录（`source_kind == :annotation`，`promoted_to_note_id` 回指）。

用途：那些**超出本文档范围的通用教训**（"以后所有涉及数据迁移的方案都要写回滚步骤"）不该跟着这篇文档一起翻篇。

这个入口和纯净化时的「沉淀为经验」是同一个动作，只是时机不同——轮次收尾时随手挑，或者定稿清算时统一挑。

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
1. review_round.status → :approved，填 decided_at / decided_by_actor_id
2. document_version.approved_at → now
3. document.baseline_version_id → 该版本
4. document.status → :baselined
5. 归档该文档的 :document scope 会话（控制上下文膨胀，见 06）
6. 归档轮次本身（review_round.archived_at）；处理勾选的经验沉淀
7. 纯净化：把文档上所有未关闭的批注过一遍，填 review_round.swept_at（见 §5）
8. 落 notification_events（document.baselined）→ Webhook 外推
```

第 6 步归档的**只是轮次记录**，不是批注——批注的去留由第 7 步逐条决定。

第 5 步值得注意：**定稿是会话的天然分界点**。定稿后下次讨论新起一个 pi session，避免常驻会话把整个项目历史都拖在上下文里。

### 定稿之后

- 文档**可以继续改**。版本号继续线性递增，`documents.status` 自动回到 `:draft`
- `baseline_version_id` **保持指向上次定稿的版本**，因此随时可以看"相对上次定稿改了什么"
- `baseline_version_id` **只能前移**，不能回退到更早的版本

### 未解决批注下能否定稿

**不阻塞，但定稿时强制清算一次。**

硬性阻塞（要求批注全部 resolved 才能定稿）会逼人为了定稿而草率地标 resolved，反而破坏批注的价值——批注里本来就有一部分（"需要持续关注 X 团队排期"）不该阻塞任何东西。

但"完全不管、只弹个警示"也不对，那样批注只会一直堆着。所以定稿时把它们**统一过一遍**，逐条决定去向。这个动作就是下一节的**纯净化**，它同时是这个问题的答案，**不是另一套并行机制**。

原设计判断（"允许 + 二次确认警示"）已被替代，变更过程见 [Q9](10-open-questions.md)。

---

## 5. 纯净化：定稿时清空批注

### 要解决什么

多轮讨论下来，文档上会积一层批注。其中大部分是**推动这一版改好**用的，定稿之后就没有价值了，但它们不会自己消失——**文档越用越脏**。

[D8](decisions.md) 原本的解法是在**提意见的那一刻**分类：过程性的进一张表，长期的进另一张表。这个解法有效，但它把判断压在了最不好判断的时刻——刚看到问题时，你往往还不知道这条意见会不会长期成立。

**纯净化把这个判断挪到定稿那一刻。** 那时你回头看，哪些是过程噪音、哪些值得留下，一目了然。既然如此，分表也就没必要了——这正是 D8 被推翻、两张表合并的原因。

**所以纯净化不是分类机制的补充，而是它的替代。**

### 怎么做

定稿（`:approved`）时，弹出这篇文档上所有 `:open` / `:addressed` 的批注（**不分是哪一轮提的、也不分有没有锚点**），逐条选择去向：

| 选择 | 结果 |
|---|---|
| **清除**（默认） | → `:swept`，填 `swept_in_round_id`。不再显示在文档上，数据保留可回看 |
| **保留** | 状态不变，继续挂在新基线上。用于确实需要长期跟踪的观点 |
| **确认已解决** | → `:resolved`。这条意见被这一版满足了 |
| **沉淀为经验** | 另建 `knowledge_notes`，原批注按上面三选一处理 |
| **转为增补文档** | **勾选若干条 → 新建一篇文档**，见下 |

**默认是清除**，因为定稿的含义就是"这一版我认可了"——绝大多数针对这一版的意见到此为止。保留是需要主动选的那一项，不是反过来。

`review_rounds.swept_at` 记录这一轮是否执行过纯净化。

### 「转为增补文档」：给"这版不做但要做"一个正经归宿

清算时经常遇到第三类批注——**不是过程噪音，也不是要长期挂着的观点，而是"这件事该做，但不在这一版的范围里"**。

原来只有两个选择：清除（丢了）或保留（继续挂在一篇已定稿的文档上，越积越多）。两个都不对。

**做法**：勾选若干条批注 →「转为增补文档」→ 系统新建一篇文档（`parent_id` 指向当前文档），把这些批注的正文与锚点上下文交给 AI，作为初稿的素材。原批注 → `:swept`，并填 `promoted_to_document_id` 回指。

| | 沉淀为经验（`knowledge_notes`） | 转为增补文档 |
|---|---|---|
| 内容性质 | **超出本文档**的通用教训 | **本主题下**还没做的事 |
| 例子 | "以后涉及数据迁移的方案都要写回滚步骤" | "缓存失效策略这一版没覆盖，要单独讨论" |
| 去向 | 知识条目，可翻阅 | **一篇新文档，会走完整的讨论—评审—定稿—分解任务闭环** |

**为什么这个出口重要**：它让定稿真的能"定"。否则一篇文档会因为几条"以后要做"的批注永远收不了尾——要么被迫扩大范围继续改，要么把意见丢掉。转成增补文档之后，当前这版干净地结束，未尽事宜变成下一篇文档的起点，而且**天然带着来源**（`promoted_to_document_id` 指得回来）。

### 与既有机制的关系

- **它是唯一的清理入口**。合并两张表之后没有"随轮次自动折叠"了，所有批注都靠纯净化收口
- **不改变 `:obsolete` 的语义**。`:obsolete` 是锚点 block 被删导致的被动失效，`:swept` 是定稿时的主动清算，两者原因不同
- **轮次归档与批注清算是两件事**。`review_rounds.archived_at` 归档的是轮次记录本身，批注的去留由纯净化逐条决定

### 为什么清理必须是显式动作，不能靠"锚点还活着"自动筛

合并两类讨论时曾考虑过一个更省事的收尾方式：不做纯净化，**能锚在现存 block 上的就显示，锚点没了的就隐藏**。

这个方案在我们的模型里不成立，因为 **block id 在 `update` 时不变**（见 [03](03-doc-versioning.md)）。"这版第三段太啰嗦"锚在 block B 上，AI 改写了 B 的内容，B 仍然活着，批注照样显示——而它恰恰是最该被清掉的那类。只有 `delete` 才会失锚，但大多数修改是 `update`，不是 `delete`。零锚点的整体意见更是永远不会失锚。

换句话说：**锚点存活筛掉的是"位置没了"的批注，不是"过时了"的批注**。这两件事不相关。

所以合并是对的，但合并之后必须有一个**显式的清理动作**兜底——否则一张表会比两张表更脏。纯净化就是这个动作，它不是可选的补充，是合并成立的前提。

---

## 6. 完整流程串起来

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
    H->>S: 提 5 条批注（1 条零锚点针对整轮，4 条挂 block）
    H->>S: 决策 changes_requested（feedback）

    S->>A: prompt（预注入 v1 全文 + feedback + 5 条未解决批注）
    A->>S: pmo_apply_block_ops → v2
    A->>S: pmo_resolve_annotation × 4
    S->>W: document.version_created / annotation.addressed

    H->>S: 确认 4 条批注 → resolved
    H->>S: 发起评审（针对 v2，展示 v1→v2 diff）
    H->>S: 决策 approved + 勾选 1 条批注沉淀为经验
    S-->>H: 纯净化清单：剩余批注逐条选去向
    H->>S: 1 条保留 / 2 条清除（→ swept）
    S->>W: document.baselined
    Note over S: baseline 前移；会话归档；经验入库；swept_at 落库

    H->>S: 触发任务分解
    S->>A: prompt（预注入 v2 定稿全文）
    A->>S: pmo_create_tasks
    S->>W: tasks.created
```
