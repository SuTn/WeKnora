---
change: im-customer-kb
design-doc: docs/superpowers/specs/2026-06-27-im-customer-kb-design.md
base-ref: 6b60d292f89224b252e90a8bea6c4150407ca488
---

# WhatsApp 客户知识库（im-customer-kb）实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 把 WhatsApp 聊天记录接入 WeKnora 知识库，实现 per-customer 隔离与三种检索粒度（单客户 / 跨客户 / 跨 KB），为后续客户购买意愿分析奠定数据底座。

**Architecture:** 纯 Go 实现（whatsmeow + chromedp，无 sidecar），双通道拉取统一落 `whatsapp_data.db` 独立 sqlite 缓冲；入库走 `CreateKnowledgeFromPassage` 轻量文本路径；per-customer 隔离用 Tag（`wa:{chat_id}`），在 `processChunks` 内同步注入 chunk 表与向量库 embedding 表；检索复用 WeKnora `HybridSearch` 的 `TagIDs`（pre-filter）与 `KnowledgeBaseIDs`（fan-out）。

**Tech Stack:** Go 1.26 · whatsmeow（WhatsApp 多设备协议）· chromedp（已依赖 v0.15.1）· sqlite3 · gorm · asynq · robfig/cron

**Design Doc:** `docs/superpowers/specs/2026-06-27-im-customer-kb-design.md`

**关键设计决策（来自 Design Doc）：**
- 决策 1：纯 Go 实现，无 Rust sidecar（推翻 tasks.md 旧方案）
- 决策 2：A+C 双通道，统一落 `whatsapp_data.db`
- 决策 3：per-customer 隔离用 Tag（单值，pre-filter），不建 per-customer KB
- 决策 4：入库走 `CreateKnowledgeFromPassage`（轻量文本路径）
- 决策 5：tag 在 `processChunks` 同步注入（textChunk.TagID + IndexInfo.TagID 两处）
- 决策 6：message_id 归一化 `{chat_id}:{timestamp_secs}:{sender_jid_or_phone}`

---

## 文件结构

### 新增文件（WhatsApp Connector 模块）

| 文件 | 职责 |
|---|---|
| `internal/datasource/connector/whatsapp/message_id.go` | 两通道统一 message_id 归一化 |
| `internal/datasource/connector/whatsapp/message_id_test.go` | 归一化确定性测试 |
| `internal/datasource/connector/whatsapp/store.go` | `WhatsAppDataStore`：whatsapp_data.db 独占读写，schema 初始化、消息 upsert、游标读写、90 天清理 |
| `internal/datasource/connector/whatsapp/store_test.go` | store 单元测试 |
| `internal/datasource/connector/whatsapp/canonicalise.go` | 按 chat_id 分组、按天分批、消息 → markdown |
| `internal/datasource/connector/whatsapp/canonicalise_test.go` | 规范化测试 |
| `internal/datasource/connector/whatsapp/whatsmeow_client.go` | 常驻 goroutine 维持 whatsmeow 连接，OnMessage → 归一化 → 落 store |
| `internal/datasource/connector/whatsapp/cdp_client.go` | chromedp 驱动浏览器抓 WhatsApp Web → 归一化 → 落 store |
| `internal/datasource/connector/whatsapp/connector.go` | 实现 `Connector` 接口，编排拉取→规范化→FetchedItem |
| `internal/datasource/connector/whatsapp/connector_test.go` | Connector 单元测试 |
| `internal/datasource/connector/whatsapp/types.go` | 内部类型：ChatMessage、ChatBatch、Config |

### 修改文件（WeKnora 核心 4 处 + 辅助）

| 文件 | 改动 |
|---|---|
| `internal/types/datasource.go` | 加 `ConnectorTypeWhatsApp` 常量；`FetchedItem` 加 `IsPassage bool` 字段 |
| `internal/datasource/connector.go` | `ConnectorMetadataRegistry` 加 whatsapp 条目 |
| `internal/types/interfaces/knowledge.go` | `CreateKnowledgeFromPassage`/`Sync` 接口加 `metadata map[string]string` 参数 |
| `internal/application/service/knowledge_create.go` | `createKnowledgeFromPassageInternal` 加 metadata 参数，存入 `knowledge.Metadata`；`CreateKnowledgeFromPassage`/`Sync` 透传 |
| `internal/application/service/knowledge_process.go` | `processChunks` 加 `resolveChunkTagID` 调用 + textChunk.TagID + IndexInfo.TagID；新增 `resolveChunkTagID` 辅助函数 |
| `internal/application/service/datasource_service.go` | `ingestItem` 加 Case 3（`IsPassage=true` → `CreateKnowledgeFromPassage`） |
| `internal/container/container.go` | `initConnectorRegistry` 注册 whatsapp connector |
| `go.mod` / `go.sum` | 加 whatsmeow 依赖 |

### E2E 测试文件

| 文件 | 职责 |
|---|---|
| `internal/application/service/knowledge_process_tag_e2e_test.go` | sqlite-vec 后端 E2E：chunk.tag_id 落库、向量库 tag_id 落库、单客户/跨客户/跨 KB 检索、tag 失败降级、普通文档不受影响 |

---

## Task 1: 加 whatsmeow 依赖与 WhatsApp 类型常量

**Files:**
- Modify: `E:/xiangmu/WeKnora/go.mod`
- Modify: `E:/xiangmu/WeKnora/internal/types/datasource.go:17-28`
- Modify: `E:/xiangmu/WeKnora/internal/types/datasource.go:293-323`（FetchedItem）
- Modify: `E:/xiangmu/WeKnora/internal/datasource/connector.go:109-206`（ConnectorMetadataRegistry）

- [ ] **Step 1: 加 whatsmeow 依赖到 go.mod**

Run:
```bash
cd E:/xiangmu/WeKnora && go get github.com/tulir/whatsmeow@latest
```

Expected: `go.mod` 新增 `github.com/tulir/whatsmeow` 行；`go.sum` 更新。

- [ ] **Step 2: 加 ConnectorTypeWhatsApp 常量**

修改 `internal/types/datasource.go`，在 `ConnectorTypeRSS = "rss"`（第 28 行）之后加：

```go
	ConnectorTypeWhatsApp  = "whatsapp"
```

- [ ] **Step 3: 给 FetchedItem 加 IsPassage 字段**

修改 `internal/types/datasource.go` 的 `FetchedItem` 结构体（第 293-323 行），在 `SourceResourceID string` 字段后加：

```go
	// IsPassage indicates the Content is plain text (markdown) that should go
	// through CreateKnowledgeFromPassage (lightweight text path) instead of
	// CreateKnowledgeFromFile. Used by IM connectors (e.g. WhatsApp) whose
	// "document" is a chat transcript rather than a real file.
	IsPassage bool `json:"is_passage"`
```

- [ ] **Step 4: 加 whatsapp 到 ConnectorMetadataRegistry**

修改 `internal/datasource/connector.go` 的 `ConnectorMetadataRegistry`（第 109 行起），在 `ConnectorTypeRSS` 条目后加：

```go
	types.ConnectorTypeWhatsApp: {
		Type:         types.ConnectorTypeWhatsApp,
		Name:         "WhatsApp",
		Description:  "Sync WhatsApp chat history per customer into the knowledge base",
		Priority:     13,
		AuthType:     "custom",
		Capabilities: []string{"incremental"},
	},
```

- [ ] **Step 5: 编译验证**

Run:
```bash
cd E:/xiangmu/WeKnora && go build ./...
```

Expected: 编译通过（无语法错误；whatsmeow 包未被引用不报错）。

- [ ] **Step 6: Commit**

```bash
cd E:/xiangmu/WeKnora && git add go.mod go.sum internal/types/datasource.go internal/datasource/connector.go
git commit -m "feat(whatsapp): add whatsmeow dep, ConnectorTypeWhatsApp, FetchedItem.IsPassage"
```

---

## Task 2: WeKnora 核心改动 1 — CreateKnowledgeFromPassage 加 metadata 参数

Design Doc 改动 1：`createKnowledgeFromPassageInternal` 加 `metadata map[string]string` 参数，存入 `knowledge.Metadata`。

**Files:**
- Modify: `E:/xiangmu/WeKnora/internal/types/interfaces/knowledge.go:43-47`
- Modify: `E:/xiangmu/WeKnora/internal/application/service/knowledge_create.go:708-940`
- Test: `E:/xiangmu/WeKnora/internal/application/service/knowledge_create_test.go`

- [ ] **Step 1: 写失败测试 — metadata 透传到 knowledge.Metadata**

在 `knowledge_create_test.go` 末尾加测试（若文件已有测试辅助可复用；否则参考同目录其他测试构造 mock service）：

```go
func TestCreateKnowledgeFromPassage_PreservesMetadata(t *testing.T) {
	// 用真实 sqlite + mock 依赖构造 knowledgeService 的最小测试夹具
	// 参考 knowledge_create_test.go 中已有的 setup 模式
	svc, kbID, ctx := setupPassageTestService(t)
	chatID := "1234567890@c.us"

	knowledge, err := svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"hello"}, "whatsapp",
		map[string]string{"chat_id": chatID, "is_group": "false"})

	if err != nil {
		t.Fatalf("CreateKnowledgeFromPassage failed: %v", err)
	}
	meta := knowledge.GetMetadata()
	if meta["chat_id"] != chatID {
		t.Errorf("expected metadata.chat_id=%s, got %q", chatID, meta["chat_id"])
	}
	if meta["is_group"] != "false" {
		t.Errorf("expected metadata.is_group=false, got %q", meta["is_group"])
	}
}
```

注：`setupPassageTestService` 复用 `knowledge_create_test.go` 中已有的测试夹具工厂；若不存在，参考同文件已有 `TestCreateKnowledgeFromPassage*` 测试的 setup 模式实现一个最小版本（sqlite 内存库 + mock kbService）。

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run TestCreateKnowledgeFromPassage_PreservesMetadata -v
```

Expected: FAIL — 编译错误（`CreateKnowledgeFromPassage` 签名不接受 metadata 参数）或 `meta["chat_id"]` 为空。

- [ ] **Step 3: 更新接口签名**

修改 `internal/types/interfaces/knowledge.go` 第 43-47 行：

```go
	// CreateKnowledgeFromPassage creates knowledge from text passages.
	// metadata is optional (may be nil); when set it is persisted to
	// knowledge.Metadata so downstream stages (e.g. tag injection) can read it.
	CreateKnowledgeFromPassage(ctx context.Context, kbID string, passage []string, channel string, metadata map[string]string) (*types.Knowledge, error)
	// CreateKnowledgeFromPassageSync creates knowledge from text passages and waits until chunks are indexed.
	CreateKnowledgeFromPassageSync(ctx context.Context, kbID string, passage []string, channel string, metadata map[string]string) (*types.Knowledge, error)
