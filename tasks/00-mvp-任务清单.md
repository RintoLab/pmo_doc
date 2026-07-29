# MVP 任务清单

这份文档把 [design/](../design/) 里的设计拆成**可逐条执行的任务**。粒度标准是：**一条任务 = 一次完整的、能独立验收的交付**——AI 接到它能一口气做完，做完之后有明确的"对不对"的判据。

这和 [05 §2](../design/05-task-management.md) 里对任务粒度的要求是同一条：做不到一口气完成的，就该裂解。

## 怎么读这份清单

| 列 | 含义 |
|---|---|
| **编号** | `T<阶段>.<序号>`。引用时用编号 |
| **任务与范围** | 做什么，以及**明确不做什么**（防止范围蔓延） |
| **依赖** | 必须先完成的任务。没写依赖的可以随时开始 |
| **完成判据** | 怎么算做完了。不是"写完代码"，是"能验证" |

**三条通用约定**，不在每条任务里重复：

1. 每条任务都要带**测试**。领域逻辑（版本、diff、状态机、CPM、进度）必须有单元测试，API 必须有 controller 测试
2. 每条任务完成后跑 `mix format` 与 `mix check`（见 [CLAUDE.md](../CLAUDE.md)）
3. **设计文档是真相源**。实现时发现设计有问题，先改文档再改代码；重大偏离按约定记进 `changes/`

---

## 里程碑

任务按阶段编号，但推进顺序按里程碑走。每个里程碑结束时系统都应当是**能跑起来、能演示一段完整流程**的。

| 里程碑 | 含义 | 覆盖阶段 |
|---|---|---|
| **M1 文档地基** | 能通过 API 建项目、建文档、提交 block ops、看版本与 diff。没有 AI，用 curl 驱动 | P0 P1 P2 |
| **M2 人机闭环** | 接上 pi，能在会话里让 AI 写文档；能提批注、走评审、定稿纯净化 | P3 P5 |
| **M3 任务闭环** | 定稿文档能分解成任务，看板 / WBS / 甘特图可用，进度能算 | P4 |
| **M4 完整交付** | 通知外推、Web 前端、CLI 与 skill 都在，端到端跑通 [00 §4](../design/00-overview.md) 的核心闭环 | P6 P7 P8 P9 P10 P11 |

**P8（API 汇总）与 P9（前端）在时间上是穿插的**——每做完一个领域，就把它的 REST 端点与页面补上，不要攒到最后。清单里把它们单列，是为了不遗漏，不是要求最后集中做。

---

## P0 工程脚手架

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T0.1** | Phoenix 工程初始化：API-only（`--no-html --no-assets`）、Ecto + Postgres、Oban、`mix check` alias（format + credo + dialyzer + test）、[09 §7](../design/09-architecture.md) 的环境变量清单读取与启动校验。目录骨架按 [09 §2](../design/09-architecture.md) 的 context 划分建好空目录 | — | `mix check` 通过；缺关键环境变量时启动报出清晰错误而不是崩在半路 |
| **T0.2** | **时间有序主键基础设施**：UUIDv7 生成（先核实 Postgres 版本是否有 `uuidv7()`，拿不到就应用层生成）、Ecto `:binary_id` 配置、迁移模板。**硬约束：任何地方都不得拿 id 当排序依据**（见 [Q17](../design/10-open-questions.md)） | T0.1 | 单测覆盖：同毫秒生成的 id 单调性不被依赖；生成 10 万个 id 无碰撞 |
| **T0.3** | **fractional index 模块**：字符串序键的生成（首插、尾插、两者之间）、比较、重排检测。这是 block 顺序、文档树顺序、任务 `position` 三处共用的基础件 | T0.1 | 属性测试：任意插入序列后，序键排序结果与逻辑顺序一致；连续 1000 次中间插入不产生超长键 |
| **T0.4** | **统一 API 约定**：错误 envelope（`error` / `message` / `details`）、[08 §3](../design/08-api-and-clients.md) 的错误码表、FallbackController、游标分页 helper | T0.1 | 每个错误码都有一条测试构造出它；分页 helper 有单测 |
| **T0.5** | **认证**：部署级共享 Token 的 Plug；agent scoped token 的**签发与校验骨架**（限定 project、操作范围、有效期）。注意 [08 §2](../design/08-api-and-clients.md)：scoped token 必须**逐端点校验 scope**，不能靠"能调到就有权限" | T0.4 | 无 token / 错 token / 过期 scoped token / 越权 scope 四种情况各有测试 |
| **T0.6** | **加密存储**：`repo_credentials.secret`、`webhook_endpoints.secret`、`project_repos.incoming_webhook_secret` 的对称加密（`PMO_ENCRYPTION_KEY`）。**注意不再有 LLM 凭据**（[D16](../design/decisions.md)） | T0.1 | 加解密往返测试；密文不出现在日志与 `inspect` 输出里 |

