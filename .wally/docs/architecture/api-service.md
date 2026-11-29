---
kind: component
scope: api-service
status: draft
origin: generated
source_paths: [src/octop_memory/server/app.py, src/octop_memory/server/mcp.py, src/octop_memory/server/admin.py, src/octop_memory/server/control.py, src/octop_memory/server/registry.py, src/octop_memory/server/config.py, src/octop_memory/adapters/cli/server_cmd.py, pyproject.toml]
symbols: [build_app, build_mcp, TokenAuthMiddleware, build_admin_app, ControlStore, SpaceRegistry, load_server_config, serve, _require, memory_search, memory_capture]
upstream: [contracts/api-reference.md, architecture/index.md]
downstream: [architecture/core-engine.md, contracts/api/mcp-and-rpc.md]
---

# API 服务组件：独立 HTTP MCP 与管理 API

`octop-memory serve` 启动的独立服务用 FastMCP（Streamable HTTP，挂载 `/mcp/`）与 FastAPI（`/api/admin`）对外提供记忆工具与空间/令牌管理；`TokenAuthMiddleware` 把 Bearer 令牌解析为 space 上下文，`SpaceRegistry` 保证每个 space 单线程串行访问 `Memory`。服务依赖 `mcp` 1.2 及以上且低于 2.0、`fastapi>=0.110`、`uvicorn[standard]>=0.29`（`pyproject.toml:49-54`），逐接口字典见 [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md)，配置见 [配置项全集](../contracts/configuration.md)。

## 1. 请求处理洋葱链（Middleware & Dispatch Call Tree）

```text
Incoming HTTP Request (Streamable HTTP MCP / Admin REST)
  ├─ [1. bearer] TokenAuthMiddleware.__call__ (src/octop_memory/server/app.py:36-45)
  │    └─ 无 Authorization -> 401 {"error":"missing bearer token"}
  ├─ [2. auth+scope] control.authenticate + get_space + record_use (app.py:46-62)
  │    └─ 令牌吊销 -> 401；X-Octop-Space 不匹配/space 未注册 -> 403；携带 X-Octop-Agent-Id -> 400
  ├─ [3. context] ContextVar 注入 _current_space/_current_scopes/_current_token/_current_client_name (app.py:63-68)
  ├─ [4. admin session] require_session (src/octop_memory/server/admin.py:50-54) -> 非 admin 会话 401
  ├─ [5. tool guard] _require(scope) (src/octop_memory/server/mcp.py:60-62) -> 缺 read/write/review 抛 PermissionError
  ├─ [6. execution] asyncio.to_thread(registry.call, space, _run) (mcp.py:124) 卸载全部阻塞 SQLite/PG IO
  │    └─ SpaceRegistry.call (src/octop_memory/server/registry.py:70-78) 每 space 一把 threading.Lock
  └─ [7. error-map] 内部异常由 MCP/FastAPI 转标准错误体；桥侧错误码见 [错误码字典](../contracts/error-codes.md)

[启动装配] serve() (src/octop_memory/adapters/cli/server_cmd.py:166-178)
  └─ uvicorn.run(build_app(), host=127.0.0.1, port=8790) (src/octop_memory/server/config.py:15-18)
       └─ build_app (src/octop_memory/server/app.py:88-114) -> ControlStore -> SpaceRegistry -> build_mcp -> mount
```

## 2. 路由分组与并发执行模型表

> 逐个端点的入参/出参字段字典统一查 [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md) 与 [入向接口契约全集](../contracts/api-reference.md)；本表聚焦架构执行特征。

| 路由组前缀 | 端点数 | 鉴权依赖 | 并发 / IO 模型 | 关联读缓存失效动作 | 下游模块 |
|---|---|---|---|---|---|
| `/mcp/` MCP Tool（搜索/读取） | 3 | `_require("read")` (`src/octop_memory/server/mcp.py:86,131,455,550`) | `to_thread` 卸载 + 每 space 锁 | 只读，`RecallCache` TTL 60s | `MemoryRuntime.memory_search` / `Memory.search_raw` |
| `/mcp/` MCP Tool（写入/捕获） | 4 | `_require("write")` (`src/octop_memory/server/mcp.py:147,175,284`) | `to_thread` + 幂等去重 `_event_key`/`_raw_key` (`mcp.py:31-57`) | 写后触发候选抽取（可选） | `MemoryService.save` / `Runtime.capture` |
| `/mcp/` MCP Tool（Codex 复核） | 4 | `_require("read")` + `_require("write")` (`src/octop_memory/server/mcp.py:198-199,207-208,237-238`) | `to_thread` + 证据归属校验 | 写 meta `codex_terminal_mode.*` | `propose_codex_facts` / `related_codex_facts` |
| `/mcp/` MCP Tool（审阅） | 3 | `_require("review")` (`src/octop_memory/server/mcp.py:481,499,527`) 或 `read` | `to_thread` + 候选状态机 | 晋升后脏页标记 | `promote_candidates` / `update_candidate_status` |
| `/api/admin` 管理 REST | 12 | `require_session` + `require_space` (`src/octop_memory/server/admin.py:50-65`) | FastAPI 同步视图，控制库事务 | 令牌轮换/吊销即时生效 | `ControlStore` |

