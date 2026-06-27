# Comet Design Handoff

- Change: im-customer-kb
- Phase: design
- Mode: compact
- Context hash: 5511a25c2e394b57349276009a5b36e3c7a47763c1d1b122a06bbc8c88d9ce4d

Generated-by: comet-handoff.sh

OpenSpec remains the canonical capability spec. This handoff is a deterministic, source-traceable context pack, not an agent-authored summary.

## openspec/changes/im-customer-kb/proposal.md

- Source: openspec/changes/im-customer-kb/proposal.md
- Lines: 1-41
- SHA256: 1e90fd2ddf3ba158d8edfb1769c7d4ca2f62ca4c62df39bf3fffa22ecb954580

```md
## Why

销售场景下，业务员需要针对每个 WhatsApp 客户分析购买意愿并辅助回复客户消息。当前 WeKnora 是企业级 RAG 知识库平台，具备成熟的文档解析、混合检索、ReAct Agent 与 IM 回复能力，但**不支持 WhatsApp**（IM 适配器仅含 wecom/feishu/slack/telegram/dingtalk/mattermost/wechat），且**没有"每个对话框 = 独立知识单元"的隔离维度**——所有客户聊天会混在一个 KB 里，无法做 per-customer 分析。

本 change 通过新增 WhatsApp 数据源 Connector（移植 openhuman 的 WhatsApp 拉取逻辑）+ per-customer Tag 隔离，把 WhatsApp 聊天记录接入 WeKnora 知识库，为后续客户购买意愿分析与辅助回复奠定数据底座。

## What Changes

- 新增 WhatsApp `Connector` 实现（`internal/datasource/connector/whatsapp/`），实现 `FetchAll` / `FetchIncremental` 增量拉取，复用 WeKnora 的 cron `Scheduler` 定时调度
- WhatsApp 拉取采用 A+C 双方案：CDP 抓取 WhatsApp Web（方案 A，历史回填）+ whatsapp-rust 多设备协议（方案 C，实时增量），两路数据统一写入本地 `whatsapp_data.db`，靠 `message_id` 去重合并
- 新增 per-customer 隔离机制：每个 WhatsApp `chat_id` 对应一个 Tag（`wa:{chat_id}`），该客户的所有消息 chunk 打上该 tag_id，检索时通过 `SearchParams.TagIDs` 做**检索前过滤**（pre-filter，已确认 WeKnora 各 retriever 驱动均支持）
- 复用 WeKnora 现有 `ChatBatch → markdown` 规范化思路（参考 openhuman `canonicalize/chat.rs`），将聊天消息批次转成 markdown 喂给 KB 入库流程
- 复用 WeKnora 现有 `HybridSearch` 混合检索，支持三种检索粒度：单客户（TagIDs 过滤）、跨客户（不传 TagIDs）、跨 KB（KnowledgeBaseIDs 多 KB fan-out）

### 非目标（本次明确不做）

- **不做**客户购买意愿分析（LLM 定时批量分析 + profile 存档）——后续 change
- **不做**辅助回复链路（ReAct Agent + WhatsApp IM Adapter 收发消息）——后续 change
- **不做**飞书等其他 IM 平台接入——本 change 仅 WhatsApp，但命名 `im-customer-kb` 预留扩展位
- **不做**本地资料（PDF/Office/Excel）录入——WeKnora docreader 已现成，不在本 change 范围
- **不做** WeKnora 核心 KB 模型/RBAC/tenant 改造——per-customer 隔离用 Tag 绕过，不动核心

## Capabilities

### New Capabilities

- `whatsapp-data-source`: WhatsApp 聊天数据源 Connector，负责从 WhatsApp（CDP + whatsapp-rust 双通道）拉取聊天记录，规范化为 markdown，按 chat_id 分组入库，支持增量同步与定时调度
- `customer-scoped-retrieval`: per-customer 知识隔离与检索，通过 Tag 机制实现单客户/跨客户/跨 KB 三种检索粒度

### Modified Capabilities

<!-- 无现有 spec 需修改。per-customer 隔离通过现有 Tag 机制实现，不改变 HybridSearch 的 spec 行为。 -->

## Impact

- **新增代码**：`internal/datasource/connector/whatsapp/`（Connector 实现 + whatsapp_data store + CDP 适配器 + whatsapp-rust 适配器 + canonicalise）
- **复用代码**：WeKnora `Connector` 接口、`Scheduler` cron 调度、`HybridSearch` 检索、KB 入库流程、docreader（本地资料，后续）
- **移植代码**：openhuman 的 `whatsapp_data` store、`whatsapp_scanner` CDP 逻辑、`canonicalize/chat.rs`（Rust → Go 移植，或作为独立 sidecar 服务）
- **依赖**：whatsapp-rust（多设备协议，openhuman Cargo.toml 已用；Go 生态需评估等效库或 sidecar 方案）、CDP 客户端
- **数据**：新增 `whatsapp_data.db`（本地，存 wa_chats/wa_messages/wa_sync_cursor）；WeKnora KB 中新增 WhatsApp 聊天 chunk（带 `wa:{chat_id}` tag）
- **风险**：A+C 双通道 message_id 格式需统一（否则同一条消息存两份）；CDP 方案脱离 openhuman Tauri 环境后的浏览器登录态维护；whatsapp-rust Go 生态等效库评估
```

