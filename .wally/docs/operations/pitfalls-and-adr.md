---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [docs/agent/DECISIONS.md, docs/agent/KNOWN_RISKS.md, docs/agent/PROJECT_MAP.md, src/octop_memory/application/config.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/pipeline/page/user_notes.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/storage/backends/postgres_legacy.py, src/octop_memory/core.py, src/octop_memory/adapters/dashboard/server.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/operations/retention.py, src/octop_memory/server/control.py, src/octop_memory/_config_io.py]
symbols: [ADR-010, ADR-028, ADR-043, ADR-044, recall_multi_source, USER_NOTES_HEADING, merge_user_notes, journal_noop_heartbeat_minutes, extract_session, legacy_present, merge_legacy_schema, save_config, cleanup_legacy_groups]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/boundary.md, architecture/module-dep-matrix.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

本页汇总决定本仓结构的硬性设计权衡、修改时极易误踩的隐式耦合，以及源码中仍可 `Grep` 到但当前主链路已不挂载或语义已变的历史代码。`docs/agent/DECISIONS.md` 是 ADR 权威源（编号稳定、含 supersession），`docs/agent/KNOWN_RISKS.md` 是风险源；本页只做 Agent 路由与雷区提示，不复制正文。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-001` | `Memory` / `MemoryBackend` 边界 | `docs/agent/DECISIONS.md:8` / `src/octop_memory/storage/backends/__init__.py:99` | 上层禁止直接写 SQL；两后端须维持同一契约并跑 parity 测试 |
| `ADR-002` | RawEvent 是派生记忆的证据 | `DECISIONS.md:14` | 模型改写不替换原文；raw FTS 用文本投影，图像块不进 BM25 |
| `ADR-003` | 抽取器零持久化副作用 | `DECISIONS.md:25` / `src/octop_memory/pipeline/extractor/__init__.py:158` | 候选与游标必须单事务提交；模型失败不逐批持久化 |
| `ADR-004` | 规则优先晋升（五检） | `DECISIONS.md:34` / `src/octop_memory/pipeline/promotion/checks.py:182` | 首个终局结果胜出，歧义才升级模型 |
| `ADR-005` / `ADR-010` | 追加停用事实 / AtomCard 是唯一事实来源 | `DECISIONS.md:40` / `:68` | 不得原地覆写断言；树叶子只存 `atom_id`（`src/octop_memory/core.py:2025`） |
| `ADR-006` | EntityPage 单独存表 | `DECISIONS.md:46` / `src/octop_memory/types.py:283` | 保护 `## My Notes`，失败保留旧正文 |
| `ADR-008` | 宿主 shell 复用 Python Runtime | `DECISIONS.md:57` | 禁止第二套记忆算法实现或额外网络守护进程 |
| `ADR-021` | 分层目录与共享 MemoryRuntime | `DECISIONS.md:88` | `pipeline/storage/domain` 不 import adapters，storage 不 import pipeline，service 不 import bridge（`docs/agent/PROJECT_MAP.md:22-25`） |
| `ADR-028` | 运行摘要与决策 journal 分离（取代 `ADR-023`） | `DECISIONS.md:127` | `extract_run` 只写 `last_extract_run` meta，不追加 journal（`PROJECT_MAP.md:274`） |
| `ADR-038` | 仅在预期驱动/IO 失败时降级 | `DECISIONS.md:196` / `src/octop_memory/storage/driver_errors.py:38` | 禁止 `except Exception` 吞掉 `AssertionError` 等编程错误 |
| `ADR-039` / `ADR-040` | SQLite 单连接串行 / PG 有界共享池 | `DECISIONS.md:204` / `:217` | 连接池按进程与规范化 DSN 共享，饱和报显式错误而非无限增长 |
| `ADR-042` | 手动文档优先与冲突候选 | `DECISIONS.md:255` | 不确定/失败不强制退役事实（`src/octop_memory/operations/retention.py:184`） |
| `ADR-043` | 条件页写回使用独立 mutation revision | `DECISIONS.md:280` / `src/octop_memory/pipeline/page/regenerator.py:150` | 陈旧结果绝不回退无条件 upsert |
| `ADR-044` | 自动注入只用规范化 atom（取代 `ADR-026` 的注入语义） | `DECISIONS.md:303` / `src/octop_memory/pipeline/recall/__init__.py:340` | raw/page/Episode 不得填充自动提示词 |
| `ADR-045` / `ADR-046` / `ADR-047` | 显式保存种类 / 类型化实体身份 / 备选措辞索引 | `DECISIONS.md:317` / `:331` / `:337` | 前两者标注 unreleased / local implementation，不得当作已验收线上行为 |

