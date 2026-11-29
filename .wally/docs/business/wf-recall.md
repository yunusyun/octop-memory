---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [src/octop_memory/service.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/recall/parser.py, src/octop_memory/pipeline/recall/router.py, src/octop_memory/pipeline/recall/multi_source.py, src/octop_memory/pipeline/recall/rerank.py, src/octop_memory/pipeline/recall/diversify.py, src/octop_memory/pipeline/recall/suppress.py, src/octop_memory/pipeline/recall/budget.py, src/octop_memory/pipeline/recall/cache.py, src/octop_memory/pipeline/recall/timeout.py, src/octop_memory/application/config.py, src/octop_memory/server/mcp.py]
symbols: [recall_for_prompt, _recall_for_prompt_impl, recall_multi_source, parse_query, route, gather_candidates, rerank, diversify, suppress_duplicates, make_budget_state, RecallCache, min_token_coverage]
upstream: [business/index.md, overview/callchain-panorama.md]
downstream: [integrations/downstream/embedding-provider.md, contracts/configuration.md]
---

# WF-02 · 提示召回与多源工具检索

触发条件是宿主请求可注入提示的上下文（`MemoryService.recall`）、MCP 工具 `memory_search` 或 CLI `recall`；业务目标是在严格预算内选出最相关的规范化 `AtomCard` 片段并渲染为 `RecallResult.rendered`。同步只读、无写盘；关键红线是**自动召回强制 atom-only**，无匹配即空，不回退原始对话。配置源见 [配置全集](../contracts/configuration.md)，链路见 [主干调用链全景](../overview/callchain-panorama.md) 的 `CC-03`。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: MemoryService.recall / memory_search / CLI recall
  -> src/octop_memory/service.py:90 recall(query, limit=5, min_token_coverage=0.0)
  └─ src/octop_memory/pipeline/recall/__init__.py:324 recall_for_prompt(...)
       ├─ [Step 1: cache] RecallCache.get (src/octop_memory/pipeline/recall/cache.py:56)
       │    └─ 键含 query/limit/coverage/atom_only/raw_policy/session/manual_context
       ├─ [Step 2: parse] parse_query (src/octop_memory/pipeline/recall/parser.py:279) -> ParsedQuery + TimeWindow
       │    └─ _has_coreference (parser.py:100) / _parse_time_window (parser.py:113) / _han_ngrams (parser.py:172)
       ├─ [Step 3: route] route (src/octop_memory/pipeline/recall/router.py:57) -> RoutingDecision
       ├─ [Step 4: atom-only 源限制] _recall_for_prompt_impl (recall/__init__.py:399-565)
       │    └─ 默认只取 atom + 可选 vector atom；无 atom 命中直接返回空 RecallResult
       ├─ [Step 5: gather] gather_candidates (src/octop_memory/pipeline/recall/multi_source.py:49)
       │    ├─ _gather_atoms (:253) + _scoped_atom_ids (:290) 名称/别名解析
       │    ├─ _gather_vector_atoms (:401) 可选向量源
       │    ├─ _gather_page_headlines (:354) / _gather_episodes (:455) 仅显式多源模式
       │    └─ _per_token_raw_search (:328) 仅 raw 策略允许
       ├─ [Step 6: rerank] rerank (src/octop_memory/pipeline/recall/rerank.py:179) 五因子加权
       ├─ [Step 7: diversify] diversify (diversify.py:33) DEFAULT_PER_ENTITY_CAP=3
       ├─ [Step 8: suppress] suppress_duplicates (suppress.py:110) jaccard=0.85
       ├─ [Step 9: budget] make_budget_state (budget.py:139) DEFAULT_TOTAL_TOKENS=1500
       ├─ [deadline] with_deadline (src/octop_memory/pipeline/recall/timeout.py:53) DEFAULT_TOTAL_BUDGET_MS=200
       └─ [Step 10: render] _render (recall/__init__.py:233-249) -> RecallResult.rendered / snippets
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 查询校验 | `memory_search` (`src/octop_memory/server/mcp.py:89-90`) | `not query.strip()` | 抛 `ValueError("memory_search: 'query' must be a non-empty string")` | 无读取 |
| corpus 路由 | `mcp.py:88`,`:93-111` | `corpus.strip().lower() or "atom"`；`corpus == "raw"` 走 `Memory.search_raw` 独立分支 | `atom` → `atomOnly=true`；`raw` → 直接返回原始事件 hits | 无写盘 |
| 覆盖阈值 | `min_token_coverage`（`src/octop_memory/application/config.py:29` 默认 `0.0`） | 命中词的查询词占比低于阈值 | 该命中不得占实体槽、不得抑制相似候选、不得阻断显式 raw 兜底 | 结果可为空 |
| 名称解析 | `resolve_mentions` (`src/octop_memory/pipeline/recall/names.py:49`) | 一次批量查最长已知名/别名；歧义提及 | 歧义时抑制自动 atom 注入，结果为空 | 无写盘 |
| 跨 owner 限制 | `_gather_atoms` (`multi_source.py:253-289`) | 全局 topic 索引命中的他人 atom 必须在断言或引用中显式点名目标 | 未点名则丢弃 | 无写盘 |
| 重排权重 | `DEFAULT_WEIGHTS=(0.40,0.20,0.15,0.15,0.10)` (`src/octop_memory/pipeline/recall/rerank.py:41`) | BM25 / importance / confidence / recency / layer prior 加权 | 权重和为 1，改一项会整体改变排序 | 无写盘 |
| 多样上限 | `DEFAULT_PER_ENTITY_CAP=3` (`src/octop_memory/pipeline/recall/diversify.py:27`) | 同一实体片段数超过 3 | 截断超额片段 | 无写盘 |
| 近重复抑制 | `DEFAULT_JACCARD_THRESHOLD=0.85` (`src/octop_memory/pipeline/recall/suppress.py:57`)、`jaccard` (`:96`) | 两片段 token Jaccard ≥ 0.85 | 丢弃低分重复项 | 无写盘 |
| token 预算 | `DEFAULT_TOTAL_TOKENS=1500` (`src/octop_memory/pipeline/recall/budget.py:77`)、`DEFAULT_SHARES` (`:81`) | 超预算 | 截断尾部片段，`raw` 与 `page` 共享 70% 份额 | 无写盘 |
| 硬超时 | `DEFAULT_TOTAL_BUDGET_MS=200`、`ATOM=50`、`PAGE=30`、`RAW=30` (`src/octop_memory/pipeline/recall/timeout.py:32-37`) | `with_deadline` 超时 | 抛 `TimeoutExceededError` (`timeout.py:40`) 并保留已完成阶段结果 | 无写盘 |
| 缓存 | `DEFAULT_TTL_SECONDS=60.0`、`DEFAULT_MAX_ENTRIES=256` (`src/octop_memory/pipeline/recall/cache.py:39-40`) | 命中且未过期 | 直接返回缓存的 `RecallResult` | 无写盘 |
| 会话排除 | `_session_scope_keys` / `_raw_from_current_session` (`recall/__init__.py:606-620`) | raw 属于当前 thread/session | 排除本会话 raw，避免提示回显本轮对话 | 无写盘 |

