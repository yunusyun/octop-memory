---
kind: component
scope: background-maintenance
status: draft
origin: generated
source_paths: [src/octop_memory/application/host_files.py, src/octop_memory/service.py, src/octop_memory/pipeline/lifecycle/maintenance.py, src/octop_memory/pipeline/lifecycle/dreaming.py, src/octop_memory/pipeline/lifecycle/gc.py, src/octop_memory/pipeline/lifecycle/vacuum.py, src/octop_memory/pipeline/lifecycle/consolidate.py, src/octop_memory/pipeline/lifecycle/checkpoint_gc.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/pipeline/page/trigger.py, src/octop_memory/pipeline/episode/digest.py, src/octop_memory/application/checkpoint_maintenance.py, src/octop_memory/operations/migration/backfill.py, src/octop_memory/adapters/cli/dashboard.py]
symbols: [HostFilesIndex.start_polling, HostFilesIndex.stop, set_manual_review_scheduler, review_new_memory, run_idle_maintenance, run_entity_dreaming, run_gc, compact_vacuum, nudge_vacuum, run_consolidation, prune_checkpoints, regenerate_dirty, should_regenerate, generate_digest, run_checkpoint_retention, backfill_namespace]
upstream: [architecture/index.md, contracts/configuration.md]
downstream: [architecture/core-engine.md, business/wf-manual-document-governance.md]
---

# 后台维护与定时异步任务（Worker 组件）

本仓没有中心化任务队列：`octop-memory` 是可嵌入库，后台工作由「宿主调度 + 显式 CLI/维护调用 + 少量守护线程」三类构成。唯一常驻线程是 `HostFilesIndex` 的文件轮询；其余抽取、页重生成、审计、清理都由宿主在空闲 tick 或 CLI 命令中同步触发。状态与产物全部落 SQLite/PostgreSQL，不依赖进程内内存队列。配置开关见 [配置手册](../contracts/configuration.md)，排障见 [Runbook](../operations/runbook-and-observability.md)。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源 | 间隔 / 超时阈值（配置键） | 执行主函数（`路径:行号`） | 最终状态/产物落点 |
|---|---|---|---|---|
| 宿主文件轮询 | `octopmemory-bridge --host-files-root` | `--host-files-poll-interval` 默认 `30.0` 秒 | `HostFilesIndex.start_polling`（`src/octop_memory/application/host_files.py:401`） | SQLite sidecar 索引快照（`:324` `scan_once`） |
| 文件索引停止 | bridge 退出 `finally` | 无 | `HostFilesIndex.stop`（`:432`） | 停止守护线程并 join |
| 新事实手动文档复核 | `MemoryService.save()` 后的非阻塞回调 | `max_atoms=20`；文档总长上限 100000 字符 | `set_manual_review_scheduler` / `review_new_memory`（`src/octop_memory/service.py:123` / `:131`） | `manual_documents/v1` 审计记录与替换候选 |
| 空闲维护 | 宿主后台 tick / CLI | 磁盘空间与 WAL 阈值触发 | `run_idle_maintenance`（`src/octop_memory/pipeline/lifecycle/maintenance.py:79`） | 索引升级、WAL 截断、增量引导（`:169` / `:283`） |
| 实体梦境审计 | `entity dream --limit 20` / 空闲 worker | 单批游标上限 `limit=20` | `run_entity_dreaming`（`src/octop_memory/pipeline/lifecycle/dreaming.py:36`） | `entity_review` 日志行（`:83` `_record`） |
| 脏页重生成 | `page regen --dirty` / `extraction.regen_pages` | `page_regen_limit=5`（`src/octop_memory/application/config.py:63`） | `regenerate_dirty`（`src/octop_memory/pipeline/page/regenerator.py:255`） | `EntityPage.summary_markdown` 条件写回 |
| 脏页判定 | 候选晋升链 | `dirty=True` 且 `should_regenerate`（`src/octop_memory/pipeline/page/trigger.py:45`） | `mark_entity_dirty_after_promote`（`:26`） | `mutation_version` 递增 |
| 历史清理 GC | `gc run` / 宿主调度 | 按保留天数与数量 | `run_gc`（`src/octop_memory/pipeline/lifecycle/gc.py:98`） | 删除 rejected 候选、deprecated 原子、孤儿 raw（`:188-284`） |
| 物理空间维护 | `db vacuum` / `db compact` | dry_run 预览 | `nudge_vacuum` / `compact_vacuum`（`src/octop_memory/pipeline/lifecycle/vacuum.py:200` / `:245`） | VACUUM / 字段去重，PG 仅让空间可复用 |
| 跨会话合并 | `consolidate run` | 重复簇检测 | `run_consolidation`（`src/octop_memory/pipeline/lifecycle/consolidate.py:129`） | 合并重复 `AtomCard`，保留 `DuplicateCluster`（`:109`） |
| Checkpoint 剪枝 | 宿主调度 / `slim` | 按 count 或 age，保留祖先 | `prune_checkpoints`（`src/octop_memory/pipeline/lifecycle/checkpoint_gc.py:56`） | 保留可重放边界（`_has_pending_work` `:292`） |
| Checkpoint 保留/瘦身 | CLI `db slim` | `--apply --offline` | `run_checkpoint_retention`（`src/octop_memory/application/checkpoint_maintenance.py:24`）、`slim_live_checkpoints`（`:78`） | 备份 + 不删历史的就地瘦身 |
| 周期摘要 | `digest generate` | 日/周/月键 | `generate_digest`（`src/octop_memory/pipeline/episode/digest.py:358`） | `DigestRecord` 落 `{ns}_digests` |
| 历史抽取回填 | `backfill` | `_SlidingWindowLimiter` 限流（`src/octop_memory/operations/migration/backfill.py:90`） | `backfill_namespace`（`:132`） | 按会话补跑抽取并汇总 `BackfillSummary`（`:68`） |
| 浏览器拉起 | `dashboard` 命令 | `1.2` 秒延迟 | `threading.Thread(target=_open_browser, daemon=True)`（`src/octop_memory/adapters/cli/dashboard.py:123`） | 仅打开本地 URL，无业务状态 |

