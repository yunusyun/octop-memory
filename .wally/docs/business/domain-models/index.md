---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop_memory/types.py, src/octop_memory/storage/backends/sqlite.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/core.py, src/octop_memory/application/dashboard_data.py, src/octop_memory/operations/migration/__init__.py, docs/agent/PROJECT_MAP.md]
symbols: [MemoryNode, RawEvent, Candidate, AtomCard, Entity, Alias, EntityPage, Episode, DigestRecord, JournalEntry, ActiveEntity, MemoryBackend, EXPORT_TABLES]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/domain-models/memory-layer-entities.md, architecture/data-and-adapter.md]
---

# 核心领域与数据模型总览

本页定义 L0–L4 六层记忆模型的业务语义、持久化权威位置与 Writer/Reader 归属。规范化事实的唯一来源是 `AtomCard`（`src/octop_memory/types.py:200`），组织树 `root → branch → leaf` 只是视图，叶子用 `atom_id` 引用断言、不复制事实（ADR-010）。SQL 表定义全部集中在 `src/octop_memory/storage/backends/sqlite.py:186-432`，PostgreSQL 用共享 schema 的 namespace 列实现等价结构。逐实体字段字典见 [记忆层实体字段字典](memory-layer-entities.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    RAW_EVENT ||--o{ CANDIDATE : "evidence references"
    CANDIDATE ||--o| ATOM_CARD : "promotes to"
    ATOM_CARD ||--o| MEMORY_NODE : "leaf atom_id"
    ATOM_CARD ||--o{ ENTITY : "belongs to"
    ENTITY ||--o| ENTITY_PAGE : "consolidated page"
    ENTITY ||--o{ ALIAS : "known names"
    RAW_EVENT ||--o{ EPISODE : "event extraction"
    EPISODE ||--o{ DIGEST_RECORD : "periodic rollup"
    ATOM_CARD ||--o{ JOURNAL_ENTRY : "decision trail"
    RAW_EVENT {
        string id PK
        string session_id
        string content
    }
    ATOM_CARD {
        string id PK
        string assertion
        string signature
    }
    ENTITY_PAGE {
        string entity_id PK
        int mutation_version
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 模型 / 表 | 权威定义（`路径:行号`） | 建表 DDL（`路径:行号`） | 核心字段与约束 | 业务语义 |
|---|---|---|---|---|
| `MemoryNode` / `{ns}_memory_nodes` | `src/octop_memory/types.py:15` | `src/octop_memory/storage/backends/sqlite.py:202` | `id`, `level` ∈ `root\|branch\|leaf`, `atom_id` 可空，索引 `parent`（`:214`）/`level`（`:216`） | 组织树，叶子投影 atom 断言 |
| `RawEvent` / `{ns}_raw_events` | `src/octop_memory/types.py:58` | `src/octop_memory/storage/backends/sqlite.py:218` | `id`, `session_id`, `thread_id`, `host`, `event_type`, `timestamp`, `payload`；索引 time/session/thread/host/type（`:229-237`） | L0 追加式证据，受 capture/privacy 过滤 |
| `Candidate` / `{ns}_candidates` | `src/octop_memory/types.py:152` | `src/octop_memory/storage/backends/sqlite.py:241` | `candidate_type` ∈ `Fact\|Preference\|Decision\|Task`，`status`, `evidence`, `importance`, `confidence`；索引 status/session/target_entity/created_at（`:264-270`） | L1 抽取/人工构造结果，待晋升 |
| `AtomCard` / `{ns}_atoms` | `src/octop_memory/types.py:200` | `src/octop_memory/storage/backends/sqlite.py:274` | `assertion`, `signature`, `superseded_by`, `deprecated_at`, `importance`, `confidence`, `entity_id`；索引 entity/importance/created_at/superseded（`:290-296`） | L2 规范化事实，更正追加后继 |
| `Entity` / `{ns}_entities` | `src/octop_memory/types.py:237` | `src/octop_memory/storage/backends/sqlite.py:300` | `canonical_name`, `entity_type`, `atom_count`；索引 type/name（`:309-311`） | L3 实体锚点 |
| `Alias` / `{ns}_aliases` | `src/octop_memory/types.py:260` | `src/octop_memory/storage/backends/sqlite.py:315` | `alias`, `entity_id`；索引 alias/entity（`:323-325`） | 名称解析用别名 |
| `EntityPage` / `{ns}_entity_pages` | `src/octop_memory/types.py:283` | `src/octop_memory/storage/backends/sqlite.py:329` | `summary_markdown`, `headline`, `topics`, `dirty`, `regen_attempt_count`, `summary_version`, `mutation_version`；索引 dirty/updated/last_regen（`:344-348`） | L3 可再生成长文，按 entity_id upsert |
| `Episode` / `{ns}_episodes` | `src/octop_memory/types.py:365` | `src/octop_memory/storage/backends/sqlite.py:363` | `EpisodeEmotion` 枚举（`:350`），`occurred_at` 用 aware UTC；索引 occurred/session/emotion（`:379-383`） | L2.5 情景/情绪日记 |
| `DigestRecord` / `{ns}_digests` | `src/octop_memory/types.py:426` | `src/octop_memory/storage/backends/sqlite.py:387` | `period_kind`/`period_key`；索引 period/start（`:400-402`） | 日/周/月摘要 |
| `JournalEntry` / `{ns}_journal` | `src/octop_memory/types.py:496` | `src/octop_memory/storage/backends/sqlite.py:406` | `action`, `target_entity`, `target_atom`, `target_candidate` 部分索引（`:428-432`） | L4 业务决策，不是每条 SQL 流水 |
| `ActiveEntity` / `{ns}_thread_active_entities` | `src/octop_memory/types.py:534` | `src/octop_memory/storage/backends/sqlite.py:352` | 会话活跃实体栈，供共指解析 | 召回上下文 |
| FTS5 虚表 | — | `src/octop_memory/storage/backends/sqlite.py:438-472` | `_memory_fts`、`_raw_events_fts`、`_candidates_fts`、`_atoms_fts`、`_episodes_fts` | 索引的是文本投影而非原始正文（ADR-002） |
| `{ns}_meta` | — | `src/octop_memory/storage/backends/sqlite.py:194` | `key` 主键；存 `schema_version`（`:671`）、`extracted_ids/v1/<session>`、`manual_documents/v1` | 元数据与游标 |

分层语义对照表见 `docs/agent/PROJECT_MAP.md:223-231`（L0 RawEvent → L1 Candidate → L2 AtomCard → L2.5 Episode → L3 Entity/EntityPage → L4 journal）。`EXPORT_TABLES`（`src/octop_memory/operations/migration/__init__.py:29-38`）固定 8 个业务表的迁移顺序，是表集合的另一个权威来源。

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名或路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| SQLite 业务表 | `{ns}_raw_events` … `{ns}_journal` | `Memory.add_raw_batch`（`src/octop_memory/core.py:341`）、`Memory.create_atom`（`:786`）、`Memory.apply_entity_page_regen`（`:1159`） | `Memory.search_atoms`（`core.py:1017`）、`dashboard_data.list_atoms`（`src/octop_memory/application/dashboard_data.py:188`） | 单连接 + 可重入锁（`src/octop_memory/storage/backends/sqlite.py:63`），参数化 SQL 事务 |
| PostgreSQL 共享 schema | `octop_memory` 命名空间列 | `PostgresMemoryBackend`（`src/octop_memory/storage/backends/postgres.py:114`） | 同上经 `MemoryBackend` Protocol（`src/octop_memory/storage/backends/__init__.py:99`） | 业务池 8 / 检查点池 4，30 秒 checkout 超时 |
| 组织树 | `{ns}_memory_nodes` | `Memory.store` / `_link_atom_to_tree`（`src/octop_memory/core.py:133` / `:2025`） | `Memory.get_tree`（`:1561`）、CLI `memory tree` | 叶子 `atom_id` JOIN 断言，无第二份事实 |
| 元数据/游标 | `{ns}_meta` | `Memory.set_meta`（`src/octop_memory/core.py:1336`）、`_persist_seen_ids`（`src/octop_memory/application/runtime.py:821`） | `Memory.get_meta`（`core.py:1306`）、`manual_document_review_status`（`src/octop_memory/operations/retention.py:365`） | 与候选同一事务提交（ADR-003） |
| 控制库（独立服务） | `~/.octop-memory/control.db` | `ControlStore.create_space/create_token`（`src/octop_memory/server/control.py:215` / `:292`） | `authenticate` / `verify_session`（`:341` / `:472`） | `write_transaction()`（`:138`）串行 |
| 空间库 | `spaces/<space_id>.db` | `resolve_space`（`src/octop_memory/server/config.py:59`）懒加载 | `SpaceRegistry._open`（`src/octop_memory/server/registry.py:50`） | 每空间锁（`registry.py:70`） |
| JSONL / `.hmpkg` | 导出文件（不入库） | `export_namespace`（`src/octop_memory/operations/migration/export.py:249`） | `_iter_records`（`src/octop_memory/operations/migration/import_.py:88`） | 流式，`__header__`/`__footer__` 信封 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增或重命名字段必须依次更新：`types.py` dataclass（`src/octop_memory/types.py:15-592`）→ SQLite 与 PostgreSQL DDL（`src/octop_memory/storage/backends/sqlite.py:186` / `postgres.py:209`）→ `SCHEMA_VERSION`（`sqlite.py:53`）与增量 `ALTER TABLE` → 读写序列化（`src/octop_memory/application/dashboard_data.py:188`、各 `_build_*`（`src/octop_memory/operations/migration/import_.py:123-206`））→ `EXPORT_TABLES`（`src/octop_memory/operations/migration/__init__.py:29`）→ 对外响应 DTO（[API 契约](../../contracts/api-reference.md)）→ 单测 Fixture（`tests/test_types.py`、`tests/test_candidate_schema.py`、`tests/test_entity_page_schema.py`）。
- `EntityPage` 的 `mutation_version` 是所有写入方必须维护的守卫（`src/octop_memory/types.py:319`）；自定义后端须实现条件参数，否则陈旧写回保护失效（见 [高危雷区](../../operations/pitfalls-and-adr.md)）。
- 后端行为必须双向对齐：`pytest tests/test_backend_parity.py` 用同一断言覆盖 SQLite 与 PostgreSQL；`tests/test_architecture_boundaries.py` 校验分层 import 红线。
- 字段字典的权威来源是源码 DDL/Struct，未找到定义的字段一律写「未找到」，禁止推测。
