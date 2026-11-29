---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, SERVER.md, src/octop_memory/server/app.py, src/octop_memory/server/config.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/storage/backends/namespace.py, src/octop_memory/_config_io.py, src/octop_memory/adapters/dashboard/server.py, src/octop_memory/adapters/cli/server_cmd.py, scripts/deploy-openclaw.sh, plugins/harness/install.sh, .github/workflows/release.yml, CONTRIBUTING.md]
symbols: [build_app, load_server_config, resolve_space, sqlite_database_path, _default_db_path, serve, dashboard_cmd, EXPORT_TABLES]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md]
---

# 部署产物、进程拓扑与持久化目录契约

`octop-memory` 是可嵌入 Python 库，不是常驻集群服务：运行形态分为「同进程库」（Python host / Hermes）、「stdio 子进程」（OpenClaw TS shell 拉起 `octopmemory-bridge`）、「独立 HTTP MCP 服务」（`octop-memory serve`）与「源码检出专用 Dashboard」。本页记录镜像/包构建产物、进程边界与运行期磁盘目录树契约；纯库仓库不虚构服务拓扑。配置键见 [配置手册](../contracts/configuration.md)，鉴权边界见 [接入层](../architecture/api-and-mcp-service.md)。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与运行用户约束 |
|---|---|---|
| `pyproject.toml`（`[build-system]` hatchling，`pyproject.toml:1-3`） | `octop_memory` wheel + sdist | wheel 仅 `src/octop_memory`，排除 `adapters/dashboard` 与 `cli/dashboard.py`（`pyproject.toml:63-67`） |
| `pyproject.toml:70-85`（sdist allowlist） | 可重建 wheel 的源码发行包 | 仅含 `src/octop_memory`、`pyproject.toml`、README/CN、LICENSE、CHANGELOG、AGENTS、CONTRIBUTING、SECURITY、`docs/README.md`； tests、plugins、CI 目录留在源码仓 |
| `Makefile:59-72`（`make build` / `uv build`） | `dist/*.whl` + `dist/*.tar.gz` | 先清理 `dist/` 与 `build/`，再 `uv build --out-dir dist .` |
| `Makefile:76-97`（`make publish`） | 上传 PyPI / TestPyPI | `PYPI_TOKEN` 或交互输入；`twine upload`，凭据不落库 |
| `.github/workflows/release.yml:56-69` | 发布流水线产物 | `make install → make test → make build`，注入 `TEST_POSTGRES_DSN` |
| `pyproject.toml:89-91`（console scripts） | `octop-memory`（CLI）、`octopmemory-bridge`（stdio） | 分别指向 `adapters.cli:main` 与 `adapters.bridge.server:main` |
| `plugins/harness/install.sh:6-16` / `scripts/deploy-openclaw.sh` | 宿主 hook 安装脚本 | 按 `OCTOP_TERMINALS` / `OCTOP_MEMORY_URL` 等环境变量写宿主配置目录，不构建 Python 包 |

**无 Dockerfile / docker-compose**：仓库根未包含容器构建资产，独立服务以 `uvicorn.run(build_app())`（`src/octop_memory/adapters/cli/server_cmd.py:163-176`）直接启动，TLS 终止交由前置代理（`SERVER.md:155-161`）。

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

> Agent 编写涉及文件读写的逻辑前，必须严格对齐以下运行期磁盘层次（全部相对用户 home）。

```text
~/.octop-memory/
├── config.json                       # load_config() 的 DEFAULTS 深合并基础 (src/octop_memory/_config_io.py:19-20 / :62-78)
├── memory.db                         # CLI 默认 SQLite 主库 (_config_io.py:50-52)
├── control.db                        # 独立服务控制库 (server/config.py:24)
├── spaces/<space_id>.db              # 每个 space 独立库 (server/config.py:85-88)
└── chroma/                           # ChromaVectorIndex 默认持久化目录 (storage/vector/chroma.py:57)

~/.octopmemory/                       # bridge / OpenClaw 侧默认根（OCTOPMEMORY_HOME 可覆盖）
└── <namespace>/
    ├── memory.sqlite                 # _default_db_path (adapters/bridge/server.py:328-336)
    └── host_files 索引 sidecar       # 始终 SQLite，与 --backend 无关 (server.py:246-248)

宿主机 workspace/                     # 仅当 --host-files-root 设置时扫描
├── MEMORY.md / USER.md / DREAMS.md
├── memory/YYYY-MM-DD.md
└── topics/*.md / projects/*.md       # 默认 glob (docs/agent/PROJECT_MAP.md:388-391)

导出产物（不入源码控制）
├── *.jsonl / *.jsonl.gz              # 版本化 JSONL (operations/migration/export.py:1-18)
└── *.hmpkg                           # 便携包 (README.md:164)
```

