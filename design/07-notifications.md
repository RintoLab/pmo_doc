# 通知与 Webhook

## 1. 为什么通知是一等公民

**AI 可以在后台持续生成文档，人不可能一直盯着页面。**

这是这个系统的基本工作方式，不是边缘场景：你在文档会话里描述完需求就可以走了，AI 花十几分钟读代码、写文档、处理批注，产出落库后你需要被告知。没有通知，闭环是断的——人得靠不断刷新页面来发现"AI 做完了没"。

所以通知不是"锦上添花的提醒功能"，而是异步工作流的必要环节。

---

## 2. 通知系统 vs 实时同步

必须先把这两件事分清，它们经常被混为一谈：

| | 通知系统 | 实时同步 |
|---|---|---|
| **载体** | Webhook 外推 | Phoenix Channels（WebSocket） |
| **目标** | 跨越会话边界，触达不在页面上的人 | 让**已经打开的页面**保持最新 |
| **典型内容** | "AI 完成了文档 v5，请评审" | agent 的流式 token、版本号变化、看板卡片移动 |
| **持久化** | 事件落 `notification_events`，投递记录落 `webhook_deliveries` | 不持久化，断线即丢 |
| **算不算通知渠道** | 是 | **不是** |

Channels 只服务于打开着的页面。页面关了，Channels 就没了——这时候唯一能触达人的是 Webhook。

---

## 3. 投递渠道：仅 Webhook 外推

**不做站内收件箱，不做邮件。**

理由：MVP 不分人（见 [decisions](decisions.md)）。**个人收件箱在没有"个人"的系统里没有意义**——所有人看到的未读列表都一样，那就不是收件箱，只是一个事件流页面。邮件同理，只能发到一个固定的邮件组地址，效果不如 Webhook 推到群里。

Webhook 推到团队已经在用的即时通讯工具（Slack / 飞书 / 企微），是不分人前提下最有效的触达方式。

---

## 4. 事件类型

| 事件 | 触发时机 | 载荷要点 |
|---|---|---|
| `document.version_created` | AI 提交 block ops 产生新版本 | 文档、版本号、`summary`、改动的 block 数 |
| `document.baselined` | 评审通过，文档定稿 | 文档、定稿版本号 |
| `annotation.addressed` | AI 声明已处理某条批注 | 批注、`addressed_note`、所在版本 |
| `review.round_opened` | 发起评审轮次 | 文档、目标版本、上一轮版本（用于 diff 链接） |
| `review.changes_requested` | 评审要求修改 | 文档、`decision_note` |
| `review.dismissed` | 评审轮次被关闭 | 文档、`decision_note` |
| `tasks.created` | AI 完成任务分解 | 源文档、任务数、顶层任务标题列表 |
| `task.status_changed` | 任务状态转移 | 任务、旧状态、新状态 |
| `iteration.started` / `iteration.closed` | 迭代进入 / 结束 | 迭代、进度快照、未完成任务数 |
| `agent.error` | agent 出错，**含 provider 认证失败** | 会话、错误摘要、错误类别 |

`agent.error` 是运维向的——后台长跑失败如果没人知道，任务就会静悄悄地卡住。

**注意它要能区分认证类错误。** [D16](decisions.md) 定了凭据完全由目标机器上的 pi 自管、PMO 不探测，所以凭据失效**只能靠调用失败来暴露**。载荷里的错误类别要能让人一眼看出"这是凭据问题，去服务器上检查 pi 的登录状态"，而不是笼统的"AI 挂了"。

原先还有一个 `agent.credential_expiring`（探测到凭据即将过期）事件，**已删除**——它依赖对 `auth.json` 的探测，而那一整块已随 D16 移出 MVP。

**这里有一个必须知道的后果**：不配 Webhook 时凭据失效不会被推送。但页面上的会话仍会显示明确的失败原因（D16 的硬要求），所以排查路径不依赖通知。

---

## 5. 模型

见 [02](02-domain-model.md) 的字段清单。这里说结构关系：

```
notification_events (事件本身，1 条)
        ↓ 1:N
webhook_deliveries (针对每个订阅端点各一条投递记录)
        ↓ N:1
webhook_endpoints (订阅配置)
```

### 关键设计：事件无条件落库，但投递不补发

**事件无论有没有 Webhook 订阅都写入 `notification_events`；而投递只看事件发生那一刻的订阅情况。**

两件事分开：**记录是无条件的，投递是即时且一次性的**。落库是为了历史回看与日后加站内通知，不是为了给"忘了配 Webhook"兜底——那个场景我们明确不管，见 §8。

