---
kind: api-contract
scope: cli-commands
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/cli/__init__.py, src/octop_memory/adapters/cli/config.py, src/octop_memory/adapters/cli/server_cmd.py, src/octop_memory/adapters/cli/memory_cmd.py, src/octop_memory/adapters/cli/raw_cmd.py, src/octop_memory/adapters/cli/candidate_cmd.py, src/octop_memory/adapters/cli/atom_cmd.py, src/octop_memory/adapters/cli/entity_cmd.py, src/octop_memory/adapters/cli/journal_cmd.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/adapters/cli/recall_cmd.py, src/octop_memory/adapters/cli/thread_cmd.py, src/octop_memory/adapters/cli/migration_cmd.py, src/octop_memory/adapters/cli/gc_cmd.py, src/octop_memory/adapters/cli/db_cmd.py, src/octop_memory/adapters/cli/consolidate_cmd.py, src/octop_memory/adapters/cli/openclaw_cmd.py, src/octop_memory/adapters/cli/episode_cmd.py, src/octop_memory/adapters/cli/portable_cmd.py, src/octop_memory/adapters/cli/dashboard.py, pyproject.toml]
symbols: [main, config_group, serve, space_group, token_group, auth_group, control_group, memory_group, raw_group, candidate_group, atom_group, entity_group, journal_group, page_group, recall_cmd, thread_group, export_cmd, import_cmd, migrate_cmd, backfill_cmd, gc_group, db_group, consolidate_group, openclaw_group, episode_group, digest_group, portable_group, dashboard_cmd]
upstream: [contracts/api-reference.md, architecture/ui-and-cli.md]
downstream: [contracts/configuration.md, business/wf-migration-portable.md]
---

# CLI 命令逐项契约（26 根命令 + 全部子命令）

本页展开 `octop-memory`（`pyproject.toml:90` → `src/octop_memory/adapters/cli/__init__.py:52` `main`）注册的全部根命令与子命令。26 个根命令由 `main.add_command(...)` 装配（`src/octop_memory/adapters/cli/__init__.py:114-139`），`dashboard` 仅在 `[dashboard]` extra 可用时条件注册（`:141-142`）。`checkpoints` 与 `slim` 通过 `db_group.add_command` 挂在 `db` 组下（`src/octop_memory/adapters/cli/db_cmd.py:53-54`），不是未挂载死代码。

## 1. 公共约定与全局选项

| 位置 | 字段名 | 类型 | 必填 | 默认值 / 约束 | 环境变量 / 透传去向 |
|---|---|---|---|---|---|
| 全局 | `--config` | `click.Path` | 否 | `~/.octop-memory/config.json` | `OCTOP_MEMORY_CONFIG`（`__init__.py:57`）→ `set_config_path` |
| 全局 | `--backend/-b` | choice | 否 | `sqlite`（`Choice(["sqlite","postgres"])`，`__init__.py:67`） | `OCTOP_MEMORY_BACKEND` |
| 全局 | `--db` | `str` | 否 | `~/.octop-memory/memory.db` | `OCTOP_MEMORY_DB` |
| 全局 | `--dsn` | `str` | 否 | `postgresql://localhost/octop_memory` | `OCTOP_MEMORY_DSN` |
| 全局 | `--namespace/-n` | `str` | 否 | `default` | `OCTOP_MEMORY_NAMESPACE` |
| 全局 | `--json` | flag | 否 | `False` | 切换 JSON 输出 |
| 优先级 | — | — | — | CLI 标志 > 环境变量 > 配置文件 > 默认值 | `src/octop_memory/adapters/cli/__init__.py:94-111` |

## 2. 全量命令清单（26 根 + 子命令）

