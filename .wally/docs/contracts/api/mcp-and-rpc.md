---
kind: api-contract
scope: mcp-and-rpc
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/server/admin.py, src/octop_memory/server/app.py, src/octop_memory/server/control.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/application/dashboard_data.py, src/octop_memory/application/runtime.py, src/octop_memory/adapters/bridge/server.py]
symbols: [build_mcp, memory_search, memory_get, memory_save, memory_propose, memory_capture, memory_raws, memory_extract, memory_promote, memory_reject, memory_candidates, build_admin_app, Bridge, build_dispatch, CodexFact, SpaceCreate, TokenCreate, TokenUpdate, CodeExchange]
upstream: [contracts/api-reference.md, architecture/api-service.md]
downstream: [contracts/error-codes.md]
---

# MCP Tool、Admin REST 与 Bridge JSON-RPC 逐接口契约

本页展开 [入向接口契约全集](../api-reference.md) 三套协议族的全部逐接口字段字典：13 个 `@mcp.tool()`、12 个 `/api/admin` 路由、35 个 stdio JSON-RPC 方法。MCP 由 `build_mcp` (`src/octop_memory/server/mcp.py:65`) 注册，admin 由 `build_admin_app` (`src/octop_memory/server/admin.py:47`) 注册，桥方法由 `Bridge._dispatch` (`src/octop_memory/adapters/bridge/handlers.py:51-63`) 与 `build_dispatch` (`src/octop_memory/application/dashboard_data.py:1153`) 两张表合并而成。鉴权与包络见 [入向接口契约全集](../api-reference.md) §1，错误码见 [错误码字典](../error-codes.md)。

## 1. 公共协议与鉴权（逐协议差异）

| 协议族 | 挂载路径 / 传输 | 鉴权模型 | 成功包络 | 错误包络 |
|---|---|---|---|---|
| MCP Tool | `/mcp/` Streamable HTTP（`src/octop_memory/server/app.py:110`） | `TokenAuthMiddleware` Bearer + `_require(scope)` (`src/octop_memory/server/mcp.py:60-62`) | 各 tool 自定义 `dict` | MCP 框架错误；业务 `ValueError`/`PermissionError` 上抛 |
| Admin REST | `/api/admin`（`src/octop_memory/server/admin.py:13`） | `require_session` + `require_space` (`admin.py:50-65`) | Pydantic 模型字典 | `HTTPException` 401/403/404 |
| Bridge JSON-RPC | stdio 行帧（`src/octop_memory/adapters/bridge/server.py:144-164`） | 由宿主进程隔离，无协议内鉴权 | `{"jsonrpc":"2.0","id":...,"result":...}` | `{"jsonrpc":"2.0","id":...,"error":{"code","message"}}` |

## 2. MCP Tool 逐接口入参/出参精确契约

| Tool（`路径:行号`） | 入参字段（类型 / 默认值 / 约束） | scope | 出参字典键 | 下游落点 |
|---|---|---|---|---|
| `memory_search` (`src/octop_memory/server/mcp.py:77-124`) | `query:str` 必填非空；`corpus:str="atom"`（`atom|raw|all|memory|wiki|sessions`）；`max_results:int=8`，`Field(ge=1)` | `read` | `hits[]`（`path/score/snippet/layer/role_hint/occurred_at/source_id`）、`total`、`empty_reason`、`corpus` | `MemoryRuntime.memory_search` 或 `Memory.search_raw` |
| `memory_get` (`mcp.py:127-140`) | `path:str` 必填；`from_line:int|None`；`lines:int|None`；`start:int|None` | `read` | `excerpt` 等并附加 `content` | `MemoryRuntime.memory_get` |
| `memory_save` (`mcp.py:143-160`) | `content:str`；`source:str`；`topic:str|None`；`supersedes:str|None` | `write` | `node_id`、`content`、`source` | `MemoryService.save` |
| `memory_propose` (`mcp.py:163-193`) | `event_id:str|None`；`quote:str|None`，`Field(min_length=1,max_length=200)`；`kind:Preference|Decision|Fact|None`；`review_model:str|None`，`max_length=512`；`facts:list[CodexFact]|None`，`min_length=1,max_length=3` | `write`；`facts` 含 `target_id/scope/relation!=new` 时追加 `read` | 新版 `candidate_ids`、`status`；旧版 `candidate_id`、`status` | `propose_codex_facts` / `propose_quote` |
| `memory_codex_terminal_identity` (`mcp.py:196-200`) | 无入参 | `read`+`write` | `space_id`、`token_id` | ContextVar 回显 |
| `memory_codex_related` (`mcp.py:203-227`) | `event_ids:list[str]`，`min_length=1,max_length=4` | `read`+`write` | `policy`、`related` | `related_codex_facts` |
| `memory_codex_review_evidence` (`mcp.py:230-267`) | `session_id:str`；`turn_id:str`；`event_ids:list[str]`（1–4）；`include_related:bool=False` | `read`+`write` | `token_id`、`space_id`、`messages[]`（`id/text`）；`include_related` 时加 `policy`、`related` | `get_raw` 证据校验 |
| `memory_capture` (`mcp.py:270-446`) | `content=""`；`source=""`；`session_id`；`assistant`；`thread_id`；`dry_run=False`；`extract=True`；`events:list[dict]|None`（上限 200）；`evidence_for_turn`；`completed_review_turn`；`octop_model_review=False` | `write` | `marker`、`recorded`、`session_id`、`accepted`、`user_event_ids`、`skipped_duplicates`、`skipped` | `Runtime.capture` + 可选 `extract` |
| `memory_raws` (`mcp.py:449-476`) | `query:str|None`；`session_id:str|None`；`limit:int=50` | `read` | `events[]`（`event_id/timestamp/session_id/event_type/content`）、`count` | `list_raw` / `search_raw` |
| `memory_extract` (`mcp.py:479-494`) | `session_id:str`；`promote:bool=False`；`max_candidates:int=50` | `review` | `dict(result)`（含 `candidates`/`promoted`/`failure_reason`） | `Runtime.extract` |
| `memory_promote` (`mcp.py:497-522`) | `candidate_ids:list[str]` | `review` | `requested`、`promoted`、`merged`、`conflicts`、`needs_review`、`dropped`、`decided_by` | `promote_candidates` |
| `memory_reject` (`mcp.py:525-543`) | `candidate_ids:list[str]`；`reason:str=""` | `review` | `requested`、`rejected` | `update_candidate_status` |
| `memory_candidates` (`mcp.py:546-572`) | `status:str|None`；`session_id:str|None`；`limit:int=50` | `read` | `candidates[]`（`candidate_id/status/title/assertion/type/importance/confidence/session_id`）、`count` | `list_candidates` |

