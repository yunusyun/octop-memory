---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, .github/workflows/ci.yml, tests/conftest.py, tests/test_architecture_boundaries.py, tests/test_agent_docs.py, tests/test_backend_parity.py, tests/test_postgres.py, CONTRIBUTING.md, .python-version]
symbols: [make, pytest, ruff, mypy, uv, TEST_POSTGRES_DSN, conftest, test_architecture_boundaries, test_agent_docs, test_backend_parity]
upstream: [INDEX.md, contracts/configuration.md]
downstream: []
---

# 构建启动与单测验证手册（Agent Verification Playbook）

运行时约束是 Python 3.12+（`pyproject.toml:11`、`.python-version`），构建用 hatchling，质量门禁由 `Makefile` 统一封装，CI 只在 PR 触发并对 3.12/3.13 双版本跑 `make lint` / `make typecheck` / `make test`（`.github/workflows/ci.yml:13-57`）。所有命令均核实自仓库构建配置与 CI，未配置的检查如实写明。环境变量清单见 [配置全集](../contracts/configuration.md)，失败口径见 [错误码字典](../contracts/error-codes.md)，部署与 E2E 脚本不是单测替代品，见 [部署与运行时](deployment-and-runtime.md)。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 / 前置环境变量 |
|---|---|---|---|
| 安装依赖 | `make install`（等价 `uv sync --group dev`，无 uv 时 `pip install -e ".[dev]"`） | `Makefile:141-148`、`pyproject.toml:63-87` | Python 3.12+；建议 `uv` |
| 安装提交钩子 | `make install-hooks` | `Makefile:133-139` | 每 clone 一次；pre-commit 跑 `make all` |
| 启动服务 / CLI | `octop-memory --db ./demo.sqlite --namespace demo memory tree` | `pyproject.toml:90`、`src/octop_memory/adapters/cli/__init__.py:75` | 用临时库和通用占位路径，禁填真密钥 |
| 启动独立 HTTP MCP | `octop-memory serve --host 127.0.0.1 --port 8790` | `src/octop_memory/adapters/cli/server_cmd.py:163-178` | 可选 `[server]` extra |
| 冒烟自检 | `GET /healthz` → `{"ok": true, "spaces": N}` | `src/octop_memory/server/admin.py:67-69` | 预期 HTTP 200 |
| 格式化 | `make format`（`ruff check --fix` + `ruff format`） | `Makefile:115-119` | — |
| 静态检查 / Lint | `make lint`（`ruff check src tests` + `ruff format --check`） | `Makefile:108-113`、`pyproject.toml:132-155` | `line-length=120`、`target-version=py312` |
| 类型检查 | `make typecheck`（`mypy --strict src`） | `Makefile:121-124`、`pyproject.toml:167-196` | 对 `mcp`/`fastapi`/`psycopg` 等可选依赖忽略缺失导入 |
| 全量单测 | `make test`（`pytest --cov=octop_memory --cov-report=term-missing`） | `Makefile:126-129`、`pyproject.toml:127-130` | `testpaths=["tests"]`、`pythonpath=["src","plugins/hermes"]`、`asyncio_mode="auto"` |
| 单文件/单用例验证 | `pytest tests/test_{name}.py -k {case}` | — | 改单模块优先跑精准用例 |
| 全量交付门禁 | `make all` = `format + lint + typecheck + test` | `Makefile:105-106` | 提交前必跑；`CONTRIBUTING.md` 要求 |
| 构建发布产物 | `make build` / `uv build` | `Makefile:59-72`、`pyproject.toml:99-125` | wheel + sdist，sdist 用 allowlist |

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

> Agent 改代码后必查此表，精准运行受影响模块的回归套件。

| 被修改的源码文件 / 目录 | 必跑测试文件 | 关键测试函数 / 覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `src/octop_memory/core.py`、`types.py` | `tests/test_core.py`、`tests/test_candidate_schema.py`、`tests/test_memory_tree.py`、`tests/test_entity_page_schema.py` | 事实唯一性、树投影、页面版本列、事务 | `pytest tests/test_core.py tests/test_entity_page_schema.py` |
| `src/octop_memory/storage/backends/*` | `tests/test_backend_parity.py`、`tests/test_postgres.py`、`tests/test_vacuum.py` | SQLite/PG 同行为断言、FTS/GIN 索引、VACUUM | `TEST_POSTGRES_DSN=... pytest tests/test_backend_parity.py tests/test_postgres.py` |
| `src/octop_memory/pipeline/extractor/*`、`promotion/*` | `tests/test_extractor.py`、`tests/test_extractor_parser.py`、`tests/test_extractor_prompts.py`、`tests/test_promotion.py` | 反稀释、五检查、候选预算、失败重试 | `pytest tests/test_extractor.py tests/test_promotion.py` |
| `src/octop_memory/application/runtime.py` | `tests/test_extract_cursor_persistence.py`、`tests/test_extract_cursor_failure_retry.py`、`tests/test_extraction_rules.py` | 游标事务闭合、模型失败不推进、keep/skip 规则 | `pytest tests/test_extract_cursor_failure_retry.py` |
| `src/octop_memory/pipeline/recall/*` | `tests/test_recall_token_coverage_floor.py`、`tests/test_server.py`、`tests/test_cli_recall_thread.py` | 覆盖阈值、缓存键、atom-only、预算 | `pytest tests/test_recall_token_coverage_floor.py` |
| `src/octop_memory/server/*` | `tests/test_server.py`、`tests/test_dashboard_api.py` | Bearer 鉴权、13 Tool、12 admin 路由 | `pytest tests/test_server.py tests/test_dashboard_api.py` |
| `src/octop_memory/adapters/bridge/*` | `tests/test_bridge_server.py`、`tests/test_bridge_dashboard.py`、`tests/test_bridge_host_files.py` | stdio 帧、35 方法、路径投影、宿主文件 | `pytest tests/test_bridge_server.py tests/test_bridge_dashboard.py` |
| `src/octop_memory/adapters/cli/*` | `tests/test_cli_entry.py`、`tests/test_cli_config.py`、`tests/test_cli_memory.py`、`tests/test_cli_page.py`、`tests/test_cli_candidate.py`、`tests/test_cli_migration_gc.py` | 命令注册、全局选项优先级、各命令行为 | `pytest tests/test_cli_entry.py` |
| `src/octop_memory/ports/llm/openai_compat.py` | `tests/test_llm_openai_compat.py` | 请求字典键、重试集合、响应解包 | `pytest tests/test_llm_openai_compat.py` |
| `src/octop_memory/operations/migration/*` | `tests/test_cli_migration_gc.py`、`tests/test_backend_parity.py` | JSONL 往返、改名覆盖保护、portable 幂等 | `pytest tests/test_cli_migration_gc.py` |
| 分层 import 边界 | `tests/test_architecture_boundaries.py` | `pipeline/storage/domain` 不依赖 `adapters`、`storage` 不依赖 `pipeline` | `pytest tests/test_architecture_boundaries.py` |
| 文档与导航 | `tests/test_agent_docs.py` | 公共文档覆盖、目录契约、sdist allowlist、标题锚点 | `pytest tests/test_agent_docs.py` |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