## openspec/changes/im-customer-kb/design.md

- Source: openspec/changes/im-customer-kb/design.md
- Lines: 1-107
- SHA256: 8a4349a60959a7669386c716a2ab2427a640890cefceaef9d9d7205130729c3c

[TRUNCATED]

```md
## Context

WeKnora 是腾讯开源的企业级 RAG 知识库平台（Go 后端 + Python docreader + React 前端），具备成熟的文档解析、HybridSearch 混合检索（支持 pgvector/milvus/qdrant/weaviate/elasticsearch/opensearch/doris/tencentvectordb/sqlite-vec/neo4j 共 10 种向量库驱动）、ReAct Agent 与多 IM 渠道回复能力。

当前 WeKnora 的 IM 适配器覆盖 wecom/feishu/slack/telegram/dingtalk/mattermost/wechat 七个平台，**无 WhatsApp**。其数据源 `Connector` 接口（`FetchAll`/`FetchIncremental` + cron `Scheduler`）是干净的 pull 模型扩展点，但现有 connector 仅 feishu/notion/yuque/rss。

openhuman 项目（Rust）有完整的 WhatsApp 实现：`whatsapp_scanner`（Tauri/CDP 抓 WhatsApp Web）+ `whatsapp_data` store（SQLite 存 wa_chats/wa_messages，含 90 天自动清理、message_id 去重、增量游标）+ `canonicalize/chat.rs`（ChatBatch → markdown，按 channel 切分）+ whatsapp-rust 多设备协议依赖。

**关键约束**：WeKnora 的 KB 粒度是"知识库"，无"每个对话框 = 独立知识单元"概念。但 `SearchParams.TagIDs` 在所有 retriever 驱动中均为**检索前过滤**（pre-filter，WHERE tag_id IN (...) 拼入 SQL，已确认 postgres/doris 等驱动），且 chunk 表 `tag_id` 为单值字段。这为 per-customer 隔离提供了可行路径。

## Goals / Non-Goals

**Goals:**
- 新增 WhatsApp `Connector`，接入 WeKnora `Connector` 注册体系与 cron `Scheduler`，支持定时增量同步
- A+C 双通道拉取：CDP（方案 A，历史回填）+ whatsapp-rust（方案 C，实时增量），统一写入 `whatsapp_data.db`
- per-customer 隔离：每个 `chat_id` → 一个 Tag（`wa:{chat_id}`），chunk 打 tag_id，检索前过滤
- 三种检索粒度可跑通：单客户（TagIDs）、跨客户（无 TagIDs）、跨 KB（KnowledgeBaseIDs）
- MVP 可验证：拉取 → 入库 → per-customer 检索 闭环

**Non-Goals:**
- 客户购买意愿分析（LLM 批量分析 + profile 存档）——后续 change
- 辅助回复链路（ReAct Agent + WhatsApp IM Adapter 收发消息）——后续 change
- 飞书等其他 IM 接入——后续 change
- 本地资料录入——docreader 已现成，不在本 change
- WeKnora 核心 KB/RBAC/tenant 模型改造

## Decisions

### 决策 1：WhatsApp 拉取采用 A+C 双通道，统一落 `whatsapp_data.db`

**选择**：CDP（方案 A）做历史回填 + whatsapp-rust（方案 C）做实时增量，两路都写入同一个 `whatsapp_data.db`，靠 `message_id` PK 去重。

**理由**：
- A 依赖浏览器登录态，适合首次建库批量回填；C 不依赖浏览器，适合定时增量
- 两路数据靠 message_id 去重天然合并，互不冲突
- `whatsapp_data.db` 作为 WeKnora Connector 的数据源（Connector 从它读，不直接对接 WhatsApp）

**备选**：
- 仅 A：依赖浏览器，不适合长期定时同步
- 仅 C：whatsapp-rust 配对手机流程复杂，历史回填慢
- 官方 Cloud API：个人号不可用，只能收发不能回溯历史

### 决策 2：whatsapp-rust 适配采用 sidecar 服务而非 Go 原生重写

**选择**：whatsapp-rust 是 Rust crate，Go 生态无等效成熟库。采用**独立 Rust sidecar 服务**（HTTP/gRPC）封装 whatsapp-rust，WeKnora Connector 通过 HTTP 调用它。

**理由**：
- 避免用 Go 重写多设备协议（工作量巨大且易错）
- openhuman 已有 whatsapp-rust 依赖，可复用其封装
- sidecar 解耦语言栈，CDP 适配器也可放同一 sidecar

**备选**：
- Go 原生重写多设备协议：工作量不可接受
- 仅用 CDP：放弃实时增量优势

### 决策 3：per-customer 隔离用 Tag（单值，pre-filter），不建 per-customer KB

**选择**：所有 WhatsApp 客户聊天进**一个** WhatsApp KB，每个 `chat_id` 对应一个 Tag，chunk 打 `tag_id`，检索时 `TagIDs` 过滤。

**理由**：
- WeKnora `SearchParams.TagIDs` 是 pre-filter（已确认），单客户检索性能有保障
- 不动 WeKnora 核心 KB/RBAC 模型，避免"每客户一个 KB"的管理爆炸
- `tag_id` 单值对本场景够用：一条消息只属于一个对话框

**备选**：
- 每客户一个 KB：违背 WeKnora 设计哲学，RBAC/embedding 配置爆炸
- 扩展 KB 模型加 customer 维度：动核心数据模型，工作量巨大

### 决策 4：聊天规范化复用 openhuman `canonicalize/chat.rs` 思路，Go 实现

**选择**：在 Go Connector 内实现 `ChatBatch → markdown` 规范化（`## {ts} — {author}\n{body}` 格式），按 chat_id 分组、按天分批。

