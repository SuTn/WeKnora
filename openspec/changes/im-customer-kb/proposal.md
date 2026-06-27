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