---

## P1 领域基础

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T1.1** | **`actors`**：schema + 迁移 + context。人与 AI 同表，AI 行携带 `provider` / `model` / `thinking_level` / `system_prompt` / `injection_profile`。**不变量**：`:human` 行的 AI 配置字段全 nil；表里**不出现任何认证字段**（[D18](../design/decisions.md)、[02 §2](../design/02-domain-model.md)） | T0.2 | changeset 拒绝带 AI 配置的 `:human` 行；种子数据能建出"我" + 两个 AI persona |
| **T1.2** | **`projects`**：CRUD、`slug` 唯一、`default_agent_actor_id`。**注意 `agent_model` / `agent_thinking_level` 已移除**，不要顺手加回来 | T1.1 | slug 冲突返回 422；项目详情包含仓库同步状态占位 |
| **T1.3** | **`documents` 文档树**：`parent_id` 自引用、`position`（用 T0.3）、`status` 三态、`tags`、归档与取消归档。**API 层面不提供删除**（[D23](../design/decisions.md)） | T1.2 T0.3 | 删除端点根本不存在（路由表可验证）；归档后默认不出现在树里但直链可访问；子文档不级联归档 |
| **T1.4** | **仓库配置**：`repo_credentials`（四种 kind、`known_hosts` 必填校验）+ `project_repos`（多仓库、`incoming_webhook_secret`、同步状态字段）。**只建模型与配置，不做同步逻辑**（那是 T6.1） | T1.2 T0.6 | `:deploy_key` 缺 `known_hosts` 被拒；密钥落库即加密 |
| **T1.5** | **`attachments` + 上传端点**：存储后端抽象（本地卷 / S3 兼容二选一，见 [Q12](../design/10-open-questions.md)）、checksum 去重、`content_type` 与大小校验。**`:image` block 的 `alt` 必填**——它是注入给 AI 时唯一能读的东西 | T1.2 | 上传返回 `attachment_id`；同内容重复上传命中去重；超限文件被拒 |

---

## P2 文档存储、版本与 diff（**地基，最关键**）

> [09 §2](../design/09-architecture.md) 说得很直白：`documents/block_ops.ex` 是全系统最关键的模块。这一阶段的每一条都要写足测试，后面所有东西都压在它上面。

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T2.1** | **存储 schema**：`document_versions`（线性链）、`blocks`（身份注册表，不存内容）、`block_revisions`（按版本存内容与 op）、`current_blocks`（物化快照）。含 DB 层约束：`number` 唯一递增、`(block_id, version_id)` 唯一 | T1.3 | 迁移可回滚；违反不变量的插入被数据库拒绝，不只靠应用层 |
| **T2.2** | **版本回放**：给定 `version_id`，回放出该版本的完整 block 集合（含内容与 position）。这是 diff 与历史视图的底座 | T2.1 | 构造 10 个版本的文档，回放任意中间版本结果正确；被删 block 在其存活版本里能回放出来 |
| **T2.3** | **block ops 应用引擎**：四种 op 的语义（`insert` / `update` / `delete` / `move`）、批内顺序应用、**后面的 op 可引用前面 op 新建的 block**（临时 id 映射）、position 分配、`delete` 填墓碑与 `last_position` 快照。校验：一批内同一 `block_id` 最多出现一次、`update` 不能改 `kind` | T2.1 T0.3 | 每条硬性约束（[03 §3](../design/03-doc-versioning.md)）各有一条拒绝测试；混合 op 的批次应用后 `current_blocks` 正确 |
| **T2.4** | **乐观锁与事务**：`base_version` 校验、整批拒绝、一个事务里完成"建版本 → 写 revisions → 更新快照 → 更新 `current_version_id` → 文档状态回退"。409 响应**直接带回 `base_version` → `current_version` 的 diff** | T2.3 T2.5 | 并发提交测试：两个进程同时基于 v4 提交，一个成功一个拿到带 diff 的 409；事务中途失败时快照与版本号不错位 |
| **T2.5** | **block 级 diff**：按 block id 全外连接，输出 `unchanged` / `modified` / `added` / `removed` / `moved`；`modified` 内部做行级 diff。**因为 id 稳定，不做任何相似度猜测** | T2.2 | 五种变化各有测试；"内容不变但位置变"判为 `moved` 而不是 `modified` |
| **T2.6** | **写入副作用**：同一事务内处理 [03 §6](../design/03-doc-versioning.md) 的全部连带——批注全部锚点被删 → `:obsolete`、部分被删 → 标记部分失效、任务来源 block 被改 → 打 `source_changed_at`、`:baselined` 回落 `:draft`、`:open` 轮次标记目标版本过期、落 `notification_events` | T2.4 T3.1 T4.1 T7.1 | 每一行副作用各有测试；事务回滚时副作用一并回滚 |
| **T2.7** | **块级读路径**：`current_blocks` 查询、历史版本查询、版本列表（游标分页）。**读当前文档不做回放** | T2.2 T0.4 | 读当前文档的查询计划里没有 `block_revisions` |