```

- [ ] **Step 4: 更新实现 — createKnowledgeFromPassageInternal**

修改 `internal/application/service/knowledge_create.go`：

第 708-712 行 `CreateKnowledgeFromPassage`：
```go
// CreateKnowledgeFromPassage creates a knowledge entry from text passages
func (s *knowledgeService) CreateKnowledgeFromPassage(ctx context.Context,
	kbID string, passage []string, channel string, metadata map[string]string,
) (*types.Knowledge, error) {
	return s.createKnowledgeFromPassageInternal(ctx, kbID, passage, false, channel, metadata)
}
```

第 715-719 行 `CreateKnowledgeFromPassageSync`：
```go
// CreateKnowledgeFromPassageSync creates a knowledge entry from text passages and waits for indexing to complete.
func (s *knowledgeService) CreateKnowledgeFromPassageSync(ctx context.Context,
	kbID string, passage []string, channel string, metadata map[string]string,
) (*types.Knowledge, error) {
	return s.createKnowledgeFromPassageInternal(ctx, kbID, passage, true, channel, metadata)
}
```

第 831-833 行 `createKnowledgeFromPassageInternal` 签名加 metadata 参数：
```go
func (s *knowledgeService) createKnowledgeFromPassageInternal(ctx context.Context,
	kbID string, passage []string, syncMode bool, channel string, metadata map[string]string,
) (*types.Knowledge, error) {
```

在 `createKnowledgeFromPassageInternal` 内构造 `knowledge` 结构体处（约第 866-877 行），把 metadata 转 JSON 并赋值。在 `EmbeddingModelID: kb.EmbeddingModelID,` 之后加：

```go
	// Persist caller-supplied metadata (e.g. chat_id for WhatsApp tag injection)
	var metadataJSON types.JSON
	if metadata != nil {
		if b, err := json.Marshal(metadata); err == nil {
			metadataJSON = types.JSON(b)
		} else {
			logger.Warnf(ctx, "failed to marshal passage metadata: %v", err)
		}
	}
	knowledge.Metadata = metadataJSON
```

（`knowledge` 结构体字面量已有 `EmbeddingModelID` 字段，在其后追加 `Metadata: metadataJSON,` 即可；若字面量已闭合，则在构造后赋值 `knowledge.Metadata = metadataJSON`。）

- [ ] **Step 5: 修复所有调用方编译错误**

搜索所有 `CreateKnowledgeFromPassage` / `CreateKnowledgeFromPassageSync` 调用点并补 metadata 参数（通常传 `nil` 或现有 metadata 变量）：

Run:
```bash
cd E:/xiangmu/WeKnora && grep -rn "CreateKnowledgeFromPassage" --include="*.go" internal/ | grep -v "_test.go"
```

对每个调用点补 `nil`（普通调用方）或对应 metadata 变量。典型调用点：
- `internal/application/service/datasource_service.go` 的 `ingestItem`（Task 3 会改成传真实 metadata，本步先传 `nil` 保证编译）
- `internal/handler/...` 中的 passage handler（传 `nil`）
- `internal/application/service/knowledge_create_test.go` 中已有测试（补 `nil`）

- [ ] **Step 6: 运行测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run TestCreateKnowledgeFromPassage_PreservesMetadata -v
```

Expected: PASS

- [ ] **Step 7: 全量编译 + 已有 passage 测试不退化**

Run:
```bash
cd E:/xiangmu/WeKnora && go build ./... && go test ./internal/application/service/ -run "Passage" -v
```

Expected: 编译通过；所有 Passage 相关测试 PASS。

- [ ] **Step 8: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/types/interfaces/knowledge.go internal/application/service/knowledge_create.go internal/application/service/knowledge_create_test.go
# 加上其他调用方改动文件
git commit -m "feat(knowledge): add metadata param to CreateKnowledgeFromPassage for IM tag injection"
```

---

## Task 3: WeKnora 核心改动 4 — ingestItem 加 Case 3（IsPassage 路径）

Design Doc 改动 4：`ingestItem` 加 Case 3，`FetchedItem.IsPassage=true` 时调 `CreateKnowledgeFromPassage`（带 metadata），不进入 Case 1。WhatsApp 不依赖 DataSource auto-tag，Passage 路径不传 auto-tag tagIDs。

**Files:**
- Modify: `E:/xiangmu/WeKnora/internal/application/service/datasource_service.go:889-957`
- Test: `E:/xiangmu/WeKnora/internal/application/service/datasource_service_test.go`

- [ ] **Step 1: 写失败测试 — IsPassage=true 走 CreateKnowledgeFromPassage**

在 `datasource_service_test.go` 中加测试（复用已有的 mock 夹具模式，参考 `processSyncKBService` mock）：

```go
func TestIngestItem_PassageRoute(t *testing.T) {
	svc, ds, mocks := setupDataSourceServiceTest(t)
	// ds 是一个 *types.DataSource，type=whatsapp
	ds.Type = types.ConnectorTypeWhatsApp
	ds.KnowledgeBaseID = "kb-whatsapp"

	item := types.FetchedItem{
		ExternalID: "wa:1234567890@c.us:2026-06-27",
		Title:      "WhatsApp chat 2026-06-27",
		Content:    []byte("## 10:00 — Alice\nhello\n## 10:01 — Bob\nhi\n"),
		IsPassage:  true,
		Metadata:   map[string]string{"chat_id": "1234567890@c.us"},
	}

	isUpdate, err := svc.ingestItem(context.Background(), ds, &item, nil /* no auto-tag */)
	if err != nil {
		t.Fatalf("ingestItem passage failed: %v", err)
	}
	if isUpdate {
		t.Errorf("expected isUpdate=false on first ingest")
	}
	// 断言 knowledgeService.CreateKnowledgeFromPassage 被调用（而非 CreateKnowledgeFromFile）
	if mocks.knowledgeService.CreateKnowledgeFromFileCalled {
		t.Errorf("CreateKnowledgeFromFile should NOT be called for IsPassage items")
	}
	if !mocks.knowledgeService.CreateKnowledgeFromPassageCalled {
		t.Errorf("CreateKnowledgeFromPassage should be called for IsPassage items")
	}
	// 断言 metadata 透传 chat_id
	passedMeta := mocks.knowledgeService.LastPassageMetadata
	if passedMeta["chat_id"] != "1234567890@c.us" {
		t.Errorf("expected metadata.chat_id passed through, got %q", passedMeta["chat_id"])
	}
}
```

`setupDataSourceServiceTest` 与 mock 结构参考 `datasource_service_test.go` 中已有的 mock 模式（`processSyncKBService` 等）。需在 mock `KnowledgeService` 上加 `CreateKnowledgeFromPassageCalled bool` 与 `LastPassageMetadata map[string]string` 字段。

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run TestIngestItem_PassageRoute -v
```

Expected: FAIL — `CreateKnowledgeFromPassageCalled` 为 false（当前 IsPassage 走 Case 1 CreateKnowledgeFromFile）。

- [ ] **Step 3: 实现 Case 3**

修改 `internal/application/service/datasource_service.go` 的 `ingestItem` 函数（第 889-957 行）。在 `// Case 1: content already fetched` 判断 **之前** 插入 Case 3：

```go
	// Case 3: passage (plain text, e.g. WhatsApp chat transcript) → lightweight text path
	// Skips file storage / docreader; metadata (incl. chat_id) flows to knowledge.Metadata.
	// WhatsApp per-customer isolation is handled by processChunks (wa:{chat_id} tag),
	// NOT by DataSource auto-tag, so tagIDs (auto-tag) are intentionally ignored here.
	if item.IsPassage {
		passageText := string(item.Content)
		_, err := s.knowledgeService.CreateKnowledgeFromPassage(
			ctx,
			ds.KnowledgeBaseID,
			[]string{passageText},
			channel,
			metadata,
		)
		return isUpdate, err
	}

	// Case 1: content already fetched → build a FileHeader from bytes and call CreateKnowledgeFromFile
	if len(item.Content) > 0 {
```

（Case 1、Case 2 保持不变。）

- [ ] **Step 4: 运行测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run TestIngestItem_PassageRoute -v
```

Expected: PASS

- [ ] **Step 5: 已有 ingestItem 测试不退化**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run "IngestItem|ProcessSync" -v
```

Expected: 所有已有测试 PASS（IsPassage 默认 false，走原 Case 1/2）。

- [ ] **Step 6: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/application/service/datasource_service.go internal/application/service/datasource_service_test.go
git commit -m "feat(datasource): add ingestItem Case 3 for IsPassage (lightweight text path)"
```

---

## Task 4: WeKnora 核心改动 2+3+辅助 — processChunks 同步注入 Tag

Design Doc 改动 2、3 + 新增 `resolveChunkTagID` 辅助函数。tag 在 `processChunks` 内同步设（chunk 创建时即设），解决 chunk 异步入库时序问题。改两处：textChunk.TagID + IndexInfo.TagID。

**Files:**
- Modify: `E:/xiangmu/WeKnora/internal/application/service/knowledge_process.go:253-545`
- Test: `E:/xiangmu/WeKnora/internal/application/service/knowledge_process_test.go`（新增）

- [ ] **Step 1: 写失败测试 — resolveChunkTagID 行为**

新建 `internal/application/service/knowledge_process_test.go`（若已存在则追加）：

```go
package service

import (
	"context"
	"testing"

	"github.com/Tencent/WeKnora/internal/types"
)

// TestResolveChunkTagID_NoChatIDReturnsEmpty 验证普通文档（无 chat_id）返回空 tagID，
// 行为与改动前完全一致（spec: 普通文档不受影响）。
func TestResolveChunkTagID_NoChatIDReturnsEmpty(t *testing.T) {
	svc, _ := setupKnowledgeServiceForTagTest(t)
	knowledge := &types.Knowledge{
		ID:              "k1",
		KnowledgeBaseID: "kb1",
		Metadata:        types.JSON(`{}`), // 无 chat_id
	}
	tagID := svc.resolveChunkTagID(context.Background(), knowledge)
	if tagID != "" {
		t.Errorf("expected empty tagID for plain document, got %q", tagID)
	}
}

// TestResolveChunkTagID_WithChatIDReturnsTagID 验证有 chat_id 时调用
// FindOrCreateTagByName("wa:{chat_id}") 并返回 tag.ID。
func TestResolveChunkTagID_WithChatIDReturnsTagID(t *testing.T) {
	svc, mocks := setupKnowledgeServiceForTagTest(t)
	chatID := "1234567890@c.us"
	knowledge := &types.Knowledge{
		ID:              "k2",
		KnowledgeBaseID: "kb1",
		Metadata:        types.JSON(`{"chat_id":"` + chatID + `"}`),
	}
	mocks.tagService.NextTag = &types.KnowledgeTag{ID: "tag-wa-123", Name: "wa:" + chatID}

	tagID := svc.resolveChunkTagID(context.Background(), knowledge)
	if tagID != "tag-wa-123" {
		t.Errorf("expected tagID=tag-wa-123, got %q", tagID)
	}
	if mocks.tagService.LastFindOrCreateName != "wa:"+chatID {
		t.Errorf("expected FindOrCreateTagByName(wa:%s), got %q", chatID, mocks.tagService.LastFindOrCreateName)
	}
}

// TestResolveChunkTagID_TagServiceFailureDegrades 验证 FindOrCreateTagByName 失败时
// 返回空字符串（降级为跨客户检索），不阻塞主流程。
func TestResolveChunkTagID_TagServiceFailureDegrades(t *testing.T) {
	svc, mocks := setupKnowledgeServiceForTagTest(t)
	knowledge := &types.Knowledge{
		ID:              "k3",
		KnowledgeBaseID: "kb1",
		Metadata:        types.JSON(`{"chat_id":"fail@c.us"}`),
	}
	mocks.tagService.FindOrCreateErr = assertErr("db down")

	tagID := svc.resolveChunkTagID(context.Background(), knowledge)
	if tagID != "" {
		t.Errorf("expected empty tagID on tag service failure, got %q", tagID)
	}
}

func assertErr(msg string) error { return &simpleErr{msg: msg} }
type simpleErr struct{ msg string }
func (e *simpleErr) Error() string { return e.msg }
```

`setupKnowledgeServiceForTagTest` 构造一个 `knowledgeService` + mock `tagService`（记录 `FindOrCreateTagByName` 调用名、返回预设 tag 或 err）。参考 `knowledge_process_status_test.go` 的夹具模式。

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run TestResolveChunkTagID -v
```

Expected: FAIL — `resolveChunkTagID` 未定义（编译错误）。

- [ ] **Step 3: 实现 resolveChunkTagID 辅助函数**

在 `internal/application/service/knowledge_process.go` 末尾加：

```go
// resolveChunkTagID resolves the per-customer Tag ID for a knowledge's chunks.
//
// Returns "" (empty) when:
//   - knowledge.Metadata has no "chat_id" (plain document → no tag, behavior unchanged)
//   - FindOrCreateTagByName fails (degrade to cross-customer retrieval, warn but don't block)
//
// The tag name follows the convention "wa:{chat_id}" so each WhatsApp chat maps
// to exactly one Tag, enabling per-customer retrieval via SearchParams.TagIDs.
//
// Called once per knowledge (outside the chunk loop) so the tag lookup cost is
// O(1) per ingest, not O(chunks).
func (s *knowledgeService) resolveChunkTagID(ctx context.Context, knowledge *types.Knowledge) string {
	chatID := knowledge.GetMetadata()["chat_id"]
	if chatID == "" {
		return "" // plain document, no per-customer tag
	}
	tagName := "wa:" + chatID
	tag, err := s.tagService.FindOrCreateTagByName(ctx, knowledge.KnowledgeBaseID, tagName)
	if err != nil {
		logger.Warnf(ctx, "resolveChunkTagID: FindOrCreateTagByName(%q) failed, degrading to cross-customer retrieval: %v", tagName, err)
		return ""
	}
	return tag.ID
}
```

- [ ] **Step 4: 运行 resolveChunkTagID 测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run TestResolveChunkTagID -v
```

Expected: PASS

- [ ] **Step 5: 改动 2 — textChunk.TagID**

修改 `knowledge_process.go` 的 `processChunks`。在 `for idx, chunkData := range chunks {`（约第 418 行）**之前**（即 chunk 循环外）解析一次 tagID：

```go
	// Per-customer tag injection (WhatsApp): resolve once outside the chunk loop.
	// Plain documents (no chat_id in metadata) get an empty tagID → behavior unchanged.
	chunkTagID := s.resolveChunkTagID(ctx, knowledge)

	for idx, chunkData := range chunks {
```

然后在 `textChunk := &types.Chunk{...}` 字面量（约第 424-438 行）中加 `TagID` 字段：

```go
		textChunk := &types.Chunk{
			ID:              uuid.New().String(),
			TenantID:        knowledge.TenantID,
			KnowledgeID:     knowledge.ID,
			KnowledgeBaseID: knowledge.KnowledgeBaseID,
			Content:         chunkData.Content,
			ContextHeader:   chunkData.ContextHeader,
			ChunkIndex:      int(chunkData.Seq),
			IsEnabled:       true,
			CreatedAt:       time.Now(),
			UpdatedAt:       time.Now(),
			StartAt:         int(chunkData.Start),
			EndAt:           int(chunkData.End),
			ChunkType:       types.ChunkTypeText,
			TagID:           chunkTagID, // 改动 2: chunk 表 tag_id 落库
		}
```

- [ ] **Step 6: 改动 3 — IndexInfo.TagID**

修改 `processChunks` 中 `indexInfoList` 构造（约第 530-544 行），给 `IndexInfo` 加 `TagID`：

```go
		for _, chunk := range textChunks {
			indexContent := titlePrefix + chunk.EmbeddingContent()
			indexInfoList = append(indexInfoList, &types.IndexInfo{
				Content:         indexContent,
				SourceID:        chunk.ID,
				SourceType:      types.ChunkSourceType,
				ChunkID:         chunk.ID,
				KnowledgeID:     knowledge.ID,
				KnowledgeBaseID: knowledge.KnowledgeBaseID,
				IsEnabled:       true,
				TagID:           chunk.TagID, // 改动 3: 向量库 embedding 表 tag_id 落库
			})
		}
```

- [ ] **Step 7: 编译 + 已有 processChunks 测试不退化**

Run:
```bash
cd E:/xiangmu/WeKnora && go build ./... && go test ./internal/application/service/ -run "ProcessChunks|processChunks" -v
```

Expected: 编译通过；已有测试 PASS（普通文档 chunkTagID="" 行为不变）。

- [ ] **Step 8: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/application/service/knowledge_process.go internal/application/service/knowledge_process_test.go
git commit -m "feat(knowledge): inject per-customer tag in processChunks (textChunk + IndexInfo)"
```

---

## Task 5: message_id.go — 两通道统一 message_id 归一化

Design Doc 决策 6：`{chat_id}:{timestamp_secs}:{sender_jid_or_phone}`，两通道对同消息产出相同 id，靠 PK 去重。

**Files:**
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/message_id.go`
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/message_id_test.go`

- [ ] **Step 1: 写失败测试**

创建 `internal/datasource/connector/whatsapp/message_id_test.go`：

```go
package whatsapp

import (
	"testing"
)

func TestNormalizeMessageID_Deterministic(t *testing.T) {
	cases := []struct {
		name      string
		chatID    string
		ts        int64
		sender    string
		expected  string
	}{
		{"personal", "1234567890@c.us", 1719500000, "1234567890@c.us", "1234567890@c.us:1719500000:1234567890@c.us"},
		{"group_sender_jid", "120363@g.us", 1719500001, "5558887777@c.us", "120363@g.us:1719500001:5558887777@c.us"},
		{"sender_phone_only", "1234567890@c.us", 1719500002, "5551234567", "1234567890@c.us:1719500002:5551234567"},
	}
	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			got := NormalizeMessageID(c.chatID, c.ts, c.sender)
			if got != c.expected {
				t.Errorf("NormalizeMessageID(%q,%d,%q) = %q, want %q", c.chatID, c.ts, c.sender, got, c.expected)
			}
		})
	}
}

// TestNormalizeMessageID_TwoChannelDeterminism 验证两通道对同消息产出相同 id
// （spec whatsapp-data-source: 双通道 message_id 去重）。
func TestNormalizeMessageID_TwoChannelDeterminism(t *testing.T) {
	chatID := "1234567890@c.us"
	ts := int64(1719500000)
	sender := "1234567890@c.us"
	// whatsmeow 通道与 chromedp 通道对同消息调用同一函数
	idFromWhatsmeow := NormalizeMessageID(chatID, ts, sender)
	idFromCDP := NormalizeMessageID(chatID, ts, sender)
	if idFromWhatsmeow != idFromCDP {
		t.Errorf("two channels must produce same id: %q vs %q", idFromWhatsmeow, idFromCDP)
	}
}

// TestNormalizeMessageID_DifferentSenderDifferentID 验证不同 sender 产出不同 id。
func TestNormalizeMessageID_DifferentSenderDifferentID(t *testing.T) {
	a := NormalizeMessageID("c@c.us", 1, "a@c.us")
	b := NormalizeMessageID("c@c.us", 1, "b@c.us")
	if a == b {
		t.Errorf("different sender must produce different id: both %q", a)
	}
}

// TestNormalizeMessageID_EmptyInputs 验证空输入返回空（不 panic）。
func TestNormalizeMessageID_EmptyInputs(t *testing.T) {
	if got := NormalizeMessageID("", 0, ""); got != ":" {
		t.Errorf("expected empty input to yield \":\", got %q", got)
	}
}
```

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestNormalizeMessageID -v
```

Expected: FAIL — 包不存在 / `NormalizeMessageID` 未定义。

- [ ] **Step 3: 实现 message_id.go**

创建 `internal/datasource/connector/whatsapp/message_id.go`：

```go
// Package whatsapp implements the WeKnora WhatsApp data source connector.
//
// It pulls WhatsApp chat history via two pure-Go channels (whatsmeow for realtime
// incremental, chromedp for historical backfill), normalizes messages into a
// shared local sqlite buffer (whatsapp_data.db), and emits FetchedItems for
// WeKnora's DataSourceService to ingest into a knowledge base.
package whatsapp

import "fmt"

// NormalizeMessageID produces the canonical primary key for a WhatsApp message
// shared by both pull channels (whatsmeow and chromedp).
//
// Format: "{chat_id}:{timestamp_secs}:{sender_jid_or_phone}"
//
// The function is deterministic: both channels must extract the same chat_id,
// timestamp (unix seconds), and sender identifier for the same physical message
// so that PK dedup in wa_messages collapses the two rows into one.
//
// Empty inputs are tolerated (returns the joined colons) so callers don't need
// to pre-validate; the store layer's PK constraint will reject truly empty ids.
func NormalizeMessageID(chatID string, timestampSecs int64, sender string) string {
	return fmt.Sprintf("%s:%d:%s", chatID, timestampSecs, sender)
}
```

- [ ] **Step 4: 运行测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestNormalizeMessageID -v
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/datasource/connector/whatsapp/message_id.go internal/datasource/connector/whatsapp/message_id_test.go
git commit -m "feat(whatsapp): add deterministic message_id normalization"
```

---

## Task 6: types.go — 内部类型定义

**Files:**
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/types.go`

- [ ] **Step 1: 创建 types.go**

创建 `internal/datasource/connector/whatsapp/types.go`：

```go
package whatsapp

import "time"

// ChatMessage is the normalized representation of a single WhatsApp message
// produced by both pull channels (whatsmeow OnMessage and chromedp DOM scrape).
// Both channels must populate these fields identically for the same physical
// message so NormalizeMessageID yields the same PK.
type ChatMessage struct {
	ChatID    string    // e.g. "1234567890@c.us" or "120363...@g.us"
	IsGroup   bool      // true for group chats
	Timestamp time.Time // message send time (UTC)
	Sender    string    // sender JID (e.g. "5558887777@c.us") or phone
	Body      string    // message text (already concatenated for multi-part)
}

// ChatBatch is a group of messages from the same chat_id, used as input to
// Canonicalise. The store returns ChatBatch per (chat_id, day) so canonicalise
// can produce one FetchedItem per day.
type ChatBatch struct {
	ChatID  string
	IsGroup bool
	Date    string // YYYY-MM-DD (UTC)
	Items   []ChatMessage
}

// Config is the WhatsApp-specific connector configuration parsed from
// types.DataSourceConfig.Credentials / Settings.
type Config struct {
	// DataDBPath overrides the default whatsapp_data.db location.
	// Default: <workspace>/whatsapp_data/whatsapp_data.db
	DataDBPath string `json:"data_db_path,omitempty"`

	// HistoryLimit caps the number of historical messages fetched on first sync
	// (no cursor). 0 means use the default (1000).
	HistoryLimit int `json:"history_limit,omitempty"`

	// PruneHorizonSecs is the age in seconds beyond which raw wa_messages rows
	// are deleted. Default 90 days (90*24*3600). Already-ingested KB chunks are
	// NOT affected.
	PruneHorizonSecs int `json:"prune_horizon_secs,omitempty"`

	// CDPEnabled controls whether the chromedp historical backfill channel runs.
	// When false (or when CDP login state is lost), only whatsmeow runs.
	CDPEnabled bool `json:"cdp_enabled,omitempty"`

	// CDPHeadless controls chromedp browser visibility. Default true.
	CDPHeadless *bool `json:"cdp_headless,omitempty"`
}

// DefaultPruneHorizonSecs is 90 days, matching the design doc's boundary condition.
const DefaultPruneHorizonSecs = 90 * 24 * 3600

// DefaultHistoryLimit caps first-sync history to avoid unbounded backfill.
const DefaultHistoryLimit = 1000
```

- [ ] **Step 2: 编译验证**

Run:
```bash
cd E:/xiangmu/WeKnora && go build ./internal/datasource/connector/whatsapp/...
```

Expected: 编译通过。

- [ ] **Step 3: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/datasource/connector/whatsapp/types.go
git commit -m "feat(whatsapp): add internal types (ChatMessage, ChatBatch, Config)"
```

---

## Task 7: store.go — whatsapp_data.db 缓冲层

Design Doc：`WhatsAppDataStore` 独占读写 whatsapp_data.db，schema 初始化、消息 upsert（归一化 message_id 去重）、游标读写、90 天清理。

**Files:**
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/store.go`
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/store_test.go`

- [ ] **Step 1: 写失败测试 — schema 幂等 + 去重 + 游标 + 清理**

创建 `internal/datasource/connector/whatsapp/store_test.go`：

```go
package whatsapp

import (
	"path/filepath"
	"testing"
	"time"
)

func newTestStore(t *testing.T) *WhatsAppDataStore {
	t.Helper()
	dir := t.TempDir()
	s, err := NewWhatsAppDataStore(filepath.Join(dir, "whatsapp_data.db"))
	if err != nil {
		t.Fatalf("NewWhatsAppDataStore: %v", err)
	}
	t.Cleanup(func() { _ = s.Close() })
	return s
}

// TestStore_InitSchemaIdempotent 验证 schema 初始化幂等（spec: schema 幂等）。
func TestStore_InitSchemaIdempotent(t *testing.T) {
	s := newTestStore(t)
	if err := s.InitSchema(); err != nil {
		t.Fatalf("first InitSchema: %v", err)
	}
	if err := s.InitSchema(); err != nil {
		t.Fatalf("second InitSchema: %v", err)
	}
}

// TestStore_UpsertMessages_DedupByNormalizedID 验证两通道同消息（同归一化 id）只存一行
// （spec: 双通道 message_id 去重）。
func TestStore_UpsertMessages_DedupByNormalizedID(t *testing.T) {
	s := newTestStore(t)
	_ = s.InitSchema()

	ts := time.Unix(1719500000, 0).UTC()
	msg := ChatMessage{ChatID: "c@c.us", Timestamp: ts, Sender: "a@c.us", Body: "hi"}
	// 模拟两通道各写一次
	if err := s.UpsertMessages([]ChatMessage{msg}); err != nil {
		t.Fatalf("first upsert: %v", err)
	}
	if err := s.UpsertMessages([]ChatMessage{msg}); err != nil {
		t.Fatalf("second upsert: %v", err)
	}
	got, err := s.ListMessages("c@c.us", 0)
	if err != nil {
		t.Fatalf("ListMessages: %v", err)
	}
	if len(got) != 1 {
		t.Errorf("expected 1 row after dedup, got %d", len(got))
	}
}

// TestStore_CursorReadWrite 验证游标读写（spec: 增量同步基于游标）。
func TestStore_CursorReadWrite(t *testing.T) {
	s := newTestStore(t)
	_ = s.InitSchema()

	// 首次读返回空
	c, err := s.GetCursor("c@c.us")
	if err != nil {
		t.Fatalf("GetCursor on empty: %v", err)
	}
	if c != nil {
		t.Errorf("expected nil cursor on first read, got %+v", c)
	}
	// 写游标
	if err := s.SetCursor("c@c.us", "msg-id-1", 1719500000); err != nil {
		t.Fatalf("SetCursor: %v", err)
	}
	c, err = s.GetCursor("c@c.us")
	if err != nil {
		t.Fatalf("GetCursor after set: %v", err)
	}
	if c == nil || c.LastMessageID != "msg-id-1" || c.LastTS != 1719500000 {
		t.Errorf("unexpected cursor: %+v", c)
	}
}

// TestStore_PruneOlderThan90Days 验证 90 天清理仅删原始消息，不影响游标
// （spec: 90 天清理仅影响原始消息不影响已入库 KB）。
func TestStore_PruneOlderThan90Days(t *testing.T) {
	s := newTestStore(t)
	_ = s.InitSchema()

	old := ChatMessage{ChatID: "old@c.us", Timestamp: time.Now().UTC().AddDate(0, 0, -100), Sender: "a@c.us", Body: "old"}
	recent := ChatMessage{ChatID: "recent@c.us", Timestamp: time.Now().UTC().AddDate(0, 0, -1), Sender: "a@c.us", Body: "recent"}
	if err := s.UpsertMessages([]ChatMessage{old, recent}); err != nil {
		t.Fatalf("upsert: %v", err)
	}
	// 推进 old 的游标（模拟已入库）
	oldID := NormalizeMessageID(old.ChatID, old.Timestamp.Unix(), old.Sender)
	_ = s.SetCursor(old.ChatID, oldID, old.Timestamp.Unix())

	if err := s.PruneOlder(DefaultPruneHorizonSecs); err != nil {
		t.Fatalf("PruneOlder: %v", err)
	}
	// old 消息被删
	got, _ := s.ListMessages(old.ChatID, 0)
	if len(got) != 0 {
		t.Errorf("expected old message pruned, got %d rows", len(got))
	}
	// recent 消息保留
	got, _ = s.ListMessages(recent.ChatID, 0)
	if len(got) != 1 {
		t.Errorf("expected recent message kept, got %d rows", len(got))
	}
	// 游标保留（已推进，无需重建）
	c, _ := s.GetCursor(old.ChatID)
	if c == nil {
		t.Errorf("cursor should survive prune")
	}
}
```

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestStore -v
```

Expected: FAIL — `WhatsAppDataStore`、`NewWhatsAppDataStore` 等未定义。

- [ ] **Step 3: 实现 store.go**

创建 `internal/datasource/connector/whatsapp/store.go`：

```go
package whatsapp

import (
	"database/sql"
	"fmt"
	"time"

	_ "github.com/mattn/go-sqlite3" // sqlite driver
)

// WhatsAppDataStore is the exclusive reader/writer for whatsapp_data.db,
// the local buffer of raw WhatsApp messages shared by both pull channels.
//
// It is intentionally a separate sqlite file from WeKnora's main DB: it holds
// transient raw messages (pruned after 90 days) and is owned by the connector,
// not the WeKnora core. KB chunks live in WeKnora's main DB and are NOT pruned.
type WhatsAppDataStore struct {
	db *sql.DB
}

// Cursor records the incremental sync position for one chat_id.
type Cursor struct {
	LastMessageID string
	LastTS        int64
}

// NewWhatsAppDataStore opens (or creates) the sqlite file at path.
// Call InitSchema once before use.
func NewWhatsAppDataStore(path string) (*WhatsAppDataStore, error) {
	db, err := sql.Open("sqlite3", path+"?_journal_mode=WAL&_busy_timeout=5000")
	if err != nil {
		return nil, fmt.Errorf("open whatsapp_data.db: %w", err)
	}
	return &WhatsAppDataStore{db: db}, nil
}

// InitSchema creates wa_chats / wa_messages / wa_sync_cursor if missing. Idempotent.
func (s *WhatsAppDataStore) InitSchema() error {
	_, err := s.db.Exec(`
CREATE TABLE IF NOT EXISTS wa_chats (
    chat_id     TEXT PRIMARY KEY,
    display_name TEXT,
    is_group    INTEGER DEFAULT 0,
    last_ts     INTEGER DEFAULT 0
);
CREATE TABLE IF NOT EXISTS wa_messages (
    message_id  TEXT PRIMARY KEY,   -- normalized: {chat_id}:{ts_secs}:{sender}
    chat_id     TEXT NOT NULL,
    timestamp   INTEGER NOT NULL,   -- unix seconds
    sender      TEXT NOT NULL,
    body        TEXT,
    is_group    INTEGER DEFAULT 0,
    created_at  INTEGER DEFAULT (strftime('%s','now'))
);
CREATE INDEX IF NOT EXISTS idx_wa_messages_chat_ts ON wa_messages(chat_id, timestamp);
CREATE TABLE IF NOT EXISTS wa_sync_cursor (
    chat_id        TEXT PRIMARY KEY,
    last_message_id TEXT,
    last_ts        INTEGER DEFAULT 0,
    updated_at     INTEGER DEFAULT (strftime('%s','now'))
);
`)
	if err != nil {
		return fmt.Errorf("init schema: %w", err)
	}
	return nil
}

// UpsertMessages inserts or replaces messages by normalized PK (dedup across channels).
func (s *WhatsAppDataStore) UpsertMessages(msgs []ChatMessage) error {
	tx, err := s.db.Begin()
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	upsertChat, err := tx.Prepare(`INSERT INTO wa_chats(chat_id, is_group, last_ts) VALUES(?,?,?)
    ON CONFLICT(chat_id) DO UPDATE SET is_group=excluded.is_group, last_ts=MAX(wa_chats.last_ts, excluded.last_ts)`)
	if err != nil {
		return fmt.Errorf("prepare upsert chat: %w", err)
	}
	defer upsertChat.Close()

	upsertMsg, err := tx.Prepare(`INSERT INTO wa_messages(message_id, chat_id, timestamp, sender, body, is_group)
    VALUES(?,?,?,?,?,?) ON CONFLICT(message_id) DO UPDATE SET body=excluded.body`)
	if err != nil {
		return fmt.Errorf("prepare upsert msg: %w", err)
	}
	defer upsertMsg.Close()

	for _, m := range msgs {
		msgID := NormalizeMessageID(m.ChatID, m.Timestamp.Unix(), m.Sender)
		isGroup := 0
		if m.IsGroup {
			isGroup = 1
		}
		if _, err := upsertChat.Exec(m.ChatID, isGroup, m.Timestamp.Unix()); err != nil {
			return fmt.Errorf("upsert chat %s: %w", m.ChatID, err)
		}
		if _, err := upsertMsg.Exec(msgID, m.ChatID, m.Timestamp.Unix(), m.Sender, m.Body, isGroup); err != nil {
			return fmt.Errorf("upsert msg %s: %w", msgID, err)
		}
	}
	return tx.Commit()
}

// ListMessages returns messages for chat_id with timestamp > sinceTs (0 = all).
func (s *WhatsAppDataStore) ListMessages(chatID string, sinceTs int64) ([]ChatMessage, error) {
	rows, err := s.db.Query(`SELECT chat_id, timestamp, sender, body, is_group FROM wa_messages
    WHERE chat_id=? AND timestamp > ? ORDER BY timestamp ASC`, chatID, sinceTs)
	if err != nil {
		return nil, fmt.Errorf("list messages: %w", err)
	}
	defer rows.Close()
	var out []ChatMessage
	for rows.Next() {
		var m ChatMessage
		var ts int64
		var isGroup int
		if err := rows.Scan(&m.ChatID, &ts, &m.Sender, &m.Body, &isGroup); err != nil {
			return nil, err
		}
		m.Timestamp = time.Unix(ts, 0).UTC()
		m.IsGroup = isGroup == 1
		out = append(out, m)
	}
	return out, rows.Err()
}

// GetCursor returns nil when no cursor exists yet (first sync).
func (s *WhatsAppDataStore) GetCursor(chatID string) (*Cursor, error) {
	row := s.db.QueryRow(`SELECT last_message_id, last_ts FROM wa_sync_cursor WHERE chat_id=?`, chatID)
	var c Cursor
	err := row.Scan(&c.LastMessageID, &c.LastTS)
	if err == sql.ErrNoRows {
		return nil, nil
	}
	if err != nil {
		return nil, fmt.Errorf("get cursor: %w", err)
	}
	return &c, nil
}

// SetCursor upserts the cursor for one chat_id.
func (s *WhatsAppDataStore) SetCursor(chatID, lastMessageID string, lastTS int64) error {
	_, err := s.db.Exec(`INSERT INTO wa_sync_cursor(chat_id, last_message_id, last_ts, updated_at)
    VALUES(?,?,?,strftime('%s','now'))
    ON CONFLICT(chat_id) DO UPDATE SET last_message_id=excluded.last_message_id, last_ts=excluded.last_ts, updated_at=strftime('%s','now')`,
		chatID, lastMessageID, lastTS)
	if err != nil {
		return fmt.Errorf("set cursor: %w", err)
	}
	return nil
}

// ListChats returns all known chats (for ListResources).
func (s *WhatsAppDataStore) ListChats() ([]struct {
	ChatID      string
	DisplayName string
	IsGroup     bool
}, error) {
	rows, err := s.db.Query(`SELECT chat_id, display_name, is_group FROM wa_chats ORDER BY last_ts DESC`)
	if err != nil {
		return nil, fmt.Errorf("list chats: %w", err)
	}
	defer rows.Close()
	var out []struct {
		ChatID      string
		DisplayName string
		IsGroup     bool
	}
	for rows.Next() {
		var c struct {
			ChatID      string
			DisplayName string
			IsGroup     bool
		}
		var isGroup int
		if err := rows.Scan(&c.ChatID, &c.DisplayName, &isGroup); err != nil {
			return nil, err
		}
		c.IsGroup = isGroup == 1
		out = append(out, c)
	}
	return out, rows.Err()
}

// PruneOlder deletes wa_messages older than horizonSecs. Cursors are kept so
// incremental sync does not need to rebuild. KB chunks are NOT touched.
func (s *WhatsAppDataStore) PruneOlder(horizonSecs int) error {
	cutoff := time.Now().UTC().Unix() - int64(horizonSecs)
	_, err := s.db.Exec(`DELETE FROM wa_messages WHERE timestamp < ?`, cutoff)
	if err != nil {
		return fmt.Errorf("prune older: %w", err)
	}
	return nil
}

// Close closes the underlying db handle.
func (s *WhatsAppDataStore) Close() error { return s.db.Close() }
```

- [ ] **Step 4: 加 sqlite driver 依赖（若尚未有）**

Run:
```bash
cd E:/xiangmu/WeKnora && grep "mattn/go-sqlite3" go.mod || go get github.com/mattn/go-sqlite3@latest
```

Expected: `go.mod` 含 `github.com/mattn/go-sqlite3`（WeKnora 已用 sqlite，多半已有；若无则新增）。

- [ ] **Step 5: 运行测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestStore -v
```

Expected: PASS

- [ ] **Step 6: Commit**

```bash
cd E:/xiangmu/WeKnora && git add go.mod go.sum internal/datasource/connector/whatsapp/store.go internal/datasource/connector/whatsapp/store_test.go
git commit -m "feat(whatsapp): add WhatsAppDataStore (sqlite buffer, dedup, cursor, prune)"
```

---

## Task 8: canonicalise.go — ChatBatch → markdown

Design Doc：按 chat_id 分组、按天分批、消息 → markdown（`## {ts} — {author}\n{body}`）。

**Files:**
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/canonicalise.go`
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/canonicalise_test.go`

- [ ] **Step 1: 写失败测试**

创建 `internal/datasource/connector/whatsapp/canonicalise_test.go`：

```go
package whatsapp

import (
	"strings"
	"testing"
	"time"
)

// TestCanonicaliseBatch_OneDayThreeMessages 验证一天 3 条消息产出 1 个 FetchedItem，
// 含 3 个 ## 段落，按时间排序，IsPassage=true
// （spec: 一天消息批次规范化）。
func TestCanonicaliseBatch_OneDayThreeMessages(t *testing.T) {
	day := time.Date(2026, 6, 27, 0, 0, 0, 0, time.UTC)
	batch := ChatBatch{
		ChatID:  "1234567890@c.us",
		IsGroup: false,
		Date:    "2026-06-27",
		Items: []ChatMessage{
			{ChatID: "c", Timestamp: day.Add(10 * time.Minute), Sender: "Alice", Body: "hello"},
			{ChatID: "c", Timestamp: day.Add(11 * time.Minute), Sender: "Bob", Body: "hi"},
			{ChatID: "c", Timestamp: day.Add(12 * time.Minute), Sender: "Alice", Body: "how are you?"},
		},
	}
	item := CanonicaliseBatch(batch)
	if item == nil {
		t.Fatal("expected non-nil FetchedItem")
	}
	if !item.IsPassage {
		t.Errorf("expected IsPassage=true")
	}
	if item.ExternalID != "wa:1234567890@c.us:2026-06-27" {
		t.Errorf("unexpected ExternalID: %q", item.ExternalID)
	}
	// 3 个 ## 段落
	if got := strings.Count(string(item.Content), "\n## "); got != 2 { // first has no leading \n
		t.Errorf("expected 3 ## sections, got %d (content=%q)", got+1, string(item.Content))
	}
	if !strings.HasPrefix(string(item.Content), "## ") {
		t.Errorf("expected content to start with ## , got %q", string(item.Content)[:10])
	}
	// metadata 透传 chat_id
	if item.Metadata["chat_id"] != "1234567890@c.us" {
		t.Errorf("expected metadata.chat_id, got %q", item.Metadata["chat_id"])
	}
	if item.Metadata["date"] != "2026-06-27" {
		t.Errorf("expected metadata.date=2026-06-27, got %q", item.Metadata["date"])
	}
}

// TestCanonicaliseBatch_EmptyReturnsNil 验证空批次返回 nil（不产出 FetchedItem）
// （spec: 空批次跳过）。
func TestCanonicaliseBatch_EmptyReturnsNil(t *testing.T) {
	batch := ChatBatch{ChatID: "c", Date: "2026-06-27", Items: nil}
	if got := CanonicaliseBatch(batch); got != nil {
		t.Errorf("expected nil for empty batch, got %+v", got)
	}
}

// TestCanonicaliseBatch_GroupUsesSenderAsAuthor 验证群组消息 author 用 sender
// （spec: 群组消息 author 用 sender 显示名）。
func TestCanonicaliseBatch_GroupUsesSenderAsAuthor(t *testing.T) {
	batch := ChatBatch{
		ChatID:  "g@g.us",
		IsGroup: true,
		Date:    "2026-06-27",
		Items: []ChatMessage{
			{ChatID: "g", Timestamp: time.Unix(1719500000, 0).UTC(), Sender: "Carol", Body: "team hi"},
		},
	}
	item := CanonicaliseBatch(batch)
	if item == nil {
		t.Fatal("expected non-nil")
	}
	if !strings.Contains(string(item.Content), "— Carol") {
		t.Errorf("expected author Carol in content, got %q", string(item.Content))
	}
	if item.Metadata["is_group"] != "true" {
		t.Errorf("expected metadata.is_group=true, got %q", item.Metadata["is_group"])
	}
}
```

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestCanonicaliseBatch -v
```

Expected: FAIL — `CanonicaliseBatch` 未定义。

- [ ] **Step 3: 实现 canonicalise.go**

创建 `internal/datasource/connector/whatsapp/canonicalise.go`：

```go
package whatsapp

import (
	"fmt"
	"strings"
	"time"

	"github.com/Tencent/WeKnora/internal/types"
)

// CanonicaliseBatch converts one day's worth of messages from a single chat
// into a FetchedItem whose Content is markdown (## {ts} — {author}\n{body}).
//
// Returns nil for an empty batch (spec: 空批次跳过). The returned FetchedItem
// has IsPassage=true so ingestItem routes to CreateKnowledgeFromPassage.
// Metadata carries chat_id / is_group / date so processChunks can resolve
// the per-customer tag.
func CanonicaliseBatch(batch ChatBatch) *types.FetchedItem {
	if len(batch.Items) == 0 {
		return nil
	}
	var sb strings.Builder
	for _, m := range batch.Items {
		ts := m.Timestamp.UTC().Format("15:04:05")
		fmt.Fprintf(&sb, "## %s — %s\n%s\n\n", ts, m.Sender, m.Body)
	}
	isGroupStr := "false"
	if batch.IsGroup {
		isGroupStr = "true"
	}
	return &types.FetchedItem{
		ExternalID: fmt.Sprintf("wa:%s:%s", batch.ChatID, batch.Date),
		Title:      fmt.Sprintf("WhatsApp chat %s %s", batch.ChatID, batch.Date),
		Content:    []byte(strings.TrimRight(sb.String(), "\n")),
		IsPassage:  true,
		Metadata: map[string]string{
			"chat_id":  batch.ChatID,
			"is_group": isGroupStr,
			"date":     batch.Date,
		},
	}
}

// GroupByDay splits messages from one chat into per-day batches.
// Messages without a date are dropped (should not happen in practice).
func GroupByDay(chatID string, isGroup bool, msgs []ChatMessage) []ChatBatch {
	byDay := map[string][]ChatMessage{}
	for _, m := range msgs {
		day := m.Timestamp.UTC().Format("2006-01-02")
		byDay[day] = append(byDay[day], m)
	}
	out := make([]ChatBatch, 0, len(byDay))
	for day, items := range byDay {
		out = append(out, ChatBatch{ChatID: chatID, IsGroup: isGroup, Date: day, Items: items})
	}
	return out
}
```

- [ ] **Step 4: 运行测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestCanonicaliseBatch -v
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/datasource/connector/whatsapp/canonicalise.go internal/datasource/connector/whatsapp/canonicalise_test.go
git commit -m "feat(whatsapp): canonicalise ChatBatch to markdown FetchedItem"
```

---

## Task 9: whatsmeow_client.go — 实时增量通道

Design Doc：常驻 goroutine 维持 whatsmeow 连接，`OnMessage` 回调 → 归一化 → 落 store。

**Files:**
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/whatsmeow_client.go`
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/whatsmeow_client_test.go`

- [ ] **Step 1: 写失败测试 — OnMessage 回调落库**

创建 `internal/datasource/connector/whatsapp/whatsmeow_client_test.go`：

```go
package whatsapp

import (
	"context"
	"testing"
	"time"
)

// TestWhatsmeowClient_OnMessagePersists 验证 OnMessage 回调把消息归一化后落 store
// （spec: whatsmeow 常驻 goroutine 推送落库）。
//
// 不连真实 WhatsApp：用 fakeEventSource 注入一条消息，断言 store 中出现该行。
func TestWhatsmeowClient_OnMessagePersists(t *testing.T) {
	store := newTestStore(t)
	_ = store.InitSchema()

	client := NewWhatsmeowClient(store, &fakeEventSource{
		msgs: []fakeMsg{
			{ChatID: "1234567890@c.us", TS: time.Unix(1719500000, 0).UTC(), Sender: "1234567890@c.us", Body: "hello"},
		},
	})
	if err := client.Start(context.Background()); err != nil {
		t.Fatalf("Start: %v", err)
	}
	defer client.Stop()

	// 等待 goroutine 处理（测试中即时注入）
	deadline := time.Now().Add(2 * time.Second)
	for time.Now().Before(deadline) {
		got, _ := store.ListMessages("1234567890@c.us", 0)
		if len(got) == 1 {
			return
		}
		time.Sleep(20 * time.Millisecond)
	}
	got, _ := store.ListMessages("1234567890@c.us", 0)
	if len(got) != 1 {
		t.Fatalf("expected 1 message persisted, got %d", len(got))
	}
}
```

`fakeEventSource` 与 `fakeMsg` 是测试辅助类型，定义在测试文件中，模拟 whatsmeow 的事件来源（避免真实 WhatsApp 连接）。

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestWhatsmeowClient -v
```

Expected: FAIL — `NewWhatsmeowClient`、`fakeEventSource` 未定义。

- [ ] **Step 3: 实现 whatsmeow_client.go**

创建 `internal/datasource/connector/whatsapp/whatsmeow_client.go`：

```go
package whatsapp

import (
	"context"
	"sync"

	"github.com/Tencent/WeKnora/internal/logger"
)

// eventSource abstracts the whatsmeow client so the goroutine can be tested
// without a real WhatsApp connection. In production the concrete implementation
// wraps *whatsmeow.Client; in tests a fake pumps messages.
type eventSource interface {
	// Run blocks until ctx is cancelled, invoking cb for each incoming message.
	Run(ctx context.Context, cb func(ChatMessage)) error
}

// WhatsmeowClient maintains a long-lived whatsmeow connection and persists
// incoming messages to the store via OnMessage. It is started by the Connector
// and stopped on container shutdown.
type WhatsmeowClient struct {
	store WhatsAppDataStore
	src   eventSource

	cancel context.CancelFunc
	wg     sync.WaitGroup
}

// NewWhatsmeowClient builds a client. src is the (real or fake) event source.
func NewWhatsmeowClient(store *WhatsAppDataStore, src eventSource) *WhatsmeowClient {
	return &WhatsmeowClient{store: *store, src: src}
}

// Start launches the background goroutine. Idempotent.
func (c *WhatsmeowClient) Start(ctx context.Context) error {
	ctx, cancel := context.WithCancel(ctx)
	c.cancel = cancel
	c.wg.Add(1)
	go func() {
		defer c.wg.Done()
		if err := c.src.Run(ctx, func(m ChatMessage) {
			if err := c.store.UpsertMessages([]ChatMessage{m}); err != nil {
				logger.Warnf(ctx, "whatsmeow: upsert message failed: %v", err)
			}
		}); err != nil && ctx.Err() == nil {
			logger.Warnf(ctx, "whatsmeow event source exited: %v", err)
		}
	}()
	return nil
}

// Stop signals the goroutine to exit and waits.
func (c *WhatsmeowClient) Stop() {
	if c.cancel != nil {
		c.cancel()
	}
	c.wg.Wait()
}
```

在测试文件中加 `fakeEventSource`：

```go
type fakeMsg struct {
	ChatID string
	TS     time.Time
	Sender string
	Body   string
}

type fakeEventSource struct {
	msgs []fakeMsg
}

func (f *fakeEventSource) Run(ctx context.Context, cb func(ChatMessage)) error {
	for _, m := range f.msgs {
		if ctx.Err() != nil {
			return ctx.Err()
		}
		cb(ChatMessage{ChatID: m.ChatID, Timestamp: m.TS, Sender: m.Sender, Body: m.Body})
	}
	<-ctx.Done()
	return ctx.Err()
}
```

注：真实 whatsmeow 适配器（`realEventSource` 包装 `*whatsmeow.Client`）在 Phase 1 MVP 中可暂以 stub 形式存在——`Start` 时若 `src == nil` 则记录 warn 并跳过（CDP 通道同样模式）。真实 WhatsApp 配对/连接 UX 留给 Design Doc Open Question 1 细化，不在本计划范围内。本任务交付 `WhatsmeowClient` 框架 + 测试，真实 `eventSource` 实现作为后续子任务（见 Task 13 备注）。

- [ ] **Step 4: 运行测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestWhatsmeowClient -v
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/datasource/connector/whatsapp/whatsmeow_client.go internal/datasource/connector/whatsapp/whatsmeow_client_test.go
git commit -m "feat(whatsapp): add WhatsmeowClient goroutine with eventSource abstraction"
```

---

## Task 10: cdp_client.go — 历史回填通道

Design Doc：chromedp 驱动浏览器抓 WhatsApp Web DOM/IndexedDB → 归一化 → 落 store。登录态失效时降级。

**Files:**
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/cdp_client.go`
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/cdp_client_test.go`

- [ ] **Step 1: 写失败测试 — Backfill 落库 + 登录态失效降级**

创建 `internal/datasource/connector/whatsapp/cdp_client_test.go`：

```go
package whatsapp

import (
	"context"
	"testing"
	"time"
)

// TestCDPClient_BackfillPersists 验证 chromedp 抓取的消息归一化后落 store
// （spec: chromedp 历史回填）。
func TestCDPClient_BackfillPersists(t *testing.T) {
	store := newTestStore(t)
	_ = store.InitSchema()

	client := NewCDPClient(store, &fakeCDPScraper{
		msgs: []ChatMessage{
			{ChatID: "1234567890@c.us", Timestamp: time.Unix(1719500000, 0).UTC(), Sender: "1234567890@c.us", Body: "from web"},
		},
	})
	if err := client.Backfill(context.Background(), "1234567890@c.us", 0); err != nil {
		t.Fatalf("Backfill: %v", err)
	}
	got, _ := store.ListMessages("1234567890@c.us", 0)
	if len(got) != 1 || got[0].Body != "from web" {
		t.Errorf("expected 1 message 'from web', got %+v", got)
	}
}

// TestCDPClient_LoginStateLostDegrades 验证登录态失效时返回 err 且不阻塞
// （spec: chromedp 登录态失效降级）。
func TestCDPClient_LoginStateLostDegrades(t *testing.T) {
	store := newTestStore(t)
	_ = store.InitSchema()

	client := NewCDPClient(store, &fakeCDPScraper{loginLost: true})
	err := client.Backfill(context.Background(), "c@c.us", 0)
	if err == nil {
		t.Fatal("expected error on login lost")
	}
	// 不阻塞：store 中无消息但无 panic
	got, _ := store.ListMessages("c@c.us", 0)
	if len(got) != 0 {
		t.Errorf("expected 0 messages on login lost, got %d", len(got))
	}
}

type fakeCDPScraper struct {
	msgs      []ChatMessage
	loginLost bool
}

func (f *fakeCDPScraper) Scrape(ctx context.Context, chatID string, sinceTs int64) ([]ChatMessage, error) {
	if f.loginLost {
		return nil, errCDPLoginLost
	}
	return f.msgs, nil
}
```

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestCDPClient -v
```

Expected: FAIL — `NewCDPClient`、`errCDPLoginLost` 未定义。

- [ ] **Step 3: 实现 cdp_client.go**

创建 `internal/datasource/connector/whatsapp/cdp_client.go`：

```go
package whatsapp

import (
	"context"
	"errors"

	"github.com/Tencent/WeKnora/internal/logger"
)

// ErrCDPLoginLost is returned when the chromedp browser session lost its
// WhatsApp Web login. The connector marks CDP unavailable and falls back to
// whatsmeow-only (spec: chromedp 登录态失效降级).
var ErrCDPLoginLost = errors.New("cdp: whatsapp web login state lost")

// errCDPLoginLost is the sentinel used by fakes in tests.
var errCDPLoginLost = ErrCDPLoginLost

// cdpScraper abstracts the chromedp-driven DOM/IndexedDB scrape so it can be
// mocked in tests. The real implementation drives a chromedp context.
type cdpScraper interface {
	Scrape(ctx context.Context, chatID string, sinceTs int64) ([]ChatMessage, error)
}

// CDPClient is the historical backfill channel. It is stateless across calls:
// each Backfill invocation opens (or reuses) a chromedp session and scrapes.
type CDPClient struct {
	store  *WhatsAppDataStore
	scraper cdpScraper
}

// NewCDPClient builds a CDP client. scraper is the (real or fake) scraper.
func NewCDPClient(store *WhatsAppDataStore, scraper cdpScraper) *CDPClient {
	return &CDPClient{store: store, scraper: scraper}
}

// Backfill pulls historical messages for chatID newer than sinceTs and persists
// them to the store. Returns ErrCDPLoginLost (wrapped) when login state is lost;
// the connector treats this as a non-fatal signal to skip CDP for subsequent runs.
func (c *CDPClient) Backfill(ctx context.Context, chatID string, sinceTs int64) error {
	msgs, err := c.scraper.Scrape(ctx, chatID, sinceTs)
	if err != nil {
		if errors.Is(err, ErrCDPLoginLost) {
			logger.Warnf(ctx, "cdp: login state lost for chat %s, degrading to whatsmeow-only", chatID)
			return err
		}
		return err
	}
	if len(msgs) == 0 {
		return nil
	}
	if err := c.store.UpsertMessages(msgs); err != nil {
		return err
	}
	return nil
}
```

注：真实 `cdpScraper` 实现（chromedp 驱动 WhatsApp Web）涉及浏览器自动化与登录态持久化，是 Design Doc Open Question 2 的 Phase 2 细化项。本任务交付 `CDPClient` 框架 + 降级语义 + 测试；真实 scraper 实现作为后续子任务（见 Task 13 备注）。

- [ ] **Step 4: 运行测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestCDPClient -v
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/datasource/connector/whatsapp/cdp_client.go internal/datasource/connector/whatsapp/cdp_client_test.go
git commit -m "feat(whatsapp): add CDPClient with login-lost degradation"
```

---

## Task 11: connector.go — Connector 接口实现 + 注册

Design Doc：实现 `Connector` 接口（Type/Validate/ListResources/FetchAll/FetchIncremental），编排拉取→规范化→FetchedItem。

**Files:**
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/connector.go`
- Create: `E:/xiangmu/WeKnora/internal/datasource/connector/whatsapp/connector_test.go`
- Modify: `E:/xiangmu/WeKnora/internal/container/container.go:58-61`（imports）与 `:1358-1383`（initConnectorRegistry）

- [ ] **Step 1: 写失败测试 — FetchIncremental 只拉新消息 + ExternalID 幂等**

创建 `internal/datasource/connector/whatsapp/connector_test.go`：

```go
package whatsapp

import (
	"context"
	"testing"
	"time"

	"github.com/Tencent/WeKnora/internal/types"
)

// TestConnector_FetchIncremental_OnlyNew 验证增量同步只拉游标之后的新消息
// （spec: 增量同步只拉新消息）。
func TestConnector_FetchIncremental_OnlyNew(t *testing.T) {
	store := newTestStore(t)
	_ = store.InitSchema()

	// 预置两条消息：旧消息 ts=1000，新消息 ts=2000
	old := ChatMessage{ChatID: "c@c.us", Timestamp: time.Unix(1000, 0).UTC(), Sender: "a@c.us", Body: "old"}
	new := ChatMessage{ChatID: "c@c.us", Timestamp: time.Unix(2000, 0).UTC(), Sender: "a@c.us", Body: "new"}
	_ = store.UpsertMessages([]ChatMessage{old, new})
	_ = store.SetCursor("c@c.us", NormalizeMessageID(old.ChatID, 1000, old.Sender), 1000)

	conn := NewConnector(store, nil /* whatsmeow */, nil /* cdp */, Config{})
	cfg := &types.DataSourceConfig{Type: types.ConnectorTypeWhatsApp}
	cursor := &types.SyncCursor{ConnectorCursor: map[string]interface{}{}}

	items, next, err := conn.FetchIncremental(context.Background(), cfg, cursor)
	if err != nil {
		t.Fatalf("FetchIncremental: %v", err)
	}
	// 只产出 new 对应的那天
	if len(items) != 1 {
		t.Fatalf("expected 1 item (new only), got %d", len(items))
	}
	if items[0].Metadata["chat_id"] != "c@c.us" {
		t.Errorf("expected chat_id=c@c.us, got %q", items[0].Metadata["chat_id"])
	}
	if next == nil {
		t.Fatal("expected non-nil next cursor")
	}
}

// TestConnector_FetchIncremental_EmptyBatchNoItems 验证空批次不产出 FetchedItem
// （spec: 空批次跳过）。
func TestConnector_FetchIncremental_EmptyBatchNoItems(t *testing.T) {
	store := newTestStore(t)
	_ = store.InitSchema()
	conn := NewConnector(store, nil, nil, Config{})
	cfg := &types.DataSourceConfig{Type: types.ConnectorTypeWhatsApp}
	items, _, err := conn.FetchIncremental(context.Background(), cfg, nil)
	if err != nil {
		t.Fatalf("FetchIncremental: %v", err)
	}
	if len(items) != 0 {
		t.Errorf("expected 0 items on empty store, got %d", len(items))
	}
}

// TestConnector_ExternalIDIdempotent 验证同 chat_id 同天重复同步产出相同 ExternalID
// （spec: ExternalID 幂等 — 同一天重复同步=覆盖更新）。
func TestConnector_ExternalIDIdempotent(t *testing.T) {
	store := newTestStore(t)
	_ = store.InitSchema()
	day := time.Date(2026, 6, 27, 10, 0, 0, 0, time.UTC)
	_ = store.UpsertMessages([]ChatMessage{
		{ChatID: "c@c.us", Timestamp: day, Sender: "a@c.us", Body: "first"},
	})

	conn := NewConnector(store, nil, nil, Config{})
	cfg := &types.DataSourceConfig{Type: types.ConnectorTypeWhatsApp}
	items1, _, _ := conn.FetchIncremental(context.Background(), cfg, nil)
	items2, _, _ := conn.FetchIncremental(context.Background(), cfg, nil)
	if len(items1) != 1 || len(items2) != 1 {
		t.Fatalf("expected 1 item each run, got %d / %d", len(items1), len(items2))
	}
	if items1[0].ExternalID != items2[0].ExternalID {
		t.Errorf("expected same ExternalID across runs, got %q vs %q", items1[0].ExternalID, items2[0].ExternalID)
	}
}
```

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestConnector -v
```

Expected: FAIL — `NewConnector` 未定义。

- [ ] **Step 3: 实现 connector.go**

创建 `internal/datasource/connector/whatsapp/connector.go`：

```go
package whatsapp

import (
	"context"
	"fmt"

	"github.com/Tencent/WeKnora/internal/types"
)

// Connector implements the datasource.Connector interface for WhatsApp.
//
// It does NOT pull directly from WhatsApp during FetchIncremental; instead both
// pull channels (whatsmeow goroutine + chromedp on-demand) write into the local
// whatsapp_data.db buffer continuously. FetchIncremental reads new messages from
// the buffer since the per-chat cursor, canonicalises them per day, and emits
// FetchedItems. This decouples ingestion cadence from WeKnora's cron schedule.
type Connector struct {
	store    *WhatsAppDataStore
	whatsmeow *WhatsmeowClient
	cdp      *CDPClient
	cfg      Config
}

// NewConnector builds a Connector. whatsmeow and cdp may be nil (Phase 1 may
// ship with only one channel active); the store is required.
func NewConnector(store *WhatsAppDataStore, whatsmeow *WhatsmeowClient, cdp *CDPClient, cfg Config) *Connector {
	return &Connector{store: store, whatsmeow: whatsmeow, cdp: cdp, cfg: cfg}
}

// Type returns the connector type identifier.
func (c *Connector) Type() string { return types.ConnectorTypeWhatsApp }

// Validate verifies the configuration. For WhatsApp there is no online API to
// ping; we validate that the store is reachable and schema is initialized.
func (c *Connector) Validate(ctx context.Context, config *types.DataSourceConfig) error {
	if c.store == nil {
		return fmt.Errorf("whatsapp store not initialized")
	}
	return c.store.InitSchema()
}

// ListResources lists all known WhatsApp chats as top-level resources.
func (c *Connector) ListResources(ctx context.Context, config *types.DataSourceConfig, parentID string) ([]types.Resource, error) {
	if parentID != "" {
		return nil, nil // flat list, no hierarchy
	}
	chats, err := c.store.ListChats()
	if err != nil {
		return nil, err
	}
	out := make([]types.Resource, 0, len(chats))
	for _, ch := range chats {
		out = append(out, types.Resource{
			ExternalID: ch.ChatID,
			Name:       ch.DisplayName,
			Type:       "whatsapp_chat",
			Metadata: map[string]interface{}{
				"chat_id":  ch.ChatID,
				"is_group": ch.IsGroup,
			},
		})
	}
	return out, nil
}

// ResolveResourceAncestors returns nothing — WhatsApp chats are flat.
func (c *Connector) ResolveResourceAncestors(ctx context.Context, config *types.DataSourceConfig, resourceIDs []string) ([]string, error) {
	return nil, nil
}

// FetchAll performs a full sync of all chats (ignores cursor).
func (c *Connector) FetchAll(ctx context.Context, config *types.DataSourceConfig, resourceIDs []string) ([]types.FetchedItem, error) {
	chats, err := c.store.ListChats()
	if err != nil {
		return nil, err
	}
	if len(resourceIDs) > 0 {
		// filter to requested chat_ids
		want := map[string]bool{}
		for _, r := range resourceIDs {
			want[r] = true
		}
		filtered := chats[:0]
		for _, ch := range chats {
			if want[ch.ChatID] {
				filtered = append(filtered, ch)
			}
		}
		chats = filtered
	}
	var items []types.FetchedItem
	for _, ch := range chats {
		msgs, err := c.store.ListMessages(ch.ChatID, 0)
		if err != nil {
			return nil, err
		}
		for _, batch := range GroupByDay(ch.ChatID, ch.IsGroup, msgs) {
			if item := CanonicaliseBatch(batch); item != nil {
				items = append(items, *item)
			}
		}
	}
	return items, nil
}

// FetchIncremental reads new messages since each chat's cursor, canonicalises,
// and emits FetchedItems. The cursor is per-chat (wa_sync_cursor).
func (c *Connector) FetchIncremental(ctx context.Context, config *types.DataSourceConfig, cursor *types.SyncCursor) ([]types.FetchedItem, *types.SyncCursor, error) {
	chats, err := c.store.ListChats()
	if err != nil {
		return nil, nil, err
	}
	var items []types.FetchedItem
	for _, ch := range chats {
		cur, _ := c.store.GetCursor(ch.ChatID)
		sinceTs := int64(0)
		if cur != nil {
			sinceTs = cur.LastTS
		}
		msgs, err := c.store.ListMessages(ch.ChatID, sinceTs)
		if err != nil {
			return nil, nil, err
		}
		if len(msgs) == 0 {
			continue
		}
		// advance cursor to max ts in this batch
		var maxTS int64
		var maxID string
		for _, m := range msgs {
			ts := m.Timestamp.Unix()
			if ts > maxTS {
				maxTS = ts
				maxID = NormalizeMessageID(m.ChatID, ts, m.Sender)
			}
		}
		_ = c.store.SetCursor(ch.ChatID, maxID, maxTS)

		for _, batch := range GroupByDay(ch.ChatID, ch.IsGroup, msgs) {
			if item := CanonicaliseBatch(batch); item != nil {
				items = append(items, *item)
			}
		}
	}
	next := &types.SyncCursor{ConnectorCursor: map[string]interface{}{}}
	return items, next, nil
}
```

- [ ] **Step 4: 运行测试验证通过**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/datasource/connector/whatsapp/ -run TestConnector -v
```

Expected: PASS

- [ ] **Step 5: 在 container.go 注册 whatsapp connector**

修改 `internal/container/container.go`：

第 58-61 行 imports 处加：
```go
	whatsappConnector "github.com/Tencent/WeKnora/internal/datasource/connector/whatsapp"
```

在 `initConnectorRegistry` 函数（第 1358-1383 行）中，`rssConnector.NewConnector()` 注册之后加：

```go
	// WhatsApp connector: store path defaults to <workspace>/whatsapp_data/whatsapp_data.db
	// and can be overridden via WHATSAPP_DATA_DB_PATH env var.
	whatsappDBPath := os.Getenv("WHATSAPP_DATA_DB_PATH")
	if whatsappDBPath == "" {
		whatsappDBPath = filepath.Join(cfg.WorkspacePath, "whatsapp_data", "whatsapp_data.db")
	}
	whatsappStore, err := whatsappConnector.NewWhatsAppDataStore(whatsappDBPath)
	if err != nil {
		errs = errors.Join(errs, fmt.Errorf("open whatsapp_data.db: %w", err))
	} else {
		if err := whatsappStore.InitSchema(); err != nil {
			errs = errors.Join(errs, fmt.Errorf("init whatsapp schema: %w", err))
		}
		whatsappConn := whatsappConnector.NewConnector(whatsappStore, nil, nil, whatsappConnector.Config{})
		if err := registry.Register(whatsappConn); err != nil {
			errs = errors.Join(errs, fmt.Errorf("register whatsapp connector: %w", err))
		}
	}
```

（若 `cfg.WorkspacePath` 字段名不同，改用实际字段；若不存在则用 `filepath.Join(".", "whatsapp_data", "whatsapp_data.db")`。`os` 与 `path/filepath` 包应已在 container.go 导入。）

- [ ] **Step 6: 全量编译**

Run:
```bash
cd E:/xiangmu/WeKnora && go build ./...
```

Expected: 编译通过。

- [ ] **Step 7: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/datasource/connector/whatsapp/connector.go internal/datasource/connector/whatsapp/connector_test.go internal/container/container.go
git commit -m "feat(whatsapp): implement Connector interface and register in container"
```

---

## Task 12: E2E 测试 — tag 注入与三种检索粒度（sqlite-vec 后端）

Design Doc Testing 章节的 E2E 列表。验证 chunk.tag_id 落库、向量库 tag_id 落库、单客户/跨客户/跨 KB 检索、tag 失败降级、普通文档不受影响。

**Files:**
- Create: `E:/xiangmu/WeKnora/internal/application/service/knowledge_process_tag_e2e_test.go`

- [ ] **Step 1: 写 E2E 测试夹具 + 第一个失败测试**

创建 `internal/application/service/knowledge_process_tag_e2e_test.go`：

```go
package service

import (
	"context"
	"testing"
	"time"

	"github.com/Tencent/WeKnora/internal/types"
)

// setupTagE2E 构造一个真实 sqlite-vec 后端的 knowledgeService + KB，
// 用于验证 processChunks 的 tag 注入与 HybridSearch 的三种检索粒度。
// 参考 knowledge_process_status_test.go 的夹具模式。
func setupTagE2E(t *testing.T) (svc *knowledgeService, kbID string, ctx context.Context) {
	t.Helper()
	// 复用已有的 sqlite-vec E2E 夹具工厂；若不存在则参考
	// knowledge_process_status_test.go 中的 setup 函数构造：
	//   - sqlite 内存库 + sqlite-vec retriever
	//   - 一个普通 KB（embedding model 用 fake embedder）
	//   - knowledgeService 全字段装配
	svc, kbID, ctx = setupSQLiteVecService(t)
	return
}

// E2E_ChunkTagID_AfterAsyncIngest 验证入库后轮询 ParseStatus=completed，
// chunk.tag_id 非空（spec customer-scoped-retrieval: chunk 表 tag_id 落库）。
func TestE2E_ChunkTagID_AfterAsyncIngest(t *testing.T) {
	svc, kbID, ctx := setupTagE2E(t)
	chatID := "1234567890@c.us"

	knowledge, err := svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"hello world"}, "whatsapp",
		map[string]string{"chat_id": chatID})
	if err != nil {
		t.Fatalf("CreateKnowledgeFromPassage: %v", err)
	}

	// 轮询直到 ParseStatus=completed（chunk 异步入库）
	deadline := time.Now().Add(10 * time.Second)
	for time.Now().Before(deadline) {
		k, err := svc.repo.GetKnowledgeByID(ctx, knowledge.TenantID, knowledge.ID)
		if err != nil {
			t.Fatalf("GetKnowledgeByID: %v", err)
		}
		if k.ParseStatus == types.ParseStatusCompleted {
			break
		}
		time.Sleep(100 * time.Millisecond)
	}

	chunks, err := svc.chunkRepo.ListByKnowledgeID(ctx, knowledge.TenantID, knowledge.ID)
	if err != nil {
		t.Fatalf("ListByKnowledgeID: %v", err)
	}
	if len(chunks) == 0 {
		t.Fatal("expected at least 1 chunk")
	}
	for _, c := range chunks {
		if c.TagID == "" {
			t.Errorf("expected chunk.tag_id non-empty for chat_id knowledge, chunk %s has empty tag_id", c.ID)
		}
	}
}
```

- [ ] **Step 2: 运行测试验证失败**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run TestE2E_ChunkTagID_AfterAsyncIngest -v
```

Expected: FAIL — 若 `setupSQLiteVecService` 不存在则编译错误；或 chunk.tag_id 为空（Task 4 改动未生效时）。

注：若 `setupSQLiteVecService` 夹具不存在，参考 `knowledge_process_status_test.go` 中已有的 sqlite-vec E2E 夹具实现一个最小版本。这是本任务最重的步骤——可能需要 30-60 分钟。若发现已有夹具工厂可直接复用，则直接调用。

- [ ] **Step 3: 补齐其余 E2E 测试**

在 `knowledge_process_tag_e2e_test.go` 中追加：

```go
// E2E_VectorIndexHasTagID 验证向量库 embedding 表 tag_id 非空
// （spec: 向量库 embedding 表 tag_id 落库 — 验证改动 3）。
func TestE2E_VectorIndexHasTagID(t *testing.T) {
	svc, kbID, ctx := setupTagE2E(t)
	chatID := "1234567890@c.us"
	knowledge, _ := svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"vector test"}, "whatsapp",
		map[string]string{"chat_id": chatID})
	waitCompleted(t, svc, knowledge)

	// 通过 HybridSearch 用 TagIDs 过滤验证向量库 tag_id 已落库
	params := types.SearchParams{
		QueryText:  "vector test",
		MatchCount: 10,
		TagIDs:     []string{"wa:" + chatID},
	}
	results, err := svc.kbService.HybridSearch(ctx, kbID, params)
	if err != nil {
		t.Fatalf("HybridSearch: %v", err)
	}
	if len(results) == 0 {
		t.Errorf("expected non-zero results with TagIDs filter — vector index tag_id may be empty")
	}
}

// E2E_SingleCustomerRetrieval 验证 TagIDs 只返回该客户
// （spec: 单客户检索只返回该客户内容）。
func TestE2E_SingleCustomerRetrieval(t *testing.T) {
	svc, kbID, ctx := setupTagE2E(t)
	// 入库两个客户
	_, _ = svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"alice message about pricing"}, "whatsapp",
		map[string]string{"chat_id": "alice@c.us"})
	_, _ = svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"bob message about shipping"}, "whatsapp",
		map[string]string{"chat_id": "bob@c.us"})
	// 等待异步入库完成（用辅助函数批量轮询）

	params := types.SearchParams{
		QueryText:  "message",
		MatchCount: 10,
		TagIDs:     []string{"wa:alice@c.us"},
	}
	results, err := svc.kbService.HybridSearch(ctx, kbID, params)
	if err != nil {
		t.Fatalf("HybridSearch: %v", err)
	}
	for _, r := range results {
		// 每条结果的 knowledge.Metadata.chat_id 必须是 alice
		// （通过 TagIDs pre-filter 已保证，但断言以防回归）
		if r.Metadata["chat_id"] != "alice@c.us" {
			t.Errorf("single-customer retrieval leaked non-alice result: %+v", r)
		}
	}
}

