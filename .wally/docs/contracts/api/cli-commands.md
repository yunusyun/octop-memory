---
kind: api-contract
scope: cli-commands
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/cli/__init__.py, src/octop_memory/adapters/cli/config.py, src/octop_memory/adapters/cli/server_cmd.py, src/octop_memory/adapters/cli/memory_cmd.py, src/octop_memory/adapters/cli/raw_cmd.py, src/octop_memory/adapters/cli/candidate_cmd.py, src/octop_memory/adapters/cli/atom_cmd.py, src/octop_memory/adapters/cli/entity_cmd.py, src/octop_memory/adapters/cli/journal_cmd.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/adapters/cli/recall_cmd.py, src/octop_memory/adapters/cli/thread_cmd.py, src/octop_memory/adapters/cli/migration_cmd.py, src/octop_memory/adapters/cli/gc_cmd.py, src/octop_memory/adapters/cli/db_cmd.py, src/octop_memory/adapters/cli/checkpoint_cmd.py, src/octop_memory/adapters/cli/slim_cmd.py, src/octop_memory/adapters/cli/consolidate_cmd.py, src/octop_memory/adapters/cli/openclaw_cmd.py, src/octop_memory/adapters/cli/episode_cmd.py, src/octop_memory/adapters/cli/portable_cmd.py, src/octop_memory/adapters/cli/dashboard.py, src/octop_memory/_config_io.py]
symbols: [main, config_group, serve, space_group, token_group, auth_group, control_group, memory_group, raw_group, candidate_group, atom_group, entity_group, journal_group, page_group, recall_cmd, thread_group, export_cmd, import_cmd, migrate_cmd, backfill_cmd, gc_group, db_group, consolidate_group, openclaw_group, episode_group, digest_group, portable_group, dashboard_cmd]
upstream: [contracts/api-reference.md, architecture/ui-and-cli.md]
downstream: [operations/dev-and-test.md]
---

# CLI 命令契约全集（`octop-memory`）

`octop-memory` 入口由 `pyproject.toml:90` 注册到 `src/octop_memory/adapters/cli/__init__.py:75` 的 `main` Click 组；全局选项先于子命令，26 个顶层组/命令通过 `main.add_command` (`src/octop_memory/adapters/cli/__init__.py:114-142`) 注册，另有条件挂载的 `dashboard`（`:141-142`）。本页逐项枚举 26 组与 62 个子命令的源码锚点；协议总表见 [入向接口契约全集](../api-reference.md)，命令→后端绑定见 [UI 与 CLI 组件](../../architecture/ui-and-cli.md)。

## 1. 全局选项与配置优先级

| 全局选项 | 环境变量 | 默认值 | 作用 | 源码锚点 |
|---|---|---|---|---|
| `--config` | `OCTOP_MEMORY_CONFIG` | `~/.octop-memory/config.json` | 覆盖配置文件路径，调 `set_config_path` | `src/octop_memory/adapters/cli/__init__.py:54-61`,`:88-89` |
| `--backend` / `-b` | `OCTOP_MEMORY_BACKEND` | `sqlite` | `Choice(["sqlite","postgres"])` | `src/octop_memory/adapters/cli/__init__.py:62-69` |
| `--db` | `OCTOP_MEMORY_DB` | `~/.octop-memory/memory.db` | SQLite 路径 | `src/octop_memory/adapters/cli/__init__.py:70`,`:103` |
| `--dsn` | `OCTOP_MEMORY_DSN` | `postgresql://localhost/octop_memory` | PG 连接串 | `src/octop_memory/adapters/cli/__init__.py:71`,`:109` |
| `--namespace` / `-n` | `OCTOP_MEMORY_NAMESPACE` | `default` | 记忆命名空间 | `src/octop_memory/adapters/cli/__init__.py:72`,`:96` |
| `--json` | — | `false` | JSON 输出 | `src/octop_memory/adapters/cli/__init__.py:73`,`:97` |
| `--version` | — | `__version__` | 版本号 | `src/octop_memory/adapters/cli/__init__.py:53` |

优先级为「CLI 标志 > 环境变量 > config.json > `DEFAULTS`」（`src/octop_memory/adapters/cli/__init__.py:94-111`），配置 IO 与深合并见 `src/octop_memory/_config_io.py:47-87`。

## 2. 全量命令清单（26 组 / 62 子命令）

