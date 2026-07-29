# 架构、部署与预留

## 1. 部署拓扑

单组织内部部署，多项目。不做多租户隔离。

```mermaid
flowchart TB
    subgraph 反向代理
        NGINX[Nginx / Caddy<br/>静态资源 + API 转发 + WS 升级]
    end

    subgraph 应用
        PHX[Phoenix<br/>API + Channels + Oban]
    end

    subgraph 数据
        PG[(Postgres)]
    end

    subgraph Agent 容器
        PI1[pi Runner: project_a resident]
        PI2[pi Runner: project_a overflow]
        PI3[pi Runner: project_b resident]
    end

    subgraph 持久卷
        SESS[/var/pmo/sessions/<br/>pi 会话 JSONL]
        REPOS[/var/pmo/repos/<br/>bare 仓库 + 只读 worktree]
        AUTH[~/.pi/agent/auth.json<br/>pi 凭据]
    end

    NGINX --> PHX
    PHX --> PG
    PHX -.MuonTrap + Port.-> PI1
    PHX -.-> PI2
    PHX -.-> PI3
    PI1 --> SESS
    PI1 -->|只读| REPOS
    PI1 --> AUTH
    PI1 -.HTTP 内部 API.-> PHX
```

### 前端

React SPA 构建产物是静态文件，由反向代理直接服务。Phoenix 不做 SSR、不管前端资源。

### Agent 容器

pi Runner 与 Phoenix 跑在同一个容器里——**容器是部署单元，不是 agent 的隔离边界**。Phoenix 通过 MuonTrap 包裹的 Port 管理它们的生命周期，靠 cgroup 分组把 pi 及其子进程整棵树一起回收（见 [D12](decisions.md)）。**不设单 agent 的 CPU / 内存限额**，所以一个跑飞的 agent 会与 Phoenix 抢资源——这是明确接受的取舍。

三个持久卷：

| 卷 | 内容 | 权限 |
|---|---|---|
| `/var/pmo/sessions/<project_id>/` | pi 会话 JSONL，按项目隔离 | agent 可写 |
| `/var/pmo/repos/` | bare 仓库 + checkout 出的 worktree | agent **只读** |
| `~/.pi/agent/auth.json` | pi 凭据，**完全由运维维护，PMO 不读不写不探测**（见 [D16](decisions.md)） | agent 可读写（pi 自带文件锁） |

---

## 2. 目录结构

### 服务端（Phoenix contexts）

```
lib/
  pmo/
    application.ex
    projects/            # 项目、代码仓库配置与同步
      project.ex
      project_repo.ex
      repo_syncer.ex
    documents/           # 文档树、block、版本、block ops
      document.ex
      block.ex
      document_version.ex
      block_revision.ex
      block_ops.ex       # 唯一写入面的实现，事务与副作用都在这
      differ.ex          # block 级 diff
    reviews/             # 批注、评审轮次、定稿与纯净化
      annotation.ex      # 唯一的讨论载体（含锚点、纯净化）
      review_round.ex
      knowledge_note.ex
    tasks/               # 任务、依赖、迭代、进度
      task.ex
      task_dependency.ex
      iteration.ex
      board.ex           # 看板数据组装 + 阻塞推导（扁平，只含叶子）
      wbs.ex             # WBS 树组装（全部任务含未排期，只读）
      schedule.ex        # CPM 排程推导 + 计划/实际对照（甘特图数据，只读）
      estimate.ex        # 三点估算：PERT 期望值与 σ
      progress.ex        # 加权进度计算
    agent/               # pi 集成
      supervisor.ex
      registry.ex
      runner.ex          # Port + JSONL 缓冲切分
      pool_manager.ex    # 常驻 + 溢出调度
      jsonl.ex           # 严格按 \n 切分
      context_builder.ex # 上下文预注入组装
    notifications/       # 事件与 Webhook
      event.ex
      webhook_endpoint.ex
      delivery.ex
  pmo_web/
    controllers/api/v1/
    channels/
```

