---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/extractor/parser.py, src/octop_memory/pipeline/promotion/checks.py, src/octop_memory/core.py, src/octop_memory/types.py, src/octop_memory/ports/llm/_protocol.py]
symbols: [memory_capture, capture_turn, capture, extract, _extract_impl, _chunk_events, CandidateExtractor, parse_extractor_output, promote_candidates, PromotionWorker, check_value, check_duplicate, check_conflict, mark_entity_dirty_after_promote]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/llm-gateway.md, business/domain-models/atom-and-candidate.md]
---

# WF-01 · 捕获 → 抽取 → 晋升事实闭环

触发条件是宿主投递会话事件（MCP / Bridge / `capture_turn`）或显式 `extract` 调用，业务目标是把 L0 原始证据蒸馏为唯一权威的 L2 `AtomCard` 并触发 L3 脏页。同步写入 L0，模型抽取与晋升运行在宿主后台或显式调用路径；无 LLM 时整条链优雅降级为 `failure_reason`。完整链路索引见 [主干调用链全景](../overview/callchain-panorama.md)，字典契约见 [参数组装与字段映射矩阵](../integrations/topology-and-mapping.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: memory_capture / capture_turn / candidate extract
  -> src/octop_memory/server/mcp.py:270 memory_capture(...) | src/octop_memory/service.py:223 capture_turn(...)
  ├─ [Step 1: 权限与准入] _require("write") (mcp.py:284) -> 缺 scope 抛 PermissionError
  │    └─ [guard] len(events)>200 -> ValueError("[batch_too_large] limit=200") (mcp.py:313-314)
  ├─ [Step 2: 事件归一化与去重] _event_key/_raw_key (mcp.py:31-57) -> payload["octop_event_key"]
  ├─ [Step 3: 捕获落库] MemoryRuntime.capture (src/octop_memory/application/runtime.py:404-528)
  │    └─ _prepare_content/_prepare_payload (runtime.py:1121-1146) -> core.py:341 add_raw_batch
  ├─ [Step 4: 抽取] MemoryService.extract (service.py:254) -> MemoryRuntime.extract (runtime.py:529)
  │    ├─ _load_seen_ids (runtime.py:804-820) 读 meta extracted_ids/v1/{session}
  │    ├─ _chunk_events (src/octop_memory/pipeline/extractor/__init__.py:106-131) 100 事件 / 20000 字符
  │    ├─ CandidateExtractor.extract (extractor/__init__.py:158-337) -> LLMClient.call_llm
  │    │    └─ [outbound] OpenAICompatClient.call_llm (见 integrations/downstream/llm-gateway.md)
  │    ├─ parse_extractor_output (src/octop_memory/pipeline/extractor/parser.py:315) 校验枚举与反稀释
  │    └─ [失败短路] runtime.py:667-670 写 failure_reason，游标与候选都不提交
  ├─ [Step 5: 事务提交] _persist_seen_ids(strict=True) (runtime.py:821-839) + add_candidates 同事务
  ├─ [Step 6: 五检查晋升] core.py:1460 promote_candidates -> PromotionWorker (promotion/__init__.py:115)
  │    ├─ check_value (checks.py:182) / check_evidence (:209) / check_entity (:272)
  │    ├─ check_duplicate (:410) / check_conflict (:492) -> build_atom_from_candidate (:643)
  │    └─ 结果：promote / merge / drop / needs_review / conflict
  ├─ [Step 7: 脏页标记] mark_entity_dirty_after_promote (pipeline/page/trigger.py:26-42)
  └─ [Step 8: 并行 Episode] extract_episodes_for_session（失败为非致命 enrich）
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

> 从源码真实 `if/else`、常量和校验函数提取精确字段与阈值，禁止写空泛概述。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 批量准入 | `memory_capture` (`src/octop_memory/server/mcp.py:312-315`) | `len(events) > 200` | 抛 `ValueError("[batch_too_large] events=... limit=200; send smaller batches")` | 无写入 |
| 空内容拦截 | `mcp.py:321-322` / `:337-339` | `content` 与 `assistant` 均空，或去空白后 `not body.strip()` | 抛 `ValueError("... nothing to record")` | 无写入 |
| dry-run 短路 | `mcp.py:323-330` | `dry_run == True` | 返回 preview，不写盘 | 无写入 |
| 反稀释校验 | `_check_anti_dilution` (`src/octop_memory/pipeline/extractor/parser.py:187-215`) | `importance == "high"` 时 `assertion` 必须等于 `verbatim_quote` | 违反抛 `ExtractorParseError` (`parser.py:56`) | 候选丢弃，记 `failure_reason` |
| 枚举与字段校验 | `_validate_enum` / `_validate_str` / `_validate_str_list` (`parser.py:152-186`) | 类型/枚举/长度不符 | 抛 `ExtractorParseError` | 该批不提交 |
| 分批阈值 | `_chunk_events` (`src/octop_memory/pipeline/extractor/__init__.py:106-131`) | `len(current) >= 100` 或 `current_chars + cost > 20000`，`cost = len(content) + 200` | 超阈值切下一批；单条超长事件独占一批不丢弃 | 无写入 |
| 候选预算 | `DEFAULT_MAX_CANDIDATES=20` (`extractor/__init__.py:48`) | 超过预算 | 记 `cap_warning` | 结果字典带告警 |
| 模型失败 | `runtime.py:667-670` | `result.failure_reason is not None` | 响应带 `failure_reason`，不提交事务、不推进游标 | 无写入 |
| 重复检查 | `check_duplicate` (`src/octop_memory/pipeline/promotion/checks.py:410`) | `_assertion_signature` (`checks.py:399`) 命中 `find_atom_by_signature`（全局 LIMIT 200） | 动作降为 `merge`，不新建重复 atom | `Candidate.recommended_action` 改写 |
| 冲突检查 | `check_conflict` (`checks.py:492`) | `_shares_meaningful_overlap(a, b, min_overlap=3)` (`checks.py:629-635`) | 产生 `ConflictCandidate` 留人工队列，旧 atom 保持 active | 写 journal `conflict` |
| 实体消歧上限 | `_LLM_ENTITY_RESOLVE_CANDIDATES=20` (`checks.py:269`) | 候选数超过 20 | 截断送入 LLM 的候选集 | 不扩写 |
| 模式路由 | `runtime.py:614-751` | `incremental=True` 时排除已抽取 ID；每次最多 10000 条 raw | 增量只跑未抽取事件 | meta 游标推进 |

## 3. 实体状态机与合法迁移约束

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

- **不可违反的业务不变量**：`CandidateStatus` 六值定义于 `src/octop_memory/types.py:107-114`；`needs_review` 与 `conflict` 必须留人工队列，自动 fallback 只处理 7 天陈旧 `needs_review`（`src/octop_memory/pipeline/promotion/fallback.py:43-44`,`:94-160`）；`AtomCard` 追加式作废，旧行只置 `deprecated_at`（`src/octop_memory/types.py:209-212`）。
- 抽取游标只证明「候选抽取已提交」，不证明晋升/页面/Episode 阶段完成（`docs/agent/PROJECT_MAP.md:263-274`），失败后可经 `promote` 恢复待处理候选。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 同一事件重复投递 | `_event_key` 指纹 (`src/octop_memory/server/mcp.py:31-42`) 与已存 `_raw_key` 集合比对 (`mcp.py:369-382`) | 返回 `skipped_duplicates` 与 `accepted=0`，重试幂等 |
| 模型批次中途失败 | `failure_reason` 非空 (`src/octop_memory/application/runtime.py:667-670`) | 候选与游标都不提交，下次重跑本批输入，不逐批持久化半成品 |
| 候选/游标写失败 | `_persist_seen_ids(strict=True)` (`runtime.py:821-839`) | 两者在同一事务回滚，内存 seen 集不更新 |
| 下游超时或返回截断 | `LLMClientError` (`src/octop_memory/ports/llm/_protocol.py:87-92`) | 抽取器收敛为 `failure_reason`，不写残缺候选 |
| 晋升中途报错 | `promote_candidates` (`src/octop_memory/core.py:1460-1501`) | 事务内回滚该批写；冲突候选保留供人工复核 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 入向参数与权限入口：`src/octop_memory/server/mcp.py:270-446`、`src/octop_memory/service.py:223-291`。
  2. 下游字典拼装与返回解包：[LLM 网关契约](../integrations/downstream/llm-gateway.md) 与 `src/octop_memory/pipeline/extractor/parser.py:216-315`。
  3. 状态枚举与展示同步：`src/octop_memory/types.py:100-133`、`src/octop_memory/adapters/cli/candidate_cmd.py:304-341` 的 `candidate list`。
  4. 必跑流程闭环回归：`pytest tests/test_extractor.py tests/test_extract_session.py tests/test_promotion.py tests/test_extract_cursor_failure_retry.py`。
- 调整阈值常量：联动 [配置全集](../contracts/configuration.md) 默认值表与 [核心引擎组件](../architecture/core-engine.md) 第 3 节阈值表。
- 修改 `Candidate` 字段：联动 [L1/L2 领域模型](domain-models/atom-and-candidate.md) 与 `tests/test_candidate_schema.py`。