**理由**：
- openhuman 的 canonicalise 逻辑成熟（按 channel 切分、时间排序、front-matter）
- Go 重写工作量小（纯字符串处理）
- 产出的 markdown 直接喂 WeKnora KB 入库流程（FetchedItem.Content）

### 决策 5：增量游标存 `whatsapp_data.db` 的 `wa_sync_cursor` 表

**选择**：每个 chat_id 一个游标（last_message_id + last_ts），存 `whatsapp_data.db`。
```

Full source: openspec/changes/im-customer-kb/design.md

## openspec/changes/im-customer-kb/tasks.md

- Source: openspec/changes/im-customer-kb/tasks.md
- Lines: 1-69
- SHA256: 256ee1f1fd47cd27024cb9c294c1d99dafe77fc6ed352eeeda9a14378a1f808f

```md
# Implementation Tasks

## 1. whatsapp_data store（本地存储层）

- [ ] 1.1 创建 `internal/datasource/connector/whatsapp/store/` 模块，定义 `WhatsAppDataStore` 结构与 `wa_chats`/`wa_messages`/`wa_sync_cursor` 表 schema（参考 openhuman `whatsapp_data/store.rs`）
- [ ] 1.2 实现 `WhatsAppDataStore` 的 `InitSchema` / `UpsertChats` / `UpsertMessages`（含 message_id 归一化去重）
- [ ] 1.3 实现 `ListChats` / `ListMessages(chat_id, since_ts)` 查询接口
- [ ] 1.4 实现 `wa_sync_cursor` 的 `GetCursor` / `SetCursor` 游标读写
- [ ] 1.5 实现 90 天自动清理（参考 openhuman `PRUNE_HORIZON_SECS`）
- [ ] 1.6 编写 store 单元测试（schema 幂等、去重、游标、清理）

