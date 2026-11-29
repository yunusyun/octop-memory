---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop_memory/service.py, src/octop_memory/core.py, src/octop_memory/application/runtime.py, src/octop_memory/server/mcp.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/operations/retention.py, src/octop_memory/operations/migration/__init__.py, src/octop_memory/server/control.py, docs/agent/PROJECT_MAP.md]
symbols: [MemoryService, Memory, MemoryRuntime, memory_capture, recall_for_prompt, CandidateExtractor, reconcile_manual_documents, EXPORT_TABLES, ControlStore]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

本页是全仓业务用例的总索引：`octop-memory` 作为可嵌入的长期记忆库，向 Python 宿主、MCP 客户端、JSON-RPC Bridge、CLI 与宿主插件提供「捕获 → 抽取 → 晋升 → 召回 → 治理 → 迁移」六类能力。全量 `WF-*` 流程、触发入口、下游扇出与数据模型在此交叉索引；逐流程符号调用树与精确阈值见各专页。入向端点见 [入向接口全集](../contracts/api-reference.md)，配置键见 [配置手册](../contracts/configuration.md)。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（路由 / 定时器 / 命令 + `路径:行号`） | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | 记忆写入 | 会话捕获 → 候选抽取 → 晋升为规范化事实 | MCP `memory_capture`（`src/octop_memory/server/mcp.py:270`）、Bridge `capture`（`src/octop_memory/adapters/bridge/handlers.py:57`）、`MemoryService.save`（`src/octop_memory/service.py:196`） | `Runtime.capture` → `Memory.add_raw_batch`（`src/octop_memory/core.py:341`）→ `CandidateExtractor`（`src/octop_memory/pipeline/extractor/__init__.py:158`）→ `PromotionWorker`（`src/octop_memory/pipeline/promotion/__init__.py:115`）→ 脏页链 → [LLM 网关](../integrations/downstream/openai-compat-llm.md) | `RawEvent` → `Candidate` → `AtomCard` → `EntityPage.dirty` | [wf-capture-extract-promote.md](wf-capture-extract-promote.md) |
| `WF-02` | 记忆读取 | 提示词召回与显式工具检索 | `MemoryService.recall`（`src/octop_memory/service.py:90`）、MCP `memory_search`（`src/octop_memory/server/mcp.py:77`）、`Memory.recall`（`src/octop_memory/core.py:295`） | `recall_for_prompt`（`src/octop_memory/pipeline/recall/__init__.py:324`）→ cache/parse/route/gather/rerank/diversify/suppress/budget/render；显式检索走 `MemoryRuntime.memory_search`（`src/octop_memory/application/runtime.py:241`） | `RecallResult.{snippets,rendered}`，只读 | [wf-recall.md](wf-recall.md) |
| `WF-03` | 事实治理 | 用户文档优先治理与运行时错误隔离 | `MemoryService.reconcile_manual_documents`（`src/octop_memory/service.py:141`）、`review_new_memory`（`:131`）、Bridge dispatch（`handlers.py:60-61`） | `operations.retention.reconcile_manual_documents`（`src/octop_memory/operations/retention.py:91`）→ 语义模型 → 软停用/替换候选/journal；`audit_runtime_errors`（`:445`）旁路 | `manual_documents/v1`、旧 atom 软停用、`ConflictCandidate` | [wf-manual-document-governance.md](wf-manual-document-governance.md) |
| `WF-04` | 数据迁移 | 版本化 JSONL 迁移与 `.hmpkg` 便携包 | `memory export/import/migrate/backfill`（`src/octop_memory/adapters/cli/migration_cmd.py:46` / `:84` / `:161` / `:225`）、`portable *`（`src/octop_memory/adapters/cli/portable_cmd.py:30-229`） | `export_namespace`（`src/octop_memory/operations/migration/export.py:249`）→ `import_.py` → `rename.py` → `portable/{sources,packer,adopter,doctor}.py` | `EXPORT_TABLES`（`src/octop_memory/operations/migration/__init__.py:29`）、迁移 journal | [wf-migration-portable.md](wf-migration-portable.md) |
| `WF-05` | 服务治理 | 独立服务的空间、令牌与管理员会话 | `space/token/auth/control/serve`（`src/octop_memory/adapters/cli/server_cmd.py:20-163`）、Admin API（`src/octop_memory/server/admin.py:67-200`） | `ControlStore`（`src/octop_memory/server/control.py:120`）→ `resolve_space`（`src/octop_memory/server/config.py:59`）→ `SpaceRegistry`（`src/octop_memory/server/registry.py:19`）→ `TokenAuthMiddleware`（`src/octop_memory/server/app.py:29`） | `Space` / `Token` / `Session` | [wf-space-token-admin.md](wf-space-token-admin.md) |

