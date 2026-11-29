---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop_memory/core.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/server/mcp.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/storage/backends/sqlite.py, src/octop_memory/operations/migration/portable/packer.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/_version.py, src/octop_memory/ports/llm/mock.py, pyproject.toml]
symbols: [Memory, MemoryService, MemoryRuntime, build_mcp, main, Bridge, run_fallback_pass, SqliteMemoryBackend, pack_memory, OpenAICompatClient, MockLLMClient]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md]
---

# 组件技术架构总表

按运行时框架模型（Archetype）汇总全仓技术模块：5 个独立成篇的核心组件分别匹配 `API 服务` / `定时与异步 Worker` / `核心引擎` / `DAO 与传输底座` / `UI-CLI`，其余管线与子包在本页 Tier 2、Tier 3 表中完整归档，确保全仓源码目录 100% 纳入路由索引。分层红线见 [系统技术架构](../overview/system-architecture.md)，模块间真实调用边见 [模块依赖矩阵](module-dep-matrix.md)。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `core-engine` | `Core Engine` | `src/octop_memory/core.py`、`service.py`、`application/runtime.py`、`pipeline/` | `Memory.__init__` (`src/octop_memory/core.py:91`)、`MemoryService.recall` (`src/octop_memory/service.py:90`)、`MemoryRuntime.extract` (`src/octop_memory/application/runtime.py:529`) | 事实写入、抽取/晋升/召回/页面管线、数据契约门禁 | 宿主 / CLI / 桥 / MCP | `storage/`、`ports/llm/` | [`core-engine.md`](core-engine.md) |
| `api-service` | `API Service` | `src/octop_memory/server/` | `build_app` (`src/octop_memory/server/app.py:88`)、`build_mcp` (`src/octop_memory/server/mcp.py:65`) | Bearer 鉴权、13 个 MCP Tool、12 个 admin 路由、每空间单实例锁 | MCP 客户端 / 管理面板 | `SpaceRegistry` → `Memory` | [`api-service.md`](api-service.md) |
| `async-job-worker` | `Async/Cron Worker` | `src/octop_memory/pipeline/lifecycle/`、`application/checkpoint_maintenance.py` | `run_fallback_pass` (`src/octop_memory/pipeline/promotion/fallback.py:59`)、`run_idle_maintenance` (`src/octop_memory/pipeline/lifecycle/maintenance.py:79`) | GC、VACUUM/compact、consolidate、dreaming、digest、检查点裁剪 | CLI 定时命令 / 宿主后台 tick | `core.py`、`storage/backends/` | [`async-job-worker.md`](async-job-worker.md) |
| `data-and-adapter` | `Data & Adapter` | `src/octop_memory/storage/`、`ports/llm/` | `SqliteMemoryBackend` (`src/octop_memory/storage/backends/sqlite.py`)、`OpenAICompatClient.from_config` (`src/octop_memory/ports/llm/openai_compat.py:103`) | 参数化 SQL、FTS5/GIN、命名空间、连接池、LLM/Embedding 传输底座 | `core.py`、召回管线 | 磁盘 / PostgreSQL / LLM 网关 | [`data-and-adapter.md`](data-and-adapter.md) |
| `ui-and-cli` | `UI & CLI` | `src/octop_memory/adapters/cli/`、`adapters/bridge/`、`adapters/dashboard/`、`plugins/` | `main` (`src/octop_memory/adapters/cli/__init__.py:75`)、`Bridge.handle` (`src/octop_memory/adapters/bridge/handlers.py:65`) | 26 组 Click 命令、stdio JSON-RPC 35 方法、源码版 dashboard、宿主插件 | 终端 / OpenClaw / Hermes | `MemoryRuntime` / `Memory` | [`ui-and-cli.md`](ui-and-cli.md) |
| `recall-pipeline` | `Core Engine`（Tier 2 子管线） | `src/octop_memory/pipeline/recall/` | `recall_for_prompt` (`src/octop_memory/pipeline/recall/__init__.py:324`) | 缓存→解析→路由→源收集→重排→多样→去重→预算→渲染 | `MemoryService.recall` / `MemoryRuntime.memory_search` | `core.py` 检索、可选向量索引 | [`core-engine.md`](core-engine.md)、[`business/wf-recall.md`](../business/wf-recall.md) |
| `extract-promote-pipelines` | `Core Engine`（Tier 2 子管线） | `pipeline/extractor/`、`promotion/`、`episode/`、`page/` | `CandidateExtractor` (`src/octop_memory/pipeline/extractor/__init__.py:158`)、`PromotionWorker` (`src/octop_memory/pipeline/promotion/__init__.py:115`) | 候选抽取、五检查晋升、Episode 并行抽取、脏页再生成 | `MemoryRuntime.extract` / CLI | `ports/llm/`、`core.py` | [`business/wf-capture-extract-promote.md`](../business/wf-capture-extract-promote.md) |
| `migration-ops` | `Data & Adapter`（Tier 2 子模块） | `src/octop_memory/operations/` | `pack_memory` (`src/octop_memory/operations/migration/portable/packer.py`)、`audit_runtime_errors` (`src/octop_memory/operations/retention.py:445`) | JSONL 导入导出、命名空间迁移、历史回填、`.hmpkg`、运行时错误治理 | CLI `export/import/migrate/portable/backfill` | `Memory`、宿主文件 | [`data-and-adapter.md`](data-and-adapter.md)、[`business/wf-migration-portable.md`](../business/wf-migration-portable.md) |
| `standalone-control` | `API Service`（Tier 2 子模块） | `src/octop_memory/server/control.py`、`admin.py`、`registry.py` | `ControlStore.authenticate` (`src/octop_memory/server/control.py:341`)、`SpaceRegistry.call` (`src/octop_memory/server/registry.py:70`) | space/token/session 管理、请求计数、命名空间预留、每空间锁 | `build_app` / admin 路由 | control SQLite 库 | [`api-service.md`](api-service.md) |

