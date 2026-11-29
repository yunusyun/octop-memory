---
kind: domain-model
scope: raw-event-episode-journal
status: draft
origin: generated
source_paths: [src/octop_memory/types.py, src/octop_memory/core.py, src/octop_memory/pipeline/episode/__init__.py, src/octop_memory/pipeline/episode/digest.py, src/octop_memory/application/runtime.py, src/octop_memory/storage/backends/sqlite.py, src/octop_memory/operations/migration/import_.py]
symbols: [RawEvent, RawEventType, Episode, EpisodeEmotion, DigestRecord, DigestPeriod, JournalEntry, JournalAction, add_raw_batch, extract_episodes_for_session, generate_digest, append_journal, _serialize_events_for_prompt]
upstream: [business/domain-models/index.md]
downstream: [business/wf-capture-extract-promote.md]
---

# L0 原始事件、L2.5 情景与 L4 审计日志模型

`RawEvent`（L0）是不可变的证据源，全部事实都保留回指它的 ID；`Episode`（L2.5）是与事实管线并行抽取的情景/情绪日记，永不自动晋升为实体；`DigestRecord` 是其日/周/月汇总；`JournalEntry`（L4）是追加式的业务决策与生命周期审计，**不是每条 SQL 变更的镜像**，也不参与召回。写入方为捕获策略、Episode 抽取器与全部业务变更；读取方为抽取器、raw 搜索、digest 与排障工具。分层关系见 [模型总览](index.md)，捕获链见 [WF-01](../wf-capture-extract-promote.md)。

## 1. 实体与存储关系图

```mermaid
classDiagram
    class RawEvent {
        +str id
        +str host
        +str session_id
        +str event_type
        +str content
        +dict payload
    }
    class Episode {
        +str id
        +list~str~ raw_event_ids
        +str summary
        +str verbatim_quote
        +str emotion
        +int intensity
        +list~str~ topics
    }
    class DigestRecord {
        +str period_kind
        +str period_key
        +str markdown
        +list~str~ episode_ids
    }
    class JournalEntry {
        +str id
        +str action
        +str actor
        +str target_atom_id
        +dict before
        +dict after
    }
    RawEvent "1" --> "*" Episode : parallel extraction
    Episode "1" --> "*" DigestRecord : aggregated
    JournalEntry --> RawEvent : audits writes
```

> `RawEvent` 插入后不可变，纠正靠追加新事件（`src/octop_memory/types.py:63-65`）；`Episode` 与 `Candidate` 在**同一次** `extract` 调用里用不同 prompt 并行抽取，但 Episode 永不进入 atom 管线（`src/octop_memory/types.py:377-381`）；journal 的 `before`/`after` 以 JSON 存相关字段供 diff（`src/octop_memory/types.py:502-503`）。

## 2. 精确字段字典（Exact Schema Dictionary）

### 2.1 `RawEvent`（`src/octop_memory/types.py:58-92`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `id` | `str` | 必填 | 插件生成的稳定 UUID，非宿主提供 | `src/octop_memory/types.py:68`,`:84` |
| `host` | `str` | 必填 | `openclaw|hermes|ace|manual` 等宿主标签 | `src/octop_memory/types.py:69`,`:85` |
| `session_id` / `thread_id` / `user` | `str|None` | `None` | 宿主上下文，Hermes 只给 `session_id`，OpenClaw 两者不同值 | `src/octop_memory/types.py:70-74`,`:86-88` |
| `timestamp` | `datetime` | 必填 | 宿主提供则用之，否则捕获时本地钟；感知 UTC | `src/octop_memory/types.py:75-76`,`:89` |
| `event_type` | `RawEventType` | 必填 | 9 值枚举，见 [模型总览](index.md) 第 4 节 | `src/octop_memory/types.py:44-54`,`:90` |
| `content` | `str` | 必填 | 原始存档正文；raw 搜索索引时剥离序列化图片块 | `src/octop_memory/types.py:78-79`,`:91` |
| `payload` | `dict` | `{}` | 任意结构化字段（role/tool_name/target_file/token_usage…），**不进 FTS** | `src/octop_memory/types.py:80-81`,`:92` |

