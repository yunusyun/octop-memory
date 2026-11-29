---
kind: component
scope: inbound-protocol-layer
status: draft
origin: generated
source_paths: [src/octop_memory/server/app.py, src/octop_memory/server/admin.py, src/octop_memory/server/config.py, src/octop_memory/server/control.py, src/octop_memory/server/mcp.py, src/octop_memory/server/registry.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/bridge/__init__.py, src/octop_memory/adapters/dashboard/server.py, src/octop_memory/application/dashboard_data.py, src/octop_memory/adapters/cli/server_cmd.py, SERVER.md]
symbols: [TokenAuthMiddleware, build_app, build_admin_app, build_mcp, SpaceRegistry, ControlStore, load_server_config, resolve_space, Bridge, build_dispatch, serve, healthz]
upstream: [contracts/api-reference.md, architecture/index.md]
downstream: [architecture/core-engine.md, architecture/data-and-adapter.md, integrations/index.md]
---

# 接入与协议层（HTTP MCP / Admin API / JSON-RPC Bridge / Dashboard）

本仓存在四套入向协议面：独立服务 `octop-memory serve` 暴露的 Streamable HTTP MCP（`/mcp/`）与 Admin API（`/api/admin`）、OpenClaw 子进程用的 stdio JSON-RPC `octopmemory-bridge`、以及源码检出专用的本地 Dashboard FastAPI。四者都向内收敛到 `MemoryRuntime` / `Memory`，不含第二套记忆算法。逐端点入参/出参字典见 [入向接口全集](../contracts/api-reference.md) 及 [MCP 工具页](../contracts/api/mcp-tools.md)，部署形态见 [部署与运行时](../operations/deployment-and-runtime.md)。

## 1. 请求处理洋葱链（Middleware & Dispatch Call Tree）

```text
Incoming HTTP (src/octop_memory/server/app.py:36 TokenAuthMiddleware.__call__)
  ├─ [1. auth] 取 Authorization: Bearer (app.py:41-42) -> 缺失 401 {"error":"missing bearer token"}
  ├─ [2. token] ControlStore.authenticate (server/control.py:341) -> 无效/吊销 401
  ├─ [3. space] X-Octop-Space 与 token.space_id 比对 (app.py:50-53) -> 不符 403
  ├─ [4. legacy] X-Octop-Agent-Id 存在即 400 (app.py:54-56)
  ├─ [5. use] ControlStore.record_use (server/control.py:400) -> 401
  ├─ [6. context] 写入 _current_space/_current_scopes/_current_token/_current_client_name (app.py:63-68)
  ├─ [7. dispatch] /mcp -> FastMCP.streamable_http_app() (app.py:95) ；/api/admin -> build_admin_app (admin.py:47)
  ├─ [8. scope] 每个 MCP 工具先 _require("read"|"write"|"review") (server/mcp.py:60-62) -> PermissionError
  ├─ [9. offload] asyncio.to_thread(registry.call, space, _run) (server/mcp.py:124) 卸载阻塞 SQLite IO
  └─ [10. error] Bridge.handle 捕获 ValueError/PathError/REPORTABLE_ERRORS 映射 JSON-RPC 码 (adapters/bridge/handlers.py:80-94)
```

Admin 面使用独立会话鉴权：`require_session`（`src/octop_memory/server/admin.py:50-54`）校验 `admin` scope，`require_space`（`:56-58`）限制空间绑定；一次性管理码经 `redeem_admin_code`（`src/octop_memory/server/control.py:446`）兑换 7 天会话。

## 2. 路由分组与并发执行模型表

| 路由组前缀 | 端点数 | 鉴权依赖 | 并发/IO 模型 | 读缓存失效动作 | 下游模块 |
|---|---|---|---|---|---|
| `/mcp/`（Streamable HTTP，stateless） | 13 个 `@mcp.tool()`，见 [MCP 工具页](../contracts/api/mcp-tools.md) | Bearer token + `_require` scope | 全部 `asyncio.to_thread` 卸载 `registry.call`（`src/octop_memory/server/mcp.py:124`） | 写后由脏页链触发，不直接清召回缓存 | `SpaceRegistry.call`（`src/octop_memory/server/registry.py:70`）→ `MemoryRuntime` |
| `/api/admin/*` | 11 个（`src/octop_memory/server/admin.py:67-200`） | admin session | FastAPI 同步视图，`control.write_transaction()` 串行 | 令牌轮换/吊销即时生效（`control.py:349` / `:363`） | `ControlStore`（`src/octop_memory/server/control.py:120`） |
| `/healthz` | 1（`src/octop_memory/server/admin.py:67`） | 无 | 直出 `{"ok":true,"spaces":N}` | — | `ControlStore.list_spaces` |
| stdio JSON-RPC | 10 基础方法 + `build_dispatch` 扩展（`src/octop_memory/adapters/bridge/handlers.py:51-63`） | 无（同机子进程） | 单行一请求同步 `serve`（`src/octop_memory/adapters/bridge/server.py:144`） | — | `MemoryRuntime` + `dashboard_data` |
| Dashboard `/api/*` | 14 个（`/`、`/api/connect`、`/api/stats`、`/api/atoms` 等） | 无（本地诊断） | FastAPI 同步 + 直连 `sqlite3` | — | 直接读 SQLite，绕过 `Memory`（既有例外） |

