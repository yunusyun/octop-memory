---
kind: component
scope: cli-and-host-plugins
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/cli/__init__.py, src/octop_memory/adapters/cli/config.py, src/octop_memory/adapters/cli/server_cmd.py, src/octop_memory/adapters/cli/memory_cmd.py, src/octop_memory/adapters/cli/candidate_cmd.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/adapters/cli/openclaw_cmd.py, src/octop_memory/adapters/cli/dashboard.py, src/octop_memory/adapters/dashboard/static/index.html, plugins/harness/octopmemory_harness/installer.py, plugins/harness/octopmemory_harness/cli.py, plugins/harness/octopmemory_harness/hook_scripts/lib/octop-memory-client.mjs, plugins/hermes/octopmemory/cli.py, plugins/openclaw/octopmemory/src/index.ts, pyproject.toml]
symbols: [main, config_group, serve, memory_group, candidate_group, page_group, openclaw_group, dashboard_cmd, doConnect, switchTab, register_cli, callTool, install_terminals]
upstream: [INDEX.md, architecture/index.md]
downstream: [contracts/api-reference.md, contracts/api/cli-commands.md]
---

# CLI 命令树与宿主插件（前端 / 交互组件）

交互层由三部分组成：`octop-memory` Click 命令树（打包入口 `pyproject.toml:89-91`）、源码检出专用的无构建原生 HTML/JS Dashboard、以及 `plugins/<host>/` 下把外部宿主 hook 接到共享运行时的适配器（OpenClaw TS 插件、Hermes Python 插件、harness 终端安装器）。CLI 与插件都不实现第二套记忆算法，全部向内调用 `MemoryService` / `MemoryRuntime`。逐命令参数见 [CLI 命令契约](../contracts/api/cli-commands.md)，宿主配置见 [配置手册](../contracts/configuration.md)。

## 1. 路由视图 / 子命令分发表

| 视图 / 命令 | 挂载容器或入口函数 | 源码锚点（`路径:行号`） | 核心交互闭环 | 历史兼容/未挂载备注 |
|---|---|---|---|---|
| `octop-memory` 根组 | `main`（Click group，全局 `--config/--backend/--db/--dsn/--namespace/--json`） | `src/octop_memory/adapters/cli/__init__.py:52` / `:54-73` | 解析配置文件与环境变量优先级后分发子命令 | `--config` 走 `OCTOP_MEMORY_CONFIG`（`:57`） |
| 命令注册 | `main.add_command(...)` 共 26 个组/命令 | `src/octop_memory/adapters/cli/__init__.py:114-139` | 依次注册 config/serve/space/token/auth/control/memory/raw/candidate/atom/entity/journal/page/recall/thread/export/import/migrate/backfill/gc/db/consolidate/openclaw/episode/digest/portable | `dashboard` 仅在 `[dashboard]` extra 可用时条件注册（`:141-142`） |
| `config` | `config_group` / `set` | `src/octop_memory/adapters/cli/config.py:74` / `:119` | 读写 `~/.octop-memory/config.json` | `:151` 提供路径/默认值查看 |
| `serve` / `space` / `token` / `auth` / `control` | `serve`、`space_group`、`token_group`、`auth_group`、`control_group` | `src/octop_memory/adapters/cli/server_cmd.py:163` / `:20` / `:63` / `:130` / `:150` | 起 HTTP MCP + Admin；空间/令牌/一次性码/遗留组清理 | `serve` 用 `uvicorn.run(build_app())`（`:163-176`） |
| `memory` | `memory_group` + `store/get/update/delete/tree/recall` | `src/octop_memory/adapters/cli/memory_cmd.py:46` / `:51` | 树与事实的读写 | `store` 支持 `kind`（README.md:98-102） |
| `candidate` | `candidate_group` + `extract/list/show/promote/review/fallback` | `src/octop_memory/adapters/cli/candidate_cmd.py:134` / `:144` | 抽取与人工复核闭环 | 无 LLM 时返回 `failure_reason`（`:92-93`） |
| `page` | `page_group` + `show/list-dirty/regen/edit` | `src/octop_memory/adapters/cli/page_cmd.py:73` / `:198` | 实体页查看与编辑 | `edit` 经 `subprocess.run([editor, path])`（`:223`）调 `$EDITOR`/`$VISUAL`（`:209`） |
| `openclaw` | `openclaw_group` + `setup/doctor/uninstall/print-config` | `src/octop_memory/adapters/cli/openclaw_cmd.py:137` / `:170` | 安装/体检 TS 插件并写宿主配置 | 读 `OPENCLAW_PROFILE`（`:585`） |
| `dashboard` | `dashboard_cmd` | `src/octop_memory/adapters/cli/dashboard.py:29` | 起本地 FastAPI 并延时拉起浏览器 | `threading.Thread(_open_browser, daemon=True)`（`:123`） |
| Dashboard 连接面板 | `#btn-connect` → `doConnect()` | `src/octop_memory/adapters/dashboard/static/index.html:202` | 填 db 路径/命名空间后拉 `/api/connect` | 连接徽章 `#conn-badge`（`:179`） |
| Dashboard 页签 | `.tab` → `switchTab('raw_events' \| 'candidates' \| 'atoms' \| 'journal' \| 'episodes')` | `src/octop_memory/adapters/dashboard/static/index.html:228-232` | 切换表格数据源与分页 | 无构建步骤，原生 HTML/JS |
| OpenClaw 工具注册 | `name: "memory_search"` 等 | `plugins/openclaw/octopmemory/src/index.ts:155` | TS shell spawn `octopmemory-bridge` 子进程 | `corpus` 枚举 `memory/wiki/all/sessions`（`:54`） |
| Hermes 注册 | `register_cli` | `plugins/hermes/octopmemory/cli.py:83` | 进程内复用 Bridge handlers | 配置只转发能力，不自动抽取（`docs/agent/KNOWN_RISKS.md:69-73`） |
| harness 安装器 | `install` 子命令 `--terminals` | `plugins/harness/octopmemory_harness/cli.py:59` | 为 Claude Code / Codex / Cursor / Kiro / DSH 注册 recall 与 capture hook | `OCTOP_TERMINALS` 指定终端集合 |

