---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/server/app.py, src/octop_memory/server/admin.py, src/octop_memory/server/mcp.py, src/octop_memory/server/config.py, src/octop_memory/application/runtime.py, src/octop_memory/pipeline/extractor/parser.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/storage/driver_errors.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/operations/retention.py, src/octop_memory/pipeline/episode/__init__.py]
symbols: [ERR_PARSE, ERR_INVALID_REQUEST, ERR_METHOD_NOT_FOUND, ERR_INVALID_PARAMS, ERR_INTERNAL, ERR_PATH_NOT_FOUND, ERR_PATH_INVALID, ERR_HOST_FILE_UNAVAILABLE, TokenAuthMiddleware, _require, SpaceConflictError, SearchIndexUpgradeRequired, LLMClientError, REPORTABLE_ERRORS, VECTOR_ERRORS, CAP_WARNING_TITLE, stale_snapshot, failure_reason]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md, operations/pitfalls-and-adr.md]
---

# 错误码、异常传播与降级标识字典

本页全量归档源码真实存在的 HTTP 状态码、JSON-RPC 错误码、自定义异常、`ValueError` 字面量、下游错误翻译与后台降级标识。只记录源码中字面出现的错误类型与字符串，严禁虚构编号。入向端点见 [入向接口全集](api-reference.md)，排障决策树见 [Runbook](../operations/runbook-and-observability.md)。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外状态码 / 错误结构 | 是否阻断写盘或重试 |
|---|---|---|---|
| `src/octop_memory/server/app.py:43-45` | 缺失 Bearer | `401 {"error":"missing bearer token"}` | 阻断访问 |
| `src/octop_memory/server/app.py:46-49` | `authenticate` 返回 None | `401 {"error":"invalid or revoked token"}` | 阻断访问 |
| `src/octop_memory/server/app.py:50-53` | `X-Octop-Space` 不符绑定 | `403 {"error":"token is bound to another space"}` | 阻断访问 |
| `src/octop_memory/server/app.py:54-56` | 遗留 `X-Octop-Agent-Id` 头 | `400 {"error":"omit X-Octop-Agent-Id; the token determines the space"}` | 阻断访问 |
| `src/octop_memory/server/app.py:57-62` | 空间未注册 / `record_use` 失败 | `403 {"error":"token space is not registered"}` / `401` | 阻断访问 |
| `src/octop_memory/server/admin.py:50-54` | session 无效或缺 `admin` | `401 admin session required` | 阻断访问 |
| `src/octop_memory/server/admin.py:56-58` | 空间越界 | `403 session is bound to another space` | 阻断访问 |
| `src/octop_memory/server/admin.py:109-112` | `SpaceConflictError` / `ValueError` | `409` / `400` | 事务回滚 |
| `src/octop_memory/server/mcp.py:60-62` | 缺 scope | `PermissionError("token is missing required scope 'read' ...")` | 阻断工具执行 |
| `src/octop_memory/adapters/bridge/handlers.py:82-94` | `_NotFoundError` / `PathError` / `ValueError` / `REPORTABLE_ERRORS` | `-32010` / `-32011` / `-32602` / `-32603` | 不自动无限重试 |
| `src/octop_memory/pipeline/recall/__init__.py:394-396` | `DRIVER_ERRORS` | 降级为空 `RecallResult`，记 warning | 不抛给用户 |
| `src/octop_memory/storage/driver_errors.py:38` | `REPORTABLE_ERRORS`（窄集合） | 允许降级；不含 `Exception` / `AssertionError` | 防止吞掉编程错误 |

## 2. 对外接口与领域层错误全表（真实字面量）

