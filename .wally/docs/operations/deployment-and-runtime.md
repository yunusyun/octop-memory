---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [pyproject.toml, Makefile, src/octop_memory/_config_io.py, src/octop_memory/server/config.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/cli/server_cmd.py, src/octop_memory/application/host_files.py, scripts/deploy-openclaw.sh, scripts/e2e_openclaw_test.sh, scripts/e2e_hermes_test.sh, .wally/config.json, SERVER.md, docs/integrations.md]
symbols: [build_app, serve, load_server_config, resolve_space, _default_db_path, DEFAULT_OPENCLAW_CONFIG, DEFAULT_HOST_FILE_GLOBS, list_sources, _probe_db, DEFAULTS, CONFIG_FILE]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md]
---

# 部署产物、进程拓扑与持久化目录契约

本仓是纯 Python 库 + 可选独立服务，**没有 Dockerfile / docker-compose 镜像资产**；构建产物是 wheel 与 sdist（`pyproject.toml:99-125`），运行期进程拓扑是「宿主同进程库 / stdio 桥子进程 / uvicorn 独立服务」三选一或并存。运行期磁盘目录树由 `~/.octop-memory/`、`~/.octopmemory/`、`~/.openclaw/`、`$HERMES_HOME/` 四组约定组成。构建与质量命令见 [构建与单测映射](dev-and-test.md)，配置项见 [配置全集](../contracts/configuration.md)。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与运行用户约束 |
|---|---|---|
| `pyproject.toml:99-104` wheel target | `octop_memory` 包 wheel | `packages=["src/octop_memory"]`；**排除** `adapters/dashboard` 与 `adapters/cli/dashboard.py` |
| `pyproject.toml:109-125` sdist target | 可重建 wheel 的源码分发包 | allowlist 仅含 `src/octop_memory`、`pyproject.toml`、README/许可、`docs/README.md`、`docs/integrations*`、`docs/agent/*.md`、banner 图 |
| `pyproject.toml:89-91` scripts | `octop-memory`、`octopmemory-bridge` 两个控制台入口 | 分别指向 `adapters/cli:main` 与 `adapters/bridge/server:main` |
| `Makefile:59-72` `make build` | `dist/` 下 wheel + sdist | 先清 `dist/`/`build/`，`uv build --out-dir dist .`；无 uv 时 `python -m build --no-isolation` |
| `Makefile:76-101` `make publish` | PyPI / TestPyPI 上传 | `PYPI_TOKEN` 环境变量或交互输入，禁止把 token 写进文件 |
| `pyproject.toml:26-61` optional-dependencies | 8 个可选 extra | `postgres`/`chroma`/`qdrant`/`embeddings`/`langgraph`/`langgraph-postgres`/`cli`/`server`/`dashboard` |

> 未找到 `Dockerfile`、`docker-compose.yml`、`sandbox-image/` 等镜像构建资产；部署走 `scripts/deploy-openclaw.sh` 的源码 checkout + `pip install -e ".[cli]"`（`scripts/deploy-openclaw.sh:131`），不是容器镜像发布。独立服务的 token/space 管理说明见 `SERVER.md`，OpenClaw / Hermes / Codex 宿主接入配置见 `docs/integrations.md`。

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

> Agent 编写涉及文件读写的逻辑前，必须严格对齐以下运行期磁盘层次。

```text
~/.octop-memory/                          # 主配置与主业务库（_config_io.py:19-20）
├── config.json                           # backend/namespace/sqlite/postgres/qdrant（_config_io.py:47-59）
├── memory.db                             # 默认 SQLite 业务库
├── control.db                            # 独立服务 space/token/session 控制库（server/config.py:24）
├── spaces/{space_id}.db                  # 每 space 一个 SQLite 文件（server/config.py:85-90）
└── chroma/                               # 可选 Chroma 持久目录（storage/vector/chroma.py:57）

~/.octopmemory/{namespace}/               # stdio 桥默认数据根（bridge/server.py:328-336）
├── memory.sqlite                         # 业务库
└── host-files 索引库                     # HostFilesIndex 独立 SQLite（application/host_files.py）

~/.openclaw/                              # OpenClaw 宿主（adapters/cli/openclaw_cmd.py:33-36）
├── openclaw.json                         # 插件配置，含 plugins.entries.octopmemory.config
├── extensions/                           # 插件安装目录
└── workspace-{OPENCLAW_PROFILE}/         # 宿主 Markdown 根（openclaw_cmd.py:585）

$HERMES_HOME/                             # Hermes 宿主（operations/migration/portable/sources.py:32）
├── octopmemory.json                      # 插件配置
├── octopmemory/memory.sqlite            # 默认数据文件
└── memories/                             # 宿主 Markdown（topics/*.md、projects/*.md）

{workspace}/journals/                     # digest 导出（service.py:312-315）
├── daily/{period_key}.md                 # daily 放子目录，顶层保持可扫
└── {period_key}.md                       # weekly/monthly
```

