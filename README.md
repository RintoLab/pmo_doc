# PMO —— 以文档为中心的项目管理系统

一个 CS 架构的 PMO（Project Management Office）系统：项目全生命周期的文档在其中管理；人与 AI 通过对话产出文档，通过批注迭代与定稿审批达成共识；文档定稿后分解为任务，开发者自领执行，系统汇总进度。

**本仓库是文档讨论仓库，不写代码。** 所有产出都是设计文档、讨论记录与决策结论。

## 要解决的问题

和本地 AI agent 聊设计时，**多个文档、多个项目的内容无法被整合在同一处**：上下文困在会话里、文档散落各处、跨项目无从谈起、改动没有版本与过程。PMO 把这件事从"聊天"变成有结构、可持久化、可回溯的协作。

**MVP 阶段的使用者是一个人**，用来替换上述工作方式。但单人只是起点——预期路径是**单人 → 小团队 → 大团队**，设计上始终区分「MVP 不实现」与「设计不允许」，后者必须避免。详见 [design/00-overview.md](design/00-overview.md) 第 1 节与 [design/09-architecture.md](design/09-architecture.md) §5 规模化路线。

## 六个立场

这套设计有几条与常见项目管理工具明显不同的立场，读文档前先记住它们，后面很多设计才讲得通：

1. **文档只能由 AI 修改，人只能批注与审批。** 不提供人工编辑器。
2. **AI 从不接触文档文件。** 文档只以 API 资源存在，AI 通过一组 block 操作改它。
3. **MVP 不实现认证与权限。** 就一个人类使用者——没有登录、没有角色、没有权限矩阵。但**参与者概念是有的**：`actors` 表里人和 AI 同列，一个项目可以有多个配置不同的 AI persona。
4. **版本单向演化。** 不做分支与合并，写入带 `base_version`，不匹配即拒绝。并发粒度日后可从文档级下放到 block 级。
5. **东西只会淡出，不会消失。** block 删除是墓碑、文档只能归档、批注被清理但保留、迭代滚动是 fork 而非搬迁——**没有任何操作会篡改历史**。
6. **只有一个操作视图。** 改任务只能在看板上（扁平的叶子任务卡片）；WBS 树看结构、甘特图看排期，两者**只读**。

## 文档索引

| 文档 | 内容 |
|---|---|
| [design/00-overview.md](design/00-overview.md) | 系统总览、核心闭环、组件图、非目标与降级清单 |
| [design/01-references.md](design/01-references.md) | 参考工具（Trello / plannotator）与借鉴边界 |
| [design/02-domain-model.md](design/02-domain-model.md) | 领域模型：实体、字段、状态枚举、不变量 |
| [design/03-doc-versioning.md](design/03-doc-versioning.md) | block 模型、版本链、block ops、乐观锁、diff |
| [design/04-review-flow.md](design/04-review-flow.md) | 批注、评审迭代、定稿审批、纯净化 |
| [design/05-task-management.md](design/05-task-management.md) | 任务模型、三点估时、依赖、看板 / WBS / 甘特图、加权进度 |
| [design/06-agent-integration.md](design/06-agent-integration.md) | Pi Agent 集成：RPC、进程管理、会话、工具、凭据、用量 |
| [design/07-notifications.md](design/07-notifications.md) | Webhook 通知机制 |
| [design/08-api-and-clients.md](design/08-api-and-clients.md) | REST API、Channels、Rust CLI、skill（MCP 可选） |
| [design/09-architecture.md](design/09-architecture.md) | 部署拓扑、目录结构、规模化路线、知识库预留 |
| [design/decisions.md](design/decisions.md) | 决策记录：决策 / 备选 / 理由 / 放弃了什么 |
| [design/10-open-questions.md](design/10-open-questions.md) | 待定问题（仍开放 4 条 + 已关闭 15 条连同理由） |
| [tasks/00-mvp-任务清单.md](tasks/00-mvp-任务清单.md) | **MVP 任务清单**：分阶段任务、依赖、完成判据、防蔓延清单 |

## 阅读顺序

- **想快速了解这是什么**：00 → 01 → decisions
- **要动手实现**：00 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 →（然后照 [tasks/00-mvp-任务清单.md](tasks/00-mvp-任务清单.md) 逐条推进）
- **要挑战设计**：decisions → 10-open-questions

`02` 和 `03` 是地基，其余文档都建立在它们之上；`03` 的 block ops 与乐观锁协议是全系统唯一的文档写入面，读其他文档前务必先读它。

## 变更记录

重大变更（推翻结论、方向调整、前提替换）单独记录在 `changes/`：

| 变更 | 内容 |
|---|---|
| [2026-07-29](changes/2026-07-29-mvp-单人使用前提.md) | MVP 前提从「集体决策」修正为「单人使用」；补上系统的原始动机 |
| [2026-07-29](changes/2026-07-29-开发者侧通道与-oauth-异地登录.md) | 任务「自由创建」表述纠正；开发者侧从 MCP 降级为 skill + CLI；OAuth 可异地登录后搬运凭据 |
| [2026-07-29](changes/2026-07-29-参与者模型与文档纯净化.md) | 引入 `actors`（人与 AI 共用参与者，多 agent persona）；仓库授权落实为 deploy key；block 删除明确为墓碑；新增「纯净化」定稿清算批注 |
| [2026-07-29](changes/2026-07-29-批注锚点支持多-block.md) | 批注锚点从单 block 放开为多 block（`annotation_anchors`）；明确存储切分粒度与锚点粒度分离；补 ULID 说明 |
| [2026-07-29](changes/2026-07-29-合并两类讨论.md) | **推翻 D8**：两类讨论合并成一张 `annotations`，锚点放开为 0..N，分类判断挪到定稿纯净化 |
| [2026-07-29](changes/2026-07-29-增加只读甘特图.md) | D9 增补：加一个只读甘特图（CPM 推导、零新字段），看板收窄为「唯一**操作**视图」 |
| [2026-07-29](changes/2026-07-29-凭据收窄-用量计量-muontrap理由重写.md) | D16 收窄为凭据完全自管（删 `agent_credentials`）；新增 D20 采集 token 用量；D12 保留 MuonTrap 但理由全部重写、cgroup 只做分组不设限额 |
| [2026-07-29](changes/2026-07-29-待定问题集中评审.md) | **待定问题 19 → 4**。估时改三点估算（PERT）；看板扁平化、子任务成独立卡片；新增任务裂解（D21）、迭代 fork 滚动（D22）、文档不可删除（D23）；纯净化增加「转为增补文档」；甘特图提前进 MVP；主键定为 UUIDv7。**附二**：容器状态推导、新增 WBS 视图、人工排序（D25）、甘特图画计划 vs 实际（D24）、并行度不等于 1（D26） |

## 讨论约定

详见 [AGENTS.md](AGENTS.md)。要点：

- 讨论达成共识后要**落石成文档**，口头结论不算数
- **重大变更**（推翻结论、方向调整、关键决策更替）不直接覆盖，在 `changes/YYYY-MM-DD-简短描述.md` 单独记录变更内容、上下文、理由与时间
- 小改动（错别字、措辞、补细节）不需要独立记录
