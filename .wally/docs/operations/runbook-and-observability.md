---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop_memory/server/admin.py, src/octop_memory/server/control.py, src/octop_memory/application/runtime.py, src/octop_memory/core.py, src/octop_memory/operations/retention.py, src/octop_memory/application/dashboard_data.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/adapters/dashboard/server.py, docs/agent/KNOWN_RISKS.md, SERVER.md]
symbols: [healthz, record_use, stats, get_last_extract_run, legacy_schema_status, list_journal, get_meta, manual_document_review_status, audit_runtime_errors, stats_counts, recent_journal, _run_probe, stale_snapshot, failure_reason]
upstream: [contracts/error-codes.md, operations/deployment-and-runtime.md]
downstream: [operations/pitfalls-and-adr.md, operations/boundary.md]
---

# 可观测性信号与故障定位决策树（Agent Runbook）

本仓无集中式 metrics/告警服务，可观测性由「HTTP 健康检查 + Runtime/统计只读入口 + 任务返回体中的状态字段 + Python logging」构成。本页给出诊断信号的精确读取入口，以及从常见症状到源码根因的确定性排查路径。错误码字面量全表见 [错误码字典](../contracts/error-codes.md)。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件 / 返回字段 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 存活与空间数 | `GET /healthz` | `{"ok":true,"spaces":N}` | `src/octop_memory/server/admin.py:67-69` |
| 令牌使用计数 | `ControlStore.record_use` / `GET /api/admin/spaces/{id}/clients` | `count`, `last_seen`, `revoked_at` | `src/octop_memory/server/control.py:400` / `src/octop_memory/server/admin.py:184-199` |
| 各层计数 | Runtime `stats` / Dashboard `GET /api/stats` | Raw Events / 活跃 Atoms / 已废弃 Atoms / 待审 Candidates / Episodes | `src/octop_memory/application/runtime.py:201` / `src/octop_memory/adapters/dashboard/server.py:293` |
| 统计聚合 | `dashboard_data.stats_counts` / `stats_growth` / `stats_atom_kinds` | `days` 维度增长、kind 分布 | `src/octop_memory/application/dashboard_data.py:757` / `:793` / `:844` |
| 最近抽取 | `Memory.get_last_extract_run` / `record_extract_run` | `last_extract_run` meta（不是 journal 行） | `src/octop_memory/core.py:1418` / `:1429` |
| 抽取失败/截断 | `extract` 返回体 | `failure_reason`, `cap_warning`, `llm_calls` | `src/octop_memory/application/runtime.py:644-670` / `src/octop_memory/pipeline/extractor/__init__.py:81-82` |
| 搜索索引状态 | `memory_search` 返回体 | `empty_reason`, `warning`, `upgrade_hint` | `src/octop_memory/application/runtime.py:299-306` / `:367-368` |
| 决策/审计日志 | `Memory.list_journal` / `dashboard_data.recent_journal` | `action`（如 `entity_review`、`user_edit`）、`target_atom` | `src/octop_memory/core.py:1435` / `src/octop_memory/application/dashboard_data.py:860` |
| 页重生成状态 | `EntityPage.dirty` / `regen_attempt_count` / `mutation_version` | `stale_snapshot` 拒绝原因 | `src/octop_memory/types.py:336-343` / `src/octop_memory/pipeline/page/regenerator.py:150` |
| 手动文档治理状态 | `manual_document_review_status`（只读，不调模型） | `status`, `checked`, `uncertain` | `src/octop_memory/operations/retention.py:365` / `:375` |
| 运行错误证据审计 | `audit_runtime_errors(apply=False)` | `review_atom_ids`, `review_candidate_ids` | `src/octop_memory/operations/retention.py:445` |
| 旧 PG 模式状态 | `Memory.legacy_schema_status` / `merge_legacy_schema` | `legacy_grew` 等净增长指标 | `src/octop_memory/core.py:1309` / `:1322` |
| bridge 环境探针 | `octopmemory-bridge --probe` | `ok`, `fts5`, `protocol_version`, `octop_memory_version`, `python_version` | `src/octop_memory/adapters/bridge/server.py:187-230` |
| LLM 客户端日志 | `logger.warning("LLM HTTP ... (attempt ...)")` | 重试尝试次数、HTTP 状态 | `src/octop_memory/ports/llm/openai_compat.py:182` / `:187` / `:191` |
| Bridge 处理异常 | `logger.exception("bridge handler %s failed", method)` | 方法名与异常类型 | `src/octop_memory/adapters/bridge/handlers.py:93` |
| Recall 降级 | `logger.warning("recall_for_prompt failed; degrading to empty recall")` | 驱动异常堆栈 | `src/octop_memory/pipeline/recall/__init__.py:395` |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：事实已写入，但自动召回不命中或结果为空

