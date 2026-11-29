---
kind: component
scope: async-job-worker
status: draft
origin: generated
source_paths: [src/octop_memory/pipeline/lifecycle/gc.py, src/octop_memory/pipeline/lifecycle/vacuum.py, src/octop_memory/pipeline/lifecycle/maintenance.py, src/octop_memory/pipeline/lifecycle/consolidate.py, src/octop_memory/pipeline/lifecycle/dreaming.py, src/octop_memory/pipeline/lifecycle/checkpoint_gc.py, src/octop_memory/pipeline/promotion/fallback.py, src/octop_memory/pipeline/episode/digest.py, src/octop_memory/pipeline/page/trigger.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/cli/gc_cmd.py]
symbols: [run_gc, nudge_vacuum, compact_vacuum, check_storage, run_idle_maintenance, maybe_truncate_wal, run_consolidation, run_entity_dreaming, prune_checkpoints, run_fallback_pass, generate_digest, should_regenerate]
upstream: [architecture/index.md, contracts/configuration.md]
downstream: [architecture/core-engine.md, operations/runbook-and-observability.md]
---

# 定时与异步 Worker 组件：生命周期、维护与后台巡检

本仓**没有长驻守护进程**：GC、VACUUM、合并、dreaming、digest、检查点裁剪等后台任务由 Click CLI 定时命令或宿主后台 tick 同步触发，纯函数式管线不持有全局调度器；唯一常驻后台线程是 stdio 桥的 `HostFilesIndex` 轮询（`src/octop_memory/adapters/bridge/server.py:278`）。承载的任务类型是「存量数据治理与物理存储维护」，可靠性边界由 dry-run、幂等与后端事务保证；任务全量命令见 [CLI 命令契约](../contracts/api/cli-commands.md)，阈值来源见 [配置项全集](../contracts/configuration.md)。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源 | 间隔 / 阈值（配置键） | 执行主函数（`路径:行号`） | 最终状态/产物落点 |
|---|---|---|---|---|
| `gc-run` | `octop-memory gc run` (`src/octop_memory/adapters/cli/gc_cmd.py:26`) | 30/90/180/14 天保留期 (`src/octop_memory/pipeline/lifecycle/gc.py:49-52`)，单趟上限 500 行 (`gc.py:66`) | `run_gc` (`src/octop_memory/pipeline/lifecycle/gc.py:98`) | 删除 rejected 候选 / deprecated atom / 孤儿 raw / 管道日志 |
| `db-vacuum` | `octop-memory db vacuum` / `compact` | 增量 300 页 (`src/octop_memory/pipeline/lifecycle/vacuum.py:71`) | `nudge_vacuum` (`vacuum.py:200`)、`compact_vacuum` (`vacuum.py:245`)、`check_storage` (`vacuum.py:280`) | SQLite 页回收 / PG `VACUUM` 目标表 (`vacuum.py:602-639`) |
| `idle-maintenance` | 宿主空闲 tick | 软阈值 200 MiB、磁盘余量 64 MiB、WAL 2 MiB (`src/octop_memory/pipeline/lifecycle/maintenance.py:47-57`) | `run_idle_maintenance` (`maintenance.py:79`)、`maybe_bootstrap_incremental` (`:169`)、`maybe_truncate_wal` (`:283`) | 增量检查点引导与 WAL 截断 |
| `consolidate-run` | `octop-memory consolidate run` | 最少 2 atom、Jaccard 预筛 0.6、最多 200 实体 / 50 次 LLM (`src/octop_memory/pipeline/lifecycle/consolidate.py:65-82`) | `run_consolidation` (`consolidate.py:129`) | 重复实体簇合并，journal 记 `consolidate` |
| `entity-dream` | `octop-memory entity dream --limit 20` / 后台巡检 | 默认 20 (`src/octop_memory/pipeline/lifecycle/dreaming.py:36`) | `run_entity_dreaming` (`dreaming.py:36`) | journal `entity_review` 建议条目 |
| `checkpoint-prune` | `octop-memory thread prune` / `db checkpoints` | 保留最近 1 个 (`src/octop_memory/pipeline/lifecycle/checkpoint_gc.py:33`) | `prune_checkpoints` (`checkpoint_gc.py:56`) | 删除检查点及其祖先依赖，保留可恢复边界 |
| `candidate-fallback` | `octop-memory candidate fallback` (`src/octop_memory/adapters/cli/candidate_cmd.py:683`) | 7 天陈旧 `needs_review`、重复拒绝 2 次 (`src/octop_memory/pipeline/promotion/fallback.py:43-44`) | `run_fallback_pass` (`fallback.py:59`) | 自动晋升/重升级，confidence 降为 `low` |
| `digest-generate` | `octop-memory digest generate` / `MemoryService.generate_digest` | daily/weekly/monthly 三种周期 | `generate_digest` (`src/octop_memory/pipeline/episode/digest.py:358`)、`MemoryService.generate_digest` (`src/octop_memory/service.py:297-343`) | SQLite `digests` 行 + 可选 Markdown 文件 |
| `page-regen` | `octop-memory page regen --dirty` | 失败 5 次停试、3 次起 backoff (`src/octop_memory/pipeline/page/trigger.py:48-49`) | `should_regenerate` (`trigger.py:45`) | `EntityPage.dirty=False`、`summary_version+1` |

## 2. 执行流与并发控制调用树