---

## P3 批注、评审与定稿

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T3.1** | **`annotations` + `annotation_anchors` + `annotation_replies`**：**一张表承载全部讨论**（[D8](../design/decisions.md)）。锚点 0 到 N 个，逐锚点存 `anchor_quote`。**注意 `review_comments` 表不存在**，不要按老设计建两张表 | T2.1 T1.1 | 零锚点、单锚点、多锚点三种批注都能建；锚点顺序由 `position` 稳定 |
| **T3.2** | **批注状态机**：`open → addressed → resolved`，人驳回回 `open`。**AI 只能推到 `:addressed`，不能自标 `:resolved`**——这条靠 `actor_kind` 校验，不回表 join | T3.1 T0.5 | AI actor 调 resolve 被拒；驳回后 `addressed_note` 保留在历史里 |
| **T3.3** | **锚点失效规则**：部分锚点被删 → 仍有效 + 标记；全部被删 → `:obsolete`；零锚点 → 永不 `:obsolete`；`update` / `move` → 不受影响 | T3.1 T2.6 | 四种情况各有测试；`:obsolete` 后 `anchor_quote` 仍可展示原文 |
| **T3.4** | **`review_rounds` 与文档状态联动**：三态决策、`previous_round_id` 链、**一个文档同时最多一个 `:open` 轮次**、[04 §3](../design/04-review-flow.md) 的状态联动表 | T3.1 T1.3 | 重复发起轮次返回 `review_round_open`；三态决策后文档状态各自正确 |
| **T3.5** | **评审 diff 数据**：第一轮给全文，后续轮给 `previous_round.version → current_round.version` 的 block 级 diff；定稿后能看"相对上次 baseline 改了什么"。**评审目标版本过期时明确标出**（不静默换成最新版） | T3.4 T2.5 | 轮次目标是 v4 而文档已到 v5 时，响应里带过期标记与"针对 v5 重新发起"的可用动作 |
| **T3.6** | **定稿与纯净化**：[04 §4](../design/04-review-flow.md) 的八步定稿流程 + `/review_rounds/:id/sweep` 逐条提交批注去向（清除 / 保留 / 确认已解决 / 沉淀为经验 / **转为增补文档**）。**默认是清除**；转为增补文档要建新文档（`parent_id` 指向当前文档）并回填 `promoted_to_document_id` | T3.4 T3.7 T5.6 | 定稿后 baseline 前移且只能前移；`:document` 会话被归档；`swept_at` 落库；增补文档建出来且回指正确 |
| **T3.7** | **`knowledge_notes` + `document_links`**：经验条目可建可列可翻阅；`document_links` **只建表 + 写入检测到的引用，不建能力**（[D15](../design/decisions.md)）。**不做检索** | T1.2 | 经验条目能从批注沉淀出来并回指；引用图谱页面不存在（这是对的） |

---

