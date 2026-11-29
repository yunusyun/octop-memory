---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop_memory/core.py, src/octop_memory/types.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/server/app.py, src/octop_memory/server/mcp.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/__init__.py, pyproject.toml]
symbols: [Memory, MemoryBackend, MemoryService, MemoryRuntime, build_app, build_mcp, Bridge, main, SearchIndexUpgradeRequired]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md]
---

# 仓内模块依赖矩阵与影响面图谱

刻画仓内模块之间的真实 import 调用边、高扇入底座枢纽与为规避循环依赖而存在的函数内延迟导入，供 Agent 评估重构波及范围；组件清单见 [组件技术架构总表](index.md)，分层红线由 `docs/agent/PROJECT_MAP.md:21-25` 与 `tests/test_architecture_boundaries.py` 静态断言，跨仓职责边界见 [认知边界声明](../operations/boundary.md)。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    PLUG["plugins 宿主插件"] --> CLI["adapters/cli"]
    PLUG --> BRIDGE["adapters/bridge"]
    BRIDGE --> APP["application/runtime"]
    CLI --> APP
    CLI --> OPS["operations/migration"]
    SRV["server HTTP MCP"] --> APP
    SRV --> CTRL["server/control"]
    APP --> SVC["service.py"]
    SVC --> CORE["core.py"]
    APP --> PIPE["pipeline 六管线"]
    PIPE --> CORE
    CORE --> STORE["storage/backends"]
    PIPE --> PORTS["ports/llm"]
    PORTS --> LLM["LLM 网关"]
    STORE --> DB["SQLite / PostgreSQL"]
    CTRL --> STORE