## 2. 执行流与并发控制调用树

```text
Bridge.main (src/octop_memory/adapters/bridge/server.py:233)
  ├─ [config] _parse_bridge_config (src/octop_memory/adapters/bridge/server.py:297) -> MemoryRuntimeConfig
  ├─ [host_files] HostFilesIndex.scan_once (src/octop_memory/application/host_files.py:324) 同步首扫
  ├─ [daemon] start_polling (src/octop_memory/application/host_files.py:401)
  │    └─ threading.Thread(name="octopmemory-host-files-poll", daemon=True) (src/octop_memory/application/host_files.py:429)
  │         └─ _loop: scan_once -> sleep(interval) -> 循环，直到 stop() (src/octop_memory/application/host_files.py:432)
  ├─ [serve] serve(bridge) (src/octop_memory/adapters/bridge/server.py:144) 行帧循环
  └─ [finally] host_files.stop() (src/octop_memory/adapters/bridge/server.py:293)
```

```text
MemoryService.save (src/octop_memory/service.py:196)
  ├─ [write] store 事实 + 组织树叶子引用
  └─ [notify] self._manual_review_scheduler() (src/octop_memory/service.py:123) 立即返回，不入聊天热路径
       └─ [host worker] review_new_memory(max_atoms=20) (src/octop_memory/service.py:131) 同步调模型
            └─ operations/retention.py 共享实现 -> manual_documents/v1 审计 + 替换候选
```