被取代但编号保留的 ADR（`ADR-007` 独立笔记树、`ADR-023` 心跳合并、`ADR-026` raw 默认兜底、`ADR-032` 连接恢复）仅作历史，不是当前实现规则（`DECISIONS.md:52` / `:99` / `:115` / `:151`）。完整 47 条编号见 `docs/agent/DECISIONS.md:8-341`。

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制（为什么直接改会出 Bug） | 安全修改标准动作 |
|---|---|---|---|
| `src/octop_memory/_config_io.py:81-87` | `save_config` | **全量覆盖写**：`json.dump(config)` 覆盖整份 config.json，调用方若只传新增项会清空存量配置 | 先 `load_config()` 读完整存量再合并写回 |
| `src/octop_memory/pipeline/page/user_notes.py:33` / `:67` | `USER_NOTES_HEADING` / `merge_user_notes` | **硬编码 ASCII 标题字面量**：`^## My Notes\s*$` 大小写敏感、行首精确匹配；改名或加空格会让用户笔记被 LLM 生成体覆盖 | 保持标题字面一致；生成体自带该段时丢弃 LLM 版本 |
| `src/octop_memory/types.py:296-298` | `EntityPage.headline` | **单独列存**：召回路径禁止从 markdown 解析 headline；改成解析会引入 markdown 依赖与热路径开销 | 保持独立列，改结构须同步召回消费方 |
| `src/octop_memory/pipeline/page/regenerator.py:150` / `:238` | `stale_snapshot` | **条件 UPDATE 失败即拒绝**：任何「改成无条件 upsert」的简化都会让并发新内容被旧结果覆写 | 保留 revision 比对，失败只记重试状态 |
| `src/octop_memory/application/runtime.py:821` | `_persist_seen_ids` | **候选与游标同事务**：拆成两次提交会让模型失败后游标仍推进，永久丢抽取 | 保持单事务与内存 set 的提交顺序 |
| `src/octop_memory/server/control.py:247` / `:28` | `check_storage_namespace` / `_same_sqlite_database` | **文件别名冲突**：`team-blue` 与 `team_blue` 归一为同前缀，注册不同路径会串数据；必要时探测会创建空库文件 | 注册前核对底层文件路径与规范化 namespace |
| `src/octop_memory/core.py:1322` | `merge_legacy_schema` | **跳过已存在 key**：PG 旧 `harness_memory` 模式合并可能留下相似实体/分支两次，旧 schema 不删不改 | 人工核对混合记录；整 schema 删除会丢迁移标记导致重复拷贝 |
| `src/octop_memory/adapters/dashboard/server.py:578` / `:611` / `:640` | 三个写端点 | **绕过 `Memory`**：直连 SQLite 写候选/atom/raw，不维护 `mutation_version` 与 journal；不是新业务写入模板 | 新逻辑一律走库 API；仅作本地诊断 |
| `src/octop_memory/application/config.py:38-39` | `include_tool_results` | **隐式与条件**：捕获工具结果还需 `tool` 在 `include_roles` 中，单独打开开关无效 | 两个键一起设置并看 stats 验证 |
| `src/octop_memory/application/config.py:13` / `runtime.py:938` | `profile` 标签 | Python Runtime **不按 profile 展开策略**：仅设 `profile="privacy"` 不会收紧 capture/redaction；OpenClaw TS 的 profile 表只作用于该插件 | 显式设置各组策略键并 inspect stats |
| `src/octop_memory/service.py:90` / `docs/agent/PROJECT_MAP.md:80-83` | `MemoryService.recall()` | **不转发全部 Runtime 配置**：直接调 prompt pipeline，工具检索的 raw/host-file 配置不会自动生效 | 自动注入与工具检索两条链路分别验证配置 |
| `src/octop_memory/pipeline/lifecycle/gc.py:98` | `run_gc` | **SQLite only**：PG 返回空统计，是既有能力缺口，不是调度失败 | 文档化差异，不为「通过」伪造 PG 结果 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

> 下列代码 `Grep` 能搜到，但当前产品主链路已不挂载、已废弃或仅作历史兼容回退。**防止 Agent 搜到同名函数后改错地方，导致修改在运行态完全不生效**。

