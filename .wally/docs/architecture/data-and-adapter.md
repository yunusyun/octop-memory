---
kind: component
scope: data-and-adapter
status: draft
origin: generated
source_paths: [src/octop_memory/storage/backends/sqlite.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/storage/backends/postgres.py, src/octop_memory/storage/backends/postgres_pool.py, src/octop_memory/storage/backends/namespace.py, src/octop_memory/storage/driver_errors.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/pipeline/recall/cache.py, src/octop_memory/application/host_files.py]
symbols: [SqliteMemoryBackend, PostgresMemoryBackend, MemoryBackend, SearchIndexUpgradeRequired, DRIVER_ERRORS, REPORTABLE_ERRORS, VECTOR_ERRORS, LLMClient, LLMClientError, OpenAICompatClient, EmbeddingProvider, RecallCache, HostFilesIndex]
upstream: [architecture/index.md, architecture/core-engine.md]
downstream: [integrations/index.md]
---

# 数据与传输底座组件：持久化、缓存、向量索引与 LLM 端口

> **边界切分铁律**：本页聚焦本地数据库/文件存储、缓存指纹机制与通用传输基类（`LLMClient` / `EmbeddingProvider` / `VectorIndex` / `MemoryBackend`）。各具体外部下游系统的**业务封装层**（组装什么请求字典、解包什么返回字段）一律在 [上下游集成总览](../integrations/index.md) 下的 `integrations/downstream/{target}.md` 独立展开，禁止在本页省略带过。

封装的存储介质是 SQLite（默认，零依赖）与 PostgreSQL（可选 `[postgres]` extra），加可选的 Chroma/Qdrant 向量索引与 LangGraph 检查点；线程/事务安全靠「每 SQLite 后端一个连接 + 可重入锁」与「PG 共享连接池」两套机制，离线/测试态由 `MockLLMClient` 与 Fake 向量实现降级。真实网络字典契约见 [LLM 网关](../integrations/downstream/llm-gateway.md)、[Embedding 服务](../integrations/downstream/embedding-provider.md)、[PostgreSQL](../integrations/downstream/postgresql.md)。

## 1. 本地持久化契约（SQL / 文件存储）

| 表名 / 磁盘文件路径模式 | 主键 / 唯一约束 | 权威读写函数（`路径:行号`） | 事务、锁与安全约束 |
|---|---|---|---|
| `{ns}_memory_nodes` | `id` | `src/octop_memory/storage/backends/sqlite.py:202-216` | 100% 参数化 SQL；`level` 索引组织 root/branch/leaf |
| `{ns}_raw_events` + `{ns}_raw_events_fts` | `id`，FTS5 虚表 | `sqlite.py:218-239`、`sqlite.py:446-452` | 原文投影参与 BM25，图片块被剥离；低层 raw search 在未升级时抛 `SearchIndexUpgradeRequired` (`sqlite.py:1068`) |
| `{ns}_candidates` + FTS | `id`，`status`/`session`/`target_entity` 索引 | `sqlite.py:241-272`、`sqlite.py:454` | 终态前可变；`payload` 不进 FTS |
| `{ns}_atoms` | `id`，`entity`/`importance`/`superseded` 索引 | `sqlite.py:274-298` | 追加式作废，`deprecated_at IS NOT NULL` 默认被召回过滤 |
| `{ns}_entities` / `{ns}_aliases` | `id` / `alias` 归一列 | `sqlite.py:300-327` | 别名列 lowercase + 空白折叠后匹配 |
| `{ns}_entity_pages` | `entity_id` 一行 | `sqlite.py:329-350` | `dirty` 索引 + `mutation_version` 条件 UPDATE |
| `{ns}_episodes` / `{ns}_digests` | `id` / `(period_kind,period_key)` | `sqlite.py:363-404` | digest 周期键唯一 |
| `{ns}_journal` | `id` | `sqlite.py:406-432` | 追加式，管道类动作短期保留（ADR-028） |
| `{ns}_meta` | `key` | `sqlite.py:194` | 存 `extracted_ids/v1/{session}`、`last_extract_run`、`manual_documents/v1` 等游标 |
| `{ns}_thread_active_entities` | `(thread_id, entity_id)` | `sqlite.py:352-359` | 共指消解 LRU 栈 |
| `~/.octop-memory/config.json` | 单文件 | `src/octop_memory/_config_io.py:47-87` | `DEFAULTS` 深合并，JSON 解析失败静默回退默认值 |
| `~/.octop-memory/control.db` | 单文件 | `src/octop_memory/server/control.py:123-213` | space/token/session 控制库，写事务 `BEGIN IMMEDIATE` |
| 独立 HostFilesIndex SQLite | 按 db_path | `src/octop_memory/application/host_files.py:70` | 即使记忆用 PG，宿主 Markdown 索引仍是 SQLite 文件 |

命名空间规则：SQLite 用规范化表前缀隔离，PostgreSQL 在共享 `octop_memory` schema 用 namespace-first 键（`src/octop_memory/storage/backends/namespace.py:7`）；PG 业务池最多 8 连接、检查点/维护池最多 4 连接、最多 64 排队、30 秒 checkout 超时（`docs/agent/PROJECT_MAP.md:380-384`，实现 `src/octop_memory/storage/backends/postgres_pool.py:16-19`）。

