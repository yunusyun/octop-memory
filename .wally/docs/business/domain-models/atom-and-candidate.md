---
kind: domain-model
scope: atom-and-candidate
status: draft
origin: generated
source_paths: [src/octop_memory/types.py, src/octop_memory/core.py, src/octop_memory/pipeline/extractor/parser.py, src/octop_memory/pipeline/promotion/checks.py, src/octop_memory/pipeline/promotion/__init__.py, src/octop_memory/pipeline/promotion/fallback.py, src/octop_memory/storage/backends/sqlite.py, src/octop_memory/operations/migration/import_.py]
symbols: [Candidate, CodexFact, AtomCard, CandidateType, CandidateStatus, RecommendedAction, build_atom_from_candidate, check_duplicate, check_conflict, add_candidates, create_atom, find_atom_by_signature, _build_candidate, _build_atom]
upstream: [business/domain-models/index.md]
downstream: [architecture/core-engine.md]
---

# L1 候选与 L2 事实卡模型（Candidate / CodexFact / AtomCard）

`Candidate`（L1）是模型或手工构造、等待晋升的待审事实，`AtomCard`（L2）是唯一权威的规范化事实；`CodexFact` 是 Codex 复核通道的内存输入结构。三者共同承载「证据引用 → 断言 → 晋升判定」链，写入方为抽取器/晋升 Worker/手工保存，读取方为召回与页面再生成。分层关系见 [模型总览](index.md)，晋升流程见 [WF-01](../wf-capture-extract-promote.md)。

## 1. 实体与存储关系图

```mermaid
classDiagram
    class Candidate {
        +str id
        +list~str~ raw_event_ids
        +str assertion
        +str verbatim_quote
        +str status
        +str recommended_action
    }
    class AtomCard {
        +str id
        +str entity_id
        +str candidate_id
        +list~str~ raw_event_ids
        +str assertion
        +str superseded_by
    }
    class CodexFact {
        +str event_id
        +str assertion
        +str quote
        +str relation
    }
    Candidate --> AtomCard : builds
    CodexFact --> Candidate : proposes
```

> `Candidate.id` 与 `target_entity_id` 由 Worker 分配而非 LLM（`src/octop_memory/types.py:167-168`）；`AtomCard` 通过 `candidate_id` 与 `raw_event_ids` 双向可追溯（`src/octop_memory/types.py:217-218`）；`CodexFact` 为 `@dataclass(frozen=True)`（`src/octop_memory/types.py:136`）。

## 2. 精确字段字典（Exact Schema Dictionary）

### 2.1 `Candidate`（`src/octop_memory/types.py:152-191`）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `id` | `str` | 必填（Worker 生成） | 确定性 ID，禁止 LLM 幻觉实体引用 | `src/octop_memory/types.py:171` |
| `raw_event_ids` | `list[str]` | 必填 | 指向 L0 证据事件 | `src/octop_memory/types.py:172` |
| `candidate_type` | `CandidateType` | 必填 | `Fact|Decision|Task|Preference|ConflictCandidate` | `src/octop_memory/types.py:100-106`,`:173` |
| `status` | `CandidateStatus` | `pending` 起 | `pending|promoted|rejected|needs_review|conflict|extractor_failed` | `src/octop_memory/types.py:107-114`,`:174` |
| `title` / `assertion` | `str` | 必填 | `importance=="high"` 时 `assertion` 必须等于 `verbatim_quote`（反稀释） | `src/octop_memory/types.py:175-176`,`src/octop_memory/pipeline/extractor/parser.py:187-215` |
| `verbatim_quote` / `quote_event_id` | `str` | 必填 | 逐字引用 ≤200 字符 + 来源事件 ID | `src/octop_memory/types.py:177-178` |
| `subject_name` / `subject_entity_type` | `str` / `EntityType` | 必填 | 主体名与实体类型 | `src/octop_memory/types.py:179-180` |
| `target_entity_id` | `str|None` | `None` | 由 Worker 解析实体后回填 | `src/octop_memory/types.py:181` |
| `confidence` / `importance` | `low|medium|high` | 必填 | 参与重排加权与反稀释 | `src/octop_memory/types.py:182-183` |
| `recommended_action` | `RecommendedAction` | 必填 | `promote|merge|update|reject|conflict|needs_review` | `src/octop_memory/types.py:125-132`,`:184` |
| `promotion_reason` / `extractor_version` | `str` | 必填 | 抽取器版本 `v2.6` 写入 | `src/octop_memory/types.py:185-186` |
| `created_at` | `datetime` | 必填 | 感知 UTC | `src/octop_memory/types.py:187` |
| `decided_at` / `decided_by` | `datetime|None` / `DecidedBy|None` | `None` | `auto|user|rule|portable` | `src/octop_memory/types.py:188-189` |
| `session_id` / `payload` | `str|None` / `dict` | `None` / `{}` | `payload` 不进 FTS | `src/octop_memory/types.py:190-191` |

### 2.2 `CodexFact`（`src/octop_memory/types.py:137-148`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `event_id` / `kind` | `str` / `Preference|Decision|Fact` | 必填 | 用户证据事件 ID + 事实类型 | `src/octop_memory/types.py:140-141` |
| `assertion` / `quote` | `str` | 必填 | 一条独立断言 + 精确引用，quote 上限由 `memory_propose` 的 `Field(max_length=200)` 约束 | `src/octop_memory/types.py:142-143`,`src/octop_memory/server/mcp.py:165-168` |
| `scope` / `aspect` / `value` | `str` | `""` | 可选限定与取值 | `src/octop_memory/types.py:144-146` |
| `relation` | `new|repeat|change|conflict` | `"new"` | 决定合并/取代/冲突语义 | `src/octop_memory/types.py:147` |
| `target_id` | `str|None` | `None` | 变更目标 atom/candidate ID | `src/octop_memory/types.py:148` |