| 错误码 / 异常类型 / 关键错误前缀 | 状态码 | 产出函数与精确源码行（`路径:行号`） | 精确触发条件 | 调用方或排障处置动作 |
|---|---|---|---|---|
| `ERR_PARSE = -32700` | JSON-RPC | `src/octop_memory/adapters/bridge/handlers.py:28` / `server.py:176` | 单行不是合法 JSON 或非对象 | 修正请求帧 |
| `ERR_INVALID_REQUEST = -32600` | JSON-RPC | `handlers.py:29` / `:72` | `method` 非字符串 | 补 `method` |
| `ERR_METHOD_NOT_FOUND = -32601` | JSON-RPC | `handlers.py:30` / `:76-78` | `_dispatch` 无该键 | 核对 [Bridge 方法表](api/bridge-jsonrpc.md) |
| `ERR_INVALID_PARAMS = -32602` | JSON-RPC | `handlers.py:31` / `:74` / `:90-91` | `params` 非对象或 `ValueError` | 修正参数 |
| `ERR_INTERNAL = -32603` | JSON-RPC | `handlers.py:32` / `:92-94` | `REPORTABLE_ERRORS` | 查 `logger.exception` 日志 |
| `ERR_PATH_NOT_FOUND = -32010` | JSON-RPC | `handlers.py:33` / `:82-85` | `_NotFoundError` | 核对虚拟路径 |
| `ERR_PATH_INVALID = -32011` | JSON-RPC | `handlers.py:34` / `:88-89` | `PathError` | 核对 `parse_path` |
| `ERR_HOST_FILE_UNAVAILABLE = -32012` | JSON-RPC | `handlers.py:35` / `:86-87` | `_HostFileUnavailableError` | 核对 `--host-files-root` |
| `memory_search: 'query' must be a non-empty string` | MCP 参数错误 | `src/octop_memory/server/mcp.py:90` | `query.strip()` 为空 | 传非空 query |
| `[batch_too_large] events=N limit=200; send smaller batches` | MCP 参数错误 | `src/octop_memory/server/mcp.py:314` | `len(events) > 200` | 拆批 ≤200 |
| `content and assistant are both empty; nothing to record` | MCP 参数错误 | `src/octop_memory/server/mcp.py:322` | 两个文本都空 | 至少给一个 |
| `events is empty after dropping blank entries` | MCP 参数错误 | `src/octop_memory/server/mcp.py:368` | 规范化后无有效事件 | 检查事件 `content` |
| `A Codex review receipt requires only a session, completed turn and extract=false` | MCP 参数错误 | `src/octop_memory/server/mcp.py:299` | 收据模式混入其它参数 | 仅传 `session_id` + `completed_review_turn` |
| `cannot mix facts with legacy proposal arguments` | MCP 参数错误 | `src/octop_memory/server/mcp.py:181` | `facts` 与旧三参数同时出现 | 二选一 |
| `provide facts or all legacy proposal arguments` | MCP 参数错误 | `src/octop_memory/server/mcp.py:189` | 两组都不完整 | 补全其一 |
| `no matching candidates` | MCP 参数错误 | `src/octop_memory/server/mcp.py:510` | `memory_promote` 的 ID 无匹配 | 核对 candidate_id |
| `Codex review evidence is unavailable` | MCP 参数错误 | `src/octop_memory/server/mcp.py:223` / `:255` | Codex 证据事件归属/类型/标记不符 | 核对 `codex_review` / `octop_model_review` |
| `documents must map filenames to text` | Runtime 参数错误 | `src/octop_memory/application/runtime.py:145-149` | `documents` 非 `dict[str,str]` | 传当前文件全文映射 |
| `maxAtoms must be a positive integer` | Runtime 参数错误 | `src/octop_memory/application/runtime.py:154` | 非正整数或 `bool` | 传正整数 |
| `unknown space storage backend` | Admin 400 | `src/octop_memory/server/config.py:71` | backend 非 sqlite/postgres | 改配置 |
| `SQLite backend_config accepts only db_path` | Admin 400 | `src/octop_memory/server/config.py:83` | SQLite 覆盖含其它键 | 仅传 `db_path` |
| `db_path requires the sqlite backend` / `PostgreSQL dsn must be a string` | Admin 400 | `src/octop_memory/server/config.py:76` / `:80` | PG 分支传 db_path / dsn 非字符串 | 改配置 |
| `SpaceConflictError` | Admin 409 | `src/octop_memory/server/control.py:24` / `admin.py:109-110` | 同 ID 绑定不同存储 | 客户端先停止，再重试 |
| `SearchIndexUpgradeRequired` | 运行时异常 | `src/octop_memory/storage/backends/__init__.py:32` | 历史行 FTS 索引未建 | 跑 `db upgrade-index` |
| `LLMClientError` | 内部降级 | `src/octop_memory/ports/llm/_protocol.py:87` | 传输/模型失败 | 抽取降级 `failure_reason` |
| `no LLM backend configured — install host LLM adapter or pass --dev-llm to use Ollama` | 内部降级 | `src/octop_memory/ports/llm/_protocol.py:114` | `NoopLLMClient.call_llm` | 配置 `llm` 块或接受降级 |
| `OpenAICompatClient: base_url is required` / `llm config: 'endpoint' is required` / `llm config: 'model' is required` | 配置错误 | `src/octop_memory/ports/llm/openai_compat.py:86` / `:115` / `:117` | 缺端点或模型 | 补 `--config-json` 的 `llm` |
| `OpenAIEmbeddingProvider requires an api_key` | 配置错误 | `src/octop_memory/storage/vector/embeddings.py:93-97` | 无 key 且无 `OPENAI_API_KEY` | 传 key 或设环境变量 |
| `db slim is SQLite-only; PostgreSQL keeps its existing saver` | CLI 错误 | `src/octop_memory/adapters/cli/slim_cmd.py:36` | PG 后端跑 slim | 改 SQLite 或放弃 |