## 2. 缓存指纹与失效机制

| 缓存维度 | 实现细节与常量 | 源码锚点（`路径:行号`） |
|---|---|---|
| 查询指纹 | `hash_query(query)` + 结果上限、`min_token_coverage`、`atom_only`、`raw_policy`、当前会话、人工文档快照共同构成键 | `src/octop_memory/pipeline/recall/cache.py:44-56` |
| TTL 与容量 | `DEFAULT_TTL_SECONDS=60.0`、`DEFAULT_MAX_ENTRIES=256` | `src/octop_memory/pipeline/recall/cache.py:39-40` |
| 冷启动预热 vs 懒加载 | 召回缓存按需填充，无冷启动全量预热；`HostFilesIndex` 首次握手前同步 `scan_once` | `src/octop_memory/adapters/bridge/server.py:271-277` |
| 写后失效入口 | 写路径不直接淘汰 `RecallCache`，依赖 TTL + 键中包含 `manual_context`/session 快照区分 | `src/octop_memory/service.py:97-111`、`src/octop_memory/application/runtime.py:841-843` |
| 索引版本探针 | `raw_search_index_ready()` / `upgrade_search_index()`，SQLite 检查版本标记、PG 校验版本化索引有效性 | `src/octop_memory/core.py:378-386`、`src/octop_memory/storage/backends/postgres.py:1302` |

## 3. 通用外部传输底座（Transport Base）

| 底座类 / 函数 | 统一鉴权头 / 签名注入 | 默认超时与重试策略 | 无外部环境时的 Fixture 替身行为 | 源码锚点 |
|---|---|---|---|---|
| `LLMClient` Protocol | 由实现决定；`OpenAICompatClient` 缺 key 时不发 `Authorization` | `timeout_seconds=60.0`、`max_retries=2`、指数退避 `base*2**n` | `NoopLLMClient.call_llm` 直接抛 `LLMClientError`，`MockLLMClient` 供单测 | `src/octop_memory/ports/llm/_protocol.py:34-114`、`src/octop_memory/ports/llm/openai_compat.py:73-101` |
| `EmbeddingProvider` Protocol | OpenAI/Ollama 各自构造头 | OpenAI `timeout=10`、Ollama `timeout=30`、SentenceTransformer 本地推理 | 需显式注入 `embedding_provider`，不注入则不启用向量检索 | `src/octop_memory/storage/vector/embeddings.py:50-255` |
| `VectorIndex` / `EmbeddingProvider` Protocol | Chroma/Qdrant 各自客户端 | 空集合/客户端失败时 `VECTOR_ERRORS` 降级为 `[]` | 测试用 fake/mock 实现，真实 Chroma/Qdrant 集成未验证（`README.md:111`） | `src/octop_memory/storage/vector/__init__.py:30-49`、`chroma.py:99-145`、`qdrant.py:118-175` |
| `MemoryBackend` Protocol | 不涉及网络鉴权 | 后端专有 SQL 只留在 `storage/backends/` | SQLite 为默认零依赖实现 | `src/octop_memory/storage/backends/__init__.py:99` |
| 异常降级白名单 | — | — | `DRIVER_ERRORS` / `PAYLOAD_ERRORS` / `REPORTABLE_ERRORS` / `VECTOR_ERRORS` 四组窄元组 | `src/octop_memory/storage/driver_errors.py:21-64` |

- **继承/调用本底座的所有下游业务封装清单**：详见 [上下游集成总览](../integrations/index.md) 第 3 节下游注册表，逐系统字典契约见 [LLM 网关](../integrations/downstream/llm-gateway.md)、[Embedding 服务](../integrations/downstream/embedding-provider.md)、[PostgreSQL](../integrations/downstream/postgresql.md)、[Chroma](../integrations/downstream/chroma.md)、[Qdrant](../integrations/downstream/qdrant.md)。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增持久化状态表：在 `src/octop_memory/storage/backends/sqlite.py:194-454` 加 `CREATE TABLE IF NOT EXISTS` 与索引，同时在 `postgres.py` 加对应列，跑 `tests/test_backend_parity.py`；若该状态影响概览，须同步 [可观测性与故障定位](../operations/runbook-and-observability.md) 的信号表。
2. 修改 SQL 表结构：检查启动期自动建表与增量 `ALTER TABLE` 兼容迁移逻辑（PG 在初始化 advisory lock 下仅在缺列时 ALTER，`docs/agent/PROJECT_MAP.md:324-326`），并复核 [高危雷区与 ADR](../operations/pitfalls-and-adr.md) 的 schema 变更条目。
3. 修改 `LLMClient.call_llm` 签名：联动 `src/octop_memory/ports/llm/openai_compat.py:131-197` 的组装、`src/octop_memory/application/runtime.py:938-955` 的构造分支、`MockLLMClient` (`src/octop_memory/ports/llm/mock.py:40`) 与抽取/晋升/页面三处调用方，并跑 `pytest tests/test_llm_openai_compat.py`。
4. 调整缓存键构成：改 `src/octop_memory/pipeline/recall/cache.py:44-56` 后必须复核 [主干调用链全景](../overview/callchain-panorama.md) 的 `CC-03` 与 [参数组装与映射矩阵](../integrations/topology-and-mapping.md) 的 `manual_context` 字段，否则写后仍会命中陈旧结果。
