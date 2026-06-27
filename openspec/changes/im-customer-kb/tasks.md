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
