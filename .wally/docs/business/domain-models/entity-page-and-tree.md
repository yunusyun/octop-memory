---
kind: domain-model
scope: entity-page-and-tree
status: draft
origin: generated
source_paths: [src/octop_memory/types.py, src/octop_memory/core.py, src/octop_memory/pipeline/page/trigger.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/pipeline/recall/thread_state.py, src/octop_memory/storage/backends/sqlite.py, src/octop_memory/operations/migration/import_.py]
symbols: [MemoryNode, Entity, Alias, EntityPage, ActiveEntity, ThreadState, ThreadSummary, get_or_create_entity_branch, mark_entity_page_dirty, should_regenerate, apply_entity_page_regen, upsert_active_entity, push_recall_hits]
upstream: [business/domain-models/index.md]
downstream: [business/wf-page-regeneration.md]
---

# L3 实体、实体页与组织树模型

`Entity`（L3 窄锚点）只存名称归一与计数，长摘要放在独立的 `EntityPage`；`MemoryNode` 组成 `root → branch → leaf` 组织树，叶子通过 `atom_id` 投影 `AtomCard` 而**不复制第二份事实**；`Alias` 表负责归一化名称匹配，`ActiveEntity`/`ThreadState` 承载共指消解与执行流状态。写入方是晋升 Worker、页面再生成与召回路由；读取方是工具检索与 headline 召回。字段总览见 [模型总览](index.md)，再生成流程见 [WF-03](../wf-page-regeneration.md)。

## 1. 实体与存储关系图

```mermaid
classDiagram
    class Entity {
        +str id
        +str canonical_name
        +list~str~ aliases
        +int atom_count
    }
    class EntityPage {
        +str entity_id
        +str summary_markdown
        +str headline
        +bool dirty
        +int summary_version
        +int mutation_version
    }
    class MemoryNode {
        +str id
        +str parent_id
        +str level
        +str atom_id
    }
    class Alias {
        +str alias
        +str entity_id
        +str created_by
    }
    class ActiveEntity {
        +str thread_id
        +str entity_id
        +str last_seen_at
    }
    Entity "1" --> "1" EntityPage : summary
    Entity "1" --> "*" MemoryNode : branch
    Entity "1" --> "*" Alias : normalized lookup
    ActiveEntity --> Entity : references
```

> `Entity` 行刻意保持窄/热，`summary_markdown` 与 `summary_version` 放在独立 `entity_page` 表（`src/octop_memory/types.py:236-247`）；页行按 `entity_id` upsert，非 append-only（`src/octop_memory/types.py:326-328`）；`Alias.alias` 列 lowercase + 空白折叠后匹配，与 `Entity.aliases` 原始大小写展示形式不是副本（`src/octop_memory/types.py:245-247`,`:260-267`）。

## 2. 精确字段字典（Exact Schema Dictionary）

### 2.1 `MemoryNode`（`src/octop_memory/types.py:15-36`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `id` / `parent_id` | `str` / `str|None` | 必填 | 组织树父子关系 | `src/octop_memory/types.py:27-28` |
| `level` | `root|branch|leaf` | 必填 | 三级；`root`/`branch` 在 `content` 持有目录标签 | `src/octop_memory/types.py:29-30` |
| `content` / `topic` / `conversation_id` | `str` / `str|None` / `str|None` | 必填 / 可选 | leaf 的 `content` 由后端投影 `AtomCard.assertion` | `src/octop_memory/types.py:19-21`,`:30-32` |
| `created_at` / `updated_at` | `datetime` | 必填 | 时间戳 | `src/octop_memory/types.py:33-34` |
| `metadata` | `dict` | `{}` | 自由组织元数据，**不进 FTS** | `src/octop_memory/types.py:23-24`,`:35` |
| `atom_id` | `str|None` | `None` | leaf 引用权威事实，不复制断言 | `src/octop_memory/types.py:36` |