`documents/block_ops.ex` 是全系统最关键的一个模块——所有文档写入都从这里过，乐观锁校验、版本创建、快照更新、批注与任务的副作用处理，全在一个事务里。

### 前端与 CLI

```
web/                 # Vite + React + TS
  src/
    api/             # REST 客户端
    channels/        # phoenix.js 封装
    features/
      documents/     # 文档视图、diff 视图、批注侧栏
      reviews/       # 评审面板
      board/         # 看板（唯一操作视图，扁平卡片）
      wbs/           # WBS 树视图（只读，看结构）
      schedule/      # 甘特图（只读，计划 vs 实际）
      conversations/ # AI 聊天与流式输出
      settings/      # Webhook、凭据、模型配置

cli/                 # Rust
  src/
    api/             # REST 客户端
    commands/        # 人用子命令
    mcp/             # stdio MCP server（可选封装，非 MVP 必做）
```

---

## 3. Oban 队列职责

| 队列 | 作业 | 频率 |
|---|---|---|
| `repos` | git bare clone / fetch，checkout 只读 worktree | 定时 + git webhook 触发 |
| `agents` | 溢出 Runner 空闲回收扫描；孤儿会话清理 | 定时（分钟级） |
| `documents` | 批注失效扫描（兜底检查 `:obsolete` 状态是否与 block 删除一致） | 定时（低频） |
| `webhooks` | 事件投递 + 指数退避重试 | 事件驱动 |

`documents` 队列的批注失效扫描是兜底——正常情况下 block ops 事务内就会处理，定时扫描只是防止历史数据不一致。

---

## 4. 访问控制现状

### 现状很薄

MVP 只有**单一部署级共享 Token**（见 [08](08-api-and-clients.md)）。没有用户、没有角色、没有权限矩阵、没有审计到人。

例外只有一处：agent 用的会话级 scoped token，因为 pi 没有权限弹窗，必须限制它的写入范围。

### 因此哪些表少了字段

这些字段**在 MVP 里是有意缺失的**——实现时不要因为"常规系统都有"就顺手加上，那会变成一堆永远存 nil 的死字段。但它们也**不是被永久排除**，团队化时按下一节的路线补（见 [decisions D6](decisions.md) 的"MVP 不实现 vs 设计不允许"两分法）。

**注意（2026-07-29 更新）**：署名这一项**已经有了**——`actors` 表（[02](02-domain-model.md) §2）让人和 AI 共用一个参与者概念，`actor_id` 已经铺在版本、批注、评审、会话上。它是为了给多个 AI persona 挂配置而引入的（见 [D18](decisions.md)），署名是顺带的收益。所以下表里"谁写的"那几行已经不缺了，剩下的仍然缺。

| 表 | MVP 缺失的字段 | 团队化时补成 |
|---|---|---|
| `document_versions` | ~~无 `author_id`~~ **已有 `actor_id`** | 无需补。加登录后 `actors` 里多几行 `:human` 即可 |
| `annotations` / `annotation_replies` | ~~无 `author_id`~~ **已有 `actor_id`** | 同上 |
| `review_rounds` | 有 `decided_by_actor_id`，**无 `initiator_id`** | 加发起人；多人签收时签收人变成一张关联表 |
| ~~`review_comments`~~ | 表已删除，并入 `annotations`（[D8](decisions.md)） | —— |
| `tasks` | 无 `assignee_id`、无 `claimed_by` | 加 `assignee_id` 指向 `actors`，支持指派与自领并存 |
| `actors` | **无任何认证字段**（密码、token、角色） | 新建 `credentials` / `sessions` 关联过来，**不改 `actors`** |
| 全部表 | 无 `created_by` / `updated_by` | 按需加，不必全表铺开 |

---

## 5. 规模化路线：单人 → 小团队 → 大团队

