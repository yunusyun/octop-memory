---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop_memory/types.py, src/octop_memory/application/config.py, src/octop_memory/application/runtime.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/domain/retention.py, docs/agent/GLOSSARY.md]
symbols: [MemoryNode, RawEvent, Candidate, AtomCard, Entity, EntityPage, Episode, JournalEntry, MemoryRuntimeConfig, DEFAULT_RECALL_CFG, recall_for_prompt]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md]
---

# 领域术语与代码符号精确映射表

本页把需求话术、宿主界面文案与底层 Python 类名、枚举字面量、字典键一一对齐，供 Agent 将「记住这个偏好」「查一下那个项目」翻译成可直接 `Read` 的源码符号。工程侧的权威术语清单位于 `docs/agent/GLOSSARY.md:5-33`，本表补齐其代码锚点；数据模型全貌见 [领域与数据模型总览](../business/domain-models/index.md)，分层位置见 [系统技术架构](system-architecture.md)。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/界面常见叫法（含别名） | 精确技术与业务定义 | 源码类 / 表 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 记忆、事实、断言 | 唯一权威的规范化事实记录，追加式作废而非原地改写 | `AtomCard.assertion`、`AtomCard.superseded_by` | `src/octop_memory/types.py:200-228` |
| 原始对话、证据、存档消息 | 不可变的 L0 事件，仅追加不修改；是全部事实的可追溯来源 | `RawEvent`、`RawEventType` | `src/octop_memory/types.py:44-92` |
| 待审事实、抽取结果、候选 | L1 抽取产物，携带逐字引用与证据事件 ID，未晋升前可变 | `Candidate`、`CandidateStatus` | `src/octop_memory/types.py:100-191` |
| 实体、项目、人物 | 窄锚点，只存名称归一与计数；长摘要放在独立页记录 | `Entity`、`EntityType` | `src/octop_memory/types.py:115-256` |
| 实体页、档案、Wiki 页 | 挂在实体上的长 Markdown 摘要，带脏标记与双版本号 | `EntityPage`、`dirty`、`mutation_version` | `src/octop_memory/types.py:283-343` |
| 日记、情绪事件、插曲 | L2.5 情景记忆，与事实管线并行抽取，永不自动晋升为实体 | `Episode`、`EpisodeEmotion` | `src/octop_memory/types.py:350-419` |
| 审计、决策流水、操作记录 | L4 追加式业务日志，不参与召回，不是每条 SQL 变更的镜像 | `JournalEntry`、`JournalAction` | `src/octop_memory/types.py:471-520` |
| 目录树、叶子、分支 | 组织视图，叶子通过 `atom_id` 投影事实，不复制第二份断言 | `MemoryNode`、`level`、`atom_id` | `src/octop_memory/types.py:15-36` |
| 命名空间、空间、租户 | 隔离身份：SQLite 表前缀 / PostgreSQL 共享 schema 的 namespace 键 | `Memory.namespace`、`server.control.Space` | `src/octop_memory/core.py:125-131` |
| 自动召回、提示注入 | 只取规范化 atom 的提示上下文，无匹配即空，不回退原始对话 | `recall_for_prompt`、`atom_only` | `src/octop_memory/pipeline/recall/__init__.py:324-398` |
| 工具检索、多源搜索 | 显式工具调用，可按 raw/page/host_file 多源检索 | `MemoryRuntime.memory_search` | `src/octop_memory/application/runtime.py:241-370` |
| 虚拟路径、可读路径 | 数据库记录投影出的 `atom/{id}.md` / `page/{entity}.md` / `raw/{date}/{id}.md` | `raw_to_path`、`PathError` | `src/octop_memory/application/path_projection.py:48-93` |
| 抽取游标、增量进度 | 元信息键 `extracted_ids/v1/{session}`，只证明候选抽取已提交，不证明晋升/页面完成 | `_seen_ids_for`、`_persist_seen_ids` | `src/octop_memory/application/runtime.py:793-840` |
| 人工文档、所有者文件 | 当前 USER.md / MEMORY.md，用于语义治理与冲突隔离 | `MANUAL_DOCUMENTS_META_KEY`、`MANUAL_DOCUMENTS_RECALL_KEY` | `src/octop_memory/domain/retention.py:17-18`；协调入口 `src/octop_memory/operations/retention.py:91-445` |

## 2. 分层数据模型术语与读写时机

| 层级 | 术语（中文 ↔ 英文） | 写入方（Writer） | 读取方（Reader） | 时机约束 |
|---|---|---|---|---|
| L0 | 原始事件 / `RawEvent` | 宿主 capture 与 `Memory.add_raw` | 抽取器、raw 搜索 | 一经插入不可变，纠正靠追加 |
| L1 | 候选 / `Candidate` | 抽取器、手工 `store`、Codex 提议 | 晋升五检查、`memory_candidates` | 终态前可变，`needs_review`/`conflict` 入人工队列 |
| L2 | 事实卡 / `AtomCard` | 晋升 Worker、手工修正 | 召回管线、页面再生成 | 追加式，旧行仅置 `deprecated_at` |
| L2.5 | 情景 / `Episode` | 并行 Episode 抽取器 | 召回可选源、digest 聚合 | 与事实管线独立，失败为非致命 enrich |
| L3 | 实体页 / `EntityPage` | 再生成 Worker、`page edit` | 工具检索、headline 召回 | 脏标记异步清理，不每次写入即刷新 |
| L4 | 日志 / `JournalEntry` | 全部业务变更 | 排障与审计 | 管道类动作短期保留，见 ADR-028 |

