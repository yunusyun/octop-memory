---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop_memory/types.py, src/octop_memory/storage/backends/sqlite.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/core.py, src/octop_memory/pipeline/extractor/parser.py, src/octop_memory/pipeline/promotion/checks.py, src/octop_memory/pipeline/recall/multi_source.py]
symbols: [MemoryNode, RawEvent, Candidate, AtomCard, Entity, Alias, EntityPage, Episode, DigestRecord, JournalEntry, ThreadSummary, ActiveEntity, ThreadState, MemoryBackend, build_atom_from_candidate]
upstream: [business/index.md]
downstream: [architecture/index.md]
---

# 核心领域与数据模型总览

模型业务语义是「把不可变证据逐层蒸馏为唯一权威事实，再用组织树与页面做导航」；持久化权威位置是 SQLite 或 PostgreSQL 后端（按 namespace 隔离），`types.py` 的 dataclass 是唯一字段契约。允许写入（Writer）与只读消费（Reader）的模块边界必须严格区分；逐实体精确字段字典见 [L1/L2 事实与候选](atom-and-candidate.md)、[L3 实体页与树](entity-page-and-tree.md)、[L0/L2.5/L4 事件与日志](raw-event-episode-journal.md)，术语见 [领域术语表](../../overview/glossary.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    RAW_EVENT ||--o{ CANDIDATE : "source evidence"
    CANDIDATE ||--o| ATOM_CARD : "promotes"
    ATOM_CARD ||--o{ MEMORY_NODE : "leaf projects"
    ENTITY ||--o{ ATOM_CARD : "owns"
    ENTITY ||--o| ENTITY_PAGE : "summary"
    RAW_EVENT ||--o{ EPISODE : "parallel extraction"
    JOURNAL_ENTRY }o--|| ATOM_CARD : "audits"
```

> 关系均取自源码：`RawEvent.raw_event_ids` 被 `Candidate`/`AtomCard`/`Episode` 反向引用（`src/octop_memory/types.py:172`,`:218`,`:407`）；`MemoryNode.atom_id` 投影 `AtomCard`（`src/octop_memory/types.py:36`）；`EntityPage.entity_id` 一对一挂 `Entity`（`src/octop_memory/types.py:332`）；journal 记录候选/atom/entity 的目标 ID（`src/octop_memory/types.py:515-517`）。

## 2. 分层字段字典总览（Exact Schema Dictionary 索引）

| 层级 | dataclass | 字段定义锚点（`路径:行号`） | 主键 / 唯一约束 | 是否 append-only | 详页 |
|---|---|---|---|---|---|
| 组织树 | `MemoryNode` | `src/octop_memory/types.py:15-36` | `id` | 否 | [L3 与树](entity-page-and-tree.md) |
| L0 | `RawEvent` | `src/octop_memory/types.py:58-92` | `id`（UUID，插件生成） | **是**，纠正靠追加 | [L0/L2.5/L4](raw-event-episode-journal.md) |
| L1 | `Candidate` | `src/octop_memory/types.py:152-191` | `id`（Worker 分配） | 终态前可变 | [L1/L2](atom-and-candidate.md) |
| L1（Codex） | `CodexFact` | `src/octop_memory/types.py:137-148` | 内存输入结构 | 否 | [L1/L2](atom-and-candidate.md) |
| L2 | `AtomCard` | `src/octop_memory/types.py:200-228` | `id` | **是**，追加式作废 | [L1/L2](atom-and-candidate.md) |
| L3 | `Entity` | `src/octop_memory/types.py:237-256` | `id` | 否 | [L3 与树](entity-page-and-tree.md) |
| L3 | `Alias` | `src/octop_memory/types.py:260-274` | `alias`（归一列） | 否 | [L3 与树](entity-page-and-tree.md) |
| L3 | `EntityPage` | `src/octop_memory/types.py:283-343` | `entity_id` 一行 | 否（upsert） | [L3 与树](entity-page-and-tree.md) |
| L2.5 | `Episode` | `src/octop_memory/types.py:365-419` | `id` | 否 | [L0/L2.5/L4](raw-event-episode-journal.md) |
| L2.5 | `DigestRecord` | `src/octop_memory/types.py:426-463` | `(period_kind, period_key)` | 否 | [L0/L2.5/L4](raw-event-episode-journal.md) |
| L4 | `JournalEntry` | `src/octop_memory/types.py:496-520` | `id` | **是** | [L0/L2.5/L4](raw-event-episode-journal.md) |
| 执行流 | `ThreadSummary` / `ActiveEntity` / `ThreadState` | `src/octop_memory/types.py:524-565` | `(thread_id, entity_id)` | 否 | [L3 与树](entity-page-and-tree.md) |

字段名、类型、默认值与约束 100% 取自 `src/octop_memory/types.py` 的 dataclass 定义，禁止推测未定义字段；SQLite 建表列见 `src/octop_memory/storage/backends/sqlite.py:194-454`，PostgreSQL 对应列见 `postgres.py`。

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名或路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| SQLite / PG：`{ns}_raw_events` | 表前缀 / namespace 键 | `Memory.add_raw_batch` (`src/octop_memory/core.py:341-349`)、`Runtime.capture` (`src/octop_memory/application/runtime.py:404`) | `CandidateExtractor` (`src/octop_memory/pipeline/extractor/__init__.py:158`)、`Memory.list_raw` (`core.py:354`) | 参数化 SQL；每后端单连接 + 可重入锁 |
| `{ns}_candidates` | 同上 | `parse_extractor_output` → `Memory.add_candidates` (`core.py:400-415`) | `PromotionWorker` (`src/octop_memory/pipeline/promotion/__init__.py:115`)、`memory_candidates` (`src/octop_memory/server/mcp.py:546`) | 与 meta 游标同事务提交 |
| `{ns}_atoms` | 同上 | `build_atom_from_candidate` (`src/octop_memory/pipeline/promotion/checks.py:643-655`) → `Memory.add_atom` (`core.py:685`) | `recall_for_prompt` / `_gather_atoms` (`src/octop_memory/pipeline/recall/multi_source.py:253`) | 追加式，`deprecated_at` 过滤 |
| `{ns}_entity_pages` | 同上 | `apply_entity_page_regen` (`core.py:1159`)、`apply_entity_page_user_edit` (`core.py:1208`) | `memory_get` / `_gather_page_headlines` (`multi_source.py:354`) | `mutation_version` 条件 UPDATE |
| `{ns}_meta` | 同上 | `Memory.set_meta` (`core.py:1336`)、`_persist_seen_ids` (`runtime.py:821`) | `Memory.get_meta` (`core.py:1306`)、`_load_seen_ids` (`runtime.py:804`) | key 主键，事务内写 |
| `~/.octop-memory/config.json` | 单文件 | `save_config` (`src/octop_memory/_config_io.py:81-87`) | `load_config` (`_config_io.py:62-78`) | 全量覆盖写，解析失败静默回退 |
| `~/.octop-memory/control.db` | 单文件 | `ControlStore` (`src/octop_memory/server/control.py:123`) | admin REST / `TokenAuthMiddleware` | 控制库 `BEGIN IMMEDIATE` 事务 |
| `*.hmpkg` / JSONL | 磁盘文件 | `pack` (`src/octop_memory/operations/migration/portable/packer.py:127`)、`export_namespace` (`export.py:249`) | `adopt` (`adopter.py:177`)、`import_namespace` (`import_.py:332`) | 先读完整清单再写，禁止增量覆盖 |

## 4. 枚举与字面量全集

| 枚举名 | 字面量集合 | 定义锚点 |
|---|---|---|
| `RawEventType` | `user_message|assistant_message|tool_call|tool_result|host_memory_write|session_start|session_end|compaction|manual` | `src/octop_memory/types.py:44-54` |
| `CandidateType` | `Fact|Decision|Task|Preference|ConflictCandidate` | `src/octop_memory/types.py:100-106` |
| `CandidateStatus` | `pending|promoted|rejected|needs_review|conflict|extractor_failed` | `src/octop_memory/types.py:107-114` |
| `EntityType` | `User|Person|Project|Decision|Task|Fact` | `src/octop_memory/types.py:115-122` |
| `ConfidenceLevel` / `ImportanceLevel` | `low|medium|high` | `src/octop_memory/types.py:123-124` |
| `RecommendedAction` | `promote|merge|update|reject|conflict|needs_review` | `src/octop_memory/types.py:125-132` |
| `DecidedBy` | `auto|user|rule|portable` | `src/octop_memory/types.py:133` |
| `EpisodeEmotion` | `neutral|happy|sad|angry|anxious|excited|frustrated|grateful|tired|reflective` | `src/octop_memory/types.py:350-361` |
| `DigestPeriod` | `daily|weekly|monthly` | `src/octop_memory/types.py:422` |
| `JournalAction` | 21 值集合，含 `page_regen`/`page_regen_failed`/`entity_review`/`migration_in` 等 | `src/octop_memory/types.py:471-492` |

## 5. 字段增删改共变耦合与修改清单（Schema Change Playbook）

- 新增或重命名字段必须同步更新：`src/octop_memory/types.py` 的 dataclass → `src/octop_memory/storage/backends/sqlite.py:194-454` 的建表/增量 `ALTER TABLE` 与 `postgres.py` 对应列 → `src/octop_memory/pipeline/extractor/parser.py:216-315` 的字典映射 → `src/octop_memory/operations/migration/import_.py:123-250` 的重建函数 → 对外响应 DTO（`src/octop_memory/server/mcp.py`）→ 单测夹具与 `tests/test_backend_parity.py`。
- 变更 append-only 实体（`RawEvent` / `AtomCard` / `JournalEntry`）的字段语义会破坏审计链，优先新增可选字段而非改写既有列。
- 修改 `MemoryBackend` Protocol (`src/octop_memory/storage/backends/__init__.py:99`) 的方法签名时，两个后端实现必须同改，禁止只改 SQLite 造成静默分歧。
- 全仓 import 方向红线由 `tests/test_architecture_boundaries.py` 静态校验，详见 [模块依赖矩阵](../../architecture/module-dep-matrix.md)。