### 2.2 `Episode`（`src/octop_memory/types.py:365-419`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `id` / `raw_event_ids` | `str` / `list[str]` | 必填 | 情景 ID + 来源事件链 | `src/octop_memory/types.py:406-407` |
| `occurred_at` | `datetime` | 必填 | 事件发生时间，缺省回落来源 raw 时间戳 | `src/octop_memory/types.py:384-385`,`:408` |
| `summary` | `str` | 必填 | ≤120 字符第三人称中性摘要，用于召回片段 | `src/octop_memory/types.py:386-388`,`:409` |
| `verbatim_quote` / `quote_event_id` | `str` | 必填 | ≤200 字符直接引用，保留原语气与情绪 | `src/octop_memory/types.py:389-390`,`:410-411` |
| `emotion` | `EpisodeEmotion` | 必填 | 10 值集合，`neutral` 为兜底 | `src/octop_memory/types.py:350-361`,`:391-392`,`:412` |
| `intensity` | `int` | 必填 | 1–5 情绪强度，1 轻微、5 压倒性 | `src/octop_memory/types.py:393-394`,`:413` |
| `people` / `topics` | `list[str]` | 必填 | 人物名是自由 token 不链实体 ID；topics 为短标签 | `src/octop_memory/types.py:395-399`,`:414-415` |
| `extractor_version` / `created_at` | `str` / `datetime` | 必填 | 抽取器版本与创建时间 | `src/octop_memory/types.py:416-417` |
| `session_id` / `digest_ids` | `str|None` / `list[str]` | `None` / `[]` | 已被哪些周/月 digest 消费，首次覆盖前为空 | `src/octop_memory/types.py:401-403`,`:418-419` |

### 2.3 `DigestRecord`（`src/octop_memory/types.py:426-463`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `id` / `period_kind` / `period_key` | `str` / `DigestPeriod` / `str` | 必填 | `daily|weekly|monthly`；周期键 `2026-06-26` / `2026-W26` / `2026-06`，按 period_kind 唯一 | `src/octop_memory/types.py:422`,`:443-444`,`:454-456` |
| `period_start` / `period_end` | `datetime` | 必填 | 半开区间 `[start, end)`，写时烘焙用户本地 UTC 偏移 | `src/octop_memory/types.py:445-447`,`:457-458` |
| `markdown` | `str` | 必填 | 可直接落盘的完整正文 | `src/octop_memory/types.py:448`,`:459` |
| `episode_ids` / `llm_version` | `list[str]` / `str` | 必填 | 复现/增量重算用 + 摘要 prompt 版本戳 | `src/octop_memory/types.py:449-451`,`:460-461` |
| `created_at` / `updated_at` | `datetime` | 必填 | 时间戳 | `src/octop_memory/types.py:462-463` |

### 2.4 `JournalEntry`（`src/octop_memory/types.py:496-520`）

