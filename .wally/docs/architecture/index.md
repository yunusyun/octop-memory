---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop_memory/core.py, src/octop_memory/service.py, src/octop_memory/types.py, src/octop_memory/application/runtime.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/promotion/__init__.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/episode/digest.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/pipeline/lifecycle/maintenance.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/domain/retention.py, src/octop_memory/operations/migration/__init__.py, src/octop_memory/operations/retention.py, src/octop_memory/server/app.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/adapters/dashboard/server.py, pyproject.toml]
symbols: [Memory, MemoryService, MemoryRuntime, recall_for_prompt, PromotionWorker, CandidateExtractor, generate_digest, regenerate_page, run_idle_maintenance, MemoryBackend, VectorIndex, LLMClient, reconcile_manual_documents, build_app, Bridge, main, EXPORT_TABLES]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, operations/boundary.md]
---

# 组件技术架构总表

按组件运行时框架模型（Archetype）汇总全仓技术模块，并将不单独成篇的 Tier 3 工具文件完整归档，确保全仓源码目录 100% 纳入路由索引（G2 零遗漏）。分层红线见 [系统技术架构](../overview/system-architecture.md)，调用边见 [模块依赖矩阵](module-dep-matrix.md)。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `inbound-protocol` | `API Service` | `server/`、`adapters/bridge/`、`adapters/dashboard/` | `build_app`（`src/octop_memory/server/app.py:88`）、`Bridge`（`src/octop_memory/adapters/bridge/handlers.py:38`）、`app`（`src/octop_memory/adapters/dashboard/server.py:39`） | HTTP MCP / Admin API / stdio JSON-RPC / 本地 Dashboard；鉴权、scope、线程卸载、异常映射 | 外部客户端与宿主 | `MemoryRuntime` / `Memory` | [api-and-mcp-service.md](api-and-mcp-service.md) |
| `background-maintenance` | `Async/Cron Worker` | `application/host_files.py`、`pipeline/lifecycle/`、`pipeline/page/` | `start_polling`（`src/octop_memory/application/host_files.py:401`）、`run_idle_maintenance`（`src/octop_memory/pipeline/lifecycle/maintenance.py:79`）、`regenerate_dirty`（`src/octop_memory/pipeline/page/regenerator.py:255`） | 守护线程轮询、宿主调度触发的 GC/VACUUM/剪枝/页重生成/梦境审计 | 宿主后台 tick / CLI | `Memory` / LLM / 磁盘 | [async-job-worker.md](async-job-worker.md) |
| `recall-extraction-engine` | `Core Engine` | `pipeline/recall/`、`pipeline/promotion/`、`pipeline/extractor/`、`pipeline/episode/` | `recall_for_prompt`（`src/octop_memory/pipeline/recall/__init__.py:324`）、`PromotionWorker.promote`（`src/octop_memory/pipeline/promotion/__init__.py:140`）、`CandidateExtractor.extract`（`src/octop_memory/pipeline/extractor/__init__.py:202`）、`generate_digest`（`src/octop_memory/pipeline/episode/digest.py:358`） | 11 阶段召回、五检晋升、分批抽取、Episode/摘要旁路；纯计算不依赖 adapters | 编排层 | `Memory` / `LLMClient` | [core-engine.md](core-engine.md) |
| `storage-and-transport` | `Data & Adapter` | `core.py`、`storage/`、`ports/llm/`、`domain/`、`operations/` | `Memory`（`src/octop_memory/core.py:72`）、`MemoryBackend`（`src/octop_memory/storage/backends/__init__.py:99`）、`VectorIndex`（`src/octop_memory/storage/vector/__init__.py:49`）、`LLMClient`（`src/octop_memory/ports/llm/_protocol.py:50`） | SQLite/PG 参数化 SQL、FTS 投影、命名空间隔离、向量与 LLM 底座、迁移与治理 | 引擎层 / 编排层 | 磁盘 / 外部下游 | [data-and-adapter.md](data-and-adapter.md) |
| `cli-and-host-plugins` | `UI & CLI` | `adapters/cli/`、`adapters/dashboard/static/`、`plugins/` | `main`（`src/octop_memory/adapters/cli/__init__.py:52`）、`register_cli`（`plugins/hermes/octopmemory/cli.py:83`）、`installer.py`（`plugins/harness/octopmemory_harness/installer.py:739`） | Click 命令树、无构建原生 Dashboard、宿主 hook 安装 | 终端用户 / 宿主 | `Memory` / `MemoryRuntime` / MCP | [ui-and-cli.md](ui-and-cli.md) |
| `host-facade` | `Service Facade` | `service.py`、`application/runtime.py` | `MemoryService`（`src/octop_memory/service.py:41`）、`MemoryRuntime`（`src/octop_memory/application/runtime.py:86`） | Python 宿主中立编排，capture/search/get/extract/promote/reconcile 共用实现 | 全部接入层 | `pipeline/` / `Memory` | [系统技术架构](../overview/system-architecture.md) |
| `domain-governance` | `Domain Rules` | `operations/retention.py`、`domain/retention.py` | `reconcile_manual_documents`（`src/octop_memory/operations/retention.py:91`）、`is_runtime_error`（`src/octop_memory/domain/retention.py:33`） | 手动文档优先、软停用/替换候选、运行错误结构化隔离 | Service / Bridge | `Memory` / LLM | [WF-03](../business/wf-manual-document-governance.md) |
| `migration` | `Data Pipeline` | `operations/migration/` | `EXPORT_TABLES`（`src/octop_memory/operations/migration/__init__.py:29`）、`export_namespace`（`operations/migration/export.py:249`） | 版本化 JSONL、改名、`.hmpkg`、回填限流 | CLI / 宿主 | 两个后端 / 磁盘文件 | [WF-04](../business/wf-migration-portable.md) |

