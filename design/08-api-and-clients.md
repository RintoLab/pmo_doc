# API 与客户端

## 1. 总体形态

- 服务端只提供 **JSON REST API + Phoenix Channels**，不做服务端渲染
- 所有客户端（Web 页面、Rust CLI、agent extension）都是这套 API 的消费者
- **文档的唯一写入面是 block ops 端点**，Web、CLI、agent 三方共用同一套校验逻辑

```mermaid
flowchart LR
    WEB[React 页面] -->|REST + WS| API
    CLI[Rust CLI pmo] -->|REST| API
    MCP[pmo mcp<br/>同一个二进制 · 可选] -.->|REST| API
    EXT[pi extension] -->|REST 内部端点| API
    API[Phoenix API]
```

---

## 2. 认证

### 部署级共享 Token

MVP 不做身份体系，认证退化为**单一部署级共享 Token**：

```
Authorization: Bearer <deployment_token>
```

- Web 与 CLI/MCP 共用同一个 Token
- Token 在部署时通过环境变量配置，不存数据库、不做轮转 UI
- 没有用户、没有角色、没有 scope 区分——**权限全平**

### agent 侧的 scoped token

例外是 pi extension 用的 token（见 [06](06-agent-integration.md)）：**会话级签发、短期有效、限定项目与操作范围**。

原因是 pi 没有权限弹窗，agent 想调什么就调什么。给它共享 Token 等于给它全系统写权限。每个内部端点必须独立校验 scope，不能假定"能调到这个端点就说明有权限"。

---

## 3. REST API

基址 `/api/v1`。

### 资源路由

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/projects` | 项目列表 |
| GET | `/projects/:slug` | 项目详情（含概览、仓库同步状态） |
| GET | `/projects/:slug/documents` | 文档树 |
| POST | `/projects/:slug/documents` | 建文档（空文档，等 AI 填内容） |
| GET | `/documents/:id` | 文档元信息 + 当前 block 列表 |
| GET | `/documents/:id/versions` | 版本列表 |
| GET | `/documents/:id/diff?from=3&to=6` | block 级 diff |
| **POST** | **`/documents/:id/block_ops`** | **唯一写入面** |
| GET/POST | `/documents/:id/annotations` | 批注（唯一的讨论载体）。GET 支持 `?review_round_id=` / `?status=` 过滤 |
| POST | `/annotations/:id/replies` | 批注回复 |
| POST | `/annotations/:id/resolve` | 人确认解决 |
| POST | `/annotations/:id/reject` | 人驳回（回到 open） |
| GET/POST | `/documents/:id/review_rounds` | 评审轮次 |
| POST | `/review_rounds/:id/decide` | 决策（三态） |
| POST | `/review_rounds/:id/sweep` | 纯净化：逐条提交批注去向，含「转为增补文档」（见 [04](04-review-flow.md) §5） |
| GET/POST | `/projects/:slug/iterations` | 迭代 |
| GET | `/iterations/:id/board` | 看板数据（含阻塞推导与进度） |
| GET | `/projects/:slug/wbs` | WBS 树：全部任务含未排期与容器。**只读**，见 [05 §8](05-task-management.md) |
| GET | `/iterations/:id/schedule` | 甘特数据：CPM 推导的 ES/EF、**实际条**、关键路径、超期标记、σ。**只读**，见 [05 §9](05-task-management.md) |
| GET/POST | `/projects/:slug/tasks` | 任务 |
| PATCH | `/tasks/:id` | 改任务 |
| POST | `/tasks/:id/claim` | 领取 |
| POST | `/tasks/:id/transition` | 状态转移（打 `started_at` / `completed_at`） |
| POST | `/tasks/:id/split` | **裂解**：让 AI 把该任务拆成子任务（见 [05 §1](05-task-management.md)） |
| PATCH | `/tasks/:id/estimate` | 确认或修正三点估时（O / M / P） |
| POST | `/iterations/:id/close` | 关闭迭代，可选把未完成任务 **fork** 到下一迭代（见 [05 §6](05-task-management.md)） |
| POST | `/projects/:slug/attachments` | 上传图片 / 附件，返回 `attachment_id` |
| GET/POST | `/projects/:slug/conversations` | AI 会话 |
| POST | `/conversations/:id/prompt` | 发消息给 AI |
| POST | `/conversations/:id/abort` | 打断 |
| GET | `/conversations/:id/messages` | 消息历史 |
| GET/POST | `/webhook_endpoints` | Webhook 配置 |
| GET | `/projects/:slug/events` | 事件流（不是收件箱） |
| GET | `/projects/:slug/usage` | token 用量汇总（按会话 / 文档 / actor），见 [D20](decisions.md) |

### block ops 端点

```
POST /api/v1/documents/:id/block_ops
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

成功返回 `201`，带新版本号与更新后的 block 列表。

**内部端点与公开端点共用同一套校验**——agent 走的路径和 Web 走的路径必须是同一个函数，不允许出现"内部接口跳过校验"的捷径。

### 错误格式

统一形态：

```json
{
  "error": "错误码",
  "message": "人可读的说明",
  "details": {}
}
```

关键错误码：

