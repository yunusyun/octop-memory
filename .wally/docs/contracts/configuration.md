---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop_memory/_config_io.py, src/octop_memory/application/config.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/server/config.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/adapters/cli/page_cmd.py, src/octop_memory/adapters/cli/openclaw_cmd.py, src/octop_memory/adapters/cli/dashboard.py, src/octop_memory/core.py, src/octop_memory/operations/migration/portable/doctor.py, src/octop_memory/adapters/cli/candidate_cmd.py, tests/conftest.py, docs/agent/PROJECT_MAP.md]
symbols: [DEFAULTS, load_config, save_config, set_config_path, MemoryRuntimeConfig, DEFAULT_RECALL_CFG, DEFAULT_CAPTURE_CFG, DEFAULT_PRIVACY_CFG, DEFAULT_EXTRACTION_CFG, coerce_runtime_config, normalize_extraction_rule, load_server_config, resolve_space, DEFAULT_LLM_API_KEY_ENV, MAX_EXTRACTION_RULE_CHARS]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md]
---

# 配置项、环境变量与动态开关全集

全仓配置分三层：进程环境变量（`os.environ.get` 与 Click `envvar`）、`~/.octop-memory/config.json` 持久化配置、以及 `MemoryRuntimeConfig` 五组运行时策略字典；另有 `server.json` 风格的服务端注册配置。密钥一律通过环境变量注入，禁止硬编码内部地址或把值写进 argv / 日志 / 文档。配置加载链见 [系统技术架构](../overview/system-architecture.md) 第 2 节，凭据边界见 [上下游集成总览](../integrations/index.md) 第 4 节。

## 1. 配置覆盖优先级链

`单次接口显式参数` > `CLI 标志` > `进程环境变量` > `config.json` > `代码 DEFAULTS`（`src/octop_memory/adapters/cli/__init__.py:94-111`）。`load_config()` 把 `DEFAULTS` 与文件做深合并，文件不存在或 JSON 解析失败时静默回退默认值（`src/octop_memory/_config_io.py:47-78`）；`--config` 通过 `set_config_path` 改 `_ConfigPathState.override` 单例（`_config_io.py:23-44`）。运行时策略由 `coerce_runtime_config` 把 dict 归一为 `MemoryRuntimeConfig`（`src/octop_memory/application/config.py:94-107`），**重建实例才生效**。

## 2. 进程环境变量全集（100% 扫描 `getenv` / `environ` / `envvar`）

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `OCTOP_MEMORY_CONFIG` | `str` | `~/.octop-memory/config.json` | 否 | 覆盖配置文件路径 | `src/octop_memory/adapters/cli/__init__.py:57` |
| `OCTOP_MEMORY_BACKEND` | `str` | `sqlite` | 否 | `Choice(["sqlite","postgres"])` | `src/octop_memory/adapters/cli/__init__.py:65` |
| `OCTOP_MEMORY_DB` | `str` | `~/.octop-memory/memory.db` | 否 | SQLite 库路径 | `src/octop_memory/adapters/cli/__init__.py:70`,`src/octop_memory/adapters/cli/dashboard.py:33` |
| `OCTOP_MEMORY_DSN` | `str` | `postgresql://localhost/octop_memory` | PG 桥必填 | PG 连接串，**只从环境变量读，不接受 CLI flag** | `src/octop_memory/adapters/cli/__init__.py:71`,`src/octop_memory/adapters/bridge/server.py:85-93`,`:252` |
| `OCTOP_MEMORY_NAMESPACE` | `str` | `default` | 否 | 记忆命名空间 | `src/octop_memory/adapters/cli/__init__.py:72`,`src/octop_memory/adapters/cli/dashboard.py:40` |
| `OCTOP_MEMORY_DASHBOARD_PORT` | `int` | 由 dashboard 命令决定 | 否 | 源码版 dashboard 监听端口 | `src/octop_memory/adapters/cli/dashboard.py:47` |
| `OCTOP_MEMORY_CHECKPOINT_DEDUP` | `str` | `"1"` | 否 | 设为 `"0"` 关闭新检查点引用写入去重（停机兼容） | `src/octop_memory/core.py:2177` |
| `OCTOP_MEMORY_DEV_LLM_KEY` | `str` | 无 | 开发态抽取必填 | `candidate extract --dev-llm` 的密钥来源 | `src/octop_memory/adapters/cli/candidate_cmd.py:76-88` |
| `OCTOPMEMORY_LLM_API_KEY` | `str` | 无 | 否 | `OpenAICompatClient` 默认密钥变量名 `DEFAULT_LLM_API_KEY_ENV` | `src/octop_memory/ports/llm/openai_compat.py:39`,`:101` |
| `OCTOPMEMORY_HOME` | `str` | `~/.octopmemory` | 否 | 桥默认 SQLite 路径与导入导出根目录 | `src/octop_memory/adapters/bridge/server.py:334-336` |
| `OPENAI_API_KEY` | `str` | `""` | OpenAI Embedding 必填 | `OpenAIEmbeddingProvider` 密钥 | `src/octop_memory/storage/vector/embeddings.py:91-97` |
| `EDITOR` / `VISUAL` | `str` | `vi` | 否 | `page edit` 外部编辑器，先 `shlex.split` + `shutil.which` 解析 | `src/octop_memory/adapters/cli/page_cmd.py:209-216` |
| `OPENCLAW_PROFILE` | `str` | `""` | 否 | 决定 `~/.openclaw/workspace-{profile}` 工作区路径 | `src/octop_memory/adapters/cli/openclaw_cmd.py:585` |
| `HERMES_HOME` | `str` | `~/.hermes` | 否 | portable 源发现与 adopt 目标根目录 | `src/octop_memory/operations/migration/portable/doctor.py:34`,`adopter.py:58` |
| `TEST_POSTGRES_DSN` | `str` | `postgresql://localhost/octop_memory_test` | 测试必填 | PG 行为测试连接串，未设则 PG 用例 skip | `tests/conftest.py:11-17`、`tests/test_postgres.py:33` |
| `REPO_URL` / `OCTOP_MEMORY_DIR` | `str` | `$HOME/octop-memory` | 部署脚本按需 | 部署脚本源码目录与克隆地址 | `scripts/deploy-openclaw.sh:25-26`,`:112-113` |
| `OCTOPMEMORY_DB` | `str` | `$HOME/.octopmemory/openclaw__default/memory.sqlite` | 否 | OpenClaw E2E 脚本数据库路径 | `scripts/e2e_openclaw_test.sh:36` |