**锁与去重**：`HostFilesIndex` 用 `_thread` 单例守护线程，`stop()` 置停止标志后 join；`SpaceRegistry.call`（`src/octop_memory/server/registry.py:70`）按空间锁串行；SQLite 后端用可重入锁包住完整 SQL/事务（`src/octop_memory/storage/backends/sqlite.py:63` `locked_sqlite_operation`）。`run_entity_dreaming` 用游标批量推进，重复触发只处理下一页原子。

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> clean: 新建 EntityPage 默认 dirty=True
    clean --> dirty: 候选晋升触发 mark_entity_dirty_after_promote
    dirty --> regenerating: regenerate_dirty 取脏页
    regenerating --> clean: 条件写回成功且 mutation_version 匹配
    regenerating --> dirty: stale_snapshot 或模型失败保留旧正文
    dirty --> clean: 用户编辑 apply_entity_page_user_edit
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 脏页状态 | `EntityPage.dirty` + `mutation_version` 双字段，成功写回才清脏 | `src/octop_memory/types.py:336` / `:343` |
| 陈旧结果拒绝 | `regenerate_page` 在条件 UPDATE 失败时返回 `reason="stale_snapshot"`，不回退无条件 upsert | `src/octop_memory/pipeline/page/regenerator.py:150` / `:238` |
| 失败计数 | `record_entity_page_regen_failure` 只更新重试状态，不推进 `mutation_version` | `src/octop_memory/core.py:1192` |
| 抽取游标 | 候选 + 游标单事务提交，进程重启从 `{ns}_meta` 重载，内存 LRU 最多 16 会话 | `src/octop_memory/application/runtime.py:821` |
| 进程重启影响 | 无磁盘持久化的任务队列；守护线程随进程消失，重启后由宿主重新 `start_polling`；游标/审计/脏页状态在库内可恢复 | `src/octop_memory/adapters/bridge/server.py:287-294` |

## 4. 可靠性边界与宿主职责

- 宿主必须提供非阻塞调度器并自行决定何时调用 `review_new_memory`（`src/octop_memory/service.py:131`）；配置模型不等于抽取已运行（`docs/agent/KNOWN_RISKS.md:69-73`）。
- `run_gc()` 当前仅支持 SQLite，PG 返回空统计；`prune_checkpoints` 的 PG 分支要求调用方先暂停该线程的全部执行与 fork（见 [高危雷区](../operations/pitfalls-and-adr.md)）。
- 空闲维护 `run_idle_maintenance`（`src/octop_memory/pipeline/lifecycle/maintenance.py:79`）会检查磁盘空间（`_disk_free_bytes` `:165`）与 WAL 阈值（`maybe_truncate_wal` `:283`），属「尽力而为」，不保证宿主已排程。
- 单测隔离：编写无关测试时须避免守护线程竞争临时库，见 [构建与单测映射](../operations/dev-and-test.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改轮询间隔或 glob 白名单：`src/octop_memory/application/host_files.py:401` 与 `:491`（`_safe_include_globs`）→ 同步 bridge 参数 `src/octop_memory/adapters/bridge/server.py:120-125` → 跑 `pytest tests/test_bridge_host_files.py`。
2. 改脏页状态机：改 `src/octop_memory/pipeline/page/trigger.py:26` 与 `src/octop_memory/pipeline/page/regenerator.py:255` → 同步 `EntityPage`（`src/octop_memory/types.py:283`）与两个后端的 `apply_entity_page_regen`（`src/octop_memory/storage/backends/__init__.py:495`）→ 跑 `pytest tests/test_page_regen.py tests/test_page_trigger.py tests/test_entity_page_schema.py`。
3. 改手动文档审计批次：`src/octop_memory/service.py:131` 的 `max_atoms` 与 `operations/retention.py` 的 100/100000 上限 → 同步 `PROJECT_MAP.md` 治理节与 `pytest tests/test_manual_documents.py`。
4. 改 checkpoint 剪枝：`src/octop_memory/pipeline/lifecycle/checkpoint_gc.py:56` 与 `src/octop_memory/application/checkpoint_maintenance.py:24` → 跑 `pytest tests/test_checkpoint_gc.py tests/test_checkpoint_gc_safety.py tests/test_checkpoint_compaction.py`；PG 分支须跨主机暂停协调，不能只靠单测。
5. 修改阶段枚举或产物格式：同步 CLI 命令（`src/octop_memory/adapters/cli/gc_cmd.py`、`page_cmd.py`）与 `tests/test_cli_migration_gc.py`、`tests/test_cli_page.py`。