| 根命令 | 子命令（含 `路径:行号`） | 定义文件 |
|---|---|---|
| `config` | `show`（`config.py:81`）、`set`（`:119`）、`path`（`:151`） | `src/octop_memory/adapters/cli/config.py:74` |
| `serve` | 无（`--host` / `--port`） | `src/octop_memory/adapters/cli/server_cmd.py:163` |
| `space` | `create`（`server_cmd.py:25`）、`list`（`:49`） | `src/octop_memory/adapters/cli/server_cmd.py:20` |
| `token` | `create`（`:68`）、`list`（`:90`）、`rotate`（`:112`）、`revoke`（`:123`） | `src/octop_memory/adapters/cli/server_cmd.py:63` |
| `auth` | `code`（`:135`） | `src/octop_memory/adapters/cli/server_cmd.py:130` |
| `control` | `cleanup-groups`（`:155`） | `src/octop_memory/adapters/cli/server_cmd.py:150` |
| `memory` | `store`（`memory_cmd.py:51`）、`get`（`:107`）、`update`（`:136`）、`delete`（`:194`）、`tree`（`:222`）、`recall`（`:272`） | `src/octop_memory/adapters/cli/memory_cmd.py:46` |
| `raw` | `add`（`raw_cmd.py:62`）、`show`（`:125`）、`list`（`:156`）、`search`（`:210`） | `src/octop_memory/adapters/cli/raw_cmd.py:57` |
| `candidate` | `extract`（`candidate_cmd.py:144`）、`list`（`:304`）、`show`（`:342`）、`promote`（`:387`）、`review`（`:520`）、`fallback`（`:683`） | `src/octop_memory/adapters/cli/candidate_cmd.py:134` |
| `atom` | `list`（`atom_cmd.py:44`）、`show`（`:90`）、`search`（`:125`） | `src/octop_memory/adapters/cli/atom_cmd.py:39` |
| `entity` | `list`（`entity_cmd.py:37`）、`show`（`:70`）、`dream`（`:124`） | `src/octop_memory/adapters/cli/entity_cmd.py:32` |
| `journal` | `list`（`journal_cmd.py:43`） | `src/octop_memory/adapters/cli/journal_cmd.py:38` |
| `page` | `show`（`page_cmd.py:78`）、`list-dirty`（`:108`）、`regen`（`:129`）、`edit`（`:198`） | `src/octop_memory/adapters/cli/page_cmd.py:73` |
| `recall` | 单命令（`recall_cmd.py:47`） | `src/octop_memory/adapters/cli/recall_cmd.py:47` |
| `thread` | `show`（`thread_cmd.py:26`）、`prune`（`:60`） | `src/octop_memory/adapters/cli/thread_cmd.py:21` |
| `export` | 单命令（`migration_cmd.py:46`） | `src/octop_memory/adapters/cli/migration_cmd.py:46` |
| `import` | 单命令（`:84`） | `src/octop_memory/adapters/cli/migration_cmd.py:84` |
| `migrate` | 单命令（`:161`） | `src/octop_memory/adapters/cli/migration_cmd.py:161` |
| `backfill` | 单命令（`:225`） | `src/octop_memory/adapters/cli/migration_cmd.py:225` |
| `gc` | `run`（`gc_cmd.py:26`） | `src/octop_memory/adapters/cli/gc_cmd.py:21` |
| `db` | `upgrade-index`（`db_cmd.py:57`）、`check`（`:82`）、`vacuum`（`:101`）、`compact`（`:132`）、`checkpoints`（`checkpoint_cmd.py:14`）、`slim`（`slim_cmd.py:16`） | `src/octop_memory/adapters/cli/db_cmd.py:48` / `:53-54` |
| `consolidate` | `run`（`consolidate_cmd.py:34`） | `src/octop_memory/adapters/cli/consolidate_cmd.py:29` |
| `openclaw` | `setup`（`openclaw_cmd.py:170`）、`doctor`（`:364`）、`uninstall`（`:512`）、`print-config`（`:549`） | `src/octop_memory/adapters/cli/openclaw_cmd.py:137` |
| `episode` | `list`（`episode_cmd.py:23`）、`get`（`:76`）、`search`（`:105`） | `src/octop_memory/adapters/cli/episode_cmd.py:18` |
| `digest` | `generate`（`episode_cmd.py:126`）、`list`（`:195`）、`show`（`:218`） | `src/octop_memory/adapters/cli/episode_cmd.py:121` |
| `portable` | `list-sources`（`portable_cmd.py:30`）、`pack`（`:69`）、`adopt`（`:113`）、`doctor`（`:203`） | `src/octop_memory/adapters/cli/portable_cmd.py:19` |
| `dashboard`（条件注册） | 无（`--db` / `--namespace` / `--port`） | `src/octop_memory/adapters/cli/dashboard.py:29` |

## 3. 关键命令参数字典

