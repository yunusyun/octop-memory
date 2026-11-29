---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/server/admin.py, src/octop_memory/server/app.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/service.py, src/octop_memory/__init__.py, pyproject.toml]
symbols: [build_mcp, build_admin_app, TokenAuthMiddleware, Bridge, main, MemoryService, Memory, API_PREFIX, PROTOCOL_VERSION]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（Inbound API / RPC / MCP / CLI Reference）

> **完整性与拆分规则**：覆盖本仓对外暴露的**全部**入向接口（HTTP REST、Streamable HTTP MCP Tool、stdio JSON-RPC、Click CLI 子命令与 Python 公共 API），逐个登记不得省略。接口总数远超 20 个，本页保留「公共协议约定 + 全量接口路由总表」，按业务分组拆子文件 [CLI 命令契约](api/cli-commands.md) 与 [MCP 与 RPC 契约](api/mcp-and-rpc.md) 展开逐接口参数字典。

接口协议形态有四套：`/mcp/` 的 Streamable HTTP MCP（13 Tool）、`/api/admin` 的 FastAPI REST（12 路由）、`octopmemory-bridge` 的 stdio 行帧 JSON-RPC（35 方法）、`octop-memory` 的 Click CLI（26 个顶层组 / 命令）；另有 Python 公共 API `Memory` / `MemoryService`（`src/octop_memory/__init__.py:47-54`）。统一入口脚本见 `pyproject.toml:89-91`，分层见 [系统技术架构](../overview/system-architecture.md)。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| MCP 认证凭据提取 | `Authorization` 头以 `Bearer ` 前缀携带令牌，由 `TokenAuthMiddleware` 解析；缺头返回 401 | `src/octop_memory/server/app.py:36-45` |
| MCP 租户/资源归属校验 | 令牌绑定 space；`X-Octop-Space` 必须一致；`X-Octop-Agent-Id` 被拒；`record_use` 计数 | `src/octop_memory/server/app.py:50-62` |
| MCP Tool scope | `_require(scope)` 校验 `read` / `write` / `review` 三类 scope | `src/octop_memory/server/mcp.py:60-62` |
| Admin 会话鉴权 | `require_session` 校验 Bearer 会话且含 `admin` scope，`require_space` 校验 space 归属 | `src/octop_memory/server/admin.py:50-65` |
| REST 前缀 | `API_PREFIX = "/api/admin"` | `src/octop_memory/server/admin.py:13` |
| JSON-RPC 包络 | 请求 `{"jsonrpc":"2.0","id":...,"method":...,"params":{...}}`；成功/错误包络见 [宿主进程契约](../integrations/downstream/host-processes.md) | `src/octop_memory/adapters/bridge/handlers.py:65-113` |
| CLI 全局选项优先级 | CLI 标志 > 环境变量 > `config.json` > 代码默认值 | `src/octop_memory/adapters/cli/__init__.py:94-111` |
| 标准成功与错误包络 | MCP 返回 `{"hits":[...],"total":int,"empty_reason":...}`；REST 返回 Pydantic 模型字典；错误码见 [错误码字典](error-codes.md) | `src/octop_memory/server/mcp.py:106-122`、`src/octop_memory/service.py:167-177` |
| 并发执行模型 | 所有阻塞 IO 用 `asyncio.to_thread(registry.call, space, _run)`，每 space 一把锁 | `src/octop_memory/server/mcp.py:124`、`src/octop_memory/server/registry.py:70-78` |

## 2. 全量入向接口路由总表（Master Inbound Inventory）

