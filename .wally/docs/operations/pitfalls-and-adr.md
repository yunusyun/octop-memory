---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [docs/agent/DECISIONS.md, docs/agent/PROJECT_MAP.md, src/octop_memory/_config_io.py, src/octop_memory/application/config.py, src/octop_memory/types.py, src/octop_memory/server/control.py, src/octop_memory/storage/backends/postgres_legacy.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/server/mcp.py, src/octop_memory/application/runtime.py, src/octop_memory/core.py, src/octop_memory/adapters/cli/openclaw_cmd.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/application/host_files.py, pyproject.toml]
symbols: [save_config, load_config, journal_noop_heartbeat_minutes, JournalAction, legacy_group_schema, cleanup_legacy_groups, SearchIndexUpgradeRequired, apply_entity_page_regen, mark_entity_dirty_after_promote, should_regenerate, DEFAULT_NAMESPACE, DEFAULT_HOST_FILE_GLOBS, NoopLLMClient, OpenClawLLMClient, coerce_runtime_config]
upstream: [INDEX.md, architecture/module-dep-matrix.md]
downstream: []
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

本页汇总决定本仓代码结构的硬性设计权衡、Agent 修改代码时极易误踩的隐式耦合雷区，以及源码中仍可 Grep 到但**主链路已不挂载/仅历史兼容**的函数与配置。设计决策的稳定编号与取代关系见 `docs/agent/DECISIONS.md`，工程约束见 `docs/agent/PROJECT_MAP.md:21-25`；分层校验由 `tests/test_architecture_boundaries.py` 执行，见 [模块依赖矩阵](../architecture/module-dep-matrix.md)。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-001` / `ADR-010` | `Memory`/`MemoryBackend` 边界与 `AtomCard` 唯一事实（`docs/agent/DECISIONS.md:8`,`:68`） | `src/octop_memory/core.py:72`,`types.py:200-228` | `root → branch → leaf` 只是组织视图，叶子只引用 `atom_id`，禁止复制第二份断言 |
| `ADR-003` | 抽取器无持久化副作用（`DECISIONS.md:25`） | `src/octop_memory/pipeline/extractor/__init__.py:158-179` | 候选与游标由 Runtime 在同一事务提交，抽取器不得自行写库 |
| `ADR-005` / `ADR-034` | 事实追加式作废与人工修正（`DECISIONS.md:40`,`:163`） | `src/octop_memory/core.py:715-729`,`types.py:209-212` | 旧 atom 只置 `superseded_by`/`deprecated_at`，不物理删、不原地改 |
| `ADR-006` | EntityPage 独立存储（`DECISIONS.md:46`） | `src/octop_memory/types.py:283-343` | 长摘要与版本字段必须留在独立 `entity_pages` 表，实体行保持窄 |
| `ADR-021` | 分层目录与共享 `MemoryRuntime`（`DECISIONS.md:88`） | `src/octop_memory/application/runtime.py:86` | `adapters → application → pipeline/core → storage` 单向，禁止反向 import |
| `ADR-028` | 运行摘要与决策日志分离（取代 ADR-023，`DECISIONS.md:127`） | `src/octop_memory/core.py:1418-1433`,`types.py:505-508` | 最新抽取只写 `last_extract_run` meta，不再追加 `extract_run` journal 行 |
| `ADR-038` | 只对预期驱动/IO 失败降级（`DECISIONS.md:196`） | `src/octop_memory/storage/driver_errors.py:21-64` | 异常白名单必须保持窄元组，禁止 `except Exception` 兜底 |
| `ADR-039` / `ADR-040` | 单 SQLite 连接串行化 / 有界 PG 共享池（`DECISIONS.md:204`,`:217`） | `src/octop_memory/storage/backends/sqlite.py`、`postgres_pool.py:21-25` | 慢查询/长事务会阻塞同后端全部 SQL；PG 关闭一个实例不得关闭共享池 |
| `ADR-042` | 人工文档优先、冲突候选、快照绑定去重（`DECISIONS.md:255`） | `src/octop_memory/domain/retention.py:17-18`、`service.py:141-157` | `manual_documents`（治理输入）与 `manual_context`（会话快照）不得混用 |
| `ADR-043` | 页面条件写回用独立 mutation revision（`DECISIONS.md:280`） | `src/octop_memory/core.py:1159-1190`,`types.py:319-324` | 陈旧守卫失败不得回退无条件 upsert；失败不推进 `mutation_version` |
| `ADR-044` | 自动注入只取规范化 atom（取代 ADR-026 的注入部分，`DECISIONS.md:303`） | `src/octop_memory/pipeline/recall/__init__.py:324-398` | 无 atom 命中即空，raw/page/episode 不兜底 |
| `ADR-041` | 结构化 provenance 隔离运行时错误（`DECISIONS.md:242`） | `src/octop_memory/operations/retention.py:445` | 只凭 `payload.octop_runtime_error=true` 排除，禁止用关键词/意图词表 |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

> Agent 动手改代码前必检：以下位置存在非直觉副作用（全量覆盖写、条件写回、缓存指纹、锁顺序、字符串硬匹配）。

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制 | 安全修改标准动作 |
|---|---|---|---|
| `src/octop_memory/_config_io.py:81-87` | `save_config` | **全量覆盖写**：`json.dump(config)` 直接覆盖 `config.json`，调用方若只传新增项会清空存量配置 | 先 `load_config()` 读完整存量再合并写回（`config.py:129-143` 的 `set` 即此模式） |
| `src/octop_memory/core.py:1159-1190` | `apply_entity_page_regen` | 条件 UPDATE 比对 `mutation_version`，失败结果不得回退无条件 upsert，否则覆盖并发用户编辑 | 保持条件参数与原子比对，失败走 `record_entity_page_regen_failure` (`core.py:1192-1207`) |
| `src/octop_memory/pipeline/recall/cache.py:44-56` | `hash_query` / `RecallCache` | 缓存键依赖固定参数集合，新增影响结果的状态未入键会导致接口长期返回旧结果 | 新增参数必须同步加入键构成，见 [系统技术架构](../overview/system-architecture.md) 第 3 节 |
| `src/octop_memory/server/control.py:247-267` | `check_storage_namespace` | 注册时确认既有绑定并拒绝同一 ID 指向不同目标；SQLite 归一化前缀、PG 归一化 namespace 预留 | 改存储映射逻辑必须在控制库事务内完成，避免两个 space 指向同一物理库 |
| `src/octop_memory/server/registry.py:70-78` | `SpaceRegistry.call` | 每 space 一把 `threading.Lock` 串行化单线程 `Memory`，慢查询阻塞同 space 全部请求 | 新增 MCP Tool 必须 `asyncio.to_thread` 卸载，禁止在事件循环内直调 |
| `src/octop_memory/adapters/bridge/handlers.py:51-63` | `Bridge._dispatch` | 字符串 → handler 动态分发表，纯文本 Grep 搜不到调用方；改方法名不改表即运行态失效 | 同时核对 `dashboard_data.build_dispatch` (`application/dashboard_data.py:1170-1196`) |
| `src/octop_memory/adapters/cli/openclaw_cmd.py:39-41` | `DEFAULT_NAMESPACE` / host globs | 注释明确必须与 TS 插件的 fallback 与 `setup.ts defaultNamespace()` 一致 | 改默认值需同步 `plugins/openclaw` 的 TS 侧与 [宿主进程契约](../integrations/downstream/host-processes.md) |
| `src/octop_memory/adapters/cli/page_cmd.py:209-223` | `edit_cmd` → `subprocess.run` | `$EDITOR` 若直接 `shell=True` 拼接会引入命令注入 | 保持 `shlex.split(...)[0]` + `shutil.which` + 固定 argv 列表 |
| `src/octop_memory/application/host_files.py:70` | `DEFAULT_HOST_FILE_GLOBS` | 只接受安全相对 Markdown glob，锚点/隐藏路径/`..` 必须拒绝 | 新增 glob 前复核路径校验，见 [部署与运行时](deployment-and-runtime.md) 第 2 节 |
| `src/octop_memory/pipeline/extractor/parser.py:187-215` | `_check_anti_dilution` | 下游引擎靠精确字面规则约束高重要性断言，擅自放宽会让高置信事实被改写 | 保持 `importance=="high"` 时 `assertion == verbatim_quote` 不变 |
| `docs/agent/PROJECT_MAP.md:174-176` | 两个 `MemoryRuntime` | `application.runtime.MemoryRuntime`（本仓）与 `octop_harness.memory.runtime.MemoryRuntime`（宿主）同名但不可互换 | 改编排逻辑前确认改的是哪个仓的类，禁止照搬宿主类实现 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

> **极其重要**：下列函数在源码中仍可 Grep 到，但当前主链路已不再挂载、已废弃或仅作历史兼容回退。防止 Agent 搜到同名项后改错地方导致修改在运行态完全不生效。

| 存量代码位置（`路径:行号`） | 符号 / 配置名 | 当前真实状态 | 当前真正生效的主入口位置 |
|---|---|---|---|
| `src/octop_memory/application/config.py:64-67` | `journal_noop_heartbeat_minutes` | 仅为兼容旧宿主配置解析保留，**当前代码不再读取**（注释明示） | 抽取运行摘要改走 `last_extract_run` meta (`src/octop_memory/core.py:1418-1433`) |
| `src/octop_memory/types.py:473`,`:505-508` | `JournalAction` 的 `extract_run` 字面量 | ADR-028 后不再追加该行，历史行由 GC 清理 | `record_extract_run` (`src/octop_memory/application/runtime.py:584-613`) |
| `src/octop_memory/storage/backends/postgres_legacy.py:35` | 1.0 之前 `harness_memory` schema 合并/清理 | 仅 PG 的历史迁移路径，自动 copy/merge/purge，非现行写入链 | `PostgresMemoryBackend` (`src/octop_memory/storage/backends/postgres.py`) |
| `src/octop_memory/server/control.py:412-434` | `legacy_group_schema` / `cleanup_legacy_groups` | 旧 `memory_access_groups` 表兼容探测与清理，需 `control cleanup-groups` 显式触发 | `ControlStore` 现行 space/token 表 (`control.py:148-213`) |
| `src/octop_memory/server/mcp.py:188-191` | `memory_propose` 旧版单 quote 参数分支 | 仅为旧客户端保留，新版走 `facts: list[CodexFact]` | `src/octop_memory/server/mcp.py:179-187` 的 `propose_codex_facts` |
| `src/octop_memory/pipeline/promotion/fallback.py:43-44`,`:94-160` | 7 天 `needs_review` 自动晋升 / 重复拒绝重升级 | 存量兜底规则，非主晋升链路，仅 `candidate fallback` 触发 | `PromotionWorker` 五检查 (`src/octop_memory/pipeline/promotion/__init__.py:115`) |
| `src/octop_memory/storage/vector/__init__.py:14` | `FaissVectorIndex` | 文档字符串明确标注 `not yet implemented`，仓内无实现文件 | `ChromaVectorIndex` / `QdrantVectorIndex` |
| `src/octop_memory/ports/llm/_protocol.py:42-43` | `OpenClawLLMClient` / `HermesLLMClient` | 文档字符串标注「宿主适配器接线时加入」，本仓未实现 | `OpenAICompatClient` (`src/octop_memory/ports/llm/openai_compat.py:51`) |
| `src/octop_memory/adapters/cli/dashboard.py:29` | `dashboard` 命令 | 仅源码 checkout + `[dashboard]` extra 挂载；wheel 排除该模块 (`pyproject.toml:101-104`) | `octop-memory serve` 的 admin REST (`src/octop_memory/server/admin.py:47`) |
| `docs/agent/DECISIONS.md:52`,`:99`,`:115` | ADR-007 / ADR-023 / ADR-026 | 已被 ADR-010 / ADR-028 / ADR-044 取代，属历史结论 | 见本页第 1 节对应现行 ADR |

## 4. 静态分析与动态分发局限

- `Bridge._dispatch` 与 `dashboard_data.build_dispatch` 是字符串键映射，静态调用图在此断链；枚举全部 35 个 JSON-RPC 方法必须回读 `src/octop_memory/adapters/bridge/handlers.py:51-63` 与 `application/dashboard_data.py:1170-1196`，方法清单见 [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md) §4。
- CLI 命令全量清单只在 `src/octop_memory/adapters/cli/__init__.py:114-142` 的 `main.add_command` 序列闭合，见 [CLI 命令契约](../contracts/api/cli-commands.md)。
- 线程/队列/子进程投递点由 [主干调用链全景](../overview/callchain-panorama.md) 第 3 节桥接表显式连接，纯文本 Grep 无法跨 `asyncio.to_thread`、`HostFilesIndex.start_polling`、`subprocess.run` 追踪。
- 向量检索与 LLM 抽取依赖运行期注入（`vector_index` / `embedding_provider` / `llm`），代码存在不等于功能已启用；真实 Chroma/Qdrant 集成仍用 fake/mock 验证（`README.md:111`）。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增 ADR 或取代旧 ADR：在 `docs/agent/DECISIONS.md` 保持稳定编号与 `Accepted/Superseded` 状态，同步本页第 1 节与 [认知边界声明](boundary.md)，并跑 `pytest tests/test_agent_docs.py`。
2. 修改任一高危雷区：按本页第 2 节「安全修改标准动作」执行后，补 [构建与单测映射](dev-and-test.md) 第 2 节对应精准用例与 `tests/test_backend_parity.py`（涉及双后端时）。
3. 清理存量死代码：先确认无宿主消费者（`docs/agent/PROJECT_MAP.md:180-218` 的跨仓职责表），再删代码、配置键、文档条目与测试夹具四处，禁止只删函数留悬空引用。
4. 变更动态分发表：联动 [错误码字典](../contracts/error-codes.md)、[宿主进程契约](../integrations/downstream/host-processes.md) 与 [可观测性与故障定位](runbook-and-observability.md)，确保新增方法的异常可映射、信号可读取。
