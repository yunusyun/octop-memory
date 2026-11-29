---
kind: component
scope: storage-and-transport
status: draft
origin: generated
source_paths: [src/octop_memory/core.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/storage/backends/sqlite.py, src/octop_memory/storage/backends/postgres.py, src/octop_memory/storage/backends/postgres_pool.py, src/octop_memory/storage/backends/postgres_legacy.py, src/octop_memory/storage/backends/namespace.py, src/octop_memory/storage/backends/fts_text.py, src/octop_memory/storage/driver_errors.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/storage/vector/chroma.py, src/octop_memory/storage/vector/qdrant.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/ports/llm/mock.py]
symbols: [Memory, MemoryBackend, SqliteMemoryBackend, PostgresMemoryBackend, SearchIndexUpgradeRequired, normalize_namespace, sqlite_database_path, acquire_pool, segment_cjk, VECTOR_ERRORS, VectorIndex, ChromaVectorIndex, QdrantVectorIndex, OpenAIEmbeddingProvider, OpenAICompatClient, MockLLMClient]
upstream: [architecture/core-engine.md, architecture/index.md]
downstream: [integrations/index.md, integrations/downstream/vector-index-backends.md]
---

# 持久化、向量索引与传输底座（数据 / 缓存 / 底座组件）

本页聚焦本地数据库、FTS 索引、命名空间隔离、连接池、可选向量索引与通用外部传输基类。`Memory`（`src/octop_memory/core.py:72`）是唯一公开存储 API，`MemoryBackend`（`src/octop_memory/storage/backends/__init__.py:99`）是后端契约 Protocol。**边界切分铁律**：具体外部下游系统组装的请求字典与返回解包字段一律在 [下游契约目录](../integrations/index.md) 独立展开，本页只描述传输底座，不省略带过。

## 1. 本地持久化契约（SQL / 文件存储）

| 表名 / 磁盘文件路径模式 | 主键 / 唯一约束 | 权威读写函数（`路径:行号`） | 事务、锁与安全约束 |
|---|---|---|---|
| `{ns}_memory_nodes` | `id` | `save_node` / `get_node`（`src/octop_memory/storage/backends/__init__.py:122` / `:126`） | 组织树，叶子仅存 `atom_id` 引用断言 |
| `{ns}_raw_events` | `id` | `save_raw` / `list_raw`（`src/octop_memory/storage/backends/__init__.py:166` / `:178`） | L0 追加，FTS 用文本投影而非原始正文 |
| `{ns}_candidates` | `id` | `save_candidate` / `update_candidate_status`（`:227` / `:248`） | 状态机 `pending/promoted/rejected/conflict/needs_review` |
| `{ns}_atoms` | `id` + `signature` | `save_atom` / `supersede_atom`（`:272` / `:291`） | 规范化事实；更正追加后继、停用旧事实（ADR-005） |
| `{ns}_entity_pages` | `entity_id` | `apply_entity_page_regen`（`:495`） | 条件 UPDATE 比对 `mutation_version`，陈旧写回返回 `stale_snapshot` |
| `{ns}_journal` / `{ns}_meta` | `id` / `key` | `append_journal` / `set_meta`（`:580` / `:616`） | 决策审计与 `extracted_ids/v1/<session>` 游标存储 |
| SQLite 主库 | 单连接 + 可重入锁 | `SqliteMemoryBackend._init_schema`（`src/octop_memory/storage/backends/sqlite.py:186`） | 全部 SQL/结果/事务/维护/close 串行化；`SCHEMA_VERSION = "2"`（`:53`） |
| FTS5 虚表 | 按版本重建 | `_create_fts_triggers`（`src/octop_memory/storage/backends/sqlite.py:545`） | 中文分词 `segment_cjk`（`src/octop_memory/storage/backends/fts_text.py:49`），图像块不进 BM25 统计 |
| PostgreSQL 共享 schema | `octop_memory` 命名空间列 | `PostgresMemoryBackend._init_schema`（`src/octop_memory/storage/backends/postgres.py:209`） | 业务池 8 连接 / 检查点池 4 连接、最多 64 等待者、30 秒 checkout 超时（`acquire_pool`，`src/octop_memory/storage/backends/postgres_pool.py:99`） |
| 旧 `harness_memory` 模式 | PG 专享 | `legacy_present` / `lock_namespace`（`src/octop_memory/storage/backends/postgres_legacy.py:61` / `:71`） | 0.9.6–0.9.11 数据开库自动拷贝；冲突仅经 `Memory.merge_legacy_schema()` 合并 |
| 配置与空间库 | `~/.octop-memory/config.json`、`control.db`、`spaces/<id>.db` | `sqlite_database_path`（`src/octop_memory/storage/backends/namespace.py:15`） | `normalize_namespace`（`:10`）小写并把非 `a-z0-9_` 替换为 `_`；注册时校验文件别名冲突 |

