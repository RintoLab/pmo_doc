# 文档存储、版本与并发

这是整套设计的地基。三个核心主张：

1. 文档由**稳定 id 的 block 序列**组成，block id 一经创建永不变更
2. **block ops API 是文档唯一的写入面**——不存在"编辑文档文件"这个概念
3. 版本**线性单向演化**，靠乐观锁 + 拒绝写入保证不出现冲突

---

## 1. block 模型

### 什么是 block

block 是 Markdown 的块级单元。切分粒度：

| `kind` | 对应 Markdown | 说明 |
|---|---|---|
| `:heading` | `#` ~ `######` | 带 `heading_level` |
| `:paragraph` | 普通段落 | 空行分隔 |
| `:list` | 完整的一个列表 | **整个列表是一个 block**，不是每个列表项一个 |
| `:code` | 围栏代码块 | 含语言标记 |
| `:table` | 表格 | 整张表一个 block |
| `:quote` | 引用块 | 整块引用一个 block |
| `:image` | 图片 | `content` 存 `{attachment_id, alt}`，图片本体在对象存储（见 [02](02-domain-model.md)） |

**为什么列表和表格整体成块**：一个列表内部的项经常整批重写，拆成多个 block 会让 diff 噪音变大、批注锚点变碎。整体成块的代价是"改一项要重写整块"，但因为写入方是 AI，重写整块的成本它承担得起。

### 段落级切分会不会太细：**存储粒度与锚点粒度是两回事**

会有这个疑问是自然的——"这三段整体逻辑不通"是很常见的意见，而每段各是一个 block，听起来只能挑一段来提。

**解法不是把 block 切粗，而是让锚点可以覆盖多个 block。** 这两个粒度必须分开看：

