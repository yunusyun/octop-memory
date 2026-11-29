---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/server/app.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/recall/multi_source.py, src/octop_memory/pipeline/page/trigger.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/core.py]
symbols: [memory_capture, MemoryService.recall, MemoryService.extract, recall_for_prompt, MemoryRuntime.capture, MemoryRuntime.extract, _chunk_events, gather_candidates, mark_entity_dirty_after_promote, Bridge.handle, promote_candidates]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

本页提炼贯穿全仓的 4 条主干执行链路：捕获写入（CC-01）、模型抽取与事实晋升（CC-02）、提示召回（CC-03）、独立 HTTP MCP 请求（CC-04）。以符号级条件调用树与「静态跳转桥接表」补足 Grep 在线程投递、动态分发表与子进程处的断链；分层背景见 [系统技术架构](system-architecture.md)，业务语义见 [业务架构全景](business-architecture.md)。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 会话捕获写入 L0 | 同步请求 | `memory_capture` (`src/octop_memory/server/mcp.py:270`) / `MemoryService.capture_turn` (`src/octop_memory/service.py:223`) | `{ns}_raw_events` 表 + FTS 索引 | [`business/wf-capture-extract-promote.md`](../business/wf-capture-extract-promote.md) |
| `CC-02` | 抽取 → 晋升 → 脏页 | 宿主后台/显式调用 | `MemoryService.extract` (`src/octop_memory/service.py:254`) | `Candidate` / `AtomCard` / `EntityPage.dirty` / meta 游标 | [`business/wf-capture-extract-promote.md`](../business/wf-capture-extract-promote.md) |
| `CC-03` | 提示召回与渲染 | 同步读 | `MemoryService.recall` (`src/octop_memory/service.py:90`) | `RecallResult.rendered` 注入文本 | [`business/wf-recall.md`](../business/wf-recall.md) |
| `CC-04` | 独立 HTTP MCP 请求 | 同步 + 线程卸载 | `TokenAuthMiddleware.__call__` (`src/octop_memory/server/app.py:36`) | space 令牌计数 + `Memory` 单空间串行调用 | [`business/wf-recall.md`](../business/wf-recall.md) |

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：会话捕获写入 L0

```text
[MCP memory_capture | capture_turn] -> src/octop_memory/server/mcp.py:270 memory_capture(...)
  ├─ [guard: 写权限] src/octop_memory/server/mcp.py:284 _require("write") -> 缺 scope 抛 PermissionError
  ├─ [guard: 批量上限] src/octop_memory/server/mcp.py:312-314 len(events)>200 -> ValueError("[batch_too_large] ... limit=200")
  ├─ [去重归一化] src/octop_memory/server/mcp.py:332-393 _event_key/_raw_key (mcp.py:31-57) -> octop_event_key
  ├─ [outbound: 编排层] src/octop_memory/server/mcp.py:394-403 runtime.capture({session_id,thread_id,user,host,events,evidence_for_turn})
  │    └─ src/octop_memory/application/runtime.py:404-528 capture(params)
  │         ├─ [privacy] _prepare_content/_prepare_payload (runtime.py:1121-1146) 脱敏与角色/长度过滤
  │         └─ [store] src/octop_memory/core.py:341-349 add_raw_batch(events) -> {ns}_raw_events + FTS
  ├─ [dry_run 短路] src/octop_memory/server/mcp.py:323-330 返回 preview，不写盘
  └─ [可选 extract] src/octop_memory/server/mcp.py:404-417 runtime.extract(... promote=False) 异常被 suppress(Exception) 吞掉
```

### `CC-02`：抽取 → 晋升 → 脏页

