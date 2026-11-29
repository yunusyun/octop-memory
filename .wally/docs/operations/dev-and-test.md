---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [Makefile, pyproject.toml, .github/workflows/ci.yml, .github/workflows/release.yml, tests/conftest.py, tests/test_architecture_boundaries.py, tests/test_backend_parity.py, tests/test_agent_docs.py, tests/test_postgres.py, tests/test_server.py, tests/test_recall_pipeline.py, .githooks/pre-commit, AGENTS.md, CONTRIBUTING.md]
symbols: [make_all, make_lint, make_typecheck, make_test, postgres_dsn, test_engine_layers_do_not_import_adapters, PUBLIC_FILES]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/boundary.md, architecture/module-dep-matrix.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

本页给出运行时版本约束、本地启动闭环与「改哪个模块跑哪些测试」的选型规则。所有命令均核实自 `Makefile`、`pyproject.toml`、`.github/workflows/` 与 `.githooks/pre-commit`。**交付门禁**：`make all`（format + lint + strict mypy + pytest），pre-commit hook 会强制执行同一门禁（`AGENTS.md` 的 Validation and delivery 节）。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 / 前置环境变量 |
|---|---|---|---|
| 安装依赖 | `make install`（`uv sync --group dev`）或 `make install-dev` | `Makefile:141-148` | Python `>=3.12`（`pyproject.toml:9`） |
| 安装 dev 组 | `uv sync --group dev` | `pyproject.toml:70-95` | 含 pytest / ruff / mypy / mcp / fastapi / psycopg / langgraph 等 |
| 安装 git hook | `make install-hooks` | `Makefile:133-139` | 每 clone 一次；`git config core.hooksPath .githooks` |
| 格式化 | `make format`（`ruff check --fix src tests` + `ruff format src tests`） | `Makefile:115-119` | 会改写工作树，hook 会把已暂存文件重新 `git add` |
| 静态检查 | `make lint`（`ruff check` + `ruff format --check`） | `Makefile:108-113` | — |
| 类型检查 | `make typecheck`（`mypy --strict src`） | `Makefile:121-124` | 仅 `src`，不含 tests |
| 全量单测 | `make test`（`pytest --cov=octop_memory --cov-report=term-missing`） | `Makefile:126-129` | 覆盖率报告缺行 |
| 一键门禁 | `make all` = `format lint typecheck test` | `Makefile:105-106` | 交付前必跑 |
| 构建产物 | `make build` / `uv build`（wheel + sdist） | `Makefile:59-72` / `pyproject.toml:63-85` | sdist 用 allowlist 排除 tests/plugins/CI |
| 单文件/单用例 | `pytest tests/test_core.py` / `pytest tests/test_recall_pipeline.py -k coverage` | — | 改单模块优先跑精准用例 |
| PG 行为测试 | `TEST_POSTGRES_DSN=... pytest tests/test_backend_parity.py` | `tests/conftest.py:11` / `.github/workflows/ci.yml:38` | 需可达真实 PG；设置但不可达时 `pytest.fail`（`:16-17`） |
| Harness 后台复核 | `uv run --no-sync pytest tests/test_backend_parity.py -k HarnessManualReview -q -rs` | `.github/workflows/ci.yml:64` | CI 额外 pin 宿主版本 |
| 启动独立服务 | `octop-memory serve --host 127.0.0.1 --port 8790` | `src/octop_memory/adapters/cli/server_cmd.py:163` | 详见 [部署与运行时](deployment-and-runtime.md) |
| 冒烟自检 | `curl http://127.0.0.1:8790/healthz` | `SERVER.md:12` | 预期 `{"ok":true,"spaces":N}` |
| 版本查询 | `make version` | `Makefile:168-170` | 从 pyproject 正则读取 |

CI（`.github/workflows/ci.yml:16-64`）在 PR 上以 Python `3.12` / `3.13` 矩阵跑 `make install → make lint → make typecheck → make test`，并起 `postgres:16` 服务注入 `TEST_POSTGRES_DSN`；release 工作流（`.github/workflows/release.yml:56-69`）额外跑 `make build`。

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