## 2. 全仓源码目录归档表（零遗漏对账）

> 顶层与二级目录逐项登记，未映射源码目录为 `0`；运行期与仓外边界另见 [认知边界声明](../operations/boundary.md)。

| 目录 / 文件（仓库根相对） | 角色 | 归档页 |
|---|---|---|
| `src/octop_memory/core.py`、`types.py`、`service.py`、`__init__.py`、`py.typed` | 公共 API 与数据契约 | [`core-engine.md`](core-engine.md)、[领域模型总览](../business/domain-models/index.md) |
| `src/octop_memory/_config_io.py`、`_version.py` | 配置 IO 与版本元数据 | 本页 Tier 3 表、[配置全集](../contracts/configuration.md) |
| `src/octop_memory/adapters/`（`bridge/`、`cli/`、`dashboard/`） | 协议与交互适配 | [`ui-and-cli.md`](ui-and-cli.md) |
| `src/octop_memory/application/` | 宿主中立编排、路径投影、宿主文件索引、检查点维护 | [`core-engine.md`](core-engine.md)、[`async-job-worker.md`](async-job-worker.md) |
| `src/octop_memory/domain/` | 别名、时间、raw 搜索文本、Codex 复核策略、留存键 | 本页 Tier 3 表、[术语表](../overview/glossary.md) |
| `src/octop_memory/operations/`（`migration/`、`migration/portable/`） | 迁移、导出、便携包、留存治理 | [`data-and-adapter.md`](data-and-adapter.md) |
| `src/octop_memory/pipeline/`（`episode/`、`extractor/`、`lifecycle/`、`page/`、`promotion/`、`recall/`） | 六大业务管线 | [`core-engine.md`](core-engine.md)、[`async-job-worker.md`](async-job-worker.md) |
| `src/octop_memory/ports/llm/` | LLM 客户端协议与实现 | [`data-and-adapter.md`](data-and-adapter.md)、[LLM 网关契约](../integrations/downstream/llm-gateway.md) |
| `src/octop_memory/server/` | 独立 HTTP MCP 与管理 API | [`api-service.md`](api-service.md) |
| `src/octop_memory/storage/`（`backends/`、`vector/`） | 关系/向量存储与驱动错误分组 | [`data-and-adapter.md`](data-and-adapter.md) |
| `plugins/`（`openclaw/`、`hermes/`、`harness/`） | 外部宿主适配器与终端客户端安装器 | [`ui-and-cli.md`](ui-and-cli.md)、[边界声明](../operations/boundary.md) |
| `tests/`、`evals/`（`recall/`、`routing/`） | 行为测试与合成召回评测 | [构建与单测映射](../operations/dev-and-test.md) |
| `examples/` | 公共 API 示例 | [构建与单测映射](../operations/dev-and-test.md) |
| `scripts/` | 构建、部署、E2E 与维护启动器 | [部署与运行时](../operations/deployment-and-runtime.md) |
| `docs/`（`agent/`） | 工程权威知识（PROJECT_MAP/GLOSSARY/DECISIONS/TEST_MATRIX） | [边界声明](../operations/boundary.md)、[术语表](../overview/glossary.md) |
| `assets/`、`README.md`、`README_CN.md`、`AGENTS.md`、`CONTRIBUTING.md`、`CHANGELOG.md`、`SERVER.md`、`SECURITY.md`、`LICENSE` | 文档与许可 | [边界声明](../operations/boundary.md) |
| `pyproject.toml`、`uv.lock`、`Makefile`、`.python-version`、`.editorconfig`、`.gitignore` | 构建、依赖与质量门禁 | [构建与单测映射](../operations/dev-and-test.md) |
| `.github/`（`workflows/`、`ISSUE_TEMPLATE/`、`copilot-instructions.md`）、`.githooks/` | CI 与提交钩子 | [构建与单测映射](../operations/dev-and-test.md) |
| `.wally/`（`docs/` SOP 页、`core/`、`versions/`、`scripts/`）、`.agent/`、`.agents/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/` | SOP 工作区与 IDE 规则/技能镜像 | [边界声明](../operations/boundary.md) |

