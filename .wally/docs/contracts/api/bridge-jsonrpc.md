---
kind: api-contract
scope: bridge-jsonrpc
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/bridge/__init__.py, src/octop_memory/application/dashboard_data.py, src/octop_memory/application/runtime.py, src/octop_memory/application/path_projection.py, src/octop_memory/storage/driver_errors.py, pyproject.toml]
symbols: [Bridge, handle, _handshake, _dispatch, _error, build_dispatch, serve, _handle_one, _parse_bridge_config, PROTOCOL_VERSION, PathError, REPORTABLE_ERRORS]
upstream: [contracts/api-reference.md, architecture/api-and-mcp-service.md]
downstream: [contracts/error-codes.md, integrations/topology-and-mapping.md]
---

# stdio JSON-RPC 逐方法契约（35 个方法）

本页展开 `octopmemory-bridge`（`pyproject.toml:91`）的全部 JSON-RPC 方法。`Bridge._dispatch`（`src/octop_memory/adapters/bridge/handlers.py:51-63`）合并 10 个基础方法与 `dashboard_data.build_dispatch`（`src/octop_memory/application/dashboard_data.py:1153`）返回的 25 个方法。传输为 stdin/stdout 单行 JSON 帧（`src/octop_memory/adapters/bridge/server.py:144-164`），无鉴权、无 TCP（同机子进程，`adapters/bridge/__init__.py:1-27`）。

## 1. 公共协议、包络与错误码

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 请求包络 | `{"jsonrpc":"2.0","id":...,"method":str,"params":dict}`；`method` 非字符串返回 `-32600`，`params` 非对象返回 `-32602` | `src/octop_memory/adapters/bridge/handlers.py:67-74` |
| 响应包络 | 成功 `{"jsonrpc":"2.0","id","result":...}`（`:96`）；失败 `{"jsonrpc":"2.0","id","error":{"code","message"}}`（`:108-113`） | `:96` / `:108` |
| 解析错误 | 坏 JSON / 非对象 → `id:null` + `-32700` | `src/octop_memory/adapters/bridge/server.py:167-179` |
| 未知方法 | `-32601`，消息为「unknown method」附具体方法名 | `src/octop_memory/adapters/bridge/handlers.py:76-78` |
| 协议版本 | `PROTOCOL_VERSION = "1.0"`，handshake 返回，TS 客户端不匹配即拒启 | `src/octop_memory/adapters/bridge/__init__.py:34` / `handlers.py:101` |
| 异常翻译 | `_NotFoundError`/`dashboard_data._NotFoundError` → `-32010`；`_HostFileUnavailableError` → `-32012`；`PathError` → `-32011`；`ValueError` → `-32602`；`REPORTABLE_ERRORS` → `-32603` | `src/octop_memory/adapters/bridge/handlers.py:82-94` |
| 降级边界 | `REPORTABLE_ERRORS` 不含 `Exception`/`AssertionError` | `src/octop_memory/storage/driver_errors.py:38` |
| 启动参数 | `--namespace`（必填）、`--db-path`、`--backend`、`--dsn-env`、`--log-level`、`--host-files-root`、`--host-files-allow`、`--host-files-poll-interval`、`--config-json`、`--probe` | `src/octop_memory/adapters/bridge/server.py:52-136` |
| 运行时配置 | `--config-json` 解析为 `MemoryRuntimeConfig(recall/capture/privacy/llm/extraction)` | `src/octop_memory/adapters/bridge/server.py:297-314` |

## 2. 10 个基础方法（`Bridge._dispatch`，`src/octop_memory/adapters/bridge/handlers.py:51-62`）

| 方法 | 入参键（类型 / 约束） | 出参要点 | Handler 锚点 |
|---|---|---|---|
| `handshake` | `client_version`（可选） | `{"protocol_version","client_version","server":"octop-memory.bridge","namespace"}` | `src/octop_memory/adapters/bridge/handlers.py:98-105` |
| `stats` | 见 `MemoryRuntime.stats` | 各层计数 | `src/octop_memory/application/runtime.py:201` |
| `reindex` | 见 `MemoryRuntime.reindex` | 重建索引报告 | `src/octop_memory/application/runtime.py:225` |
| `memory_search` | `query`, `corpus`, `atomOnly`, `maxResults`, `minScore`, `from`, `lines`, `path`, `session_id`, `thread_id`（`application/runtime.py` 参数键） | `{"hits":[...],"total","empty_reason","warning"}` | `src/octop_memory/application/runtime.py:241` |
| `memory_get` | `path`, `from`, `lines` | `{"excerpt",...}`，路径经 `parse_path`（`src/octop_memory/application/path_projection.py:101`） | `src/octop_memory/application/runtime.py:371` |
| `capture` | `session_id`, `thread_id`, `user`, `host`, `events`, `evidence_for_turn` | `{"accepted","skipped_*"}` | `src/octop_memory/application/runtime.py:404` |
| `extract` | `session_id`, `promote`, `max_candidates`, `incremental`, `max_tokens` | `{"candidates","promoted","failure_reason","cap_warning","llm_calls"}` | `src/octop_memory/application/runtime.py:529` |
| `promote` | 候选 ID 集合 | 五检结果计数 | `src/octop_memory/application/runtime.py:752` |
| `reconcile_manual_documents` | `documents`（`dict[str,str]`）、`maxAtoms`（正整数，默认 100） | 治理报告（含 `checked`/`uncertain`/`status`） | `src/octop_memory/application/runtime.py:140` |
| `manual_document_review_status` | `documents`（可选） | 只读审计状态，不调模型 | `src/octop_memory/application/runtime.py:162` |