## 2. whatsapp-rust sidecar（方案 C 实时增量）

- [ ] 2.1 创建独立 Rust sidecar 项目（`sidecar/whatsapp-rust/`），依赖 whatsapp-rust crate
- [ ] 2.2 实现 sidecar HTTP API：`/health`、`/messages?chat_id=&since_ts=`、`/chats`
- [ ] 2.3 实现配对手机流程与登录态持久化
- [ ] 2.4 sidecar 拉取消息后归一化 message_id（`{chat_id}:{timestamp}:{sender}`）写入 `whatsapp_data.db`
- [ ] 2.5 编写 sidecar 集成测试（mock whatsapp-rust）

## 3. CDP 适配器（方案 A 历史回填）

- [ ] 3.1 在 sidecar 内实现 CDP 抓取模块（参考 openhuman `whatsapp_scanner`，用 chromedp/rod）
- [ ] 3.2 实现 WhatsApp Web 登录态维护与 DOM/IndexedDB 抓取
- [ ] 3.3 CDP 抓取消息归一化 message_id 后写入 `whatsapp_data.db`
- [ ] 3.4 编写 CDP 适配器测试（mock DOM 快照）

## 4. WhatsApp Connector（WeKnora 接入层）

- [ ] 4.1 创建 `internal/datasource/connector/whatsapp/connector.go`，实现 `Connector` 接口（Type/Validate/ListResources/FetchAll/FetchIncremental）
- [ ] 4.2 `Validate` 调用 sidecar `/health` 检查可达性
- [ ] 4.3 `ListResources` 从 `whatsapp_data.db` 读取 chats 作为 Resource
- [ ] 4.4 `FetchIncremental` 读游标 → 调 sidecar/CDP 拉新消息 → 更新游标 → 返回 FetchedItem
- [ ] 4.5 在 `ConnectorRegistry` 注册 `whatsapp` connector
- [ ] 4.6 编写 Connector 单元测试（mock sidecar + store）

## 5. 聊天规范化（ChatBatch → markdown）

- [ ] 5.1 创建 `internal/datasource/connector/whatsapp/canonicalise.go`，实现 `ChatBatch → markdown`（`## {ts} — {author}\n{body}`，参考 openhuman `canonicalize/chat.rs`）
- [ ] 5.2 实现按 chat_id 分组、按天分批逻辑
- [ ] 5.3 将规范化 markdown 包装为 `FetchedItem.Content`
- [ ] 5.4 编写规范化单元测试（多消息批次、空批次、跨天拆分）

## 6. per-customer Tag 隔离

- [ ] 6.1 实现入库时为每个 chat_id 创建/复用 Tag `wa:{chat_id}`（调用 WeKnora Tag 服务）
- [ ] 6.2 将该批次 chunk 的 `tag_id` 设为对应 Tag
- [ ] 6.3 编写 Tag 隔离单元测试（新客户建 Tag、老客户复用 Tag）

## 7. 检索三种粒度验证

- [ ] 7.1 实现统一检索入口（单客户=TagIDs、跨客户=无 TagIDs、跨 KB=KnowledgeBaseIDs）
- [ ] 7.2 验证单客户检索 pre-filter 生效（只返回该客户 chunk）
- [ ] 7.3 验证跨客户检索返回所有客户相关内容
- [ ] 7.4 验证跨 KB 检索 fan-out 与 embedding 一致性校验
- [ ] 7.5 编写检索集成测试（三种粒度各一场景）

## 8. 定时调度接入

- [ ] 8.1 配置 WhatsApp DataSource 的 cron schedule，接入 WeKnora `Scheduler`
- [ ] 8.2 验证 `triggerSync` 正确触发 `FetchIncremental`
- [ ] 8.3 验证调度状态在 `SyncLog` 中可查

## 9. MVP 端到端验证