## P4 任务、迭代与三视图

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T4.1** | **任务域 schema**：`iterations`（一个项目最多一个 `:active`）、`tasks`（**无 `assignee_id`**）、`task_dependencies`、`task_sources`。`position` 作用域是**迭代内全局**，不是列内（[D25](../design/decisions.md)） | T1.2 T0.3 | 第二个 `:active` 迭代被拒；schema 里确实没有 assignee 相关字段 |
| **T4.2** | **三点估算**：`estimate = (O + P + 4M) / 6` 推导（不由调用方直接写）、`O ≤ M ≤ P` 校验、`σ = (P − O) / 6` 随算不存、`estimate_confirmed` 确认端点。**没有 `estimate_kind`** | T4.1 | 违反 `O ≤ M ≤ P` 返回 `invalid_estimate`；直接写 `estimate` 的尝试被忽略 |
| **T4.3** | **依赖与成环检测**：写入时从 `depends_on_id` 出发 DFS，能到达 `task_id` 则拒绝，错误里带环路径 | T4.1 | 直接环、间接环、自环三种各有测试；返回 `dependency_cycle` 且 `details.cycle` 是可读的 id 路径 |
| **T4.4** | **两处推导态**：`:blocked`（`:todo` 且有未完成上游）与**容器状态**（有子任务时由子任务推导）。**两者都不落库**。连带规则：容器不可领取、不可拖拽、不上看板 | T4.3 | 上游完成后下游自动不再 blocked（无需任何写操作）；子任务全完成时父任务推导为 `:done` |
| **T4.5** | **claim 与状态转移**：`expected_status` 乐观锁、被阻塞任务拒绝领取（带未完成上游列表）、`started_at` / `completed_at` 打点。**验收退回时 `started_at` 不重置** | T4.4 T0.4 | 重复 claim 第二次拿 409；领取被阻塞任务返回 `task_blocked` + `blocking_tasks` |
| **T4.6** | **任务裂解**：`POST /tasks/:id/split`，复用 `pmo_create_tasks` 以该任务为 `parent_id` 建子任务，**继承 `task_sources`**。允许裂解 `:todo` / `:in_progress`，**拒绝 `:done` / `:cancelled`** | T4.1 T5.7 | 裂解 `:done` 返回 `task_not_splittable`；裂解后父任务从看板消失、估时自动失效（因为只算叶子） |
| **T4.7** | **迭代关闭与 fork**：未完成任务在新迭代 **fork 一份**，`forked_from_id` 回指，**老任务原地不动**。复制标题 / 正文 / 三点估时 / 依赖 / `task_sources` / 层级；不复制时间戳与状态（一律 `:todo`） | T4.1 | 关闭后老迭代的任务状态一个都没变；顺着 `forked_from_id` 能数出"拖了几轮" |
| **T4.8** | **看板数据**：某迭代内**叶子任务**扁平列表 + 阻塞推导 + 列内按 `position` 排序 + 加权进度。**容器与 `:cancelled` 不上板**。一次查出依赖边在内存算阻塞，不要 N+1 | T4.4 T4.11 | 100 个任务的看板查询次数为常数；容器不出现在返回里 |
| **T4.9** | **WBS 树数据**：**项目全部任务**，含未排期（`iteration_id` 为 nil）与容器，树形 + 子树加权进度 + 容器估时为子任务合计。**只读** | T4.4 T4.11 | 未排期任务单独分组出现；没有任何写端点指向 WBS |
| **T4.10** | **CPM 排程**：拓扑排序 → 就绪队列按 `position` → ES/EF 推导（**`:done` 用 `completed_at` 事实值，`:in_progress` 用 `max(now, started_at + estimate)`**）→ 关键路径 → 超期标记 → σ。并行度是**全局参数，初值 2，不是 1**（[D26](../design/decisions.md)）。同时输出**实际条**（`started_at → completed_at`）。**不做固化基线** | T4.3 T4.2 | 上游实际拖延后下游计划日期跟着后移；并行度为 2 时两条独立链并行排布；只读（无写端点） |
| **T4.11** | **加权进度**：`Σ(weight × 完成系数) / Σ weight`，**只算叶子**，`:cancelled` 从分母剔除，`:in_progress` 用 `0.9 × min(elapsed / estimate, 1.0)` | T4.1 | 超时任务进度封顶在 0.9；取消任务不拉低进度；项目 / 迭代 / 子树三个维度结果一致 |
| **T4.12** | **人工排序**：拖拽改 `position` 的端点，作用域迭代内全局。**依赖是硬约束，`position` 只打破就绪任务之间的平局** | T4.1 T0.3 | 调 `position` 不会让任务排到上游之前；换列后顺序不丢 |

