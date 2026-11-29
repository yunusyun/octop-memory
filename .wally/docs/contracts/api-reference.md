---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/server/admin.py, src/octop_memory/server/app.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/application/dashboard_data.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/adapters/dashboard/server.py, src/octop_memory/server/config.py, SERVER.md, pyproject.toml]
symbols: [build_mcp, build_admin_app, build_app, Bridge.handle, build_dispatch, main, load_server_config, API_PREFIX]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [contracts/api/mcp-tools.md, contracts/api/admin-http.md, contracts/error-codes.md]
---

# 入向接口契约全集（Inbound API / MCP / JSON-RPC / CLI / Dashboard）

> **完整性与拆分规则**：覆盖本仓对外暴露的**全部**入向接口，共 **13 个 MCP Tool + 12 个 Admin/健康 HTTP 端点 + 35 个 JSON-RPC 方法 + 26 个 CLI 根命令（含子命令）+ 14 个 Dashboard HTTP 端点**，总计逾 100 个。因总数 `> 20`，本页保留「公共协议约定 + 全量接口路由总表」，逐接口参数字典按业务分组拆到 `contracts/api/` 下 5 个子页，严禁以省略式带过任何端点。

本仓协议面由 `build_app`（`src/octop_memory/server/app.py:88`）装配：`/mcp` 挂 Streamable HTTP MCP（`:110`），`/api/admin` 由 `build_admin_app`（`src/octop_memory/server/admin.py:47`）提供，前缀常量 `API_PREFIX = "/api/admin"`（`:13`）。MCP 路径固定 `/`（`src/octop_memory/server/mcp.py:71`），默认监听 `127.0.0.1:8790`（`src/octop_memory/server/config.py:44-48`）。CLI 与 Bridge 是两个独立 console script（`pyproject.toml:89-91`）。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| MCP 鉴权凭据提取 | `Authorization: Bearer <plaintext>`，缺失即 `401 {"error":"missing bearer token"}` | `src/octop_memory/server/app.py:41-45` |
| MCP 令牌校验 | `ControlStore.authenticate` + `record_use`；`X-Octop-Space` 必须匹配绑定，否则 403 | `src/octop_memory/server/app.py:46-62` |
| MCP 工具级 scope | `_require("read"\|"write"\|"review")`，缺失抛 `PermissionError` | `src/octop_memory/server/mcp.py:60-62` |
| Admin 鉴权 | `require_session` 校验 `admin` scope；`require_space` 限制空间绑定 | `src/octop_memory/server/admin.py:50-58` |
| JSON-RPC 包络 | `{"jsonrpc":"2.0","id":...,"method":...,"params":{...}}` → `{"jsonrpc":"2.0","id":...,"result":...}` 或 `error:{code,message}` | `src/octop_memory/adapters/bridge/handlers.py:65-96` / `:108-113` |
| Bridge 线协议 | `PROTOCOL_VERSION = "1.0"`，TS 客户端 handshake 校验 | `src/octop_memory/adapters/bridge/__init__.py:34` |
| CLI 全局选项优先级 | CLI 标志 > `OCTOP_MEMORY_*` 环境变量 > `~/.octop-memory/config.json` > 默认值 | `src/octop_memory/adapters/cli/__init__.py:94-111` |
| Dashboard | 本地只读诊断，无鉴权、直连 SQLite（既有例外） | `src/octop_memory/adapters/dashboard/server.py:1-7` |
| 成功/错误码 | HTTP 200/400/401/403/404/409；JSON-RPC 保留段 `-32700..-32603` 与应用段 `-32010..-32012` | `src/octop_memory/server/admin.py:53` / `src/octop_memory/adapters/bridge/handlers.py:28-35` |

## 2. 全量入向接口路由总表（Master Inbound Inventory）

