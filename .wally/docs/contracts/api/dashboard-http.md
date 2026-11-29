---
kind: api-contract
scope: dashboard-http-api
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/dashboard/server.py, src/octop_memory/adapters/dashboard/static/index.html, src/octop_memory/adapters/cli/dashboard.py, pyproject.toml, docs/agent/KNOWN_RISKS.md]
symbols: [app, connect, stats, _safe_db_path, _safe_table_name, doConnect, switchTab, dashboard_cmd]
upstream: [contracts/api-reference.md, architecture/ui-and-cli.md]
downstream: [operations/pitfalls-and-adr.md, operations/boundary.md]
---

# 本地 Dashboard HTTP 逐接口契约（14 个端点）

本页展开 `src/octop_memory/adapters/dashboard/server.py:39` 的 FastAPI 应用全部 14 个端点。该 Dashboard 是**源码检出专用的本地只读诊断工具**，直接 `import sqlite3` 查询而不走 `Memory`/`MemoryRuntime`（`server.py:1-7`），属架构约定中的既有例外（`docs/agent/KNOWN_RISKS.md:79-80`）。其模块被 wheel 排除（`pyproject.toml:63-67`），仅 `[dashboard]` extra + 源码检出可用（`src/octop_memory/adapters/cli/dashboard.py:29`）。前端是无构建原生 HTML/JS（`src/octop_memory/adapters/dashboard/static/index.html:202`）。

## 1. 公共约定与安全边界

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 鉴权 | 无（本地进程），CORS `allow_origins/methods/headers=["*"]` | `src/octop_memory/adapters/dashboard/server.py:41-43` |
| 传输 | 直连 `sqlite3`，不经 `Memory`、不触发 LLM / 嵌入依赖 | `src/octop_memory/adapters/dashboard/server.py:1-7` |
| 静态资源 | `/static` 挂 `StaticFiles`（`:45`），`/` 返回 `index.html`（`:248`） | `:45` / `:248` |
| 公共查询参数 | `db_path`（必填）、`namespace`（必填）；列表端点另有 `page`（`ge=1`）、`page_size`（`ge=1,le=100`） | `:259-260` / `:360-361` |
| 路径安全 | `_safe_db_path` 校验防止路径穿越；`_safe_table_name` 用后缀白名单限制表名 | `:263` / `:277` |
| 命名空间规范化 | `_norm_ns` 生成表前缀 | `:270` |
| 错误包络 | FastAPI `HTTPException(status_code, detail=中文说明)`；DB 不存在返回 404（`:264-267`） | `:263-267` |
| 分布边界 |  wheel 排除 dashboard 模块，PyPI 安装不提供该命令 | `pyproject.toml:63-67` / `docs/agent/KNOWN_RISKS.md:79-80` |

## 2. 连接与元数据端点

| 方法 / 路径 | 入参 | 出参 | 源码锚点 |
|---|---|---|---|
| `GET /` | 无 | 返回 `static/index.html` | `src/octop_memory/adapters/dashboard/server.py:248` |
| `GET /api/connect` | `db_path`, `namespace` | `{"ok":true,"db_path","namespace","ns_prefix","tables":{"raw_events":bool,"candidates":bool,"atoms":bool,"journal":bool,"episodes":bool}}` | `:257-290` |
| `GET /api/stats` | `db_path`, `namespace` | 各层计数（Raw Events / 活跃 Atoms / 已废弃 Atoms / 待审 Candidates / Episodes / 最近 Capture） | `:293` / `static/index.html:218-223` |
| `GET /api/defaults` | 无 | 默认 db_path / namespace | `:668` |
| `GET /api/namespaces` | `db_path` | 可用命名空间列表 | `:680-682` |

## 3. 数据列表端点（全部带分页）

