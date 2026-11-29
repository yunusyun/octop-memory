---
kind: component
scope: ui-and-cli
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/cli/__init__.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/adapters/cli/openclaw_cmd.py, src/octop_memory/adapters/cli/server_cmd.py, src/octop_memory/adapters/cli/dashboard.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/dashboard/server.py, src/octop_memory/application/dashboard_data.py, plugins/harness/octopmemory_harness/installer.py, pyproject.toml]
symbols: [main, add_command, Bridge.handle, build_dispatch, serve, edit_cmd, dashboard_cmd, openclaw_group, resolve_space, HostFilesIndex]
upstream: [INDEX.md, architecture/index.md]
downstream: [contracts/api-reference.md, contracts/api/cli-commands.md]
---

# UI 与 CLI 组件：Click 命令树、stdio JSON-RPC 桥与宿主插件

交互技术栈是「无构建步骤的原生 Click CLI + stdio 行帧 JSON-RPC 桥 + 源码版 FastAPI dashboard + 按宿主分目录的插件」，三者都只做协议转换，业务编排统一委托 `MemoryRuntime` / `Memory`；视图/命令作用域覆盖记忆各层检视、迁移、维护与独立服务管理。全量命令字典见 [CLI 命令契约](../contracts/api/cli-commands.md)，桥方法字典见 [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md)。

## 1. 命令 / 视图分发表

| Hash 路由 / CLI 命令 / RPC 方法 | 挂载容器或入口函数 | 源码锚点（`路径:行号`） | 核心交互闭环 | 历史兼容/未挂载备注 |
|---|---|---|---|---|
| `octop-memory` 根组（全局选项） | `main` | `src/octop_memory/adapters/cli/__init__.py:52-111` | `--config/--backend/--db/--dsn/--namespace/--json` 解析为 `ctx.obj` | 优先级：CLI 标志 > 环境变量 > config.json > 默认值 |
| `config` / `serve` / `space` / `token` / `auth` / `control` | `main.add_command` | `src/octop_memory/adapters/cli/__init__.py:114-119` | 配置、独立服务、空间/令牌/会话管理 | `serve` 定义在 `src/octop_memory/adapters/cli/server_cmd.py:163-178` |
| `memory` / `raw` / `candidate` / `atom` / `entity` / `journal` / `page` | 各 `*_group` | `src/octop_memory/adapters/cli/__init__.py:120-126` | 分层检视树、候选审阅、页面编辑 | `page edit` 拉起外部编辑器子进程 |
| `recall` / `thread` / `export` / `import` / `migrate` / `backfill` | 命令/组 | `src/octop_memory/adapters/cli/__init__.py:127-132` | 提示召回、线程状态、迁移 | `migrate` 与 `backfill` 分属不同命令文件 |
| `gc` / `db` / `consolidate` / `openclaw` / `episode` / `digest` / `portable` | 各 `*_group` | `src/octop_memory/adapters/cli/__init__.py:133-139` | 生命周期维护、宿主安装、日记与便携包 | `db` 组挂 `checkpoints`/`slim` (`src/octop_memory/adapters/cli/db_cmd.py:53-54`) |
| `dashboard`（可选） | `dashboard_cmd` | `src/octop_memory/adapters/cli/__init__.py:141-142`、`src/octop_memory/adapters/cli/dashboard.py:29` | 仅源码 checkout + `[dashboard]` extra 可用 | wheel 排除 `adapters/dashboard` (`pyproject.toml:101-104`)，PyPI 单独装 extra 不提供该命令 |
| `octopmemory-bridge`（stdio JSON-RPC，35 方法） | `Bridge.handle` → `serve` | `src/octop_memory/adapters/bridge/handlers.py:51-63`、`src/octop_memory/adapters/bridge/server.py:144-164` | 逐行 `json.loads` → 分发表 → 一行 JSON 响应 | `--probe` 短路 (`server.py:187-230`) 只报 FTS5/版本 |
| Codex / Claude Code / Cursor / Kiro / DSH 宿主钩子 | `plugins/harness/.../installer.py` | `plugins/harness/octopmemory_harness/installer.py` | 注册 Streamable HTTP MCP、transcript 捕获 | `plugins/harness` 安装器在 `develop` 分支提供 (`README.md:152`) |

## 2. 状态容器与动作委托机制

- **CLI 核心状态**：`click.Context.obj` 中的 `backend`、`namespace`、`db`、`dsn`、`output_json`，由 `main` 在 `src/octop_memory/adapters/cli/__init__.py:85-111` 一次性装配，各子命令通过 `get_memory(ctx)` 懒构造 `Memory`。
- **配置路径覆盖状态**：`_ConfigPathState.override` 模块级单例（`src/octop_memory/_config_io.py:23-44`），`--config` 调 `set_config_path`，避免用 `global` 重绑定。
- **桥动态分发表**：`Bridge._dispatch` 是 `method → handler(params)` 字符串字典（`src/octop_memory/adapters/bridge/handlers.py:51-63`），并 `update` 合入 `dashboard_data.build_dispatch(memory)` 闭包表（`src/octop_memory/application/dashboard_data.py:1153-1197`）；纯文本 Grep 搜不到调用方，改方法名必须同时改这两处。
- **源码 dashboard 状态**：`src/octop_memory/adapters/dashboard/server.py` 以 `_MAX_NAMESPACE_LEN=128`（`:93`）约束输入，直连 SQLite 是 `docs/agent/PROJECT_MAP.md:24` 声明的既有例外，不得当作新适配器模板。
- **宿主文件索引状态**：`HostFilesIndex` 独立 SQLite 快照，通过 `start_polling` 后台线程刷新（`src/octop_memory/adapters/bridge/server.py:264-278`），读端用索引快照而非实时文件。