| 组 / 命令 | 子命令 | 定义锚点（`路径:行号`） | 关键参数 / 行为 |
|---|---|---|---|
| `config` | `show` | `src/octop_memory/adapters/cli/config.py:81-116` | 打印解析后的 backend/namespace/db/dsn 与文件内容 |
| `config` | `set KEY VALUE` | `config.py:119-148` | 支持点号键 `sqlite.db_path` / `postgres.dsn` / `backend` / `namespace` |
| `config` | `path` | `config.py:151-155` | 打印生效配置文件路径 |
| `serve` | — | `src/octop_memory/adapters/cli/server_cmd.py:163-178` | `--host` / `--port`，起 uvicorn + MCP/admin |
| `space` | `create` / `list` | `server_cmd.py:25`,`:49` | 独立服务 space 管理 |
| `token` | `create` / `list` / `rotate` / `revoke` | `server_cmd.py:68`,`:90`,`:112`,`:123` | 空间令牌生命周期 |
| `auth` | `code` | `server_cmd.py:135` | 生成一次性 admin code |
| `control` | `cleanup-groups` | `server_cmd.py:155-160` | `--dry-run` 清理旧 group schema |
| `memory` | `store` | `src/octop_memory/adapters/cli/memory_cmd.py:51` | `--content` / `--topic` / `--kind` |
| `memory` | `get` / `update` / `delete` | `memory_cmd.py:107`,`:136`,`:194` | `delete` 有 `--cascade` |
| `memory` | `tree` / `recall` | `memory_cmd.py:222`,`:272` | 组织树与基础召回 |
| `raw` | `add` / `show` / `list` / `search` | `src/octop_memory/adapters/cli/raw_cmd.py:62`,`:125`,`:156`,`:210` | `search` 捕获 `SearchIndexUpgradeRequired` (`raw_cmd.py:220`) |
| `candidate` | `extract` | `src/octop_memory/adapters/cli/candidate_cmd.py:144` | `--dev-llm` 用 `OCTOP_MEMORY_DEV_LLM_KEY` (`candidate_cmd.py:76-88`) |
| `candidate` | `list` / `show` / `promote` | `candidate_cmd.py:304`,`:342`,`:387` | 审阅队列 |
| `candidate` | `review` / `fallback` | `candidate_cmd.py:520`,`:683` | `fallback` 跑 7 天自动晋升与重复拒绝重升级 |
| `atom` | `list` / `show` / `search` | `src/octop_memory/adapters/cli/atom_cmd.py:44`,`:90`,`:125` | `--include-deprecated` (`atom_cmd.py:128`) |
| `entity` | `list` / `show` / `dream` | `src/octop_memory/adapters/cli/entity_cmd.py:37`,`:70`,`:124` | `dream --limit` 默认 20 (`entity_cmd.py:125`) |
| `journal` | `list` | `src/octop_memory/adapters/cli/journal_cmd.py:43-59` | `--action` / `--target-entity` / `--target-atom` / `--target-candidate` / `--limit` |
| `page` | `show` / `list-dirty` | `src/octop_memory/adapters/cli/page_cmd.py:78`,`:108` | 脏页列表上限 50 |
| `page` | `regen` | `page_cmd.py:129-143` | `[ENTITY_ID]` 或 `--dirty --limit 20` |
| `page` | `edit` | `page_cmd.py:198-241` | 拉起 `$EDITOR` 子进程，保留 `## My Notes` |
| `recall` | — | `src/octop_memory/adapters/cli/recall_cmd.py:47-66` | `QUERY`、`--thread-id`、`--limit 5`、`--per-entity-cap 3`、`--budget-ms 200` |
| `thread` | `show` / `prune` | `src/octop_memory/adapters/cli/thread_cmd.py:26`,`:60` | `prune --dry-run --offline`（`thread_cmd.py:93-95`） |
| `export` | — | `src/octop_memory/adapters/cli/migration_cmd.py:46` | JSONL 导出，可选 gzip |
| `import` | — | `migration_cmd.py:84` | JSONL 导入 |
| `migrate` | — | `migration_cmd.py:161` | 命名空间改名，`plan_rename` + `apply_rename` |
| `backfill` | — | `migration_cmd.py:225` | 历史抽取回填，限速 30/分钟 |
| `gc` | `run` | `src/octop_memory/adapters/cli/gc_cmd.py:26-45` | `--rejected-days 30` / `--deprecated-atom-days 90` / `--orphan-raw-days 180` / `--dry-run` |
| `db` | `upgrade-index` / `check` | `src/octop_memory/adapters/cli/db_cmd.py:57`,`:82` | 索引升级与存储检查 |
| `db` | `vacuum` / `compact` | `db_cmd.py:101`,`:132` | VACUUM 与压实 |
| `db` | `checkpoints` / `slim` | `src/octop_memory/adapters/cli/checkpoint_cmd.py:14`、`src/octop_memory/adapters/cli/slim_cmd.py:16` | 由 `db_group.add_command` 挂入 (`db_cmd.py:53-54`) |
| `consolidate` | `run` | `src/octop_memory/adapters/cli/consolidate_cmd.py:34-51` | `--min-atoms 2` / `--jaccard 0.6` / `--max-entities 200` / `--max-llm-calls 50` / `--dry-run` |
| `openclaw` | `setup` / `doctor` / `uninstall` / `print-config` | `src/octop_memory/adapters/cli/openclaw_cmd.py:170`,`:364`,`:512`,`:549` | 宿主插件安装与自检，`OPENCLAW_PROFILE` (`openclaw_cmd.py:585`) |
| `episode` | `list` / `get` / `search` | `src/octop_memory/adapters/cli/episode_cmd.py:23`,`:76`,`:105` | L2.5 情景检视 |
| `digest` | `generate` / `list` / `show` | `episode_cmd.py:126`,`:195`,`:218` | `--use-llm/--no-llm`、`--key` 周期键 |
| `portable` | `list-sources` / `pack` / `adopt` / `doctor` | `src/octop_memory/adapters/cli/portable_cmd.py:30`,`:69`,`:113`,`:203` | `.hmpkg` 发现/打包/导入/自检 |
| `dashboard`（可选） | — | `src/octop_memory/adapters/cli/dashboard.py:29-56` | 仅源码 checkout + `[dashboard]` extra；`OCTOP_MEMORY_DASHBOARD_PORT` (`dashboard.py:47`) |

