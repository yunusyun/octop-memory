---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop_memory/service.py, src/octop_memory/server/mcp.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/operations/retention.py, src/octop_memory/pipeline/lifecycle/gc.py]
symbols: [MemoryService, MemoryRuntime, memory_capture, memory_search, extract, reconcile_manual_documents, audit_runtime_errors, run_gc, generate_digest, promote_candidates]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

全量归档本仓对外业务用例与后台自动化闭环流程（`WF-*`），建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」的结构化索引。业务域划分见 [业务架构全景](../overview/business-architecture.md)，术语口径见 [领域术语表](../overview/glossary.md)，逐接口字段见 [入向接口契约全集](../contracts/api-reference.md)。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（路由 / 命令 + `路径:行号`） | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | `DOM-01` | 捕获 → 抽取 → 晋升事实闭环 | `memory_capture` (`src/octop_memory/server/mcp.py:270`)、`MemoryService.capture_turn` (`src/octop_memory/service.py:223`)、`candidate extract` (`src/octop_memory/adapters/cli/candidate_cmd.py:144`) | `Runtime.capture` → `CandidateExtractor` → [LLM 网关](../integrations/downstream/llm-gateway.md) → 五检查 `PromotionWorker` → `AtomCard` → 脏页 | `RawEvent → Candidate(pending) → AtomCard`，meta 游标推进 | [`wf-capture-extract-promote.md`](wf-capture-extract-promote.md) |
| `WF-02` | `DOM-02` | 提示召回与多源工具检索 | `MemoryService.recall` (`src/octop_memory/service.py:90`)、`memory_search` (`src/octop_memory/server/mcp.py:77`)、`recall` CLI (`src/octop_memory/adapters/cli/recall_cmd.py:47`) | cache → parse → route → atom-only gather → [Embedding 服务](../integrations/downstream/embedding-provider.md)（可选）→ rerank → diversify → suppress → budget → render | 只读；`RecallCache` 命中直接返回 | [`wf-recall.md`](wf-recall.md) |
| `WF-03` | `DOM-03` | 实体页脏标记与版本化再生成 | `page regen --dirty` (`src/octop_memory/adapters/cli/page_cmd.py:129`)、抽取完成后自动触发 (`src/octop_memory/pipeline/page/trigger.py:26`) | `mark_entity_dirty_after_promote` → `should_regenerate` → LLM 生成 → 条件 UPDATE 比对 `mutation_version` | `EntityPage.dirty=True → False`、`summary_version+1` | [`wf-page-regeneration.md`](wf-page-regeneration.md) |
| `WF-04` | `DOM-04` | 导出导入、命名空间迁移与便携包 | `export/import/migrate/backfill/portable` (`src/octop_memory/adapters/cli/__init__.py:129-139`) | `operations/migration/*` → `portable/packer|adopter|doctor` → 目标 `Memory` 后端 | 全层记录跨库复制，meta 游标不随包迁移 | [`wf-migration-portable.md`](wf-migration-portable.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码 / 降级标识前缀 | 核心控制配置键 |
|---|---|---|---|---|
| `DOM-01` 捕获与蒸馏 | `/mcp/` 的 `memory_capture`/`memory_propose`/`memory_extract`、Bridge `capture`/`extract`/`promote`、`candidate *` CLI（见 [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md)） | [LLM 网关](../integrations/downstream/llm-gateway.md) | `failure_reason`、`extractor_failed`、`[batch_too_large]`（见 [错误码字典](../contracts/error-codes.md)） | `capture.min_message_chars`、`extraction.max_candidates`、`extraction.promote`、`extraction.regen_pages`（见 [配置全集](../contracts/configuration.md)） |
| `DOM-02` 召回与检索 | `memory_search`/`memory_get`、`MemoryService.search/get`、`recall` CLI | [Embedding 服务](../integrations/downstream/embedding-provider.md)、[Chroma](../integrations/downstream/chroma.md)、[Qdrant](../integrations/downstream/qdrant.md) | `no_matches`、索引升级 `upgrade_hint`（见 [错误码字典](../contracts/error-codes.md)） | `recall.min_token_coverage`、`recall.default_max_results`、`recall.raw_policy`、`recall.layer_order` |
| `DOM-03` 页面与生命周期 | `page regen/list-dirty/edit`、`gc run`、`db vacuum/compact`、`consolidate run`、`entity dream`、`digest generate` | [PostgreSQL](../integrations/downstream/postgresql.md)（VACUUM 目标表） | `stale_snapshot`、`too_many_failures`、`backoff` | `extraction.page_regen_limit`、`gc` 保留期常量、`DEFAULT_MAX_ATOMS_PER_REGEN` |
| `DOM-04` 迁移与便携包 | `export`/`import`/`migrate`/`backfill`/`portable *` | [宿主进程](../integrations/downstream/host-processes.md) | `host-rewrite` 提示、源不可读错误 | `HERMES_HOME`、`OCTOP_MEMORY_DIR`、目标 `--dsn`/`--db` |
| `DOM-05` 空间与凭据 | `/api/admin` 12 路由、`space`/`token`/`auth`/`control` CLI | 控制库 SQLite / PG | `401/403/404` 管理错误体 | `server.host`、`server.port`、`control.*`、`admin_enabled` |

## 3. 其他业务能力索引（无独立流程页）

以下能力由宿主后台 worker 或显式 API 触发，不单独占 `WF-*` 编号，按对应组件/契约页查阅，避免生成悬空链接。

| 业务能力 | 触发入口 | 权威文档 |
|---|---|---|
| 人工文档语义治理与冲突隔离 | `MemoryService.reconcile_manual_documents` (`src/octop_memory/service.py:141-157`)、Bridge `reconcile_manual_documents` (`src/octop_memory/adapters/bridge/handlers.py:60`) | [核心引擎组件](../architecture/core-engine.md)、[术语表](../overview/glossary.md) |
| 后台新记忆复核 | `MemoryService.review_new_memory(max_atoms=20)` (`src/octop_memory/service.py:131-139`) | [核心引擎组件](../architecture/core-engine.md) |
| 运行时错误隔离审计 | `audit_runtime_errors` (`src/octop_memory/operations/retention.py:445`) | [可观测性与故障定位](../operations/runbook-and-observability.md) |
| GC / 合并 / dreaming / digest / 检查点裁剪 | `run_gc` (`src/octop_memory/pipeline/lifecycle/gc.py:98`) 等 | [异步与生命周期组件](../architecture/async-job-worker.md)、[CLI 命令契约](../contracts/api/cli-commands.md) |
| Codex 事实提议与复核证据 | `memory_propose` (`src/octop_memory/server/mcp.py:163`)、`memory_codex_related` (`:203`) | [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md) |
| 独立服务空间/令牌管理 | `GET /api/admin/spaces` (`src/octop_memory/server/admin.py:88`) 起 12 路由 | [API 服务组件](../architecture/api-service.md) |

## 4. 流程 ↔ 数据模型 ↔ 调用链交叉索引

| 流程 | 主要读写的实体 | 领域模型页 | 主干链路 | 必跑回归 |
|---|---|---|---|---|
| `WF-01` | `RawEvent` / `Candidate` / `AtomCard` | [L1/L2 模型](domain-models/atom-and-candidate.md)、[L0/L2.5/L4 模型](domain-models/raw-event-episode-journal.md) | [`CC-01`/`CC-02`](../overview/callchain-panorama.md) | `pytest tests/test_extractor.py tests/test_promotion.py` |
| `WF-02` | `RecallResult` / `MemoryNode` / `AtomCard` | [L3 与树模型](domain-models/entity-page-and-tree.md) | [`CC-03`/`CC-04`](../overview/callchain-panorama.md) | `pytest tests/test_recall_token_coverage_floor.py tests/test_server.py` |
| `WF-03` | `EntityPage` / `Entity` / `JournalEntry` | [L3 与树模型](domain-models/entity-page-and-tree.md) | [`CC-02`](../overview/callchain-panorama.md) | `pytest tests/test_entity_page_schema.py tests/test_cli_page.py` |
| `WF-04` | 全层记录 + `meta` 游标 | [模型总览](domain-models/index.md) | — | `pytest tests/test_cli_migration_gc.py tests/test_backend_parity.py` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增 `WF-*` 流程：必须在 [业务架构全景](../overview/business-architecture.md) 第 3 节、本页第 1 节与 [主干调用链全景](../overview/callchain-panorama.md) 的 `CC-*` 索引三处同步编号，并创建带符号调用树的 `business/wf-*.md` 专页。
2. 调整业务域边界：同步 [业务架构全景](../overview/business-architecture.md) 第 2 节能力矩阵、[入向接口契约全集](../contracts/api-reference.md) 的分组与 [配置全集](../contracts/configuration.md) 的键归属。
3. 变更核心实体字段：按第 4 节索引联动 [领域与数据模型总览](domain-models/index.md) 的三张字段字典与 `tests/test_backend_parity.py`，禁止只改 SQLite 后端。
4. 修改流程降级标识：同步 [错误码字典](../contracts/error-codes.md) 第 4 节与 [可观测性与故障定位](../operations/runbook-and-observability.md) 的决策树，避免排障线索与源码字面量漂移。