| 命令 | 关键选项 / 位置参数 | 约束与副作用 | 源码锚点 |
|---|---|---|---|
| `memory store` | `--content`, `--topic`, `--kind` | `kind` ∈ `Fact\|Preference\|Decision\|Task`，省略为 `Fact`（README.md:98-102） | `src/octop_memory/adapters/cli/memory_cmd.py:51` |
| `candidate extract` | `--session-id`, `--max-candidates`, `--promote/--no-promote`, `--max-tokens` | 无 LLM 时返回 `failure_reason`（`:92-93`）；`cap_warning` 单独上报（`:222-223`） | `src/octop_memory/adapters/cli/candidate_cmd.py:144` / `:168` |
| `page regen` | `--dirty`, `--limit` | 触发 `regenerate_dirty`，受 `mutation_version` 条件写回保护 | `src/octop_memory/adapters/cli/page_cmd.py:129` |
| `page edit` | `--entity-id` | 用 `$EDITOR`/`$VISUAL`/`vi`（`:209`）经 `subprocess.run`（`:223`）编辑临时文件 | `src/octop_memory/adapters/cli/page_cmd.py:198` |
| `db upgrade-index` | 无 | 调 `Memory.upgrade_search_index()` 补历史行 FTS 索引 | `src/octop_memory/adapters/cli/db_cmd.py:57` |
| `db compact` | `--yes`（必需） | 独占锁：SQLite 全量 VACUUM、PG `VACUUM FULL`；未带 `--yes` 抛 `UsageError` | `src/octop_memory/adapters/cli/db_cmd.py:132` |
| `db slim FILE` | `FILE`, `--apply`, `--offline` | 默认只读预览；`--apply` 必须同时 `--offline`；仅 SQLite；自动备份 | `src/octop_memory/adapters/cli/slim_cmd.py:16-30` |
| `db checkpoints` | `--apply`, `--offline`, `--keep-last` 等 | checkpoint 字段去重与迁移 | `src/octop_memory/adapters/cli/checkpoint_cmd.py:14` |
| `thread prune` | `--keep-last`, `--keep-days`, `--thread-id` | 调 `prune_checkpoints`，保留可重放祖先 | `src/octop_memory/adapters/cli/thread_cmd.py:60` / `:122` |
| `serve` | `--host`, `--port` | `uvicorn.run(build_app())`，缺省取 `load_server_config()` | `src/octop_memory/adapters/cli/server_cmd.py:163-176` |
| `space create` | `--backend`, `SPACE_ID` | 走 `resolve_space` 与 `ControlStore.create_space` | `src/octop_memory/adapters/cli/server_cmd.py:25` |
| `token create` | `--space`, `--name`, `--scope` | 明文仅展示一次；scope 默认 read,write | `src/octop_memory/adapters/cli/server_cmd.py:68` |
| `auth code` | `--space`, `--all` | 生成 600 秒一次性管理码 | `src/octop_memory/adapters/cli/server_cmd.py:135` |
| `export` / `import` | `OUT_PATH` / `IN_PATH`, `--gzip` | 版本化 JSONL；`EXPORT_VERSION=1` | `src/octop_memory/adapters/cli/migration_cmd.py:46` / `:84` |
| `backfill` | `--since`, `--rate-limit` | `_SlidingWindowLimiter` 限流，`_parse_rate_limit`（`:320`） | `src/octop_memory/adapters/cli/migration_cmd.py:225` |
| `portable pack/adopt/doctor` | `SOURCE`, `--out`, `--host` 等 | 见 [WF-04](../../business/wf-migration-portable.md) | `src/octop_memory/adapters/cli/portable_cmd.py:69` / `:113` / `:203` |
| `openclaw setup` | `--profile` 等 | 读 `OPENCLAW_PROFILE`（`openclaw_cmd.py:585`） | `src/octop_memory/adapters/cli/openclaw_cmd.py:170` |
| `dashboard` | `--db`, `--namespace`, `--port` | 需 `[dashboard]` extra；延时 1.2 秒拉起浏览器（`dashboard.py:123`） | `src/octop_memory/adapters/cli/dashboard.py:29` |

## 4. 命令注册与输出约定

- 注册顺序固定：`src/octop_memory/adapters/cli/__init__.py:114-139` 共 26 行 `add_command`；`dashboard` 条件注册（`:141-142`），因 wheel 排除了 `adapters/dashboard`（`pyproject.toml:63-67`），PyPI 安装的 `[dashboard]` 不提供该命令。
- `--json` 全局开关把多数命令输出切为 JSON（各 `*_to_json` 辅助函数，如 `migration_cmd.py:64` / `:142` / `:289`）。
- 分组命令用 `@click.group`，单命令用 `@click.command(name=...)`；`checkpoints` 与 `slim` 通过 `db_group.add_command` 显式挂载（`db_cmd.py:53-54`），不要误判为死代码。
- `dashboard.py:33/40/47` 使用 `OCTOP_MEMORY_DB` / `OCTOP_MEMORY_NAMESPACE` / `OCTOP_MEMORY_DASHBOARD_PORT` 三个环境变量（见 [配置手册](../configuration.md)）。

## 5. 共变耦合与新增命令清单（Agent Co-Change Playbook）

1. 新增命令：在对应 `*_cmd.py` 定义 → 在 `src/octop_memory/adapters/cli/__init__.py:114-139` 注册（或在 `db_group` 用 `add_command`）→ 在 [入向接口全集](../api-reference.md) 与本页补表 → 跑 `pytest tests/test_cli_entry.py` 与对应 `tests/test_cli_*.py`。
2. 改全局选项：`src/octop_memory/adapters/cli/__init__.py:54-73` → 同步 [配置手册](../configuration.md) 与 `tests/test_cli_config.py`。
3. 改默认值/优先级链：`src/octop_memory/adapters/cli/__init__.py:94-111` → 同步 `src/octop_memory/_config_io.py:47-59` 的 `DEFAULTS`。
4. 改 `db slim` / `checkpoints`：同步 `src/octop_memory/application/checkpoint_maintenance.py:65-78` 与 `tests/test_checkpoint_compaction.py tests/test_checkpointer_mgmt.py`；`--apply` 与 `--offline` 的联动守卫不得放宽。
5. 必跑回归：`pytest tests/test_cli_entry.py tests/test_cli_memory.py tests/test_cli_candidate.py tests/test_cli_page.py tests/test_cli_migration_gc.py tests/test_cli_config.py tests/test_cli_openclaw.py`。