### 2.2 `Entity` / `Alias`（`src/octop_memory/types.py:237-274`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `Entity.id` / `entity_type` / `canonical_name` | `str` / `EntityType` / `str` | 必填 | 实体类型枚举见 [模型总览](index.md) 第 4 节 | `src/octop_memory/types.py:250-252` |
| `Entity.aliases` / `atom_count` | `list[str]` / `int` | 必填 | 展示用原始大小写别名 + 关联 atom 计数 | `src/octop_memory/types.py:253-254` |
| `Entity.created_at` / `last_promoted_at` | `datetime` / `datetime|None` | 必填 / `None` | 最近晋升时间 | `src/octop_memory/types.py:255-256` |
| `Alias.alias` / `entity_id` / `entity_type` | `str` | 必填 | 归一列 + 所属实体 | `src/octop_memory/types.py:270-272` |
| `Alias.created_by` / `created_at` | `DecidedBy` / `datetime` | 必填 | `rule|auto|user` 标记别名来源 | `src/octop_memory/types.py:265-267`,`:273-274` |

### 2.3 `EntityPage`（`src/octop_memory/types.py:283-343`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `id` / `entity_id` | `str` | 必填 | 页 ID + 一对一实体 | `src/octop_memory/types.py:331-332` |
| `summary_markdown` | `str` | 必填 | LLM 生成正文，可含用户手写的 `## My Notes`，再生成必须逐字保留 | `src/octop_memory/types.py:293-295`,`:333` |
| `headline` | `str` | 必填 | 预计算 ≤30 字符热摘要，召回路径禁止解析 Markdown | `src/octop_memory/types.py:296-298`,`:334` |
| `topics` | `list[str]` | 必填 | 供查询路由的短关键词，可为空 | `src/octop_memory/types.py:299-300`,`:335` |
| `dirty` | `bool` | 新行默认 `True` | 候选晋升后置 `True`，成功再生成后清 `False` | `src/octop_memory/types.py:301-305`,`:336` |
| `regen_attempt_count` | `int` | 必填 | 当前 mutation revision 的失败计数；陈旧尝试不增；成功归零 | `src/octop_memory/types.py:306-310`,`:337` |
| `summary_version` | `int` | 必填 | 正文生成/编辑时单调递增 | `src/octop_memory/types.py:315-318`,`:338` |
| `mutation_version` | `int` | `0` | 存储层在正文 upsert、脏失效、手动编辑、成功生成时递增，写回比对用 | `src/octop_memory/types.py:319-324`,`:343` |
| `created_at` / `updated_at` / `last_regen_at` / `last_user_edit_at` | `datetime` / `datetime` / `datetime|None` / `datetime|None` | 必填 / 必填 / `None` / `None` | 审计时间戳 | `src/octop_memory/types.py:339-342` |

### 2.4 `ActiveEntity` / `ThreadState` / `ThreadSummary`（`src/octop_memory/types.py:524-565`）

