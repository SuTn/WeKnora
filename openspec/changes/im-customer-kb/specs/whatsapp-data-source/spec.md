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

#### Scenario: 空批次跳过
- **WHEN** 某 chat_id 在某天无消息
- **THEN** 不产出 FetchedItem

#### Scenario: metadata 透传 chat_id
- **WHEN** FetchedItem 入库
- **THEN** `knowledge.Metadata["chat_id"]` 含该 chat_id，供 processChunks 解析 tag

#### Scenario: 走 CreateKnowledgeFromPassage 而非 CreateKnowledgeFromFile
- **WHEN** ingestItem 处理 WhatsApp FetchedItem（`IsPassage=true`，Content 为 markdown 文本）
- **THEN** 进入 Case 3 调用 `CreateKnowledgeFromPassage`（带 metadata），不进入 Case 1（CreateKnowledgeFromFile），避免文件存储/docreader 开销

#### Scenario: WhatsApp 不依赖 DataSource auto-tag
- **WHEN** WhatsApp FetchedItem 入库
- **THEN** 不传 DataSource auto-tag（`ds.Name` tag），per-customer 隔离由 processChunks 的 `wa:{chat_id}` tag 实现
