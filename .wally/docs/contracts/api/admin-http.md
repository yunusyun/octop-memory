---
kind: api-contract
scope: admin-http-api
status: draft
origin: generated
source_paths: [src/octop_memory/server/admin.py, src/octop_memory/server/control.py, src/octop_memory/server/app.py, src/octop_memory/server/config.py, SERVER.md]
symbols: [build_admin_app, require_session, require_space, SpaceCreate, TokenCreate, TokenUpdate, CodeExchange, _bearer, _token_payload, ControlStore, API_PREFIX]
upstream: [contracts/api-reference.md, business/wf-space-token-admin.md]
downstream: [contracts/error-codes.md, operations/deployment-and-runtime.md]
---

# Admin HTTP 逐接口契约（12 个端点）

本页展开 `build_admin_app`（`src/octop_memory/server/admin.py:47`）注册的全部 12 个端点。前缀 `API_PREFIX = "/api/admin"`（`:13`），FastAPI 关闭 `docs_url` / `redoc_url`（`:48`）。`SERVER.md:108-121` 给出同一清单的运维视图。除 `/healthz` 与 `session/exchange` 外全部经 `Depends(require_session)`。

## 1. 公共约定

| 维度 | 精确规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 会话凭据 | `Authorization: Bearer <session_token>`；`_bearer` 提取（`:40-44`） | `src/octop_memory/server/admin.py:40` |
| 会话校验 | `control.verify_session` 且 `session.scopes` 含 `admin`，否则 `401 admin session required` | `src/octop_memory/server/admin.py:50-54` |
| 空间绑定 | `require_space`：`session.space_id ∈ {ALL_SPACES, space_id}`，否则 `403 session is bound to another space` | `src/octop_memory/server/admin.py:56-58` |
| 令牌归属 | `managed_token` 找不到即 `404 token not found`，并复核空间绑定 | `src/octop_memory/server/admin.py:60-65` |
| 写事务 | create_space / patch_token / rotate / revoke 均包在 `control.write_transaction()` 内 | `src/octop_memory/server/admin.py:103` / `:147` / `:165` / `:180` |
| 请求模型 | `SpaceCreate`(`:16`)、`TokenCreate`(`:23`)、`TokenUpdate`(`:28`，`extra="forbid"`)、`CodeExchange`(`:36`) | `src/octop_memory/server/admin.py:16-38` |
| 响应包络 | 各视图返回普通 `dict`；错误为 FastAPI `HTTPException(detail=str)` | `src/octop_memory/server/admin.py:53` |

## 2. 会话与健康端点

### `GET /healthz` — `src/octop_memory/server/admin.py:67`

- **入参**：无；**鉴权**：无。
- **出参**：`{"ok":true,"spaces":len(control.list_spaces())}`（`:69`）。供探活，不依赖模型。

### `POST /api/admin/session/exchange` — `src/octop_memory/server/admin.py:71`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| body | `code` | `str` | 是 | 一次性码，TTL 600 秒（`src/octop_memory/server/control.py:436`） | 传给 `control.redeem_admin_code`（`:74`） |

- **出参**：`{"session_token","space_id","scopes","expires_at"}`（`:77-82`）；会话 TTL `7*86400` 秒（`control.py:446`）。
- **错误分支**：`ValueError` → `400`（`:75-76`）。

### `GET /api/admin/session` — `src/octop_memory/server/admin.py:84`

- **入参**：无（session 由依赖注入）；**出参**：`{"space_id","scopes","expires_at"}`（`:86`）。

## 3. 空间与令牌端点总表

| 方法 | 路径 | 依赖 | 源码锚点 |
|---|---|---|---|
| `GET` | `/api/admin/spaces` | `require_session` | `src/octop_memory/server/admin.py:88` |
| `POST` | `/api/admin/spaces` | 全局 admin（非全局且 space 不存在即 403，`:104-105`） | `:99` |
| `GET` | `/api/admin/spaces/{space_id}/tokens` | `require_space` | `:115` |
| `POST` | `/api/admin/spaces/{space_id}/tokens` | `require_space` + space 存在 | `:120` |
| `GET` | `/api/admin/spaces/{space_id}/tokens/{token_id}/codex-status` | `require_space` + `managed_token` | `:134` |
| `PATCH` | `/api/admin/tokens/{token_id}` | `require_session` + `managed_token` | `:145` |
| `POST` | `/api/admin/tokens/{token_id}/rotate` | `require_session` + `managed_token` | `:163` |
| `DELETE` | `/api/admin/tokens/{token_id}` | `require_session` + `managed_token` | `:178` |
| `GET` | `/api/admin/spaces/{space_id}/clients` | `require_space` | `:184` |

## 4. 逐端点入参 / 出参精确契约

