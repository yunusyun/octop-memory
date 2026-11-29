---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop_memory/types.py, src/octop_memory/application/config.py, src/octop_memory/application/runtime.py, src/octop_memory/domain/codex_review.py, src/octop_memory/storage/backends/namespace.py, docs/agent/GLOSSARY.md]
symbols: [MemoryNode, RawEvent, Candidate, AtomCard, Entity, EntityPage, Episode, JournalEntry, MemoryRuntimeConfig, MemoryRuntime, POLICY, normalize_namespace]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, architecture/core-engine.md]
---

# 领域术语与代码符号精确映射表

本页消除产品话术、宿主界面文案与本仓 Python 符号之间的命名鸿沟：Agent 拿到「偏好」「事实」「长期记忆」等自然语言需求时，可 O(1) 定位到 `src/octop_memory/` 内的真实类、表与字段，避免改错对象。全仓分层与调用关系见 [主干调用链全景](callchain-panorama.md)，字段权威字典见 [核心领域与数据模型](../business/domain-models/index.md)。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/界面常见叫法（含别名） | 精确技术与业务定义 | 源码对应类 / 表 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 长期记忆 / 事实 / memory | 可被检索的规范化断言，全仓唯一事实来源 | `AtomCard`（L2），表 `{ns}_atoms` | `src/octop_memory/types.py:200` (`AtomCard`) |
| 原始对话 / 证据 / 会话记录 | 不可变 L0 源证据，受 capture/privacy 策略过滤 | `RawEvent`，表 `{ns}_raw_events` | `src/octop_memory/types.py:58` (`RawEvent`) |
| 待审核事实 / 抽取结果 / 候选 | L1 抽取结果，带证据引用与 review 状态 | `Candidate`，表 `{ns}_candidates` | `src/octop_memory/types.py:152` (`Candidate`) |
| 偏好 / 决策 / 任务（显式保存种类） | 调用方指定 `kind`，写入 `Candidate.candidate_type`，省略为 `Fact` | `CandidateType` = `Fact\|Preference\|Decision\|Task` | `src/octop_memory/types.py:152` (`Candidate.candidate_type`) |
| 组织树 / 目录节点 / 叶子 | `root → branch → leaf` 组织视图，叶子仅存 `atom_id` 引用断言，不复制事实 | `MemoryNode`（`level` / `atom_id`） | `src/octop_memory/types.py:15` (`MemoryNode`) |
| 实体 / 人物 / 项目 | L3 实体锚点，供名称解析与组织分支归属 | `Entity`，表 `{ns}_entities` | `src/octop_memory/types.py:237` (`Entity`) |
| 实体页 / 摘要页 / 我的笔记 | L3 可再生成长文，`## My Notes` 段必须原样保留 | `EntityPage`（`summary_markdown` / `headline` / `dirty` / `mutation_version`） | `src/octop_memory/types.py:283` (`EntityPage`) |
| 情景记忆 / 日记 / 情绪记录 | L2.5 事件记忆，绝对时间用 aware UTC，与事实层并存不替代 | `Episode`，表 `{ns}_episodes` | `src/octop_memory/types.py:365` (`Episode`) |
| 决策日志 / 审计轨迹 | L4 业务决策与选定生命周期记录，不是每条 SQL 的流水 | `JournalEntry`，表 `{ns}_journal` | `src/octop_memory/types.py:496` (`JournalEntry`) |
| 周期性小结 | 按日/周聚合的摘要记录 | `DigestRecord`，表 `{ns}_digests` | `src/octop_memory/types.py:426` (`DigestRecord`) |
| 别名 | 实体名到规范名的映射，供最长名称匹配 | `Alias` / `match_entity_names` | `src/octop_memory/types.py:260` (`Alias`) |
| 运行策略 / 召回开关 / 隐私策略 | 宿主侧可注入的 recall / capture / privacy / extraction / llm 配置字典 | `MemoryRuntimeConfig` | `src/octop_memory/application/config.py:10` (`MemoryRuntimeConfig`) |
| 宿主中立编排 / Runtime | 供 `MemoryService` 与 `Bridge` 共用的编排层，不感知具体宿主 | `MemoryRuntime` | `src/octop_memory/application/runtime.py:86` (`MemoryRuntime`) |
| 名字空间 / 租户隔离 | SQLite 用表前缀隔离，PostgreSQL 用共享 schema 的 namespace 列 | `normalize_namespace` | `src/octop_memory/storage/backends/namespace.py:10` (`normalize_namespace`) |
| Codex 复核策略 | 委托复核时的分类规则文本，随 `memory_codex_related` 返回 | `POLICY` | `src/octop_memory/domain/codex_review.py:9` (`POLICY`) |
| 工程术语表（人工维护） | 仓内英文权威术语表，代码标识符逐字保留 | `docs/agent/GLOSSARY.md` 术语表 | `docs/agent/GLOSSARY.md:5` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（源码符号） | 概念 B（源码符号） | 关键差异（粒度 / 读写时机 / 存储位置 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `Memory.recall()`（`core.py:295`） | `MemoryService.recall()`（`service.py:90`） | 前者返回原子支撑的树叶子 `MemoryNode` 列表，是基础事实检索；后者走完整 prompt 召回管线返回 `RecallResult.snippets` 与 `rendered`，含排序、去重、预算。混用会把带渲染的片段当节点对象处理 | `src/octop_memory/core.py:295` vs `src/octop_memory/service.py:90` |
| `Memory.search()` / `search_raw()` | `memory_search`（MCP/Bridge） | 前者是归档会话消息的 FTS 检索；后者是工具侧多源检索，默认仅 atom，显式 `raw` 才查原始事件。自动注入绝不把 raw 当兜底 | `src/octop_memory/core.py:388` vs `src/octop_memory/server/mcp.py:77` |
| `atom_only=True`（自动注入） | `atom_only=False`（显式工具检索） | 自动提示召回只收 atom 与可选向量 atom 命中；显式工具检索保留 raw 兜底与 host Markdown。同一参数名在两条链路语义相反 | `src/octop_memory/pipeline/recall/__init__.py:340` vs `src/octop_memory/application/runtime.py:241` |
| `summary_version` | `mutation_version` | 前者在正文生成/用户编辑时递增，供客户端判断「页变了」；后者由存储层在正文写入、脏标记、用户编辑、成功再生成时递增，是条件写回的原子守卫，失败记账不推进它 | `src/octop_memory/types.py:315` vs `src/octop_memory/types.py:319` |
| `namespace`（记忆隔离） | `checkpoint_ns`（LangGraph 执行流） | 前者隔离记忆数据；后者隔离 checkpoint 执行状态，二者不可互换，剪枝时按各自维度选择保留边界 | `src/octop_memory/storage/backends/namespace.py:10` vs `src/octop_memory/core.py:1569` |
| `manual_documents`（语义治理输入） | `manual_context`（会话快照，召回去重输入） | 前者是当前 USER.md/MEMORY.md 全文，用于软停用旧事实并建复核候选；后者是真实会话快照，用于抑制重复上下文注入。治理不刷新聊天上下文 | `src/octop_memory/operations/retention.py:120` vs `src/octop_memory/pipeline/recall/suppress.py:42` |
| `retention` | `vacuum` | 前者按保留规则删历史行；后者维护物理存储空间。接口与单测不同，不能同名复用 | `src/octop_memory/operations/retention.py:1` vs `src/octop_memory/pipeline/lifecycle/vacuum.py:200` |
| `extraction cursor`（`extracted_ids/v1/<session>`） | 全阶段成功标记 | cursor 只证明「候选抽取已连同游标在一个事务里提交」，不代表 promote / page / Episode 阶段成功；下游阶段在该事务之外执行 | `src/octop_memory/application/runtime.py:821` vs `docs/agent/GLOSSARY.md:24` |