**MVP 单人使用是起点，不是设计约束。** 这个工具的预期路径是逐步扩展到小团队再到大团队，所以设计上要区分两件事（见 [decisions D6](decisions.md)）：

- **MVP 不实现** —— 范围问题，现在不建表不写代码
- **设计不允许** —— 结构问题，日后要重写。**这是必须避免的**

下面按维度列出每个阶段该补什么。**每一列都是可加性的（additive）**——没有一处需要推翻既有语义。

| 维度 | 单人（MVP） | 小团队 | 大团队 |
|---|---|---|---|
| **身份** | 有 `actors`（署名与 AI 配置），**无认证** | 给 `actors` 补认证：新建 `credentials` / `sessions` 表 + 个人 Token，Web 加登录 | 接 SSO / OIDC |
| **权限** | 全平 | 仍全平，靠信任 | `project_members` + role，给定稿签收/发起评审/改配置加校验 |
| **通知** | 只有 Webhook 推群 | 加带 `user_id` 的站内通知表 + 未读状态，与 Webhook 并存 | 加订阅偏好（我只关心哪些事件） |
| **文档并发** | 乐观锁在**文档级**，冲突即拒绝 | **下放到 block 级**：改动 block 集合无交集则自动 rebase（见 [decisions D4](decisions.md)） | 同左 + 可能需要"谁正在改这篇"的软提示 |
| **任务分派** | 只有 claim（状态转移） | claim 带署名 → 加 `assignee_id`，支持指派 | 加负载视图、按人的进度维度 |
| **审批** | 点通过即定稿 | 加"需要 N 人签收"的策略配置 | 按文档类型/重要程度配置审批策略 |
| **任务视图** | 看板（扁平，唯一操作视图）+ 只读 WBS 树 + 只读甘特图。排程并行度是**一个全局参数**（单人多 agent 下容量本就是全局的） | 看板 + 按人筛选；容量按人分布，全局参数开始失真，需要 `assignee_id` 做资源约束排程 | 可能需要更多聚合视图 |
| **AI 会话** | 一篇文档一个默认会话 | 同左，但会话消息带署名（**共享会话是特性不是缺陷**——讨论过程对团队透明） | 可能需要私有会话（先自己和 AI 捋清楚再拿出来讨论） |
| **知识库** | 不做检索 | 项目内全文检索 + 引用图谱 | 跨项目检索、组织级知识沉淀 |

### 触发条件与常态化约束

**触发条件是"出现第二个使用者"，不是某个时间点。** 在那之前不预建表、不预留字段——过早抽象的成本立刻发生，收益要等到不确定的将来。

**但有一条是常态化的、现在就要做的**：每次做设计决策时检查一句——**这个选择会让团队化变成"重写"还是"增加"？** 如果是重写，就要么换方案，要么把出口写清楚。

目前审下来，唯一需要显式写出口的是**文档并发**（D4）。它是唯一一条乍看会锁死团队场景的决策，但 block ops + 稳定 block id 已经把并发粒度准备好了，放开时不需要引入分支与合并——详见 [decisions D4](decisions.md) 末尾。

### 已经为团队准备好的部分

有几处**现在就已经是团队可用的**，实现时不要以为它们是单人特化的：

| 已就绪 | 说明 |
|---|---|
| 事件模型 | 事件无条件落 `notification_events`，与有没有订阅无关。加个人通知只需补投递侧 |
| `actor_kind`（`:ai` / `:human`） | 这个维度在有身份之后**仍然有用**，不会被 `actor_id` 替代——"这是 AI 改的还是人改的"始终是有意义的区分，且流程规则依赖的是类别而非个体 |
| `actors` 表 | 已经是团队形态。加第二个人就是插一行 `:human`，署名链路全通 |
| block 级操作粒度 | 是文档并发放开的基础 |
| 评审轮次的三态决策 | 加多人签收只是加策略，轮次模型本身不变 |
| 项目 / 文档树两层结构 | 本来就是为"多项目多文档整合在一处"设计的，与人数无关 |