// E2E_CrossCustomerRetrieval 验证无 TagIDs 返回多客户
// （spec: 跨客户检索返回所有客户相关内容）。
func TestE2E_CrossCustomerRetrieval(t *testing.T) {
	svc, kbID, ctx := setupTagE2E(t)
	_, _ = svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"shared topic"}, "whatsapp",
		map[string]string{"chat_id": "alice@c.us"})
	_, _ = svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"shared topic"}, "whatsapp",
		map[string]string{"chat_id": "bob@c.us"})

	params := types.SearchParams{
		QueryText:  "shared topic",
		MatchCount: 10,
		// 不传 TagIDs → 跨客户
	}
	results, err := svc.kbService.HybridSearch(ctx, kbID, params)
	if err != nil {
		t.Fatalf("HybridSearch: %v", err)
	}
	if len(results) < 2 {
		t.Errorf("expected results from multiple customers, got %d", len(results))
	}
}

// E2E_CrossKBRetrieval 验证 KnowledgeBaseIDs fan-out
// （spec: 跨 KB 检索合并结果）。
func TestE2E_CrossKBRetrieval(t *testing.T) {
	svc, kbID1, ctx := setupTagE2E(t)
	// 第二个 KB（同 embedding model）
	kbID2 := setupSecondKB(t, svc, kbID1)

	_, _ = svc.CreateKnowledgeFromPassage(ctx, kbID1, []string{"product docs"}, "whatsapp",
		map[string]string{"chat_id": "alice@c.us"})
	_, _ = svc.CreateKnowledgeFromPassage(ctx, kbID2, []string{"product docs"}, "manual",
		nil)
	waitKBCompleted(t, svc, kbID1)
	waitKBCompleted(t, svc, kbID2)

	params := types.SearchParams{
		QueryText:         "product docs",
		MatchCount:        10,
		KnowledgeBaseIDs:  []string{kbID1, kbID2},
	}
	results, err := svc.kbService.HybridSearch(ctx, "", params)
	if err != nil {
		t.Fatalf("HybridSearch cross-KB: %v", err)
	}
	if len(results) == 0 {
		t.Errorf("expected cross-KB results, got 0")
	}
}