- SQLite 用表前缀隔离 namespace（`src/octop_memory/storage/backends/namespace.py:10` `normalize_namespace`）；PostgreSQL 用共享 `octop_memory` schema 的 namespace 列（`SERVER.md:41-45`）。
- `HostFilesIndex` 是独立 SQLite sidecar，即使 PG 记忆后端也用它（`docs/agent/KNOWN_RISKS.md:74`）；只接受安全相对 Markdown glob，拒绝锚点、隐藏路径与 `..`（`PROJECT_MAP.md:390-391`）。
- 控制库当前仅支持 SQLite（`SERVER.md:157`），PG 控制库尚未实现。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与端口/协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| 入向 HTTP MCP | `POST /mcp/`，默认 `127.0.0.1:8790` | `src/octop_memory/server/app.py:110` / `src/octop_memory/server/config.py:45-46` | Bearer token + `X-Octop-Space` 绑定校验；仅 HTTP，TLS 交前置代理 |
| 入向 Admin | `GET/POST/PATCH/DELETE /api/admin/*` + `GET /healthz` | `src/octop_memory/server/admin.py:47` / `:67` | admin session，`write_transaction` 串行；`docs_url=None`（`:48`） |
| stdio 子进程 | `octopmemory-bridge` 由 OpenClaw TS shell spawn，stdin/stdout 行帧 | `src/octop_memory/adapters/bridge/server.py:144` / `adapters/bridge/__init__.py:1-27` | 无 TCP、无鉴权（同机）；`--dsn-env` 避免 DSN 出现在 argv（`:86-93`） |
| 本地 Dashboard | `127.0.0.1` + `--port` | `src/octop_memory/adapters/dashboard/server.py:39` / `cli/dashboard.py:123` | 本地只读诊断，CORS 全开，直连 SQLite；不在 wheel 内 |
| 浏览器拉起 | `threading.Thread(daemon=True)` | `src/octop_memory/adapters/cli/dashboard.py:123` | 延时 1.2 秒 `webbrowser.open`，不承载业务状态 |
| 出向网络（LLM） | `HTTPS` / 本地网关 `POST /chat/completions` | `src/octop_memory/ports/llm/openai_compat.py:158` | `timeout_seconds=60`、`max_retries=2`，凭据走 `api_key_env` |
| 出向网络（嵌入） | `POST /embeddings` / Ollama `/api/embeddings` | `src/octop_memory/storage/vector/embeddings.py:109` / `:175` | 超时 10 / 30 秒，无重试 |
| 出向网络（向量库） | Chroma HTTP `host:8000` / Qdrant `url` | `src/octop_memory/storage/vector/chroma.py:71` / `qdrant.py:60` | `VECTOR_ERRORS` 内降级空列表 |
| 出向网络（委托复核） | `OCTOP_CODEX_REVIEW_URL` HTTPS/loopback | `plugins/harness/octopmemory_harness/installer.py:748` | 仅 `octop` 模式启用 |
| 子进程（编辑器） | `$EDITOR`/`$VISUAL`/`vi` + 临时文件 | `src/octop_memory/adapters/cli/page_cmd.py:209` / `:223` | `subprocess.run([...], check=False)`，固定 argv 列表 |

`serve` 的 lifespan（在 `src/octop_memory/server/app.py:98-107` 的 `build_app` 内）用 `AsyncExitStack` 管理 MCP session manager，退出时 `registry.close()` 与 `control.close()`；bridge 在 `finally` 中 `host_files.stop()`（`src/octop_memory/adapters/bridge/server.py:287-294`）。

## 4. 发布与兼容性约束

- 版本 `1.0.7`（`pyproject.toml:6`），Python `>=3.12`（`:9`），核心依赖 `dependencies = []`（`:12`）；可选组见 [配置手册](../contracts/configuration.md)。
- wheel 排除 Dashboard（`pyproject.toml:63-67`），因此 `pip install "octop-memory[dashboard]"` 不提供 `dashboard` 命令（`README.md:147`）；sdist 用 allowlist 防本地工具/数据库评估产物泄漏（`:70-85`）。
- 旧名迁移与路径兼容见 `docs/integrations.md#renaming-and-migrating-existing-installations`；checkpoint 格式维护仅支持 SQLite（`CONTRIBUTING.md` 的 checkpoint maintenance 节）。
- PG 旧 `harness_memory` 模式（0.9.6–0.9.11）在开库时自动拷贝，冲突需显式 `merge_legacy_schema`（见 [高危雷区](pitfalls-and-adr.md)）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改磁盘目录布局：`src/octop_memory/_config_io.py:47-59`、`src/octop_memory/server/config.py:85-88`、`src/octop_memory/adapters/bridge/server.py:328-336` 必须同步，否则 CLI/bridge/serve 三套入口指向不同库文件。
2. 改 console scripts：`pyproject.toml:89-91` → 同步 `Makefile`、`SERVER.md:49-61` 与 [CLI 命令契约](../contracts/api/cli-commands.md)。
3. 改 sdist allowlist：`pyproject.toml:70-85` → 跑 `make build` 后检查 `dist/*.tar.gz` 内容，确认未纳入测试日志/向量结果/会话记录。
4. 改监听端口/路径：`src/octop_memory/server/config.py:14-18` 与 `src/octop_memory/server/app.py:110` → 同步 `SERVER.md:9-13`、MCP 客户端配置与 `tests/test_server.py`。
5. 改进程边界：新增宿主适配器须复用 `MemoryRuntime`，不得新建第二套守护服务；在 [模块依赖矩阵](../architecture/module-dep-matrix.md) 登记并跑 `pytest tests/test_architecture_boundaries.py`。
