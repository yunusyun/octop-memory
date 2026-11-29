---
kind: component
scope: recall-and-extraction-engine
status: draft
origin: generated
source_paths: [src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/recall/router.py, src/octop_memory/pipeline/recall/rerank.py, src/octop_memory/pipeline/recall/budget.py, src/octop_memory/pipeline/recall/timeout.py, src/octop_memory/pipeline/recall/multi_source.py, src/octop_memory/pipeline/recall/cache.py, src/octop_memory/pipeline/promotion/checks.py, src/octop_memory/pipeline/promotion/__init__.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/ports/llm/_protocol.py]
symbols: [recall_for_prompt, route, score_candidate, estimate_tokens, with_deadline, gather_candidates, RecallCache, check_value, check_evidence, check_entity, check_duplicate, check_conflict, PromotionWorker, CandidateExtractor, LLMClient]
upstream: [architecture/index.md, contracts/configuration.md]
downstream: [architecture/data-and-adapter.md, business/wf-recall.md]
---

# 召回与晋升引擎（核心领域引擎 / 算法管线组件）

本引擎是 `pipeline/` 的算法内核：把一次自然语言查询编译为受预算约束的规范化事实片段（自动注入），并把抽取结果经规则优先的五检判定为 `AtomCard` 或复核候选。核心输入输出为 `RecallResult`（`src/octop_memory/pipeline/recall/__init__.py:62`）与 `PromotionResult`（`src/octop_memory/pipeline/promotion/__init__.py:73`）。它是纯 Python 计算层，不依赖 `adapters/`，全部模型调用经 `LLMClient` 协议注入。上下游装配见 [系统技术架构](../overview/system-architecture.md)，存储落点见 [数据与适配层](data-and-adapter.md)。

## 1. 引擎核心不变量（Hard Invariants）

1. **自动注入仅用规范化事实**：`recall_for_prompt(atom_only=True)` 为默认，只收集 atom 与可选向量 atom 命中；无 atom 命中时返回空结果，raw、page_headline、Episode 一律不得填充提示词。守卫位于 `src/octop_memory/pipeline/recall/__init__.py:340-348`（`atom_only` 分支）。
2. **失败降级不抛穿用户链路**：`recall_for_prompt` 捕获 `DRIVER_ERRORS` 后记警告并返回 `RecallResult(snippets=[], rendered="")`（`src/octop_memory/pipeline/recall/__init__.py:394-396`）；抽取器失败只置 `failure_reason`，不把异常冒泡（见 [错误码字典](../contracts/error-codes.md)）。
3. **写时契约闭合（Fail-Closed）**：五检晋升先规则后模型，首个终局结果即胜出；`LLMClientError` 必须被抽取/晋升工人捕获并降级为 `needs_review`，约定于 `src/octop_memory/ports/llm/_protocol.py:78-82`。
4. **抽取器零持久化副作用**：`CandidateExtractor.extract()` 只返回结果，游标与候选由 `MemoryRuntime` 在单一事务内提交（ADR-003），锚点 `src/octop_memory/pipeline/extractor/__init__.py:202`。
5. **预算与超时封顶**：召回受 `total_budget_tokens`、`total_budget_ms` 双约束；单阶段超时由 `with_deadline` 短路（`src/octop_memory/pipeline/recall/timeout.py:53`），避免模型/磁盘慢查询拖死宿主。

## 2. 核心类型层次与职责表

```mermaid
graph TB
    P["RecallPipeline: src/octop_memory/pipeline/recall/__init__.py"] --> R["Router: router.py:57"]
    P --> G["Gather: multi_source.py:49"]
    P --> K["Ranker: rerank.py:151"]
    P --> B["Budget: budget.py:45"]
    P --> T["Deadline: timeout.py:53"]
    P --> C["Cache: cache.py:74"]
    E["PromotionWorker: promotion/__init__.py:140"] --> CK["FiveChecks: checks.py:182"]
    X["CandidateExtractor: extractor/__init__.py:158"] --> L["LLMClient: ports/llm/_protocol.py:50"]
    E --> X
```