- [ ] 9.1 端到端：sidecar 拉消息 → store → Connector → 规范化 → KB 入库（带 Tag）
- [ ] 9.2 端到端：单客户检索返回该客户历史对话
- [ ] 9.3 端到端：跨客户检索返回多客户结果
- [ ] 9.4 编写 MVP 端到端测试
- [ ] 9.5 更新文档（README/AGENTS 说明 WhatsApp Connector 用法）
```

## openspec/changes/im-customer-kb/specs/customer-scoped-retrieval/spec.md

- Source: openspec/changes/im-customer-kb/specs/customer-scoped-retrieval/spec.md
- Lines: 1-81
- SHA256: c6a7d7c84b51232aeaf260c2d6823c6b12aff0b44069a787bebe587b9be01e11

[TRUNCATED]

```md
# customer-scoped-retrieval

per-customer 知识隔离与检索，通过 Tag 机制实现单客户/跨客户/跨 KB 三种检索粒度。

## ADDED Requirements

### Requirement: 每个 WhatsApp chat_id 对应一个 Tag,在 processChunks 同步注入

系统 SHALL 为每个 WhatsApp `chat_id` 创建（或复用）一个 Tag，Tag 标识符为 `wa:{chat_id}`。Tag 注入在 `processChunks` 内同步完成（chunk 创建时即设，非后处理），以解决 chunk 异步入库的时序问题。Tag 解析从 `knowledge.Metadata["chat_id"]` 读取，在 chunk 循环外解析一次后复用到该 knowledge 的所有 chunk。

#### Scenario: 新客户首次入库创建 Tag
- **WHEN** 某 chat_id 的消息首次入库 WeKnora KB（knowledge.Metadata 含 chat_id）
- **THEN** `processChunks` 调用 `FindOrCreateTagByName("wa:{chat_id}")` 创建（或复用）Tag，并将该 knowledge 所有 chunk 的 `tag_id` 设为该 Tag

#### Scenario: 同客户后续入库复用 Tag
- **WHEN** 同一 chat_id 的后续批次消息入库
- **THEN** 复用已存在的 `wa:{chat_id}` Tag，不创建新 Tag

#### Scenario: 普通文档不受影响
- **WHEN** 入库的 knowledge.Metadata 不含 chat_id（普通文档）
- **THEN** chunk 的 `tag_id` 为空，行为与改动前完全一致

### Requirement: tag 同步写入 chunk 表与向量库 embedding 表

系统 SHALL 在 `processChunks` 内同时将 TagID 写入两处：textChunk 构造时设 `chunk.TagID`（写入 chunk 表），IndexInfo 构造时设 `TagID: chunk.TagID`（通过 `toDBVectorEmbedding` 映射写入向量库 embedding 表）。确保 `HybridSearch` 的 `TagIDs` 过滤（作用于向量库 embedding 表）能命中。

#### Scenario: chunk 表 tag_id 落库
- **WHEN** processChunks 创建 textChunk
- **THEN** chunk 表对应行的 `tag_id` 为 `wa:{chat_id}` 的 TagID

#### Scenario: 向量库 embedding 表 tag_id 落库
- **WHEN** processChunks 构造 IndexInfo 并 BatchIndex
- **THEN** 向量库 embedding 表对应行的 `tag_id` 为 `wa:{chat_id}` 的 TagID（非空）

#### Scenario: tag 解析失败降级不阻塞
- **WHEN** `FindOrCreateTagByName` 失败（如 DB 错误）
- **THEN** `resolveChunkTagID` 返回空字符串，chunk 仍正常入库（tag_id 为空），降级为跨客户检索，不阻塞主流程，仅记录 warn 日志

### Requirement: 单客户检索通过 TagIDs 检索前过滤

系统 SHALL 支持通过 `SearchParams.TagIDs=["wa:{chat_id}"]` 实现单客户检索，过滤在检索前生效（pre-filter），确保只返回该客户 chunk。

#### Scenario: 单客户检索只返回该客户内容
- **WHEN** 调用 `HybridSearch` 且 `TagIDs=["wa:123456@c.us"]`
- **THEN** 返回结果仅含 tag_id 为 `wa:123456@c.us` 的 chunk，不含其他客户内容

#### Scenario: 单客户检索性能不受其他客户数据量影响
- **WHEN** KB 中有大量其他客户 chunk，对单客户检索
- **THEN** 检索在 `WHERE tag_id IN (...)` 过滤后的子集上执行，性能不退化

### Requirement: 跨客户检索不传 TagIDs

系统 SHALL 支持跨客户检索（查整个 WhatsApp KB），通过不传 `TagIDs` 实现。

