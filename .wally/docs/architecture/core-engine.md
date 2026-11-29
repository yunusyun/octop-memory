---
kind: component
scope: core-engine
status: draft
origin: generated
source_paths: [src/octop_memory/core.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/types.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/promotion/checks.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/page/trigger.py, src/octop_memory/application/config.py, src/octop_memory/ports/llm/_protocol.py]
symbols: [Memory, MemoryService, MemoryRuntime, CandidateExtractor, PromotionWorker, recall_for_prompt, check_duplicate, build_atom_from_candidate, mark_entity_dirty_after_promote, DEFAULT_RECALL_CFG]
upstream: [architecture/index.md, contracts/api-reference.md]
downstream: [architecture/data-and-adapter.md, integrations/downstream/llm-gateway.md]
---

# 核心引擎：Memory / MemoryService / MemoryRuntime 与业务管线

本引擎解决的核心问题是「把原始对话稳定蒸馏为可召回的规范化事实，并把事实按预算注入提示」。输入是 `RawEvent` 列表或显式文本，输出是 `AtomCard` 事实、`RecallResult.rendered` 提示块与 `EntityPage` 摘要；引擎级不变量是事实唯一性与写时门禁。对外门面见 [入向接口契约全集](../contracts/api-reference.md)，持久化见 [数据与传输底座](data-and-adapter.md)，模型出向见 [LLM 网关契约](../integrations/downstream/llm-gateway.md)。

## 1. 引擎核心不变量（Hard Invariants）

1. **事实唯一性（Canonical Atom）**：`AtomCard` 是唯一权威事实；`root → branch → leaf` 只是组织视图，叶子的 `atom_id` 引用断言而非复制第二份。定义 `src/octop_memory/types.py:15-36`、`src/octop_memory/types.py:200-213`；写入 `Memory.store` (`src/octop_memory/core.py:133-217`)。改错对象会造成双写不一致。
2. **自动召回 atom-only（Fail-Empty）**：无匹配 atom 直接返回空 `RecallResult`，raw 对话、页 headline、Episode 均不得填充提示；显式 `MemoryService.search()` 才允许多源 —— `src/octop_memory/service.py:100-105`、`src/octop_memory/pipeline/recall/__init__.py:324-398`。
3. **抽取游标事务闭合**：候选与 `extracted_ids/v1/{session}` 游标在同一后端事务提交后才更新内存进度，模型批次失败不推进游标 —— `src/octop_memory/application/runtime.py:614-751`、`src/octop_memory/application/runtime.py:821-839`。该事务不覆盖晋升/页面/Episode 阶段。
4. **页面写回版本化（Fail-Closed）**：再生成结果在条件 UPDATE 中比对快照 `mutation_version`，陈旧结果返回 `stale_snapshot` 且不推进版本，禁止回退无条件 upsert —— `src/octop_memory/types.py:319-324`、`src/octop_memory/core.py:1159-1207`。
5. **无模型优雅降级**：无注入 `LLMClient` 时抽取返回 `failure_reason` 而非抛异常，L0 捕获与 FTS 召回仍可用 —— `src/octop_memory/ports/llm/_protocol.py:87-114`、`src/octop_memory/application/runtime.py:554-576`。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class Memory {
        +store(content, topic, kind) MemoryNode
        +recall(query, limit) list~MemoryNode~
        +promote_candidates(candidates) PromotionResult
    }
    class MemoryService {
        +recall(query) RecallResult
        +save(content, kind) MemoryNode
        +extract(session_id) dict
    }
    class MemoryRuntime {
        +capture(params) dict
        +extract(params) dict
        +memory_search(params) dict
    }
    class CandidateExtractor {
        +extract(events) ExtractionResult
    }
    class PromotionWorker {
        +run(candidates) PromotionResult
    }
    MemoryService --> MemoryRuntime
    MemoryService --> Memory
    MemoryRuntime --> CandidateExtractor
    MemoryRuntime --> PromotionWorker
    CandidateExtractor ..> Memory : 无持久化副作用