| 核心符号（类 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `recall_for_prompt` | `src/octop_memory/pipeline/recall/__init__.py:324` | 每次调用传入 `weights` / `min_token_coverage` / `budget` / `cache` | 自动注入主入口；空查询直接返回空结果且无副作用（`:372-373`） |
| `_recall_for_prompt_impl` | `src/octop_memory/pipeline/recall/__init__.py:399` | 11 阶段局部状态 | 实现 cache → parse → route → gather → rerank → diversify → suppress → budget → render 全流程 |
| `route` / `RoutingDecision` | `src/octop_memory/pipeline/recall/router.py:57` / `:36` | 源集合、共指解析结果 | 决定本次启用 atom / raw / page / vector 哪些源 |
| `gather_candidates` / `_gather_atoms` | `src/octop_memory/pipeline/recall/multi_source.py:49` / `:253` | 每源候选、覆盖度准入 | 多源汇聚；覆盖度不达标的 atom 不占实体槽、不压制相似候选 |
| `score_candidate` | `src/octop_memory/pipeline/recall/rerank.py:151` | 五因子 BM25/重要性/置信度/新鲜度/层先验 | 归一化加权打分，输出 `RankedSnippet`（`:99`） |
| `estimate_tokens` / `BudgetState.try_charge` | `src/octop_memory/pipeline/recall/budget.py:45` / `:113` | 分桶 token 计数 | 静态字符代理估算并强制预算，超限丢弃低分片段 |
| `with_deadline` / `TimeoutExceededError` | `src/octop_memory/pipeline/recall/timeout.py:53` / `:40` | `budget_ms`、`Stopwatch` 分段耗时 | 阶段级超时短路，防止慢源阻塞整条链路 |
| `RecallCache.set` | `src/octop_memory/pipeline/recall/cache.py:74` | 按 `thread_id` + 查询哈希的 LRU | 缓存范围含结果上限、覆盖度、atom-only、raw 策略、会话与手动文档快照 |
| `PromotionWorker.promote` | `src/octop_memory/pipeline/promotion/__init__.py:140` | 批量候选、决策计数 | 逐候选跑五检，产出 `promoted/merged/conflicts/needs_review/dropped` |
| `CandidateExtractor.extract` | `src/octop_memory/pipeline/extractor/__init__.py:202` | 分批结果、失败原因 | 按 100 事件 / 20000 估算字符分批，首个失败批次终止该轮 |
| `LLMClient.call_llm` | `src/octop_memory/ports/llm/_protocol.py:50` | `tier` / `max_tokens` / `response_format` | 唯一模型出入口；实现可替换（Mock / OpenAICompat / 宿主适配器） |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
recall_for_prompt (src/octop_memory/pipeline/recall/__init__.py:324)
  ├─ [Stage 0: guard] 空 query -> RecallResult([], "") (src/octop_memory/pipeline/recall/__init__.py:372)
  ├─ [Stage 1: cache] RecallCache.get (src/octop_memory/pipeline/recall/cache.py:64) -> 命中直接返回
  ├─ [Stage 2: parse] tokenize_text / _parse_time_window (src/octop_memory/pipeline/recall/parser.py:220 / :113)
  ├─ [Stage 3: route] route (src/octop_memory/pipeline/recall/router.py:57) -> sources + coref stack
  ├─ [Stage 4: gather] gather_candidates (src/octop_memory/pipeline/recall/multi_source.py:49)
  │    └─ [guard] min_token_coverage 不达标 -> 不占实体槽，raw 证据仍可被显式检索
  ├─ [Stage 5: raw policy] _apply_raw_policy (src/octop_memory/application/runtime.py:1177)
  ├─ [Stage 6: rerank] score_candidate (src/octop_memory/pipeline/recall/rerank.py:151)
  ├─ [Stage 7: diversify] diversify (src/octop_memory/pipeline/recall/diversify.py:33) per_entity_cap=3
  ├─ [Stage 8: suppress] suppress_duplicates (src/octop_memory/pipeline/recall/suppress.py:110) Jaccard 0.85
  ├─ [Stage 9: budget] try_charge (src/octop_memory/pipeline/recall/budget.py:113) total_budget_tokens=1500
  └─ [Stage 10: render + cache] _render (src/octop_memory/pipeline/recall/__init__.py:233) -> RecallResult
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| `atom_only` | `True`（自动注入默认） | `src/octop_memory/pipeline/recall/__init__.py:340` | 改 false 会引入 raw/page 兜底，破坏「只注入规范化事实」红线 |
| `limit` | `DEFAULT_RECALL_LIMIT` | `src/octop_memory/pipeline/recall/__init__.py:330` | 片段条数上限，与 token 预算双重截断 |
| `min_token_coverage` | `0.0`（默认跳过） | `src/octop_memory/pipeline/recall/__init__.py:334` | 提高会丢弃改写命中；配置链见 [配置手册](../contracts/configuration.md) |
| `suppress_threshold` | `0.85` | `src/octop_memory/pipeline/recall/__init__.py:333` | Jaccard 近重复抑制阈值，过高会重复注入 |
| `per_entity_cap` | `3` | `src/octop_memory/pipeline/recall/__init__.py:332` | 单实体最多 3 片段，防某实体垄断提示词 |
| `total_budget_tokens` / `total_budget_ms` | `1500` / `200` | `src/octop_memory/pipeline/recall/__init__.py:335-336` | 提示词字符代理与墙钟预算，超限时丢弃低分片段 |
| `_DEFAULT_PER_SNIPPET_CHARS` / `_DEFAULT_TOTAL_CHARS` | `200` / `1500` | `src/octop_memory/pipeline/recall/__init__.py:77-78` | 旧 `recall_multi_source` 的软上限（`:133`） |
| `DEFAULT_EXTRACT_MAX_TOKENS` | `2048` | `src/octop_memory/ports/llm/_protocol.py:24` | 抽取/情景补全的软 token 帽，防推理模型跑穿客户端读超时 |
| 分批阈值 | `100` 事件 / `20000` 估算字符 | `src/octop_memory/pipeline/extractor/__init__.py:106` (`_chunk_events`) | 单超长事件独占一批且不被截断 |
| `_min_overlap` | `3` | `src/octop_memory/pipeline/promotion/checks.py:629` | 冲突判定所需有意义词元重叠数 |

