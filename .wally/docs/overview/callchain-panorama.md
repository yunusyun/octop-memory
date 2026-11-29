---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/server/app.py, src/octop_memory/server/registry.py, src/octop_memory/application/runtime.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/promotion/__init__.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/core.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/application/host_files.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/adapters/cli/dashboard.py, src/octop_memory/operations/retention.py, src/octop_memory/service.py]
symbols: [memory_capture, MemoryRuntime.capture, MemoryRuntime.extract, PromotionWorker.promote, recall_for_prompt, SpaceRegistry.call, Bridge.handle, serve, start_polling, regenerate_dirty, reconcile_manual_documents]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

提炼贯穿全仓的 3 条主干执行链路：`CC-01` 同步写入链（捕获→抽取→晋升→脏页）、`CC-02` 同步读取链（自动注入/显式工具检索）、`CC-03` 异步与后台治理链（手动文档复核、页重生成、宿主文件轮询）。静态搜索在线程投递、stdio 子进程、JSON-RPC 动态分发与 ContextVar 注入处会断链，第 3 节显式连接投递点与消费入口。分层总览见 [系统技术架构](system-architecture.md)，业务流专页见 [业务总表](../business/index.md)。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 会话捕获 → 抽取 → 晋升 → 脏页 | 同步（MCP 工具内 `to_thread`） | `memory_capture`（`src/octop_memory/server/mcp.py:270`） | `{ns}_raw_events` / `{ns}_candidates` / `{ns}_atoms` / `EntityPage.dirty` | [`wf-capture-extract-promote.md`](../business/wf-capture-extract-promote.md) |
| `CC-02` | 自动提示词召回 / 显式工具检索 | 同步（只读，`to_thread`） | `MemoryService.recall`（`src/octop_memory/service.py:90`）或 `memory_search`（`server/mcp.py:77`） | `RecallResult.{snippets,rendered}`，只读 | [`wf-recall.md`](../business/wf-recall.md) |
| `CC-03` | 手动文档治理 / 后台页重生成 / 文件轮询 | 宿主后台 worker + 守护线程 | `set_manual_review_scheduler`（`service.py:123`）、`start_polling`（`application/host_files.py:401`） | `manual_documents/v1`、页正文、SQLite sidecar | [`wf-manual-document-governance.md`](../business/wf-manual-document-governance.md) |

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：写入主链

```text
MCP memory_capture (src/octop_memory/server/mcp.py:270)
  ├─ [guard: scope] _require("write") (mcp.py:284) -> 缺失抛 PermissionError
  ├─ [guard: batch] len(events) > 200 -> ValueError("[batch_too_large]") (mcp.py:313-314)
  ├─ [transform] 规范化 events + _event_key 去重 (mcp.py:336-365) -> normalized list
  ├─ [outbound: 仓库内] runtime.capture({session_id,thread_id,user,host,events,...}) (mcp.py:394-403)
  │    └─ MemoryRuntime.capture (src/octop_memory/application/runtime.py:404) -> Memory.add_raw_batch (src/octop_memory/core.py:341) -> SQLite/PG
  ├─ [if extract=True] runtime.extract({session_id, promote:false}) (mcp.py:404-406)
  │    └─ MemoryRuntime.extract (application/runtime.py:529) -> _extract_impl (:614)
  │         ├─ [batch] _chunk_events 100/20000 (pipeline/extractor/__init__.py:106)
  │         ├─ [outbound: LLM] CandidateExtractor.extract (extractor/__init__.py:202) -> call_llm (:276)
  │         │    └─ err -> failure_reason，整轮停止、游标不推进 (extractor/__init__.py:250)
  │         └─ [commit] 候选 + extracted_ids/v1/<session> 单事务 (application/runtime.py:821)
  ├─ [review] MemoryRuntime.promote (application/runtime.py:752) / memory_promote (mcp.py:497)
  │    └─ PromotionWorker.promote (src/octop_memory/pipeline/promotion/__init__.py:140) -> 五检 checks.py:182-492
  ├─ [side-chain] mark_entity_dirty_after_promote (pipeline/page/trigger.py:26) -> EntityPage.dirty
  └─ [return] {marker, recorded, session_id, accepted, skipped_duplicates, skipped} (mcp.py:432-444)
```