| 分组 | 协议 / 方法 | 精确路径 / Action / Tool / 命令（全量） | 鉴权级别 | 执行模式 | Handler 符号与源码锚点 | 逐接口契约页 |
|---|---|---|---|---|---|---|
| MCP | `tool` | `memory_search` | `read` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:77` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_get` | `read` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:127` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_save` | `write` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:143` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_propose` | `write`（+ 可选 `read`） | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:163` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_codex_terminal_identity` | `read`+`write` | 直出 | `src/octop_memory/server/mcp.py:196` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_codex_related` | `read`+`write` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:203` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_codex_review_evidence` | `read`+`write` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:230` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_capture` | `write` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:270` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_raws` | `read` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:449` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_extract` | `review` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:479` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_promote` | `review` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:497` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_reject` | `review` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:525` | [mcp-tools.md](api/mcp-tools.md) |
| MCP | `tool` | `memory_candidates` | `read` | 同步（`to_thread`） | `src/octop_memory/server/mcp.py:546` | [mcp-tools.md](api/mcp-tools.md) |
| Admin | `GET` | `/healthz` | 无 | 直出 | `src/octop_memory/server/admin.py:67` | [admin-http.md](api/admin-http.md) |
| Admin | `POST` | `/api/admin/session/exchange` | 一次性码 | 同步 | `src/octop_memory/server/admin.py:71` | [admin-http.md](api/admin-http.md) |
| Admin | `GET` | `/api/admin/session` | admin session | 同步 | `src/octop_memory/server/admin.py:84` | [admin-http.md](api/admin-http.md) |
| Admin | `GET` | `/api/admin/spaces` | admin session | 同步 | `src/octop_memory/server/admin.py:88` | [admin-http.md](api/admin-http.md) |
| Admin | `POST` | `/api/admin/spaces` | 全局 admin | 事务 | `src/octop_memory/server/admin.py:99` | [admin-http.md](api/admin-http.md) |
| Admin | `GET` | `/api/admin/spaces/{space_id}/tokens` | admin session | 同步 | `src/octop_memory/server/admin.py:115` | [admin-http.md](api/admin-http.md) |
| Admin | `POST` | `/api/admin/spaces/{space_id}/tokens` | admin session | 事务 | `src/octop_memory/server/admin.py:120` | [admin-http.md](api/admin-http.md) |
| Admin | `GET` | `/api/admin/spaces/{space_id}/tokens/{token_id}/codex-status` | admin session | 同步 | `src/octop_memory/server/admin.py:134` | [admin-http.md](api/admin-http.md) |
| Admin | `PATCH` | `/api/admin/tokens/{token_id}` | admin session | 事务 | `src/octop_memory/server/admin.py:145` | [admin-http.md](api/admin-http.md) |
| Admin | `POST` | `/api/admin/tokens/{token_id}/rotate` | admin session | 事务 | `src/octop_memory/server/admin.py:163` | [admin-http.md](api/admin-http.md) |
| Admin | `DELETE` | `/api/admin/tokens/{token_id}` | admin session | 事务 | `src/octop_memory/server/admin.py:178` | [admin-http.md](api/admin-http.md) |
| Admin | `GET` | `/api/admin/spaces/{space_id}/clients` | admin session | 同步 | `src/octop_memory/server/admin.py:184` | [admin-http.md](api/admin-http.md) |
| Bridge | `JSON-RPC` | `handshake`, `stats`, `reindex`, `memory_search`, `memory_get`, `capture`, `extract`, `promote`, `reconcile_manual_documents`, `manual_document_review_status` （10） | 无（同机） | 行帧同步 | `src/octop_memory/adapters/bridge/handlers.py:51-62` | [bridge-jsonrpc.md](api/bridge-jsonrpc.md) |
| Bridge | `JSON-RPC` | `list_atoms`, `list_raw_events`, `list_entities`, `list_episodes`, `list_journal`, `list_candidates`, `get_atom`, `get_entity`, `get_episode`, `get_raw_event`, `get_candidate`, `stats_counts`, `stats_growth`, `stats_atom_kinds`, `recent_journal`, `promote_candidate`, `reject_candidate`, `deprecate_atom`, `create_atom`, `replace_atom`, `terminal_about_me`, `terminal_current_focus`, `terminal_things_you_told_me`, `terminal_recent_stories`, `terminal_entities` （25） | 无（同机） | 行帧同步 | `src/octop_memory/application/dashboard_data.py:1170-1195` | [bridge-jsonrpc.md](api/bridge-jsonrpc.md) |
| CLI | `command/group` | `config`, `serve`, `space`, `token`, `auth`, `control`, `memory`, `raw`, `candidate`, `atom`, `entity`, `journal`, `page`, `recall`, `thread`, `export`, `import`, `migrate`, `backfill`, `gc`, `db`, `consolidate`, `openclaw`, `episode`, `digest`, `portable`（26，另条件注册 `dashboard`） | 本地 | 同步 | `src/octop_memory/adapters/cli/__init__.py:114-142` | [cli-commands.md](api/cli-commands.md) |
| Dashboard | `GET/PATCH/DELETE` | `/`, `/api/connect`, `/api/stats`, `/api/raw_events`, `/api/candidates`, `/api/atoms`, `/api/atoms/{atom_id}`, `/api/journal`, `/api/episodes`, `/api/candidates/{candidate_id}`, `/api/atoms/{atom_id}`(DELETE), `/api/raw_events/{event_id}`, `/api/defaults`, `/api/namespaces`（14） | 无（本地） | 同步 | `src/octop_memory/adapters/dashboard/server.py:248-680` | [dashboard-http.md](api/dashboard-http.md) |