## 3. 下游错误码 → 本仓错误翻译矩阵（Downstream Error Translation）

| 下游系统 | 下游原始错误码 / HTTP 状态 | 本仓拦截位置（`路径:行号`） | 翻译后的本仓错误码 / 降级返回值 |
|---|---|---|---|
| OpenAI 兼容 LLM 网关 | `408 / 429 / 500 / 502 / 503 / 504` | `src/octop_memory/ports/llm/openai_compat.py:48` / `:181-183` | 退避重试，耗尽抛 `LLMClientError` |
| OpenAI 兼容 LLM 网关 | 其它 4xx（含 401） | `src/octop_memory/ports/llm/openai_compat.py:184` | 立即 `LLMClientError`，不重试 |
| OpenAI 兼容 LLM 网关 | `TimeoutError` / `URLError` | `src/octop_memory/ports/llm/openai_compat.py:185-192` | `LLMClientError` 并重试 |
| OpenAI 兼容 LLM 网关 | 响应非 JSON / `choices[0].message.content` 缺失或非字符串 | `src/octop_memory/ports/llm/openai_compat.py:202-214` | `LLMClientError("non-JSON response" / "unexpected response shape" / "message.content is not a string")` |
| 抽取器 | 任一模型批次 `failure_reason` | `src/octop_memory/pipeline/extractor/__init__.py:250` / `:290` | 整轮停止、游标不推进，`"LLM call failed: ..."` |
| 晋升 hook | 模型异常 | `src/octop_memory/pipeline/promotion/llm_hook.py:217-228` | `_safe_complete` 返回 `None`，按不确定处理 |
| Chroma / Qdrant | `VECTOR_ERRORS`（`src/octop_memory/storage/driver_errors.py:53`） | `src/octop_memory/storage/vector/chroma.py:139-142` / `qdrant.py:170-173` | `search` 返回 `[]`，检索主链继续 |
| Bridge 下游 | `REPORTABLE_ERRORS` | `src/octop_memory/adapters/bridge/handlers.py:92-94` | `-32603 {"error":{"code":-32603,"message":"<Type>: <exc>"}}` |
| 召回管线 | `DRIVER_ERRORS` | `src/octop_memory/pipeline/recall/__init__.py:394-396` | 空 `RecallResult`，记 warning |

## 4. 后台异步任务失败与优雅降级标识表（Literal Registry）