四套面的公共约定：`src/octop_memory/server/config.py:37` 的 `load_server_config` 解析 `server.host/port/admin_enabled` 默认 `127.0.0.1:8790`；`resolve_space`（`:59`）按 `spaces` 映射下具体 space_id 的配置 → 显式 backend → 默认值选存储，非法 backend 抛 `ValueError("unknown space storage backend")`（`:70-71`）。`SpaceRegistry._open`（`src/octop_memory/server/registry.py:50`）按空间懒加载 `Memory`，`call`（`:70`）用每空间锁串行。

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `src/octop_memory/server/app.py` | `TokenAuthMiddleware` (`:29`)、`build_app` (`:88`)、`/mcp` 挂载 (`:110`) | ASGI 装配、Bearer 解析、ContextVar 注入、lifespan 关池 |
| `src/octop_memory/server/admin.py` | `API_PREFIX = "/api/admin"` (`:13`)、`build_admin_app` (`:47`)、`healthz` (`:67`)、`_token_payload` (`:205`) | 空间/令牌/客户端/会话管理 REST |
| `src/octop_memory/server/config.py` | `ServerConfig` (`:14`)、`ControlConfig` (`:22`)、`load_server_config` (`:37`)、`resolve_space` (`:59`) | 监听地址、控制库、空间存储解析 |
| `src/octop_memory/server/control.py` | `ControlStore` (`:120`)、`create_space` (`:215`)、`authenticate` (`:341`)、`record_use` (`:400`)、`redeem_admin_code` (`:446`) | 令牌 sha256 存储、请求计数、一次性码、空间存储冲突检测 |
| `src/octop_memory/server/mcp.py` | `build_mcp` (`:65`)、`_require` (`:60`)、`memory_search` (`:77`)、`memory_capture` (`:270`) | 13 个 MCP 工具定义与 scope 守门 |
| `src/octop_memory/server/registry.py` | `SpaceRegistry` (`:19`)、`call` (`:70`)、`runtime_config` (`:66`) | 每空间 `Memory` 懒加载与锁、共享运行时配置 |
| `src/octop_memory/adapters/bridge/handlers.py` | `Bridge` (`:38`)、`_dispatch` (`:51`)、`handle` (`:65`)、JSON-RPC 错误码 (`:28-35`) | JSON-RPC 2.0 分发与异常翻译 |
| `src/octop_memory/adapters/bridge/server.py` | `serve` (`:144`)、`_handle_one` (`:167`)、`main` (`:233`)、`_parse_bridge_config` (`:297`) | stdin/stdout 行帧循环、CLI 参数与默认库路径 |
| `src/octop_memory/adapters/bridge/__init__.py` | `PROTOCOL_VERSION = "1.0"` (`:34`) | 线协议版本，TS 客户端握手校验 |
| `src/octop_memory/adapters/dashboard/server.py` | `app` (`:39`)、`/api/stats` (`:293`)、`/api/atoms/{atom_id}` (`:463`) | 本地只读诊断，直连 SQLite |
| `src/octop_memory/application/dashboard_data.py` | `build_dispatch` (`:1153`)、`list_atoms` (`:188`) | 给 Bridge 与 Dashboard 复用的列表/统计序列化 |
| `src/octop_memory/adapters/cli/server_cmd.py` | `serve` (`:163`) | `uvicorn.run(build_app())`，host/port 取 `load_server_config()` |
| `SERVER.md` | `/mcp/` 与 `/api/admin/*` 布局 (`:9-13`)、token scopes (`:63-65`) | 独立服务权威说明 |

## 4. 上下游调用关系

- **上游调用方**：MCP 客户端（Codex / Cursor / DSH / Kiro，经 `plugins/harness` hook）、Octop 管理面板、OpenClaw TS 插件 shell（`plugins/openclaw/octopmemory/src/bridge.ts`）、Hermes 进程内 Bridge、终端用户 `octop-memory` CLI。
- **下游被调模块**：仓内 [`MemoryRuntime`](../overview/callchain-panorama.md) 与 [`Memory`](data-and-adapter.md)；外部出向字典契约见 [上下游集成总览](../integrations/index.md)。Bridge 与 Dashboard 的差异：Bridge 复用 `MemoryRuntime`，Dashboard 是唯一绕过 `Memory` 直连 SQLite 的既有例外（见 [高危雷区](../operations/pitfalls-and-adr.md)）。

## 5. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. 定义请求/响应 Schema：MCP 工具在 `src/octop_memory/server/mcp.py` 加 `@mcp.tool()`；Admin 在 `src/octop_memory/server/admin.py:47` 加视图；Bridge 在 `src/octop_memory/adapters/bridge/handlers.py:51` 注册 `_dispatch` 键。
2. 注册鉴权依赖：MCP 工具首行调 `_require`（`src/octop_memory/server/mcp.py:60`）；Admin 视图加 `Depends(require_session)`（`admin.py:50`）；二者 scope 集合必须与 `SERVER.md:63-65` 对齐。
3. 阻塞 IO 卸载：任何 SQLite/磁盘调用必须走 `asyncio.to_thread(registry.call, ...)`（`server/mcp.py:124`），禁止在事件循环内直连数据库。
4. 写后检查脏页链与缓存：新增写工具后核对 `mark_entity_dirty_after_promote`（`src/octop_memory/pipeline/page/trigger.py:26`）与 `RecallCache`（`src/octop_memory/pipeline/recall/cache.py:74`）。
5. 同步异常映射与新 scope 回归单测：`src/octop_memory/adapters/bridge/handlers.py:80-94`、`src/octop_memory/server/app.py:44-62`；跑 `pytest tests/test_server.py tests/test_bridge_server.py tests/test_dashboard_api.py tests/test_bridge_dashboard.py`。
6. 全端点清单同步更新 [入向接口全集](../contracts/api-reference.md) 与对应 `contracts/api/*.md`，严禁以省略式带过任何端点。