层级完整字段字典见 [L1/L2 事实与候选模型](../business/domain-models/atom-and-candidate.md) 与 [L0/L2.5/L4 事件与日志模型](../business/domain-models/raw-event-episode-journal.md)。

## 3. 易混概念严格辨析（Disambiguation）

| 概念 A（源码符号） | 概念 B（源码符号） | 关键差异（粒度/读写时机/存储位置/混用后果） | 对照源码锚点 |
|---|---|---|---|
| `AtomCard`（`types.py:200`） | `MemoryNode` 叶子（`types.py:15`） | 前者是唯一事实，后者只是引用 `atom_id` 的目录投影；把叶子当事实副本会导致双写不一致 | `src/octop_memory/types.py:19-21` vs `src/octop_memory/types.py:36` |
| `summary_version`（`types.py:338`） | `mutation_version`（`types.py:343`） | 前者在正文生成/编辑时递增，后者由存储层在正文 upsert、脏失效、事实变更时递增；再生成写回必须比对后者，比对前者会漏掉并发事实变更 | `src/octop_memory/types.py:315-324` |
| `manual_documents`（治理输入） | `manual_context`（去重输入） | 前者是宿主当前文件，后者是本次会话快照；治理不刷新聊天上下文，混用会错误抑制或重复注入 | `src/octop_memory/service.py:97-111` |
| `namespace`（`core.py:125`） | `checkpoint_ns`（LangGraph） | 前者隔离记忆数据，后者隔离执行流检查点；同名空间不等于同检查点命名空间 | `docs/agent/GLOSSARY.md:29-30` |
| 抽取游标（`runtime.py:793`） | 日志 `extract_run`（`types.py:473`） | 游标持久化在 meta，最新抽取 pass 只写 `last_extract_run`；旧日志行属历史兼容，被 GC 清理 | `src/octop_memory/types.py:505-508` |
| `Memory.recall()`（`core.py:295`） | `MemoryService.recall()`（`service.py:90`） | 前者返回树叶子投影的 `MemoryNode`，后者走提示召回管线返回 `RecallResult.rendered`；调错对象会拿到完全不同的结构 | `src/octop_memory/core.py:295-301` vs `src/octop_memory/service.py:90-121` |

## 4. 代码命名、枚举字面量与键前缀惯例

- **分层前缀**：L0/L1/L2/L2.5/L3/L4 为文档术语；源码统一用 `RawEvent` / `Candidate` / `AtomCard` / `Episode` / `EntityPage` / `JournalEntry`，见 `src/octop_memory/types.py:1-6`。
- **状态枚举字面量**：`CandidateStatus` = `pending|promoted|rejected|needs_review|conflict|extractor_failed`（`src/octop_memory/types.py:107-114`）；`RecommendedAction` = `promote|merge|update|reject|conflict|needs_review`（`src/octop_memory/types.py:125-132`）；`DecidedBy` = `auto|user|rule|portable`（`src/octop_memory/types.py:133`）。
- **类型枚举字面量**：`CandidateType` 含 `Fact|Decision|Task|Preference|ConflictCandidate`（`src/octop_memory/types.py:100-106`）；`EntityType` 含 `User|Person|Project|Decision|Task|Fact`（`src/octop_memory/types.py:115-122`）；`EpisodeEmotion` 为 10 值集合（`src/octop_memory/types.py:350-361`）。
- **元信息键前缀约定**：`extracted_ids/v1/{session}`、`manual_documents/v1`、`manual_documents/recall/v1`、`codex_terminal_mode.{token}`、`codex_terminal_run.{token}`、`last_extract_run`，集中由 `Memory.get_meta` / `set_meta` 读写（`src/octop_memory/core.py:1306-1337`）。
- **运行时配置分组**：`recall` / `capture` / `privacy` / `extraction` / `llm` 五组，默认值集中在 `DEFAULT_*_CFG`（`src/octop_memory/application/config.py:22-68`），逐项含义见 [配置与环境变量全集](../contracts/configuration.md)。
- **降级字面量**：`failure_reason`、`no_matches`、`extractor_failed`、`stale_snapshot`、`batch_too_large`，详见 [错误码与降级字典](../contracts/error-codes.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增或重命名术语对应枚举值：先改 `src/octop_memory/types.py:100-133` 的 `Literal` 集合，再同步 `src/octop_memory/storage/backends/sqlite.py:194-432` 的建表默认/校验与 `postgres.py` 的对应列，最后回写 `docs/agent/GLOSSARY.md:5-33`。
2. 修改 `Candidate` / `AtomCard` 字段：必须联动 `pipeline/extractor/parser.py:216-315` 的字典映射、`pipeline/promotion/checks.py:643-655` 的 `build_atom_from_candidate` 与测试夹具。
3. 调整 `recall` 配置键名：同步 `src/octop_memory/application/config.py:22-34`、`src/octop_memory/application/runtime.py:841-855` 的读取分支与 [参数组装与映射矩阵](../integrations/topology-and-mapping.md)，并跑 `pytest tests/test_recall_token_coverage_floor.py`。
4. 本页新增术语时，务必在 [业务架构全景](business-architecture.md) 的 `WF-*` 表与 [调用链全景](callchain-panorama.md) 的链路索引复核是否已有对应符号，禁止出现有术语无源码锚点的悬空条目。
