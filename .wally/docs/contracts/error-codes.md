---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/server/app.py, src/octop_memory/server/admin.py, src/octop_memory/server/control.py, src/octop_memory/server/mcp.py, src/octop_memory/storage/driver_errors.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/pipeline/extractor/parser.py, src/octop_memory/pipeline/recall/timeout.py, src/octop_memory/pipeline/page/trigger.py, src/octop_memory/application/runtime.py, src/octop_memory/application/path_projection.py, src/octop_memory/adapters/cli/raw_cmd.py, src/octop_memory/types.py]
symbols: [ERR_PARSE, ERR_INVALID_REQUEST, ERR_METHOD_NOT_FOUND, ERR_INVALID_PARAMS, ERR_INTERNAL, ERR_PATH_NOT_FOUND, ERR_PATH_INVALID, ERR_HOST_FILE_UNAVAILABLE, LLMClientError, SearchIndexUpgradeRequired, ExtractorParseError, PathError, SpaceConflictError, TimeoutExceededError, REPORTABLE_ERRORS, VECTOR_ERRORS, failure_reason, stale_snapshot, no_matches]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md]
---

# 错误码、异常传播与降级标识字典

全量归档本仓业务错误码、自定义异常、下游错误码翻译规则与后台降级标识（`failure_reason` / `degraded` 类字面量）。只记录源码真实存在的错误类型与字面量，严禁虚构编号；协议包络见 [入向接口契约全集](api-reference.md) 与 [宿主进程契约](../integrations/downstream/host-processes.md)，排障路径见 [可观测性与故障定位](../operations/runbook-and-observability.md)。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外状态码 / 错误结构 | 是否阻断写盘或重试 |
|---|---|---|---|
| `src/octop_memory/adapters/bridge/handlers.py:82-94` | `_NotFoundError`、`dashboard_data._NotFoundError` | JSON-RPC `-32010` (`ERR_PATH_NOT_FOUND`) | 阻断访问 |
| `handlers.py:86-87` | `_HostFileUnavailableError` | `-32012` (`ERR_HOST_FILE_UNAVAILABLE`) | 阻断访问 |
| `handlers.py:88-89` | `PathError` | `-32011` (`ERR_PATH_INVALID`) | 阻断访问 |
| `handlers.py:90-91` | `ValueError` | `-32602` (`ERR_INVALID_PARAMS`) | 阻断写入 |
| `handlers.py:92-94` | `REPORTABLE_ERRORS` | `-32603` (`ERR_INTERNAL`)，`logger.exception` | 记日志后返回错误，不自动无限重试 |
| `src/octop_memory/adapters/bridge/server.py:173-178` | `json.JSONDecodeError` / 非对象帧 | `-32700` (`ERR_PARSE`)，`id: null` | 丢弃该帧 |
| `src/octop_memory/server/app.py:43-62` | 缺/无效 Bearer、space 不匹配、携带 `X-Octop-Agent-Id` | HTTP `401` / `403` / `400` JSON `{"error": "..."}` | 阻断请求 |
| `src/octop_memory/server/admin.py:50-65` | 无会话 / 越权 / token 不存在 | HTTP `401` / `403` / `404` `HTTPException` | 阻断管理操作 |
| `src/octop_memory/application/runtime.py:554-576` | `LLMClientError` 等模型异常 | 响应字典 `failure_reason` 字段，**不是 JSON-RPC error** | 不推进抽取游标，不写残缺候选 |
| `src/octop_memory/ports/llm/openai_compat.py:172-192` | `HTTPError`/`TimeoutError`/`URLError` | `LLMClientError` 并指数退避重试 | 可重试集合内重试，否则上抛 |

## 2. 对外接口与领域层错误全表