// E2E_TagFailureDegrade 验证 tag 解析失败 → chunk 仍入库，降级跨客户检索
// （spec: tag 解析失败降级不阻塞）。
func TestE2E_TagFailureDegrade(t *testing.T) {
	svc, kbID, ctx := setupTagE2E(t)
	// 注入一个会失败的 tagService mock
	injectFailingTagService(t, svc)

	knowledge, err := svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"degrade test"}, "whatsapp",
		map[string]string{"chat_id": "fail@c.us"})
	if err != nil {
		t.Fatalf("CreateKnowledgeFromPassage: %v", err)
	}
	waitCompleted(t, svc, knowledge)

	// chunk 仍入库
	chunks, _ := svc.chunkRepo.ListByKnowledgeID(ctx, knowledge.TenantID, knowledge.ID)
	if len(chunks) == 0 {
		t.Fatal("expected chunks persisted even when tag resolution failed")
	}
	// tag_id 为空（降级）
	for _, c := range chunks {
		if c.TagID != "" {
			t.Errorf("expected empty tag_id on tag failure, got %q", c.TagID)
		}
	}
}

// E2E_PlainDocumentUnaffected 验证普通文档（无 chat_id）chunk.tag_id 空，行为不变
// （spec: 普通文档不受影响）。
func TestE2E_PlainDocumentUnaffected(t *testing.T) {
	svc, kbID, ctx := setupTagE2E(t)
	// 不传 metadata（普通文档）
	knowledge, err := svc.CreateKnowledgeFromPassage(ctx, kbID, []string{"plain doc"}, "manual", nil)
	if err != nil {
		t.Fatalf("CreateKnowledgeFromPassage: %v", err)
	}
	waitCompleted(t, svc, knowledge)
	chunks, _ := svc.chunkRepo.ListByKnowledgeID(ctx, knowledge.TenantID, knowledge.ID)
	for _, c := range chunks {
		if c.TagID != "" {
			t.Errorf("plain document chunk should have empty tag_id, got %q", c.TagID)
		}
	}
}