| 被修改的源码文件 / 目录 | 必跑测试文件 | 关键测试函数 / 覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `src/octop_memory/core.py`、`types.py` | `tests/test_core.py`, `tests/test_types.py`, `tests/test_memory_atom_write.py`, `tests/test_memory_tree.py`, `tests/test_memory_m2_api.py` | 事实追加/停用、组织树叶子引用、公开 API | `pytest tests/test_core.py tests/test_types.py tests/test_memory_atom_write.py tests/test_memory_tree.py` |
| `src/octop_memory/storage/backends/sqlite.py` / `postgres.py` | `tests/test_sqlite.py`, `tests/test_postgres.py`, `tests/test_backend_parity.py`, `tests/test_transaction.py` | 双后端同行为断言、参数化 SQL、事务 | `pytest tests/test_backend_parity.py tests/test_sqlite.py tests/test_postgres.py` |
| `src/octop_memory/storage/vector/*` | `tests/test_vector_chroma.py`, `tests/test_llm_client.py` | 向量索引降级、嵌入解包 | `pytest tests/test_vector_chroma.py tests/test_llm_client.py` |
| `src/octop_memory/ports/llm/*` | `tests/test_llm_client.py`, `tests/test_llm_openai_compat.py`, `tests/test_extractor.py` | 请求字典键、重试与降级 | `pytest tests/test_llm_client.py tests/test_llm_openai_compat.py tests/test_extractor.py` |
| `src/octop_memory/pipeline/extractor/*` | `tests/test_extractor.py`, `tests/test_extractor_parser.py`, `tests/test_extractor_prompts.py`, `tests/test_extract_session.py`, `tests/test_extract_cursor_persistence.py`, `tests/test_extract_cursor_failure_retry.py`, `tests/test_extraction_rules.py` | 分批、游标单事务、失败不推进 | `pytest tests/test_extract_cursor_persistence.py tests/test_extract_cursor_failure_retry.py tests/test_extraction_rules.py` |
| `src/octop_memory/pipeline/promotion/*` | `tests/test_promotion.py`, `tests/test_promotion_alias.py`, `tests/test_promotion_fallback.py`, `tests/test_promotion_llm_hook.py`, `tests/test_promotion_tree_alignment.py` | 五检规则、歧义升级、fallback | `pytest tests/test_promotion.py tests/test_promotion_fallback.py` |
| `src/octop_memory/pipeline/recall/*` | `tests/test_recall_pipeline.py`, `tests/test_recall_multi_source.py`, `tests/test_recall_rerank.py`, `tests/test_recall_budget.py`, `tests/test_recall_diversify_suppress.py`, `tests/test_recall_router_cache_timeout.py`, `tests/test_recall_token_coverage_floor.py`, `tests/test_recall_parser.py`, `tests/test_recall_formatter.py`, `tests/test_recall_risk_fixes.py`, `tests/test_recall_thread_state.py`, `tests/test_recall_tree_source.py` | 11 阶段管线、atom-only、覆盖度、缓存键 | `pytest tests/test_recall_pipeline.py tests/test_recall_token_coverage_floor.py tests/test_recall_router_cache_timeout.py` |
| `src/octop_memory/pipeline/page/*` | `tests/test_page_regen.py`, `tests/test_page_trigger.py`, `tests/test_page_headline.py`, `tests/test_page_user_notes.py`, `tests/test_entity_page_schema.py`, `tests/test_cli_page.py` | `mutation_version` 条件写回、`## My Notes` 保留 | `pytest tests/test_page_regen.py tests/test_page_user_notes.py tests/test_entity_page_schema.py` |
| `src/octop_memory/pipeline/lifecycle/*` | `tests/test_lifecycle_gc.py`, `tests/test_vacuum.py`, `tests/test_consolidate.py`, `tests/test_idle_maintenance.py`, `tests/test_checkpoint_gc.py`, `tests/test_checkpoint_gc_safety.py`, `tests/test_checkpoint_compaction.py` | GC/VACUUM/checkpoint 剪枝 | `pytest tests/test_checkpoint_gc.py tests/test_checkpoint_gc_safety.py tests/test_vacuum.py` |
| `src/octop_memory/pipeline/episode/*` | `tests/test_episode.py`, `tests/test_consolidate.py` | Episode/摘要旁路失败非致命 | `pytest tests/test_episode.py` |
| `src/octop_memory/application/runtime.py` | `tests/test_service.py`, `tests/test_bridge_extract.py`, `tests/test_manual_documents.py`, `tests/test_runtime_error_retention.py` | capture/extract/promote 编排、治理 | `pytest tests/test_service.py tests/test_bridge_extract.py tests/test_manual_documents.py` |
| `src/octop_memory/server/*` | `tests/test_server.py`, `tests/test_dashboard_api.py`, `tests/test_bridge_dashboard.py`, `tests/test_cli_entry.py` | MCP/Admin/令牌鉴权 | `pytest tests/test_server.py tests/test_dashboard_api.py` |
| `src/octop_memory/adapters/bridge/*` | `tests/test_bridge_server.py`, `tests/test_bridge_extract.py`, `tests/test_bridge_host_files.py`, `tests/test_bridge_path_projection.py`, `tests/test_bridge_dashboard.py` | JSON-RPC 码、行帧、虚拟路径 | `pytest tests/test_bridge_server.py tests/test_bridge_path_projection.py` |
| `src/octop_memory/adapters/cli/*` | `tests/test_cli_entry.py`, `tests/test_cli_memory.py`, `tests/test_cli_candidate.py`, `tests/test_cli_page.py`, `tests/test_cli_migration_gc.py`, `tests/test_cli_recall_thread.py`, `tests/test_cli_config.py`, `tests/test_cli_openclaw.py`, `tests/test_cli_review.py` | 命令注册、全局选项优先级 | `pytest tests/test_cli_entry.py tests/test_cli_config.py` |
| `src/octop_memory/operations/migration/*` | `tests/test_migration_export_import.py`, `tests/test_migration_backfill.py`, `tests/test_migration_rename_preview.py`, `tests/test_portable_sources.py`, `tests/test_portable_e2e.py` | JSONL 信封、改名、便携包 | `pytest tests/test_migration_export_import.py tests/test_portable_e2e.py` |
| `src/octop_memory/operations/retention.py` | `tests/test_manual_documents.py`, `tests/test_runtime_error_retention.py` | 语义治理、运行错误隔离 | `pytest tests/test_manual_documents.py tests/test_runtime_error_retention.py` |
| `plugins/harness/*` | `plugins/harness/tests/test_cli_platform.py`, `test_codex_install.py`, `test_ingest.py`, `test_smoke.py` | 安装器环境变量与 hook | `pytest plugins/harness/tests/` |
| `plugins/openclaw/octopmemory/src/*` | `npm ci && npm test && npm run build`（`README.md:236`） | TS 桥接与工具 schema | 在 `plugins/openclaw/octopmemory/` 执行 |
| 文档 / 架构边界 | `tests/test_agent_docs.py`, `tests/test_architecture_boundaries.py` | 公共文档链接与分层 import 红线 | `pytest tests/test_agent_docs.py tests/test_architecture_boundaries.py` |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