---

## P5 pi Agent 集成

> 这一阶段有几个**已经核实过、不要重新发明**的结论：`MuonTrap.Daemon` 单向不能用；JSONL 只能按 `\n` 切分；注入粒度是**会话**不是轮次；恢复路径上的重注不能省。

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T5.1** | **JSONL 切分模块**：binary 模式缓冲，严格按 `"\n"` 分割，最后一段留缓冲。**明确不用 `{:packet, :line}` / `{:line, N}`**——超长行是必然的（整篇文档注入） | T0.1 | 属性测试：任意分片方式喂入同一段字节流，解析结果一致；含 U+2028 的内容不被误切；10MB 单行正确处理 |
| **T5.2** | **`Agent.Runner`**：`Port.open` + `MuonTrap.muontrap_path()` 包装（`--cgroup-path` 配、**`--cgroup-controller` 与限额一律不配**）、命令写 stdin、事件读 stdout、`pending` 请求响应关联、Port 退出处理。**env 用显式白名单，不继承父进程环境** | T5.1 | 启动 → `get_state` → 收到响应；杀掉 Runner 后 pi 及其 bash 子进程一并消失（**必须在 Linux 上验证，macOS 无 cgroup 会得到假结论**）；`env` 里看不到 `DATABASE_URL` 等 |
| **T5.3** | **`Agent.PoolManager`**：每项目 1 个常驻 + 按需溢出、空闲 TTL 回收。**MVP 不设溢出上限**，但 `queue_position` 的代码路径保留 | T5.2 | 常驻忙时自动起溢出；空闲超 TTL 被回收；常驻不因空闲被回收 |
| **T5.4** | **崩溃恢复**：`switch_session` 挂回 → **重新预注入** → 重发 `conversation_messages` 里最后一条 `:user` 消息。**第 2 步不能省**，重发的幂等性完全靠它 | T5.3 T5.5 | 杀掉 Runner 后自动恢复且不重复提交 block ops；半截 assistant 消息在历史里标为"已中断" |
| **T5.5** | **上下文预注入 `ContextBuilder`**：两种 scope 各自的注入配方（[06 §7](../design/06-agent-integration.md)）、block id 标记 `<!-- block:... -->`、**按会话注入 + 五个事件触发重注**、重注时带版本号声明作废旧注入、每次注入落一条 `:system_injection` 消息 | T5.6 T2.7 T3.1 | 普通一问一答**不**触发重注（这是最容易写错的地方）；五个触发点各有测试；图片默认只注入 `alt` |
| **T5.6** | **会话模型**：`conversations`（两种 scope + 唯一 `:active` 约束）、`conversation_messages`（含 `tool_calls` / `usage` / `pi_entry_id`）、`get_entries` 增量同步对齐 | T1.1 T1.3 | 同一文档起第二个 `:active` 会话被拒；断线重连后用 `pi_entry_id` 补齐不重复 |
| **T5.7** | **pi extension（TypeScript）**：五个工具 `pmo_list_docs` / `pmo_get_blocks` / `pmo_apply_block_ops` / `pmo_resolve_annotation` / `pmo_create_tasks`，**HTTP 与 Channel 两种传输、共用同一套服务端 handler**（[D14](../design/decisions.md)）。409 时自动重试一次，再冲突则把情况报告给 AI。**`pmo_search` 不实现** | T2.4 T3.2 T4.1 T0.5 | handler 不感知自己被谁调起（同一个函数两个入口的测试）；409 自动重试路径有测试 |
| **T5.8** | **用量采集**：assistant 消息的 `usage` 落 `conversation_messages.usage`；按会话 / 文档 / 项目 / actor 聚合的查询。**页面必须标明 `cost` 是估算，不可对账**；**只记录不管控** | T5.6 | 四个维度的聚合各有测试；代码里不存在任何预算 / 限额 / 拦截逻辑 |
| **T5.9** | **错误暴露**：Runner 收到 provider 错误时区分**认证类**与其它，落 `notification_events`（`agent.error` 带错误类别）并外推；会话页显示"provider 认证失败，请检查服务器上的 pi 凭据"而非笼统提示。这是 [D16](../design/decisions.md) 收窄凭据方案后的**硬要求** | T5.2 T7.1 | 模拟 401 时事件类别正确、文案指向服务器上的 pi 而不是 PMO |
| **T5.10** | **打断与后台长跑**：`abort` 命令；Channel 断开**不中止** Runner；用户回来时补齐错过的输出 | T5.2 T5.6 | 关掉页面后 agent 继续产出并落库；重新打开能看到完整输出 |

