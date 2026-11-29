---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [docs/agent/PROJECT_MAP.md, README.md, SERVER.md, src/octop_memory/adapters/bridge/__init__.py, src/octop_memory/ports/llm/openai_compat.py, plugins/harness/octopmemory_harness/installer.py, src/octop_memory/application/path_projection.py]
symbols: [PROTOCOL_VERSION, OpenAICompatClient, _default_db_path, parse_path, octop_harness]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

本页界定这套 `.wally/docs/` 已核验的源码快照边界、仓库外不可见的黑盒服务、静态代码分析局限与生成物可信度等级，防止 Agent 脑补仓外实现或把语义近邻弱命中当成字面证据。所有自动生成页为 `status: draft`，改动核心逻辑前必须按页内 `path:行号` 回读源码字面核验。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c90221` @ `beeef99a05c4d317dbb890d73bafeef57343f417`（`FULL` 模式，工作树干净、无 `.wiki-meta.json` 基线）。
- **生成模式与已扫描目录**：全量扫描 `src/octop_memory/`（含 `adapters/` `application/` `domain/` `operations/` `pipeline/` `ports/` `server/` `storage/` 及其二级子目录）、`plugins/`（`harness` / `hermes` / `openclaw`）、`scripts/`、`evals/`、`examples/`、`docs/`、`tests/`、`.github/`、`Makefile`、`pyproject.toml`、`SERVER.md`、`README.md`、`AGENTS.md`。各目录归档见 [组件技术架构总表](../architecture/index.md) 的 Tier 1/2/3 表。
- **生成物可信度声明**：除人工编写或人工确认后的权威页外，其余页面均为 `status: draft` / `origin: generated`；本套文档未自称已核验，且不含任何人工精修受保护页（增量时遇此类页必须跳过不覆盖）。
- **工程知识权威源**：`docs/agent/`（PROJECT_MAP / DECISIONS / KNOWN_RISKS / TEST_MATRIX / GLOSSARY / HANDOFF / README_AUDIT）为英文工程源，本套中文页面只做路由与结构化提取，不复制其正文（`AGENTS.md` 的 Documentation language 约定）。
- **SOP 外部引用页**：`.wally/docs/` 下 `apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/` 属既有外部权威页，仅在 [INDEX.md](../INDEX.md) 链接，不复制正文、不强加 codewiki YAML 头，排除理由为「与 SOP 共用目录，避免两个 skill 互相漂写」。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓内存在出向调用封装或 CLI 调用，其**服务端内部实现不在本仓库内**（出向请求/响应字典契约已按本仓代码记录于 [上下游集成总览](../integrations/index.md)，但远端内部逻辑严禁猜测）。

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| OpenAI 兼容 LLM 网关（OpenAI / DeepSeek / Qwen / vLLM / LM Studio / 内部网关） | `src/octop_memory/ports/llm/openai_compat.py:158` | 请求字典键、鉴权头、重试状态集合、返回解包字段（[LLM 契约](../integrations/downstream/openai-compat-llm.md)） | 模型内部实现、真实限流配额、计费、结构化输出保证 |
| OpenAI / Ollama 嵌入端点 | `src/octop_memory/storage/vector/embeddings.py:109` / `:175` | 请求键 `input` / `prompt`、返回 `data[0].embedding` / `embedding`（[嵌入契约](../integrations/downstream/embedding-providers.md)） | 嵌入模型权重与维度策略（未知模型仅按本地表回落） |
| ChromaDB / Qdrant | `src/octop_memory/storage/vector/chroma.py:90` / `qdrant.py:110` | `upsert` / `query` / `search` 参数字典与返回 id（[向量库契约](../integrations/downstream/vector-index-backends.md)） | 真实索引实现与线上行为（当前仅 mock/fake 验证，`README.md:111`） |
| Octop / octop-harness 宿主 | `docs/agent/PROJECT_MAP.md:150-219` | 三仓协作边界、依赖关系、公开 API 消费点 | 宿主 UI、管理 API、调度策略、直接读表实现（本仓不实现） |
| Octop 委托复核端点 | `plugins/harness/octopmemory_harness/installer.py:748` | URL 前置条件与 `OCTOP_CODEX_REVIEW_URL` 校验 | 远端复核服务内部逻辑（本仓无服务端实现） |
| OpenClaw TS 插件 shell | `src/octop_memory/adapters/bridge/__init__.py:1-27` | stdio JSON-RPC 协议与 `PROTOCOL_VERSION` 握手 | TS 侧 hook 调度与 SDK 行为（`plugins/openclaw/octopmemory/src/` 仅部分在本仓） |
| 宿主机 USER.md / MEMORY.md / env 文件 | `src/octop_memory/application/path_projection.py:101` / `plugins/harness/octopmemory_harness/installer.py:251` | 虚拟路径解析、`OCTOP_ENV_FILE` 的 `setdefault` 注入 | 宿主机文件实际内容不在 Git 仓内，测试须用临时文件模拟 |
| PyPI / CI secrets | `Makefile:76-97` / `.github/workflows/release.yml` | `PYPI_TOKEN` 变量名与上传命令 | 真实凭据值一律不入库、不回显、不写日志 |

外部黑盒边界的诚实写法：**[外部黑盒：本仓未包含服务端实现]**。找不到字面实现时写「未找到」，绝不拼接猜测的字段名、错误码或跨仓调用边。

## 3. 动态分发与运行期注入边界

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop_memory/adapters/bridge/handlers.py:51` | `_dispatch` 字典把方法名映射到 handler，`build_dispatch` 再 `dict.update` 合并 25 个方法 | 静态 `Grep` 找不到显式 `def memory_search` 调用边时，须查该字典与 `src/octop_memory/application/dashboard_data.py:1170` |
| `src/octop_memory/adapters/bridge/server.py:297` | `--config-json` 运行期 JSON → `MemoryRuntimeConfig`，`_build_llm_client` 按配置动态选 `OpenAICompatClient` 或 `NoopLLMClient` | 配置模型不等于抽取已运行；profile 标签在 Python Runtime 不展开策略 |
| `src/octop_memory/application/path_projection.py:101` | `parse_path` 把以 `atom/` 开头的虚拟路径动态解析为 DB 记录 | 路径是投影，不是磁盘文件；勿按真实文件路径去读 |
| `plugins/harness/octopmemory_harness/installer.py:1409` | `OCTOP_FILES_<HOST>` 动态拼环境变量名读取文件清单 | 属运行期反射，静态扫描无法枚举全部键 |
| `src/octop_memory/server/app.py:63-68` | 4 个 `ContextVar` 在请求进入时注入 space/scopes/token/client | 工具函数不通过参数层层传递身份，静态调用图在此断链 |
| `src/octop_memory/ports/llm/openai_compat.py:101` | `api_key_env` 可指向任意环境变量名 | 真实环境变量名与值不在仓内 |
| `src/octop_memory/adapters/bridge/server.py:334` | `OCTOPMEMORY_HOME` 决定 SQLite 默认库根目录 | 宿主机目录布局须结合运行环境确认 |

