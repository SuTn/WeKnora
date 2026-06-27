---
comet_change: im-customer-kb
role: technical-design
canonical_spec: openspec
---

# Design: im-customer-kb

WhatsApp 客户知识库——把 WhatsApp 聊天记录接入 WeKnora 知识库，实现 per-customer 隔离与三种检索粒度，为后续客户购买意愿分析与辅助回复奠定数据底座。

## Context

WeKnora（腾讯开源 RAG 平台，Go）有成熟的 HybridSearch、ReAct Agent、多 IM 回复能力，但**不支持 WhatsApp**，且 KB 粒度是"知识库"而非"对话框"，无 per-customer 隔离维度。openhuman（Rust）有完整 WhatsApp 实现（whatsapp_scanner/whatsapp_data/canonicalize/chat.rs）。

本 change 在 WeKnora 上新增 WhatsApp Connector（纯 Go，移植 openhuman 拉取逻辑），用 Tag 机制实现 per-customer 隔离。MVP 范围：拉取 + 入库 + per-customer 检索（不含客户分析、辅助回复）。

### 关键架构事实（审计确认）

1. **WeKnora `SearchParams.TagIDs` 是检索前过滤**（pre-filter，`WHERE tag_id IN (...)` 拼入 SQL），全 10 个向量库驱动支持
2. **chunk 表 `tag_id` 单值字段**，普通文档入库时默认空（仅 FAQ 路径设）
3. **chunk 入库是异步的**：`CreateKnowledgeFromFile/Passage` 返回时 chunks 未生成，异步 `DocumentProcessTask` → `processChunks` 才建 chunk
4. **`processChunks` 的 IndexInfo 构造原本不带 TagID**，导致向量库 embedding 表 tag_id 为空（即使 chunk 表有值）
5. **`toDBVectorEmbedding` 已映射 `IndexInfo.TagID`**（postgres `structs.go:67`），无需改
6. **`CreateKnowledgeFromPassage` 走 processChunks**（与 File 路径汇合），且不走文件存储/docreader，匹配聊天文本场景

## Goals / Non-Goals

**Goals:**
- WhatsApp Connector 接入 WeKnora `ConnectorRegistry` + cron `Scheduler`
- A+C 双通道（whatsmeow + chromedp）拉取，统一落 `whatsapp_data.db`
- per-customer 隔离：chat_id → Tag，chunk + 向量库均设 tag_id
- 三种检索粒度：单客户（TagIDs）、跨客户（无 TagIDs）、跨 KB（KnowledgeBaseIDs）
- MVP 闭环：拉取 → 入库 → per-customer 检索

**Non-Goals:**
- 客户购买意愿分析（后续 change）
- 辅助回复链路（后续 change）
- 飞书等其他 IM（后续 change）
- 本地资料录入（docreader 已现成）
- WeKnora 核心 KB/RBAC/tenant 模型改造

## Decisions

### 决策 1：纯 Go 实现，无 sidecar

whatsmeow（Go 原生 WhatsApp 多设备协议库）+ chromedp（Go CDP 客户端）。推翻原 design.md 的 Rust sidecar 方案——Go 生态有成熟库，无需跨语言。

**备选**：Rust sidecar（whatsapp-rust）——多一层跨进程通信，部署复杂，已否决。

### 决策 2：A+C 双通道，统一落 whatsapp_data.db

whatsmeow（实时增量）+ chromedp（历史回填）两路归一化 message_id 后写同一 sqlite，靠 PK 去重。whatsapp_data.db 独立文件（中间态原始消息），与 WeKnora 主库无关。

**备选**：去掉 whatsapp_data.db（内存缓冲）——进程重启丢消息，已否决（方案 Y 最稳妥）。

### 决策 3：per-customer 隔离用 Tag（单值，pre-filter）

所有 WhatsApp 客户进一个 WhatsApp KB，每个 chat_id 一个 Tag（`wa:{chat_id}`），检索时 TagIDs 过滤。不建 per-customer KB（违背 WeKnora 设计哲学）。