| 标识字符串字面量 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `failure_reason` | `src/octop_memory/pipeline/extractor/__init__.py:82` / `src/octop_memory/application/runtime.py:576` / `:604` / `:670` | 抽取整轮失败或模型不可用 | 不推进游标，capture/FTS 仍可用；MCP `memory_capture` 用 `with suppress(Exception)` 吞掉 extract 异常（`:405`） |
| `cap_warning` | `src/octop_memory/pipeline/extractor/__init__.py:81` / `src/octop_memory/application/runtime.py:644` / `:665` | 候选数超上限或模型输出截断 | 单独上报，不阻断已成功批次 |
| `__cap_warning__` | `src/octop_memory/pipeline/extractor/parser.py:53` / `:359` / `prompts.py:421` | LLM 用特殊条目声明输出被截断 | `parse` 转换为 `cap_warning` 字符串 |
| `stale_snapshot` | `src/octop_memory/pipeline/page/regenerator.py:150` / `:238` / `:378` | 条件 UPDATE 时 `mutation_version` 不匹配 | 保留旧正文与失败计数，不回退无条件 upsert |
| `no_matches` | `src/octop_memory/server/mcp.py:109` / `src/octop_memory/application/runtime.py:367` | 检索无命中 | `empty_reason` 字段返回 |
| `upgrade_hint` | `src/octop_memory/application/runtime.py:299` / `:306` / `:368` | 历史行 FTS 索引待升级 | 附 `warning`，显式检索仍返回其它命中 |
| `uncertain` | `src/octop_memory/operations/retention.py:85` / `:208` / `:323` / `:397` | 语义检查不确定或三次失败 | 不强制退役事实，记录待复核哈希 |
| `unavailable` | `src/octop_memory/application/runtime.py:200` | 后台文档 provider 异常 | 返回 `{"status":"unavailable"}`，不阻断保存 |
| `review_atom_ids` / `review_candidate_ids` | `docs/agent/KNOWN_RISKS.md:38` / `src/octop_memory/operations/retention.py:445` | 运行错误证据缺失或混合 provenance | 只产出只读 ID 列表，不改记录 |
| `skipped_duplicates` | `src/octop_memory/server/mcp.py:391` / `:438` | capture 幂等去重 | 返回跳过数，不重复落库 |
| `all events already recorded for this session; retry is idempotent` | `src/octop_memory/server/mcp.py:392` | 整批事件已存在 | `recorded=False`, `accepted=0` |
| `LLM call failed: ...` / `parse failed: ...` / `episode extractor crashed: ...` | `src/octop_memory/pipeline/episode/__init__.py:166` / `:181`、`src/octop_memory/application/runtime.py:744` | Episode/抽取失败 | 非致命旁路，主链继续 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增错误码：先在 `src/octop_memory/adapters/bridge/handlers.py:28-35` 或 `server/admin.py` 定义 → 在本页第 1/2 节登记 → 同步 [入向接口全集](api-reference.md) 的错误分支列与 `tests/test_bridge_server.py tests/test_server.py`。
2. 改降级字面量：`src/octop_memory/application/runtime.py` 与 `pipeline/extractor/*` → 同步 [配置手册](configuration.md)、[Runbook](../operations/runbook-and-observability.md) 症状分支与 `tests/test_extract_cursor_failure_retry.py`。
3. 改 `REPORTABLE_ERRORS` / `VECTOR_ERRORS`：`src/octop_memory/storage/driver_errors.py:21-64` → 评估是否会把编程错误吞掉 → 跑 `pytest tests/test_llm_client.py tests/test_vector_chroma.py`。
4. 改条件写回失败语义：`src/octop_memory/pipeline/page/regenerator.py:150` → 同步 [WF-01](../business/wf-capture-extract-promote.md) 与 `tests/test_page_regen.py`；`stale_snapshot` 不得改成无条件 upsert。
5. 诚实规则：本页所有字面量均来自源码 `Grep` 核验；未找到实现的错误码一律写「未找到」，不推测编号。
