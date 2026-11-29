---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop_memory/adapters/cli/__init__.py, src/octop_memory/_config_io.py, src/octop_memory/application/config.py, src/octop_memory/server/config.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/cli/dashboard.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/adapters/cli/openclaw_cmd.py, src/octop_memory/core.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/operations/migration/portable/doctor.py, src/octop_memory/operations/migration/portable/adopter.py, plugins/harness/octopmemory_harness/installer.py, plugins/harness/octopmemory_harness/cli.py, plugins/harness/octopmemory_harness/hook_scripts/lib/octop-memory-client.mjs, plugins/harness/octopmemory_harness/hook_scripts/lib/octop_ingest.py, plugins/harness/octopmemory_harness/hook_scripts/codex/user-prompt-recall.mjs, plugins/harness/octopmemory_harness/hook_scripts/claude-code/stop-capture.mjs, plugins/harness/octopmemory_harness/hook_scripts/dsh/stop-capture.mjs, plugins/harness/octopmemory_harness/hook_scripts/dsh/memory-target.mjs, plugins/harness/octopmemory_harness/hook_scripts/kiro/stop-capture.mjs, plugins/harness/install.sh, plugins/hermes/octopmemory/install_lib.py, plugins/openclaw/octopmemory/src/config.ts, .github/workflows/ci.yml, pyproject.toml, docs/agent/PROJECT_MAP.md, SERVER.md]
symbols: [DEFAULTS, load_config, MemoryRuntimeConfig, DEFAULT_RECALL_CFG, DEFAULT_CAPTURE_CFG, DEFAULT_PRIVACY_CFG, DEFAULT_EXTRACTION_CFG, normalize_extraction_rule, load_server_config, resolve_space, _parse_bridge_config, DEFAULT_LLM_API_KEY_ENV, _default_db_path]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, integrations/downstream/openai-compat-llm.md]
---

# 配置项、环境变量与动态开关全集

本页 100% 归档源码中 `os.environ` / `os.getenv` / Click `envvar` / Node `process.env` / shell `${VAR:-default}` 读取的全部环境变量，以及运行时持久化配置字典与覆盖优先级链。凭据安全规则与未配置时的降级行为见 [数据与适配层](../architecture/data-and-adapter.md)，独立服务的 JSON 配置结构见 `SERVER.md:17-31`。

## 1. 配置覆盖优先级链

`单次接口显式参数` > `进程环境变量（Click envvar / os.environ）` > `~/.octop-memory/config.json`（`DEFAULTS` 深合并）> `代码硬编码默认值`。解析入口：`src/octop_memory/adapters/cli/__init__.py:94-111` 与 `src/octop_memory/_config_io.py:62-78`；`DEFAULTS` 定义于 `src/octop_memory/_config_io.py:47-59`（`backend=sqlite`、`namespace=default`、`sqlite.db_path=~/.octop-memory/memory.db`、`postgres.dsn=postgresql://localhost/octop_memory`、`qdrant.url=http://localhost:6333`）。独立服务另叠加 `spaces` 映射下具体 space_id 的配置与显式 backend 设置（`src/octop_memory/server/config.py:59`）。

## 2. 进程环境变量全集（100% 扫描）