### 订阅粒度

| `webhook_endpoints` 字段 | 语义 |
|---|---|
| `project_id` 为 nil | 全局订阅，接收所有项目的事件 |
| `project_id` 有值 | 只接收该项目的事件 |
| `subscribed_events` 为空数组 | 订阅全部事件类型 |
| `subscribed_events` 有值 | 只接收列出的类型 |

---

## 6. 投递机制

```mermaid
sequenceDiagram
    participant S as 业务事务
    participant DB as notification_events
    participant O as Oban
    participant E as 接收方

    S->>DB: 事务内落事件
    S->>O: 事务提交后入队投递作业
    O->>DB: 查匹配的 enabled endpoints
    loop 每个 endpoint
        O->>DB: 建 webhook_deliveries (pending)
        O->>E: POST（带 HMAC 签名）
        alt 2xx
            O->>DB: delivered
        else 失败
            O->>DB: failed, attempts += 1
            O->>O: 指数退避重试
        end
    end
```

要点：

- **事件在业务事务内落库，投递作业在事务提交后入队**。顺序不能反——不能出现"投递说文档定稿了，但事务回滚了"
- Oban 异步投递，**指数退避重试**（如 10s / 30s / 2min / 10min / 1h，上限若干次）
- 每次尝试记录 `attempts`、`last_response_code`、`last_error`，页面上可查
- 单个 endpoint 连续失败达阈值后可自动 `enabled = false` 并触发一条运维事件

### HMAC 签名

请求头带签名，接收方可校验来源：

```
X-PMO-Event: document.version_created
X-PMO-Delivery: 01HXXX...
X-PMO-Timestamp: 1753689600
X-PMO-Signature: sha256=<hex(hmac_sha256(secret, timestamp <> "." <> body))>
```

时间戳纳入签名以防重放。

---

## 7. 载荷格式

### 统一 envelope（`template == :raw`）

```json
{
  "event": "document.version_created",
  "occurred_at": "2026-07-28T10:30:00Z",
  "project": {
    "id": "01HXXX...",
    "slug": "pmo",
    "name": "PMO 系统"
  },
  "link": "https://pmo.internal/projects/pmo/documents/architecture?version=5",
  "payload": {
    "document": {"id": "01HYYY...", "title": "架构设计", "status": "draft"},
    "version": {"number": 5, "summary": "补充数据模型章节，处理 3 条批注"},
    "changed_block_count": 7
  }
}
```

`link` 是可点击的深链，直接跳到该看的位置（带版本参数、带 diff 视图）。**这个字段是通知有用与没用的分界**——只告诉人"有更新"而不给入口，人还得自己找。

### 模板化文本

`template` 为 `:slack` / `:feishu` / `:wecom` 时，额外生成该平台的消息格式（Slack 的 blocks、飞书的 interactive card 等），让消息在群里可读，而不是一坨 JSON。

模板内容以事件类型为单位维护，包含：一句话标题、要点几行、跳转按钮。

---

## 8. 投递策略：即时、一次性、不补发

**通知只在事件发生的那一刻投递。** 那一刻有哪些 `enabled` 的端点，就推给谁；一个都没有，就不推，事情到此为止。

| 明确不做 | 说明 |
|---|---|
| **补发** | 事后再配 Webhook，不会把之前的事件补推一遍 |
| **重放** | 没有"把某段时间的事件重新投递"的入口 |
| **未配置警示** | 不检测、不提醒。没配就是没配 |
| **未读游标** | 不记录事件流被看到哪儿了 |

**理由**：配不配通知是使用者自己的选择。他不配，就是不想要即时提醒——系统没有立场替他决定他应该被提醒，也没必要为一个自己选的结果做补救。

**这不是"已知缺口"，是明确的策略。** 早前版本把它写成缺口并要求页面警示，那是过度设计，已移除（对应的 [Q2](10-open-questions.md) 也已关闭）。

### 事件仍然无条件落库

**投递不补发，但事件本身照落。** `notification_events` 无论有没有订阅都写，理由和通知无关：

| 用途 | 说明 |
|---|---|
| **历史记录** | 页面上的事件流视图——按时间列出本项目发生过什么。这是**回看**，不是收件箱 |
| **团队化的增量路径** | 加站内个人通知时只需补投递侧的个人维度，事件模型不用动（见 [D7](decisions.md)） |

落库成本极低，而这两个用途都与"要不要即时提醒"无关。**所以"不补发"约束的是投递，不是记录。**