---

## P6 代码仓库同步

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T6.1** | **仓库同步作业**：Oban `repos` 队列，`git clone --bare` + 定期 `fetch` + **导出纯文件快照到 `/workspace/<repo_name>`**。**不是 checkout worktree**——`.git/config` 可能内嵌凭据，而 pi 有 `bash`。凭据生命周期：平时加密躺在 DB，fetch 时解密到内存 / 短命子进程，**用完即删，临时文件放 `/workspace` 之外** | T1.4 | `/workspace` 下确实没有 `.git`；fetch 结束后临时密钥文件不存在；同步失败写进 `sync_status` / `last_sync_error` |
| **T6.2** | **incoming webhook**：接收代码平台的 push 事件，用 `project_repos.incoming_webhook_secret` 校验签名后触发同步。**注意它与 `webhook_endpoints` 方向相反，不要复用** | T6.1 T0.6 | 错误签名被拒；正确签名触发一次同步作业 |

---

## P7 通知

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T7.1** | **事件落库**：`notification_events` 表 + [07 §4](../design/07-notifications.md) 的十类事件定义与载荷。**事件在业务事务内落库，投递作业在事务提交后入队**——顺序不能反 | T1.2 | 事务回滚时事件不落库；十类事件各有一条产生测试 |
| **T7.2** | **Webhook 投递**：`webhook_endpoints` 订阅粒度（项目 / 全局、事件类型过滤）、HMAC 签名（时间戳纳入签名防重放）、Oban 指数退避重试、`webhook_deliveries` 记录、连续失败自动停用。**不补发、不重放、不做未读游标** | T7.1 T0.6 | 签名可被接收方独立校验；重试次数与退避间隔符合设计；事件发生时没有订阅端点就是不推（且这不算 bug） |
| **T7.3** | **载荷模板**：`:raw` envelope + Slack / 飞书 / 企微三种模板。**`link` 深链是必需字段**——只说"有更新"而不给入口的通知没用 | T7.2 | 三种模板各生成一条真实可读的消息；`link` 带上版本 / diff 参数直达该看的位置 |

---

## P8 REST API 与 Channels

> 这一阶段是把 P1–P7 的能力**暴露出去**。按领域切成四条，每条做完就能配套做对应的前端页面。

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T8.1** | **文档域端点**：项目、文档树、文档详情、版本列表、diff、**`POST /documents/:id/block_ops`（唯一写入面）**、附件上传 | T2.* T1.5 | 内部端点与公开端点走同一个函数（不允许"内部跳过校验"的捷径） |
| **T8.2** | **评审域端点**：批注 CRUD（支持 `?review_round_id=` / `?status=` 多选过滤）、回复、resolve / reject、评审轮次、`decide`、`sweep` | T3.* | 状态过滤能筛出 `:swept` / `:resolved` / `:obsolete` 回看（[Q10](../design/10-open-questions.md)） |
| **T8.3** | **任务域端点**：迭代、任务 CRUD、`claim`、`transition`、`split`、`estimate`、`board`、`wbs`、`schedule`、`iterations/:id/close` | T4.* | `wbs` 与 `schedule` **只有 GET**，路由表可验证 |
| **T8.4** | **会话与设置端点**：会话、prompt、abort、消息历史、webhook 配置、事件流、`usage` 汇总 | T5.* T7.* | 事件流是**回看**不是收件箱（没有未读状态字段） |
| **T8.5** | **Phoenix Channels**：`project:<id>` 与 `conversation:<id>` 两个 topic 及其推送内容（[08 §4](../design/08-api-and-clients.md)）。**Channels 不是通知渠道**，断线即丢、不持久化 | T5.2 T8.1 | `text_delta` 能驱动打字机效果；断线重连不做补发（这是对的） |

---