数据模型与类型的权威定义集中在 `src/octop_memory/types.py`（`MemoryNode` `:15`、`RawEvent` `:58`、`AtomCard` `:200`、`EntityPage` `:283`），属全部组件的共享底座；字段字典见 [领域模型总览](../business/domain-models/index.md)。打包边界由 `pyproject.toml:63-85` 定义（wheel 排除 Dashboard、sdist allowlist）。

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

所有文件数少、无需独立成篇的辅助模块、常量定义与脚本统一登记于此，供 Agent 快速定位复用函数（禁止重复造轮子）：

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `src/octop_memory/_config_io.py` | `DEFAULTS`、`load_config`、`save_config`（`:47` / `:62` / `:81`） | CLI / server config / bridge | 无 click 依赖的配置 IO，深合并默认值 |
| `src/octop_memory/_version.py` | `__version__` | `__init__.py` | 包版本（sdist 可重建） |
| `src/octop_memory/types.py` | 13 个 dataclass（`:15-592`） | 全仓 | 数据契约类型定义 |
| `src/octop_memory/application/config.py` | `DEFAULT_*_CFG`、`normalize_extraction_rule`（`:73`） | `MemoryRuntime` | 运行时策略默认值与规则截断 |
| `src/octop_memory/application/path_projection.py` | `parse_path`、`raw_to_path`（`:101` / `:167`） | Bridge / MCP `memory_get` | 虚拟文件树投影与行切片 |
| `src/octop_memory/application/dashboard_data.py` | `build_dispatch`（`:1153`） | Bridge / Dashboard | 25 个列表/统计/复核 handler 序列化 |
| `src/octop_memory/application/checkpoint_maintenance.py` | `run_checkpoint_retention`、`slim_live_checkpoints`（`:24` / `:78`） | CLI `db slim` | checkpoint 字段去重与瘦身 |
| `src/octop_memory/domain/alias.py` | `normalize_alias`（`:29`） | 晋升 / 名称解析 | 别名规范化 |
| `src/octop_memory/domain/codex_review.py` | `POLICY`（`:9`） | MCP Codex 工具 | 委托复核分类规则文本 |
| `src/octop_memory/domain/datetime.py` / `raw_search.py` / `search_terms.py` | UTC 与文本投影辅助 | 全仓 | 时间规则、raw FTS 投影、检索词扩展 |
| `src/octop_memory/pipeline/recall/{router,rerank,budget,timeout,cache,diversify,suppress,parser,fields,names,multi_source,thread_state}.py` | 各阶段函数 | `recall_for_prompt` | 11 阶段管线的子模块，详见 [核心引擎](core-engine.md) |
| `src/octop_memory/pipeline/page/{headline,prompts,trigger,user_notes}.py` | `USER_NOTES_HEADING`（`user_notes.py:33`） | 页重生成 | 标题、提示模板、脏标记、用户笔记保留 |
| `src/octop_memory/pipeline/extractor/{parser,prompts}.py` | `CAP_WARNING_TITLE`（`parser.py:53`） | 抽取器 | JSON 解析与提示模板 |
| `src/octop_memory/pipeline/promotion/{fallback,llm_hook}.py` | `run_fallback_pass`（`fallback.py:59`）、`ModelEscalationHook`（`llm_hook.py:110`） | 晋升工人 | 陈旧候选回退与模型歧义升级 |
| `src/octop_memory/pipeline/lifecycle/{gc,consolidate,vacuum,checkpoint_gc}.py` | `run_gc`（`gc.py:98`）、`compact_vacuum`（`vacuum.py:245`）、`prune_checkpoints`（`checkpoint_gc.py:56`） | CLI / 宿主 | 保留、合并、物理空间与 checkpoint 剪枝 |
| `src/octop_memory/storage/driver_errors.py` | `REPORTABLE_ERRORS` / `VECTOR_ERRORS`（`:38` / `:53`） | 全边界 | 可降级异常窄集合 |
| `src/octop_memory/storage/backends/{namespace,fts_text,postgres_pool,postgres_legacy}.py` | `normalize_namespace`（`namespace.py:10`）、`segment_cjk`（`fts_text.py:49`）、`acquire_pool`（`postgres_pool.py:99`） | 后端 | 前缀规范化、中文分词、PG 池、旧模式迁移 |
| `src/octop_memory/storage/vector/{embeddings,chroma,qdrant}.py` | 三个 Provider / 两个 Index | `Memory` | 嵌入与向量索引，见 [下游契约目录](../integrations/index.md) |
| `src/octop_memory/ports/llm/{mock,openai_compat}.py` | `MockLLMClient`（`mock.py:40`）、`OpenAICompatClient`（`openai_compat.py:51`） | 抽取/晋升/页 | 测试桩与生产 LLM 客户端 |
| `src/octop_memory/operations/migration/{preview,rename,backfill,export,import_,portable/*}.py` | `render_rename_plan`（`preview.py:26`）、`backfill_namespace`（`backfill.py:132`） | CLI | 改名预览、回填限流、便携包 |