## 4. 五检晋升规则表（Rule-First Promotion）

`PromotionWorker._promote_one`（`src/octop_memory/pipeline/promotion/__init__.py:194`）按 ADR-004 顺序执行，首个终局结果胜出；歧义才升级到 `LLMEscalationHook`（`src/octop_memory/pipeline/promotion/checks.py:116`）。

| 顺序 | 检查函数（`路径:行号`） | 精确判定要点 | 终局结果 |
|---|---|---|---|
| 1 价值 | `check_value` (`src/octop_memory/pipeline/promotion/checks.py:182`) | 断言为空/过短/纯否定模板、`_has_negation` (`:62`) 命中即丢弃 | `dropped` |
| 2 证据 | `check_evidence` (`src/octop_memory/pipeline/promotion/checks.py:209`) | 经 `EvidenceLookup.get_raw` (`:204`) 核验引用事件存在且非运行错误证据 | `needs_review` / `dropped` |
| 3 实体 | `check_entity` (`src/octop_memory/pipeline/promotion/checks.py:272`) | `EntityResolver.match_entity_names` (`:254`) 解析名称，歧义升级模型 | `needs_review` / 绑定实体 |
| 4 重复 | `check_duplicate` (`src/octop_memory/pipeline/promotion/checks.py:410`) | `_assertion_signature` (`:399`) 与 `AtomLookup.find_atom_by_signature` (`:387`) 比对 | `merged` |
| 5 冲突 | `check_conflict` (`src/octop_memory/pipeline/promotion/checks.py:492`) | `_shares_meaningful_overlap` (`:629`) 判矛盾，生成 `ConflictCandidate` | `conflicts` / `needs_review` |
| 落库 | `build_atom_from_candidate` (`src/octop_memory/pipeline/promotion/checks.py:643`) | 通过者构造 `AtomCard` 并触发脏页链 | `promoted` |

## 5. 共变耦合与扩展清单（Agent Co-Change Playbook）

1. 新增召回源或改 `route` 分支：改 `src/octop_memory/pipeline/recall/router.py:57` → 同步 `gather_candidates`（`src/octop_memory/pipeline/recall/multi_source.py:49`）的 `admit` 准入与 `layer_order`（`src/octop_memory/application/config.py:33`）→ 更新 [入向接口参考](../contracts/api-reference.md) 的 `corpus` 枚举 → 跑 `pytest tests/test_recall_pipeline.py tests/test_recall_router_cache_timeout.py`。
2. 改评分权重或阈值：改 `src/octop_memory/pipeline/recall/rerank.py:151` 与 `src/octop_memory/pipeline/recall/__init__.py:331-336` → 同步 `PROJECT_MAP.md` 的召回阈值表 → 跑 `pytest tests/test_recall_rerank.py tests/test_recall_token_coverage_floor.py`。
3. 改五检规则：改 `src/octop_memory/pipeline/promotion/checks.py:182-643` → 核对 `PromotionWorker` 状态映射（`src/octop_memory/pipeline/promotion/__init__.py:194`）→ 同步 `run_fallback_pass`（`src/octop_memory/pipeline/promotion/fallback.py:59`）→ 跑 `pytest tests/test_promotion.py tests/test_promotion_fallback.py`。
4. 替换 `LLMClient` 实现：实现 `src/octop_memory/ports/llm/_protocol.py:50` 协议 → 核对 `_build_llm_client`（`src/octop_memory/application/runtime.py:938`）与 `OpenAICompatClient.from_config`（`src/octop_memory/ports/llm/openai_compat.py:104`）的配置键 → 跑 `pytest tests/test_llm_client.py tests/test_llm_openai_compat.py`；出向字典契约见 [LLM 下游契约](../integrations/downstream/openai-compat-llm.md)。
5. 改抽取分批/游标语义：改 `src/octop_memory/pipeline/extractor/__init__.py:106` 与 `src/octop_memory/application/runtime.py:821` → 必跑 `pytest tests/test_extract_cursor_persistence.py tests/test_extract_cursor_failure_retry.py`；游标不是全阶段成功标记。