```text
MemoryService.extract (src/octop_memory/service.py:254-291) -> src/octop_memory/application/runtime.py:529 extract(params)
  ├─ [_extract_impl] src/octop_memory/application/runtime.py:614-751
  ├─ [游标] _load_seen_ids (runtime.py:804-820) 读 meta extracted_ids/v1/{session}，最多 10000 条/次
  ├─ [分批] _chunk_events (src/octop_memory/pipeline/extractor/__init__.py:106-131) 100 事件 / 20000 字符切批
  ├─ [LLM 出向] CandidateExtractor.extract (extractor/__init__.py:158-337) -> LLMClient.call_llm (ports/llm/_protocol.py:50)
  │    └─ [失败短路] runtime.py:667-670 写 failure_reason，游标不推进，后续重试重跑本批输入
  ├─ [事务提交] _persist_seen_ids(strict=True) (runtime.py:821-839) 与 add_candidates 同一事务提交
  ├─ [晋升] src/octop_memory/core.py:1460-1501 promote_candidates -> PromotionWorker (pipeline/promotion/__init__.py:115)
  │    └─ 五检查：check_value / check_evidence / check_entity / check_duplicate / check_conflict (pipeline/promotion/checks.py:182-603)
  ├─ [脏页] mark_entity_dirty_after_promote (src/octop_memory/pipeline/page/trigger.py:26-42) -> mutation_version+1
  └─ [并行 Episode] extract_episodes_for_session (src/octop_memory/pipeline/episode/__init__.py:345) 失败为非致命 enrich
```

### `CC-03`：提示召回与渲染

```text
MemoryService.recall (src/octop_memory/service.py:90-121) -> recall_for_prompt (src/octop_memory/pipeline/recall/__init__.py:324-398)
  ├─ [cache] RecallCache.get (src/octop_memory/pipeline/recall/cache.py:56)，键含 limit/coverage/atom_only/raw_policy/session/manual_context
  ├─ [parse] parse_query (src/octop_memory/pipeline/recall/parser.py:279) -> ParsedQuery + TimeWindow
  ├─ [route] route (src/octop_memory/pipeline/recall/router.py:57) -> RoutingDecision
  ├─ [atom-only 限制] _recall_for_prompt_impl (src/octop_memory/pipeline/recall/__init__.py:399-565) 默认只取 atom + 可选 vector atom
  │    └─ 无匹配 atom -> 空 RecallResult，raw/page_headline/episode 不兜底
  ├─ [gather] gather_candidates (src/octop_memory/pipeline/recall/multi_source.py:49) -> _gather_atoms:253 / _gather_vector_atoms:401
  ├─ [rerank] rerank (src/octop_memory/pipeline/recall/rerank.py:179)，DEFAULT_WEIGHTS=(0.40,0.20,0.15,0.15,0.10) (rerank.py:41)
  ├─ [diversify] diversify (src/octop_memory/pipeline/recall/diversify.py:33)，DEFAULT_PER_ENTITY_CAP=3 (diversify.py:27)
  ├─ [suppress] suppress_duplicates (src/octop_memory/pipeline/recall/suppress.py:110)，DEFAULT_JACCARD_THRESHOLD=0.85 (suppress.py:57)
  ├─ [budget] make_budget_state (src/octop_memory/pipeline/recall/budget.py:139)，DEFAULT_TOTAL_TOKENS=1500 (budget.py:77)
  └─ [render] _render (src/octop_memory/pipeline/recall/__init__.py:233-249) -> RecallResult.rendered / snippets
```

### `CC-04`：独立 HTTP MCP 请求

```text
POST /mcp/ (Streamable HTTP) -> TokenAuthMiddleware.__call__ (src/octop_memory/server/app.py:36-73)
  ├─ [guard: bearer] app.py:41-45 缺 Authorization -> 401 {"error":"missing bearer token"}
  ├─ [auth] control.authenticate(plaintext) (src/octop_memory/server/control.py:341-347) -> 401 invalid or revoked token
  ├─ [guard: space] app.py:50-59 X-Octop-Space 不匹配 / space 未注册 -> 403
  ├─ [guard: agent-id] app.py:54-56 携带 X-Octop-Agent-Id -> 400
  ├─ [usage] control.record_use (src/octop_memory/server/control.py:400-410) 计数并复核未吊销
  ├─ [ContextVar 注入] _current_space/_current_scopes/_current_token/_current_client_name (src/octop_memory/server/mcp.py:25-28, app.py:63-68)
  ├─ [tool dispatch] @mcp.tool (src/octop_memory/server/mcp.py:76-574) -> _require(scope) (mcp.py:60-62)
  ├─ [to_thread] asyncio.to_thread(registry.call, space, _run) (mcp.py:124,140,160,193,227,267,446,494,522,543,572)
  │    └─ SpaceRegistry.call (src/octop_memory/server/registry.py:70-78) -> 每空间 threading.Lock -> Memory 单实例
  └─ [response] JSON 包络 {"hits":[...],"total":int,"empty_reason":...} (mcp.py:106-122)
```