| 分组 | 协议 / 方法 | 精确路径 / Action / Tool / 命令 | 鉴权级别 | 执行模式 | Handler 锚点 | 下游调用链落点 |
|---|---|---|---|---|---|---|
| MCP | Tool | `memory_search` | `read` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:77` | `MemoryRuntime.memory_search` / `Memory.search_raw` |
| MCP | Tool | `memory_get` | `read` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:127` | `MemoryRuntime.memory_get` |
| MCP | Tool | `memory_save` | `write` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:143` | `MemoryService.save` |
| MCP | Tool | `memory_propose` | `write`（含 target 时 `read`） | `to_thread` 同步 | `src/octop_memory/server/mcp.py:163` | `propose_codex_facts` / `propose_quote` |
| MCP | Tool | `memory_codex_terminal_identity` | `read`+`write` | 直出 | `src/octop_memory/server/mcp.py:196` | ContextVar 回显 |
| MCP | Tool | `memory_codex_related` | `read`+`write` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:203` | `related_codex_facts` |
| MCP | Tool | `memory_codex_review_evidence` | `read`+`write` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:230` | `get_raw` 证据校验 |
| MCP | Tool | `memory_capture` | `write` | `to_thread` + 可选 extract | `src/octop_memory/server/mcp.py:270` | `Runtime.capture` |
| MCP | Tool | `memory_raws` | `read` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:449` | `list_raw` / `search_raw` |
| MCP | Tool | `memory_extract` | `review` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:479` | `Runtime.extract` |
| MCP | Tool | `memory_promote` | `review` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:497` | `promote_candidates` |
| MCP | Tool | `memory_reject` | `review` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:525` | `update_candidate_status` |
| MCP | Tool | `memory_candidates` | `read` | `to_thread` 同步 | `src/octop_memory/server/mcp.py:546` | `list_candidates` |
| Admin REST | `GET` | `/healthz` | 无 | 同步 | `src/octop_memory/server/admin.py:67` | `control.list_spaces` |
| Admin REST | `POST` | `/api/admin/session/exchange` | 一次性 code | 同步 | `src/octop_memory/server/admin.py:71` | `redeem_admin_code` |
| Admin REST | `GET` | `/api/admin/session` | admin 会话 | 同步 | `src/octop_memory/server/admin.py:84` | `verify_session` |
| Admin REST | `GET` / `POST` | `/api/admin/spaces` | admin 会话 | 同步 | `src/octop_memory/server/admin.py:88`,`:99` | `list_spaces` / `create_space` |
| Admin REST | `GET` / `POST` | `/api/admin/spaces/{space_id}/tokens` | admin 会话 + space | 同步 | `src/octop_memory/server/admin.py:115`,`:120` | `list_tokens` / `create_token` |
| Admin REST | `GET` | `/api/admin/spaces/{space_id}/tokens/{token_id}/codex-status` | admin 会话 + space | 同步 | `src/octop_memory/server/admin.py:134` | `get_codex_terminal_status` |
| Admin REST | `PATCH` | `/api/admin/tokens/{token_id}` | admin 会话 | 同步 | `src/octop_memory/server/admin.py:145` | `update_token` |
| Admin REST | `POST` | `/api/admin/tokens/{token_id}/rotate` | admin 会话 | 同步 | `src/octop_memory/server/admin.py:163` | `rotate` |
| Admin REST | `DELETE` | `/api/admin/tokens/{token_id}` | admin 会话 | 同步 | `src/octop_memory/server/admin.py:178` | `revoke` |
| Admin REST | `GET` | `/api/admin/spaces/{space_id}/clients` | admin 会话 + space | 同步 | `src/octop_memory/server/admin.py:184` | `record_use` 聚合 |
| stdio JSON-RPC | line-frame | 35 方法（`handshake`/`stats`/`reindex`/`memory_search`/`memory_get`/`capture`/`extract`/`promote`/`reconcile_manual_documents`/`manual_document_review_status` + 25 dashboard 方法） | 由宿主进程隔离 | 同步逐行 | `src/octop_memory/adapters/bridge/handlers.py:51-63` | [MCP 与 RPC 契约](api/mcp-and-rpc.md) §4 |
| Click CLI | 26 顶层组/命令 | 见 [CLI 命令契约](api/cli-commands.md) 全量表 | 本地文件系统 | 同步 | `src/octop_memory/adapters/cli/__init__.py:114-142` | `Memory` / `operations/` |
| Python API | import | `Memory` / `MemoryService` / `MemoryNode` / `ThreadState` / `ThreadSummary` | 进程内 | 同步 | `src/octop_memory/__init__.py:47-54` | `core.py` / `service.py` |

## 3. 代表性逐接口入参/出参精确契约（Endpoint Schemas）

### `memory_search` — 空间内记忆检索

- **入口与编排链**：`src/octop_memory/server/mcp.py:77` (`memory_search`) → `src/octop_memory/application/runtime.py:241` (`MemoryRuntime.memory_search`)，关联流程 [WF-02](../business/wf-recall.md)。
- **入参字典 / Schema**：

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| body | `query` | `str` | 是 | `not query.strip()` 抛 `ValueError` | 检索文本 |
| body | `corpus` | `str` | 否 | `"atom"`；枚举 `atom|raw|all|memory|wiki|sessions` | `raw` 走 `Memory.search_raw`，`atom` 置 `atomOnly=true` |
| body | `max_results` | `int` | 否 | `8`，`Field(ge=1)` | 结果上限，进入召回缓存键 |

- **出参结构**：`{"hits":[{"path","score","snippet","layer","role_hint","occurred_at","source_id"}], "total":int, "empty_reason": str|null, "corpus": str}`（构造 `src/octop_memory/server/mcp.py:106-122`）。
- **错误分支**：`400`（空 query，`mcp.py:90`）｜`401/403`（Bearer/space，`src/octop_memory/server/app.py:41-58`）。

### `POST /api/admin/spaces` — 创建空间

- **入口与编排链**：`src/octop_memory/server/admin.py:99-114` (`create_space`) → `ControlStore.create_space` (`src/octop_memory/server/control.py:215`)。
- **入参模型 `SpaceCreate`**（`src/octop_memory/server/admin.py:16-20`）：

| 字段名 | 类型 | 必填 | 默认值 / 约束 | 含义 |
|---|---|---|---|---|
| `space_id` | `str` | 是 | 非空 | 空间唯一标识 |
| `display_name` | `str` | 否 | `""` | 展示名 |
| `backend` | `str|None` | 否 | `None` → 回落配置 | `sqlite|postgres` |
| `backend_config` | `dict|None` | 否 | `None` | PG 只接受 `dsn`，SQLite 只接受 `db_path` |

- **出参结构**：`_token_payload`/space 字典（`src/octop_memory/server/admin.py:205-227`）；错误分支 `401`（无 admin 会话）、`403`（session 绑定别 space）、`409`（`SpaceConflictError`，`src/octop_memory/server/control.py:24`）。

## 4. 分组拆分与计数对账

| 接口族 | 数量 | 完整枚举位置 | 逐接口 Schema 位置 |
|---|---|---|---|
| MCP Tool | 13 | 本页第 2 节 | [MCP 与 RPC 契约](api/mcp-and-rpc.md) §2 |
| Admin REST | 12 | 本页第 2 节 | [MCP 与 RPC 契约](api/mcp-and-rpc.md) §3 |
| Bridge JSON-RPC | 35 | [MCP 与 RPC 契约](api/mcp-and-rpc.md) §4 | 同页 §4 |
| Click CLI 顶层组/命令 | 26（`main.add_command` 序列） | [CLI 命令契约](api/cli-commands.md) §2 | 同页 §2/§3 |
| Python 公共 API | 5 导出符号 | `src/octop_memory/__init__.py:47-54` | [核心引擎组件](../architecture/core-engine.md) |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增或修改本仓对外接口或命令：先在 [CLI 命令契约](api/cli-commands.md) / [MCP 与 RPC 契约](api/mcp-and-rpc.md) 补逐接口字段字典，再改本页第 2 节总表与第 4 节计数，最后登记 [错误码字典](error-codes.md)。
2. 注册路由并绑定鉴权：阻塞磁盘/SQLite/PG IO 必须走 `asyncio.to_thread` (`src/octop_memory/server/mcp.py:124`)；新增 MCP Tool 必须显式 `_require(scope)` (`mcp.py:60-62`)。
3. 写接口完成后检查是否需要主动失效读缓存：`src/octop_memory/pipeline/recall/cache.py:39-56` 的缓存键构成，详见 [参数组装与映射矩阵](../integrations/topology-and-mapping.md)。
4. 同步补充异常映射与路由回归单测：`pytest tests/test_server.py tests/test_cli_entry.py tests/test_bridge_server.py`，并复核 [构建与单测映射](../operations/dev-and-test.md)。
