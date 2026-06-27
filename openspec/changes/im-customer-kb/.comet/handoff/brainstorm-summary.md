# Brainstorm Summary

- Change: im-customer-kb
- Date: 2026-06-27

## 确认的技术方案

基于 WeKnora 扩展，新增 WhatsApp 数据源 Connector，把 WhatsApp 聊天记录接入 WeKnora 知识库，实现 per-customer 隔离与三种检索粒度。

**核心架构**：
- WhatsApp Connector 是 WeKnora 进程内的 Go 模块（无 sidecar），与 feishu/notion connector 同构
- 拉取采用纯 Go 双通道：whatsmeow（多设备协议，实时增量）+ chromedp（CDP 抓 WhatsApp Web，历史回填）
- 两通道归一化 message_id（`{chat_id}:{ts}:{sender}`）后写入独立 sqlite 文件 `whatsapp_data.db`（wa_chats/wa_messages/wa_sync_cursor），靠 PK 去重
- whatsmeow 常驻 goroutine 推送落库；cron Scheduler 触发 `FetchIncremental` 从 whatsapp_data.db 读新消息 → canonicalise 成 markdown → FetchedItem
- per-customer 隔离：每个 chat_id 对应一个 Tag（`wa:{chat_id}`），检索时 `SearchParams.TagIDs` 检索前过滤（pre-filter，全 10 驱动支持）

**入库路径（选项 B，轻量）**：
- WhatsApp 聊天走 `CreateKnowledgeFromPassage`（文本段落直入 chunk，不走文件存储/docreader）
- 不走 `CreateKnowledgeFromFile`（避免每条消息当文件处理的过重开销）

**tag 注入机制（v3，审计修正后）**：
- tag 在 `processChunks` 内同步注入（chunk 创建时即设，非后处理），解决 chunk 异步入库的时序问题
- 改动两处：textChunk 构造设 `TagID` + IndexInfo 构造设 `TagID: chunk.TagID`
- `toDBVectorEmbedding` 已映射 IndexInfo.TagID（structs.go:67），向量库 embedding 表 tag_id 自动落库
- `resolveChunkTagID` 在循环外解析一次（避免每 chunk 重复查库），从 `knowledge.Metadata["chat_id"]` 解析

## WeKnora 核心改动点（3 处）

1. `createKnowledgeFromPassageInternal` 加 `metadata map[string]string` 参数，存入 `knowledge.Metadata`（让 chat_id 透传到 processChunks）
2. `processChunks` textChunk 构造：循环外 `tagID := s.resolveChunkTagID(ctx, knowledge)`，循环内 `TagID: tagID`
3. `processChunks` IndexInfo 构造：`TagID: chunk.TagID`（让向量库 tag_id 落库）

新增辅助函数 `resolveChunkTagID`：metadata 有 chat_id → `FindOrCreateTagByName("wa:{chat_id}")`；无则返回空（普通文档不受影响）；失败 warn 降级不阻塞。

## Connector 组件

```
internal/datasource/connector/whatsapp/
├── connector.go          ← Connector 接口实现
├── store.go              ← WhatsAppDataStore(whatsapp_data.db CRUD)
├── whatsmeow_client.go   ← 方案C: whatsmeow 常驻 goroutine
├── cdp_client.go         ← 方案A: chromedp 历史回填
├── canonicalise.go       ← ChatBatch → markdown
└── message_id.go         ← message_id 归一化
```

ingestItem 需加 Case 3：item.Content 是 markdown 文本时调 `CreateKnowledgeFromPassage`（带 metadata）。

## 关键取舍与风险

- **A+C 双通道 message_id 统一**：归一化函数确定性，两通道同消息产出同 id，靠 PK 去重
- **CDP 登录态维护**：方案 A 固有风险，sidecar 内嵌浏览器 + 登录态持久化；MVP 可先 C 后 A，但 tasks 含 A
- **whatsapp_data.db 独立 sqlite**：原始消息中间态缓冲，进程重启不丢消息；90 天自动清理
- **tag_id 单值**：本场景 chat_id 是唯一过滤维度，单值够用
- **大客户消息量**：MVP 用 sqlite-vec 起步，量大切 pgvector + HNSW（WeKnora 现成支持）
- **WhatsApp ToS**：CDP 与多设备协议均非官方，仅个人/小范围使用

## 测试策略

- **单元**：store（schema 幂等/去重/游标/清理）、canonicalise（多消息/空批次/跨天）、message_id（确定性）、resolveChunkTagID（有/无 chat_id/失败降级）
- **集成**：Connector + mock whatsmeow/chromedp + 真实 store（FetchIncremental 增量/首次无游标/空批次/ExternalID 幂等）
- **E2E**（sqlite-vec 后端）：chunk.tag_id 异步入库后非空、向量库 embedding 表 tag_id 非空、单客户/跨客户/跨 KB 三种检索、tag 解析失败降级、普通文档不受影响
- **E2E 同步等待**：轮询 knowledge.ParseStatus=completed 再验证 chunk.tag_id
- **不覆盖**：真实 WhatsApp 连接、真实浏览器 CDP、其他 9 个向量库驱动（靠 WeKnora 现有测试）

## Spec Patch

1. `whatsapp-data-source/spec.md`：修订 sidecar 决策为纯 Go（whatsmeow + chromedp），无 sidecar
2. `customer-scoped-retrieval/spec.md`：修订 tag 注入机制为 processChunks 同步设（textChunk.TagID + IndexInfo.TagID），补充时序说明（chunk 创建时即设，非后处理），明确 tag 写入 chunk 表 + 向量库 embedding 表两处
3. `whatsapp-data-source/spec.md`：入库路径改为 CreateKnowledgeFromPassage（轻量文本路径），不走 CreateKnowledgeFromFile
4. `customer-scoped-retrieval/spec.md`：新增降级场景（tag 解析失败时 chunk 仍入库，降级为跨客户检索，不阻塞）
