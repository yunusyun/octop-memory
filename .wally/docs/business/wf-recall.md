---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [src/octop_memory/service.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/recall/parser.py, src/octop_memory/pipeline/recall/router.py, src/octop_memory/pipeline/recall/multi_source.py, src/octop_memory/pipeline/recall/rerank.py, src/octop_memory/pipeline/recall/budget.py, src/octop_memory/pipeline/recall/cache.py, src/octop_memory/pipeline/recall/suppress.py, src/octop_memory/pipeline/recall/names.py, src/octop_memory/pipeline/recall/fields.py, src/octop_memory/application/runtime.py, src/octop_memory/server/mcp.py, src/octop_memory/core.py, src/octop_memory/application/config.py]
symbols: [MemoryService.recall, recall_for_prompt, _recall_for_prompt_impl, RecallResult, route, gather_candidates, score_candidate, estimate_tokens, hash_query, suppress_duplicates, resolve_mentions, FieldLookup.expand, memory_search, Memory.recall, DEFAULT_RECALL_CFG]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/index.md, architecture/core-engine.md]
---

# WF-02 · 提示词召回与显式工具检索

召回分两条不可混用的链路：**自动注入**（`MemoryService.recall()` / `recall_for_prompt`）默认 `atom_only=True`，只用规范化 `AtomCard` 与可选向量 atom 命中，无命中即空结果；**显式工具检索**（`MemoryService.search()` / MCP `memory_search` / Bridge `memory_search`）传 `atom_only=False`，保留多源路由、raw 兜底与宿主 Markdown。二者共用同一条 11 阶段管线，但配置来源不同。入向契约见 [MCP 工具页](../contracts/api/mcp-tools.md)，算法阈值见 [核心引擎](../architecture/core-engine.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger A: Python host MemoryService.recall (src/octop_memory/service.py:90)
  -> recall_for_prompt (src/octop_memory/pipeline/recall/__init__.py:324)
  ├─ [guard] 空 query -> RecallResult([], "") (recall/__init__.py:372-373)
  ├─ [cache] RecallCache.get (src/octop_memory/pipeline/recall/cache.py:64) -> 命中直接返回
  ├─ [parse] tokenize_text / _parse_time_window (src/octop_memory/pipeline/recall/parser.py:220 / :113)
  ├─ [route] route (src/octop_memory/pipeline/recall/router.py:57) + resolve_mentions (src/octop_memory/pipeline/recall/names.py:49)
  ├─ [gather] gather_candidates (src/octop_memory/pipeline/recall/multi_source.py:49)
  │    ├─ _gather_atoms (multi_source.py:253) + FieldLookup.expand (src/octop_memory/pipeline/recall/fields.py:129)
  │    ├─ _gather_page_headlines (multi_source.py:354) [仅 atom_only=False]
  │    └─ _gather_vector_atoms (multi_source.py:401) [可选向量索引]
  ├─ [coverage] min_token_coverage 过滤 (recall/__init__.py:334)，不达标不占实体槽
  ├─ [raw policy] _apply_raw_policy (src/octop_memory/application/runtime.py:1177)
  ├─ [rerank] score_candidate (src/octop_memory/pipeline/recall/rerank.py:151)
  ├─ [diversify] per_entity_cap=3 (recall/__init__.py:332)
  ├─ [suppress] suppress_duplicates / jaccard (src/octop_memory/pipeline/recall/suppress.py:110 / :96)
  ├─ [budget] estimate_tokens + try_charge (src/octop_memory/pipeline/recall/budget.py:45 / :113)
  └─ [render] _render (recall/__init__.py:233) -> RecallResult{snippets, rendered} (recall/__init__.py:62)

Trigger B: MCP memory_search (src/octop_memory/server/mcp.py:77)
  ├─ [guard] _require("read") + 非空 query (mcp.py:86-90)
  ├─ [if corpus=="raw"] Memory.search_raw (src/octop_memory/core.py:388) -> 直接构造 hits
  └─ [else] _runtime(memory).memory_search({query, corpus, atomOnly, maxResults}) (mcp.py:113-121)
       -> MemoryRuntime.memory_search (src/octop_memory/application/runtime.py:241) -> 同一管线 atom_only=False
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 自动注入源限制 | `recall_for_prompt`（`src/octop_memory/pipeline/recall/__init__.py:340`） | `atom_only=True` 默认 | 无 atom 命中返回空；raw/page/Episode 不得填充 | 无写入 |
| 空查询 | `:372-373` | `not query or not query.strip()` | 返回空 `RecallResult`，不污染缓存 | 无副作用 |
| 驱动异常降级 | `:394-396` | `except DRIVER_ERRORS` | 记 warning 并返回空结果，不抛给用户 | 无写入 |
| 覆盖度地板 | `:334` / `multi_source.py:95` `admit` | `min_token_coverage`（默认 `0.0` 跳过；上限 `1.0`） | 不达标 atom 不占实体槽、不压制相似候选；其 raw 证据仍可被显式检索 | 只影响候选集合 |
| 名称解析 | `resolve_mentions`（`src/octop_memory/pipeline/recall/names.py:49`） | 最长已知名/别名，一次批量查；歧义提及 | 歧义 → 自动 atom 注入为空；唯一锚点 → 收 owner atoms + 全局 topic 索引 | 影响实体槽分配 |
| 值查询扩展 | `FieldLookup.expand`（`src/octop_memory/pipeline/recall/fields.py:129`） | 识别 subject + requested value 组合 | 扩展等价词并要求断言含目标值；跨 owner 命中需在证据里引用目标 | 只读 |
| raw 策略 | `_apply_raw_policy`（`src/octop_memory/application/runtime.py:1177`） | `never` / `fallback`（默认）/ `always` | `fallback` 仅在无 durable 结果时补 raw，不凑满 limit；当前会话 raw 恒排除 | 只读 |
| 层排序 | `DEFAULT_RECALL_CFG["layer_order"]`（`src/octop_memory/application/config.py:33`） | `["atom","host_file","page","raw"]` | 同层内保持相对顺序后再套最终 limit | 只影响顺序 |
| 近重复抑制 | `suppress_duplicates`（`src/octop_memory/pipeline/recall/suppress.py:110`） | Jaccard ≥ `0.85`（`recall/__init__.py:333`） | 丢弃近似片段；`duplicates_manual_context`（`suppress.py:42`）按真实会话快照抑制重复上下文 | 只读 |
| 预算 | `try_charge`（`src/octop_memory/pipeline/recall/budget.py:113`） | `total_budget_tokens=1500`、`total_budget_ms=200` | 超限丢弃低分片段；单阶段超时由 `with_deadline` 短路 | 只读 |
| corpus 分流（MCP） | `memory_search`（`src/octop_memory/server/mcp.py:88`） | `corpus.strip().lower()` ∈ `atom/raw/all/memory/wiki/sessions` | `raw` 走 `Memory.search_raw`；`atom` 置 `atomOnly=True`；其余原样透传 | `max_results` 默认 8（`:83`） |
| 索引未升级 | `MemoryRuntime.memory_search`（`src/octop_memory/application/runtime.py:299-306`） | 历史行 FTS 索引未建 | 返回 `upgrade_hint` 与 `warning`，低层 raw 检索抛 `SearchIndexUpgradeRequired` | 不写残缺数据 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> empty: 空查询或驱动异常
    cache_hit --> returned: 命中 RecallCache
    [*] --> cache_miss: 未命中
    cache_miss --> routed: parse 与 route 完成
    routed --> gathered: 多源汇聚并过滤覆盖度
    gathered --> ranked: rerank 与 diversify
    ranked --> budgeted: suppress 与预算截断
    budgeted --> returned: render 并写缓存
    returned --> [*]
```

- **不可违反的业务不变量**：自动提示召回永远不注入当前会话 raw、page 摘要或 Episode 作为兜底（`src/octop_memory/pipeline/recall/__init__.py:345-348`）；raw 兜底只作用于显式工具检索且不得「凑数补满」`limit`（`src/octop_memory/application/runtime.py:1177`）；缓存键必须包含结果上限、覆盖度、atom-only、raw 策略、会话与手动文档快照（`src/octop_memory/pipeline/recall/cache.py:64`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 重复查询 | `hash_query`（`src/octop_memory/pipeline/recall/cache.py:44`） | 命中 `RecallCache.get` 直接复用，不重复跑多源检索 |
| 单源超时 | `with_deadline` / `TimeoutExceededError`（`src/octop_memory/pipeline/recall/timeout.py:53` / `:40`） | 该阶段短路，其余源结果继续参与排序 |
| 数据库驱动异常 | `except DRIVER_ERRORS`（`src/octop_memory/pipeline/recall/__init__.py:394`） | 降级为空召回并记日志，绝不抛进宿主提示词构建 |
| 手动文档陈旧 | `duplicates_manual_context`（`src/octop_memory/pipeline/recall/suppress.py:42`） | 用实际会话 `manual_context` 去重，不依赖治理阶段是否完成 |
| 搜索索引待升级 | `upgrade_hint`（`src/octop_memory/application/runtime.py:306`） | 报告升级提示并保留其它命中；`db upgrade-index` 后才开放完整 raw 检索 |
| 向量库不可用 | `VECTOR_ERRORS`（`src/octop_memory/storage/driver_errors.py:53`） | 向量命中降级为空，FTS/atom 主链照常返回 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 入向参数与权限入口：`src/octop_memory/server/mcp.py:77-90`、`src/octop_memory/service.py:90` / `:159` 与 [入向接口全集](../contracts/api-reference.md)。
  2. 阈值/权重：`src/octop_memory/pipeline/recall/__init__.py:324-396` 与 `src/octop_memory/application/config.py:22-34`；同步 `docs/agent/PROJECT_MAP.md` 的召回阈值表。
  3. 源与排序：`src/octop_memory/pipeline/recall/router.py:57`、`multi_source.py:49`、`rerank.py:151`、`src/octop_memory/application/runtime.py:1188` 的层排序。
  4. 缓存键与失效：`src/octop_memory/pipeline/recall/cache.py:64-90` 及 [数据与适配层](../architecture/data-and-adapter.md) 的缓存指纹节。
  5. 必跑闭环回归单测：`pytest tests/test_recall_pipeline.py tests/test_recall_token_coverage_floor.py tests/test_recall_router_cache_timeout.py tests/test_recall_rerank.py tests/test_recall_diversify_suppress.py tests/test_server.py`。