```text
[CLI 触发] gc run (src/octop_memory/adapters/cli/gc_cmd.py:26-45)
  └─ run_gc (src/octop_memory/pipeline/lifecycle/gc.py:98)
       ├─ [dry_run] 只计数不写 (gc_cmd.py:44)
       ├─ [batch] DEFAULT_MAX_ROWS_PER_PASS=500 (gc.py:66) 分批删除，避免长事务
       ├─ [lock] 每个 SQLite 后端一个连接 + 可重入锁覆盖完整 SQL/事务 (docs/agent/PROJECT_MAP.md:376-378)
       └─ [journal] 写 gc_rejected_candidate / gc_deprecated_atom / gc_orphan_raw_event (src/octop_memory/types.py:485-487)

[宿主 tick] run_idle_maintenance (src/octop_memory/pipeline/lifecycle/maintenance.py:79)
  ├─ [guard: 磁盘] _disk_free_bytes (maintenance.py:165) 低于 64 MiB 余量跳过
  ├─ [guard: WAL] DEFAULT_WAL_TRUNCATE_BYTES=2 MiB (maintenance.py:57) 触发 maybe_truncate_wal (maintenance.py:283)
  └─ [guard: PG] 定时维护无跨主机暂停能力，跳过 PG 裁剪 (docs/agent/PROJECT_MAP.md:372)

[stdio 桥唯一常驻线程] HostFilesIndex.start_polling (src/octop_memory/adapters/bridge/server.py:278)
  ├─ scan_once(root) 首次同步扫描，握手即可见内容 (server.py:271-277)
  ├─ 周期 30s（--host-files-poll-interval，server.py:121-125）
  └─ finally: host_files.stop() (src/octop_memory/adapters/bridge/server.py:291-293)
```

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> promoted: 五检查通过
    pending --> needs_review: 证据不足
    pending --> conflict: 命中冲突
    pending --> rejected: 人工拒绝
    pending --> extractor_failed: 模型批次失败
    needs_review --> promoted: 7-day fallback
    conflict --> promoted: 人工裁定
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 候选状态枚举 | `CandidateStatus` 六值，`needs_review`/`conflict` 入人工队列，`extractor_failed` 为降级态 | `src/octop_memory/types.py:107-114` |
| 页面再生成状态 | `dirty` + `regen_attempt_count` + `mutation_version`，失败保留旧摘要不置空 | `src/octop_memory/types.py:301-324` |
| 增量日志轮询协议 | 桥侧无任务轮询，宿主通过 `stats`/`recent_journal` 读审计 (`src/octop_memory/application/dashboard_data.py:1170-1196`) | `src/octop_memory/adapters/bridge/handlers.py:51-63` |
| 进程重启影响边界 | `Memory` 内存态重启即清空；抽取进度持久化在 meta `extracted_ids/v1/{session}`，重启后从 meta 重载 (`src/octop_memory/application/runtime.py:804-820`) | `src/octop_memory/application/runtime.py:59` (`_MAX_TRACKED_SESSIONS=16`) |

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 同一 raw 事件重复投递 | `_event_key` / `_raw_key` 去重 (`src/octop_memory/server/mcp.py:31-57`，`mcp.py:361-393`) | 返回 `skipped_duplicates`，重试幂等 |
| 抽取中途模型失败 | `failure_reason` 非空 (`src/octop_memory/application/runtime.py:667-670`) | 不提交候选、不推进游标，下次重跑本批输入 |
| 页面再生成结果陈旧 | 条件 UPDATE 比对 `mutation_version` (`src/octop_memory/core.py:1159-1207`) | 返回 `stale_snapshot`，不改新内容/脏标记/失败计数 |
| 检查点裁剪破坏可恢复性 | `_safe_to_drop_subgraphs` / `_has_pending_work` (`src/octop_memory/pipeline/lifecycle/checkpoint_gc.py:262-317`) | 保留祖先与 pending writes，PG 定时维护直接跳过 |
| 向量库不可用 | `VECTOR_ERRORS` 捕获 (`src/octop_memory/storage/driver_errors.py:53-64`) | Chroma/Qdrant `search` 返回空列表，不抛到主链路 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 修改 GC 保留期或批次上限：改 `src/octop_memory/pipeline/lifecycle/gc.py:49-66` 常量 → 同步 [配置项全集](../contracts/configuration.md) 与 `octop-memory gc run --help` 默认值 → 跑 `pytest tests/test_cli_migration_gc.py`。
2. 修改 `CandidateStatus` 枚举：联动 `src/octop_memory/pipeline/promotion/fallback.py:94-160` 的 7 天自动晋升分支、`src/octop_memory/types.py:107-114`、[L1/L2 领域模型](../business/domain-models/atom-and-candidate.md) 与 CLI `candidate list --status` 展示。
3. 新增后台任务：必须在 [组件技术架构总表](index.md) Tier 1/2 表登记、在 [业务能力总表](../business/index.md) 标注触发入口，并在 `src/octop_memory/adapters/cli/__init__.py:114-142` 注册命令，避免「有函数无挂载」。
4. 调整 stdio 桥轮询线程：确认 `src/octop_memory/adapters/bridge/server.py:291-293` 的 `stop()` 在 `KeyboardInterrupt` 与正常 EOF 两条路径都执行，并复核 [部署与运行时](../operations/deployment-and-runtime.md) 的进程边界表。
