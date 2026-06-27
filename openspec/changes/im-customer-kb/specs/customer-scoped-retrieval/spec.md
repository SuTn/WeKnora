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
- **THEN** 内部转换为 `KnowledgeBaseIDs=[...]`，不传 TagIDs