## 3. 25 个 `dashboard_data.build_dispatch` 方法（`src/octop_memory/application/dashboard_data.py:1170-1195`）

| 方法组 | 方法名（全量） | 公共入参键 | Handler 定义锚点 |
|---|---|---|---|
| 列表（6） | `list_atoms`, `list_raw_events`, `list_entities`, `list_episodes`, `list_journal`, `list_candidates` | `query`, `status`, `session_id`, `event_type`, `entity_id`, `emotion`, `importance_min`, `intensity_min`, `date_from`, `date_to`, `time_from`, `time_to`, `include_deprecated`, `limit`（默认 50，上限 500，`:92`）, `offset`, `order`, `order_by` | `src/octop_memory/application/dashboard_data.py:188` / `:297` / `:349` / `:410` / `:530` / `:613` |
| 单条读取（5） | `get_atom`, `get_entity`, `get_episode`, `get_raw_event`, `get_candidate` | `atom_id` / `entity_id` / `episode_id` / `event_id` / `candidate_id` | `:708` / `:722` / `:741` / `:686` / `:697` |
| 统计（4） | `stats_counts`, `stats_growth`, `stats_atom_kinds`, `recent_journal` | `days`, `action`, `target_type`, `limit` | `:757` / `:793` / `:844` / `:860` |
| 复核动作（5） | `promote_candidate`, `reject_candidate`, `deprecate_atom`, `create_atom`, `replace_atom` | `candidate_id`, `atom_id`, `reason`, `actor`, `note`, `assertion`, `entity_name`, `entity_type`, `kind`, `importance`, `confidence`, `target_atom_id`, `target_candidate_id`, `target_entity_id` | `:873` / `:915` / `:961` / `:985` / `:1025` |
| 终端视图（5） | `terminal_about_me`, `terminal_current_focus`, `terminal_things_you_told_me`, `terminal_recent_stories`, `terminal_entities` | `topic`, `limit` | `:1102` / `:1109` / `:1116` / `:1123` / `:1131` |

> 每个 handler 都是 `fn(memory, params)` 的一参闭包（`build_dispatch` 的 `_bind`，`src/octop_memory/application/dashboard_data.py:1162-1168`），因此 Bridge 无需感知方法签名差异。

## 4. 参数范围与分页约定

| 参数 | 类型 | 默认 / 约束 | 源码锚点 |
|---|---|---|---|
| `limit` | `int` | 默认 `50`，`_limit` 上限 `500` | `src/octop_memory/application/dashboard_data.py:92` |
| `offset` | `int` | `0`，负值归零 | `:100` |
| `query` | `str` | 由 `_matches_query` 做多片段匹配 | `:176` |
| `date_from` / `date_to` / `time_from` / `time_to` | ISO 字符串 | `_opt_iso` 解析（`:80`） | `:80` |
| `status` / `order` / `order_by` | `str` | 直接透传后端过滤 | `:188` |
| `events` | `list[dict]` | bridge `capture` 逐条规范化 | `src/octop_memory/application/runtime.py:404` |
| `documents` | `dict[str,str]` | 非该类型抛 `ValueError("documents must map filenames to text")` | `src/octop_memory/application/runtime.py:145-149` |
| `maxAtoms` | `int` | 正整数，默认 100；`bool` 被拒 | `src/octop_memory/application/runtime.py:151-153` |

- **出参分页结构**：`_paginate`（`src/octop_memory/application/dashboard_data.py:136`）统一返回带 `total` 与 `has_more` 的列表；`_to_jsonable`（`:121`）把 dataclass/datetime 转为可序列化结构。
- **错误分支**：`PathError`（`src/octop_memory/application/path_projection.py:93`）→ `-32011`；未找到 → `-32010`；宿主文件不可用 → `-32012`；`ValueError` → `-32602`；驱动/载荷异常 → `-32603`（记录 `logger.exception`）。

## 5. 共变耦合与新增方法清单（Agent Co-Change Playbook）

1. 新增方法：在 `src/octop_memory/adapters/bridge/handlers.py:51` 或 `src/octop_memory/application/dashboard_data.py:1170` 注册键 → 实现 `fn(memory, params)` → 在 [入向接口全集](../api-reference.md) 与本页补表 → 同步 [参数组装映射](../../integrations/topology-and-mapping.md)。
2. 改 `PROTOCOL_VERSION`：`src/octop_memory/adapters/bridge/__init__.py:34` 为破坏性变更通道，必须同步 TS 客户端（`plugins/openclaw/octopmemory/src/bridge.ts`）与 `handshake`（`handlers.py:98`）。
3. 改错误码集合：`src/octop_memory/adapters/bridge/handlers.py:28-35` → 同步 [错误码字典](../error-codes.md) 与 `tests/test_bridge_server.py`。
4. 改 `--config-json` 结构：`src/octop_memory/adapters/bridge/server.py:297-314` → 同步 `MemoryRuntimeConfig`（`src/octop_memory/application/config.py:10`）与 [配置手册](../configuration.md)。
5. 必跑回归：`pytest tests/test_bridge_server.py tests/test_bridge_extract.py tests/test_bridge_dashboard.py tests/test_bridge_host_files.py tests/test_bridge_path_projection.py`。