### A. 核心库 / CLI / Bridge / 服务

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `OCTOP_MEMORY_CONFIG` | `str` | 无 | 否 | `--config` 覆盖配置文件路径 | `src/octop_memory/adapters/cli/__init__.py:57` |
| `OCTOP_MEMORY_BACKEND` | `str` | `sqlite` | 否 | `--backend`，`Choice(["sqlite","postgres"])` | `src/octop_memory/adapters/cli/__init__.py:65` |
| `OCTOP_MEMORY_DB` | `str` | `~/.octop-memory/memory.db` | 否 | SQLite 库路径；Dashboard 复用同名变量 | `src/octop_memory/adapters/cli/__init__.py:70` / `src/octop_memory/adapters/cli/dashboard.py:33` |
| `OCTOP_MEMORY_DSN` | `str` | `postgresql://localhost/octop_memory` | PG 必填 | PG 连接串；bridge `--dsn-env` 默认名（`src/octop_memory/adapters/bridge/server.py:86-93`），DSN 绝不作为 CLI 标志 | `src/octop_memory/adapters/cli/__init__.py:71` / `src/octop_memory/adapters/bridge/server.py:252` |
| `OCTOP_MEMORY_NAMESPACE` | `str` | `default` | 否 | 命名空间隔离键 | `src/octop_memory/adapters/cli/__init__.py:72` |
| `OCTOP_MEMORY_DASHBOARD_PORT` | `int` | — | 否 | Dashboard 监听端口 | `src/octop_memory/adapters/cli/dashboard.py:47` |
| `OCTOP_MEMORY_CHECKPOINT_DEDUP` | `str` | `"1"` | 否 | `!= "0"` 时启用 checkpoint 去重 | `src/octop_memory/core.py:2177` |
| `OCTOPMEMORY_LLM_API_KEY` | `str` | 无 | 否 | `api_key_env` 默认值；缺 key 时远程端点 401、本地网关不发鉴权头 | `src/octop_memory/ports/llm/openai_compat.py:39` / `:101` |
| `OPENAI_API_KEY` | `str` | `""` | OpenAI 嵌入必填 | `OpenAIEmbeddingProvider` 的 key，缺失抛 `ValueError` | `src/octop_memory/storage/vector/embeddings.py:91` |
| `OCTOPMEMORY_HOME` | `str` | `~/.octopmemory` | 否 | bridge 默认 SQLite 库根目录（该目录下按 namespace 分层存放 `memory.sqlite`） | `src/octop_memory/adapters/bridge/server.py:334` |
| `HERMES_HOME` | `str` | `~/.hermes` | 否 | portable 来源发现 / doctor / adopter 的 Hermes 家目录 | `src/octop_memory/operations/migration/portable/doctor.py:34` / `src/octop_memory/operations/migration/portable/adopter.py:58` / `plugins/hermes/octopmemory/install_lib.py:17` |
| `OPENCLAW_PROFILE` | `str` | `""` | 否 | `openclaw print-config` 读取的宿主 profile | `src/octop_memory/adapters/cli/openclaw_cmd.py:585` |
| `EDITOR` / `VISUAL` | `str` | 回落 `vi` | 否 | `page edit` 调起的编辑器（`subprocess.run`，`page_cmd.py:223`） | `src/octop_memory/adapters/cli/page_cmd.py:209` |
| `TEST_POSTGRES_DSN` | `str` | `postgresql://localhost/octop_memory_test` | 测试必填 | PG 行为测试真实连接；未设或不可达时用例 skip 而非通过 | `.github/workflows/ci.yml:38` / `tests/conftest.py:11` |

`server.host`=`127.0.0.1`、`server.port`=`8790`、`server.admin_enabled`=true、`control.sqlite.db_path`=`~/.octop-memory/control.db` 等为 JSON 配置键而非环境变量（`src/octop_memory/server/config.py:44-55`、`SERVER.md:17-31`）。`--config-json` 的 `llm` 块经 `_parse_bridge_config`（`src/octop_memory/adapters/bridge/server.py:297-314`）转 `MemoryRuntimeConfig`，见 [LLM 网关契约](../integrations/downstream/openai-compat-llm.md)。