## 4. 静态分析局限与可信度等级

- **调用图断链**：线程投递（`HostFilesIndex.start_polling`，`src/octop_memory/application/host_files.py:401`）、stdio 子进程（`adapters/bridge/server.py:144`）、JSON-RPC 动态分发、ContextVar 注入与 TS/Python 跨语言边界，静态 `Grep` 均无法给出完整边；显式连接见 [主干调用链全景](../overview/callchain-panorama.md) 的桥接表。
- **弱命中纪律**：语义近邻命中 ≠ 原词被覆盖。所有结论均以本页与各页 `path:行号` 的源码字面为准；抽检确认行号未越界、符号字面存在（`G3`）。
- **未验证项**：真实 Chroma/Qdrant 线上集成（`README.md:111`）、PG 用例跳过时的兼容性（`docs/agent/KNOWN_RISKS.md:42-45`）、跨仓协作验收（`docs/agent/PROJECT_MAP.md:150-219`）、PG checkpoint 剪枝跨主机协调（`KNOWN_RISKS.md:48-51`）。这些缺口不因本地单测绿而消失。
- **生成物等级**：`draft`。快照之外的提交、未提交源码、宿主机 env 文件与外部服务实现均不在本次核验范围内。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 推进基线：仅当整个基线范围已覆盖、无未解决漂移且知识对应干净的已提交源码时，才在 `.wiki-meta.json` 推进 `commitHash`；本仓工作树含新生成文档，服务端统一提交前不得用 HEAD 声称文档已纳入基线。
2. 新增外部黑盒：先在 [上下游集成总览](../integrations/index.md) 登记 → 在 `integrations/downstream/` 下新建对应下游的契约页并展开真实字典键 → 在本页第 2 节补行 → 同步 [认知边界](boundary.md) 与 `.wiki-meta.json` 的 `fileToDocs`。
3. 新增动态分发点：在 [主干调用链全景](../overview/callchain-panorama.md) 第 3 节桥接表登记投递方/接收方/载荷 → 同步本页第 3 节。
4. 修订可信度声明：本页第 1/4 节 → 同步 [INDEX.md](../INDEX.md) 的「人工精修保护」段与 `.wiki-meta.json` 的 `verification`。
5. 诚实规则：任何页出现「未找到」或「外部黑盒」时，不得为了通过门禁而虚构实现；跨仓边须附真实 `repo/path:行号` 证据，单仓模式不填 `repo_deps`。