## 3. 代码命名与枚举惯例

- **分层前缀**：`adapters/`（协议接入）、`application/`（宿主中立编排）、`pipeline/`（抽取/晋升/召回/页面/生命周期）、`storage/`（持久化）、`ports/`（外部能力接口）、`domain/`（共享规则）、`operations/`（迁移与治理）；依赖单向向内，见 [模块依赖矩阵](../architecture/module-dep-matrix.md)。
- **分层标识字面量**：`L0`=RawEvent、`L1`=Candidate、`L2`=AtomCard、`L2.5`=Episode、`L3`=Entity/EntityPage、`L4`=journal；定义集中于 `docs/agent/GLOSSARY.md:14-19`。
- **状态字面量**：`corpus` ∈ `atom|raw|all|memory|wiki|sessions`（`src/octop_memory/server/mcp.py:79-83`）；`scopes` ∈ `read|write|review`（`src/octop_memory/server/admin.py:25`）；`raw_policy` ∈ `never|fallback|always`、`host_files_policy` ∈ `off|include|only`（`src/octop_memory/application/config.py:31-32`）。
- **降级/失败字面量**：`failure_reason`、`cap_warning`、`__cap_warning__`、`stale_snapshot`、`uncertain`、`no_matches`、`upgrade_hint`，全表见 [错误码字典](../contracts/error-codes.md)。
- **内部符号约定**：`_*` 前缀为模块内私有（如 `_recall_for_prompt_impl`、`_apply_success`）；`__header__` / `__footer__` 为 JSONL 迁移信封表名（`src/octop_memory/operations/migration/__init__.py:9-20`）。
- **配置键前缀**：CLI 环境变量 `OCTOP_MEMORY_*`，bridge 侧 `OCTOPMEMORY_*`，详见 [配置手册](../contracts/configuration.md)。

## 4. 共变耦合与修改清单（Co-Change Playbook）

1. 新增/重命名术语对应的 dataclass 字段：先改 `src/octop_memory/types.py:15-592`，再同步 SQLite 与 PostgreSQL 建表及读写序列化（`src/octop_memory/storage/backends/sqlite.py:194-432`），缺一即造成后端行为分叉。
2. 改 `Candidate.candidate_type` 枚举集合：必须同步 `src/octop_memory/pipeline/promotion/checks.py:643`、`src/octop_memory/application/dashboard_data.py:160` 的种类统计与 `tests/test_candidate_schema.py`；否则统计与筛选静默漏值。
3. 改 `corpus` / `raw_policy` / `scopes` 字面量集合：联动 [入向接口参考](../contracts/api-reference.md)、[配置手册](../contracts/configuration.md) 与 `tests/test_server.py`。
4. 术语表是英文工程源（AGENTS.md 规定 `docs/agent/` 用英文维护）：本页中文映射只做路由，不复制正文；修订术语定义须同步 `docs/agent/GLOSSARY.md:5` 与 `tests/test_agent_docs.py`。