## P9 Web 前端

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T9.1** | 前端脚手架：Vite + React + TS、REST 客户端、`phoenix.js` 封装、Token 配置、错误码到人话的映射 | T8.1 | 409 / 422 各类错误在页面上是可理解的提示，不是原始 JSON |
| **T9.2** | 项目与文档树：树形导航、归档切换、建文档（空文档等 AI 填） | T9.1 T8.1 | 归档文档默认不显示、可切换、可直链访问 |
| **T9.3** | 文档阅读与 diff 视图：block 渲染（七种 kind）、版本切换、任意两版本 diff（`modified` 块内行级高亮、`moved` 标记） | T9.1 T8.1 | 五种 diff 状态视觉上可区分；**页面上没有编辑器**（[D5](../design/decisions.md)） |
| **T9.4** | 批注侧栏：**跨段落选区**建 0/1/N 锚点批注、状态展示、回复、驳回。折叠策略：默认折叠 `:addressed` 与已关闭轮次的，`:obsolete` / `:swept` / `:resolved` 默认隐藏可展开 | T9.3 T8.2 | 零锚点批注展示在文档级；部分锚点失效时被删的段用 `anchor_quote` 展示原文 |
| **T9.5** | 评审面板：发起轮次、本轮 diff、三态决策、**目标版本过期的明确提示**与"针对新版本重新发起" | T9.4 T8.2 | 过期时不静默切换到最新版；本轮批注按 `review_round_id` 筛出 |
| **T9.6** | 纯净化清单：定稿时弹出所有 `:open` / `:addressed` 批注，逐条选去向（**默认清除**），支持勾选若干条「转为增补文档」 | T9.5 T8.2 | 默认项确实是清除；转增补文档后能跳到新建的文档 |
| **T9.7** | AI 会话：聊天界面、流式输出、工具调用可视化、打断、排队提示、**后台长跑**（关页面不中断）、注入内容可查看 | T9.1 T8.5 | 关闭页面再打开，错过的输出能补齐 |
| **T9.8** | 看板：扁平叶子卡片、拖拽改状态与改 `position`、拖拽约束（阻塞拒绝 / 完成警示 / 逆向允许）、卡片正面与详情、**「裂解」动作及其后果提示** | T9.1 T8.3 | 裂解 `:in_progress` 任务时明确提示"这张卡会消失，被子任务取代" |
| **T9.9** | WBS 树视图：折叠展开、容器合计估时、子树进度条、未排期分组。**只读** | T9.1 T8.3 | 页面上没有任何写操作入口 |
| **T9.10** | 甘特图：**计划条 + 实际条**、σ 误差范围、依赖连线、关键路径高亮、迭代边界线、超期标红、待确认标记。**只读、不可拖拽** | T9.1 T8.3 | σ 大的任务视觉上明显更"不确定"；页面上标明 CPM 日期不是承诺 |
| **T9.11** | 设置页：actors（AI persona 配置）、Webhook 端点、仓库配置与同步状态、用量汇总（**标注 `cost` 为估算**）。**没有 LLM 凭据配置界面**（[D16](../design/decisions.md)） | T9.1 T8.4 | 设置页里确实找不到任何填 API key 的地方 |

---

## P10 CLI 与 skill

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T10.1** | **Rust CLI 骨架**：`~/.config/pmo/config.toml` + 环境变量覆盖、REST 客户端、**人友好输出 + `--json` 切换** | T8.3 | 同一命令两种输出模式；配置优先级（环境变量 > 配置文件）有测试 |
| **T10.2** | **子命令**：`task list / show / claim / start / submit`、`doc list / show / diff`、`iteration status`、`notify test` | T10.1 | 每个子命令的 `--json` 输出是稳定的结构 |
| **T10.3** | **`SKILL.md`**：告诉开发者的 agent 什么时候查 PMO、命令怎么用、状态语义（**`submit` ≠ `done`**）、做之前先看来源文档 | T10.2 | 拿一个真实 agent 按 skill 跑一遍领任务到提交的流程 |
| **T10.4** | *（可选，非 MVP 必做）* `pmo mcp`：同一二进制的 stdio MCP server 模式。**不暴露 block ops** | T10.2 | 如果 skill + `--json` 用着够顺，**这条可以一直不做**——这是设计允许的 |

---

## P11 部署与收尾