## 2. 状态容器与动作委托机制

- **CLI 状态**：`main` 用 `ctx.obj` 保存 `backend/namespace/output_json/db/dsn`（`src/octop_memory/adapters/cli/__init__.py:85-111`），优先级为「CLI 标志 > 环境变量（Click envvar）> 配置文件 > 代码默认值」（`:94`）。
- **Dashboard 状态**：前端为无框架命令式脚本，`#inp-db` / `#inp-ns` / `#ns-switcher` 承载连接态（`src/octop_memory/adapters/dashboard/static/index.html:195` / `:199` / `:210`），`#data-table` 与 `#pagination` 承载列表态（`:237` / `:241`）。
- **宿主 hook 委托**：`plugins/harness/octopmemory_harness/hook_scripts/lib/octop-memory-client.mjs:211` 用 `fetch(config.endpoint, ...)` 调 MCP，`:267` 统一调 `callTool(config, "memory_capture", args)`；token 头默认 `Authorization`（`:74` / `:89`）。安装器仅允许 `_OUR_MCP_TOOLS = ("memory_search", "memory_capture")`（`plugins/harness/octopmemory_harness/installer.py:443`）。
- **静态资源**：Dashboard 由 `src/octop_memory/adapters/dashboard/server.py:45` 挂 `/static`，无构建、无版本号查询参数，故无需缓存破坏步骤。

## 3. 动作 → 后端 API 绑定矩阵