13 个 MCP Tool 的精确锚点：`memory_search` (`src/octop_memory/server/mcp.py:77`)、`memory_get` (`:127`)、`memory_save` (`:143`)、`memory_propose` (`:163`)、`memory_codex_terminal_identity` (`:196`)、`memory_codex_related` (`:203`)、`memory_codex_review_evidence` (`:230`)、`memory_capture` (`:270`)、`memory_raws` (`:449`)、`memory_extract` (`:479`)、`memory_promote` (`:497`)、`memory_reject` (`:525`)、`memory_candidates` (`:546`)。12 个 admin 路由从 `GET /healthz` (`src/octop_memory/server/admin.py:67`) 到 `GET /api/admin/spaces/{space_id}/clients` (`:184`)，前缀常量 `API_PREFIX = "/api/admin"` (`src/octop_memory/server/admin.py:13`)。

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `src/octop_memory/server/app.py` | `TokenAuthMiddleware` (`:29`)、`build_app` (`:88`)、`lifespan` (`:98`) | ASGI 装配、鉴权中间件、资源释放顺序 |
| `src/octop_memory/server/mcp.py` | `build_mcp` (`:65`)、`_require` (`:60`)、`_event_key` (`:31`)、`_raw_key` (`:45`) | 13 个 MCP Tool 注册、scope 守门、事件幂等键 |
| `src/octop_memory/server/admin.py` | `API_PREFIX` (`:13`)、`SpaceCreate`/`TokenCreate`/`TokenUpdate`/`CodeExchange` (`:16-38`)、`build_admin_app` (`:47`) | 管理 REST 与 Pydantic 请求模型 |
| `src/octop_memory/server/control.py` | `SpaceConflictError` (`:24`)、`ControlStore` (`:123`)、`authenticate` (`:341`)、`record_use` (`:400`)、`check_storage_namespace` (`:247`) | space/token/session 控制库、命名空间预留、请求计数 |
| `src/octop_memory/server/registry.py` | `SpaceRegistry` (`:19`)、`call` (`:70`)、`close` (`:80`) | 每 space 一个 `Memory` 实例 + 互斥锁，SQLite 打开时自动 `upgrade_search_index` (`:60-62`) |
| `src/octop_memory/server/config.py` | `ServerConfig` (`:14`)、`ControlConfig` (`:22`)、`load_server_config` (`:37`)、`resolve_space` (`:59`) | 监听地址、控制库、每 space 后端与路径解析 |
| `src/octop_memory/adapters/cli/server_cmd.py` | `serve` (`:163-178`) | CLI 子命令 → uvicorn 启动 |

## 4. 上下游调用关系

- **上游调用方**：MCP 客户端（Claude Code / Codex / Cursor / Kiro / DSH，经 `plugins/harness` 安装器注册）、Octop 管理面板、`octop-memory space/token/auth/control` CLI 组、OpenClaw 的混合预取（`atomOnly: true`）。
- **下游被调模块**：仓内 `MemoryRuntime` (`src/octop_memory/application/runtime.py:86`)、`Memory` (`src/octop_memory/core.py:72`)、`ControlStore` 控制库；外部封装见 [上下游集成总览](../integrations/index.md)。
- **隔离约束**：`SpaceRegistry._open` (`src/octop_memory/server/registry.py:50-63`) 只在 `backend == "sqlite"` 且 `server.auto_upgrade_index` 为真时做索引重建，PG 跳过以避免库级写锁；每个 space 的令牌 `scopes` 默认 `["read","write"]`（`src/octop_memory/server/admin.py:25`）。

## 5. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. 定义请求/响应 Schema：在 `src/octop_memory/server/admin.py:16-38` 增 Pydantic 模型，或给 `src/octop_memory/server/mcp.py` 的 `@mcp.tool()` 函数加 `Annotated[..., Field(...)]` 约束。
2. 注册 Tool / 路由并绑定鉴权：在 `src/octop_memory/server/mcp.py:76-574` 加 `@mcp.tool()` 并显式 `_require(scope)`；阻塞磁盘/SQLite/Git IO 必须用 `asyncio.to_thread(registry.call, ...)`，禁止在事件循环内直调 `Memory`。
3. 写接口完成后检查是否需要主动失效读缓存：召回缓存键含 `atom_only`/`raw_policy`/`manual_context` (`src/octop_memory/pipeline/recall/cache.py:39-56`)，写入路径变更后复核 [系统技术架构](../overview/system-architecture.md) 第 3 节。
4. 同步补充异常映射与回归单测：桥侧错误码见 [错误码字典](../contracts/error-codes.md)，服务侧跑 `pytest tests/test_server.py`，控制库侧跑 `pytest tests/test_cli_config.py`，并在 [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md) 补逐接口字段字典。