## 3. 全仓源码目录零遗漏对账表

| 顶层/二级目录 | 目录角色 | 归档文档 | 对账锚点（`路径:行号`） |
|---|---|---|---|
| `src/octop_memory/`（根） | 包入口与共享契约 | 本页 Tier 1 / [系统技术架构](../overview/system-architecture.md) | `src/octop_memory/__init__.py:9` |
| `src/octop_memory/adapters/{bridge,cli,dashboard}` | 协议接入 | [接入层](api-and-mcp-service.md) / [UI 与 CLI](ui-and-cli.md) | `src/octop_memory/adapters/cli/__init__.py:52` |
| `src/octop_memory/application/` | 宿主中立编排 | [系统技术架构](../overview/system-architecture.md) / [后台任务](async-job-worker.md) | `src/octop_memory/application/runtime.py:86` |
| `src/octop_memory/domain/` | 共享规则 | [术语表](../overview/glossary.md) / [WF-03](../business/wf-manual-document-governance.md) | `src/octop_memory/domain/retention.py:33` |
| `src/octop_memory/operations/` 与 `operations/migration{,/portable}` | 迁移与治理 | [WF-04](../business/wf-migration-portable.md) / [WF-03](../business/wf-manual-document-governance.md) | `src/octop_memory/operations/migration/__init__.py:29` |
| `src/octop_memory/pipeline/{episode,extractor,lifecycle,page,promotion,recall}` | 算法管线 | [核心引擎](core-engine.md) / [后台任务](async-job-worker.md) | `src/octop_memory/pipeline/recall/__init__.py:324` |
| `src/octop_memory/ports/llm/` | LLM 协议 | [数据与适配层](data-and-adapter.md) / [LLM 契约](../integrations/downstream/openai-compat-llm.md) | `src/octop_memory/ports/llm/_protocol.py:50` |
| `src/octop_memory/server/` | 独立服务 | [接入层](api-and-mcp-service.md) / [WF-05](../business/wf-space-token-admin.md) | `src/octop_memory/server/app.py:88` |
| `src/octop_memory/storage/{backends,vector}` 与 `storage/` 根 | 持久化与向量 | [数据与适配层](data-and-adapter.md) | `src/octop_memory/storage/backends/__init__.py:99` |
| `plugins/{harness,hermes,openclaw}` | 外部宿主适配器 | [UI 与 CLI](ui-and-cli.md) / [集成总览](../integrations/index.md) | `plugins/harness/octopmemory_harness/installer.py:739` |
| `scripts/` | 构建/部署/E2E 脚本 | [部署与运行时](../operations/deployment-and-runtime.md) | `scripts/e2e_hermes_test.sh` |
| `evals/`、`examples/`、`assets/` | 合成评测 / 示例 / 静态资源 | [构建与单测映射](../operations/dev-and-test.md) / [认知边界](../operations/boundary.md) | `evals/recall/run.py` / `examples/basic_usage.py` |
| `docs/`、`docs/agent/` | 工程知识源（英文） | [认知边界](../operations/boundary.md) / [高危雷区](../operations/pitfalls-and-adr.md) | `docs/agent/PROJECT_MAP.md:1` |
| `tests/` | 行为测试与门禁 | [构建与单测映射](../operations/dev-and-test.md) | `tests/conftest.py:8` |
| `.github/`、`.githooks/` | CI / pre-commit | [构建与单测映射](../operations/dev-and-test.md) / [部署与运行时](../operations/deployment-and-runtime.md) | `.github/workflows/ci.yml:38` / `.githooks/pre-commit` |
| `.agent/`、`.agents/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/` | IDE/CLI 配置与技能链接 | [认知边界](../operations/boundary.md)（外部引用，不入 codewiki 正文） | `AGENTS.md`（仓库约定） |
| `.wally/`（含 `docs/apis|sqls|unittest|integration_test|devops`） | SOP 任务与外部权威页 | [INDEX.md](../INDEX.md) 外部引用清单 / [认知边界](../operations/boundary.md) | `.wally/docs/apis/index.md` |