`DEFAULT_HOST_FILE_GLOBS = ("topics/*.md", "projects/*.md")` (`src/octop_memory/application/host_files.py:70`) 只扫白名单内的安全相对 Markdown glob，拒绝锚点、隐藏路径与 `..`（`docs/agent/PROJECT_MAP.md:388-392`）。SQLite 按规范化表前缀隔离 namespace，PG 用共享 `octop_memory` schema 的 namespace-first 键（`src/octop_memory/storage/backends/namespace.py:7`）。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与端口/协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| 入向监听（独立服务） | `HTTP 127.0.0.1:8790` + `/mcp/` 与 `/api/admin` | `src/octop_memory/adapters/cli/server_cmd.py:166-178`、`server/app.py:110` | Bearer 令牌鉴权；`server.host/port` 来自 `server/config.py:15-18` |
| 入向 stdio | 宿主进程 stdin/stdout 行帧 | `src/octop_memory/adapters/bridge/server.py:144-164` | 一行一 JSON 对象；stderr 走宿主日志通道 |
| 本地子进程 | 外部编辑器 `$EDITOR` | `src/octop_memory/adapters/cli/page_cmd.py:209-223` | `shlex.split` + `shutil.which` 解析，固定 argv 列表，禁止 `shell=True` |
| 后台线程 | HostFilesIndex 轮询（默认 30s） | `src/octop_memory/adapters/bridge/server.py:121-125`,`:278` | `finally: host_files.stop()` (`:291-293`) |
| 出向网络（LLM / Embedding） | HTTPS `/chat/completions`、`/embeddings` | `src/octop_memory/ports/llm/openai_compat.py:158-170`、`storage/vector/embeddings.py:109-119` | 60s/10s 超时、2 次重试；凭据走 `api_key_env`/`OPENAI_API_KEY` |
| 出向网络（PG） | psycopg3 TCP 到 DSN | `src/octop_memory/storage/backends/postgres.py:14-16`、`postgres_pool.py:21-25` | 业务池 8 / 维护池 4，64 排队，30s checkout；DSN 只从环境变量读 |
| 出向网络（向量库） | Chroma HTTP 8000 / Qdrant 6333 | `src/octop_memory/storage/vector/chroma.py:69-76`、`qdrant.py:78-84` | 可选 extra；失败 `VECTOR_ERRORS` 降级 |
| 出向网络（部署脚本） | `git clone/pull` HTTPS/SSH | `scripts/deploy-openclaw.sh:102-115` | `REPO_URL` 显式提供，非镜像发布 |

## 4. 部署脚本与 E2E 验证入口

| 入口 | 精确命令 / 行为 | 源码锚点 | 边界说明 |
|---|---|---|---|
| OpenClaw 部署 | `REPO_URL=... ./scripts/deploy-openclaw.sh` | `scripts/deploy-openclaw.sh:25-26`,`:102-131` | 幂等重跑升级；`.wally/config.json:4-13` 标注无 rollback、无版本验收门禁、无凭据基线，`readiness: pending` |
| 部署自检 | `octop-memory openclaw doctor --openclaw-config ... --extensions-dir ...` | `.wally/config.json:6` | 步骤 7 的 doctor 为非阻断 `|| warn`，不能确认版本 |
| OpenClaw E2E | `scripts/e2e_openclaw_test.sh`，DB 取 `OCTOPMEMORY_DB` | `scripts/e2e_openclaw_test.sh:36` | 真宿主脚本，不是单测 |
| Hermes E2E | `scripts/e2e_hermes_test.sh`，`HERMES_HOME` 指向临时目录 | `scripts/e2e_hermes_test.sh:96-137` | 临时目录用完清理 |
| 集成门禁 | `make all` | `.wally/config.json:16` | CI 只按步骤退出码判定，无覆盖率阈值/聚合门禁定义 |
| 桥环境探针 | `octopmemory-bridge --probe` | `src/octop_memory/adapters/bridge/server.py:187-230` | 只校验本机 SQLite FTS5 与版本，FTS5 不可用退出码 1 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增运行期目录：同步 `src/octop_memory/_config_io.py:47-59` 的 `DEFAULTS`、`src/octop_memory/server/config.py:22-26` 的 `ControlConfig`、本页第 2 节目录树与 [认知边界声明](boundary.md) 的黑盒清单。
2. 修改监听地址/端口：改 `src/octop_memory/server/config.py:14-18` 后复核 [配置全集](../contracts/configuration.md) 第 3 节与 `octop-memory serve --host/--port` (`server_cmd.py:163-178`)，并确认 `TokenAuthMiddleware` 仍挂载在 `/mcp/` (`server/app.py:110`)。
3. 调整 wheel/sdist 包含清单：改 `pyproject.toml:99-125` 后跑 `pytest tests/test_agent_docs.py`（校验 sdist allowlist）与 `make build`，避免把 `adapters/dashboard` 或本地工具泄漏进发布包。
4. 变更子进程/线程边界：确认 `page_cmd.py:223` 的 argv 固定列表与 `bridge/server.py:291-293` 的 `stop()` 在所有退出路径执行，并同步 [可观测性与故障定位](runbook-and-observability.md) 的信号表。