| UI / CLI / hook 动作 | 处理函数（`路径:行号`） | 调用的后端接口 | 异步反馈机制 |
|---|---|---|---|
| `memory store` / `recall` | `memory_cmd.py:51` / `:272` | `Memory.store` / `MemoryService.recall` | 同步直出文本或 JSON |
| `candidate extract` | `candidate_cmd.py:144` | `MemoryRuntime.extract` | 同步打印 `candidates/promoted/failure_reason/cap_warning`（`:222-223`） |
| `page regen` | `page_cmd.py:129` | `regenerate_dirty` | 同步输出成功/失败计数 |
| `page edit` | `page_cmd.py:198` | `apply_entity_page_user_edit` | 先落临时文件再 `subprocess.run` 编辑器（`:223`） |
| `serve` | `server_cmd.py:163` | `build_app()` | `uvicorn.run` 常驻，前台阻塞 |
| Dashboard `doConnect` | `static/index.html:202` | `GET /api/connect`（`src/octop_memory/adapters/dashboard/server.py:257`） | 成功后刷新 stats 与列表 |
| Stop hook（capture） | `octop-memory-client.mjs:267` | MCP `memory_capture` | 投递新字节，服务端按 `(space, session, caller, src_key)` 幂等去重（SERVER.md:88-89） |
| UserPrompt hook（recall） | `octop-memory-client.mjs:211` | MCP `memory_search` | 结果注入宿主提示词，`OCTOP_RECALL_MAX_RESULTS` 默认 5 |
| Codex 复核 | `installer.py:739-754` | `memory_propose` / `memory_codex_related` / 委托复核端点 | `OCTOP_CODEX_EXTRACTION` ∈ `server\|codex\|octop`；`OCTOP_CODEX_REVIEW_URL` 仅 octop 模式必填 |

## 4. 宿主插件配置与凭据边界

| 配置/环境变量 | 默认值 | 生效位置（`路径:行号`） | 说明 |
|---|---|---|---|
| `OCTOP_CODEX_EXTRACTION` | `server` | `plugins/harness/octopmemory_harness/installer.py:739` | 非法值抛 `ValueError`（`:741`） |
| `OCTOP_CODEX_PANEL_SYNC` | `0` | `:745` | 需 `1` 且非只读安装才跟随面板发布的选择 |
| `OCTOP_CODEX_REVIEW_URL` | 未设置 | `:748` | 委托复核/面板同步必需，要求 HTTPS 或 loopback（`:754`） |
| `OCTOP_CODEX_READ_ONLY` | 未设置 | `:599` | `1` 时仅暴露 `memory_get`，跳过 transcript capture |
| `OCTOP_ENV_FILE` / `OCTOP_HOOK_WRAPPER` | 空 | `:251` / `:261` | 宿主机 env 文件路径 / PowerShell、sh 包装器选择 |
| `OCTOP_TERMINALS` / `OCTOP_URL` / `OCTOP_TOKEN` | — | `:1417` / `:1236` / `:1238` | 安装器进程内注入，凭据不落库不回显 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 CLI 子命令：在对应 `*_cmd.py` 定义 `@click.command` → 在 `src/octop_memory/adapters/cli/__init__.py:114-139` 注册 → 同步 [CLI 命令契约](../contracts/api/cli-commands.md) → 跑 `pytest tests/test_cli_entry.py` 与对应 `tests/test_cli_*.py`。
2. 新增 Dashboard 页签/按钮：改 `src/octop_memory/adapters/dashboard/static/index.html:228` 的 `switchTab` 分支 → 在 `src/octop_memory/adapters/dashboard/server.py` 加对应 `/api/*` 视图 → 跑 `pytest tests/test_dashboard_api.py`。
3. 改 MCP 工具名或参数：先改 `src/octop_memory/server/mcp.py` → 同步 `_OUR_MCP_TOOLS`（`plugins/harness/octopmemory_harness/installer.py:443`）、`octop-memory-client.mjs:267` 与 `plugins/openclaw/octopmemory/src/index.ts:155` → 跑 `pytest tests/test_server.py` 与 `plugins/openclaw` 的 `npm test`。
4. 改环境变量优先级：改 `src/octop_memory/adapters/cli/__init__.py:94-111` → 同步 [配置手册](../contracts/configuration.md) 与 `tests/test_cli_config.py`。
5. 新增宿主适配器：复用 `MemoryRuntime`，不得在插件内复制记忆算法；须在 [模块依赖矩阵](module-dep-matrix.md) 登记依赖边并跑 `pytest tests/test_hermes_contract.py tests/test_architecture_boundaries.py`。