| | 应该多细 | 为什么 |
|---|---|---|
| **存储切分粒度** | **细**（段落级） | diff 精度的唯一来源。切粗了，改一句话整节都算 `modified`，[§5 的 diff](#5-git-语义如何自建) 就失去意义 |
| **批注锚点粒度** | **可变**（1 到 N 个 block） | 表达力的来源。意见针对的是"一段"还是"这几段"，由提意见的人决定 |

把两者绑死是原设计的疏漏。放粗切分会直接损害这份文档的核心价值（确定性的 block 级 diff），而放开锚点不影响存储模型分毫——**批注是挂在 block 上的引用，不是 block 的一部分**。

所以：`annotations` 支持**多 block 锚点**（见 [02](02-domain-model.md) §5 的 `annotation_anchors`），UI 上允许跨段落选中。切分粒度维持段落级不变。

**注意这只是"人提意见"这一侧的问题。** AI 那侧本来就没有这个限制——一批 ops 可以包含任意多个 `update`，"统一修改多个段落"一直是支持的。不要因为这条反馈去改 block ops。

### block id

- **ULID**，创建时生成，**一经创建永不变更**
- 这是批注锚点（[04](04-review-flow.md)）与任务溯源（[05](05-task-management.md)）的基础。整个系统的可追溯性都挂在这个不变性上
- block 被删除时，id 不回收、不复用。`blocks.deleted_in_version_id` 记录它在哪个版本消失

### ULID 是什么，和 UUID 什么关系

**ULID = Universally Unique Lexicographically Sortable Identifier。** 它和 UUID 一样是 128 位，可以互相转换，区别在编码与内部结构：

| | UUIDv4 | ULID |
|---|---|---|
| 位数 | 128 | 128（**一样**） |
| 文本形式 | 36 字符 hex + 连字符<br/>`f47ac10b-58cc-4372-a567-0e02b2c3d479` | 26 字符 Crockford Base32<br/>`01ARZ3NDEKTSV4RRFFQ69G5FAV` |
| 内部结构 | 122 位随机 | **48 位毫秒时间戳 + 80 位随机** |
| 排序 | 完全随机 | **字典序 = 时间序** |

**这个项目全表都用 ULID，理由是有序性**：

1. **索引友好**。UUIDv4 完全随机，主键索引的 B-tree 页面被随机撑开、频繁分裂，写放大明显；ULID 单调递增，插入接近追加，索引局部性好得多
2. **自带创建时间**。从 id 就能读出大致创建时刻，排查问题时不必回表看 `inserted_at`
3. **文本更短更干净**。26 字符、无连字符，放进 URL 和日志里都舒服，双击可全选

**三个要注意的点**：

- **同一毫秒内产生的多个 ULID，相对顺序不保证**（除非用单调递增模式）。所以**绝不能拿 ULID 当排序依据**——本设计里 block 的顺序用 fractional index 单独表达（见下），正是回避了这个坑。实现时不要"顺手"改成按 id 排序
- **ULID 会泄露创建时间**。对内部部署的系统无所谓，但别把它用在需要不可预测性的地方（比如分享链接的 token）
- **存储形式**：128 位可以直接存进 Postgres 原生的 `uuid` 类型（省空间、索引快），也可以存 `char(26)`（可读）。这是实现选择，两种都行

**和 UUIDv7 的关系**：UUIDv7 是标准化的时间有序 UUID，解决的是**同一个问题**，且能直接用 Postgres 原生 `uuid` 类型与生态工具。ULID 与 UUIDv7 在这个项目里是可以互换的选择，本文写 ULID 但没有论证过为什么不是 UUIDv7——列入 [Q17](10-open-questions.md)。

### 排序

用 **fractional index**（字符串形式的有序键，如 `"a0"`、`"a0V"`、`"a1"`）。

- 在两个 block 之间插入，只需生成一个介于两者之间的键，**不需要重排后续 block**
- 避免整数 position 在批量插入时反复重排、产生大量无意义的 `:move` 记录

### 内容存哪

| 表 | 存什么 |
|---|---|
| `blocks` | block 的**身份注册表**：id、kind、何时引入、何时删除。**不存内容** |
| `block_revisions` | 每个版本对每个 block 做了什么操作 + 该版本下的内容 |
| `current_blocks` | 当前正文的**物化快照**，读路径直接查它 |

读当前文档 = 查 `current_blocks` 按 `position` 排序，**不做版本回放**。回放只在看历史版本或算 diff 时才发生。

---

## 2. 版本模型

### 线性链

```
v1 ← v2 ← v3 ← v4 ← v5(current)
              ↑
         baseline
```

- `document_versions.number` 从 1 严格连续递增，**无空洞**
- `base_version_id` 必须指向 `number - 1` 的那个版本——**不允许分叉**
- 版本一经创建**不可修改**（唯一例外是 `approved_at` 字段）
- `documents.baseline_version_id` 指向最近一次定稿的版本，**只能前移**

### 一次提交产生一个版本

一批 block ops + `base_version` → 在**一个事务里**：

1. 校验 `base_version == document.current_version.number`，不等则整批拒绝
2. 创建新的 `document_versions` 记录（`number = base_version + 1`）
3. 为每个 op 写一条 `block_revisions`；`:insert` 同时创建 `blocks` 记录，`:delete` 同时填 `blocks.deleted_in_version_id`
4. 同步更新 `current_blocks` 快照
5. 更新 `documents.current_version_id`；若文档原本是 `:baselined`，改回 `:draft`
6. 检查受影响的批注（**全部**锚点 block 被删 → `:obsolete`）与任务（来源 block 被改 → 打 `source_changed_at`）
7. 落一条 `notification_events`（`document.version_created`）

**不变量**：`current_blocks` 与 `current_version_id` 必须在同一事务内保持一致，任何时刻不允许二者错位。

---

## 3. block ops —— 唯一的写入面

### 四种操作

| op | 参数 | 语义 |
|---|---|---|
| `insert` | `after_block_id`（nil = 插到最前）、`kind`、`content`、`heading_level?` | 新建一个 block，服务端分配 id 与 position |
| `update` | `block_id`、`content` | 改内容。**不能改 `kind`**——要改类型就 delete + insert |
| `delete` | `block_id` | 标记删除 |
| `move` | `block_id`、`after_block_id` | 只改 position，不改内容 |

### 提交格式

```json
{
  "base_version": 4,
  "summary": "补充数据模型章节，处理 3 条批注",
  "ops": [
    {"op": "update", "block_id": "01HXXX...", "content": "..."},
    {"op": "insert", "after_block_id": "01HXXX...", "kind": "paragraph", "content": "..."},
    {"op": "delete", "block_id": "01HYYY..."}
  ]
}
```

### 硬性约束

- **不存在"编辑文档文件"这个概念。** 无论调用方是 AI、内部服务，还是将来可能出现的其它客户端，都只能走这组 ops
- pi agent 自带的 `read` / `write` / `edit` 工具对文档**完全无效**——文档不在文件系统上（见 [06](06-agent-integration.md)）
- 一批 ops 内，同一个 `block_id` 最多出现一次。想"改内容又移动位置"要拆成两次提交，或者用 `insert` + `delete` 表达
- ops 按数组顺序应用；后面的 op 可以引用前面 op 新建的 block（服务端在应用过程中维护临时 id 映射）

### 为什么这么设计

| 好处 | 说明 |
|---|---|
| 可审计 | 每次改动都是结构化的操作列表，能精确回答"这一版动了哪些 block" |
| 锚点稳定 | 批注挂在 block id 上，AI 改 block 内容不会让批注失效 |
| 批注能闭环 | AI 改哪个 block 是明确的，可以对应到"处理了哪条批注" |
| 乐观锁有唯一守门点 | 所有写入走同一个入口，`base_version` 校验无法绕过 |
| token 成本低 | AI 只需输出改动的 block，不必重复输出全文 |

对比"AI 输出全文 → 服务端解析入库"的方案：长文档每轮重复输出全文成本高且容易漂移，重新切块会导致 block id 无法保持，批注锚点全部失效，也无法知道哪条批注被处理了。

---

## 4. 乐观锁协议

### 写入流程

```mermaid
sequenceDiagram
    participant A as 调用方（AI extension）
    participant S as PMO 服务端
    A->>S: GET blocks → 返回 blocks + current_version=4
    A->>S: POST block_ops (base_version=4, ops=[...])
    alt base_version == current_version
        S-->>A: 201 新版本 5
    else base_version != current_version
        S-->>A: 409 stale_document (current=6, diff v4→v6)
    end
    Note over A: 收到 409 → 用返回的 diff 理解变化 → 重做一次
```

### 409 响应体

```json
{
  "error": "stale_document",
  "base_version": 4,
  "current_version": 6,
  "diff": {
    "changed_blocks": [
      {"block_id": "01HXXX...", "op": "update", "before": "...", "after": "..."},
      {"block_id": "01HZZZ...", "op": "insert", "after": "..."}
    ]
  },
  "message": "文档已被更新到版本 6，请基于最新内容重做"
}
```

**关键点**：409 直接把 diff 带回来，调用方不必再发一次读请求。extension 侧据此**自动重试一次**；再次冲突则把情况报告给 AI，让它在对话里说明并重新组织改动。

### 为什么冲突面其实很小

写入方只有 AI（含并发溢出进程）。**人不能编辑文档**（见 [decisions](decisions.md)），所以不存在"人和 AI 抢同一份文档"的经典冲突场景。乐观锁主要防的是：

- 同一项目常驻 Runner 与溢出 Runner 同时改同一篇文档
- Runner 崩溃重启后的重复提交
- extension 的重试逻辑本身

### 单向演化的含义

- **没有分支**：不存在从旧版本拉出一条平行线的可能
- **没有合并**：因此不需要合并算法、不需要冲突解决 UI
- **拒绝而非合并**：`base_version` 不匹配一律整批拒绝，绝不尝试自动并入

这是整套设计里最省事的一个假设。代价是：如果两个会话分别让 AI 改同一篇文档，后提交的那个必须重做。

### 并发粒度是可以放开的

上面说的"拒绝"是**文档级**的判定，这是 MVP 选的最严格档位。日后（尤其是使用者从一个人变成一个团队时）可以**下放到 block 级**而不推翻任何东西：

```
现在：base_version != current_version                    → 拒绝
将来：base_version != current_version
      且 两版本间改动的 block 集合 ∩ 本次 ops 的 block 集合 = ∅
                                                         → 自动 rebase，正常提交
      有交集                                              → 才拒绝
```

为什么这条路是通的：

- **版本链仍然线性**。这是 fast-forward + 自动 rebase，不是分支合并。单向演化约束的是版本拓扑，不是并发度
- **存储模型完全不用改**。`block_revisions` 已经按版本记下了每个 block 的操作，"两版本之间改了哪些 block"是一次现成的查询
- **稳定 block id 让"无交集"这个判定是精确的**，不需要相似度猜测

所以"不允许冲突"这个假设不是团队场景的死路。详见 [decisions D4](decisions.md) 与 [09](09-architecture.md) 的规模化路线。

---

## 5. git 语义如何自建

我们要的是 git 的**能力**（diff、历史、回溯），不是 git 本身。DB 是唯一真相源，不写任何 git 仓库。

### diff：任取两个版本

按 block id 对齐，输出块级变化：

```
版本 v3 → v6 的 diff
─────────────────────────────
  01HAAA  unchanged   ## 架构设计
~ 01HBBB  modified    段落内容变化（内部再做行级 diff）
+ 01HCCC  added       新增段落
- 01HDDD  removed     删除的段落
→ 01HEEE  moved       位置从 a3 移到 a1
```

算法：

1. 取 `v_from` 与 `v_to` 各自的 block 集合（回放 `block_revisions` 到那个版本）
2. 按 block id 做全外连接：
   - 两边都有、内容相同、position 相同 → `unchanged`
   - 两边都有、内容不同 → `modified`，块内做**行级 diff**
   - 两边都有、内容相同但 position 不同 → `moved`
   - 只在 `v_to` 有 → `added`
   - 只在 `v_from` 有 → `removed`

**因为 block id 稳定，diff 不需要任何相似度匹配或启发式猜测**——这是 git 的行级 diff 做不到的确定性。

### 历史：block 的演化史

某个 block 的全部 `block_revisions` 按版本排序，就是它的演化史——相当于 `git log -p <file>`，但粒度到段落，且不受文件重命名/移动的干扰。

### 评审时看什么

评审轮次展示的是**相对上一轮版本**的 diff（借鉴 plannotator 的 Plan Diff，见 [01](01-references.md)）：

- 第一轮：展示全文
- 后续轮：展示 `previous_round.version` → `current_round.version` 的 block 级 diff
- 定稿后再改：可以看"相对上次 baseline 改了什么"

### 不做什么

- **不做 branch / merge**：单向演化假设直接排除
- **不做 cherry-pick / revert**：如果要撤销某次改动，做法是让 AI 提一批反向 ops 生成新版本——历史向前，不回头
- **不落真 git 仓库**：理由见 [decisions](decisions.md)。若日后需要对外共享文档，可以加"定稿时单向导出 Markdown"作为独立能力，但那是导出，不是真相源

---

## 6. 副作用：改文档会波及什么

一次 block ops 提交除了产生新版本，还会触发这些连带处理，都在同一事务内完成：

| 情况 | 处理 |
|---|---|
| 批注**全部**锚点 block 被 `delete` | 批注状态 → `:obsolete`（保留 `anchor_quote` 以便展示上下文） |
| 批注**部分**锚点 block 被 `delete` | 批注仍然有效，标记"部分锚点已失效"（见 [04](04-review-flow.md)） |
| 批注锚点的 block 被 `update` | 批注保持原状态。**不自动失效**——block id 没变，批注仍然有效 |
| 任务来源的 block 被 `update` 或 `delete` | 任务打 `source_changed_at` 标记，看板卡片上显示"来源已变更"。**不自动修改任务** |
| 文档原本是 `:baselined` | 改回 `:draft`，`baseline_version_id` 保持不动 |
| 有 `:open` 的评审轮次 | 轮次保持 open，但页面提示"评审目标版本已过期"，需重新提交本轮 |

最后一条要注意：`review_rounds.version_id` 绑定的是具体版本。AI 在评审进行中又改了文档，会让这一轮的评审目标失效——这是正常的迭代流程（`changes_requested` 之后就该这样），页面需要清晰表达"你正在看的是 v4，但文档已经到 v5 了"。