1. 查 `memory_search(corpus="atom")` 返回体：`empty_reason == "no_matches"` 时先确认写入是否真的生成了 `AtomCard`——`MemoryService.save()` 走 `Memory.store`（`src/octop_memory/core.py:133`），而 `memory_capture` 只落 L0，需 `memory_extract` + `memory_promote` 才有 L2（`src/octop_memory/server/mcp.py:404` / `:497`）。
2. 查 `last_extract_run` 与 `failure_reason`（`src/octop_memory/core.py:1418`、`src/octop_memory/application/runtime.py:604`）：模型不可用/批次失败会使候选不落库，游标不推进（`src/octop_memory/application/runtime.py:821`）。
3. 查 `min_token_coverage`（`src/octop_memory/application/config.py:29`）：提高后改写命中被覆盖度地板丢弃；独立服务需改 JSON 并重启（`SERVER.md:100-106`）。
4. 查 `warning` / `upgrade_hint`（`src/octop_memory/application/runtime.py:306`）：历史行 FTS 索引未建时跑 `octop-memory db upgrade-index`（`src/octop_memory/adapters/cli/db_cmd.py:57`）。
5. 查缓存键范围（`src/octop_memory/pipeline/recall/cache.py:64`）：写操作后召回缓存是否因参数变化未命中；配置变化需重建实例。
6. 确认自动注入恒 `atom_only=True`（`src/octop_memory/pipeline/recall/__init__.py:340`）：raw/page/Episode 不会兜底，显式工具检索须 `corpus="all"`。

### 症状 B：抽取任务 `failed` / `failure_reason` / `cap_warning`

1. 读 `extract` 返回体的 `failure_reason` 原文（`src/octop_memory/application/runtime.py:576` / `:670`），区分「LLM call failed」「parse failed after N attempts」「episode extractor crashed」（`:744`）。
2. 核对 `--config-json` 的 `llm.endpoint` / `model` 是否配置（`src/octop_memory/ports/llm/openai_compat.py:114-117`），`_build_llm_client` 会否降级 `NoopLLMClient`（`src/octop_memory/application/runtime.py:938-955`）；`OCTOPMEMORY_LLM_API_KEY` 是否设置（`:39`）。
3. 核对重试日志（`src/octop_memory/ports/llm/openai_compat.py:182-191`）与 `_RETRYABLE_HTTP_STATUS`（`:48`）；401/400 不重试，直接失败。
4. 若 `cap_warning` 非空，检查 `__cap_warning__` 特殊条目（`src/octop_memory/pipeline/extractor/parser.py:53`）与 `extraction.max_candidates`（`src/octop_memory/application/config.py:49`）；它不阻断已成功批次但会截断候选。
5. 用 `octop-memory candidate extract --session-id ...` 复现并对比 `llm_calls`；游标未推进时重试整轮是预期行为（`src/octop_memory/application/runtime.py:821`）。

### 症状 C：MCP 请求 401 / 403 / 409

1. `401 missing bearer token` / `invalid or revoked token` → `src/octop_memory/server/app.py:43-49`；核对 token 是否被 `revoke`（`control.py:363`）或 `rotate` 后用了旧明文（`SERVER.md:57`）。
2. `403 token is bound to another space` → `X-Octop-Space` 与 `token.space_id` 不符（`src/octop_memory/server/app.py:50-53`）；`400 omit X-Octop-Agent-Id` 是旧客户端遗留头（`:54-56`）。
3. `409 SpaceConflictError` → 同 space ID 绑定不同存储（`src/octop_memory/server/control.py:24`）；客户端须先停止、核对文件别名（`SERVER.md:34-40`），再重试；同库重试应返回 200。
4. `403 creating a space requires a global admin session` → 用 `octop-memory auth code --all` 换全局会话（`SERVER.md:126`）。

