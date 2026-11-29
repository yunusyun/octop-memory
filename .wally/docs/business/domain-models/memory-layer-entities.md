---
kind: domain-model
scope: atomcard-and-entitypage
status: draft
origin: generated
source_paths: [src/octop_memory/types.py, src/octop_memory/core.py, src/octop_memory/pipeline/promotion/checks.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/pipeline/page/user_notes.py, src/octop_memory/domain/alias.py, src/octop_memory/storage/backends/__init__.py]
symbols: [AtomCard, EntityPage, EpisodeEmotion, create_atom, supersede_atom, deprecate_atom, build_atom_from_candidate, _assertion_signature, merge_user_notes, USER_NOTES_HEADING, normalize_alias, apply_entity_page_regen]
upstream: [business/domain-models/index.md, business/wf-capture-extract-promote.md]
downstream: [architecture/data-and-adapter.md, operations/pitfalls-and-adr.md]
---

# 记忆层关键实体：`AtomCard` 与 `EntityPage`

本页聚焦两个最易改错的实体：`AtomCard`（L2 规范化事实，追加+停用语义）与 `EntityPage`（L3 条件写回的长文）。二者共同决定「事实是否可召回」与「页面是否被陈旧结果覆写」。全库模型总览见 [核心领域与数据模型总览](index.md)，SQL 表定义见 [数据与适配层](../../architecture/data-and-adapter.md)。

## 1. 实体与版本关系图

```mermaid
graph TB
    C["Candidate: src/octop_memory/types.py:152"] -->|promote| A1["AtomCard v1: src/octop_memory/types.py:200"]
    A1 -->|supersede| A2["AtomCard v2: src/octop_memory/core.py:715"]
    A2 -->|entity_id| E["Entity: src/octop_memory/types.py:237"]
    E -->|entity_id| P["EntityPage: src/octop_memory/types.py:283"]
    A1 -->|mark dirty| P
    P -->|mutation_version guard| W["apply_entity_page_regen: src/octop_memory/storage/backends/__init__.py:495"]
```

## 2. 精确字段字典（Exact Schema Dictionary）

### 2.1 `AtomCard`（`src/octop_memory/types.py:200-224`）

| 字段 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `id` | `str` | 必填（生成） | 唯一标识 | `src/octop_memory/types.py:217` |
| `entity_id` | `str` | 必填 | 指向 L3 Entity | `:218` |
| `candidate_id` | `str` | 必填 | 来源候选，供追溯 | `:219` |
| `raw_event_ids` | `list[str]` | 必填 | L0 证据引用，召回可回溯原话 | `:220` |
| `assertion` | `str` | 必填 | 规范化断言正文 | `:221` |
| `verbatim_quote` | `str` | 必填 | 原文引语 | `:222` |
| `quote_event_id` | `str` | 必填 | 引语来源事件 | `:223` |
| `search_terms` | `list[str]` | 必填 | 抽取器 v2.5 的 `search_phrases` 复制进索引（`docs/agent/PROJECT_MAP.md:332`） | `:224` |
| `occurred_at` | `datetime` | 必填 | aware UTC（ADR-035） | `:225` |
| `confidence` | `ConfidenceLevel` | 必填 | `high` / `uncertain` 等；治理只用高置信互斥 | `:226` / `src/octop_memory/operations/retention.py:184` |
| `importance` | `ImportanceLevel` | 必填 | 参与 `score_candidate` 的重要性因子 | `:227` / `src/octop_memory/pipeline/recall/rerank.py:118` |
| `created_at` | `datetime` | 必填 | 创建时间 | `:228` |
| `superseded_by` | `str \| None` | `None` | 更正时指向后继 atom，不原地覆写 | `:229` |
| `deprecated_at` | `datetime \| None` | `None` | 默认查询排除非空值 | `:230` |

### 2.2 `EntityPage`（`src/octop_memory/types.py:283-343`）

| 字段 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `id` / `entity_id` | `str` | 必填 | 按 `entity_id` upsert，非追加 | `:331-332` |
| `summary_markdown` | `str` | 必填 | 可含用户手编 `## My Notes` 段，必须原样保留 | `:333` / `src/octop_memory/pipeline/page/user_notes.py:33` |
| `headline` | `str` | 必填 | ≤30 字热摘要，单独列存，召回路径禁止解析 markdown | `:334` / `:296-298` |
| `topics` | `list[str]` | 必填 | 保留给查询路由，空列表合法 | `:335` |
| `dirty` | `bool` | 新建默认 `True` | 候选晋升后置脏，成功重生成才清 | `:336` / `:301-305` |
| `regen_attempt_count` | `int` | 必填 | 当前 revision 失败时递增，陈旧尝试不变，成功归零 | `:337` / `:306-310` |
| `summary_version` | `int` | 必填 | 成功重生成与用户编辑时递增 | `:338` / `:315-318` |
| `created_at` / `updated_at` | `datetime` | 必填 | 时间戳 | `:339-340` |
| `last_regen_at` | `datetime \| None` | `None` | 首次成功前为空 | `:341` |
| `last_user_edit_at` | `datetime \| None` | `None` | 用户编辑时间 | `:342` |
| `mutation_version` | `int` | `0` | 存储管理，正文写入/脏标记/编辑/成功重生成时递增；失败记账不推进 | `:343` / `:319-324` |