### 决策 4：入库走 CreateKnowledgeFromPassage（轻量文本路径）

WhatsApp 聊天是 markdown 文本，走 `CreateKnowledgeFromPassage`（文本段落直入 chunk，不走文件存储/docreader），而非 `CreateKnowledgeFromFile`（过重）。

**备选**：CreateKnowledgeFromFile——每条消息当文件处理，过重，已否决。

### 决策 5：tag 在 processChunks 同步注入（v3 审计修正）

tag 在 `processChunks` 内同步设（chunk 创建时即设），解决 chunk 异步入库时序问题。改两处：textChunk.TagID + IndexInfo.TagID。`resolveChunkTagID` 循环外解析一次。

**被否决方案**：
- v1 后处理 PostIngestHook——chunk 异步入库，钩子时序错，tag 打不上
- v2 仅设 textChunk.TagID——IndexInfo 没带 TagID，向量库 tag_id 空，检索失效

### 决策 6：message_id 归一化

`{chat_id}:{timestamp_secs}:{sender_jid_or_phone}`，两通道对同消息产出相同 id，靠 PK 去重。

## Architecture

```
WeKnora 进程 (Go)
├── WhatsApp Connector (internal/datasource/connector/whatsapp/)
│   ├── whatsmeow_client.go   常驻 goroutine,OnMessage 回调落库
│   ├── cdp_client.go         chromedp 历史回填
│   ├── store.go              whatsapp_data.db CRUD(wa_chats/wa_messages/wa_sync_cursor)
│   ├── canonicalise.go       ChatBatch → markdown(## {ts} — {author}\n{body})
│   ├── message_id.go         message_id 归一化
│   └── connector.go          Connector 接口,FetchIncremental 编排
│        ↓ cron Scheduler 触发
│        ↓ 读游标→读新消息→canonicalise→FetchedItem(Metadata含chat_id)
│
├── DataSourceService.ingestItem (改:加 Case 3)
│   └── item.Content 是 markdown → CreateKnowledgeFromPassage(kbID, passage, channel, metadata)
│        ↓ 异步 DocumentProcessTask
│
└── processChunks (改:2处 + resolveChunkTagID)
    ├── tagID := resolveChunkTagID(knowledge)  // 循环外,metadata.chat_id → FindOrCreateTagByName
    ├── textChunk.TagID = tagID                // 改动1:chunk 表 tag_id
    └── IndexInfo.TagID = chunk.TagID          // 改动2:向量库 embedding 表 tag_id
         ↓ toDBVectorEmbedding(已映射) → gorm.Create
         ↓ 向量库 tag_id 落库

检索: HybridSearch(TagIDs=["wa:{chat_id}"]) → WHERE tag_id IN (...) pre-filter
```

## Components

### WhatsApp Connector（新增）

| 文件 | 职责 |
|---|---|
| `connector.go` | 实现 `Connector` 接口（Type/Validate/ListResources/FetchAll/FetchIncremental），编排拉取→规范化→FetchedItem |
| `store.go` | `WhatsAppDataStore`：whatsapp_data.db 独占读写，schema 初始化、消息 upsert（归一化 message_id 去重）、游标读写、90 天清理 |
| `whatsmeow_client.go` | 常驻 goroutine 维持 whatsmeow 连接，`OnMessage` 回调 → 归一化 → 落 store |
| `cdp_client.go` | chromedp 驱动浏览器抓 WhatsApp Web DOM/IndexedDB → 归一化 → 落 store |
| `canonicalise.go` | 按 chat_id 分组、按天分批、消息 → markdown |
| `message_id.go` | 两通道统一 message_id 归一化 |

### WeKnora 核心改动（3 处 + 1 辅助函数）

**改动 1**：`createKnowledgeFromPassageInternal`（`knowledge_create.go`）加 `metadata map[string]string` 参数，存入 `knowledge.Metadata`。`CreateKnowledgeFromPassage`/`CreateKnowledgeFromPassageSync` 透传。

