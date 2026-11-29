---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [src/octop_memory/pipeline/page/trigger.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/core.py, src/octop_memory/types.py]
symbols: [mark_entity_dirty_after_promote, should_regenerate, DEFAULT_MAX_ATOMS_PER_REGEN, apply_entity_page_regen, record_entity_page_regen_failure, apply_entity_page_user_edit, list_dirty_entity_pages, mark_entity_page_dirty, should_regenerate, page_group]
upstream: [business/index.md, architecture/async-job-worker.md]
downstream: [business/domain-models/entity-page-and-tree.md, contracts/error-codes.md]
---

# WF-03 · 实体页脏标记与版本化再生成

触发条件是事实晋升后打脏标记，或 CLI/宿主定时执行 `page regen --dirty`；业务目标是在不阻塞写入的前提下，把某实体的最新 `AtomCard` 集合重新汇总成 `EntityPage.summary_markdown`，并保留用户手写的 `## My Notes`。异步执行、写回用条件 UPDATE 比对 `mutation_version`，失败保留旧摘要。实体与页字段见 [L3 与树模型](domain-models/entity-page-and-tree.md)，失败标识见 [错误码字典](../contracts/error-codes.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: 晋升成功 / page regen --dirty / 抽取后 regen_pages=True
  ├─ [Step 1: 脏标记] mark_entity_dirty_after_promote (src/octop_memory/pipeline/page/trigger.py:26-42)
  │    └─ Memory.mark_entity_page_dirty(entity_id, when=datetime.now(UTC)) (src/octop_memory/core.py:1155)
  │         └─ 缺页时插入 stub 行，dirty=True 且 mutation_version+1
  ├─ [Step 2: 队列读取] Memory.list_dirty_entity_pages(limit=50) (src/octop_memory/core.py:1152)
  ├─ [Step 3: 准入] should_regenerate (src/octop_memory/pipeline/page/trigger.py:45-70)
  │    ├─ not dirty -> (False, "clean")
  │    ├─ regen_attempt_count >= 5 -> (False, "too_many_failures")
  │    └─ regen_attempt_count >= 3 -> (True, "backoff") 软提示
  ├─ [Step 4: 快照与原子读取] core.py:1149 get_entity_page + list_atoms，读 revision/atoms，模型调用不持事务
  ├─ [Step 5: 生成] regenerator.py 生成正文，headline.py 预算 ≤30 字符热摘要
  │    └─ user_notes.py 保留 "## My Notes" 段落（D34-A）
  ├─ [Step 6: 条件写回] apply_entity_page_regen (src/octop_memory/core.py:1159-1190)
  │    └─ 条件 UPDATE 比对快照 mutation_version
  │         ├─ 版本一致且成功 -> dirty=False, summary_version+1, regen_attempt_count=0
  │         └─ 版本陈旧 -> "stale_snapshot"，不改新内容/脏标记/失败计数
  ├─ [Step 7: 失败写回] record_entity_page_regen_failure (core.py:1192-1207)
  │    └─ 当前版本失败只更新 retry 状态，不推进 mutation_version
  └─ [Step 8: 人工编辑旁路] page edit (src/octop_memory/adapters/cli/page_cmd.py:198-241)
       └─ apply_entity_page_user_edit (core.py:1208-1224) + append_journal(page_user_edit)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 脏标记触发 | `mark_entity_dirty_after_promote` (`src/octop_memory/pipeline/page/trigger.py:26-42`) | 每次成功 atom 写入后立即调用，零 LLM、零重 IO | 重复调用保持 dirty 并推进 mutation revision | 使并发中的旧生成结果失效 |
| 单页原子上限 | `DEFAULT_MAX_ATOMS_PER_REGEN=50` (`src/octop_memory/pipeline/page/regenerator.py:56`) | 实体关联 atom 超过 50 | 截断参与生成的 atom 集 | 摘要可能未覆盖全部事实 |
| 批量上限 | `page regen --dirty --limit` 默认 20 (`src/octop_memory/adapters/cli/page_cmd.py:132`)；`list_dirty_entity_pages` 默认 50 (`src/octop_memory/core.py:1152`) | 一次命令处理页数 | 超出留待下一 tick | 无写盘 |
| 抽取联动上限 | `DEFAULT_EXTRACTION_CFG.page_regen_limit=5` (`src/octop_memory/application/config.py:63`) | 一次 extract 后可再生成的脏页数 | 其余留异步 | 无写盘 |
| 准入判定 | `should_regenerate` (`trigger.py:63-70`) | `not dirty` / `>=5` / `>=3` 三分支 | `clean` / `too_many_failures` / `backoff` | `backoff` 仍允许调用方继续 |
| 条件写回 | `apply_entity_page_regen` (`src/octop_memory/core.py:1159-1190`) | 后端条件 UPDATE 比对 `mutation_version` | 陈旧返回 `stale_snapshot` 或原失败原因，记失败 journal | 不改新内容、不推进版本 |
| 失败计数 | `record_entity_page_regen_failure` (`core.py:1192-1207`) | 当前 revision 失败 | `regen_attempt_count+1`，保持 `dirty=True` | 不推进 `mutation_version` |
| My Notes 保留 | `pipeline/page/user_notes.py` | 正文含 `## My Notes` 段 | 再生成时逐字保留该段 | 用户编辑不被覆盖 |
| headline 约束 | `pipeline/page/headline.py` | 预计算 ≤30 字符热摘要 | 单独列存储，召回路径禁止解析 Markdown | 避免读时解析开销 |

## 3. 实体页状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> clean
    clean --> dirty: 晋升事实写入
    dirty --> generating: should_regenerate 通过
    generating --> clean: 条件 UPDATE 成功
    generating --> dirty: stale_snapshot 或当前版本失败
    dirty --> failed: too_many_failures
```

- **不可违反的业务不变量**：`summary_version` 在正文生成/编辑时递增，`mutation_version` 由存储层在正文 upsert、脏失效、手动编辑、成功生成时递增（`src/octop_memory/types.py:315-324`）；失败的守卫**不得**回退为无条件 upsert（`src/octop_memory/core.py:1159-1190`）。页行按 `entity_id` upsert、非 append-only，历史靠 journal 重建（`src/octop_memory/types.py:326-328`）。
- 新页默认 `dirty=True`，保证新实体至少被再生成一次（`src/octop_memory/types.py:301-305`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 生成期间事实变更 | 条件 UPDATE 比对 `mutation_version` (`src/octop_memory/core.py:1159-1190`) | 返回 `stale_snapshot`，丢弃本次生成结果，页保持 dirty 待下轮 |
| 模型调用失败或超时 | `record_entity_page_regen_failure` (`core.py:1192-1207`) | 保留旧 `summary_markdown` 不清空，仅增 `regen_attempt_count`，不推进版本 |
| 反复失败 | `should_regenerate` 的 `too_many_failures` (`src/octop_memory/pipeline/page/trigger.py:65-66`) | 停止自动尝试并留 `dirty=True`，需人工排查 |
| 用户编辑与生成并发 | `apply_entity_page_user_edit` (`core.py:1208-1224`) 同样推进 `mutation_version` | 生成写回因版本陈旧被拒，用户编辑不被覆盖 |
| schema 缺 revision 列 | SQLite `BEGIN IMMEDIATE` / PG advisory lock 下增量 `ALTER TABLE` (`docs/agent/PROJECT_MAP.md:324-326`) | 默认零值补齐，避免无谓 DDL 排它锁 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 脏标记与准入：`src/octop_memory/pipeline/page/trigger.py:26-70`、`src/octop_memory/pipeline/promotion/__init__.py:115`。
  2. 版本化写回：`src/octop_memory/core.py:1152-1224` 与两个后端的条件 UPDATE 参数（`src/octop_memory/storage/backends/sqlite.py`、`postgres.py`）。
  3. 用户笔记与 headline：`src/octop_memory/pipeline/page/user_notes.py`、`headline.py`。
  4. 必跑回归：`pytest tests/test_entity_page_schema.py tests/test_cli_page.py tests/test_extract_session.py`。
- 调整阈值：同步 [异步与生命周期组件](../architecture/async-job-worker.md) 第 1 节 Job Registry 与 [配置全集](../contracts/configuration.md) 的 `extraction.page_regen_limit`。
- 修改 `EntityPage` 字段：联动 [L3 与树模型](domain-models/entity-page-and-tree.md)、`src/octop_memory/pipeline/page/regenerator.py` 的序列化与 `tests/test_backend_parity.py`。