### 2.3 关联枚举与规则

| 枚举 / 常量 | 字面量集合 | 定义锚点 |
|---|---|---|
| `CandidateType` | `Fact` / `Preference` / `Decision` / `Task` | `src/octop_memory/core.py:138`（`Memory.store` kind 默认 `Fact`） |
| `EpisodeEmotion` | `neutral/happy/sad/angry/anxious/excited/frustrated/grateful/tired/reflective` | `src/octop_memory/types.py:350-361` |
| `Episode.intensity` | `1..5` | `src/octop_memory/types.py:390`（文档字符串约定） |
| `USER_NOTES_HEADING` | 固定 `"## My Notes"`（大小写敏感、行首精确匹配） | `src/octop_memory/pipeline/page/user_notes.py:33` |
| 别名规范化 | `normalize_alias` | `src/octop_memory/domain/alias.py:29` |
| 断言签名 | `_assertion_signature` 用于重复检 | `src/octop_memory/pipeline/promotion/checks.py:399` |

## 3. Writer / Reader 归属矩阵

| 存储载体 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|
| `{ns}_atoms` | `Memory.create_atom`（`src/octop_memory/core.py:786`）、`build_atom_from_candidate`（`src/octop_memory/pipeline/promotion/checks.py:643`）、`Memory.replace_atom`（`core.py:922`） | `Memory.search_atoms`（`core.py:1017`）、`_gather_atoms`（`src/octop_memory/pipeline/recall/multi_source.py:253`） | 更正走 `supersede_atom`（`core.py:715`）/ `deprecate_atom`（`:730`），不原地 UPDATE 断言 |
| `{ns}_entity_pages` | `Memory.apply_entity_page_regen`（`src/octop_memory/core.py:1159`）、`apply_entity_page_user_edit`（`:1208`）、`regenerate_page`（`src/octop_memory/pipeline/page/regenerator.py:96`） | `Memory.get_entity_page`（`core.py:1149`）、`page_to_path`（`src/octop_memory/application/path_projection.py:163`） | 条件 UPDATE 比对 `mutation_version`（`src/octop_memory/storage/backends/__init__.py:495`），失败返回 `stale_snapshot`（`regenerator.py:150`） |
| `{ns}_aliases` | `Memory.add_alias`（`src/octop_memory/core.py:1261`） | `resolve_mentions`（`src/octop_memory/pipeline/recall/names.py:49`） | 一次批量查最长匹配 |
| 用户笔记段 | `merge_user_notes`（`src/octop_memory/pipeline/page/user_notes.py:67`） | `detect_dropped_notes`（`:88`） | 生成体自带 `## My Notes` 时丢弃 LLM 版本，保留用户段 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 改 `AtomCard` 字段：同步 `types.py:200`、`sqlite.py:274`、`postgres.py` 建表、`_build_atom`（`src/octop_memory/operations/migration/import_.py:163`）、`_serialize_atom`（`src/octop_memory/application/dashboard_data.py:979`）与 `pytest tests/test_memory_atom_write.py tests/test_types.py`。
- 改 `EntityPage` 字段：必须联动 `mutation_version` 的所有写入点（`core.py:1159` / `:1208`、`regenerator.py:348` `_apply_success`），否则陈旧结果保护失效；跑 `pytest tests/test_page_regen.py tests/test_page_user_notes.py tests/test_entity_page_schema.py`。
- **隐式陷阱**：`## My Notes` 是 ASCII 字面量硬匹配（`src/octop_memory/pipeline/page/user_notes.py:23-33`），擅自改名会导致用户笔记被生成内容覆盖；`headline` 不得改为 markdown 解析（召回路径约定，见 [高危雷区](../../operations/pitfalls-and-adr.md)）。
- 改枚举集合：同步 [术语映射](../../overview/glossary.md)、`src/octop_memory/pipeline/promotion/checks.py:643` 与 `tests/test_candidate_schema.py`，并核对 Dashboard 种类统计（`src/octop_memory/application/dashboard_data.py:160`）。