1. **PG 探测与失败严格性**：`postgres_dsn` fixture（`tests/conftest.py:8-18`）用 `pytest.importorskip("psycopg")`，默认 DSN 取 `TEST_POSTGRES_DSN`；连接失败时若显式设置了该变量则 `pytest.fail`（`:16-17`），否则 `skip`。**skipped PG 用例不构成 PG 验收**（`AGENTS.md` 的 SQLite and PostgreSQL gate）。
2. **双后端同断言**：任何涉及公开读写、schema、SQL、事务的改动必须在 `tests/test_backend_parity.py` 用同一断言覆盖 SQLite 与 PG（`tests/test_backend_parity.py:1-18` 说明历史「SQLite-only GC 用 `?` 占位符打 PG」的真实缺陷），不得只跑单后端。
3. **架构边界静态检查**：`tests/test_architecture_boundaries.py:25` 的 `test_engine_layers_do_not_import_adapters` 用 AST 解析 import，强制 `domain/pipeline/storage` 不依赖 adapters；新增分层违规在单测阶段即失败。
4. **文档契约检查**：`tests/test_agent_docs.py:10-24` 的 `PUBLIC_FILES` 列表覆盖 AGENTS/CONTRIBUTING/README/docs/agent 与插件 README，校验公共文档链接与小节锚点；改标题或移动文件须同步导航与锚点。
5. **Mock / LLM 注入**：`MockLLMClient`（`src/octop_memory/ports/llm/mock.py:40`）按 prompt 键回放预置响应，`NoopLLMClient`（`src/octop_memory/ports/llm/_protocol.py:95`）用于验证无模型降级；`OpenAICompatClient(retry_backoff_seconds=0)` 用于消除重试等待（`src/octop_memory/ports/llm/openai_compat.py:83`）。
6. **守护线程与临时目录**：涉及 `--host-files-root` 的测试须显式停止 `HostFilesIndex.stop()`（`src/octop_memory/application/host_files.py:432`），避免轮询线程竞争临时库；checkpoint 测试用临时 SQLite 文件与自动备份（`src/octop_memory/adapters/cli/slim_cmd.py:36-47`）。
7. **提交禁令**：禁止提交测试生成的临时数据库、日志、向量快照、`.hmpkg` 导出或本机会话记录（`AGENTS.md` Working practices）；pre-commit hook 会跑 `make all` 并把格式化后的已暂存文件重新 `git add`（`.githooks/pre-commit`）。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 改构建门禁：`Makefile:105-129` → 同步 `.githooks/pre-commit`、`.github/workflows/ci.yml:48-57` 与 `CONTRIBUTING.md`；放宽 `make all` 会使 CI 与本地验收分叉。
- 改依赖组：`pyproject.toml:34-95` → 同步 `uv.lock`、CI 安装步骤与 [配置手册](../contracts/configuration.md)；新增运行依赖须先说明理由（CODEBUDDY.md/仓库约定）。
- 新增源码模块：在 `tests/test_architecture_boundaries.py` 的 `_python_files` 覆盖范围确认边界 → 在第 2 节补映射 → 在 [模块依赖矩阵](../architecture/module-dep-matrix.md) 登记依赖边。
- 改 PG 相关行为：必须真实 `TEST_POSTGRES_DSN` 且确认相关 PG 用例未 skip；`AGENTS.md` 明确「green library suite + skipped PG cases 不构成跨仓验收」。
- 交付前：先跑受影响模块精准用例（第 2 节），再跑 `make all`，记录跳过的用例与原因，不把未验证状态标为通过。