**改动 2**：`processChunks`（`knowledge_process.go:424`）textChunk 构造，循环外解析 tagID：
```go
tagID := s.resolveChunkTagID(ctx, knowledge)
for idx, chunkData := range chunks {
    textChunk := &types.Chunk{ ..., TagID: tagID }
}
```

**改动 3**：`processChunks`（`knowledge_process.go:535`）IndexInfo 构造：
```go
indexInfoList = append(indexInfoList, &types.IndexInfo{
    ..., TagID: chunk.TagID,
})
```

**新增**：`resolveChunkTagID` 辅助函数：
```go
func (s *knowledgeService) resolveChunkTagID(ctx context.Context, knowledge *types.Knowledge) string {
    chatID := knowledge.GetMetadata()["chat_id"]
    if chatID == "" { return "" }  // 普通文档不设 tag
    tag, err := s.tagService.FindOrCreateTagByName(ctx, knowledge.KnowledgeBaseID, "wa:"+chatID)
    if err != nil { logger.Warnf(...); return "" }  // 失败降级,不阻塞
    return tag.ID
}
```

**改动 4**：`ingestItem`（`datasource_service.go`）加 Case 3：`FetchedItem.IsPassage=true` 时调 `CreateKnowledgeFromPassage`（带 metadata），不进入 Case 1（CreateKnowledgeFromFile）。需给 `FetchedItem` 加 `IsPassage bool` 字段区分"文件 Content"与"纯文本 Content"。WhatsApp Connector 不依赖 DataSource auto-tag（用 per-customer tag 代替），Passage 路径不传 auto-tag tagIDs。

## Data Flow

### 增量同步主流程

```
1. cron Scheduler → triggerSync → ProcessSync → connector.FetchIncremental(ctx, config, cursor)
2. Connector:
   a. 读 wa_sync_cursor[chat_id] 拿 last_ts
   b. 从 whatsapp_data.db 读 wa_messages WHERE chat_id=? AND timestamp > last_ts
   c. 按 chat_id 分组,每个 chat_id 内按天分批
   d. 每天批次 → canonicalise → FetchedItem{
        ExternalID: "wa:{chat_id}:{date}",  // 幂等去重键
        Content: markdown,
        Metadata: {"chat_id": chat_id, "is_group": bool, "date": date},
      }
   e. 更新 wa_sync_cursor[chat_id] = 本批最大 ts
   f. 返回 []FetchedItem + nextCursor
3. ProcessSync 循环 FetchedItem → ingestItem(Case 3) → CreateKnowledgeFromPassage(metadata)
   → knowledge.Metadata 含 chat_id → 异步 DocumentProcessTask
4. processChunks:
   a. tagID = resolveChunkTagID(knowledge)  // metadata.chat_id → FindOrCreateTagByName
   b. textChunk.TagID = tagID  → CreateChunks → chunk 表 tag_id
   c. IndexInfo.TagID = chunk.TagID  → BatchIndex → 向量库 embedding 表 tag_id
5. 更新 DataSource.LastSyncCursor + SyncLog
```

### ExternalID 幂等

`ExternalID = "wa:{chat_id}:{date}"`。ingestItem 已有逻辑：同 external_id 的 knowledge 先删后建。同一天重复同步 = 覆盖更新，不产生重复。

## Error Handling

| 错误点 | 处理 |
|---|---|
| whatsmeow 断连 | 常驻 goroutine 自动重连，已落库消息不丢 |
| chromedp 登录态失效 | 标记 CDP 不可用，仅 whatsmeow 工作，告警 |
| FetchIncremental 读 db 失败 | 返回 error，SyncLog 记录，下次重试 |
| ingestItem 重复 | 复用现有 skip 逻辑 |
| resolveChunkTagID 失败 | warn，TagID 返回空，chunk 仍入库，降级为跨客户检索 |
| BatchIndex 失败 | 复用现有 processChunks 失败逻辑（删 chunk + 删索引） |
| message_id 归一化冲突 | 归一化函数确定性，两通道同消息产出同 id |

## Boundary Conditions