## 3. 跨线程 / 队列 / 子进程 / 动态分发桥接表（Static-Jump Bridges）

| 投递方符号（`路径:行号`） | 桥接机制 | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `asyncio.to_thread(registry.call, space, _run)` (`src/octop_memory/server/mcp.py:124`) | 线程池卸载阻塞 IO | `SpaceRegistry.call` (`src/octop_memory/server/registry.py:70`) | `space_id` + `Callable[[Memory], T]` |
| `HostFilesIndex.start_polling(root, interval)` (`src/octop_memory/adapters/bridge/server.py:278`) | 后台守护线程周期轮询，默认 30s | `HostFilesIndex.scan_once` (`src/octop_memory/application/host_files.py`) | 工作区根目录 + Markdown glob 列表 |
| `Bridge._dispatch` (`src/octop_memory/adapters/bridge/handlers.py:51-63`) | 字符串 → handler 动态分发表 | `dashboard_data.build_dispatch` (`src/octop_memory/application/dashboard_data.py:1153-1197`) | 方法名 → `handler(params)` 闭包 |
| `main.add_command(...)` x26 (`src/octop_memory/adapters/cli/__init__.py:114-142`) | Click 命令组动态注册 | 各 `*_cmd.py` 的 `@click.group` / `@*.command` 处理函数 | `click.Context.obj` 中的 backend/db/namespace |
| `_build_llm_client(llm_cfg)` (`src/octop_memory/application/runtime.py:938-955`) | 按配置字典构造具体客户端 | `OpenAICompatClient.from_config` (`src/octop_memory/ports/llm/openai_compat.py:103-129`) | `endpoint/model/model_heavy/api_key_env/timeout_seconds/max_retries` |
| `_resolve_memory_backend(...)` (`src/octop_memory/core.py:2235`) | 后端工厂按 `backend` 字符串分发 | `SqliteMemoryBackend` / `PostgresMemoryBackend` (`src/octop_memory/storage/backends/`) | `backend_config` 字典 |
| `subprocess.run([editor_resolved, tmp_path], check=False)` (`src/octop_memory/adapters/cli/page_cmd.py:223`) | 宿主外部编辑器子进程 | `apply_entity_page_user_edit` (`src/octop_memory/core.py:1208-1224`) | 临时 Markdown 文件路径（argv 固定列表，先 `shutil.which` 解析） |

## 4. 静态断点与排障提示

`Bridge._dispatch` 的方法名以字符串注册，纯文本 Grep 搜不到调用方，必须回读 `src/octop_memory/adapters/bridge/handlers.py:51-63` 与 `src/octop_memory/application/dashboard_data.py:1170-1196` 两张表才能枚举全部 JSON-RPC 方法；同理 CLI 命令全量清单只在 `src/octop_memory/adapters/cli/__init__.py:114-142` 的 `add_command` 序列中闭合，见 [CLI 命令契约](../contracts/api/cli-commands.md)。`memory_capture` 的 `extract` 分支用 `suppress(Exception)` 吞掉异常（`src/octop_memory/server/mcp.py:405`），排障时应改查 `last_extract_run` meta 与 `failure_reason`，详见 [可观测性与故障定位](../operations/runbook-and-observability.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增一条主干链路：先在本页第 1 节「主干链路索引」登记 `CC-*`，再补 [业务架构全景](business-architecture.md) 的 `WF-*` 与 [业务能力总表](../business/index.md) 的交叉索引，三者编号必须一致。
2. 修改 `to_thread` 卸载点：同步复核 `src/octop_memory/server/registry.py:70-78` 的锁粒度，避免同一 space 出现并发写；新增 MCP tool 时按 [API 与 MCP 契约](../contracts/api/mcp-and-rpc.md) 补 `_require(scope)`。
3. 变更动态分发表：改 `dashboard_data.build_dispatch` 后必须同步 [错误码字典](../contracts/error-codes.md) 的 RPC 错误码表与 `tests/test_bridge_dashboard.py`，否则新方法的异常无法映射到 `error.code`。
4. 调整召回管线阶段顺序：联动 [参数组装与映射矩阵](../integrations/topology-and-mapping.md) 的字段映射表与 `tests/test_recall_token_coverage_floor.py`，并用 [配置项全集](../contracts/configuration.md) 复核 `min_token_coverage` 是否进入缓存键。