| 错误码 / 异常类型 / 关键错误字面量 | 状态码 / 编号 | 产出函数与精确源码行（`路径:行号`） | 精确触发条件 | 调用方或排障处置动作 |
|---|---|---|---|---|
| `ERR_PARSE` | `-32700` | `src/octop_memory/adapters/bridge/handlers.py:28` | stdio 帧非法 JSON 或非对象 | 检查宿主是否一行一帧 |
| `ERR_INVALID_REQUEST` | `-32600` | `handlers.py:29`,`handlers.py:71-72` | `method` 非字符串 | 补 `method` 字段 |
| `ERR_METHOD_NOT_FOUND` | `-32601` | `handlers.py:30`,`handlers.py:76-78` | 未知 method 名 | 核对 `Bridge._dispatch` 与 `build_dispatch` 两张表 |
| `ERR_INVALID_PARAMS` | `-32602` | `handlers.py:31`,`handlers.py:73-74` | `params` 非对象或 `ValueError` | 修参数字典 |
| `ERR_INTERNAL` | `-32603` | `handlers.py:32`,`handlers.py:92-94` | `REPORTABLE_ERRORS` 命中 | 查 stderr 日志与 `logger.exception` |
| `ERR_PATH_NOT_FOUND` | `-32010` | `handlers.py:33`,`handlers.py:82-85` | `memory_get` 路径不存在 | 重新 `memory_search` 取有效 path |
| `ERR_PATH_INVALID` | `-32011` | `handlers.py:34`,`handlers.py:88-89` | `PathError` (`src/octop_memory/application/path_projection.py:93`) | 检查虚拟路径段数 `MIN_PATH_PARTS=2` (`path_projection.py:48`) |
| `ERR_HOST_FILE_UNAVAILABLE` | `-32012` | `handlers.py:35`,`handlers.py:86-87` | 宿主 Markdown 快照不可用 | 检查 `--host-files-root` 与轮询线程 |
| `missing bearer token` | HTTP `401` | `src/octop_memory/server/app.py:43-45` | 缺 `Authorization` | 补 Bearer 令牌 |
| `invalid or revoked token` | HTTP `401` | `app.py:47-49`,`app.py:60-62` | `authenticate` 空或 `record_use` 失败 | 重新 `token create`/`rotate` |
| `token is bound to another space` | HTTP `403` | `app.py:50-53` | `X-Octop-Space` 与令牌 space 不一致 | 去掉或改对 space 头 |
| `token space is not registered` | HTTP `403` | `app.py:57-59` | `get_space` 返回 `None` | `space create` 注册 |
| `omit X-Octop-Agent-Id...` | HTTP `400` | `app.py:54-56` | 携带 `X-Octop-Agent-Id` | 移除该头，space 由令牌决定 |
| `admin session required` | HTTP `401` | `src/octop_memory/server/admin.py:53` | 会话无效或缺 `admin` scope | `auth code` → `session/exchange` |
| `session is bound to another space` | HTTP `403` | `admin.py:58` | session.space_id 不匹配 | 换对应 space 会话 |
| `token not found` | HTTP `404` | `admin.py:62-63` | `get_token` 返回 `None` | 核对 token_id |
| `SpaceConflictError` | `ValueError` 子类 → `409` 语义 | `src/octop_memory/server/control.py:24`,`:215` | 注册时命名空间/存储冲突 | 换 space_id 或存储配置 |
| `LLMClientError` | 异常 | `src/octop_memory/ports/llm/_protocol.py:87-92` | LLM 传输/模型失败 | 抽取收敛为 `failure_reason` |
| `NoopLLMClient` 提示串 | 异常文本 | `src/octop_memory/ports/llm/_protocol.py:114` | 未配置 LLM 后端 | 安装宿主适配器或 `--dev-llm` |
| `SearchIndexUpgradeRequired` | 异常 | `src/octop_memory/storage/backends/__init__.py:32-39` | raw 索引缺文本投影 | 跑 `octop-memory db upgrade-index`，`src/octop_memory/adapters/cli/raw_cmd.py:220` 捕获 |
| `ExtractorParseError` | `ValueError` 子类 | `src/octop_memory/pipeline/extractor/parser.py:56` | 抽取输出违反枚举/反稀释 | 丢弃该批候选，记 `failure_reason` |
| `_EpisodeParseError` | 异常 | `src/octop_memory/pipeline/episode/__init__.py:197` | Episode 输出解析失败 | 非致命 enrich 失败 |
| `TimeoutExceededError` | 异常 | `src/octop_memory/pipeline/recall/timeout.py:40` | 召回硬超时 200ms | 保留已完成阶段结果 |
| `[batch_too_large] events=... limit=200` | `ValueError` 文本 | `src/octop_memory/server/mcp.py:313-314` | `memory_capture` 事件超 200 | 拆小批次重发 |
| `memory_search: 'query' must be a non-empty string` | `ValueError` 文本 | `src/octop_memory/server/mcp.py:89-90` | 空查询 | 传非空 query |
| `no matching candidates` | `ValueError` 文本 | `src/octop_memory/server/mcp.py:509-510` | `memory_promote` 无匹配候选 | 先 `memory_candidates` 核对 ID |
| `Codex review evidence is unavailable` | `ValueError` 文本 | `src/octop_memory/server/mcp.py:223`,`mcp.py:255` | Codex 证据归属校验失败 | 核对 event_id/turn_id/caller |
| `llm config: 'endpoint'/'model' is required` | `LLMClientError` 文本 | `src/octop_memory/ports/llm/openai_compat.py:115-117` | `--config-json` 缺必填键 | 补 `endpoint`/`model` |

## 3. 下游错误码 → 本仓错误翻译矩阵（Downstream Error Translation）

