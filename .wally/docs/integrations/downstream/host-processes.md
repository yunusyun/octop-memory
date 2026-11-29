---
kind: downstream-contract
scope: host-processes
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/bridge/__init__.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/adapters/cli/openclaw_cmd.py, src/octop_memory/application/host_files.py, src/octop_memory/application/config.py, src/octop_memory/_config_io.py]
symbols: [main, serve, _handle_one, _run_probe, Bridge, _error, PROTOCOL_VERSION, edit_cmd, HostFilesIndex, parse_bridge_config, MemoryRuntimeConfig]
upstream: [integrations/index.md, architecture/ui-and-cli.md]
downstream: []
---

# 下游出向接口契约：宿主 stdio / 编辑器 / CLI 子进程

`host-processes` 汇总本仓对**宿主侧进程**的三类边界：OpenClaw TS 外壳拉起的 `octopmemory-bridge` stdio 行帧 JSON-RPC、`page edit` 拉起的外部编辑器子进程、以及安装/探针用的一行 JSON 环境报告。它们不是网络下游服务，但确有真实的「请求字典 → 返回字典」契约；本仓业务封装文件是 `src/octop_memory/adapters/bridge/server.py`、`handlers.py` 与 `src/octop_memory/adapters/cli/page_cmd.py`。完整桥方法表见 [MCP 与 RPC 契约](../../contracts/api/mcp-and-rpc.md)，插件边界见 [UI 与 CLI 组件](../../architecture/ui-and-cli.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_memory/adapters/bridge/server.py`、`handlers.py` | stdio 帧循环、请求/响应字典组装与错误翻译 |
| 传输协议 | 每行一个 JSON 对象，stdin 读 / stdout 写；stderr 保留给人读日志 | `src/octop_memory/adapters/bridge/server.py:1-6`,`:144-164` |
| 协议版本常量 | `PROTOCOL_VERSION`（握手返回） | `src/octop_memory/adapters/bridge/__init__.py` |
| 公共请求信封 | `{"jsonrpc":"2.0","id":17,"method":"memory_search","params":{...}}` | `src/octop_memory/adapters/bridge/handlers.py:65-78` |
| 公共成功包络 | `{"jsonrpc":"2.0","id":17,"result":{...}}` | `src/octop_memory/adapters/bridge/handlers.py:96` |
| 公共错误包络 | `{"jsonrpc":"2.0","id":17,"error":{"code":-32601,"message":"unknown method"}}` | `src/octop_memory/adapters/bridge/handlers.py:108-113` |
| 解析失败短路 | 非法 JSON / 非对象 → `ERR_PARSE (-32700)`，`id: null` | `src/octop_memory/adapters/bridge/server.py:167-179` |
| `--probe` 报告 | 一行 JSON，FTS5 不可用时退出码非零 | `src/octop_memory/adapters/bridge/server.py:187-230` |
| 编辑器子进程 | `subprocess.run([editor_resolved, str(tmp_path)], check=False)`，先 `shlex.split` + `shutil.which` | `src/octop_memory/adapters/cli/page_cmd.py:209-223` |
| 后台轮询 | `HostFilesIndex.start_polling(root, interval)` 默认 30s | `src/octop_memory/adapters/bridge/server.py:121-125`,`:278` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `serve(bridge)` | `main()` 的 stdio 主循环 | OpenClaw 宿主全量请求 | `src/octop_memory/adapters/bridge/server.py:144-164`,`:288` |
| `_handle_one(bridge, line)` | `serve` 逐行调用 | 单帧解析与分发 | `src/octop_memory/adapters/bridge/server.py:162`,`:167-179` |
| `Bridge.handle(request)` | `_handle_one` | 方法分发与异常翻译 | `src/octop_memory/adapters/bridge/handlers.py:65-96` |
| `_run_probe()` | `main()` 检测 `--probe` 提前短路 | `openclaw setup`/`doctor` 前置检查 | `src/octop_memory/adapters/bridge/server.py:187-230`,`:236-237` |
| `_parse_bridge_config(raw)` | `main()` 解析 `--config-json` | 运行时策略注入 | `src/octop_memory/adapters/bridge/server.py:262`,`:297-314` |
| `edit_cmd` → `subprocess.run` | CLI `page edit` | `WF-03` 页面人工编辑 | `src/octop_memory/adapters/cli/page_cmd.py:198-241` |
| `HostFilesIndex.start_polling` | `main()` 的可选 host-files 分支 | 宿主 Markdown 索引 | `src/octop_memory/adapters/bridge/server.py:264-278` |
| `--config-json` 生成 | `openclaw setup` 写宿主插件配置 | 安装流程 | `src/octop_memory/adapters/cli/openclaw_cmd.py:170` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 / 方法 | 读写类型 | 幂等 / 重试 / 上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `serve(bridge, *, stdin=None, stdout=None) -> None` | stdin/stdout 行帧循环直到 EOF | 读写 | `KeyboardInterrupt` 优雅退出 | `src/octop_memory/adapters/bridge/server.py:144-164` |
| 2 | `_handle_one(bridge, line) -> dict[str, Any]` | 单帧 JSON 解析 | 读 | 解析错误返回 `id: null` | `src/octop_memory/adapters/bridge/server.py:167-179` |
| 3 | `Bridge.handle(request) -> dict[str, Any]` | 35 个 method 的动态分发 | 读写 | 无重试；异常映射为错误码 | `src/octop_memory/adapters/bridge/handlers.py:65-96` |
| 4 | `_run_probe() -> int` | stdout 一行环境报告 | 读 | FTS5 不可用返回 1 | `src/octop_memory/adapters/bridge/server.py:187-230` |
| 5 | `_parse_bridge_config(raw) -> MemoryRuntimeConfig` | 解析 `--config-json` | 读 | 非法 JSON / 非对象 → `SystemExit` | `src/octop_memory/adapters/bridge/server.py:297-314` |
| 6 | `edit_cmd(ctx, entity_id)` | 外部编辑器子进程 | 读写 | 编辑器非零退出不保存；临时文件 finally 删除 | `src/octop_memory/adapters/cli/page_cmd.py:198-241` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `Bridge.handle` → JSON-RPC 请求/响应（`src/octop_memory/adapters/bridge/handlers.py:65-113`）

#### A. 上游发往本仓的请求字典表

```json
{
  "jsonrpc": "2.0",
  "id": 17,
  "method": "memory_search",
  "params": {"query": "Python", "maxResults": 5, "corpus": "atom", "atomOnly": true}
}
```

| 请求字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `id` | `any` | 否 | 缺失为 `null` | `request.get("id")` 原样回显 | `src/octop_memory/adapters/bridge/handlers.py:67`,`:96` |
| `method` | `str` | 必填 | — | 非字符串 → `ERR_INVALID_REQUEST (-32600)` | `:68`,`:71-72` |
| `params` | `dict` | 否 | `{}` | 非对象 → `ERR_INVALID_PARAMS (-32602)`；`or {}` 兜底 | `:69`,`:73-74` |
| `jsonrpc` | `str` | 响应必填 | `"2.0"` | 响应包络常量 | `:96`,`:108-113` |

#### B. 成功/错误返回字典表（Response Unpacking）

```json
{"jsonrpc": "2.0", "id": 17, "error": {"code": -32601, "message": "unknown method 'nope'"}}
```

| 返回字典键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `result` | `any` | `handler(params)` 返回值原样放入 | `src/octop_memory/adapters/bridge/handlers.py:81`,`:96` |
| `error.code` | `int` | 由异常类型映射：`_NotFoundError`→`-32010`、`PathError`→`-32011`、`_HostFileUnavailableError`→`-32012`、`ValueError`→`-32602`、`REPORTABLE_ERRORS`→`-32603` | `:82-94`,`:108-113` |
| `error.message` | `str` | `str(exc)` 或 `f"unknown method {method!r}"` | `:78`,`:83-94` |

#### C. 下游错误码拦截与翻译

| 错误条件 | 语义 | 本仓转换后的错误码 | 代码行号 |
|---|---|---|---|
| 非法 JSON / 非对象帧 | 解析失败 | `ERR_PARSE (-32700)`，`id: null` | `src/octop_memory/adapters/bridge/server.py:173-178` |
| `method` 非字符串 | 请求非法 | `ERR_INVALID_REQUEST (-32600)` | `src/octop_memory/adapters/bridge/handlers.py:71-72` |
| `params` 非对象 | 参数非法 | `ERR_INVALID_PARAMS (-32602)` | `src/octop_memory/adapters/bridge/handlers.py:73-74` |
| 未知 method | 方法不存在 | `ERR_METHOD_NOT_FOUND (-32601)` | `src/octop_memory/adapters/bridge/handlers.py:76-78` |
| 路径不存在 / 非法 / 宿主文件不可用 | 业务异常 | `-32010` / `-32011` / `-32012` | `src/octop_memory/adapters/bridge/handlers.py:82-89` |
| 驱动/载荷异常 | 内部失败 | `ERR_INTERNAL (-32603)`，记 `logger.exception` | `src/octop_memory/adapters/bridge/handlers.py:92-94` |

### 4.2 `_run_probe` → 一行环境报告字典（`src/octop_memory/adapters/bridge/server.py:218-230`）

| 报告键 | 类型 | 值来源 | 组装行号 |
|---|---|---|---|
| `ok` | `bool` | FTS5 虚表能否创建 | `:219` |
| `protocol_version` | `str` | `PROTOCOL_VERSION` (`src/octop_memory/adapters/bridge/__init__.py`) | `:220` |
| `octop_memory_version` | `str` | `octop_memory.__version__` | `:221` |
| `python_version` / `python_executable` | `str` | `platform.python_version()` / `sys.executable` | `:222-223` |
| `sqlite_version` | `str` | `sqlite3.sqlite_version` | `:224` |
| `fts5` / `fts5_error` | `bool` / `str|null` | 探测结果与 `sqlite3.OperationalError` 文本 | `:225-226` |

### 4.3 `--config-json` / 编辑器子进程 / 轮询参数字典

| 出入向项 | 精确键 / 规则 | 源码锚点 |
|---|---|---|
| `--config-json` 顶层组 | `profile`、`mode`、`recall`、`capture`、`privacy`、`llm`、`extraction` 七组，非 dict 组回落 `{}` | `src/octop_memory/adapters/bridge/server.py:306-314`、`src/octop_memory/application/config.py:9-19`,`:94-107` |
| 桥 CLI 参数 | `--probe`、`--namespace`、`--db-path`、`--backend`、`--dsn-env`、`--log-level`、`--host-files-root`、`--host-files-allow`、`--host-files-poll-interval`、`--config-json` | `src/octop_memory/adapters/bridge/server.py:52-136` |
| 编辑器 env | `EDITOR` → `VISUAL` → `"vi"`，`shlex.split(...)[0]` 后 `shutil.which` 解析 | `src/octop_memory/adapters/cli/page_cmd.py:209-216` |
| 编辑器 argv | `[editor_resolved, str(tmp_path)]`，固定列表、`check=False`，禁止 `shell=True` | `src/octop_memory/adapters/cli/page_cmd.py:223` |
| 编辑器输入/输出 | 临时 `.md` 文件写入 `page.summary_markdown`，回读 `new_body`；无变化直接返回 | `src/octop_memory/adapters/cli/page_cmd.py:217-235` |
| 编辑落库 | `apply_entity_page_user_edit(entity_id, summary_markdown=new_body)` + `append_journal` | `src/octop_memory/adapters/cli/page_cmd.py:237-242` |
| 轮询载荷 | `root` + `include_globs`（`DEFAULT_HOST_FILE_GLOBS`）+ `interval=30.0` | `src/octop_memory/adapters/bridge/server.py:264-278`、`src/octop_memory/application/host_files.py:70` |
| 配置路径覆盖 | `--config` → `set_config_path(Path)` → `_ConfigPathState.override` | `src/octop_memory/_config_io.py:23-44` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增 JSON-RPC 方法或改错误码**：改 `src/octop_memory/adapters/bridge/handlers.py:28-35` 的常量与 `:51-63` 分发表 → 更新 [MCP 与 RPC 契约](../../contracts/api/mcp-and-rpc.md) 与 [错误码字典](../../contracts/error-codes.md) → 跑 `pytest tests/test_bridge_server.py tests/test_bridge_dashboard.py`。
- **修改 `--config-json` 组名**：同步 `src/octop_memory/adapters/bridge/server.py:306-314`、`src/octop_memory/application/config.py:94-107` 的 `coerce_runtime_config` 与 `src/octop_memory/adapters/cli/openclaw_cmd.py:170` 的插件配置生成，避免宿主传了但 Runtime 静默丢弃。
- **特殊协议陷阱**：stdio 帧**必须一行一个 JSON 对象**，多行或带换行会触发 `-32700`；`page edit` 用 `shlex.split` 只取第一个 token 且经 `shutil.which` 解析以规避命令注入（`src/octop_memory/adapters/cli/page_cmd.py:210-216`），不要改成 `shell=True`；`--probe` 必须在无 `--namespace`、无 extras 的裸安装上可运行（`src/octop_memory/adapters/bridge/server.py:187-199`）。
- **诚实边界**：OpenClaw TS 外壳、宿主编辑器与 Octop 服务端实现不在本仓内，见 [认知边界声明](../../operations/boundary.md)；`--probe` 只证明本机 SQLite 具备 FTS5，不证明线上配置生效。