### `CC-02`：读取主链

```text
MemoryService.recall (src/octop_memory/service.py:90) / MCP memory_search (server/mcp.py:77)
  ├─ [offload] asyncio.to_thread(registry.call, space, _run) (server/mcp.py:124)
  │    └─ SpaceRegistry.call (src/octop_memory/server/registry.py:70) 每空间锁 -> _open 懒加载 Memory
  ├─ [guard] 空 query -> RecallResult([], "") (pipeline/recall/__init__.py:372-373)
  ├─ [cache] RecallCache.get (pipeline/recall/cache.py:64) -> 命中直接返回
  ├─ [parse/route] tokenize_text (pipeline/recall/parser.py:220) -> route (pipeline/recall/router.py:57)
  ├─ [gather] gather_candidates (pipeline/recall/multi_source.py:49)
  │    ├─ [if atom_only=False] _gather_page_headlines / _gather_vector_atoms (multi_source.py:354 / :401)
  │    └─ [guard] min_token_coverage 不达标 -> 不占实体槽
  ├─ [raw policy] _apply_raw_policy (application/runtime.py:1177)，当前会话 raw 恒排除
  ├─ [rerank] score_candidate (pipeline/recall/rerank.py:151) -> diversify (:diversify.py:33) -> suppress (:suppress.py:110)
  ├─ [budget] try_charge (pipeline/recall/budget.py:113) -> 超限丢弃低分片段
  ├─ [render] _render (pipeline/recall/__init__.py:233) -> RecallResult
  └─ [err] except DRIVER_ERRORS -> 记 warning 返回空召回 (pipeline/recall/__init__.py:394-396)
```

### `CC-03`：治理与后台链

```text
MemoryService.save (src/octop_memory/service.py:196)
  └─ [notify: 非阻塞] self._manual_review_scheduler() (service.py:123) 立即返回
       └─ [host worker] review_new_memory(max_atoms=20) (service.py:131)
            ├─ run_entity_dreaming (pipeline/lifecycle/dreaming.py:36) -> entity_review journal
            └─ provider() 当前文档 -> MemoryRuntime.reconcile_manual_documents (application/runtime.py:140)
                 └─ operations.retention.reconcile_manual_documents (operations/retention.py:91)
                      ├─ [guard] 高置信互斥 + 有效引文 -> 软停用旧 atom + 替换 Candidate + journal
                      ├─ [guard] is_current() 假 -> 丢弃计划不写回 (retention.py:213)
                      └─ [commit] set_meta(manual_documents/v1) + recall/v1 (retention.py:353-355)

[daemon thread] HostFilesIndex.start_polling (application/host_files.py:401)
  └─ threading.Thread(name="octopmemory-host-files-poll") (host_files.py:429)
       └─ _loop: scan_once(root) (host_files.py:324) -> sleep(interval=30) -> 循环；stop() (host_files.py:432) 终止

[cron/CLI] regenerate_dirty (src/octop_memory/pipeline/page/regenerator.py:255)
  └─ regenerate_page (:96) -> LLM tier=heavy (:166) -> _apply_success (:348)
       └─ [guard] 条件 UPDATE 比对 mutation_version，失败返回 stale_snapshot (:150)
```

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

静态搜索在以下位置断链，本表显式连接投递点与消费入口：