### 症状 D：实体页长期 `dirty` 或内容反复被拒

1. 查 `EntityPage.dirty` / `regen_attempt_count` / `mutation_version`（`src/octop_memory/types.py:336-343`）：成功重生成才清脏（`src/octop_memory/core.py:1159`）。
2. 若返回 `stale_snapshot`（`src/octop_memory/pipeline/page/regenerator.py:150` / `:238`）：说明写回时 revision 已被并发写入推进，属预期保护，不得改成无条件 upsert；宿主后续会重新触发脏页（ADR-043）。
3. 核对所有写入方是否维护 `mutation_version`（旧进程或直连 SQL 绕过守卫，`docs/agent/KNOWN_RISKS.md:16-19`）——Dashboard 的三个写端点（`src/octop_memory/adapters/dashboard/server.py:578` / `:611` / `:640`）是已知例外。
4. 确认用户 `## My Notes` 段被保留（`src/octop_memory/pipeline/page/user_notes.py:33` / `:67`），否则是标题字面量被改动。

## 3. 日志与审计信号速查

- `logging.basicConfig` 在 bridge `main` 中把日志写 stderr（`src/octop_memory/adapters/bridge/server.py:240-244`），TS shell 把它接进插件日志通道。
- `journal` 是业务决策轨迹而非 SQL 流水（`docs/agent/GLOSSARY.md:19`）：`entity_review`、`user_edit`、页重生成成功/失败、迁移 journal 均可按 `action` 过滤（`src/octop_memory/core.py:1435`）。
- `extract_run` 只覆盖写 `last_extract_run` meta，不追加 journal 行（`docs/agent/PROJECT_MAP.md:274`），不要用它推断每次抽取的审计事件。
- 审计工具（Dashboard `GET /api/journal`、`recent_journal`）只读，不触发模型；`manual_document_review_status` 同理（`src/octop_memory/operations/retention.py:365`）。

## 4. 确定性检查命令清单

| 检查目的 | 命令 | 预期信号 |
|---|---|---|
| 服务存活 | `curl http://127.0.0.1:8790/healthz` | `{"ok":true,"spaces":N}` |
| bridge 环境 | `octopmemory-bridge --probe` | `ok:true` 且 `fts5:true`（`server.py:218-230`） |
| 索引状态 | `octop-memory db check` / `db upgrade-index` | `StorageCheck` / 升级报告（`adapters/cli/db_cmd.py:82` / `:57`） |
| 最近抽取 | `octop-memory journal list --action entity_review` | 决策轨迹行（`core.py:1435`） |
| 单测门禁 | `make all` | format+lint+mypy+pytest 全绿（`Makefile:105`） |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增诊断信号：在 `src/octop_memory/application/runtime.py:201` 的 stats 或 `src/octop_memory/application/dashboard_data.py:757` 的聚合函数加字段 → 同步 Dashboard 前端 `#stats-grid`（`static/index.html:217`）与本页第 1 节 → 跑 `pytest tests/test_dashboard_api.py tests/test_bridge_dashboard.py`。
2. 改返回体状态字段：`src/octop_memory/application/runtime.py:644-670` 的 `failure_reason`/`cap_warning` → 同步 [错误码字典](../contracts/error-codes.md) 第 4 节与 [WF-01](../business/wf-capture-extract-promote.md)。
3. 改健康检查：`src/octop_memory/server/admin.py:67` → 同步 `SERVER.md:12` 与部署探活配置。
4. 改 `stale_snapshot` 语义：`src/octop_memory/pipeline/page/regenerator.py:150` → 同步本页症状 D 与 `tests/test_page_regen.py`；禁止回退无条件 upsert。
5. 改日志级别/格式：`src/octop_memory/adapters/bridge/server.py:240-244` → 同步 `SERVER.md` 与宿主日志通道约定；异常内容含 `api_key`/`bearer` 时必须脱敏（[配置手册](../contracts/configuration.md) 凭据安全规则）。
