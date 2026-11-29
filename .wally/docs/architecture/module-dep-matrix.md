---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop_memory/__init__.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/promotion/__init__.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/core.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/server/app.py, src/octop_memory/server/registry.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/bridge/__init__.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/application/dashboard_data.py, tests/test_architecture_boundaries.py, docs/agent/PROJECT_MAP.md]
symbols: [MemoryService, MemoryRuntime, recall_for_prompt, PromotionWorker, CandidateExtractor, MemoryBackend, Memory, LLMClient, build_app, SpaceRegistry, Bridge, build_dispatch, test_engine_layers_do_not_import_adapters]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [operations/pitfalls-and-adr.md, operations/dev-and-test.md]
---

# 仓内模块依赖矩阵与影响面图谱

刻画仓内各模块之间的真实调用边、高扇入底座枢纽（修改即触发全局影响）与循环/延迟导入边界，供 Agent 评估重构与改动波及范围。分层红线由 `tests/test_architecture_boundaries.py` 强制，三仓协作边界见 `docs/agent/PROJECT_MAP.md:150-219`。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    UI["UI / CLI: src/octop_memory/adapters/cli/__init__.py:52"] --> API["API 接入: src/octop_memory/server/app.py:88"]
    BR["stdio Bridge: src/octop_memory/adapters/bridge/handlers.py:38"] --> SVC["MemoryRuntime: src/octop_memory/application/runtime.py:86"]
    API --> REG["SpaceRegistry: src/octop_memory/server/registry.py:70"]
    REG --> SVC
    UI --> SVC
    SVC --> ENG["Core pipelines: src/octop_memory/pipeline/recall/__init__.py:324"]
    SVC --> FAC["MemoryService: src/octop_memory/service.py:41"]
    FAC --> ENG
    ENG --> CORE["Memory: src/octop_memory/core.py:72"]
    SVC --> LLM["LLMClient: src/octop_memory/ports/llm/_protocol.py:50"]
    ENG --> LLM
    CORE --> STORE["MemoryBackend: src/octop_memory/storage/backends/__init__.py:99"]
    SVC --> DD["dashboard_data: src/octop_memory/application/dashboard_data.py:1153"]
    BR --> DD
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质（Import 调用 / 线程队列 / 子进程 / 共享表） | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| `adapters/cli` / `server/app` / `bridge/handlers` | `application/runtime.py` | 同步函数调用 | `MemoryRuntime.memory_search` / `capture` / `extract` | `src/octop_memory/application/runtime.py:241` / `:404` / `:529` |
| `server/mcp.py` MCP 工具 | `server/registry.py` | `asyncio.to_thread` 卸载 | `SpaceRegistry.call(space_id, fn)` | `src/octop_memory/server/mcp.py:124` / `server/registry.py:70` |
| `server/registry.py` | `core.py` | 懒加载 + 每空间锁 | `Memory(namespace, backend, backend_config)` | `src/octop_memory/server/registry.py:50` / `core.py:91` |
| `application/runtime.py` | `pipeline/extractor/` `pipeline/promotion/` `pipeline/episode/` | 函数内延迟导入（规避循环） | `CandidateExtractor.extract` / `PromotionWorker.promote` | `src/octop_memory/application/runtime.py:140` / `:614` / `src/octop_memory/pipeline/extractor/__init__.py:202` / `src/octop_memory/pipeline/promotion/__init__.py:140` |
| `service.py` `MemoryService.recall` | `pipeline/recall/__init__.py` | 直接调用（不经 Runtime 全量配置） | `recall_for_prompt` | `src/octop_memory/service.py:90` / `pipeline/recall/__init__.py:324` |
| `pipeline/recall/*` `pipeline/promotion/*` | `core.py` / `storage/backends/__init__.py` | 同步调用 + Protocol | `Memory.search_atoms` / `save_atom` | `src/octop_memory/pipeline/recall/multi_source.py:253` / `storage/backends/__init__.py:272` |
| `pipeline/extractor/` `pipeline/promotion/llm_hook` `pipeline/page/regenerator` `pipeline/episode/` | `ports/llm/_protocol.py` | 接口注入 | `LLMClient.call_llm` | `src/octop_memory/ports/llm/_protocol.py:50` / `pipeline/extractor/__init__.py:276` |
| `core.py` | `storage/backends/{sqlite,postgres}.py` | 工厂 + Protocol | `_resolve_memory_backend` | `src/octop_memory/core.py:2235` / `storage/backends/__init__.py:99` |
| `core.py` | `storage/vector/`（可选） | 实例注入 | `_index_atom_vector` / `VectorIndex.upsert` | `src/octop_memory/core.py:1866` / `storage/vector/__init__.py:65` |
| `adapters/bridge/handlers.py` | `application/dashboard_data.py` | `dict.update` 动态分发 | `build_dispatch(memory)` | `src/octop_memory/adapters/bridge/handlers.py:63` / `application/dashboard_data.py:1153` |
| `adapters/dashboard/server.py` | SQLite 表 | 直连 `sqlite3`（既有例外） | `/api/*` 视图 | `src/octop_memory/adapters/dashboard/server.py:1-7` |
| `adapters/bridge/server.py` | `application/host_files.py` | 守护线程 | `start_polling` / `stop` | `src/octop_memory/adapters/bridge/server.py:278` / `:293` |
| `service.py` | 宿主调度器回调 | 非阻塞回调（无内置队列） | `set_manual_review_scheduler` | `src/octop_memory/service.py:123` |
| `__init__.py` | `service.py` | PEP 562 懒加载 `__getattr__` | `MemoryService` | `src/octop_memory/__init__.py:34-41` |
| `adapters/cli/__init__.py` | 全部 `*_cmd.py` | `main.add_command` 注册 | 26 个命令对象 | `src/octop_memory/adapters/cli/__init__.py:114-139` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（High Fan-In — 改签名必须全仓搜索调用点并跑全量单测）**：
  1. `Memory`（`src/octop_memory/core.py:72`）：被 `service.py`、`application/runtime.py`、全部 `pipeline/*`、`server/registry.py`、`adapters/dashboard` 与 `operations/migration/*` 依赖；公开 API 变更影响所有宿主。
  2. `MemoryBackend` Protocol（`src/octop_memory/storage/backends/__init__.py:99`）：SQLite 与 PostgreSQL 两个实现 + 所有读写调用点；改方法签名必须双向维护并跑 `tests/test_backend_parity.py`。
  3. `MemoryRuntimeConfig` / `DEFAULT_*_CFG`（`src/octop_memory/application/config.py:10` / `:22-68`）：Bridge `--config-json`、CLI、Server JSON、抽取/召回/捕获/隐私策略全部读取；改默认值影响全部链路。
  4. `types.py` 的 13 个 dataclass（`src/octop_memory/types.py:15-592`）：全仓共享，改字段须同步两个后端 DDL、迁移 `_build_*`、Dashboard 序列化与对外 DTO。
  5. `LLMClient` Protocol（`src/octop_memory/ports/llm/_protocol.py:50`）：抽取器、晋升 hook、页重生成、Episode、摘要五个调用点 + Mock/OpenAICompat 两个实现。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：
  - `application/runtime.py:140` / `:614` 把 `operations.retention`、`pipeline.extractor` 等写在方法体内 import，用于规避「runtime ↔ pipeline」的循环引用；`__init__.py:34-41` 用 PEP 562 `__getattr__` 懒加载 `MemoryService`（它又会读 `__version__`，避免与 CLI 循环）。
  - `adapters/bridge/__init__.py:34` 的 `PROTOCOL_VERSION` 被 `server.py:204` 在 `_run_probe` 内局部导入，保持探针 import-light。
  - 未发现其它跨包循环 import；`tests/test_architecture_boundaries.py:25` 的 `test_engine_layers_do_not_import_adapters` 用 AST 静态阻断分层违规。
