---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop_memory/server/admin.py, src/octop_memory/server/mcp.py, src/octop_memory/server/control.py, src/octop_memory/application/runtime.py, src/octop_memory/application/dashboard_data.py, src/octop_memory/core.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/operations/retention.py, src/octop_memory/pipeline/recall/cache.py, src/octop_memory/adapters/cli/raw_cmd.py, src/octop_memory/adapters/bridge/handlers.py]
symbols: [healthz, stats, recent_journal, get_last_extract_run, record_extract_run, get_codex_terminal_status, memory_raws, memory_candidates, audit_runtime_errors, upgrade_search_index, list_dirty_entity_pages, RecallCache, record_use]
upstream: [contracts/error-codes.md, operations/deployment-and-runtime.md]
downstream: []
---

# 可观测性信号与故障定位决策树（Agent Runbook）

系统内建的可观测性信号分四类：独立服务的 `/healthz` 与 admin 统计、Bridge/CLI 的 `stats`/`recent_journal` 审计读取、meta 中的抽取运行快照、以及 journal 中的业务决策记录。它们都是**只读**入口，不产生新的写盘；常见异常按「症状 → 确定性检查点 → 源码根因」决策树定位。错误码全表见 [错误码字典](../contracts/error-codes.md)，配置项见 [配置全集](../contracts/configuration.md)。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 实例就绪度 | `GET /healthz` | `ok`、`spaces`（已注册空间数） | `src/octop_memory/server/admin.py:67-69` |
| 令牌使用统计 | `GET /api/admin/spaces/{space_id}/clients` | 按 `client_name` 聚合的请求计数 | `src/octop_memory/server/admin.py:184-203`、`src/octop_memory/server/control.py:400-410` |
| Bridge 计数概览 | JSON-RPC `stats` | 各层记录数 | `src/octop_memory/application/runtime.py:201-224` |
| 管理统计 | JSON-RPC `stats_counts` / `stats_growth` / `stats_atom_kinds` | 计数、增长序列、类型分布 | `src/octop_memory/application/dashboard_data.py:841`,`:857`,`:1182-1184` |
| 最近审计 | JSON-RPC `recent_journal` / `list_journal` | `action`、`actor`、三类 target ID、`before`/`after` | `src/octop_memory/application/dashboard_data.py:865`,`src/octop_memory/core.py:1435-1459` |
| 最新抽取快照 | meta `last_extract_run` | `candidates`、`promoted`、`failure_reason` | `src/octop_memory/core.py:1418-1433`、`src/octop_memory/application/runtime.py:584-613` |
| Codex 复核状态 | `get_codex_terminal_status` / `get_last_codex_review` | mode、model、turn 证据 | `src/octop_memory/core.py:1339-1395` |
| 原始事件列表 | MCP `memory_raws` / Bridge `list_raw_events` | `event_id`、`timestamp`、`session_id`、`event_type`、`content` | `src/octop_memory/server/mcp.py:449-476` |
| 候选队列 | MCP `memory_candidates` / Bridge `list_candidates` | `status`、`type`、`importance`、`confidence` | `src/octop_memory/server/mcp.py:546-572` |
| 脏页队列 | `list_dirty_entity_pages` | `dirty`、`regen_attempt_count`、`mutation_version` | `src/octop_memory/core.py:1152-1157` |
| CLI 原始事件 | `octop-memory raw list` / `raw search` | 命中与 `SearchIndexUpgradeRequired` 提示 | `src/octop_memory/adapters/cli/raw_cmd.py:210-220` |
| 运行时错误审计 | `audit_runtime_errors(memory, apply=False)` | 预览符合条件的自动 atom/候选 | `src/octop_memory/operations/retention.py:445` |
| 桥启动日志 | stderr（宿主日志通道） | namespace、backend、host_files 开关、初始扫描统计 | `src/octop_memory/adapters/bridge/server.py:272-286` |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：检索有数据但召回不命中或结果异常

1. 查 `memory_search` 的 `empty_reason`：若为 `no_matches` → 检查是否传了 `corpus="atom"` 而目标事实尚未晋升（[WF-01](../business/wf-capture-extract-promote.md)）；自动召回强制 atom-only，无匹配即空（`src/octop_memory/pipeline/recall/__init__.py:399-565`）。
2. 查 `upgrade_hint`：索引版本过期时显式工具检索会跳过 pending raw 并附提示（`src/octop_memory/application/runtime.py:306`），执行 `octop-memory db upgrade-index`（`src/octop_memory/core.py:382-386`）。
3. 查 `recall.min_token_coverage`：非 `0.0` 时低覆盖命中被丢弃（`src/octop_memory/application/config.py:29`）；standalone MCP 改 server JSON 后必须**重启服务**（`docs/agent/PROJECT_MAP.md:103-118`）。
4. 查缓存键：新增影响结果的参数是否进入 `RecallCache` 键（`src/octop_memory/pipeline/recall/cache.py:44-56`），否则配置变更后仍命中 60s 旧结果。
5. 查名称解析：`resolve_mentions` 歧义时会抑制自动注入（`src/octop_memory/pipeline/recall/names.py:49`）。

### 症状 B：`extract` 返回 `failure_reason` 或候选/页面未更新