后台维护类任务（脏页重生成、实体梦境、GC、VACUUM、checkpoint 剪枝、宿主文件轮询、摘要生成、backfill）不单独列为 `WF-*`，统一归档在 [后台维护与定时任务](../architecture/async-job-worker.md) 的任务全集表，避免与在线业务流程复写同料。

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码 / 降级标识前缀 | 核心控制配置键 |
|---|---|---|---|---|
| 记忆写入 | MCP `memory_capture` / `memory_save` / `memory_extract` / `memory_promote` / `memory_reject`；Bridge `capture/extract/promote`；CLI `memory store` / `candidate extract` | [LLM 网关](../integrations/downstream/openai-compat-llm.md)、[嵌入/向量库](../integrations/index.md) | `failure_reason`、`cap_warning`、`__cap_warning__`、`stale_snapshot`、`[batch_too_large]`（见 [错误码字典](../contracts/error-codes.md)） | `extraction.max_candidates`（20）、`max_tokens`（2048）、`promote`（true）、`regen_pages`（true）、`page_regen_limit`（5） |
| 记忆读取 | MCP `memory_search` / `memory_get` / `memory_raws`；Bridge `memory_search/memory_get`；CLI `recall`；Python `MemoryService.recall/search` | 可选 [向量索引](../integrations/downstream/vector-index-backends.md) | `no_matches`、`upgrade_hint`、`SearchIndexUpgradeRequired` | `recall.min_token_coverage`（0.0）、`default_max_results`（5）、`raw_policy`（fallback）、`layer_order` |
| 事实治理 | Bridge/Python `reconcile_manual_documents` / `manual_document_review_status` | 语义模型（同 LLM 网关） | `uncertain`、`unavailable`、`review_atom_ids`、`review_candidate_ids` | `manual_documents/v1` 版本快照、100 atom / 100000 字符上限 |
| 数据迁移 | CLI `export/import/migrate/backfill/portable` | 无网络下游（本地文件与两个后端） | `SpaceConflictError`、SQLite/PG 参数 `ValueError` | `EXPORT_VERSION=1`、`normalize_namespace` |
| 服务治理 | `/mcp/`、`/api/admin/*`、`/healthz` | 无 | `401 missing bearer token` / `403 token is bound to another space` / `409` 冲突 | `server.host`=`127.0.0.1`、`port`=`8790`、`admin_enabled`=true |

全量端点与参数字典见 [入向接口全集](../contracts/api-reference.md)；错误码、异常传播与降级标识的完整字面量表见 [错误码字典](../contracts/error-codes.md)。

## 3. 全局不变量与触发角色

- **触发角色**：Python 宿主（`MemoryService`，`src/octop_memory/service.py:41`）、MCP 客户端（Codex/Cursor/DSH/Kiro，`src/octop_memory/server/mcp.py:65`）、OpenClaw TS 插件 shell 的 stdio Bridge（`src/octop_memory/adapters/bridge/handlers.py:38`）、Hermes 进程内 Bridge、终端用户 CLI（`src/octop_memory/adapters/cli/__init__.py:52`）、宿主后台 worker（调度器回调，`service.py:123`）。
- **写入不变量**：候选与抽取游标单事务提交（`src/octop_memory/application/runtime.py:821`）；事实更正只追加后继并停用旧 atom（`src/octop_memory/core.py:715`）；`RawEvent` 追加不可变（`src/octop_memory/types.py:58`）。
- **读取不变量**：自动注入只用规范化 atom（`src/octop_memory/pipeline/recall/__init__.py:340`）；当前会话 raw 恒排除；raw 兜底只作用于显式工具检索。
- **分层不变量**：`pipeline/storage/domain` 不依赖 `adapters`，`storage` 不依赖 `pipeline`，`service` 不依赖 bridge（`docs/agent/PROJECT_MAP.md:22-25`），由 `tests/test_architecture_boundaries.py` 强制。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增/删除 `WF-*` 流程：先更新本页第 1 节 → 在 `business/` 下新建对应流程专页（须含符号调用树、精确 `if/else` 阈值、状态机与共变清单）→ 同步 [业务架构全景](../overview/business-architecture.md) 的 `WF-*` 总表、[INDEX.md](../INDEX.md) 意图路由与 `.wiki-meta.json` 的 `pageOrder`。
- 改任一流程业务规则：按各专页第 5 节的联动链执行，并核对 [主干调用链全景](../overview/callchain-panorama.md) 与对应 `contracts/api/*.md`。
- 改错误码/降级字面量：同步 [错误码字典](../contracts/error-codes.md)、[配置手册](../contracts/configuration.md) 与 `tests/test_runtime_error_retention.py`。
- 改配置键：同步 `src/octop_memory/application/config.py:22-68`、`docs/agent/PROJECT_MAP.md` 运行时设置表与本页第 2 节。
- 交付前跑全量门禁：`make all`（format + lint + strict mypy + pytest），见 [构建与单测映射](../operations/dev-and-test.md)。
