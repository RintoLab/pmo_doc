# PMO —— 以文档为中心的项目管理系统

一个 CS 架构的 PMO（Project Management Office）系统：项目全生命周期的文档在其中管理；人与 AI 通过对话产出文档，通过批注迭代与定稿审批达成共识；文档定稿后分解为任务，开发者自领执行，系统汇总进度。

**本仓库是文档讨论仓库，不写代码。** 所有产出都是设计文档、讨论记录与决策结论。

## 要解决的问题

和本地 AI agent 聊设计时，**多个文档、多个项目的内容无法被整合在同一处**：上下文困在会话里、文档散落各处、跨项目无从谈起、改动没有版本与过程。PMO 把这件事从"聊天"变成有结构、可持久化、可回溯的协作。

**MVP 阶段的使用者是一个人**，用来替换上述工作方式。但单人只是起点——预期路径是**单人 → 小团队 → 大团队**，设计上始终区分「MVP 不实现」与「设计不允许」，后者必须避免。详见 [design/00-overview.md](design/00-overview.md) 第 1 节与 [design/09-architecture.md](design/09-architecture.md) §5 规模化路线。

## 四个立场

这套设计有四条与常见项目管理工具明显不同的立场，读文档前先记住它们，后面很多设计才讲得通：

1. **文档只能由 AI 修改，人只能批注与审批。** 不提供人工编辑器。
2. **AI 从不接触文档文件。** 文档只以 API 资源存在，AI 通过一组 block 操作改它。
3. **MVP 不实现身份体系。** 就一个使用者——没有用户表、没有角色、没有署名。是范围取舍，不是结构排除。
4. **版本单向演化。** 不做分支与合并，写入带 `base_version`，不匹配即拒绝。并发粒度日后可从文档级下放到 block 级。

## 文档索引

| 文档 | 内容 |
|---|---|
| [design/00-overview.md](design/00-overview.md) | 系统总览、核心闭环、组件图、非目标与降级清单 |
| [design/01-references.md](design/01-references.md) | 参考工具（Trello / plannotator）与借鉴边界 |
| [design/02-domain-model.md](design/02-domain-model.md) | 领域模型：实体、字段、状态枚举、不变量 |
| [design/03-doc-versioning.md](design/03-doc-versioning.md) | block 模型、版本链、block ops、乐观锁、diff |
| [design/04-review-flow.md](design/04-review-flow.md) | 两类讨论、批注迭代、定稿审批 |
| [design/05-task-management.md](design/05-task-management.md) | 任务模型、依赖、看板、加权进度 |
| [design/06-agent-integration.md](design/06-agent-integration.md) | Pi Agent 集成：RPC、进程管理、会话、工具、凭据 |
| [design/07-notifications.md](design/07-notifications.md) | Webhook 通知机制 |
| [design/08-api-and-clients.md](design/08-api-and-clients.md) | REST API、Channels、Rust CLI、MCP、skill |
| [design/09-architecture.md](design/09-architecture.md) | 部署拓扑、目录结构、访问控制演进、知识库预留 |
| [design/decisions.md](design/decisions.md) | 决策记录：决策 / 备选 / 理由 / 放弃了什么 |
| [design/10-open-questions.md](design/10-open-questions.md) | 待定问题 |

## 阅读顺序

- **想快速了解这是什么**：00 → 01 → decisions
- **要动手实现**：00 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09
- **要挑战设计**：decisions → 10-open-questions

`02` 和 `03` 是地基，其余文档都建立在它们之上；`03` 的 block ops 与乐观锁协议是全系统唯一的文档写入面，读其他文档前务必先读它。

## 变更记录

重大变更（推翻结论、方向调整、前提替换）单独记录在 `changes/`：

| 变更 | 内容 |
|---|---|
| [2026-07-29](changes/2026-07-29-mvp-单人使用前提.md) | MVP 前提从「集体决策」修正为「单人使用」；补上系统的原始动机 |

## 讨论约定

详见 [AGENTS.md](AGENTS.md)。要点：

- 讨论达成共识后要**落石成文档**，口头结论不算数
- **重大变更**（推翻结论、方向调整、关键决策更替）不直接覆盖，在 `changes/YYYY-MM-DD-简短描述.md` 单独记录变更内容、上下文、理由与时间
- 小改动（错别字、措辞、补细节）不需要独立记录