## 3. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `src/octop_memory/_version.py` | `__version__` (`src/octop_memory/_version.py:1-16`) | `__init__.py`、CLI `--version` | 由 hatch-vcs 生成的发布版本号 |
| `src/octop_memory/ports/llm/mock.py` | `MockLLMClient` | `tests/`、`candidate extract --dev-llm` | 无网络 LLM 替身，供单测与开发态抽取 |
| `src/octop_memory/storage/driver_errors.py` | `DRIVER_ERRORS`、`PAYLOAD_ERRORS`、`REPORTABLE_ERRORS`、`VECTOR_ERRORS` (`src/octop_memory/storage/driver_errors.py:21-64`) | 桥、向量索引、后端边界 | 允许降级的异常元组白名单 |
| `src/octop_memory/application/path_projection.py` | `raw_to_path`、`PathError` (`src/octop_memory/application/path_projection.py:93`) | `memory_search`、`memory_get`、`server/mcp.py` | 虚拟路径投影与非法路径校验 |
| `src/octop_memory/application/host_files.py` | `DEFAULT_HOST_FILE_GLOBS` (`src/octop_memory/application/host_files.py:70`)、`HostFilesIndex` | stdio 桥、召回多源 | 宿主 Markdown 快照索引（独立 SQLite） |
| `src/octop_memory/domain/datetime.py`、`alias.py`、`codex_review.py`、`raw_search.py`、`search_terms.py` | UTC 解析、别名归一、Codex 复核策略、raw 搜索文本投影 | 抽取器、晋升、召回 | 跨管线共享的小工具与常量 |
| `src/octop_memory/adapters/bridge/__init__.py` | `PROTOCOL_VERSION` | 桥握手、OpenClaw `--probe` | JSON-RPC 协议版本常量 |
| `src/octop_memory/storage/backends/namespace.py` | `sqlite_database_path`、`DEFAULT_SQLITE_DB_PATH` (`src/octop_memory/storage/backends/namespace.py:7`) | `core.py`、`server/config.py` | SQLite 命名空间表前缀与路径规范化 |
| `scripts/memory-slim`、`scripts/deploy-openclaw.sh`、`scripts/e2e_hermes_test.sh`、`scripts/e2e_openclaw_test.sh`、`scripts/build-hermes-plugin.sh` | 部署与 E2E 启动器 | 运维 | 非单测替代品，见 [部署与运行时](../operations/deployment-and-runtime.md) |

## 4. 组件选型说明（Archetype 映射依据）

分类依据是框架机制而非目录名：`server/` 使用 FastMCP/FastAPI + `asyncio.to_thread`，故归 `API Service`；`pipeline/lifecycle/` 与 `application/checkpoint_maintenance.py` 由 CLI 命令或宿主定时 tick 驱动、无长驻守护进程，故归 `Async/Cron Worker`；`core.py` + `pipeline/recall|extractor|promotion|page` 承载事实与算法门禁，归 `Core Engine`；`storage/` + `ports/llm/` 是持久化与传输底座，归 `Data & Adapter`；`adapters/` 中的 Click/JSON-RPC/dashboard 与 `plugins/` 宿主钩子统一归 `UI-CLI`。该映射与 [系统技术架构](../overview/system-architecture.md) 第 1 节分层图一一对应。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增二级源码目录：必须在本页第 2 节登记归档页，并在 [模块依赖矩阵](module-dep-matrix.md) 补依赖边，同时在 [认知边界声明](../operations/boundary.md) 复核是否属于仓外黑盒。
2. 新增独立成篇组件：按对应 Archetype 模板写 `architecture/{comp}.md`，同步 [组件注册表](../INDEX.md) 第 3 节与本页第 1 节，并确认 `pageOrder` 收录。
3. 拆分或合并 Tier 3 工具：改动后跑 `pytest tests/test_architecture_boundaries.py` 确认 import 方向未破坏，并更新 [构建与单测映射](../operations/dev-and-test.md) 的模块→测试表。
4. 修改 `pyproject.toml:99-125` 的 wheel/sdist 包含清单时，须同步第 2 节目录表，否则源码 checkout 与发布产物会漂移。