| 下游系统 | 下游原始错误码 / 条件 | 本仓拦截位置（`路径:行号`） | 翻译后的本仓错误码 / 降级返回值 |
|---|---|---|---|
| [LLM 网关](../integrations/downstream/llm-gateway.md) | `HTTP 408/429/5xx` | `src/octop_memory/ports/llm/openai_compat.py:181-183` | 指数退避重试，耗尽抛 `LLMClientError` → `failure_reason` |
| LLM 网关 | `HTTP 4xx` 非重试集合 | `openai_compat.py:184` | 立即 `LLMClientError`，不重试 |
| LLM 网关 | 非 JSON / 形状异常 | `openai_compat.py:200-214` | `LLMClientError`，不猜测字段 |
| LLM 网关 | `TimeoutError` / `URLError` | `openai_compat.py:185-192` | 重试或抛 `LLMClientError` |
| [PostgreSQL](../integrations/downstream/postgresql.md) | `psycopg.Error` | `src/octop_memory/storage/driver_errors.py:13-21`,`:38` | 归入 `REPORTABLE_ERRORS` → 桥 `-32603` |
| PostgreSQL | `LockNotAvailable` | `src/octop_memory/storage/backends/postgres_checkpoint_retention.py:13` | 捕获后跳过/重试，不无限等待 |
| PostgreSQL | `PoolClosed` | `src/octop_memory/storage/backends/postgres_pool.py:19`,`:50-55` | 引用计数收口，仅最后释放真关闭 |
| [Chroma](../integrations/downstream/chroma.md) / [Qdrant](../integrations/downstream/qdrant.md) | `VECTOR_ERRORS` | `src/octop_memory/storage/driver_errors.py:53-64` | `search` 返回 `[]`，`delete` 记 warning 后返回 |
| [Embedding 服务](../integrations/downstream/embedding-provider.md) | 缺 `OPENAI_API_KEY` | `src/octop_memory/storage/vector/embeddings.py:91-97` | `ValueError` 提示显式传参或设环境变量 |
| [宿主进程](../integrations/downstream/host-processes.md) | 编辑器非零退出 | `src/octop_memory/adapters/cli/page_cmd.py:223-226` | 不保存，`sys.exit(returncode)` |

## 4. 后台异步任务失败与优雅降级标识表（`degraded` / `reason` Literals）

| 标识字符串字面量 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `failure_reason` | `src/octop_memory/application/runtime.py:576`,`:645`,`:670`,`:735`,`:744` | 抽取/晋升/页面/Episode 阶段失败 | 响应带原因文本，不抛 RPC error，不提交残缺数据 |
| `extractor_failed` | `src/octop_memory/types.py:113` | 候选状态枚举之一 | 候选入降级态，待重试或人工处理 |
| `no_matches` | `src/octop_memory/application/runtime.py:367`、`src/octop_memory/server/mcp.py:109` | 检索无命中 | `empty_reason` 置该串，结果为空列表 |
| `upgrade_hint` | `src/octop_memory/application/runtime.py:306` | 索引版本过期 | 显式工具检索跳过 pending raw 并附带升级提示 |
| `stale_snapshot` | `src/octop_memory/core.py:1159-1190` | 页面写回比对 `mutation_version` 陈旧 | 丢弃生成结果，页保持 dirty |
| `too_many_failures` / `backoff` / `clean` | `src/octop_memory/pipeline/page/trigger.py:56-70` | 页面再生成准入判定 | 超 5 次停试、≥3 次软退避、非脏跳过 |
| `cap_warning` | `src/octop_memory/pipeline/extractor/__init__.py:134-155` | 候选超预算 | 合并到结果字典告警 |
| `skipped_duplicates` | `src/octop_memory/server/mcp.py:383`,`:438` | 幂等重投 | 返回重复计数，`accepted=0` |
| `all events already recorded ... retry is idempotent` | `src/octop_memory/server/mcp.py:392` | 会话事件全重复 | 返回幂等提示，不写盘 |
| `episode extractor crashed: ...` | `src/octop_memory/application/runtime.py:744` | Episode 抽取异常 | 仅写 `failure_reason`，不阻断候选提交 |
| `cannot mix facts with legacy proposal arguments` | `src/octop_memory/server/mcp.py:181` | `memory_propose` 新旧参数混用 | 直接 `ValueError` |
| `A Codex review receipt requires only a session...` | `src/octop_memory/server/mcp.py:299` | Codex 回执参数不合法 | 直接 `ValueError` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增 RPC 错误码：改 `src/octop_memory/adapters/bridge/handlers.py:28-35` 常量与 `:80-94` 异常分支 → 补 [MCP 与 RPC 契约](api/mcp-and-rpc.md) §1 与 [宿主进程契约](../integrations/downstream/host-processes.md) §4.1 → 跑 `pytest tests/test_bridge_server.py`。
2. 新增降级字面量：同步 [业务能力总表](../business/index.md) 第 2 节交叉速查、[可观测性与故障定位](../operations/runbook-and-observability.md) 的决策树与对应流程页（[WF-01](../business/wf-capture-extract-promote.md) / [WF-02](../business/wf-recall.md) / [WF-03](../business/wf-page-regeneration.md)）。
3. 修改下游错误翻译：先改对应 `integrations/downstream/*.md` 的第 4 节 C 表，再回写本页第 3 节，确保「下游错误 → 本仓行为」双向一致。
4. 调整异常白名单：`DRIVER_ERRORS`/`PAYLOAD_ERRORS`/`REPORTABLE_ERRORS`/`VECTOR_ERRORS` 定义在 `src/octop_memory/storage/driver_errors.py:21-64`，收窄或放宽都会改变桥 `-32603` 的触发面，须跑 `pytest tests/test_bridge_extract.py tests/test_server.py`。
