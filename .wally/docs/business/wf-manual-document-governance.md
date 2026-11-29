---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/operations/retention.py, src/octop_memory/domain/retention.py, src/octop_memory/pipeline/recall/suppress.py, src/octop_memory/pipeline/lifecycle/dreaming.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/types.py]
symbols: [set_manual_review_scheduler, review_new_memory, reconcile_manual_documents, manual_document_review_status, audit_runtime_errors, manual_documents_revision, is_runtime_error, duplicates_manual_context, run_entity_dreaming, MANUAL_DOCUMENTS_META_KEY]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/wf-recall.md, architecture/async-job-worker.md]
---

# WF-03 · 用户文档优先治理与运行时错误隔离

USER.md / MEMORY.md 等宿主手工文档优先于自动抽取事实：本流程把当前文档与活跃 `AtomCard`（`src/octop_memory/types.py:200`）做语义比对，对高置信互斥事实用「软停用旧 atom + 建替换候选 + 记 journal」的原子动作，采纳仍由人工复核。另有 `audit_runtime_errors` 旁路处理线上合成的运行错误证据。`MemoryService.save()` 只登记非阻塞调度器，不同步执行治理（`src/octop_memory/service.py:123`）；宿主后台 worker 才调用同步的 `review_new_memory`（`:131`）。ADR-042 与 [认知边界](../operations/boundary.md) 记录其黑盒边界。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger A: 宿主显式 reconcile / 后台 worker
  -> MemoryService.reconcile_manual_documents (src/octop_memory/service.py:141)
     └─ MemoryRuntime.reconcile_manual_documents (src/octop_memory/application/runtime.py:140)
          ├─ [guard] documents 必须为 dict[str,str]，否则 ValueError("documents must map filenames to text")
          ├─ [guard] maxAtoms 必须正整数（默认 100），否则 ValueError (runtime.py:151-153)
          └─ operations.retention.reconcile_manual_documents (src/octop_memory/operations/retention.py:91)
               ├─ [snapshot] get_meta(MANUAL_DOCUMENTS_META_KEY) (retention.py:113)
               ├─ [revision] manual_documents_revision (src/octop_memory/domain/retention.py:21)
               ├─ [model] 语义比对最多 100 atom / 100000 文档字符，逐条置信度判定
               ├─ [conflict] 仅高置信互斥且引文/主体/范围有效 -> 软停用旧 atom + 建替换 Candidate + journal
               ├─ [freshness] is_current 回调或 meta 未变才允许应用 (retention.py:213)
               └─ [commit] set_meta(MANUAL_DOCUMENTS_META_KEY) 与 MANUAL_DOCUMENTS_RECALL_KEY (retention.py:353-355)

Trigger B: MemoryService.save() 之后（非聊天热路径）
  -> self._manual_review_scheduler() (src/octop_memory/service.py:123) 立即返回
     └─ [host worker] review_new_memory(max_atoms=20) (src/octop_memory/service.py:131)
          ├─ run_entity_dreaming (src/octop_memory/pipeline/lifecycle/dreaming.py:36) 实体归属审计
          └─ provider() 取当前文档 -> reconcile_manual_documents（同上）(src/octop_memory/application/runtime.py:173-200)

Trigger C: 只读状态 / Bridge
  -> manual_document_review_status (src/octop_memory/operations/retention.py:365) / Bridge dispatch (src/octop_memory/adapters/bridge/handlers.py:60-61)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 入参校验 | `MemoryRuntime.reconcile_manual_documents`（`src/octop_memory/application/runtime.py:140-153`） | `documents` 必须 `dict[str,str]`；`maxAtoms` 为正整数（默认 100） | 非法即 `ValueError`，不调模型 | 无写入 |