| 编号 | 任务与范围 | 依赖 | 完成判据 |
|---|---|---|---|
| **T11.1** | **部署**：Dockerfile（Phoenix + pi 同容器）、三个持久卷、反向代理配置（静态资源 + API + WS 升级）、[09 §7](../design/09-architecture.md) 全部环境变量 | 全部 | 全新环境按文档一步步能起来 |
| **T11.2** | **实现期核实清单**：cgroup 委派能不能拿到（[Q19](../design/10-open-questions.md)，**必须在 Linux 上验**）、附件存储后端选型（[Q12](../design/10-open-questions.md)）、Postgres 的 `uuidv7()` 可用性、**`switch_session` + `set_model` 切换开销实测**（决定多 persona 能否共用 Runner，见 [Q8](../design/10-open-questions.md)/[D18](../design/decisions.md)） | T5.3 T11.1 | 每条给出实测结论并回写进对应设计文档 |
| **T11.3** | **端到端闭环验收**：按 [04 §6](../design/04-review-flow.md) 的时序图跑一遍完整流程——描述需求 → AI 写 v1 → 评审提批注 → `changes_requested` → AI 迭代 v2 → 确认批注 → 通过 + 纯净化 → 分解任务 → 领取执行 → 进度汇总，每一步都收到 Webhook | 全部 | 全流程无人工绕过；每个关键节点的通知都收到了 |

---

## 明确不做的事（实现期防蔓延清单）

这些在设计里已经排除。**实现时最容易"顺手"长出来的就是它们**，看到自己在写这些东西，先回去读对应的决策：

| 不要做 | 依据 |
|---|---|
| 文档编辑器（任何形式的人工编辑） | [D5](../design/decisions.md) |
| 文档删除端点 | [D23](../design/decisions.md) |
| block 的物理删除、墓碑复活 | [02 §4](../design/02-domain-model.md) |
| 分支、合并、cherry-pick、revert | [D4](../design/decisions.md) |
| 真 git 仓库双写 | [D3](../design/decisions.md) |
| `review_comments` 表 | [D8](../design/decisions.md) |
| 用户表、角色、权限矩阵、登录 | [D6](../design/decisions.md) |
| `actors` 上加任何认证字段 | [02 §2](../design/02-domain-model.md) |
| `agent_credentials` 表、`actors.credential_id`、任何 LLM 凭据配置界面 | [D16](../design/decisions.md) |
| `tasks.assignee_id` / `claimed_by` | [D6](../design/decisions.md) |
| `tasks.planned_start` / `planned_end` | [D9](../design/decisions.md) |
| `:paused` 任务状态 | [05 §2](../design/05-task-management.md) |
| `estimate_kind` 字段、中位数推算 | [D17](../design/decisions.md) |
| 存储 `:blocked` 或容器状态 | [05 §2](../design/05-task-management.md) |
| WBS / 甘特图的任何写入能力 | [D9](../design/decisions.md) |
| 站内收件箱、邮件、未读游标、通知补发与重放 | [D7](../design/decisions.md)、[07 §8](../design/07-notifications.md) |
| 全文检索、`pmo_search`、中文分词扩展 | [D15](../design/decisions.md)、[Q6](../design/10-open-questions.md) |
| 引用图谱页面 | [D15](../design/decisions.md) |
| token 预算、限额、超额拦截 | [D20](../design/decisions.md) |
| 单 agent 的 CPU / 内存限额、`--cgroup-controller` | [D12](../design/decisions.md) |
| 每 Runner 一容器、pi 换 OS 用户运行 | [06 §9](../design/06-agent-integration.md) |
| 代码审核相关的任何抽象预留 | [D11](../design/decisions.md) |
| 溢出 Runner 的数量上限（代码路径留着，值不设） | [Q8](../design/10-open-questions.md) |

---

## 三条容易写错的地方

从设计文档里挑出来的、**写错了不会立刻报错但后果严重**的三处：

1. **预注入的粒度是会话，不是轮次**（T5.5）。写成每轮注入，token 成本白翻几倍且上下文迅速被重复快照撑爆；写成只在创建时注入一次，AI 会基于已过期的文档视图动手。必须按 [06 §7](../design/06-agent-integration.md) 的五个事件触发
2. **崩溃恢复路径上的重注不能省**（T5.4）。重发最后一次 prompt 的幂等性**完全**靠这一步。省了它，AI 会基于崩溃前的旧视图把同一件事再做一遍
3. **`position` 的作用域是迭代内全局，不是看板列内**（T4.1 / T4.12）。写成列内，任务换列时顺序被重排，人工优先级信号直接丢失，甘特图与看板会出现"排在前面的却后做"的自相矛盾