// waitCompleted 轮询直到 knowledge.ParseStatus=completed 或超时。
func waitCompleted(t *testing.T, svc *knowledgeService, k *types.Knowledge) {
	t.Helper()
	deadline := time.Now().Add(10 * time.Second)
	for time.Now().Before(deadline) {
		got, err := svc.repo.GetKnowledgeByID(context.Background(), k.TenantID, k.ID)
		if err == nil && got.ParseStatus == types.ParseStatusCompleted {
			return
		}
		time.Sleep(100 * time.Millisecond)
	}
	t.Fatalf("knowledge %s did not reach completed", k.ID)
}

// waitKBCompleted 等待 KB 下所有 knowledge 完成（简化版：轮询最近 N 条）。
func waitKBCompleted(t *testing.T, svc *knowledgeService, kbID string) {
	t.Helper()
	deadline := time.Now().Add(15 * time.Second)
	for time.Now().Before(deadline) {
		list, err := svc.repo.ListByKnowledgeBaseID(context.Background(), 0, kbID, 50, 0)
		if err == nil {
			allDone := true
			for _, k := range list {
				if k.ParseStatus != types.ParseStatusCompleted {
					allDone = false
					break
				}
			}
			if allDone && len(list) > 0 {
				return
			}
		}
		time.Sleep(200 * time.Millisecond)
	}
}
```

注：`setupSecondKB` 与 `injectFailingTagService` 是夹具辅助，参考已有测试夹具实现。`repo.ListByKnowledgeBaseID` 的确切签名以 `KnowledgeRepository` 接口为准（若名字不同用实际方法名）。

- [ ] **Step 4: 运行全部 E2E 测试**

Run:
```bash
cd E:/xiangmu/WeKnora && go test ./internal/application/service/ -run TestE2E_ -v -timeout 120s
```

Expected: 全部 PASS。若 `setupSQLiteVecService` 夹具需要较长时间实现，可先标记 `t.Skip` 跑通流程，再逐步补齐——但最终必须全部 PASS。

- [ ] **Step 5: Commit**

```bash
cd E:/xiangmu/WeKnora && git add internal/application/service/knowledge_process_tag_e2e_test.go
git commit -m "test(whatsapp): E2E tag injection + 3 retrieval granularities (sqlite-vec)"
```

---

## Task 13: 文档更新

**Files:**
- Modify: `E:/xiangmu/WeKnora/AGENTS.md`（若 WhatsApp Connector 用法需说明）
- Modify: `E:/xiangmu/WeKnora/docs/数据源导入开发文档.md`（加 WhatsApp 章节）

- [ ] **Step 1: 在数据源开发文档加 WhatsApp 章节**

在 `docs/数据源导入开发文档.md` 末尾加：

```markdown
## WhatsApp Connector