## 3. 召回源与模式矩阵

| 调用入口 | 允许的来源层 | 配置来源 | 空结果语义 |
|---|---|---|---|
| `MemoryService.recall()` (`src/octop_memory/service.py:90`) | `atom` + 可选 vector atom | 调用参数 `min_token_coverage`，缺省 `0.0`；服务级 `recall` 配置不转发 | 无 atom 命中即空 `RecallResult`，raw/page/episode 不兜底 |
| `MemoryService.search()` (`src/octop_memory/service.py:159`) / Bridge `memory_search` | `atom`/`host_file`/`page`/`raw` 按 `layer_order` | `DEFAULT_RECALL_CFG` (`src/octop_memory/application/config.py:22-34`) | 返回 `empty_reason`：`no_matches` 或索引升级提示 |
| Standalone MCP `memory_search` (`src/octop_memory/server/mcp.py:77`) | `atom` 默认，`raw` 显式指定时走 `Memory.search_raw` | server JSON 的 `recall.min_token_coverage`（`src/octop_memory/server/registry.py:28-30`） | `empty_reason: "no_matches"` (`mcp.py:109`) |
| CLI `recall` (`src/octop_memory/adapters/cli/recall_cmd.py:47-65`) | 同上，可传 `--budget-ms` 默认 200、`--per-entity-cap` 默认 3 | CLI 选项 | 打印渲染块 |

`raw_policy` 取值 `never|fallback|always`、`host_files_policy` 取值 `off|include|only`（`src/octop_memory/application/config.py:30-33`）；`Runtime._apply_raw_policy` (`src/octop_memory/application/runtime.py:1177-1186`) 在 `fallback` 且存在非 raw 命中时剔除 raw，而非补足数量。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 索引版本过期 | `raw_search_index_ready()` / `upgrade_search_index()` (`src/octop_memory/core.py:378-386`) | 显式工具检索跳过 pending raw 并返回 `upgrade_hint`；低层 raw search 抛 `SearchIndexUpgradeRequired` (`src/octop_memory/storage/backends/__init__.py:32-39`) |
| 向量库不可用 | `VECTOR_ERRORS` (`src/octop_memory/storage/driver_errors.py:53-64`) | Chroma/Qdrant `search` 返回 `[]`，主链路继续 |
| 召回硬超时 | `with_deadline` (`src/octop_memory/pipeline/recall/timeout.py:53`) | 抛 `TimeoutExceededError`，保留已完成阶段结果，不写残缺数据 |
| 缓存键漏项 | `hash_query` + 多参数键 (`src/octop_memory/pipeline/recall/cache.py:44-56`) | 新增影响结果的参数必须进键，否则写配置后仍命中旧缓存 |
| 无匹配 atom | `_recall_for_prompt_impl` (`recall/__init__.py:399`) | 返回空 `RecallResult`，禁止用 raw/page 兜底 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 入向参数：`src/octop_memory/service.py:90-121`、`src/octop_memory/server/mcp.py:77-122`、`src/octop_memory/adapters/cli/recall_cmd.py:47-65`。
  2. 缓存与配置：`src/octop_memory/pipeline/recall/cache.py:44-56`、`src/octop_memory/application/config.py:22-34`、[配置全集](../contracts/configuration.md)。
  3. 下游可选源：[Embedding 服务契约](../integrations/downstream/embedding-provider.md) 与 [参数组装与字段映射矩阵](../integrations/topology-and-mapping.md) 场景 C。
  4. 必跑回归：`pytest tests/test_recall_token_coverage_floor.py tests/test_server.py tests/test_cli_recall_thread.py`。
- 调整 `DEFAULT_WEIGHTS` 或预算常量：联动 [核心引擎组件](../architecture/core-engine.md) 第 3 节阈值表与 `evals/recall/` 的合成评测基线。
- 新增来源层：必须同步 `DEFAULT_RECALL_CFG.layer_order` (`src/octop_memory/application/config.py:33`)、`gather_candidates` (`src/octop_memory/pipeline/recall/multi_source.py:49`) 与缓存键，否则新源永不生效或命中陈旧结果。