```

| 核心符号（类 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `Memory` | `src/octop_memory/core.py:72-118` | 后端连接、`namespace`、`vector_index`、`embedding_provider` 注入 | 公共存储 API，单实例单线程，按实例懒加载 checkpointer (`src/octop_memory/core.py:2102-2141`) |
| `MemoryService` | `src/octop_memory/service.py:41-85` | `_runtime`、`_manual_review_scheduler` | 宿主内进程类型化门面，`recall` 直连提示管线，`save` 后通知非阻塞调度器 |
| `MemoryRuntime` | `src/octop_memory/application/runtime.py:86-126` | 五组运行时策略、`_MAX_TRACKED_SESSIONS=16` 的 seen-id LRU (`src/octop_memory/application/runtime.py:59`) | 宿主中立编排，被 Service / Bridge / MCP 三方共用 |
| `CandidateExtractor` | `src/octop_memory/pipeline/extractor/__init__.py:158-179` | 无持久状态，仅持有 `LLMClient` | 分批把 `RawEvent` 转成 `Candidate`，不写库 |
| `PromotionWorker` | `src/octop_memory/pipeline/promotion/__init__.py:115` | 五检查结果聚合 `PromotionResult` | 自动 promote/merge/drop 或留 `needs_review`/`conflict` 队列 |
| `RecallResult` / `RecallSnippet` | `src/octop_memory/pipeline/recall/__init__.py:47-88` | `snippets`、`rendered` | 提示召回输出结构，`rendered` 可直接注入 |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
MemoryService.extract (src/octop_memory/service.py:254-291) -> MemoryRuntime.extract (src/octop_memory/application/runtime.py:529)
  ├─ [Stage 1: 准入与游标] _load_seen_ids (runtime.py:804) 每次最多 10000 条 raw，排除已抽取 ID
  ├─ [Stage 2: 分批] _chunk_events (src/octop_memory/pipeline/extractor/__init__.py:106-131) 100 事件 / 20000 字符
  ├─ [Stage 3: 模型抽取] CandidateExtractor.extract (extractor/__init__.py:158) -> LLMClient.call_llm
  │    └─ 失败 -> failure_reason，不提交事务、不推进游标
  ├─ [Stage 4: 事务提交] _persist_seen_ids(strict=True) (runtime.py:821-839) + add_candidates 同事务
  ├─ [Stage 5: 五检查晋升] check_value/check_evidence/check_entity/check_duplicate/check_conflict
  │                        (src/octop_memory/pipeline/promotion/checks.py:182-603)
  ├─ [Stage 6: 脏页] mark_entity_dirty_after_promote (src/octop_memory/pipeline/page/trigger.py:26-42)
  └─ [Stage 7: 并行 Episode] extract_episodes_for_session (非致命 enrich)
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| `DEFAULT_MAX_CANDIDATES` | `20` | `src/octop_memory/pipeline/extractor/__init__.py:48` | 单次抽取候选预算，超过触发 `cap_warning` |
| `DEFAULT_MAX_EVENTS_PER_BATCH` / `DEFAULT_MAX_CHARS_PER_BATCH` | `100` / `20000` | `src/octop_memory/pipeline/extractor/__init__.py:53-54` | 防止 LLM 上下文溢出；单条超长事件独占一批不丢弃 |
| `_EVENT_OVERHEAD_CHARS` | `200` | `src/octop_memory/pipeline/extractor/__init__.py:57` | 每事件估算字符成本，非序列化 token 精确值 |
| `DEFAULT_EXTRACT_MAX_TOKENS` | `2048` | `src/octop_memory/ports/llm/_protocol.py:24` | 抽取 completion 软上限，防止推理型模型跑过读超时 |
| `EXTRACTOR_VERSION` | `v2.6` | `src/octop_memory/pipeline/extractor/prompts.py:15` | 写入 `Candidate.extractor_version`，升级需同步解析兼容 |
| `DEFAULT_RECALL_LIMIT` / `DEFAULT_TOTAL_TOKENS` | `5` / `1500` | `src/octop_memory/pipeline/recall/__init__.py:300`、`src/octop_memory/pipeline/recall/budget.py:77` | 命中数与提示预算上限 |
| `DEFAULT_WEIGHTS` | `(0.40,0.20,0.15,0.15,0.10)` | `src/octop_memory/pipeline/recall/rerank.py:41` | BM25 / importance / confidence / recency / layer prior 加权 |
| `DEFAULT_JACCARD_THRESHOLD` | `0.85` | `src/octop_memory/pipeline/recall/suppress.py:57` | 近重复片段抑制阈值 |
| `_LLM_ENTITY_RESOLVE_CANDIDATES` | `20` | `src/octop_memory/pipeline/promotion/checks.py:269` | 实体消歧 LLM 候选上限 |
| `MAX_EXTRACTION_RULE_CHARS` | `2000` | `src/octop_memory/application/config.py:70` | `keep_rules`/`skip_rules` 截断长度，防挤占 prompt schema |
| `_MAX_TRACKED_SESSIONS` | `16` | `src/octop_memory/application/runtime.py:59` | 内存 seen-id LRU 容量，淘汰后从 meta 重载 |

## 4. 手写体、晋升与召回的精确分支规则

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 规则 | 命中分支行为 | 副作用 |
|---|---|---|---|---|
| 显式保存 | `MemoryService.save` (`src/octop_memory/service.py:196-221`) | `kind` 由调用方给出，缺省 `Fact` | 直接 `Memory.store`，不调模型、不做文档比对 | 创建 RawEvent/Candidate/AtomCard + 叶子引用，通知调度器 |
| 候选解析 | `parse_extractor_output` (`src/octop_memory/pipeline/extractor/parser.py:315`) | `importance == "high"` 时 `assertion` 必须等于 `verbatim_quote` | 违反抛 `ExtractorParseError` (`src/octop_memory/pipeline/extractor/parser.py:56`) | 候选丢弃，记 `failure_reason` |
| 重复检查 | `check_duplicate` (`src/octop_memory/pipeline/promotion/checks.py:410`) | `_assertion_signature` 指纹命中 `find_atom_by_signature`（全局 LIMIT 200） | 动作降为 `merge`，不新建重复 atom | `Candidate.recommended_action` 改写 |
| 冲突检查 | `check_conflict` (`src/octop_memory/pipeline/promotion/checks.py:492`) | `_shares_meaningful_overlap(a,b,min_overlap=3)` (`src/octop_memory/pipeline/promotion/checks.py:629-635`) | 产生 `ConflictCandidate` 留人工队列 | 旧 atom 保持 active |
| 页面准入 | `should_regenerate` (`src/octop_memory/pipeline/page/trigger.py:45-70`) | `not dirty` → `clean`；`regen_attempt_count >= 5` → `too_many_failures`；`>= 3` → `backoff` | 超过 5 次不再尝试，需人工排查 | 保持 `dirty=True` 与旧摘要 |
| 召回覆盖 | `_recall_for_prompt_impl` (`src/octop_memory/pipeline/recall/__init__.py:399`) | `min_token_coverage` 默认 `0.0`；`0.05` 时 20 词命中 1 词即合格 | 低于阈值命中不得占实体槽、不得抑制相似候选 | 结果可为空 |

## 5. 共变耦合与扩展清单（Agent Co-Change Playbook）

1. 新增执行策略或校验规则：改 `src/octop_memory/pipeline/promotion/checks.py:182-603` 的判定集合 → 同步 `src/octop_memory/pipeline/promotion/__init__.py:115` 的 `PromotionWorker` 分发与 `RecommendedAction` 枚举 (`src/octop_memory/types.py:125-132`) → 跑 `pytest tests/test_promotion.py`。
2. 调整抽取/召回阈值：改本页第 3 节常量所在文件 → 同步 [配置项全集](../contracts/configuration.md) 的默认值表 → 复核 [参数组装与映射矩阵](../integrations/topology-and-mapping.md) 的缓存键构成 → 跑 `pytest tests/test_extractor.py tests/test_recall_token_coverage_floor.py`。
3. 变更 `AtomCard` / `Candidate` 字段：联动 [L1/L2 领域模型](../business/domain-models/atom-and-candidate.md)、`src/octop_memory/pipeline/extractor/parser.py:216-315` 的字典映射、`src/octop_memory/pipeline/promotion/checks.py:643-655` 的 `build_atom_from_candidate` 与测试夹具。
4. 修改召回阶段顺序：按 [主干调用链全景](../overview/callchain-panorama.md) 的 `CC-03` 调用树逐阶段核对，并确认 [系统技术架构](../overview/system-architecture.md) 第 3 节缓存键仍覆盖新增参数。