`CodexFact` 字段见 [L1/L2 领域模型](../../business/domain-models/atom-and-candidate.md) §2.2；`memory_capture` 的事件字典键表见 [参数组装与映射矩阵](../../integrations/topology-and-mapping.md) 场景 A。

## 3. Admin REST 逐路由契约

| 方法 / 路径（`路径:行号`） | 请求模型 / 参数 | 会话约束 | 响应字典键 | 下游 `ControlStore` 方法 |
|---|---|---|---|---|
| `GET /healthz` (`admin.py:67-69`) | 无 | 无 | `ok`、`spaces` | `list_spaces` |
| `POST /api/admin/session/exchange` (`admin.py:71-82`) | `CodeExchange{code:str}` (`admin.py:36-37`) | 一次性 code | 会话字典（token/scopes/space） | `redeem_admin_code` (`control.py:446`) |
| `GET /api/admin/session` (`admin.py:84-86`) | Bearer 会话 | `require_session` | 当前会话字典 | `verify_session` |
| `GET /api/admin/spaces` (`admin.py:88-97`) | 无 | `require_session` | `spaces[]` | `list_spaces` (`control.py:274`) |
| `POST /api/admin/spaces` (`admin.py:99-113`) | `SpaceCreate{space_id,display_name,backend,backend_config}` (`admin.py:16-20`) | `require_session` | space 字典 | `create_space` (`control.py:215`) |
| `GET /api/admin/spaces/{space_id}/tokens` (`admin.py:115-118`) | 路径 `space_id` | `require_space` | `tokens[]` | `list_tokens` (`control.py:318`) |
| `POST /api/admin/spaces/{space_id}/tokens` (`admin.py:120-132`) | `TokenCreate{client_name,scopes=["read","write"]}` (`admin.py:23-25`) | `require_space` | `token`（含明文一次返回） | `create_token` (`control.py:292`) |
| `GET /api/admin/spaces/{space_id}/tokens/{token_id}/codex-status` (`admin.py:134-143`) | 路径 `space_id`/`token_id` | `managed_token` | `get_codex_terminal_status` 结果 | `src/octop_memory/core.py:1362` |
| `PATCH /api/admin/tokens/{token_id}` (`admin.py:145-161`) | `TokenUpdate{client_name,scopes,space_id}`，`extra="forbid"` (`admin.py:28-33`) | `managed_token` | `_token_payload` | `update_token` (`control.py:371`) |
| `POST /api/admin/tokens/{token_id}/rotate` (`admin.py:163-176`) | 路径 `token_id` | `managed_token` | 新 token 明文 | `rotate` (`control.py:349`) |
| `DELETE /api/admin/tokens/{token_id}` (`admin.py:178-182`) | 路径 `token_id` | `managed_token` | `revoked` 状态 | `revoke` (`control.py:363`) |
| `GET /api/admin/spaces/{space_id}/clients` (`admin.py:184-203`) | 路径 `space_id` | `require_space` | `clients[]`（按 `client_name` 聚合） | `record_use` (`control.py:400`) |