### `POST /api/admin/spaces` — `src/octop_memory/server/admin.py:99`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| body | `space_id` | `str` | 是 | 经 `normalize_namespace` 规范化 | `create_space(space_id, ...)`（`:106-108`） |
| body | `display_name` | `str` | 否 | `""` | 展示名 |
| body | `backend` | `str \| None` | 否 | `sqlite\|postgres`，非法抛 `ValueError("unknown space storage backend")` | `resolve_space`（`src/octop_memory/server/config.py:69-71`） |
| body | `backend_config` | `dict \| None` | 否 | SQLite 仅接受 `db_path`（`config.py:82-83`）；PG 禁止 `db_path` | `resolve_space` |

- **出参**：`{"space_id","backend"}`（`:113`）。
- **错误分支**：`SpaceConflictError` → `409`（`:109-110`）；`ValueError` → `400`（`:111-112`）；`403 creating a space requires a global admin session`。

### `POST /api/admin/spaces/{space_id}/tokens` — `src/octop_memory/server/admin.py:120`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| path | `space_id` | `str` | 是 | 必须已注册，否则 `404 space not found`（`:123-124`） | `create_token` |
| body | `client_name` | `str` | 是 | — | 安装标识 |
| body | `scopes` | `list[str]` | 否 | 默认 `["read","write"]`（`:25`）；合法值 `read\|write\|review`（SERVER.md:63-65） | `create_token` |

- **出参**：`{"token_id","client_name","scopes","token","token_hint"}`（`:126-132`）；`token` 明文仅此一次展示。

### `GET /api/admin/spaces/{space_id}/tokens/{token_id}/codex-status` — `src/octop_memory/server/admin.py:134`

- **入参**：path `space_id`、`token_id`；**出参**：`registry.call(space_id, lambda m: m.get_codex_terminal_status(token_id))`（`:143`）。
- **错误分支**：token 不在该 space → `404 token not found in space`（`:139-140`）。

### `PATCH /api/admin/tokens/{token_id}` — `src/octop_memory/server/admin.py:145`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| path | `token_id` | `str` | 是 | — | `managed_token` |
| body | `client_name` | `str \| None` | 否 | `extra="forbid"`（`TokenUpdate`） | `update_token`（`:153-158`） |
| body | `scopes` | `list[str] \| None` | 否 | — | 同上 |
| body | `space_id` | `str \| None` | 否 | 跨空间移动需源与目标双重权限（`:149-152`） | 同上 |

- **出参**：`_token_payload(updated)`（`:161`），字段含 `token_id/client_name/scopes/token_hint/space_id/client_stats/created_at/last_used_at/revoked_at`（`:205-224`）。
- **错误分支**：`404 target space not found`、`404 token not found`。

### `POST /api/admin/tokens/{token_id}/rotate` — `src/octop_memory/server/admin.py:163`

- **入参**：path `token_id`；**出参**：`{"token_id","client_name","token","token_hint"}`（`:171-176`）；`ValueError` → `409`（`:169-170`）。旧明文立即失效。

### `DELETE /api/admin/tokens/{token_id}` — `src/octop_memory/server/admin.py:178`

- **入参**：path `token_id`；**出参**：`{"revoked":bool}`（`:182`）。下一次 MCP 请求得 401。

### `GET /api/admin/spaces` — `src/octop_memory/server/admin.py:88`

- **出参**：`{"spaces":[{"space_id","display_name","backend"}]}`（`:95-97`）；全局会话列全部，空间会话只列自身。

### `GET /api/admin/spaces/{space_id}/tokens` — `src/octop_memory/server/admin.py:115`

- **出参**：`{"tokens":[_token_payload(t) ...]}`（`:118`）。

### `GET /api/admin/spaces/{space_id}/clients` — `src/octop_memory/server/admin.py:184`

- **出参**：`{"clients":[{"client","token_id","tokens","count","last_seen","revoked_at"}]}`，按 `last_used_at` 倒序（`:187-199`）；每 token 一行，含未用与已吊销安装。

## 5. 共变耦合与新增端点清单（Agent Co-Change Playbook）

1. 新增端点：在 `src/octop_memory/server/admin.py:47` 内注册 → 加 `Depends(require_session)` 与必要的 `require_space`/`managed_token` → 在 [入向接口全集](../api-reference.md) 与本页补表 → 同步 `SERVER.md:108-121` 与 CLI `src/octop_memory/adapters/cli/server_cmd.py`。
2. 改请求模型：`SpaceCreate`/`TokenCreate`/`TokenUpdate`（`admin.py:16-38`）→ 同步 `_token_payload`（`:205`）与 `ControlStore`（`src/octop_memory/server/control.py:120`）的持久化字段。
3. 改 scope 集合：同步 `TokenCreate.scopes` 默认值、`SERVER.md:63-65`、`TokenAuthMiddleware`（`src/octop_memory/server/app.py:29`）。
4. 必跑回归：`pytest tests/test_server.py tests/test_dashboard_api.py tests/test_cli_entry.py`；PG 空间分支须真实 `TEST_POSTGRES_DSN`。