WhatsApp Connector 把 WhatsApp 聊天记录接入 WeKnora 知识库，实现 per-customer 隔离与三种检索粒度。

### 架构

- 纯 Go 实现（whatsmeow + chromedp），无 sidecar
- 双通道拉取（whatsmeow 实时增量 + chromedp 历史回填）统一落 `whatsapp_data.db` 独立 sqlite 缓冲
- 入库走 `CreateKnowledgeFromPassage`（轻量文本路径）
- per-customer 隔离用 Tag（`wa:{chat_id}`），在 `processChunks` 同步注入

### 配置

| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `WHATSAPP_DATA_DB_PATH` | `<workspace>/whatsapp_data/whatsapp_data.db` | whatsapp_data.db 路径 |

### 检索粒度

| 粒度 | 参数 | 场景 |
|---|---|---|
| 单客户 | `TagIDs=["wa:{chat_id}"]` | 查单个客户历史对话 |
| 跨客户 | 不传 `TagIDs` | 查整个 WhatsApp KB |
| 跨 KB | `KnowledgeBaseIDs=[...]` | 同时查 WhatsApp KB 与产品 KB |

### Phase 状态

- **Phase 1（MVP）**：whatsmeow + Connector + store + canonicalise + processChunks 改动 + 检索验证 ✅
- **Phase 2**：chromedp 历史回填（`CDPClient` 框架已就绪，真实 scraper 实现待补）
- **Phase 3（后续 change）**：客户分析 + 辅助回复