**未映射源码目录 = 0**：上表覆盖全部顶层目录与 `src/`、`plugins/` 的全部二级源码目录；`.git/` 为 VCS 元数据、不属于源码目录。

## 4. 组件模型选型说明

- `API Service` 选 `server/` + `adapters/bridge/` + `adapters/dashboard/` 合并成篇：四套入向面共用 `MemoryRuntime`，拆分会复写同料；逐端点字典拆到 `contracts/api/*.md`。
- `Core Engine` 与 `Async/Cron Worker` 分开：前者是纯同步计算管线，后者是宿主调度与守护线程，状态机与失败语义不同。
- `Data & Adapter` 只写本地存储与通用传输底座；每个外部下游系统按 G2 要求独立成篇（[LLM 网关](../integrations/downstream/openai-compat-llm.md)、[嵌入服务](../integrations/downstream/embedding-providers.md)、[向量库](../integrations/downstream/vector-index-backends.md)）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增源码目录：必须在本页第 3 节补行（选一个归档文档）→ 在 [模块依赖矩阵](module-dep-matrix.md) 补依赖边 → 在 `.wiki-meta.json` 的 `moduleTree` / `fileToDocs` 登记 → 跑 `pytest tests/test_architecture_boundaries.py`。
2. 新增独立组件页：在第 1 节 Tier 1/2 矩阵补行 → 同步 [INDEX.md](../INDEX.md) 组件清单与 `.wiki-meta.json` 的 `pageOrder`。
3. 新增 Tier 3 工具：在第 2 节登记导出符号与调用方，避免 Agent 重复造轮子。
4. 改打包边界：`pyproject.toml:63-85` → 同步 [部署与运行时](../operations/deployment-and-runtime.md) 与 `tests/test_agent_docs.py`。
5. 目录重命名/删除：同步修正所有页面的 `source_paths` 与正文 `path:行号` 锚点（G3 引用闭包），移除失效引用后再跑门禁。