#### Scenario: 跨客户检索返回所有客户相关内容
- **WHEN** 调用 `HybridSearch` 且 `TagIDs` 为空
- **THEN** 返回结果可含任意客户的 chunk，按相关性排序

### Requirement: 跨 KB 检索通过 KnowledgeBaseIDs fan-out

系统 SHALL 支持跨 KB 检索（如同时查 WhatsApp KB 与产品 KB），通过 `SearchParams.KnowledgeBaseIDs` 多 KB fan-out 实现，复用 WeKnora 现有能力。

#### Scenario: 跨 KB 检索合并结果
- **WHEN** 调用 `HybridSearch` 且 `KnowledgeBaseIDs=[whatsapp_kb_id, product_kb_id]`
- **THEN** 返回两个 KB 的合并结果，按相关性排序

#### Scenario: 跨 KB 检索 embedding 一致性校验
- **WHEN** 跨 KB 检索时两 KB embedding model 不同
- **THEN** 系统拒绝检索并返回 embedding 不一致错误（复用 WeKnora 现有校验）

### Requirement: 三种检索粒度统一入口

系统 SHALL 提供统一的检索入口，通过参数区分三种粒度：单客户（TagIDs）、跨客户（无 TagIDs）、跨 KB（KnowledgeBaseIDs）。

#### Scenario: 单客户检索参数
- **WHEN** 调用检索接口指定 chat_id
- **THEN** 内部转换为 `TagIDs=["wa:{chat_id}"]`，单 KB 检索

#### Scenario: 跨 KB 检索参数
- **WHEN** 调用检索接口指定多个 KB
```

Full source: openspec/changes/im-customer-kb/specs/customer-scoped-retrieval/spec.md

## openspec/changes/im-customer-kb/specs/whatsapp-data-source/spec.md

- Source: openspec/changes/im-customer-kb/specs/whatsapp-data-source/spec.md
- Lines: 1-95
- SHA256: 2a6edee342815f9e1165c87917fab05f9fa2af13202ba0879166be7448e7994b

[TRUNCATED]

```md
# whatsapp-data-source

WhatsApp 聊天数据源 Connector，负责从 WhatsApp 拉取聊天记录、规范化为 markdown、按 chat_id 分组入库 WeKnora 知识库，支持增量同步与定时调度。

## ADDED Requirements

### Requirement: WhatsApp Connector 实现 Connector 接口

系统 SHALL 提供 `whatsapp` 类型的 `Connector` 实现，注册到 WeKnora `ConnectorRegistry`，支持 `Validate` / `ListResources` / `FetchAll` / `FetchIncremental` 四个方法。

#### Scenario: Connector 注册成功
- **WHEN** WeKnora 启动并初始化 `ConnectorRegistry`
- **THEN** `whatsapp` connector 被注册，`registry.Get("whatsapp")` 返回非空 Connector

#### Scenario: ListResources 列出 WhatsApp 对话框
- **WHEN** 调用 `ListResources(config, "")` 列出顶层资源
- **THEN** 返回所有 WhatsApp chats（每个 chat 含 ExternalID=chat_id、Title=display_name、是否群组）

### Requirement: WhatsApp 拉取采用纯 Go 双通道,无 sidecar

系统 SHALL 通过纯 Go 实现两个 WhatsApp 数据拉取通道：whatsmeow 多设备协议（方案 C，实时增量）与 chromedp 抓取 WhatsApp Web（方案 A，历史回填），两路数据归一化 message_id 后统一写入本地 `whatsapp_data.db` 的 `wa_chats` / `wa_messages` 表。不使用 Rust sidecar。

#### Scenario: 双通道 message_id 去重
- **WHEN** chromedp 通道与 whatsmeow 通道拉取到同一条消息（相同 chat_id + timestamp + sender）
- **THEN** 该消息在 `wa_messages` 表中只存一行（靠归一化 message_id `{chat_id}:{timestamp_secs}:{sender}` PK 去重）

#### Scenario: whatsapp_data.db schema 初始化
- **WHEN** 首次启动 WhatsApp Connector
- **THEN** `whatsapp_data.db` 创建 `wa_chats`、`wa_messages`、`wa_sync_cursor` 表，schema 幂等

