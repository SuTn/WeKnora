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

**理由**：
- 游标是数据源语义，与 wa_messages 同库最自然
- WeKnora Connector 的 `FetchIncremental(cursor)` 直接读这个游标

## Risks / Trade-offs

- **[A+C message_id 格式不一致]** → 同一条消息被存两份。**缓解**：实现时统一 message_id 规范（建议 `{chat_id}:{timestamp}:{sender}` 归一化），两路适配器产出前归一化
- **[CDP 脱离 Tauri 后的浏览器登录态维护]** → 方案 A 在独立 sidecar 中需自维护浏览器实例与登录态。**缓解**：sidecar 内嵌 headless 浏览器 + 登录态持久化；MVP 可先只做 C，A 后补
- **[whatsapp-rust Go 生态无等效库]** → 必须 sidecar 方案。**缓解**：sidecar 是已确认决策，复用 openhuman 封装
- **[tag_id 单值限制]** → 无法同时打"客户标签"+"对话框标签"两维度。**缓解**：本场景 chat_id 是唯一过滤维度，单值够用；多维度需求未来再评估
- **[大客户消息量]** → 单客户 chunk 过多时 sqlite-vec 暴力检索慢。**缓解**：MVP 用 sqlite-vec 起步；量大时切 pgvector + HNSW（WeKnora 现成支持）
- **[WhatsApp ToS 风险]** → CDP 与多设备协议均非官方。**缓解**：仅个人/小范围使用；商用评估官方 Cloud API

## Migration Plan

1. **Phase 1（MVP）**：whatsapp-rust sidecar（C）+ Connector + per-customer Tag + 检索验证
2. **Phase 2**：CDP sidecar（A）历史回填
3. **Phase 3（后续 change）**：客户分析 + 辅助回复

**回滚**：Connector 是新增模块，不修改 WeKnora 核心代码，禁用 Connector 即可回滚。`whatsapp_data.db` 独立，删除即清理。

## Open Questions

- whatsapp-rust sidecar 与 WeKnora 的部署关系（同 docker-compose 还是独立）？→ design 阶段细化
- CDP sidecar 的浏览器选型（chromedp 还是 rod）？→ Phase 2 细化
- WhatsApp KB 的 embedding model 选型（复用 WeKnora 模型管理）？→ 复用，不单独决策
