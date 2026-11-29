---
kind: api-contract
scope: mcp-tools
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/server/app.py, src/octop_memory/application/runtime.py, src/octop_memory/types.py, src/octop_memory/domain/codex_review.py, SERVER.md]
symbols: [build_mcp, _require, memory_search, memory_get, memory_save, memory_propose, memory_codex_terminal_identity, memory_codex_related, memory_codex_review_evidence, memory_capture, memory_raws, memory_extract, memory_promote, memory_reject, memory_candidates, CodexFact, POLICY]
upstream: [contracts/api-reference.md, architecture/api-and-mcp-service.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# MCP 工具逐接口契约（13 个 `@mcp.tool()`）

本页展开 `build_mcp`（`src/octop_memory/server/mcp.py:65`）注册的全部 13 个工具的入参、出参与错误分支。工具由 `/mcp/` Streamable HTTP 暴露（`SERVER.md:9-13`），`stateless_http=True` 且 `streamable_http_path="/"`（`src/octop_memory/server/mcp.py:66-71`）。所有工具经 `asyncio.to_thread(registry.call, space, _run)` 卸载阻塞 SQLite IO（`:124`），不得在事件循环内直连数据库。

## 1. 公共约定与 ContextVar 上下文

| 维度 | 精确规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 身份注入 | `TokenAuthMiddleware` 把 `_current_space` / `_current_scopes` / `_current_token` / `_current_client_name` 写入 4 个 ContextVar | `src/octop_memory/server/app.py:63-68` / `src/octop_memory/server/mcp.py:25-28` |
| scope 守门 | `_require(scope)` 不在 `scopes` 中即抛 `PermissionError("token is missing required scope ...")` | `src/octop_memory/server/mcp.py:60-62` |
| scope 集合 | `read`（search/get/raws/candidates）、`write`（capture/save/propose）、`review`（extract/promote/reject） | `SERVER.md:63-65` |
| 每空间串行 | `SpaceRegistry.call` 按 space_id 加锁，不同空间可并行 | `src/octop_memory/server/registry.py:70` |
| 响应包络 | 各工具返回 `dict`，FastMCP 包装为 MCP tool result；`memory_get` 额外把 `excerpt` 复制为 `content`（`server/mcp.py:138`） | `src/octop_memory/server/mcp.py:134-138` |
| 参数校验 | Pydantic `Annotated` + `Field`（`ge`/`min_length`/`max_length`），越界由框架返回参数错误 | `src/octop_memory/server/mcp.py:15` / `:83` / `:165-168` |

## 2. 检索类工具（read）

### `memory_search(query, corpus="atom", max_results=8)` — `src/octop_memory/server/mcp.py:77`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| 参数 | `query` | `str` | 是 | 非空（`query.strip()` 为空抛 `ValueError`，`:89-90`） | 检索词 |
| 参数 | `corpus` | `str` | 否 | `"atom"`；`strip().lower()` 后 ∈ `atom/raw/all/memory/wiki/sessions`（SERVER.md:93-95） | `raw` 走 `Memory.search_raw`；`atom` 置 `atomOnly=True`；其余原样透传 `MemoryRuntime.memory_search` |
| 参数 | `max_results` | `int` | 否 | `8`，`Field(ge=1)` | 命中上限 |

- **出参**：`{"hits":[{"path","score","snippet","layer","role_hint","occurred_at","source_id"}],"total":int,"empty_reason":None|str,"corpus":str}`（`raw` 分支 `:106-111`；其余 `{**result,"corpus":corpus}` `:122`）。
- **错误分支**：空 query `ValueError("memory_search: 'query' must be a non-empty string")`；缺 `read` scope 抛 `PermissionError`；索引未升级时 `empty_reason` 携带 `upgrade_hint`（`src/octop_memory/application/runtime.py:306`）。

### `memory_get(path, from_line=None, lines=None, *, start=None)` — `src/octop_memory/server/mcp.py:127`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| 参数 | `path` | `str` | 是 | 虚拟路径，非法抛 `PathError` | 经 `raw_to_path` / `parse_path` 解析 |
| 参数 | `from_line` / `start` / `lines` | `int \| None` | 否 | 行号从 1 起（SERVER.md:97-98）；`start` 优先于 `from_line`（`:136`） | 传给 `MemoryRuntime.memory_get({"path","from","lines"})` |

- **出参**：`{**result,"content":result["excerpt"]}`（`:138`）；找不到抛 `_NotFoundError` → Bridge 侧 `-32010`（仅 Bridge 路径）。

### `memory_raws(query=None, session_id=None, limit=50)` — `src/octop_memory/server/mcp.py:449`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| 参数 | `query` | `str \| None` | 否 | 有值走 `Memory.search_raw`，无值走 `Memory.list_raw` | `:459-461` |
| 参数 | `session_id` | `str \| None` | 否 | 仅 list 分支使用 | `:460` |
| 参数 | `limit` | `int` | 否 | `50` | `:452` |

- **出参**：`{"events":[{"event_id","timestamp","session_id","event_type","content"}],"count":int}`（`:462-474`）。

### `memory_candidates(status=None, session_id=None, limit=50)` — `src/octop_memory/server/mcp.py:546`

- **入参**：`status`（`str|None`）、`session_id`（`str|None`）、`limit=50`；实现只把 `status`/`limit` 传给 `Memory.list_candidates`（`:554`），`session_id` 未参与过滤。
- **出参**：`{"candidates":[{"candidate_id","status","title","assertion","type","importance","confidence","session_id"}],"count":int}`（`:555-571`）。
- **错误分支**：缺 `read` scope 抛 `PermissionError`。

## 3. 写入类工具（write）

### `memory_save(content, source, topic=None, supersedes=None)` — `src/octop_memory/server/mcp.py:143`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| 参数 | `content` | `str` | 是 | — | 断言正文，传给 `MemoryService.save`（`:157`） |
| 参数 | `source` | `str` | 是 | — | 写入 `metadata["source"]`（`:150`） |
| 参数 | `topic` | `str \| None` | 否 | — | `save(content, topic=topic, metadata=metadata)` |
| 参数 | `supersedes` | `str \| None` | 否 | 非空才写 `metadata["supersedes"]`（`:151-152`） | 更正指向 |

- **隐式注入**：`metadata = {"source","source_host":_current_client_name.get() or token_id,"caller":token_id}`（`:150`）。
- **出参**：`{"node_id","content","source"}`（`:158`）。

### `memory_capture(...)` — `src/octop_memory/server/mcp.py:270`（参数最多）

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| 参数 | `content` / `assistant` | `str` | 否 | `""` | 生成 `user_message` / `assistant_message` 两条事件（`:318-320`） |
| 参数 | `session_id` | `str \| None` | 否 | 缺省 `ext:{source}:{token_id}`（`:309`） | 会话隔离键 |
| 参数 | `thread_id` | `str \| None` | 否 | — | 线程作用域 |
| 参数 | `dry_run` | `bool` | 否 | `False` | `True` 返回预览且不落库（`:323-330`） |
| 参数 | `extract` | `bool` | 否 | `True` | `True` 时追加 `runtime.extract`（`:404-406`） |
| 参数 | `events` | `list[dict] \| None` | 否 | 上限 200（`:313-314`） | 批量事件，逐条 `dict(event)` |
| 参数 | `evidence_for_turn` / `completed_review_turn` | `str \| None` | 否 | 收据模式要求 `extract=false` 且 `source=="codex"`（`:287-299`） | Codex 复核证据链 |
| 参数 | `octop_model_review` | `bool` | 否 | `False` | 委托复核标记（`:354-357`） |

- **出参**：`{"marker":"[octop memory capture]","recorded":bool,"session_id","accepted":int,"skipped_duplicates":int,"skipped":dict,...}`（`:432-444`）；全重复时附 `"note":"all events already recorded for this session; retry is idempotent"`（`:392`）。
- **错误分支**：`[batch_too_large] events=N limit=200`、`content and assistant are both empty`、`events is empty after dropping blank entries`、收据参数不合法。完整映射见 [WF-01](../../business/wf-capture-extract-promote.md)。

### `memory_propose(...)` — `src/octop_memory/server/mcp.py:163`

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| 参数 | `event_id` / `quote` / `kind` | 见左 | 旧版三选三 | `quote` `min_length=1,max_length=200`；`kind ∈ Preference\|Decision\|Fact` | 旧单引文路径 `memory.propose_quote`（`:190`） |
| 参数 | `facts` | `list[CodexFact] \| None` | 新版 | `min_length=1,max_length=3`（`:168`） | 新版批量路径 `memory.propose_codex_facts`（`:184`） |
| 参数 | `review_model` | `str \| None` | 否 | `max_length=512` | 复核模型标识 |
| 约束 | `facts` 与旧参数互斥 | — | — | 混用抛 `ValueError("cannot mix facts with legacy proposal arguments")`；`facts` 带 `target_id/scope/relation!="new"` 需额外 `read` scope（`:180-183`） | — |

- **出参**：新版 `{"candidate_ids":[...],"status":str}`；旧版 `{"candidate_id","status"}`（`:187` / `:191`）。`CodexFact` 结构见 `src/octop_memory/types.py:137`。

## 4. 复核与 Codex 专用工具（review / read+write）

| 工具 | 入参（`路径:行号`） | 出参 | 关键守卫 |
|---|---|---|---|
| `memory_extract(session_id, promote=False, max_candidates=50)`（`:479`） | `session_id` 必填、`promote:bool`、`max_candidates:int=50` | `dict(result)`（`:492`） | `_require("review")`；`failure_reason` 不上抛为 RPC 错误 |
| `memory_promote(candidate_ids:list[str])`（`:497`） | 非空 ID 列表 | `{"requested","promoted","merged","conflicts","needs_review","dropped","decided_by"}`（`:512-520`） | 无匹配候选抛 `ValueError("no matching candidates")`（`:510`） |
| `memory_reject(candidate_ids, reason="")`（`:525`） | ID 列表 + 原因 | `{"requested","rejected"}`（`:541`） | `_require("review")`，状态写 `rejected` |
| `memory_codex_terminal_identity()`（`:196`） | 无 | `{"space_id","token_id"}`（`:200`） | 需同时 `read` + `write` |
| `memory_codex_related(event_ids)`（`:203`） | `event_ids` `min_length=1,max_length=4` | `{"policy":POLICY,"related":[...]}`（`:225`） | 逐事件校验 `user==caller`、`host=="codex"`、`event_type=="user_message"`、未脱敏且带 `codex_review`，否则 `ValueError("Codex review evidence is unavailable")`（`:215-223`） |
| `memory_codex_review_evidence(session_id, turn_id, event_ids, include_related=False)`（`:230`） | `session_id`/`turn_id` 必填，`event_ids` 1–4 | `{"token_id","space_id","messages":[{"id","text"}]}`，`include_related` 时附 `policy` 与 `related`（`:258-265`） | 校验 `session_id`/`payload.turn_id`/`octop_model_review`（`:245-255`）；`POLICY` 定义于 `src/octop_memory/domain/codex_review.py:9` |

## 5. 共变耦合与新增工具清单（Agent Co-Change Playbook）

1. 新增工具：在 `src/octop_memory/server/mcp.py` 加 `@mcp.tool()` → 首行调 `_require`（`:60`）→ 阻塞 IO 走 `asyncio.to_thread(registry.call, ...)`（`:124`）→ 在 [入向接口全集](../api-reference.md) 总表补行、本页写逐接口字典 → 同步 `SERVER.md:87-98` 与 `_OUR_MCP_TOOLS`（`plugins/harness/octopmemory_harness/installer.py:443`）。
2. 改 `facts` / `events` 上限：同步 `src/octop_memory/types.py:137` 的 `CodexFact`、[参数组装映射](../../integrations/topology-and-mapping.md) 与 `tests/test_server.py`。
3. 改 scope 集合：`src/octop_memory/server/admin.py:23-25` → `SERVER.md:63-65` → `pytest tests/test_server.py`。
4. 改出参键：`src/octop_memory/server/mcp.py` 各 return → 同步 `src/octop_memory/application/dashboard_data.py` 序列化与前端 hook（`plugins/harness/octopmemory_harness/hook_scripts/lib/octop-memory-client.mjs:267`）。
5. 必跑回归：`pytest tests/test_server.py tests/test_bridge_server.py tests/test_recall_pipeline.py`。