| 方法 / 路径 | 专属过滤参数 | 出参要点 | 源码锚点 |
|---|---|---|---|
| `GET /api/raw_events` | `session_id`, `event_type` | 分页 L0 事件 | `src/octop_memory/adapters/dashboard/server.py:356-363` |
| `GET /api/candidates` | `status`, `candidate_type` | 分页 L1 候选 | `:392-399` |
| `GET /api/atoms` | `include_deprecated`（默认 `False`）, `importance` | 分页 L2 事实 | `:428-435` |
| `GET /api/atoms/{atom_id}` | path `atom_id` | 单条 atom 详情 | `:463-467` |
| `GET /api/journal` | `action`, `actor` | 分页 L4 决策日志 | `:505-512` |
| `GET /api/episodes` | `emotion` | 分页 L2.5 情景记录 | `:541-547` |

公共分页参数：`page`（默认 `1`，`ge=1`）、`page_size`（默认 `20`，`le=100`）；`db_path` 与 `namespace` 必填。列表返回的列名受 `_STATS_ALLOWED_COLS`（`src/octop_memory/adapters/dashboard/server.py:32`）白名单约束，防止任意列排序注入。

## 4. 写操作端点（3 个）

| 方法 / 路径 | 入参 | 出参与副作用 | 源码锚点 |
|---|---|---|---|
| `PATCH /api/candidates/{candidate_id}` | path `candidate_id`；query `db_path`, `namespace`；body `status`（`Body(..., embed=True)`） | 更新候选状态，返回更新结果 | `src/octop_memory/adapters/dashboard/server.py:578-583` |
| `DELETE /api/atoms/{atom_id}` | path `atom_id`；query `db_path`, `namespace` | 删除/停用 atom，返回删除结果 | `:611-615` |
| `DELETE /api/raw_events/{event_id}` | path `event_id`；query `db_path`, `namespace` | 删除 L0 事件 | `:640-644` |

> **高危提醒**：这三个端点直接写 SQLite，绕过 `Memory` 的 `mutation_version` 条件写回与 journal 审计（见 [高危雷区](../../operations/pitfalls-and-adr.md)）。生产排障不应把它们当作业务写入模板；`docs/agent/PROJECT_MAP.md:219` 明确新逻辑须走库 API。

## 5. 前端动作 → 端点绑定矩阵

| UI 动作（`index.html`） | 绑定端点 | 反馈机制 |
|---|---|---|
| `#btn-connect` → `doConnect()`（`:202`） | `GET /api/connect` | 更新 `#conn-badge`（`:179`）、`#ns-switcher`（`:210`）、`#db-path-hint`（`:213`） |
| `switchTab('raw_events'\|'candidates'\|'atoms'\|'journal'\|'episodes')`（`:228-232`） | 对应 `/api/{layer}` 列表端点 | 渲染 `#data-table`（`:237`）与 `#pagination`（`:241`） |
| `.ns-select` → `switchNamespace()`（`:210`） | `GET /api/namespaces` | 切换命名空间后刷新 stats 与列表 |

## 6. 共变耦合与新增端点清单（Agent Co-Change Playbook）

1. 新增端点：在 `src/octop_memory/adapters/dashboard/server.py` 加 `@app.*` → 复用 `_safe_db_path` / `_safe_table_name` / `_norm_ns` → 在 [入向接口全集](../api-reference.md) 与本页补表 → 前端 `static/index.html` 加 `switchTab` 分支或按钮 → 跑 `pytest tests/test_dashboard_api.py`。
2. 改查询参数：`Query(...)` 定义（如 `:360-361` 的 `page_size` 上限 100）→ 同步 `static/index.html` 的分页控件 → `tests/test_dashboard_api.py`。
3. 改写操作：必须评估是否绕过了 `mutation_version` 与 journal；新增业务写入应改走 `Memory` API 而非直连 SQL。
4. 改 CORS / 静态挂载：`src/octop_memory/adapters/dashboard/server.py:41-45`；静态资源无构建与版本号参数，无需缓存破坏步骤。
5. 必跑回归：`pytest tests/test_dashboard_api.py tests/test_bridge_dashboard.py`；Dashboard 不在 wheel 内，须在源码检出验证。
