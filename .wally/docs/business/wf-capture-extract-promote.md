---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/application/runtime.py, src/octop_memory/core.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/promotion/__init__.py, src/octop_memory/pipeline/promotion/checks.py, src/octop_memory/pipeline/page/trigger.py, src/octop_memory/pipeline/episode/__init__.py, src/octop_memory/types.py, src/octop_memory/application/config.py]
symbols: [memory_capture, MemoryRuntime.capture, MemoryRuntime.extract, _extract_impl, memory_extract, CandidateExtractor.extract, PromotionWorker.promote, _promote_one, check_value, mark_entity_dirty_after_promote, RawEvent, Candidate, AtomCard]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/index.md, integrations/downstream/openai-compat-llm.md]
---

# WF-01 · 会话捕获 → 候选抽取 → 晋升为规范化事实

这是全仓主干写链路：宿主把会话事件交给 `memory_capture` / Bridge `capture`，落为 L0 `RawEvent`；抽取器把批量事件转成 L1 `Candidate`；五检晋升后成为 L2 `AtomCard` 并触发 L3 脏页。同步执行，产物落 SQLite/PostgreSQL，下游事实链与页面异步重生成。显式 `Memory.store()` 是无模型旁路，直接创建 RawEvent/Candidate/AtomCard 与叶子引用（`README.md:213`）。入向契约见 [MCP 工具页](../contracts/api/mcp-tools.md)，字段变形见 [参数组装映射](../integrations/topology-and-mapping.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: MCP memory_capture / Bridge capture
  -> src/octop_memory/server/mcp.py:270 memory_capture(events, content, assistant, extract, ...)
  ├─ [Step 1: scope] _require("write") (src/octop_memory/server/mcp.py:284) -> 缺失抛 PermissionError
  ├─ [Step 2: guard] events > 200 -> ValueError("[batch_too_large] ... limit=200") (src/octop_memory/server/mcp.py:313-314)
  ├─ [Step 3: normalize] 逐事件组装 event{event_type,content,payload,timestamp_iso} (src/octop_memory/server/mcp.py:340-360)
  │    └─ [dedup] _event_key (src/octop_memory/server/mcp.py:31) + octop_event_key 注入 (:365)
  ├─ [Step 4: capture] runtime.capture({session_id,thread_id,user,host,events,evidence_for_turn}) (src/octop_memory/server/mcp.py:394-403)
  │    └─ src/octop_memory/application/runtime.py:404 MemoryRuntime.capture -> Memory.add_raw_batch (src/octop_memory/core.py:341)
  ├─ [Step 5: extract, if extract=True] runtime.extract({session_id, promote:false}) (src/octop_memory/server/mcp.py:404-406)
  │    └─ src/octop_memory/application/runtime.py:529 MemoryRuntime.extract -> _extract_impl (:614)
  │         ├─ [batch] _chunk_events 100 事件/20000 字符 (src/octop_memory/pipeline/extractor/__init__.py:106)
  │         ├─ [model] CandidateExtractor.extract -> call_llm (src/octop_memory/pipeline/extractor/__init__.py:202 / :276)
  │         └─ [commit] 候选+extracted_ids/v1/<session> 游标单事务 (src/octop_memory/application/runtime.py:821)
  ├─ [Step 6: promote] MemoryRuntime.promote (src/octop_memory/application/runtime.py:752) / memory_promote (server/mcp.py:497)
  │    └─ PromotionWorker.promote -> _promote_one (src/octop_memory/pipeline/promotion/__init__.py:140 / :194)
  │         └─ 五检 check_value→check_evidence→check_entity→check_duplicate→check_conflict (src/octop_memory/pipeline/promotion/checks.py:182-492)
  ├─ [Step 7: side chain] mark_entity_dirty_after_promote (src/octop_memory/pipeline/page/trigger.py:26) -> 页重生成
  └─ [Step 8: return] {marker, recorded, session_id, accepted, skipped_duplicates, skipped} (src/octop_memory/server/mcp.py:432-444)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 权限准入 | `_require`（`src/octop_memory/server/mcp.py:60`） | `scope not in _current_scopes.get()` | 抛 `PermissionError("token is missing required scope ...")` | 无写入 |
| 批量上限 | `memory_capture`（`:313-314`） | `len(events) > 200` | 抛 `ValueError("[batch_too_large] events=N limit=200; send smaller batches")` | 无写入 |
| 空内容 | `:337-339` / `:321-322` | `content`/`assistant` 均空，或事件 `content` 非 `str`/空白 | 跳过该条；全空抛 `ValueError("content and assistant are both empty; nothing to record")` | 无写入 |
| dry_run | `:323-330` | `dry_run=True` | 返回 `{"marker":"[octop memory capture]","recorded":false,"dry_run":true,"events":payload}`，不落库 | 无写入 |
| Codex 复核收据 | `:287-308` | `completed_review_turn` 非空且 `source!="codex"` 或带 `extract`/`content` 等 | 抛 `ValueError("A Codex review receipt requires only a session, completed turn and extract=false")` | 合法时 `finish_codex_review` 记完成（`:304-306`） |
| 事件去重 | `_event_key`（`:31-42`） | `src_key` 优先；否则 `sha256(event_type+content+timestamp_iso)` | 重复 key 跳过；与库内 `octop_event_key` 比对判 `skipped_duplicates`（`:369-383`） | 全重复返回 `accepted=0` + 幂等说明 |
| 抽取失败 | `CandidateExtractor.extract`（`src/octop_memory/pipeline/extractor/__init__.py:250`） | `result.failure_reason is not None` | 整轮停止，候选/游标都不提交；`cap_warning` 单独上报 | 不推进 `extracted_ids` 游标 |
| 晋升价值检 | `check_value`（`src/octop_memory/pipeline/promotion/checks.py:182`） | 断言空/过短/纯否定（`_has_negation` `:62`） | `dropped` | 候选状态更新 |
| 晋升证据检 | `check_evidence`（`:209`） | `EvidenceLookup.get_raw` 取不到引用事件 | `needs_review` / `dropped` | 候选状态更新 |
| 晋升冲突检 | `check_conflict`（`:492`） | `_shares_meaningful_overlap(a,b,min_overlap=3)`（`:629`） | `conflicts` 生成 `ConflictCandidate`，等人工复核 | 不自动覆盖旧事实 |
| 晋升配置 | `DEFAULT_EXTRACTION_CFG`（`src/octop_memory/application/config.py:48-68`） | `promote=true`、`regen_pages=true`、`page_regen_limit=5`、`max_candidates=20` | 显式 extract 参数可覆盖两个开关 | 决定后续阶段是否执行 |
| Episode 旁路 | `EpisodeExtractor`（`src/octop_memory/pipeline/episode/__init__.py:64`） | 失败只置 `failure_reason`（`:166`） | 非致命，不阻断主链 | 无 L0/L1/L2 回退 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> raw_captured: capture 落 L0 RawEvent
    raw_captured --> candidate_pending: extract 成功提交 L1 Candidate
    raw_captured --> extract_failed: failure_reason 且游标不推进
    extract_failed --> raw_captured: 宿主重试 extract
    candidate_pending --> atom_promoted: 五检通过 build_atom_from_candidate
    candidate_pending --> merged: 重复检命中已有 atom
    candidate_pending --> conflicts: 冲突检命中
    candidate_pending --> needs_review: 歧义升级模型或证据不足
    candidate_pending --> dropped: 价值/证据检拒绝
    atom_promoted --> page_dirty: mark_entity_dirty_after_promote
```

- **不可违反的业务不变量**：候选与 `extracted_ids/v1/<session>` 游标必须在一个后端事务内提交，模型批次失败不得推进游标（`src/octop_memory/application/runtime.py:821`）；更正事实只能追加后继并停用旧 atom，不得原地覆写断言（`src/octop_memory/core.py:715` `supersede_atom`）；`RawEvent` 为追加式证据，模型改写不替换原文（`src/octop_memory/types.py:58`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 同一会话重复投递 | `octop_event_key` 与库内 `known` 集合比对（`src/octop_memory/server/mcp.py:369-382`） | 只写 `fresh` 子集，返回 `skipped_duplicates` 与幂等说明，不重复落库 |
| 候选/游标写失败 | 单事务包裹（`src/octop_memory/application/runtime.py:821`） | 二者一起回滚；内存 seen 集合不更新，后续重试重跑本轮输入 |
| 模型批次失败 | `result.failure_reason is not None`（`src/octop_memory/pipeline/extractor/__init__.py:250`） | 首轮即停，不逐批持久化成功结果；`cap_warning` 单独记录 |
| 页条件写回陈旧 | 条件 UPDATE 比对 `mutation_version`（`src/octop_memory/pipeline/page/regenerator.py:150`） | 返回 `stale_snapshot`，保留旧正文与失败计数，不回退无条件 upsert |
| 运行时错误证据 | `payload.octop_runtime_error=true` 结构化标记（`docs/agent/KNOWN_RISKS.md:35-38`） | 在线 capture/extract/promote 与 raw 兜底均排除；仅 `audit_runtime_errors` 可预览退役，人工保存受 provenance 保护 |
| 后端驱动异常 | `REPORTABLE_ERRORS`（`src/octop_memory/storage/driver_errors.py:38`） | 在边界内降级为 `failure_reason` / JSON-RPC 错误，不使用宽泛 `except Exception` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 入向参数与权限入口：`src/octop_memory/server/mcp.py:270-282` 与 [MCP 工具契约](../contracts/api/mcp-tools.md)。
  2. 抽取/晋升规则：`src/octop_memory/pipeline/extractor/__init__.py:158`、`src/octop_memory/pipeline/promotion/checks.py:182-643`；契约见 [LLM 网关](../integrations/downstream/openai-compat-llm.md)。
  3. 状态枚举与展示同步：`src/octop_memory/types.py:152`（`Candidate.status`）、`src/octop_memory/application/dashboard_data.py:188` 与 Dashboard 页签。
  4. 脏页链：`src/octop_memory/pipeline/page/trigger.py:26` 与 [后台任务](../architecture/async-job-worker.md)。
  5. 必跑闭环回归单测：`pytest tests/test_extract_session.py tests/test_extract_cursor_persistence.py tests/test_extract_cursor_failure_retry.py tests/test_promotion.py tests/test_bridge_extract.py tests/test_server.py`。