- **内嵌子仓 / 跨进程边界约定**：
  - `adapters/bridge/` 是 OpenClaw TS shell 拉起的同机 stdio 子进程（`src/octop_memory/adapters/bridge/__init__.py:1-27`），不监听 TCP；修改协议版本须同步 TS 侧 `plugins/openclaw/octopmemory/src/bridge.ts`。
  - `plugins/harness` / `plugins/hermes` / `plugins/openclaw` 是宿主适配器，复用共享 Runtime，不得复制记忆算法（`docs/agent/PROJECT_MAP.md:50`）。
  - 三仓（Octop → octop-harness → octop-memory）独立发版，本地源码集成不等于已发布用户拿到修复（`docs/agent/PROJECT_MAP.md:150-157`）。
- **单实例/并发边界**：SQLite 每 backend 单连接 + 可重入锁（`src/octop_memory/storage/backends/sqlite.py:63`）；PG 按进程与规范化 DSN 共享业务池 8 / 检查点池 4（`docs/agent/PROJECT_MAP.md:380-384`），饱和报显式错误而非无限增长。

## 4. 跨仓依赖矩阵（`repo_deps` · 单仓工作区适用）

> 本仓为**单仓模式**：`.wally/docs/` 只纳管 `octop-memory` 一个 Git 工作区，无 `repo_deps` 跨仓调用边。外部下游依赖见 [上下游集成总览](../integrations/index.md)，三仓协作的产品边界记录在 `docs/agent/PROJECT_MAP.md:150-219`（不是本仓源码内的调用边，故不填笛卡尔积占位边）。

| 源仓（`src_repo`） | 目标仓（`dst_repo`） | 依赖类型（`rpc/http/mq/sdk/db`） | 具体契约接口 / Topic / 表 | 真实证据锚点 |
|---|---|---|---|---|
| — | — | — | 单仓模式，无源码内跨仓调用边 | `docs/agent/PROJECT_MAP.md:150-157`（产品协作说明，非源码证据） |

- **跨仓环检测结论**：单仓模式无跨仓循环依赖可检测；仓内依赖为单向分层（adapters → application → pipeline/core/storage → ports/domain），未发现环。`docs/agent/PROJECT_MAP.md:22-25` 的分层约束由 `tests/test_architecture_boundaries.py` 强制。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改 `MemoryBackend` 契约：`src/octop_memory/storage/backends/__init__.py:99` → 两个后端实现 → `Memory`（`core.py:72`）转发 → 本页第 3 节高扇入清单 → `pytest tests/test_backend_parity.py tests/test_sqlite.py tests/test_postgres.py`。
2. 改共享 dataclass：`src/octop_memory/types.py` → 两个后端 DDL + 迁移 `_build_*`（`operations/migration/import_.py:123-206`）+ `dashboard_data` 序列化 + [领域模型总览](../business/domain-models/index.md) + `tests/test_types.py`。
3. 新增跨模块调用边：在第 2 节补行 → 确认未违反 `tests/test_architecture_boundaries.py:25` 的分层红线 → 在 [组件技术架构总表](index.md) 与 `.wiki-meta.json` 的 `moduleTree` 登记。
4. 改延迟导入：核对 `application/runtime.py:140` / `:614` 与 `__init__.py:34-41` 的循环引用动机，勿把 import 提到模块顶层制造环。
5. 跨仓变更：先在下层库（本仓）发布，再更新 Harness/Octop 依赖声明与 lockfile 并验证加载版本；本页不虚构 `repo_deps`，见 [高危雷区](../operations/pitfalls-and-adr.md)。