---

## 6. 知识库（后置能力，只写预留）

**MVP 不做检索引擎与引用图谱。** 这一节只写清楚预留了什么，以及日后接入点在哪。

### MVP 里已经有的

| 已有 | 说明 |
|---|---|
| `knowledge_notes` 表 | 评审轮次收尾时沉淀的经验条目，可创建、可列出、可翻阅 |
| `document_links` 表 | 文档正文里检测到引用时写入，**只建表不建能力** |
| `task_sources` | 任务到 block 的溯源，实际上已经是一种关系数据 |

### 后置的是什么

| 后置能力 | 需要什么 |
|---|---|
| 检索 | **方向已改**：不走 Postgres 全文检索与中文分词，改为向量化或"文档摘要 + skill 让 AI 查找"（见 [Q6](10-open-questions.md)） |
| 引用关系图谱 | 基于 `document_links` 的图可视化、反向链接导航 |
| 跨项目检索与组织级知识沉淀 | 更远，MVP 甚至不考虑 |

### 原来的中文分词选型已作废

早前这里列过 `zhparser` / `pg_bigm` / `pg_trgm` 三选一，核心矛盾是中文分词效果与部署环境能否装扩展。**2026-07-29 整条路放下了**——不再是"等知识库启动时在这三个里选"。

新方向有两个，都不走分词：向量化检索，或者**给 AI 摘要 + skill 让它自己去找**。后者和这个系统的整体思路一致——不自己造检索引擎，而是给 AI 工具（就像开发者侧用 skill + CLI 而不是非要上 MCP）。

### 不要提前引用

**其他文档不得把知识库检索当成既有能力来引用。** 具体地：

- AI 的 `pmo_search` 工具（见 [06](06-agent-integration.md) 的工具面）在 MVP 阶段**不实现**，或只做基于 `LIKE` 的简易匹配
- 上下文预注入**不依赖检索**——注入内容是由文档树关系明确决定的，不是搜出来的

---

## 7. 环境配置清单

实现时需要的配置项，集中列在这里：

| 配置 | 用途 |
|---|---|
| `DATABASE_URL` | Postgres |
| `PMO_DEPLOYMENT_TOKEN` | 部署级共享 Token |
| `PMO_SECRET_KEY_BASE` | Phoenix |
| `PMO_INTERNAL_API_URL` | 注入给 agent extension，让它回调 |
| `PMO_ENCRYPTION_KEY` | 加密 `repo_credentials.secret` 与 `webhook_endpoints.secret`（**不再有 LLM 凭据**，见 [D16](decisions.md)） |
| `PI_BIN` | pi 可执行文件路径 |
| `PI_SESSION_ROOT` | 会话根目录（`/var/pmo/sessions`） |
| `PMO_REPO_ROOT` | 仓库根目录（`/var/pmo/repos`） |
| `PMO_AGENT_IDLE_TTL` | 溢出 Runner 空闲回收时间。给个宽松默认（如 30 分钟）即可。**MVP 不设数量上限**，见 [Q8](10-open-questions.md) |
| `PMO_AGENT_CGROUP_PATH` | cgroup 路径前缀，**只用于分组回收，不设资源限额**（见 [D12](decisions.md)） |
| `PMO_DEFAULT_PROVIDER` / `_MODEL` / `_THINKING_LEVEL` | 全局兜底值。**不是推荐值**——模型选择由 actor 配置决定（见 [D18](decisions.md)、[Q5](10-open-questions.md)） |
| `PMO_ATTACHMENT_STORAGE` | 附件存储后端（本地卷 / S3 兼容），见 [Q12](10-open-questions.md) |
| `PMO_PUBLIC_BASE_URL` | 生成 Webhook 载荷里的 `link` 深链 |