### B. harness 终端安装器与 hook（`plugins/harness/`）

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `OCTOP_ENV_FILE` | `str` | `""` | 否 | 宿主机 env 文件路径，安装器 `setdefault` 注入（真实环境变量优先） | `plugins/harness/octopmemory_harness/installer.py:251` |
| `OCTOP_HOOK_WRAPPER` | `str` | `""` | 否 | PS/sh 安装器包装器选择 | `plugins/harness/octopmemory_harness/installer.py:261` |
| `OCTOP_CODEX_EXTRACTION` | `str` | `server` | 否 | ∈ `server\|codex\|octop`；非法值抛 `ValueError`（`:741`） | `plugins/harness/octopmemory_harness/installer.py:739` |
| `OCTOP_CODEX_PANEL_SYNC` | `0\|1` | `0` | 否 | 跟随面板发布的模式，需非只读安装 | `plugins/harness/octopmemory_harness/installer.py:745` |
| `OCTOP_CODEX_REVIEW_URL` | `str` | 未设置 | octop/panel-sync 必填 | 委托复核端点，要求 HTTPS 或 loopback（`:754`） | `plugins/harness/octopmemory_harness/installer.py:748` |
| `OCTOP_CODEX_READ_ONLY` | `0\|1` | 未设置 | 否 | `1` 时仅 `memory_get`，跳过 transcript capture | `plugins/harness/octopmemory_harness/installer.py:599` |
| `OCTOP_DSH_PROFILE` | `str` | `""` | 否 | DSH 目标 profile | `plugins/harness/octopmemory_harness/installer.py:811` |
| `OCTOP_USE_SYSTEM_CA` | `0\|1` | 未设置 | 否 | 使用系统 CA 而非内置证书 | `plugins/harness/octopmemory_harness/installer.py:1357` |
| `OCTOP_URL` / `OCTOP_TOKEN` / `OCTOP_SERVER_NAME` / `OCTOP_NODE` / `OCTOP_PROJECT_DIR` | `str` | — | 安装必填 | MCP 服务地址 / 凭据 / 名称 / node 绝对路径 / 项目目录；凭据不落库不回显 | `plugins/harness/octopmemory_harness/installer.py:1236-1248` |
| `OCTOP_HOOK_URL` | `str` | 回落 `OCTOP_URL` | 否 | hook 实际 POST 地址 | `plugins/harness/octopmemory_harness/installer.py:1237` |
| `OCTOP_TERMINALS` | `str` | `""` | 安装必填 | 目标终端集合（逗号分隔），CLI `--terminals` 默认取它 | `plugins/harness/octopmemory_harness/installer.py:1417` / `plugins/harness/octopmemory_harness/cli.py:59` |
| `OCTOP_CC_DIR` / `OCTOP_KIRO_DIR` / `OCTOP_DSH_DIR` / `OCTOP_CODEX_DIR` / `OCTOP_CURSOR_DIR` | `str` | — | 安装必填 | 各终端配置目录 | `plugins/harness/octopmemory_harness/installer.py:1403-1407` |
| `OCTOP_FILES_<HOST>` | JSON | — | 安装必填 | 每宿主待写文件清单（动态反射键）；实际键为 `OCTOP_FILES_CLAUDE_CODE` / `OCTOP_FILES_CODEX` / `OCTOP_FILES_CURSOR` / `OCTOP_FILES_KIRO` / `OCTOP_FILES_DSH` | `plugins/harness/octopmemory_harness/installer.py:1409` |
| `OCTOP_MEMORY_MCP_URL` / `OCTOP_MEMORY_MCP_TOKEN` / `OCTOP_TOKEN_HEADER` / `OCTOP_PYTHON` | `str` | 见左 | hook 必填 | MCP 端点 / token / 自定义头名（默认 `Authorization`）/ python 解释器 | `plugins/harness/octopmemory_harness/hook_scripts/lib/octop-memory-client.mjs:67-69` / `:313` |
| `OCTOP_RECALL_MAX_RESULTS` | `int` | `5` | 否 | user-prompt hook 的召回条数（`docs/agent/PROJECT_MAP.md:106`） | `plugins/harness/octopmemory_harness/hook_scripts/codex/user-prompt-recall.mjs:33` |
| `OCTOP_CAPTURE_DELAY_MS` / `OCTOP_CAPTURE_POLL_MS` / `OCTOP_CAPTURE_MAX_WAIT_MS` | `int` | `3000` / `1000` / `20000` | 否 | stop-capture 轮询与超时 | `plugins/harness/octopmemory_harness/hook_scripts/claude-code/stop-capture.mjs:14-16` |
| `OCTOP_CAPTURE_SYNC` | `0\|1` | 未设置 | 否 | `!= "1"` 时异步拉起子进程 | `plugins/harness/octopmemory_harness/hook_scripts/claude-code/stop-capture.mjs:28` |
| `OCTOP_HOOK_PAYLOAD_B64` | `str` | `""` | 否 | base64 编码的 hook 载荷，子进程继承 | `plugins/harness/octopmemory_harness/hook_scripts/claude-code/stop-capture.mjs:21` |
| `OCTOP_WORKER_CODEX_MODE` | `str` | — | 否 | Codex stop-capture 的 worker 模式 | `plugins/harness/octopmemory_harness/hook_scripts/codex/stop-capture.mjs` |
| `OCTOP_DSH_SESSIONS_ROOT` / `OCTOP_KIRO_SESSIONS_ROOT` | `str` | `~/.dsh/sessions` / `~/.kiro/sessions` | 否 | 会话 transcript 根目录 | `plugins/harness/octopmemory_harness/hook_scripts/dsh/stop-capture.mjs:43` / `kiro/stop-capture.mjs:18` |
| `OCTOP_CAPTURE_MODE` / `OCTOP_CAPTURE_MAX_TURNS` / `OCTOP_MEMORY_SERVER` | `str`/`int` | `auto` / `25` / `""` | 否 | DSH 抓取模式、最大轮数、目标服务名 | `plugins/harness/octopmemory_harness/hook_scripts/dsh/stop-capture.mjs:96` / `:197` / `plugins/harness/octopmemory_harness/hook_scripts/dsh/memory-target.mjs:68` |
| `OCTOP_INGEST_BATCH_SIZE`（`BATCH_ENV`） | `int` | 内置默认 | 否 | 每条 hook 的 ingest 批量上限 | `plugins/harness/octopmemory_harness/hook_scripts/lib/octop_ingest.py:29` / `:36` |
| `OCTOP_MEMORY_URL` / `OCTOP_MEMORY_TOKEN` / `OCTOP_MEMORY_REPO` / `OCTOP_MEMORY_REF` / `OCTOP_PROJECT_DIR` / `OCTOP_TERMINALS` | `str` | 见左 | 否 | `install.sh` 的仓库/引用/凭据/终端覆盖 | `plugins/harness/install.sh:6-16` |
| `HERMES_SOURCE` / `HERMES_HOME` / `OCTOP_MEMORY_DIR` | `str` | — | 否 | E2E 脚本与部署脚本的宿主来源与目录 | `scripts/e2e_hermes_test.sh` / `scripts/deploy-openclaw.sh` |
| `USERNAME` | `str` | `""` | 否 | Windows `icacls` 授权用户 | `plugins/harness/octopmemory_harness/installer.py:292` |
| `OCTOP_CHECK_URL` / `OCTOP_CHECK_TOKEN` / `OCTOP_SELECT` / `OCTOP_PY` / `OCTOP_MEMORY_DEV_LLM_KEY` | `str` | — | 否 | 安装器自检、选择器、python 与开发 LLM key | `plugins/harness/octopmemory_harness/installer.py` |
| `OCTOP_CAPTURE_MAX_WAIT_MS` / `OCTOP_CAPTURE_POLL_MS`（cursor/kiro/dsh 变体） | `int` | `1000` / `20000` | 否 | 各宿主 stop-capture 共用同名键 | `plugins/harness/octopmemory_harness/hook_scripts/kiro/stop-capture.mjs:39-40` / `dsh/stop-capture.mjs:63-64` |