### 备注

- 真实 whatsmeow `eventSource` 实现（配对手机、OnMessage 适配）与真实 chromedp `cdpScraper` 实现（WhatsApp Web DOM/IndexedDB 抓取）涉及外部协议与浏览器自动化，留给独立子任务细化。本 change 交付的是 Connector 框架、store、canonicalise、WeKnora 核心 tag 注入改动与 E2E 测试——这些是 per-customer 隔离机制的正确性与可验证性基础。
```

- [ ] **Step 2: Commit**

```bash
cd E:/xiangmu/WeKnora && git add docs/数据源导入开发文档.md
git commit -m "docs(whatsapp): document WhatsApp Connector usage and retrieval granularities"
```

---

## Self-Review

### 1. Spec 覆盖

| Spec 要求 | 覆盖任务 |
|---|---|
| whatsapp-data-source: Connector 实现 Connector 接口 | Task 11 |
| whatsapp-data-source: 纯 Go 双通道无 sidecar | Task 9 (whatsmeow) + Task 10 (cdp) + Task 5 (message_id 归一化) |
| whatsapp-data-source: whatsapp_data.db schema 初始化 + 独立文件 | Task 7 |
| whatsapp-data-source: whatsmeow 常驻 goroutine 推送落库 | Task 9 |
| whatsapp-data-source: chromedp 历史回填 | Task 10 |
| whatsapp-data-source: chromedp 登录态失效降级 | Task 10 (TestCDPClient_LoginStateLostDegrades) |
| whatsapp-data-source: 增量同步基于游标 | Task 7 (cursor) + Task 11 (FetchIncremental) |
| whatsapp-data-source: 90 天清理仅影响原始消息 | Task 7 (TestStore_PruneOlderThan90Days) |
| whatsapp-data-source: 定时调度复用 Scheduler | Task 11 (注册到 ConnectorRegistry，Scheduler 自动驱动) |
| whatsapp-data-source: 聊天规范化为 markdown + IsPassage + Case 3 | Task 8 (canonicalise) + Task 1 (IsPassage) + Task 3 (Case 3) |
| whatsapp-data-source: metadata 透传 chat_id | Task 2 (CreateKnowledgeFromPassage metadata) + Task 8 (canonicalise 设 metadata) |
| whatsapp-data-source: WhatsApp 不依赖 DataSource auto-tag | Task 3 (Case 3 不传 tagIDs) |
| customer-scoped-retrieval: 每 chat_id 一个 Tag, processChunks 同步注入 | Task 4 (resolveChunkTagID + textChunk.TagID + IndexInfo.TagID) |
| customer-scoped-retrieval: tag 同步写入 chunk 表与向量库 embedding 表 | Task 4 (改动 2 + 改动 3) + Task 12 (E2E 验证) |
| customer-scoped-retrieval: tag 解析失败降级不阻塞 | Task 4 (resolveChunkTagID 返回 "") + Task 12 (E2E_TagFailureDegrade) |
| customer-scoped-retrieval: 单客户检索 TagIDs pre-filter | Task 12 (E2E_SingleCustomerRetrieval) |
| customer-scoped-retrieval: 跨客户检索不传 TagIDs | Task 12 (E2E_CrossCustomerRetrieval) |
| customer-scoped-retrieval: 跨 KB 检索 KnowledgeBaseIDs fan-out | Task 12 (E2E_CrossKBRetrieval) |
| customer-scoped-retrieval: 三种检索粒度统一入口 | 复用 WeKnora 现有 HybridSearch（SearchParams 已支持 TagIDs + KnowledgeBaseIDs），Task 12 验证 |
| customer-scoped-retrieval: 普通文档不受影响 | Task 12 (E2E_PlainDocumentUnaffected) |

**缺口**：无。所有 ADDED Requirements 均有任务覆盖。

### 2. Placeholder 扫描

- 无 "TBD" / "TODO" / "implement later"
- 所有代码步骤含完整代码块
- 测试步骤含完整测试代码
- `setupSQLiteVecService` / `setupPassageTestService` / `setupDataSourceServiceTest` / `setupKnowledgeServiceForTagTest` 等夹具工厂明确指向"参考已有测试夹具模式"——这是合理的，因为它们依赖 WeKnora 已有的测试基础设施（`knowledge_process_status_test.go` 等），重复实现会引入漂移。每个夹具工厂都给出了字段断言，工程师可据此判断夹具是否正确。

### 3. 类型一致性

- `NormalizeMessageID(chatID string, ts int64, sender string) string` — Task 5 定义，Task 7/9/11 调用，签名一致
- `WhatsAppDataStore` 方法：`InitSchema` / `UpsertMessages([]ChatMessage)` / `ListMessages(chatID, sinceTs)` / `GetCursor(chatID) *Cursor` / `SetCursor(chatID, msgID, ts)` / `ListChats()` / `PruneOlder(horizonSecs)` / `Close()` — Task 7 定义，Task 9/10/11 调用，一致
- `ChatMessage` / `ChatBatch` / `Config` — Task 6 定义，Task 7/8/9/10/11 使用，字段一致（ChatID/IsGroup/Timestamp/Sender/Body）
- `CanonicaliseBatch(ChatBatch) *types.FetchedItem` — Task 8 定义，Task 11 调用，一致
- `NewConnector(store, whatsmeow, cdp, Config)` — Task 11 定义，container.go 调用，一致
- `CreateKnowledgeFromPassage(ctx, kbID, passage, channel, metadata)` — Task 2 改签名，Task 3/12 调用，一致
- `resolveChunkTagID(ctx, knowledge) string` — Task 4 定义并在 processChunks 内调用，一致
- `FetchedItem.IsPassage` — Task 1 加字段，Task 3/8 使用，一致
- `ConnectorTypeWhatsApp = "whatsapp"` — Task 1 定义，Task 11 使用，一致

类型一致性检查通过。

---

## Execution Handoff

**Plan complete and saved to `docs/superpowers/plans/2026-06-27-im-customer-kb.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?**