#### Scenario: whatsapp_data.db 独立 sqlite 文件
- **WHEN** WhatsApp Connector 初始化
- **THEN** `whatsapp_data.db` 作为独立 sqlite 文件存在（路径由 `WHATSAPP_DATA_DB_PATH` 配置，默认 `<workspace>/whatsapp_data/whatsapp_data.db`），与 WeKnora 主库无关，由 Connector 独占读写

#### Scenario: whatsmeow 常驻 goroutine 推送落库
- **WHEN** whatsmeow 连接维持且收到新消息
- **THEN** 常驻 goroutine 通过 `OnMessage` 回调将消息归一化后写入 `whatsapp_data.db`，不依赖 cron 触发

#### Scenario: chromedp 历史回填
- **WHEN** 首次建库或用户触发历史回填
- **THEN** chromedp 驱动浏览器抓取 WhatsApp Web 的 DOM/IndexedDB 历史消息，归一化 message_id 后写入 `whatsapp_data.db`，与 whatsmeow 通道数据靠 PK 去重合并

#### Scenario: chromedp 登录态失效降级
- **WHEN** chromedp 浏览器登录态失效
- **THEN** 标记 chromedp 通道不可用，仅 whatsmeow 通道工作，记录告警日志，不阻塞主流程

### Requirement: 增量同步基于游标

系统 SHALL 通过 `wa_sync_cursor` 表（每个 chat_id 一条游标，记录 last_message_id + last_ts）支持 `FetchIncremental` 增量拉取，仅处理游标之后的新消息。

#### Scenario: 增量同步只拉新消息
- **WHEN** 调用 `FetchIncremental(config, cursor)` 且 cursor 指向某 chat_id 的 last_ts=T1
- **THEN** 仅返回 timestamp > T1 的消息，并返回更新后的 cursor

#### Scenario: 首次同步无游标
- **WHEN** 调用 `FetchIncremental` 且 cursor 为空
- **THEN** 拉取 whatsmeow/chromedp 可提供的历史消息（受配置上限约束，不保证全部历史），返回首条 cursor

#### Scenario: 90 天清理仅影响原始消息不影响已入库 KB
- **WHEN** whatsapp_data.db 中某消息超过 90 天被清理
- **THEN** 仅 `wa_messages` 原始消息被删除，已入库的 WeKnora KB chunk 不受影响；该消息的增量游标已推进，无需重建

### Requirement: 定时调度复用 WeKnora Scheduler

系统 SHALL 复用 WeKnora 现有 cron `Scheduler`（`robfig/cron`）驱动 WhatsApp Connector 的定时同步，调度配置通过 `DataSource` 的 schedule 字段管理。

#### Scenario: 定时触发增量同步
- **WHEN** cron 到达调度时间
- **THEN** `Scheduler` 触发 `triggerSync`，调用 WhatsApp Connector 的 `FetchIncremental`

### Requirement: 聊天规范化为 markdown 并走轻量文本入库

系统 SHALL 将 WhatsApp 消息批次（按 chat_id 分组、按天分批）规范化为 markdown，格式为 `## {timestamp} — {author}\n{body}`，作为 `FetchedItem.Content` 通过 `CreateKnowledgeFromPassage`（轻量文本路径，不走文件存储/docreader）入库 WeKnora KB。`FetchedItem.Metadata` SHALL 含 `chat_id`，透传到 `knowledge.Metadata` 供 tag 注入使用。

为区分"文件 Content"与"纯文本 Content"，`FetchedItem` SHALL 新增 `IsPassage bool` 字段：WhatsApp Connector 产出的 FetchedItem 设 `IsPassage=true`；`ingestItem` 新增 Case 3，当 `IsPassage=true` 时调用 `CreateKnowledgeFromPassage`（带 metadata），不进入 Case 1（CreateKnowledgeFromFile）。WhatsApp Connector 不依赖 DataSource auto-tag（用 per-customer tag 代替），故 Passage 路径不传 auto-tag tagIDs。

#### Scenario: 一天消息批次规范化
- **WHEN** 某 chat_id 在 2026-06-26 有 3 条消息（Alice/Bob/Alice）
- **THEN** 产出一个 FetchedItem，Content 为 markdown，含 3 个 `## ` 段落，按时间排序，`IsPassage=true`

```

Full source: openspec/changes/im-customer-kb/specs/whatsapp-data-source/spec.md