OpenClaw TS 侧 `OCTOP_MEMORY_DSN` 只作为 PG 连接串环境变量传入（`plugins/openclaw/octopmemory/src/config.ts:102`），与 CLI 同名变量约定一致（`README.md:123`）。

### C. 测试与 CI 专用

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `TEST_POSTGRES_DSN` | `str` | `postgresql://localhost/octop_memory_test` | PG 测试必填 | 真实 PG 连接；设置但不可达时 `pytest.fail`（`tests/conftest.py:16-17`），跳过不算通过 | `.github/workflows/ci.yml:38` / `tests/conftest.py:11` |
| `OCTOP_MEMORY_CHECKPOINT_DEDUP` | `str` | `"1"` | 否 | 测试与运行时共用的去重开关 | `tests/test_checkpoint_compaction.py` |
| `OCTOP_CAPTURE_SYNC` / `OCTOP_PYTHON` / `OCTOP_CODEX_*` | 见 B 节 | — | 否 | 安装器单测注入（非生产配置） | `plugins/harness/tests/test_codex_install.py:129` |

`pyproject.toml:34-62` 定义可选依赖组（`postgres` / `chroma` / `qdrant` / `embeddings` / `langgraph` / `cli` / `server` / `dashboard`），安装依赖本身不启用向量检索或模型抽取，须显式注入 `vector_index` / `embedding_provider` / `llm` 配置（`README.md:111`、`docs/agent/PROJECT_MAP.md:122-137`）。