| 字段 | 类型 | 必填 / 默认值 | 约束 | 源码锚点 |
|---|---|---|---|---|
| `id` / `timestamp` | `str` / `datetime` | 必填 | 追加式审计 ID 与时间 | `src/octop_memory/types.py:511-512` |
| `action` | `JournalAction` | 必填 | 21 值集合，含 `page_regen`/`page_regen_failed`/`entity_review`/`migration_in` | `src/octop_memory/types.py:471-492`,`:513` |
| `actor` | `DecidedBy` | 必填 | `auto|user|rule|portable` | `src/octop_memory/types.py:514` |
| `target_entity_id` / `target_atom_id` / `target_candidate_id` | `str|None` | `None` | 三类目标 ID 可空 | `src/octop_memory/types.py:515-517` |
| `before` / `after` | `dict|None` | `None` | 相关字段 JSON diff | `src/octop_memory/types.py:502-503`,`:518-519` |
| `note` | `str` | `""` | 补充说明 | `src/octop_memory/types.py:520` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名或路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `{ns}_raw_events` + FTS | 表前缀 / namespace 键 | `Memory.add_raw_batch` (`src/octop_memory/core.py:341-349`)、`Runtime.capture` (`src/octop_memory/application/runtime.py:404`) | `_serialize_events_for_prompt` (`src/octop_memory/pipeline/extractor/__init__.py:86`)、`Memory.search_raw` (`core.py:388`) | 插入后不可变；`time`/`session`/`thread`/`host`/`type` 索引 (`src/octop_memory/storage/backends/sqlite.py:218-239`) |
| `{ns}_episodes` | 同上 | `extract_episodes_for_session` (`src/octop_memory/pipeline/episode/__init__.py:345`) → `add_episodes` (`core.py:1503`) | `search_episodes` (`core.py:1531`)、`_gather_episodes` (`src/octop_memory/pipeline/recall/multi_source.py:455`) | `occurred`/`session`/`emotion` 索引 (`sqlite.py:363-385`) |
| `{ns}_digests` | 同上 | `generate_digest` (`src/octop_memory/pipeline/episode/digest.py:358`) → `upsert_digest` (`core.py:1543`) | `get_digest` (`core.py:1546`)、`journal` CLI | `(period_kind, period_key)` 唯一 (`sqlite.py:387-404`) |
| `{ns}_journal` | 同上 | `append_journal` (`src/octop_memory/core.py:1286`) 由全部业务变更调用 | `list_journal` (`core.py:1435`)、`recent_journal` (`src/octop_memory/application/dashboard_data.py:1185`) | 追加式；`time`/`action`/三类 target 索引 (`sqlite.py:406-432`) |
| `workspace/journals/{key}.md` | 磁盘文件 | `generate_digest` 的 `output_dir` 分支 (`src/octop_memory/service.py:312-315`) | 用户直接阅读编辑 | daily 文件放 `daily/` 子目录 |

## 4. 业务约束与降级语义

| 约束 | 精确规则 | 源码锚点 |
|---|---|---|
| 原始事件不可变 | 纠正靠追加，绝不 `UPDATE` 旧行 | `src/octop_memory/types.py:63-65` |
| 运行时错误隔离 | 结构化 provenance `payload.octop_runtime_error=true` 才排除，不靠关键词；显式保存受保护 | `docs/agent/PROJECT_MAP.md:298-310` |
| Episode 非致命 | 与候选同批输入但独立 prompt，失败记为 enrich 失败，不阻断候选提交 | `src/octop_memory/types.py:377-381`、`src/octop_memory/application/runtime.py:735-744` |
| 摘要周期 | daily 是主聚合，weekly/monthly 汇总已有 daily digest，无 daily 时回落 episodes | `src/octop_memory/types.py:437-440`,`src/octop_memory/service.py:305-310` |
| 日志保留 | 管道/心跳类动作（`extract_run`、`gc_*`、`page_regen*`）短期保留；最新抽取 pass 只写 `last_extract_run` meta，旧行被 GC | `src/octop_memory/types.py:505-508`、`src/octop_memory/pipeline/lifecycle/gc.py:52` |
| journal 不参与召回 | 明确是调试/重放工具，不是召回源 | `src/octop_memory/types.py:499` |

## 5. 字段增删改共变耦合与修改清单（Schema Change Playbook）

新增或重命名字段必须同步更新：`src/octop_memory/types.py:44-92`,`:350-520` 的 dataclass 与枚举 → `src/octop_memory/storage/backends/sqlite.py:218-239`,`:363-432` 的建表与 `postgres.py` 对应列 → `src/octop_memory/pipeline/episode/__init__.py:258-345` 的 `_coerce_episode` → `src/octop_memory/pipeline/episode/digest.py:358` 的序列化 → `src/octop_memory/operations/migration/import_.py:123-250` 的 `_build_raw_event`/`_build_episode`/`_build_journal` → `src/octop_memory/application/dashboard_data.py` 的 `recent_journal` 出参 → `tests/test_episode.py tests/test_backend_parity.py`。新增 `JournalAction` 字面量还需联动 [异步与生命周期组件](../../architecture/async-job-worker.md) 的 Job Registry 与 [错误码字典](../../contracts/error-codes.md) 的审计信号表。