- 空批次：某 chat_id 某天无消息 → 不产出 FetchedItem
- 跨天批次：一次拉取跨天 → canonicalise 按天拆多个 FetchedItem
- 群组消息：is_group=true，author 用 sender 显示名，tag 仍按 chat_id
- 首次同步无游标：拉 whatsmeow/chromedp 可提供的历史消息（受配置上限，不保证全部历史）
- 90 天清理：whatsapp_data.db 的 wa_messages 清理 90 天前数据；KB chunk 不清理；清理仅影响原始消息，已入库 KB 不受影响，游标已推进无需重建
- 大群消息量：单天文档过大 → WeKnora chunker 自动分块
- parent chunk：parent-child chunking 时 parent chunk 不入向量库，不设 TagID 可接受
- chromedp 登录态失效：标记 CDP 不可用，仅 whatsmeow 工作，告警不阻塞

## Testing

### 单元测试
- **store**：schema 幂等、归一化 message_id 去重、游标读写、90 天清理
- **canonicalise**：多消息批次、空批次、跨天拆分、群组/个人
- **message_id**：确定性（两通道同消息同 id）、不同 sender 不同 id
- **resolveChunkTagID**：有 chat_id 返回 tagID、无 chat_id 返回空、FindOrCreateTagByName 失败降级

### 集成测试
- FetchIncremental 只拉新消息、首次无游标拉历史、空批次、ExternalID 幂等

### E2E（sqlite-vec 后端）
- `E2E_ChunkTagID_AfterAsyncIngest`：入库后轮询 ParseStatus=completed，chunk.tag_id 非空
- `E2E_VectorIndexHasTagID`：向量库 embedding 表 tag_id 非空（验证改动 3）
- `E2E_SingleCustomerRetrieval`：TagIDs 只返回该客户
- `E2E_CrossCustomerRetrieval`：无 TagIDs 返回多客户
- `E2E_CrossKBRetrieval`：KnowledgeBaseIDs fan-out
- `E2E_TagFailureDegrade`：tag 解析失败 → chunk 仍入库，降级跨客户检索
- `E2E_PlainDocumentUnaffected`：普通文档（无 chat_id）chunk.tag_id 空，行为不变

### 不覆盖
- 真实 WhatsApp 连接、真实浏览器 CDP（手动验证）
- 其他 9 个向量库驱动（靠 WeKnora 现有测试）

## Risks / Trade-offs

- **[A+C message_id 不一致]** → 归一化函数确定性，两通道同消息同 id
- **[CDP 登录态维护]** → sidecar 内嵌浏览器 + 登录态持久化；MVP 可先 C 后 A
- **[whatsapp_data.db 独立文件]** → 配置 `WHATSAPP_DATA_DB_PATH`，默认 `<workspace>/whatsapp_data/whatsapp_data.db`
- **[whatsmeow 生命周期]** → Connector Start/Stop 管理 goroutine，随 WeKnora 进程
- **[tag_id 单值]** → 本场景 chat_id 唯一过滤维度，够用
- **[大客户消息量]** → sqlite-vec 起步，量大切 pgvector + HNSW
- **[WhatsApp ToS]** → 非官方协议，仅个人/小范围使用
- **[改 WeKnora 核心 3 处]** → 都是加法（有 chat_id 才设 tag / 加 Case 3），对普通文档无影响

## Migration Plan

1. **Phase 1（MVP）**：whatsmeow（C）+ Connector + store + canonicalise + processChunks 改动 + 检索验证
2. **Phase 2**：chromedp（A）历史回填
3. **Phase 3（后续 change）**：客户分析 + 辅助回复

**回滚**：Connector 是新增模块，禁用即回滚。processChunks 改动是加法（无 chat_id 时 TagID 空，行为不变）。whatsapp_data.db 独立，删除即清理。

## Open Questions

- whatsmeow 配对手机流程的 UX（首次配置体验）→ Phase 1 细化
- CDP sidecar 浏览器选型（chromedp vs rod）→ Phase 2 细化
- WhatsApp KB 的 embedding model 选型 → 复用 WeKnora 模型管理，不单独决策