| 字段 | 类型 | 约束 | 源码锚点 |
|---|---|---|---|
| `ActiveEntity.thread_id` / `entity_id` / `last_seen_at` | `str` / `str` / `datetime` | 复合键 `(thread_id, entity_id)`，重复见到只刷新时间不追加 | `src/octop_memory/types.py:543-549` |
| `ActiveEntity.source` | `recall_hit|query_mention|manual` | 默认 `recall_hit`，供调试共指来源 | `src/octop_memory/types.py:550-554` |
| `ThreadState.thread_id` / `checkpoint_id` / `channel_values` / `metadata` / `created_at` | `str` / `str` / `dict` / `dict` / `datetime|None` | LangGraph 执行流状态，`checkpoint_ns` 与记忆 namespace 不同 | `src/octop_memory/types.py:558-565` |
| `ThreadSummary.thread_id` / `checkpoint_id` / `created_at` / `updated_at` | `str` / `str` / `datetime|None` / `datetime|None` | 线程摘要视图 | `src/octop_memory/types.py:524-530` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `{ns}_memory_nodes` | 表前缀 | `Memory.store` (`src/octop_memory/core.py:133`)、`get_or_create_entity_branch` (`core.py:1992`) | `Memory.get_tree` (`core.py:1561`)、`Memory.recall` (`core.py:295`) | `parent_id`/`level` 索引 (`src/octop_memory/storage/backends/sqlite.py:202-216`) |
| `{ns}_entities` / `{ns}_aliases` | 表前缀 | `add_entity` (`core.py:1059`)、`add_alias` (`core.py:1261`) | `find_entity_by_name` (`core.py:1065`)、`match_entity_names` (`core.py:1264`) | 别名归一列索引 (`sqlite.py:300-327`) |
| `{ns}_entity_pages` | 表前缀 | `apply_entity_page_regen` (`core.py:1159`)、`apply_entity_page_user_edit` (`core.py:1208`)、`mark_entity_page_dirty` (`core.py:1155`) | `get_entity_page` (`core.py:1149`)、`list_dirty_entity_pages` (`core.py:1152`) | **`mutation_version` 条件 UPDATE**，失败不回退无条件 upsert |
| `{ns}_thread_active_entities` | 表前缀 | `upsert_active_entity` (`core.py:1225`)、`push_recall_hits` (`src/octop_memory/pipeline/recall/thread_state.py:42`) | `top_active_entity` (`thread_state.py:91`) | `(thread_id, entity_id)` 复合键；`DEFAULT_KEEP=5` (`thread_state.py:36`) |
| JSONL / `.hmpkg` | 磁盘文件 | `export_namespace` (`src/octop_memory/operations/migration/export.py:249`) | `_build_entity_page` / `_build_active_entity` (`src/octop_memory/operations/migration/import_.py:206`,`:223`) | 逐行重建 |

## 4. 业务约束与易混字段辨析

| 约束 / 辨析 | 精确规则 | 源码锚点 |
|---|---|---|
| 事实唯一性 | leaf 只是 `atom_id` 投影，改叶子不会改 `AtomCard.assertion` | `src/octop_memory/types.py:19-21`,`:36` |
| `summary_version` vs `mutation_version` | 前者正文生成/编辑递增；后者由存储层在正文 upsert、脏失效、事实变更时递增，写回**必须**比对后者 | `src/octop_memory/types.py:315-324` |
| `dirty` 与新实体 | 新页默认 `dirty=True`，保证至少再生成一次；失败保留 `dirty=True` 与旧摘要 | `src/octop_memory/types.py:301-310` |
| 用户笔记 | 再生成时 `pipeline/page/user_notes.py` 逐字保留 `## My Notes` 段 | `src/octop_memory/types.py:293-295` |
| 别名归一 | `Entity.aliases` 是展示形式，`Alias.alias` 是匹配用的归一列，二者不是副本 | `src/octop_memory/types.py:245-247`,`:260-267` |
| 准入上限 | `should_regenerate` 的 `max_attempt_count=5`、`backoff_after_failures=3` | `src/octop_memory/pipeline/page/trigger.py:45-70` |

## 5. 字段增删改共变耦合与修改清单（Schema Change Playbook）

新增或重命名字段必须同步更新：`src/octop_memory/types.py:15-36`,`:237-343`,`:524-565` 的 dataclass → `src/octop_memory/storage/backends/sqlite.py:202-216`,`:300-359` 的建表与 `postgres.py` 对应列 → `src/octop_memory/pipeline/page/regenerator.py` 的序列化与 `src/octop_memory/pipeline/recall/thread_state.py` 的栈写入 → `src/octop_memory/operations/migration/import_.py:182-231` 的重建函数 → `src/octop_memory/application/dashboard_data.py` 的管理协议出参 → `tests/test_entity_page_schema.py tests/test_backend_parity.py`。改动 `mutation_version` 语义时还会影响 [WF-03](../wf-page-regeneration.md) 的条件写回与 [高危雷区与 ADR](../../operations/pitfalls-and-adr.md) 的失败守卫条目。