## 3. 动态运行时 / 单实例策略开关表

`MemoryRuntimeConfig`（`src/octop_memory/application/config.py:10-19`）把配置分为 `profile` / `mode` / `recall` / `capture` / `privacy` / `llm` / `extraction` 六组，由 `coerce_runtime_config`（`:94`）归一化，`normalize_extraction_rule`（`:73`）把规则截断到 `MAX_EXTRACTION_RULE_CHARS = 2000`（`:70`）。

| 配置域 | 配置键（Key） | 类型 | 默认值 | 允许取值范围 | 生效时机与副作用 | 读写校验锚点（`路径:行号`） |
|---|---|---|---|---|---|---|
| `recall` | `default_max_results` / `default_corpus` | `int` / `str` | `5` / `"all"` | 正整数 / `all` 等 | Bridge 搜索缺省；`MemoryService.search()` 自己传参 | `src/octop_memory/application/config.py:23` / `:30` |
| `recall` | `min_token_coverage` | `float` | `0.0` | `0.0–1.0`（含） | 提高会丢弃改写命中；无效值回落 `0.0` | `:29` / `docs/agent/PROJECT_MAP.md:103` |
| `recall` | `raw_policy` / `host_files_policy` | `str` | `"fallback"` / `"include"` | `never\|fallback\|always` / `off\|include\|only` | 显式工具检索的多源策略；自动注入恒 atom-only | `:31-32` |
| `recall` | `layer_order` | `list[str]` | `["atom","host_file","page","raw"]` | 层名集合 | 套最终 limit 前的层排序 | `:33` |
| `capture` | `min_message_chars` / `include_roles` / `skip_memory_echo` | `int` / `list` / `bool` | `12` / `["user","assistant"]` / `true` | CJK 加权长度 | 过滤短消息与召回回显 | `:35-41` |
| `capture` | `include_tool_calls` / `include_tool_results` | `bool` | `false` | — | 捕获工具结果还需 `tool` 在 `include_roles` | `:38-39` |
| `privacy` | `redact_secrets` / `redact_patterns` / `store_raw_content` / `store_tool_payloads` | `bool`/`list`/`bool`/`bool` | `true` / `[]` / `true` / `false` | — | 影响后续 capture，不追溯改存量 | `:42-47` |
| `extraction` | `max_candidates` / `max_tokens` | `int` / `int\|None` | `20` / `None`（回落 2048） | 正整数 / 正数覆盖 | 候选预算与 completion token 帽 | `:48-54` |
| `extraction` | `keep_rules` / `skip_rules` | `str\|None` | `None` | 各 ≤2000 字符 | 空规则保留原 prompt 文本 | `:59-60` / `:73` |
| `extraction` | `promote` / `regen_pages` / `page_regen_limit` | `bool`/`bool`/`int` | `true` / `true` / `5` | — | 显式 extract 参数可覆盖两个开关 | `:61-63` |
| `extraction` | `journal_noop_heartbeat_minutes` | `int` | `1440` | 遗留键 | **已不再读取**（ADR-028），仅兼容旧宿主配置解析 | `:67` |
| `server` | `auto_upgrade_index` | `bool` | `true`（`registry.py:60`） | — | SQLite 空间打开时自动补索引 | `src/octop_memory/server/registry.py:60` |
| 控制库 | `admin_enabled` | `bool` | `true` | — | 关闭 Admin API 装配 | `src/octop_memory/server/config.py:48` |
| 宿主文件 | `--host-files-poll-interval` | `float` | `30.0` | 正数 | 守护线程扫描间隔 | `src/octop_memory/adapters/bridge/server.py:121-124` |