| 投递方符号（`路径:行号`） | 桥接机制（Thread / Queue / Subprocess / 动态路由表） | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `HostFilesIndex.start_polling`（`src/octop_memory/application/host_files.py:401`） | `threading.Thread(daemon=True)`（`:429`） | `scan_once`（`:324`）循环消费 | `workspace_root` + `include_globs` |
| `HostFilesIndex.stop`（`:432`） | 停止标志 + join | 轮询线程退出 | 无 |
| `TokenAuthMiddleware.__call__`（`src/octop_memory/server/app.py:36`） | 4 个 `ContextVar`（`:63-68`） | 各 MCP 工具 `_current_space.get()`（`server/mcp.py:87`） | `space_id` / `scopes` / `token_id` / `client_name` |
| MCP 工具（如 `server/mcp.py:124`） | `asyncio.to_thread(registry.call, ...)` | `SpaceRegistry.call`（`server/registry.py:70`）→ `_run(memory)` | `space_id` + 闭包函数 |
| `Bridge.handle`（`src/octop_memory/adapters/bridge/handlers.py:65`） | 动态 `_dispatch` 字典（`:51`）+ `build_dispatch`（`application/dashboard_data.py:1170`） | 各 `handler(params)` | `{"method":str,"params":dict,"id":...}` |
| `serve`（`src/octop_memory/adapters/bridge/server.py:144`） | stdin/stdout 行帧（子进程由 OpenClaw TS shell spawn） | `_handle_one`（`:167`）→ `bridge.handle` | 单行 JSON |
| `Bridge.main`（`:233`） | `--config-json` 运行期 JSON → `MemoryRuntimeConfig` | `_parse_bridge_config`（`:297`） | `recall/capture/privacy/llm/extraction` 字典 |
| `page edit`（`src/octop_memory/adapters/cli/page_cmd.py:223`） | `subprocess.run([editor, tmp_path])` | 外部编辑器进程 | 临时 Markdown 文件 argv |
| `dashboard`（`src/octop_memory/adapters/cli/dashboard.py:123`） | `threading.Thread(daemon=True)` | `_open_browser` → `webbrowser.open(url)` | 本地 URL |
| `set_manual_review_scheduler`（`src/octop_memory/service.py:123`） | 宿主非阻塞回调（无内置队列） | `review_new_memory`（`:131`） | 无参数回调 |
| `memory_capture`（`server/mcp.py:404-406`） | `with suppress(Exception)` 包裹可选 extract | `MemoryRuntime.extract`（`application/runtime.py:529`） | `{"session_id","promote":false}` |

## 4. 异常短路出口汇总

| 链路 | 短路条件 | 出口行为 | 锚点 |
|---|---|---|---|
| `CC-01` | `events > 200` / 空正文 / Codex 收据参数非法 | `ValueError`，无写入 | `src/octop_memory/server/mcp.py:313` / `:322` / `:299` |
| `CC-01` | 模型批次失败 | `failure_reason`，候选与游标都不提交 | `src/octop_memory/pipeline/extractor/__init__.py:250` |
| `CC-01` | 全事件重复 | `accepted=0` + 幂等说明 | `src/octop_memory/server/mcp.py:384-393` |
| `CC-02` | 空查询 / `DRIVER_ERRORS` | 空 `RecallResult`，不抛给用户 | `src/octop_memory/pipeline/recall/__init__.py:372` / `:394` |
| `CC-02` | 单源超时 | `with_deadline` 短路该阶段 | `src/octop_memory/pipeline/recall/timeout.py:53` |
| `CC-03` | 文档并发变更 / 陈旧页 revision | 丢弃计划 / `stale_snapshot` | `src/octop_memory/operations/retention.py:213` / `pipeline/page/regenerator.py:150` |
| 全部 | `REPORTABLE_ERRORS` | Bridge 映射 `-32603`，不无限重试 | `src/octop_memory/adapters/bridge/handlers.py:92-94` |

完整错误与降级字面量见 [错误码字典](../contracts/error-codes.md)，字段变形规则见 [参数组装映射](../integrations/topology-and-mapping.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增主干链路：先在本页第 1 节登记 `CC-*` → 在第 2 节写符号调用树 → 在第 3 节补断链桥接 → 同步 [业务总表](../business/index.md) 与 [系统技术架构](system-architecture.md)。
2. 改线程/子进程投递点：核对 `application/host_files.py:401`、`server/mcp.py:124`、`adapters/bridge/server.py:144`；新增守护线程须提供 `stop()` 并在 lifespan/finally 里终止。
3. 改动态分发表：`adapters/bridge/handlers.py:51` 与 `application/dashboard_data.py:1170` → 同步 [Bridge 方法契约](../contracts/api/bridge-jsonrpc.md) 与本页第 3 节。
4. 改 ContextVar 注入：`server/app.py:63-68` → 同步全部 MCP 工具的 `_current_*.get()` 与 [接入层](../architecture/api-and-mcp-service.md)。
5. 必跑回归：`pytest tests/test_recall_pipeline.py tests/test_bridge_extract.py tests/test_bridge_server.py tests/test_server.py tests/test_page_regen.py`，再跑 `make all`。