## 2. 缓存指纹与失效机制

| 缓存维度 | 实现细节与常量 | 源码锚点（`路径:行号`） |
|---|---|---|
| 召回结果缓存 | `RecallCache` 以 `thread_id` + `hash_query`（`src/octop_memory/pipeline/recall/cache.py:44`）为键；范围含结果上限、覆盖度、atom-only、raw 策略、会话与手动文档快照 | `src/octop_memory/pipeline/recall/cache.py:64` |
| 抽取游标 LRU | `extracted_ids/v1/<session>` 落在 `{ns}_meta`，内存 LRU 最多 16 会话；淘汰或重建时重新载入 meta | `src/octop_memory/application/runtime.py:804` / `:821` |
| 搜索索引版本 | `raw_search_index_ready` / `upgrade_search_index`；SQLite 按版本标记、PG 用版本化表达式索引 | `src/octop_memory/storage/backends/__init__.py:69-71` |
| 写后失效 | 候选晋升后经 `mark_entity_dirty_after_promote`（`src/octop_memory/pipeline/page/trigger.py:26`）置脏，页重生成成功才清 dirty | `src/octop_memory/core.py:1159` (`apply_entity_page_regen`) |
| 索引升级提示 | 历史行未建索引时显式检索返回 `upgrade_hint` 与 `warning`，低层 raw 检索抛 `SearchIndexUpgradeRequired`（`src/octop_memory/storage/backends/__init__.py:32`） | `src/octop_memory/application/runtime.py:299-306` |

## 3. 通用外部传输底座（Transport Base）

| 底座类 / 函数 | 统一鉴权头 / 签名注入 | 默认超时与重试策略 | 无外部环境时的 Fixture 替身行为 | 源码锚点 |
|---|---|---|---|---|
| `OpenAICompatClient` | 可选 `Authorization: Bearer`（`api_key` 优先 `api_key_env` 环境变量） | `timeout_seconds=60.0`，`max_retries=2`，退避 `base * 2**n`，重试 408/429/5xx | 未配置端点时 `MemoryRuntime` 用 `NoopLLMClient`，抽取降级为 `failure_reason` | `src/octop_memory/ports/llm/openai_compat.py:51` / `:161-162` |
| `MockLLMClient` | 无网络，按 `prompt` 键回放预置响应 | 无超时 | 单测注入，记录 `_RecordedCall` | `src/octop_memory/ports/llm/mock.py:40` / `:74` |
| `VectorIndex` Protocol | `ensure_collection` / `upsert` / `search` / `delete` 四方法 | 由具体实现决定 | Chroma/Qdrant 未安装时向量命中为空，关系型后端仍可用 | `src/octop_memory/storage/vector/__init__.py:49` |
| `ChromaVectorIndex` / `QdrantVectorIndex` | 集合名按命名空间派生 | 客户端自带 | 可选索引，非关系型后端替代品 | `src/octop_memory/storage/vector/chroma.py:42` / `src/octop_memory/storage/vector/qdrant.py:47` |
| `OpenAIEmbeddingProvider` | `Authorization: Bearer` + `OPENAI_API_KEY` | `timeout=10`（Ollama 为 30） | 缺 key 直接 `ValueError`；本地 SentenceTransformer 可全离线 | `src/octop_memory/storage/vector/embeddings.py:50` / `:91` |
| 可降级异常集合 | `DRIVER_ERRORS` / `PAYLOAD_ERRORS` / `REPORTABLE_ERRORS` / `VECTOR_ERRORS` | 不含 `Exception` / `BaseException` / `AssertionError` | 只在这些窄集合内降级，避免吞掉编程错误 | `src/octop_memory/storage/driver_errors.py:21` / `:38` / `:53` |