从 `tests/conftest.py` 与核心单测提取的硬约定（Agent 新增单测必须严格复用，禁止自创破坏隔离的写法）：

1. **临时目录与数据库隔离**：用 `tmp_path` 构造临时 SQLite 库并注入 `--db`/`backend_config["db_path"]`，禁止写真实 `~/.octop-memory/memory.db`；`tests/conftest.py:11-17` 读取 `TEST_POSTGRES_DSN` 建一次性 PG 测试库。
2. **PG 用例不得静默跳过**：`tests/conftest.py:16-17` 在 `TEST_POSTGRES_DSN` 已设但专用 PG 不可用时直接 `pytest.fail("TEST_POSTGRES_DSN is set but the dedicated PostgreSQL is unavailable")`；未设时 PG 用例 skip，**skip 不等于通过**（`README.md:236`、`CONTRIBUTING.md`）。
3. **后台守护线程静默**：本仓后台任务由 CLI/宿主 tick 同步驱动，唯一常驻线程是 `HostFilesIndex` 轮询（`src/octop_memory/adapters/bridge/server.py:278`），桥相关测试须在 `finally` 调 `host_files.stop()`（`server.py:291-293`）。
4. **下游客户端 / LLM Mock 注入点**：`MockLLMClient` (`src/octop_memory/ports/llm/mock.py:40`) 按 `(key, response)` 提供确定性回复；`OpenAICompatClient` 测试用 `monkeypatch.delenv("OCTOPMEMORY_LLM_API_KEY", raising=False)` 并注入假 `urlopen`；向量索引用 fake/mock 实现，真实 Chroma/Qdrant 集成未验证（`README.md:111`）。
5. **提交禁令**：禁止提交测试生成的临时数据库、日志、向量快照、`.hmpkg`、导出 JSONL 或本机会话记录（`AGENTS.md` 工作约定、`README.md:164`）。

## 4. CI 与提交钩子

| 门禁 | 触发 | 精确行为 | 源码锚点 |
|---|---|---|---|
| GitHub Actions `quality` | PR（仅 PR，push 不重跑） | Python 3.12/3.13 矩阵 + `postgres:16` service，`TEST_POSTGRES_DSN` 指向测试库，依次 `make install` / `make lint` / `make typecheck` / `make test` | `.github/workflows/ci.yml:6-57` |
| Harness 后台复核联动 | CI 第 5 步 | 固定 commit 安装 `octop-harness` 后跑 `pytest tests/test_backend_parity.py -k HarnessManualReview` | `.github/workflows/ci.yml:59-64` |
| pre-commit 钩子 | `git commit` | `core.hooksPath=.githooks`，执行 `make all` | `Makefile:133-139` |
| 跳过钩子 | 显式环境变量 | `SKIP_PRECOMMIT=1 git commit`（仅在授权场景） | `Makefile:139` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增源码模块：在 `tests/` 加对应 `test_*.py`，补本页第 2 节映射行，并确认 `pyproject.toml:127-130` 的 `testpaths`/`pythonpath` 能发现它。
2. 修改公共行为：按 `AGENTS.md` 的文档工作流同步 `docs/agent/PROJECT_MAP.md`、`HANDOFF.md`、`DECISIONS.md`、`TEST_MATRIX.md`，并跑 `pytest tests/test_agent_docs.py` 校验文档覆盖与链接锚点。
3. 变更 SQLite/PG 任一后端：优先在 `tests/test_backend_parity.py` 加同一行为断言，用真实 `TEST_POSTGRES_DSN` 跑通并确认 PG 用例未 skip；禁止用「skip 即通过」交付。
4. 调整 lint/mypy 规则：改 `pyproject.toml:132-196` 后必须跑 `make all`，不得绕过失败钩子；新增函数内延迟 import 需符合 `PLC0415` 全局忽略注释的约定（`pyproject.toml:146-155`）。