## 3. 动作 → 后端 API 绑定矩阵

| UI / CLI / RPC 动作 | 处理函数（`路径:行号`） | 调用的后端接口 | 异步反馈机制 |
|---|---|---|---|
| `memory store` / `memory_save` | `MemoryService.save` (`src/octop_memory/service.py:196`)、`memory_save` (`src/octop_memory/server/mcp.py:143`) | `Memory.store` (`src/octop_memory/core.py:133`) | 同步返回 `MemoryNode`；`save` 后非阻塞通知 `set_manual_review_scheduler` |
| `recall` / `memory_search` | `src/octop_memory/adapters/cli/recall_cmd.py:47`、`src/octop_memory/server/mcp.py:77` | `recall_for_prompt` / `MemoryRuntime.memory_search` | 同步返回 `RecallResult.rendered` 或 hits；`to_thread` 卸载 |
| `page edit` | `src/octop_memory/adapters/cli/page_cmd.py:198-241` | `apply_entity_page_user_edit` (`src/octop_memory/core.py:1208`) | `subprocess.run` 外部编辑器（`page_cmd.py:223`），编辑器非零退出不保存 |
| `openclaw setup` / `doctor` / `uninstall` | `src/octop_memory/adapters/cli/openclaw_cmd.py:170,364,512` | 宿主配置文件与 `octopmemory-bridge --probe` | 同步；`OPENCLAW_PROFILE` (`openclaw_cmd.py:585`) 决定工作区路径 |
| 桥 `extract` / `promote` | `src/octop_memory/adapters/bridge/handlers.py:58-59` | `MemoryRuntime.extract` / `promote` (`src/octop_memory/application/runtime.py:529,752`) | 同步返回结果字典，失败写 `failure_reason` 而非 RPC error |
| `portable pack` / `adopt` / `doctor` | `src/octop_memory/adapters/cli/portable_cmd.py:30,69,113,203` | `operations/migration/portable/*` | 同步；先 `list-sources` 再显式操作，不自动搬移 |
| `space/token/auth/control` | `src/octop_memory/adapters/cli/server_cmd.py:20-160` | `ControlStore` (`src/octop_memory/server/control.py:123`) | 同步 + 控制库事务 |

## 4. 跨进程与宿主插件边界

`octopmemory-bridge` 由 OpenClaw TS 外壳按 space 各拉起一个子进程（`src/octop_memory/adapters/bridge/server.py:1-26`），并发由 TS 侧承担，Python `Memory` 保持单线程；Hermes 在同进程内复用 `Bridge`（`docs/agent/PROJECT_MAP.md:12-19`）。`plugins/harness` 为 Claude Code / Codex / Cursor / Kiro / DSH 注册 Streamable HTTP MCP 并本地解析 transcript 后调 `memory_capture(events=...)`（`README.md:149-160`）。PG DSN 只从 `--dsn-env` 指向的环境变量读取、绝不作为 CLI flag 传入（`src/octop_memory/adapters/bridge/server.py:85-93`），LLM 密钥同理优先 `api_key_env`（`src/octop_memory/ports/llm/openai_compat.py:39-46`），详见 [认知边界声明](../operations/boundary.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 在 CLI 新增命令组：写 `adapters/cli/{x}_cmd.py` 的 `@click.group` → 在 `src/octop_memory/adapters/cli/__init__.py:10-38` 顶部 import、在 `:114-142` 调 `main.add_command` → 补 [CLI 命令契约](../contracts/api/cli-commands.md) 与 `tests/test_cli_entry.py`。
2. 在桥新增 JSON-RPC 方法：改 `src/octop_memory/adapters/bridge/handlers.py:51-63` 或 `src/octop_memory/application/dashboard_data.py:1170-1196` 的分发表 → 补 [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md) → 复核 [错误码字典](../contracts/error-codes.md) 的 RPC 错误码映射 → 跑 `pytest tests/test_bridge_dashboard.py`。
3. 修改 dashboard 静态资源：源码版 dashboard 排除在 wheel 之外（`pyproject.toml:101-104`），仅源码 checkout 生效；若通过 `?v={ver}` 引入脚本，检查 `src/octop_memory/adapters/dashboard/static/index.html` 的版本参数是否需同步。
4. 调整宿主插件配置：确认 `plugins/harness` 安装器与 `src/octop_memory/adapters/cli/openclaw_cmd.py:33-41` 的默认命名空间/host globs 一致，并同步 [部署与运行时](../operations/deployment-and-runtime.md) 的宿主目录契约。