```

## 2. 模块 × 模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质 | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| [`adapters/cli/__init__.py`](ui-and-cli.md) | `application/`、`core.py`、`operations/` | 同步 import + Click `add_command` | `main`、`Memory` | `src/octop_memory/adapters/cli/__init__.py:10-38`、`src/octop_memory/adapters/cli/__init__.py:114-142` |
| [`adapters/bridge/handlers.py`](ui-and-cli.md) | `application/runtime.py`、`application/dashboard_data.py` | 同步 import + `_dispatch` 字符串表 | `Bridge.handle`、`build_dispatch` | `src/octop_memory/adapters/bridge/handlers.py:9-19`、`src/octop_memory/adapters/bridge/handlers.py:51-63` |
| `server/app.py` | `server/admin.py`、`server/mcp.py`、`server/control.py`、`server/registry.py` | 同步 import + ASGI mount | `build_app`、`TokenAuthMiddleware` | `src/octop_memory/server/app.py:15-26`、`src/octop_memory/server/app.py:88-114` |
| `server/mcp.py` | `application/runtime.py`、`core.py`、`server/registry.py` | 同步 import + `asyncio.to_thread` | `build_mcp`、`SpaceRegistry.call` | `src/octop_memory/server/mcp.py:17-23`、`src/octop_memory/server/mcp.py:124` |
| [`service.py`](core-engine.md) | `application/runtime.py`、`pipeline/recall/`、`core.py` | 同步 import（召回直连管线） | `MemoryService.recall`、`recall_for_prompt` | `src/octop_memory/service.py:29-34`、`src/octop_memory/service.py:113-121` |
| `application/runtime.py` | `pipeline/extractor|promotion|episode`、`ports/llm/`、`storage/backends/` | 同步 + 函数内延迟 import | `MemoryRuntime.extract`、`_build_llm_client` | `src/octop_memory/application/runtime.py:529-584`、`src/octop_memory/application/runtime.py:938-955` |
| `pipeline/recall/__init__.py` | `core.py`、`types.py`、`storage/vector/`（可选） | 同步 import + Protocol 注入 | `recall_for_prompt`、`gather_candidates` | `src/octop_memory/pipeline/recall/__init__.py:324-398` |
| `pipeline/promotion/__init__.py` | `pipeline/promotion/checks.py`、`core.py` | 同步 import | `PromotionWorker`、`promote_candidates` | `src/octop_memory/pipeline/promotion/__init__.py:115`、`src/octop_memory/core.py:1460-1501` |
| `core.py` | `storage/backends/`、`types.py` | 同步 import + `_resolve_memory_backend` 工厂 | `Memory`、`MemoryBackend` | `src/octop_memory/core.py:72-118`、`src/octop_memory/core.py:2235` |
| `storage/backends/sqlite.py` / `postgres.py` | `storage/backends/__init__.py`、`driver_errors.py` | 同步 import（实现 Protocol） | `SqliteMemoryBackend`、`SearchIndexUpgradeRequired` | `src/octop_memory/storage/backends/sqlite.py:17`、`src/octop_memory/storage/backends/postgres.py:20` |
| `operations/migration/portable/*` | `core.py`、`application/host_files.py` | 同步 import + 文件读写 | `pack_memory`、`list_sources` | `src/octop_memory/operations/migration/portable/packer.py`、`src/octop_memory/operations/migration/portable/sources.py:32` |
| `server/control.py` | `server/config.py`、`storage/backends/namespace.py` | 同步 import + 控制库事务 | `check_storage_namespace`、`ControlStore` | `src/octop_memory/server/control.py:247-267` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（改签名必须全仓搜索调用点并跑全量单测）**：
  1. `src/octop_memory/core.py` 的 `Memory`（被 `service.py`、`application/runtime.py`、`server/registry.py`、`adapters/bridge/server.py`、全部 CLI 命令与 `operations/` 依赖）：核心契约 `Memory.__init__` (`src/octop_memory/core.py:91-118`)、`Memory.store` (`src/octop_memory/core.py:133-217`)。
  2. `src/octop_memory/types.py` 的数据类（`src/octop_memory/types.py:15-591`）：被 `storage/backends/__init__.py:11-29` 的 `MemoryBackend` Protocol、六大管线与两个后端同时导入，增删字段会连锁触发建表、序列化、解析、DTO 与夹具。
  3. `src/octop_memory/application/runtime.py` 的 `MemoryRuntime`（被 `MemoryService`、`Bridge`、`server/mcp.py` 三方共用）：`capture` (`src/octop_memory/application/runtime.py:404`)、`memory_search` (`src/octop_memory/application/runtime.py:241`)、`extract` (`src/octop_memory/application/runtime.py:529`)。
  4. `src/octop_memory/storage/backends/__init__.py` 的 `MemoryBackend` Protocol 与 `SearchIndexUpgradeRequired` (`src/octop_memory/storage/backends/__init__.py:32-39`)：两个后端与 `runtime.py:43`、`raw_cmd.py:13` 共同依赖。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：
  - `src/octop_memory/__init__.py:32-44`：PEP 562 `__getattr__` 延迟暴露 `MemoryService`，避免顶层包变重并经 CLI 回读 `__version__` 形成环。
  - `src/octop_memory/service.py:320-335`：`generate_digest` 在方法体内 import `pipeline/episode/digest.py`，隔离可选管线依赖。
  - `src/octop_memory/server/mcp.py:155-157`：`memory_save` 在闭包内 import `MemoryService`，避免 MCP 装配期拉入完整服务栈。
  - `src/octop_memory/core.py:2142-2233`：checkpointer 构造按可选 LangGraph extra 分支延迟 import。
  - `pyproject.toml:146-155` 明确全局忽略 `PLC0415`，说明这些函数内 import 是刻意为之、非违规。
- **内嵌子仓 / 跨进程边界约定**：本仓无 `vendor/` 内嵌引擎；`plugins/{host}/` 是同仓不同发布单元的宿主适配器，OpenClaw 通过 `octopmemory-bridge` stdio 子进程跨进程调用（`src/octop_memory/adapters/bridge/server.py:144-164`），Hermes 在同进程内复用 `Bridge`（`docs/agent/PROJECT_MAP.md:12-19`），详见 [UI 与 CLI 组件](ui-and-cli.md)。

## 4. 跨仓依赖矩阵（`repo_deps`）

> 单仓工作区，无仓到仓代码依赖边，`repoDeps` 为空；外部下游依赖见 [上下游集成总览](../integrations/index.md)。跨产品协作（octop-memory / octop-harness / Octop）只是发布与调用职责划分（`docs/agent/PROJECT_MAP.md:150-219`），本仓源码不 import 另两仓，故不构造无源码证据的 `repo_deps` 占位边。

| 源仓（`src_repo`） | 目标仓（`dst_repo`） | 依赖类型 | 具体契约接口 | 真实证据锚点 |
|---|---|---|---|---|
| — | — | — | 单仓模式，无跨仓 import 边 | `docs/agent/PROJECT_MAP.md:152-157` |

- **跨仓环检测结论**：单仓工作区不存在跨仓循环依赖；`tests/test_architecture_boundaries.py` 仅校验仓内 import 方向。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 改 `Memory` 公共方法签名：同步 `src/octop_memory/service.py`、`src/octop_memory/application/runtime.py`、`src/octop_memory/server/registry.py:70-78`、`src/octop_memory/adapters/bridge/server.py:258-260` 与 CLI 的 `get_memory(ctx)` 调用点，并跑 `pytest tests/test_core.py`。
2. 改 `MemoryBackend` Protocol：两个后端实现必须同时改，优先在 `tests/test_backend_parity.py` 加同一行为断言，禁止只改 SQLite 造成静默分歧。
3. 新增函数内延迟 import：确认是为打破环还是可选依赖，并在 `pyproject.toml:146-155` 的注释约束下保持 `ruff` 不报错；随后更新 [高危雷区与 ADR](../operations/pitfalls-and-adr.md)。
4. 评估重构影响面时，先按 [组件技术架构总表](index.md) 定位 Archetype，再查本页第 3 节高扇入列表，最后按 [构建与单测映射](../operations/dev-and-test.md) 选精准回归套件。