| 存量代码位置（`路径:行号`） | 符号 / 配置名 | 当前真实状态（未挂载 / 仅旧版回退 / 别名重定向） | 当前真正生效的主入口位置 |
|---|---|---|---|
| `src/octop_memory/application/config.py:67` | `journal_noop_heartbeat_minutes` | **已不再读取**（ADR-028），仅为兼容旧宿主配置而保留解析 | `last_extract_run` meta（`src/octop_memory/core.py:1429`） |
| `src/octop_memory/pipeline/recall/__init__.py:133` | `recall_multi_source` | 旧版多源 helper，保留原行为；自动注入主链不经过它 | `recall_for_prompt`（`:324`）与 `MemoryRuntime.memory_search`（`runtime.py:241`） |
| `docs/agent/DECISIONS.md:52` | `ADR-007` 独立笔记树 | 已被 `ADR-010` 取代，树不再是独立召回源 | 叶子 `atom_id` 引用断言（`src/octop_memory/core.py:2025`） |
| `docs/agent/KNOWN_RISKS.md:13-15` | `extract_session(..., persist=True)` | 低层调用：落部分候选、不维护 Runtime 游标、不检查整体 `failure_reason` | Service/Bridge `extract`（`src/octop_memory/application/runtime.py:529`） |
| `src/octop_memory/storage/backends/postgres_legacy.py:61` | `legacy_present` / 旧 `harness_memory` schema | 仅 PG 0.9.6–0.9.11 数据开库自动拷贝与合并用；SQLite 从不使用且拒绝 merge | `PostgresMemoryBackend._init_schema`（`src/octop_memory/storage/backends/postgres.py:209`） |
| `docs/agent/KNOWN_RISKS.md:60-61` | `_migrate_legacy_schema` | 旧每 namespace schema 迁移依赖隐式事务，`autocommit=True` 下可能留半拷贝 | 1.0 共享 schema 显式事务拷贝 |
| `src/octop_memory/server/control.py:412` / `:421` | `legacy_group_schema` / `cleanup_legacy_groups` | 仅升级旧控制库时把多 client_name / 禁用条目对应 token 批量吊销 | 现行 per-token 计数（`control.py:400`） |
| `src/octop_memory/server/mcp.py:188-191` | `memory_propose` 旧三参数路径 | 仅兼容旧单引文客户端；与 `facts` 互斥 | 新版 `facts` 批量路径（`:179-187`） |
| `src/octop_memory/adapters/bridge/handlers.py:28` | `ERR_PARSE` 等保留段错误码 | JSON-RPC 保留段，仅协议层使用；业务错误走 `-32010..-32012` | `_dispatch` 分发（`:51`） |

**反向澄清（不是死代码）**：`src/octop_memory/adapters/cli/checkpoint_cmd.py:14` 的 `checkpoints` 与 `slim_cmd.py:16` 的 `slim` 通过 `db_group.add_command`（`src/octop_memory/adapters/cli/db_cmd.py:53-54`）挂在 `db` 组下，仍为有效命令，见 [CLI 命令契约](../contracts/api/cli-commands.md)。`dashboard` 命令仅条件注册（wheel 排除 Dashboard 模块），不是死路径而是分发边界。

## 4. 隐性边界与验证缺口

- 真实 Chroma/Qdrant 与远端嵌入服务线上行为未验证（`README.md:111`、`docs/agent/KNOWN_RISKS.md:79-80`）；mock 结果不得当作已核验。
- Hermes 的 `sync_turn()` / `on_memory_write()` / `on_pre_compress()` 只捕获、不自动抽取（`KNOWN_RISKS.md:69-73`）；配置模型 ≠ 抽取已运行。
- 后台手动文档复核依赖宿主非阻塞调度器与 provider，1.0.2 宿主缺该入口会跳过（`KNOWN_RISKS.md:21-24`）。
- PG checkpoint 剪枝需跨主机暂停协调，单测不能证明（`KNOWN_RISKS.md:48-51`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改 ADR 涉及的核心不变量：先读 `docs/agent/DECISIONS.md` 对应编号与 supersession → 同步 `docs/agent/PROJECT_MAP.md`、`docs/agent/KNOWN_RISKS.md`、本页与 `tests/test_agent_docs.py`（`PUBLIC_FILES` 覆盖这些文件）。
2. 改 `## My Notes` / `headline` / `mutation_version`：同步 `src/octop_memory/pipeline/page/user_notes.py:33`、`src/octop_memory/types.py:296` / `:343`、`src/octop_memory/pipeline/page/regenerator.py:150` 与 `pytest tests/test_page_user_notes.py tests/test_page_regen.py`。
3. 改配置文件写入语义：`src/octop_memory/_config_io.py:81` 是覆盖写，任何新调用方必须先读全量；跑 `pytest tests/test_cli_config.py tests/test_bootstrap.py`。
4. 升级旧控制库/PG 旧 schema：先跑 `control cleanup_legacy_groups`（`control.py:421`）或核对 `legacy_schema_status`（`core.py:1309`），再人工复核混合记录；禁止整 schema 删除。
5. 新增 ADR 或标记 supersession：保持编号稳定、显式写取代关系，不静默覆写既有约束（`DECISIONS.md:3-6`）；同步 [认知边界](boundary.md) 的可信度声明。