配置需重建实例才生效（Bridge `--config-json` 在启动时解析）；独立 MCP 的 `recall.min_token_coverage` 需改 JSON 后重启服务（`docs/agent/PROJECT_MAP.md:108-112`、`SERVER.md:100-106`）。

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址/模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 源码锚点 |
|---|---|---|---|---|
| OpenAI 兼容 LLM 网关 | `--config-json` 的 `llm.endpoint` / `model` / `model_heavy` | 优先 `api_key_env`（默认 `OCTOPMEMORY_LLM_API_KEY`）；内联 `api_key` 会出现在 `ps` 输出，不推荐 | `_build_llm_client` 返回 `NoopLLMClient`，抽取 `failure_reason`，capture/FTS 仍可用 | `src/octop_memory/ports/llm/openai_compat.py:39-46` / `:104` / `src/octop_memory/application/runtime.py:938` |
| OpenAI 嵌入端点 | `base_url` 默认 `https://api.openai.com/v1`，`model` 默认 `text-embedding-3-small` | `api_key` 或 `OPENAI_API_KEY`，异常内容含 key 不回显 | 缺 key 直接 `ValueError`，不降级 | `src/octop_memory/storage/vector/embeddings.py:83-97` |
| Ollama 嵌入端点 | `host` 默认 `http://localhost:11434` | 无鉴权 | 需本地 `ollama serve` 已运行 | `src/octop_memory/storage/vector/embeddings.py:157-166` |
| ChromaDB / Qdrant | `persist_directory` 默认 `~/.octop-memory/chroma`；Qdrant `url` 占位 `http://localhost:6333` | 无硬编码凭据；可选 `api_key` 由客户端构造 | `VECTOR_ERRORS` 内降级空列表，关系型后端照常 | `src/octop_memory/storage/vector/chroma.py:53-76` / `_config_io.py:56-58` |
| PostgreSQL | `postgres.dsn` / `OCTOP_MEMORY_DSN` / bridge `--dsn-env` | DSN 绝不作为 CLI 标志（argv 可见），只走环境变量或配置文件 | 未安装驱动时相关测试 skip 不算通过 | `src/octop_memory/adapters/bridge/server.py:86-93` / `:251-258` / `pyproject.toml:41-47` |
| 宿主 Octop 复核端点 | `OCTOP_CODEX_REVIEW_URL`（仅 octop 模式） | `OCTOP_TOKEN` 等凭据只在安装器进程内注入，不落库不回显 | 未配置即不启用委托复核 | `plugins/harness/octopmemory_harness/installer.py:748` / `:1236-1238` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增环境变量：在源码读取处定义 → 在本页第 2 节对应分组登记（含默认值与读取锚点）→ 同步 `SERVER.md` / `docs/agent/PROJECT_MAP.md:122-147` 的运行时设置表 → 更新 `.wiki-meta.json` 的 `fileToDocs` → 跑 `pytest tests/test_cli_config.py plugins/harness/tests/test_codex_install.py`（harness 侧）。
2. 改 `DEFAULTS` 或优先级链：`src/octop_memory/_config_io.py:47-78` 与 `src/octop_memory/adapters/cli/__init__.py:94-111` 必须同步，否则 CLI 与库内读取分叉；跑 `pytest tests/test_cli_config.py tests/test_bootstrap.py`。
3. 改 `DEFAULT_*_CFG`：`src/octop_memory/application/config.py:22-68` → 同步 `docs/agent/PROJECT_MAP.md:127-137`、[WF-02](../business/wf-recall.md) 阈值表与 `pytest tests/test_recall_pipeline.py tests/test_extraction_rules.py`。
4. 改凭据来源：绝不接受内联 `api_key` 作为默认路径；`llm.api_key_env` / `OPENAI_API_KEY` / `OCTOP_MEMORY_DSN` 的读取点必须保持「环境变量优先」，并在 [认知边界](../operations/boundary.md) 记录宿主机 env 文件不在 Git 仓内。
5. 改独立服务 JSON 键：`src/octop_memory/server/config.py:37-56` 与 `resolve_space`（`:59`）→ 同步 `SERVER.md:17-31` 与 [WF-05](../business/wf-space-token-admin.md)。