### 2.3 `AtomCard`（`src/octop_memory/types.py:200-228`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `id` / `entity_id` / `candidate_id` | `str` | 必填 | 事实 ID、所属实体、来源候选 | `src/octop_memory/types.py:215-217` |
| `raw_event_ids` | `list[str]` | 必填 | 原始证据链，召回结果可回溯引用 | `src/octop_memory/types.py:218` |
| `assertion` / `verbatim_quote` / `quote_event_id` | `str` | 必填 | 规范化断言 + 逐字引用 | `src/octop_memory/types.py:219-221` |
| `search_terms` | `list[str]` | 必填 | 抽取器可选 `search_phrases` 有界复制，替换断言时丢弃旧短语 | `src/octop_memory/types.py:222`,`docs/agent/PROJECT_MAP.md:330-332` |
| `occurred_at` / `created_at` | `datetime` | 必填 | 事件时间与创建时间，感知 UTC | `src/octop_memory/types.py:223`,`:226` |
| `confidence` / `importance` | `low|medium|high` | 必填 | 参与 `rerank` 五因子加权 | `src/octop_memory/types.py:224-225` |
| `superseded_by` | `str|None` | `None` | 更新时指向后继 atom | `src/octop_memory/types.py:227` |
| `deprecated_at` | `datetime|None` | `None` | 非空即被召回默认过滤（追加式作废） | `src/octop_memory/types.py:228`,`:209-212` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名或路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `{ns}_candidates` + FTS | SQLite 表前缀 / PG namespace 键 | `Memory.add_candidates` (`src/octop_memory/core.py:404-415`)、`parse_extractor_output` (`parser.py:315`) | `PromotionWorker` (`src/octop_memory/pipeline/promotion/__init__.py:115`)、`memory_candidates` (`src/octop_memory/server/mcp.py:546`) | 与 meta 游标同事务提交；`status`/`session`/`target_entity` 有索引 (`src/octop_memory/storage/backends/sqlite.py:241-272`) |
| `{ns}_atoms` | 同上 | `build_atom_from_candidate` (`src/octop_memory/pipeline/promotion/checks.py:643-655`) → `Memory.add_atom` (`core.py:685-688`) | `_gather_atoms` (`src/octop_memory/pipeline/recall/multi_source.py:253`)、`list_atoms` (`core.py:692`) | 追加式，`deprecated_at` 过滤；`entity`/`importance`/`superseded` 索引 (`sqlite.py:274-298`) |
| `{ns}_memory_fts` / `{ns}_candidates_fts` | FTS5 虚表 | 触发器/后端维护 | 词法召回 | `src/octop_memory/storage/backends/sqlite.py:438-454` |
| JSONL / `.hmpkg` | 磁盘文件 | `export_namespace` (`src/octop_memory/operations/migration/export.py:249`) | `_build_candidate` / `_build_atom` (`src/octop_memory/operations/migration/import_.py:137`,`:163`) | 逐行重建，坏行带行号报错 |

## 4. 状态迁移与业务约束

| 约束 | 精确规则 | 源码锚点 |
|---|---|---|
| 反稀释 | `importance=="high"` → `assertion == verbatim_quote`，抽取器禁止改写；否定词 `不/先/暂/not/won't` 必须保留 | `src/octop_memory/types.py:160-165`,`src/octop_memory/pipeline/extractor/parser.py:187-215` |
| 重复判定 | `_assertion_signature` 指纹命中 `find_atom_by_signature`（全局 LIMIT 200）→ 动作降为 `merge` | `src/octop_memory/pipeline/promotion/checks.py:399-410` |
| 冲突判定 | `_shares_meaningful_overlap(a,b,min_overlap=3)` 才视为冲突，旧 atom 保持 active | `src/octop_memory/pipeline/promotion/checks.py:629-635`,`:492` |
| 自动兜底 | 7 天陈旧 `needs_review` 自动晋升且 confidence 降为 `low`；重复拒绝 2 次重升级 | `src/octop_memory/pipeline/promotion/fallback.py:43-44`,`:94-160`,`:162-167` |
| 追加式作废 | 事实更新创建新 atom，旧行仅置 `superseded_by`/`deprecated_at`，不物理删除 | `src/octop_memory/types.py:209-212`,`src/octop_memory/core.py:715-729` |

## 5. 字段增删改共变耦合与修改清单（Schema Change Playbook）

新增或重命名字段时必须同步更新：`src/octop_memory/types.py:137-228` 的 dataclass → `src/octop_memory/storage/backends/sqlite.py:241-298` 的建表与 `postgres.py` 对应列 → `src/octop_memory/pipeline/extractor/parser.py:216-315` 的 `_map_candidate_dict` → `src/octop_memory/pipeline/promotion/checks.py:643-655` 的 `build_atom_from_candidate` → `src/octop_memory/operations/migration/import_.py:137-181` 的重建函数 → `src/octop_memory/server/mcp.py:546-572` 的候选出参 DTO → 单测夹具与 `tests/test_candidate_schema.py tests/test_backend_parity.py`。修改 `CandidateStatus` 枚举还需联动 [错误码字典](../../contracts/error-codes.md) 与 [异步与生命周期组件](../../architecture/async-job-worker.md) 的状态机。
