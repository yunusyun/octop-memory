---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: []
symbols: []
upstream: [INDEX.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

本页界定本套 `.wally/docs/` 已核验的源码快照边界、仓库外不可见的黑盒服务、静态代码分析局限与生成物可信度等级，防止 Agent 脑补仓外实现或把弱命中当字面证据。生成流程与门禁见 skill 规范 Wally CodeWiki Mode B，源码锚点纪律见 [术语与符号映射表](../overview/glossary.md) 与 [系统技术架构](../overview/system-architecture.md)。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c68318` @ `98518a5362cca1643735cf4b4581da0e06e7490b`（`git rev-parse HEAD`）。
- **生成模式与语言**：`FULL`（首次生成，无有效 `.wiki-meta.json` 基线）· `TARGET_LANG = zh-CN`。
- **已完整扫描的源码目录**：`src/octop_memory/` 全部 9 个二级包（`adapters/`、`application/`、`domain/`、`operations/`、`pipeline/`、`ports/`、`server/`、`storage/` 及根模块）、`tests/`、`evals/`、`examples/`、`plugins/`、`scripts/`、`docs/`、`assets/`、`.github/`、`.githooks/` 与根级构建/文档文件；逐项归档见 [组件技术架构总表](../architecture/index.md) 第 2 节，未映射源码目录为 `0`。
- **生成物可信度声明**：除显式标为 `origin: human` / `status: verified` 的人工精修页外，其余自动生成页均为 `status: draft`、`origin: generated`；本次扫描未发现任何受保护页，故 `skippedHumanPages` 为空。Agent 改动核心逻辑前必须按页内 `path:行号` 回读源码字面核验。
- **工作树状态**：生成时 `git status --short` 为空，源码为干净的已提交快照；文档产物由服务端统一提交推送，本轮不执行 `git commit` / `git push`。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓内存在出向调用封装或 CLI 调用，其**服务端内部实现不在本仓库内**；出向请求/响应字典契约已按本仓代码记录于 [上下游集成总览](../integrations/index.md)，远端内部逻辑严禁猜测。

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| OpenAI 兼容 LLM 网关 | `src/octop_memory/ports/llm/openai_compat.py:131-214` | chat-completions 请求字典键、重试集合、`choices[0].message.content` 解包 | 模型内部推理、真实限流配额、计费、远端鉴权策略 |
| Embedding 服务（OpenAI / Ollama） | `src/octop_memory/storage/vector/embeddings.py:107-184` | `input`/`prompt` 请求键、`embedding` 返回键、超时 | 向量模型实现、维度策略、服务端限流 |
| PostgreSQL 服务端 | `src/octop_memory/storage/backends/postgres.py:14-20`、`postgres_pool.py:21-25` | 参数化 SQL、`Jsonb`、池常量、schema 名 | 服务端版本、调优参数、真实连接上限、备份策略 |
| ChromaDB / Qdrant 服务端 | `src/octop_memory/storage/vector/chroma.py:90-145`、`qdrant.py:110-175` | 集合/点/过滤字典键与 `ids` 解包 | HNSW 内部实现、远端认证、集群行为；真实集成未验证（`README.md:111`） |
| OpenClaw TS 外壳 / `octopmemory-bridge` 宿主 | `src/octop_memory/adapters/bridge/server.py:144-164`,`:233-294` | stdio 行帧、35 方法分发表、`--probe` 报告键 | TS 插件调度、钩子生命周期、宿主进程管理 |
| Hermes / Codex / Claude Code 等终端宿主 | `plugins/harness/octopmemory_harness/installer.py`、`plugins/hermes/octopmemory/installer.py` | 安装器注册 MCP、transcript 捕获的仓内适配点 | 宿主内部 MCP 实现、钩子信任模型、UI 设置存储 |
| Octop / octop-harness 上游产品仓 | `docs/agent/PROJECT_MAP.md:150-219` | 跨仓职责划分与调用方向（本仓不 import 另两仓） | 另两仓源码、发布版本、面板与 Agent 调度实现 |
| 用户外部编辑器 `$EDITOR` | `src/octop_memory/adapters/cli/page_cmd.py:209-223` | 固定 argv、临时文件路径、返回码处理 | 编辑器自身行为与用户编辑内容 |
| 部署目标环境 | `scripts/deploy-openclaw.sh:102-131`、`.wally/config.json:4-13` | 源码 checkout、`pip install -e ".[cli]"`、`doctor` 自检 | 目标主机凭据、目录基线、回滚版本（配置标注 `readiness: pending`） |

## 3. 动态分发与运行期注入边界

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop_memory/adapters/bridge/handlers.py:51-63` | `method` 字符串 → handler 动态分发表 | 静态 Grep 搜不到调用方，改方法名必须同步 `application/dashboard_data.py:1170-1196` |
| `src/octop_memory/adapters/cli/__init__.py:114-142` | Click `main.add_command` 动态注册 26 组 | 命令全量清单只在此序列闭合 |
| `src/octop_memory/application/runtime.py:938-955` | 按 `llm` 配置字典构造具体 `LLMClient` | 配置存在 ≠ 模型已调用，抽取是否执行另见 `last_extract_run` meta |
| `src/octop_memory/core.py:2235` | `_resolve_memory_backend` 按字符串分发后端 | `backend` 值必须是 `sqlite|postgres`，否则 `resolve_space` 抛 `ValueError` |
| `src/octop_memory/core.py:91-118` | `vector_index` / `embedding_provider` 运行期注入 | 安装 extra 不启用向量检索，必须显式注入并 `ensure_collection` |
| `src/octop_memory/_config_io.py:62-78` | `config.json` 运行期读取与深合并 | 宿主机文件内容不在 Git 仓内，测试时用临时文件模拟 |
| `src/octop_memory/application/host_files.py:70` | `DEFAULT_HOST_FILE_GLOBS` 指向宿主 Markdown 快照 | 索引读快照而非实时文件，命中不证明语义治理已执行 |
| `src/octop_memory/adapters/bridge/server.py:264-278` | `HostFilesIndex.start_polling` 后台线程 | 运行环境根路径由 `--host-files-root` 决定，不在仓内 |

## 4. SOP 外部引用页清单与排除理由

与 SOP 共用 `.wally/docs/` 时，以下目录按 `references/subagent-and-meta.md` 第 5 节属于**外部权威引用页**：在 [INDEX.md](../INDEX.md) 中链接，不复制正文、不强加 8 键 YAML 头、不计入 `pageOrder` / `pageCount`。

| 外部引用页 | 归属 | 排除理由 |
|---|---|---|
| `.wally/docs/apis/_template.md`、`apis/index.md` | SOP API 契约模板/索引 | `wally-init` 预置的 SOP 专用占位页，由 SOP 流程维护 |
| `.wally/docs/sqls/README.md` | SOP 数据库/SQL 文档 | Profile 指定的现有权威文档 |
| `.wally/docs/unittest/unittest.md` | SOP 单测规范 | 同上 |
| `.wally/docs/integration_test/integration_test.md` | SOP 集成测试规范 | 同上 |
| `.wally/docs/devops/env.md`、`devops/test-env-deploy.md` | SOP 环境与部署规范 | 同上，含未填充占位文本，不属于 codewiki 管理页 |
| `.wally/profiles/project.md`、`.wally/config.json`、`.wally/core/*`、`.wally/versions/*` | SOP Profile / 工作区 / 版本规则 | 仓内 SOP 配置与规则，见 [部署与运行时](deployment-and-runtime.md) 第 4 节 |

本轮未发现任何 `origin: human` 或 `status: verified` 页面；`overview/system-architecture.md` 与 `integrations/index.md` 原为 `wally-init` 生成的 `status: draft` / `origin: generated` 薄骨架，已按 Mode B 规范增量补全为正文，不构成对人工页的覆盖。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增仓外依赖：先在 [上下游集成总览](../integrations/index.md) 第 3 节登记并创建 `integrations/downstream/` 下对应契约页，再补本页第 2 节黑盒表与 [领域术语表](../overview/glossary.md) 的术语条目，禁止只在正文口头提及。
2. 新增动态分发点：同步 [主干调用链全景](../overview/callchain-panorama.md) 第 3 节桥接表与 [高危雷区与 ADR](pitfalls-and-adr.md) 第 4 节，避免静态分析断链。
3. 推进 `commitHash` 基线：仅当整个基线范围已覆盖、无未解决漂移且源码为干净已提交状态时才可推进；部分更新或含未提交源码时保留旧值并附加检查记录，详见 `.wiki-meta.json` 的 `verification` 字段。
4. 文档语言与锚点：全站标题、表头、正文保持 `zh-CN`；源码符号、字典 Key、路径与 YAML 键保持原样；新增/移动文件后复核 [INDEX.md](../INDEX.md) 的相对链接与 [构建与单测映射](dev-and-test.md) 的 `tests/test_agent_docs.py` 校验。