1. 读 meta `last_extract_run` 与 `failure_reason` 字段（`src/octop_memory/core.py:1418-1433`），确认是模型失败还是网络/解析失败。
2. 核对 LLM 配置：`endpoint`/`model` 是否齐备（`src/octop_memory/ports/llm/openai_compat.py:112-117`），`OCTOPMEMORY_LLM_API_KEY` 是否注入宿主进程（`:39-46`）。
3. 核对抽取游标：模型批失败不会推进 `extracted_ids/v1/{session}`（`src/octop_memory/application/runtime.py:667-670`,`:821-839`），修复后重跑会重放本批输入。
4. 区分阶段：游标提交只证明候选抽取完成，晋升/页面/Episode 在该事务之外（`docs/agent/PROJECT_MAP.md:263-274`）；待处理候选可经 `memory_promote` 恢复。
5. 查脏页：`list_dirty_entity_pages` 若 `regen_attempt_count >= 5` 已停试（`src/octop_memory/pipeline/page/trigger.py:65-66`），需人工排查后重试。

### 症状 C：独立服务 401/403 或桥方法报未知 method

1. 401 `missing bearer token` / `invalid or revoked token` → 检查令牌是否 `revoke`/未 `record_use`（`src/octop_memory/server/app.py:41-62`,`src/octop_memory/server/control.py:341-347`,`:400-410`）。
2. 403 `token is bound to another space` → 去掉或改对 `X-Octop-Space`；携带 `X-Octop-Agent-Id` 会返回 400（`app.py:50-56`）。
3. 桥 `-32601 unknown method` → 逐一核对 `Bridge._dispatch` (`src/octop_memory/adapters/bridge/handlers.py:51-63`) 与 `build_dispatch` (`src/octop_memory/application/dashboard_data.py:1170-1196`) 两张表，纯文本 Grep 搜不到字符串分发目标。
4. 桥 `-32700` → stdio 帧不是「一行一个 JSON 对象」（`src/octop_memory/adapters/bridge/server.py:167-179`）。

### 症状 D：PG 行为测试全绿但线上疑似不兼容

1. 确认 `TEST_POSTGRES_DSN` 已设且 PG 用例**未 skip**（`tests/conftest.py:11-17`）；skip 不等于通过（`README.md:236`）。
2. 用真实专用 PG 跑 `tests/test_backend_parity.py`，SQLite/PG 同一行为断言（`docs/agent/PROJECT_MAP.md:355-384`）。
3. 查池饱和：业务池 8 / 维护池 4、64 排队、30s checkout（`src/octop_memory/storage/backends/postgres_pool.py:21-25`），饱和会显式报错。

## 3. 审计与降级信号表

| 标识 / 审计项 | 产出位置（`路径:行号`） | 触发条件 | 排障动作 |
|---|---|---|---|
| `entity_review` journal | `src/octop_memory/pipeline/lifecycle/dreaming.py:83` | `entity dream` 后台巡检发现归属/别名建议 | `octop-memory journal list --action entity_review` |
| `page_regen` / `page_regen_failed` journal | `src/octop_memory/types.py:482-483` | 页面成功/失败再生成 | 结合 `regen_attempt_count` 与 `stale_snapshot` 判断 |
| `user_edit` / `page_user_edit` journal | `src/octop_memory/types.py:480`,`:484` | 人工修正事实或页面 | 核对 `before`/`after` diff |
| `migration_in` journal | `src/octop_memory/types.py:491` | portable `adopt` 导入 | 用 `_check_already_adopted` 确认幂等 |
| `failure_reason` / `no_matches` / `stale_snapshot` | [错误码字典](../contracts/error-codes.md) 第 4 节 | 降级路径 | 按本页症状 A/B 决策树 |
| `uncertain` 复核状态 | `src/octop_memory/domain/retention.py:17-18`、`src/octop_memory/operations/retention.py:91` | 人工文档语义比对不确定 | 显式重新 `reconcile_manual_documents`，不强制退休事实 |

## 4. 确定性故障定位检查清单

1. 先跑 `octopmemory-bridge --probe`（`src/octop_memory/adapters/bridge/server.py:187-230`）确认本机 SQLite 具备 FTS5，退出码 1 表示环境不具备，后续所有 FTS 结论都不可信。
2. 用只读 `memory_search` 在改动前后以相同 space/query/corpus/结果上限做 A/B 对比，避免把缓存 TTL 60s（`src/octop_memory/pipeline/recall/cache.py:39`）当成行为变化。
3. 涉及召回/写入路径的变更按 `docs/agent/PROJECT_MAP.md:180-218` 标注影响面，并复跑 [构建与单测映射](dev-and-test.md) 第 2 节对应套件。
4. 原始诊断按 ID 可查（`memory_raws` / `get_raw`），不要把降级模板当真实事实注入；合成运行时失败由结构化 provenance 排除（`docs/agent/PROJECT_MAP.md:298-310`）。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增诊断信号：在 `src/octop_memory/application/dashboard_data.py:1170-1196` 的 `build_dispatch` 或本页第 1 节登记读入口，并跑 `pytest tests/test_bridge_dashboard.py tests/test_server.py`。
2. 修改 `failure_reason` / `empty_reason` 字面量：同步 [错误码字典](../contracts/error-codes.md) 第 4 节、[业务能力总表](../business/index.md) 第 2 节与本页第 2 节决策树。
3. 调整 journal action：改 `src/octop_memory/types.py:471-492` 后复核 `journal list --action` 过滤（`src/octop_memory/adapters/cli/journal_cmd.py:43-59`）与 GC 保留策略（`src/octop_memory/pipeline/lifecycle/gc.py:52`）。
4. 变更 `last_extract_run` meta 结构：联动 `src/octop_memory/application/runtime.py:584-613` 的 `_record_extract_run`、`src/octop_memory/core.py:1418-1433` 的读写与 `docs/agent/PROJECT_MAP.md:274`，避免心跳字段被误当成已晋升证据。