## 3. 命令 → 源码模块 → 必跑测试映射

| 命令族 | 实现模块 | 关联业务页 | 精准回归命令 |
|---|---|---|---|
| `memory` / `raw` / `atom` / `entity` / `page` | `core.py`、`storage/backends/` | [模型总览](../../business/domain-models/index.md) | `pytest tests/test_cli_memory.py tests/test_cli_page.py` |
| `candidate` / `recall` / `thread` | `pipeline/extractor|promotion|recall` | [WF-01](../../business/wf-capture-extract-promote.md)、[WF-02](../../business/wf-recall.md) | `pytest tests/test_cli_candidate.py tests/test_cli_recall_thread.py tests/test_cli_review.py` |
| `export` / `import` / `migrate` / `backfill` / `gc` / `db` | `operations/migration/`、`pipeline/lifecycle/` | [WF-04](../../business/wf-migration-portable.md) | `pytest tests/test_cli_migration_gc.py tests/test_checkpoint_gc.py` |
| `config` / `serve` / `space` / `token` / `auth` / `control` | `server/`、`_config_io.py` | [API 服务组件](../../architecture/api-service.md) | `pytest tests/test_cli_config.py tests/test_cli_entry.py tests/test_server.py` |
| `openclaw` / `portable` / `episode` / `digest` / `consolidate` | 宿主插件与迁移/生命周期 | [异步与生命周期组件](../../architecture/async-job-worker.md) | `pytest tests/test_cli_openclaw.py tests/test_consolidate.py tests/test_episode.py` |

## 4. 历史兼容与未挂载备注

| 存量项 | 当前状态 | 源码锚点 |
|---|---|---|
| `dashboard` 命令 | 仅 `dashboard_cmd is not None` 时挂载；wheel 排除 `adapters/dashboard`，PyPI 装 extra 单独不提供 | `src/octop_memory/adapters/cli/__init__.py:45-49`,`:141-142`、`pyproject.toml:101-104` |
| `db slim` | 预览 SQLite checkpoint 去重，`--apply --offline` 才实际执行且不删历史 | `README.md:145`、`src/octop_memory/adapters/cli/slim_cmd.py:16` |
| `candidate fallback` | 7 天陈旧 `needs_review` 自动晋升规则，属存量兜底而非主链路 | `src/octop_memory/pipeline/promotion/fallback.py:1-3`,`:43-44` |
| `journal_noop_heartbeat_minutes` | 保留仅为兼容旧宿主配置解析，当前代码不再读取 | `src/octop_memory/application/config.py:64-67` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增命令组：写 `adapters/cli/{x}_cmd.py` → 在 `src/octop_memory/adapters/cli/__init__.py:10-38` 顶部 import、在 `:114-142` 调 `main.add_command` → 补本页第 2 节与 [入向接口契约全集](../api-reference.md) 第 2 节 → 跑 `pytest tests/test_cli_entry.py`。
2. 修改全局选项或环境变量：同步 `src/octop_memory/adapters/cli/__init__.py:54-111`、[配置全集](../configuration.md) 与 [部署与运行时](../../operations/deployment-and-runtime.md)；`--dsn` 只接受环境变量注入，禁止把含密码的 DSN 写进 argv。
3. 变更命令参数：同步 [业务能力总表](../../business/index.md) 的触发入口列与 [UI 与 CLI 组件](../../architecture/ui-and-cli.md) 的动作绑定矩阵。
4. 删除或重命名命令：必须回读 `src/octop_memory/adapters/cli/__init__.py:114-142` 的注册序列并更新导航锚点，避免「有函数无挂载」或「有链接无函数」。