宿主插件侧变量（由 `plugins/` 与宿主安装器读取，非本库 `src/` 代码）：`OCTOP_CODEX_EXTRACTION`（默认 `server`）、`OCTOP_CODEX_PANEL_SYNC`（默认 `0`）、`OCTOP_CODEX_REVIEW_URL`、`OCTOP_CODEX_READ_ONLY`、`OCTOP_RECALL_MAX_RESULTS`（默认 5）、`OCTOP_INGEST_BATCH_SIZE`，登记于 `docs/agent/PROJECT_MAP.md:106`,`:141-145` 与 `plugins/harness/README.md:70`；`WALLY_CODEX_STATE_DIR` / `WALLY_TOKEN_CLAIMS` 属 IDE 钩子工具，见 `.codex/hooks/_token_common.py:67`。

## 3. 动态运行时 / 单实例策略开关表

`MemoryRuntimeConfig` 五个分组字段定义于 `src/octop_memory/application/config.py:9-19`，默认值集中在 `DEFAULT_*_CFG`。

| 所属配置域 | 配置键（Key） | 类型 | 默认值 | 允许取值范围 | 生效时机与副作用 | 读写校验锚点（`路径:行号`） |
|---|---|---|---|---|---|---|
| `recall` | `default_max_results` | `int` | `5` | 正整数 | 桥搜索缺省上限 | `src/octop_memory/application/config.py:23`,`runtime.py:964-975` |
| `recall` | `min_token_coverage` | `float` | `0.0` | `0.0–1.0` 闭区间 | 查询词覆盖下限；`0.0` 关闭过滤，越高越易空结果 | `src/octop_memory/application/config.py:29`,`docs/agent/PROJECT_MAP.md:87-118` |
| `recall` | `default_corpus` / `raw_policy` / `host_files_policy` | `str` | `all` / `fallback` / `include` | `never|fallback|always`、`off|include|only` | 多源检索参与方式 | `src/octop_memory/application/config.py:30-32` |
| `recall` | `layer_order` | `list[str]` | `["atom","host_file","page","raw"]` | 层名列表 | 最终 limit 前的层排序 | `src/octop_memory/application/config.py:33`,`runtime.py:1188-1193` |
| `capture` | `min_message_chars` | `int` | `12` | 正整数（CJK 加权） | 过短消息不捕获 | `src/octop_memory/application/config.py:36`,`runtime.py:1077-1101` |
| `capture` | `include_roles` | `list[str]` | `["user","assistant"]` | 角色列表 | 只捕获指定角色 | `src/octop_memory/application/config.py:37` |
| `capture` | `include_tool_calls` / `include_tool_results` / `skip_memory_echo` | `bool` | `false` / `false` / `true` | true/false | 工具字段与回显注入过滤 | `src/octop_memory/application/config.py:38-40` |
| `privacy` | `redact_secrets` / `redact_patterns` / `store_raw_content` / `store_tool_payloads` | `bool`/`list`/`bool`/`bool` | `true` / `[]` / `true` / `false` | 正则列表 | 捕获时脱敏与原文保留 | `src/octop_memory/application/config.py:42-47`,`runtime.py:1148-1175` |
| `extraction` | `max_candidates` / `max_tokens` | `int`/`int|None` | `20` / `None` | `None` 时用 2048 软上限 | 候选预算与 completion 上限 | `src/octop_memory/application/config.py:49-54` |
| `extraction` | `keep_rules` / `skip_rules` | `str|None` | `None` | `normalize_extraction_rule` 截断至 2000 字符 | 空规则保留原 prompt | `src/octop_memory/application/config.py:58-60`,`:70-91` |
| `extraction` | `promote` / `regen_pages` / `page_regen_limit` | `bool`/`bool`/`int` | `true` / `true` / `5` | 显式 extract 参数可覆盖 | 抽取后是否晋升/再生成脏页 | `src/octop_memory/application/config.py:61-63` |
| `extraction` | `journal_noop_heartbeat_minutes` | `int` | `1440` | 仅为兼容旧配置保留 | **当前代码不再读取** | `src/octop_memory/application/config.py:64-67` |
| `server` | `host` / `port` / `base_url` / `admin_enabled` | `str`/`int`/`str`/`bool` | `127.0.0.1` / `8790` / `""` / `true` | — | `uvicorn.run` 监听与 admin 开关 | `src/octop_memory/server/config.py:14-18`,`:44-49` |
| `control` | `backend` / `sqlite.db_path` / `postgres.dsn` / `postgres.schema` | `str` | `sqlite` / `~/.octop-memory/control.db` / `postgresql://localhost/octop_memory` / `octop_memory_control` | `sqlite|postgres` | 控制库连接 | `src/octop_memory/server/config.py:22-26`,`:50-55` |
| `server` | `auto_upgrade_index` | `bool` | `true` | true/false | SQLite space 打开时自动 `upgrade_search_index`，PG 跳过 | `src/octop_memory/server/registry.py:60-62` |
| `llm` | `endpoint` / `model` / `model_heavy` / `api_key_env` / `timeout_seconds` / `max_retries` | `str`/`str`/`str`/`str`/`float`/`int` | 无 / 无 / 回落 `model` / `OCTOPMEMORY_LLM_API_KEY` / `60.0` / `2` | — | `OpenAICompatClient.from_config` | `src/octop_memory/ports/llm/openai_compat.py:103-129` |

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址/模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 源码锚点 |
|---|---|---|---|---|
| LLM 网关 | `config.json` / `--config-json` 的 `llm.endpoint`（别名 `base_url`） | 优先 `api_key_env`（默认 `OCTOPMEMORY_LLM_API_KEY`），内联 `api_key` 会出现在 `ps` 输出 | `NoopLLMClient` 抛 `LLMClientError` → `failure_reason` | `src/octop_memory/ports/llm/openai_compat.py:39-46`,`:103-129`,`_protocol.py:95-114` |
| Embedding 服务 | `OpenAIEmbeddingProvider(base_url=...)` 默认 `https://api.openai.com/v1`；`OllamaEmbeddingProvider(host=...)` 默认 `http://localhost:11434` | `OPENAI_API_KEY` 或显式 `api_key`，缺失抛 `ValueError` | 未注入 `embedding_provider` 即不启用向量检索 | `src/octop_memory/storage/vector/embeddings.py:83-97`,`:157-166` |
| PostgreSQL | `OCTOP_MEMORY_DSN` / `config.json` 的 `postgres.dsn` | 含密码 DSN 只由环境变量注入宿主进程，不进 argv、config.json 转发、日志或文档 | 无 PG 时回落 SQLite 后端 | `src/octop_memory/adapters/bridge/server.py:85-93`,`:251-257` |
| Chroma / Qdrant | `persist_directory`/`host`/`url`/`path` 构造参数 | Qdrant `api_key` 构造参数，Chroma HTTP 模式无鉴权 | 未安装 extra 抛 `ImportError`；调用失败 `VECTOR_ERRORS` 降级 `[]` | `src/octop_memory/storage/vector/chroma.py:53-76`、`qdrant.py:60-92` |
| 宿主编辑器 | `EDITOR` / `VISUAL` | 先解析可执行路径，固定 argv 列表，禁止 `shell=True` | 回落 `vi` | `src/octop_memory/adapters/cli/page_cmd.py:209-223` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增环境变量：先在 `src/octop_memory/adapters/cli/__init__.py:54-73` 或对应读取点登记，再补本页第 2 节、[部署与运行时](../operations/deployment-and-runtime.md) 的进程边界表与 [认知边界声明](../operations/boundary.md) 的黑盒清单。
2. 改运行时配置键名/默认值：联动 `src/octop_memory/application/config.py:22-68`、`coerce_runtime_config` (`:94-107`)、`MemoryRuntime._recall_cfg/_capture_cfg/_privacy_cfg/_extraction_cfg` (`src/octop_memory/application/runtime.py:841-855`)、[参数组装与映射矩阵](../integrations/topology-and-mapping.md) 与 `docs/agent/PROJECT_MAP.md:85-137` 的配置参考，并跑 `pytest tests/test_cli_config.py tests/test_extraction_rules.py`。
3. 调整 `min_token_coverage`：standalone MCP 需改 server JSON 并**重启服务**（`docs/agent/PROJECT_MAP.md:103-118`）；Python `MemoryService.recall()` 是逐调用参数，不继承服务级阈值；缓存键必须含该值（`src/octop_memory/pipeline/recall/cache.py:44-56`）。
4. 修改凭据读取方式：确认 `api_key_env`/`--dsn-env` 间接注入链未被改成明文 argv，并同步 [错误码字典](error-codes.md) 的「未配置」错误分支与 [高危雷区](../operations/pitfalls-and-adr.md)。