| 文档长度上限 | `reconcile_manual_documents`（`src/octop_memory/operations/retention.py:91`） | 总文档字符 ≤ `100000`、单次检查 ≤ `100` atom | 超限截断；部分检查可续跑 | 记录 `checked` / `uncertain` |
| 软停用门禁 | `retention.py:184-227` | 仅 `confidence ∈ {"high","uncertain"}` 且显式主体/范围/有效引文；`confidence == "uncertain"` 记为不确定（`:186-187`） | 高置信互斥才软停用旧 atom 并建替换候选；不确定/失败/无效不强制退役 | 旧 atom 保留或软停用，journal 留痕 |
| 模型批次失败 | `_defer_failed_batch`（`retention.py:72`） | 批次异常 / 不可用 | 延后重试；三次失败把这些事实标 `uncertain`，不退役 | 不改 active atom |
| 并发新鲜度 | `retention.py:213` | `get_meta(MANUAL_DOCUMENTS_META_KEY) != observed` 或 `is_current()` 为假 | 丢弃本次计划，不写回 | 无写入 |
| 状态只读 | `manual_document_review_status`（`retention.py:365`） | 无 `uncertain` 字典的旧记录 | 只计算待办，不变更；下次 reconcile 做一次有界重审并写新格式 | 无写入 |
| 召回去重 | `duplicates_manual_context`（`src/octop_memory/pipeline/recall/suppress.py:42`） | 实际会话 `manual_context` 与命中 atom 比较 | 抑制重复上下文与陈旧待重生成页 | 只读，不改治理记录 |
| 运行时错误隔离 | `is_runtime_error`（`src/octop_memory/domain/retention.py:33`）、`audit_runtime_errors`（`src/octop_memory/operations/retention.py:445`） | 仅结构化 `payload.octop_runtime_error=true`；`apply=False` 默认预览 | `apply=True` 且证据全为错误才退役自动 atom / 拒绝未决候选；缺失或混合 provenance 只返回 `review_atom_ids` / `review_candidate_ids` | 人工保存/审批/编辑受 provenance 保护 |
| 实体梦境审计 | `run_entity_dreaming`（`src/octop_memory/pipeline/lifecycle/dreaming.py:36`） | 游标有界单批 `limit=20` | 记 `entity_review` journal 行；名称证据不能改归属 | 仅 journal |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> unchecked: 新事实或文档版本变化
    unchecked --> compared: 语义检查完成并写入 checked 哈希
    compared --> conflict_candidate: 高置信互斥且引文有效
    conflict_candidate --> adopted: 人工采纳替换候选为确认事实
    compared --> uncertain: 模型不确定、无效或三次失败
    uncertain --> compared: 后续有界重审
    conflict_candidate --> rejected: 人工拒绝或版本过期
    adopted --> active: 旧 atom 软停用，新事实生效
```

- **不可违反的业务不变量**：只有「高置信 + 互斥 + 显式主体/范围 + 有效引文」才能原子软停用旧事实（`src/octop_memory/operations/retention.py:184-227`）；不确定或模型失败绝不强制退役（`docs/agent/KNOWN_RISKS.md:25-31`）；治理输入 `manual_documents` 与召回去重输入 `manual_context` 必须区分，治理不刷新聊天上下文（`src/octop_memory/pipeline/recall/suppress.py:42`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 文档在比对期间被改 | `is_current()` 假或 `MANUAL_DOCUMENTS_META_KEY` 已变（`src/octop_memory/operations/retention.py:213`） | 丢弃计划，不写回；下一轮以新版本重跑 |
| 模型批次不可用 | `_defer_failed_batch`（`:72`） | 延后；连续三次把事实置 `uncertain`，不退役旧 atom |
| 旧格式审计记录 | 无 `uncertain` 字典（`retention.py:120` / `:375`） | 状态只读只算待办，下次 reconcile 做保守重审并写可续跑新格式 |
| 混合/缺失 provenance 的运行错误 | `audit_runtime_errors`（`:445`） | 只产出只读 `review_*_ids`，不改记录、不自动停用 |
| 采纳过期版本候选 | `manual_documents/v1` 版本比对 | 拒绝并要求对新版本重新 reconcile（`docs/agent/KNOWN_RISKS.md:29-31`） |
| 后台实体审计异常 | `REPORTABLE_ERRORS`（`src/octop_memory/application/runtime.py:173-200`） | 记 warning 后继续或返回 `{"status":"unavailable"}`，不阻断保存 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 入向入口：`src/octop_memory/service.py:123-158`、`src/octop_memory/application/runtime.py:140-200` 与 Bridge dispatch（`src/octop_memory/adapters/bridge/handlers.py:60-61`）。
  2. 治理核心：`src/octop_memory/operations/retention.py:91-410` 与 `src/octop_memory/domain/retention.py:17-40` 的 meta 键；两类键 `manual_documents/v1` 与 `manual_documents/recall/v1` 必须同步写（`retention.py:353-355`）。
  3. 召回侧去重：`src/octop_memory/pipeline/recall/suppress.py:42` 及 [WF-02 召回](wf-recall.md)。
  4. 后台调度：`src/octop_memory/pipeline/lifecycle/dreaming.py:36` 与 [后台任务](../architecture/async-job-worker.md)；宿主升级需支持 `review_new_memory`（1.0.3 起）。
  5. 必跑闭环回归单测：`pytest tests/test_manual_documents.py tests/test_runtime_error_retention.py tests/test_recall_diversify_suppress.py tests/test_bridge_extract.py`。