## 3. 公共错误与拆分说明

- MCP 工具的错误由 `_require` / `ValueError` / `PermissionError` 产生，经 FastMCP 转为工具错误；Admin 用 `HTTPException(detail=...)`（`src/octop_memory/server/admin.py:53`）；Bridge 用 `_error(rpc_id, code, message)`（`src/octop_memory/adapters/bridge/handlers.py:108`）。全表见 [错误码字典](error-codes.md)。
- `memory_capture` 单次 `events` 硬上限 200、`memory_propose` 的 `facts` 上限 3、`memory_codex_related` / `memory_codex_review_evidence` 的 `event_ids` 上限 4，均为 Pydantic `Field` 约束，逐项列于 [MCP 工具页](api/mcp-tools.md)。
- CLI 子命令（如 `memory store/get/update/delete/tree/recall`、`candidate extract/list/show/promote/review/fallback`、`page show/list-dirty/regen/edit` 等）在 [CLI 命令页](api/cli-commands.md) 逐条列出，不在本页省略。
- `SERVER.md:87-98` 记录的 MCP 工具契约与本页一致；独立服务当前限制见 `SERVER.md:155-161`。

## 4. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. 新增端点：先在对应源码注册（MCP `server/mcp.py` / Admin `server/admin.py` / Bridge `handlers.py:51` / CLI `__init__.py:114` / Dashboard `adapters/dashboard/server.py`）→ 在本页第 2 节总表补行 → 在对应 `contracts/api/*.md` 写逐接口入参/出参字典。
2. 新增鉴权 scope：同步 `TokenCreate`（`src/octop_memory/server/admin.py:23`）、`SERVER.md:63-65`、`TokenAuthMiddleware`（`src/octop_memory/server/app.py:29`）与 `tests/test_server.py`。
3. 改响应包络：同步 `_token_payload`（`src/octop_memory/server/admin.py:205`）、`build_dispatch`（`src/octop_memory/application/dashboard_data.py:1153`）与 [参数组装映射](../integrations/topology-and-mapping.md)。
4. 必跑回归：`pytest tests/test_server.py tests/test_bridge_server.py tests/test_bridge_dashboard.py tests/test_dashboard_api.py tests/test_cli_entry.py`。