- **继承/调用本底座的全部下游业务封装清单**：详见 [上下游集成总览](../integrations/index.md) 与 [LLM 网关契约](../integrations/downstream/openai-compat-llm.md)、[嵌入服务契约](../integrations/downstream/embedding-providers.md)、[向量库契约](../integrations/downstream/vector-index-backends.md)。

## 4. 后端工厂与隔离边界

```text
Memory.__init__ (src/octop_memory/core.py:91)
  ├─ [if backend is str] _resolve_memory_backend (src/octop_memory/core.py:2235) -> SqliteMemoryBackend | PostgresMemoryBackend
  ├─ [vector] self._vector_index / self._embedding_provider (src/octop_memory/core.py:110-111) 可选注入
  ├─ [checkpointer] _ensure_checkpointer (src/octop_memory/core.py:2102) -> LangGraph saver（可选依赖）
  └─ [property] backend / namespace (src/octop_memory/core.py:120 / :125) 供上层只读访问
```

`pipeline/`、`storage/`、`domain/` 不得 import `adapters/`，`storage/` 不得 import `pipeline/`，`service.py` 不得 import bridge；约束由 `tests/test_architecture_boundaries.py` 强制（见 [构建与单测映射](../operations/dev-and-test.md)）。SQLite 与 PostgreSQL 的同一行为断言须在 `tests/test_backend_parity.py` 双向维护。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改 SQL 表结构：`src/octop_memory/storage/backends/sqlite.py:186` 与 `src/octop_memory/storage/backends/postgres.py:209` 必须同步，补 `SCHEMA_VERSION`（`sqlite.py:53`）与增量 `ALTER TABLE` 兼容迁移；跑 `pytest tests/test_backend_parity.py tests/test_sqlite.py tests/test_postgres.py`。
2. 新增持久化状态文件：若影响概览/目录状态，同步加入缓存指纹监控列表与 `EXPORT_TABLES`（`src/octop_memory/operations/migration/__init__.py`）；否则读取端命中陈旧缓存、导出丢表。
3. 改 `MemoryBackend` Protocol 签名：`src/octop_memory/storage/backends/__init__.py:99` → 两个后端实现 → `Memory`（`src/octop_memory/core.py:72`）转发方法 → [模块依赖矩阵](module-dep-matrix.md) 的高扇入底座清单。
4. 改向量/嵌入接口：`src/octop_memory/storage/vector/__init__.py:30-99` → `ChromaVectorIndex`（`chroma.py:42`）、`QdrantVectorIndex`（`qdrant.py:47`）、`embeddings.py:50` → 核对 `Memory._index_atom_vector`（`src/octop_memory/core.py:1866`）→ 跑 `pytest tests/test_vector_chroma.py`；真实后端验证仍缺失，见 [认知边界](../operations/boundary.md)。
5. 改 LLM 底座重试/请求字典：`src/octop_memory/ports/llm/openai_compat.py:131-197` → 同步 [LLM 下游契约](../integrations/downstream/openai-compat-llm.md) 的键表与 `tests/test_llm_openai_compat.py`；密钥必须走 `api_key_env`，禁止内联进 `--config-json`。