`_token_payload` 出参构造见 `src/octop_memory/server/admin.py:205-227`；`SpaceConflictError` (`src/octop_memory/server/control.py:24`) 用于注册冲突，映射到 [错误码字典](../error-codes.md)。

## 4. Bridge JSON-RPC 35 方法全量表

运行时 10 方法定义在 `src/octop_memory/adapters/bridge/handlers.py:51-62`，管理协议 25 方法定义在 `src/octop_memory/application/dashboard_data.py:1170-1196`。

| 方法名 | 类别 | 处理入口（`路径:行号`） | 参数字典要点 |
|---|---|---|---|
| `handshake` | 运行时 | `src/octop_memory/adapters/bridge/handlers.py:98-105` | `client_version` → 返回 `protocol_version`/`client_version`/`server`/`namespace` |
| `stats` | 运行时 | `src/octop_memory/application/runtime.py:201` | 计数概览 |
| `reindex` | 运行时 | `runtime.py:225` | 重建索引 |
| `memory_search` | 运行时 | `runtime.py:241` | `query`/`maxResults`/`corpus`/`atomOnly`/`thread_id` |
| `memory_get` | 运行时 | `runtime.py:371` | `path`/`from`/`lines` |
| `capture` | 运行时 | `runtime.py:404` | `session_id`/`thread_id`/`user`/`host`/`events`/`evidence_for_turn` |
| `extract` | 运行时 | `runtime.py:529` | `session_id`/`incremental`/`promote`/`regen_pages`/`max_candidates` |
| `promote` | 运行时 | `runtime.py:752` | 候选晋升 |
| `reconcile_manual_documents` | 运行时 | `runtime.py:140` | `documents`/`maxAtoms` |
| `manual_document_review_status` | 运行时 | `runtime.py:162` | 复核状态 |
| `list_atoms` / `list_raw_events` / `list_entities` / `list_episodes` / `list_journal` / `list_candidates` | 管理 | `src/octop_memory/application/dashboard_data.py:1171-1176` | 分页 `limit`/`offset`/`has_more` |
| `get_atom` / `get_entity` / `get_episode` / `get_raw_event` / `get_candidate` | 管理 | `dashboard_data.py:1177-1181` | 单记录 ID |
| `stats_counts` / `stats_growth` / `stats_atom_kinds` | 管理 | `dashboard_data.py:1182-1184` | 统计序列 |
| `recent_journal` | 管理 | `dashboard_data.py:1185` | 最近审计条目 (`dashboard_data.py:865`) |
| `promote_candidate` / `reject_candidate` / `deprecate_atom` | 管理 | `dashboard_data.py:1186-1188` | 审阅动作 (`dashboard_data.py:958`,`:976`) |
| `create_atom` / `replace_atom` | 管理 | `dashboard_data.py:1189-1190` | 人工事实写入 |
| `terminal_about_me` / `terminal_current_focus` / `terminal_things_you_told_me` / `terminal_recent_stories` / `terminal_entities` | 管理 | `dashboard_data.py:1191-1195` | 终端视图数据 |

桥错误码常量 `ERR_PARSE=-32700` 至 `ERR_HOST_FILE_UNAVAILABLE=-32012`（`src/octop_memory/adapters/bridge/handlers.py:28-35`），完整翻译矩阵见 [错误码字典](../error-codes.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 MCP Tool：在 `src/octop_memory/server/mcp.py:76-574` 加 `@mcp.tool()` + `_require(scope)` + `asyncio.to_thread(registry.call, ...)`，同步本页第 2 节、[入向接口契约全集](../api-reference.md) 第 2 节与 `pytest tests/test_server.py`。
2. 新增 Admin 路由：在 `src/octop_memory/server/admin.py:47-203` 注册并复用 `require_session`/`require_space`/`managed_token`，补 Pydantic 模型与本页第 3 节，跑 `pytest tests/test_dashboard_api.py`。
3. 新增 Bridge 方法：**同时**改 `src/octop_memory/adapters/bridge/handlers.py:51-63`（运行时方法）或 `src/octop_memory/application/dashboard_data.py:1170-1196`（管理方法）的分发表，补本页第 4 节与 [宿主进程契约](../../integrations/downstream/host-processes.md)，并跑 `pytest tests/test_bridge_dashboard.py`。
4. 修改出参字段：联动 [参数组装与字段映射矩阵](../../integrations/topology-and-mapping.md)、[L1/L2 领域模型](../../business/domain-models/atom-and-candidate.md) 与宿主消费方（`docs/agent/PROJECT_MAP.md:180-218` 的跨仓职责表），避免只改库内测试而漏掉面板与插件。