| HTTP | `error` | 场景 | `details` |
|---|---|---|---|
| 409 | `stale_document` | `base_version` 不匹配 | `base_version`、`current_version`、`diff` |
| 409 | `task_state_conflict` | claim/transition 的期望状态不符 | `current_status` |
| 409 | `dependency_cycle` | 任务依赖成环 | `cycle`（任务 id 路径） |
| 422 | `task_blocked` | 试图领取被阻塞的任务 | `blocking_tasks` |
| 422 | `review_round_open` | 已有进行中的评审轮次 | `open_round_id` |
| 422 | `invalid_block_op` | op 非法（如一批内重复 block_id、改 kind） | `op_index`、`reason` |
| 422 | `invalid_estimate` | 三点估时缺值或不满足 `O ≤ M ≤ P` | `field`、`reason` |
| 422 | `task_not_splittable` | 试图裂解 `:done` / `:cancelled` 的任务 | `current_status` |

`stale_document` 的 409 **直接带回 diff**，调用方不必再发读请求。详见 [03](03-doc-versioning.md)。

### 分页

游标分页（`cursor` + `limit`），响应带 `next_cursor`。用于消息历史、事件流、版本列表这类只增的集合。

---

## 4. 实时通道

**Phoenix Channels**（WebSocket），React 侧用 `phoenix.js`。

### topic 与消息

| topic | 推送内容 |
|---|---|
| `project:<id>` | `document_version_created`、`document_baselined`、`task_status_changed`、`board_updated`、`repo_synced` |
| `conversation:<id>` | `text_delta`（流式 token）、`tool_execution`（agent 调了什么工具）、`agent_settled`、`queue_position`（排队中，前面还有 N 个） |

`queue_position` 对应 [06](06-agent-integration.md) 的进程池调度——常驻 Runner 忙且溢出已达上限时，前端需要告诉人"在排队"，而不是让请求看起来卡住了。

### 与通知的界限

Channels **不是通知渠道**。它只服务于打开着的页面，断线即丢，不持久化。跨会话触达靠 Webhook（见 [07](07-notifications.md)）。

---

## 5. Rust CLI `pmo`

本质是一个 **REST 客户端**，双模式：一个二进制既给人用，也给开发者的 AI 工具用。

### 人用子命令

```bash
pmo task list [--iteration current] [--status todo]
pmo task show <id>
pmo task claim <id>
pmo task start <id>          # 等价于 claim
pmo task submit <id>         # → pending_review
pmo doc list
pmo doc show <slug>
pmo doc diff <slug> --from 3 --to 6
pmo iteration status         # 当前迭代进度汇总
pmo notify test <endpoint>   # 触发一次测试投递
```

设计原则：**输出对人友好，同时可 `--json` 切成机器可读**。开发者在终端里要能一眼看清任务列表，脚本里要能拿到结构化数据。

### `pmo mcp`（可选的第二种封装）

**开发者侧不一定需要 MCP。** 默认路径是 skill + CLI：一份 `SKILL.md` 告诉开发者的 agent「有个 `pmo` 命令，这么用」，agent 直接 `bash` 调它，CLI 走 REST。这条路零协议成本，任何能跑 shell 的 agent 都吃得下。

`pmo mcp` 是同一个二进制以 stdio MCP server 模式运行，把同一批能力换成 MCP 工具暴露：

```json
{
  "mcpServers": {
    "pmo": { "command": "pmo", "args": ["mcp"] }
  }
}
```

暴露的工具：查任务、看任务详情、领任务、改状态、读文档、看 diff。**不暴露 block ops**——文档写入是服务端 pi agent 的职责，开发者侧的 AI 不该直接改文档。

**什么时候值得做**：MCP 的收益是结构化的参数与返回（agent 不用解析文本输出），以及工具描述由 server 提供、不依赖开发者手动放 skill 文件。如果 skill + `--json` 用下来够顺，MCP 就可以一直不做。因此 MCP **不是 MVP 的必做项**——CLI 本身才是，MCP 只是它的一层皮。

### 配置

`~/.config/pmo/config.toml`：

```toml
base_url = "https://pmo.internal"
token = "..."
default_project = "pmo"
```

支持环境变量覆盖（`PMO_BASE_URL` / `PMO_TOKEN` / `PMO_PROJECT`），便于容器化与 CI。

---

## 6. skill

一份 `SKILL.md` 包装 CLI 用法，交给开发者放进自己的 agent 环境。内容要点：

- 什么时候该查 PMO（开始一天的工作、不确定下一步做什么、完成一个任务后）
- 常用命令与输出解读
- 状态转移的语义（`submit` 不等于 `done`，还要等验收）
- 何时该看任务的来源文档（做之前先看依据）

**skill 是开发者侧的默认交付物，也是最小可用形态。** 它描述的是 CLI 的用法，而 CLI 通过 REST API 和后台联动——这条链路里没有 MCP 什么事。`pmo mcp` 只是把同一批能力换个封装，做不做都不影响开发者侧跑通。

---

## 7. 两个 agent 面不要混

系统里有两处 AI 集成，机制完全不同：

| | 服务端 pi agent | 开发者侧 AI |
|---|---|---|
| **角色** | 文档的唯一写入者 | 任务执行的辅助 |
| **能力通道** | pi TypeScript **extension**（pi 内置不支持 MCP） | **skill + `pmo` CLI**（走 REST）；MCP 可选 |
| **能改文档吗** | 能，这是它的核心职责 | **不能** |
| **上下文来源** | 服务端预注入 | 开发者自己的工作区 |
| **鉴权** | 会话级 scoped token | 部署级共享 Token |
| **部署位置** | PMO 服务器的容器内 | 开发者自己的机器 |

**pi 内置不支持 MCP** 是核实过的事实（见 [01](01-references.md)）。不要试图给服务端 pi 配 MCP server，也不要给开发者侧写 pi extension——两条路各走各的。同样地，开发者侧那条路的骨架是 **CLI + REST**，MCP 与 skill 都只是它的门面，不要把 MCP 当成开发者侧的前提。
