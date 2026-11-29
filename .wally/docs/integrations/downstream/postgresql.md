---
kind: downstream-contract
scope: postgresql
status: draft
origin: generated
source_paths: [src/octop_memory/storage/backends/postgres.py, src/octop_memory/storage/backends/postgres_pool.py, src/octop_memory/storage/backends/postgres_legacy.py, src/octop_memory/storage/backends/postgres_checkpoint_retention.py, src/octop_memory/storage/backends/namespace.py, src/octop_memory/core.py, src/octop_memory/server/config.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/storage/driver_errors.py, pyproject.toml]
symbols: [PostgresMemoryBackend, PostgresPoolLease, BUSINESS_POOL_SIZE, CHECKPOINT_POOL_SIZE, _configure_business, _resolve_memory_backend, resolve_space, SearchIndexUpgradeRequired, LockNotAvailable, PoolClosed]
upstream: [integrations/index.md, architecture/data-and-adapter.md]
downstream: []
---

# 下游出向接口契约：PostgreSQL

`postgresql` 是服务器部署的可选关系存储后端，承担与 SQLite 同等的 L0–L4 持久化职责；协议是 psycopg3 参数化 SQL + 共享连接池，无 HTTP 成功码，成功判定为游标执行不抛 `psycopg.Error`。本仓业务封装文件是 `src/octop_memory/storage/backends/postgres.py` 与 `postgres_pool.py`（`sql` 标识符组装、`Jsonb` 序列化、`conninfo_to_dict` 归一化都在这里，非通用 BaseAdapter）；后端工厂见 [数据与传输底座](../../architecture/data-and-adapter.md)，连接凭据链见 [配置项全集](../../contracts/configuration.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_memory/storage/backends/postgres.py` | 参数化 SQL、`psycopg.sql` 标识符、`Jsonb` 组装层 |
| 底层传输/池 | `psycopg`、`psycopg_pool.ConnectionPool` | `src/octop_memory/storage/backends/postgres.py:14-16`、`postgres_pool.py:16-19` |
| 可选依赖 | `psycopg[binary]>=3.1`、`psycopg-pool>=3.2` | `pyproject.toml:28` |
| 端点与凭据配置键 | `backend_config["dsn"]`；桥侧只从 `--dsn-env`（默认 `OCTOP_MEMORY_DSN`）环境变量读取 | `src/octop_memory/server/config.py:74-80`、`src/octop_memory/adapters/bridge/server.py:85-93`,`:251-257` |
| 默认 DSN | `postgresql://localhost/octop_memory` | `src/octop_memory/_config_io.py:53-55`、`src/octop_memory/server/config.py:25` |
| 公共 schema / search_path | `octop_memory` 共享 schema，`SET search_path TO octop_memory, public` | `src/octop_memory/storage/backends/postgres_pool.py:43-47` |
| 隔离机制 | namespace-first 键（非 SQLite 表前缀） | `src/octop_memory/storage/backends/namespace.py:7`、`docs/agent/PROJECT_MAP.md:355` |
| 池常量 | 业务池 8、检查点池 4、超时 30s、最多 64 等待、max_idle 600s、min_size 0 | `src/octop_memory/storage/backends/postgres_pool.py:21-25`,`:67` |
| 下游成功判定 | 游标执行/事务提交不抛 `psycopg.Error`；失败由 `DRIVER_ERRORS` 元组判定可降级 | `src/octop_memory/storage/driver_errors.py:13-21` |
| 索引升级异常 | `SearchIndexUpgradeRequired` | `src/octop_memory/storage/backends/postgres.py:1302` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `PostgresMemoryBackend`（构造） | `_resolve_memory_backend` 后端工厂 | 全部读写链路装配 | `src/octop_memory/core.py:2235` |
| `Memory(backend="postgres", backend_config={"dsn":...})` | `SpaceRegistry._open` | 独立服务 space 打开 | `src/octop_memory/server/registry.py:50-63` |
| `Memory(..., {"dsn": dsn})` | stdio 桥 `main`（PG 分支） | OpenClaw 服务器部署 | `src/octop_memory/adapters/bridge/server.py:251-258` |
| `resolve_space` | `SpaceRegistry.space` / admin `create_space` | space 存储解析 | `src/octop_memory/server/config.py:59-91` |
| `conninfo_to_dict` | `PostgresPoolLease` 池键归一化、`ControlStore.matches_storage` | 连接设置比对与池共享 | `src/octop_memory/storage/backends/postgres_pool.py:17`、`src/octop_memory/server/control.py:79-90` |
| `LockNotAvailable` / `PoolClosed` | 检查点保留与池释放 | 维护任务 | `src/octop_memory/storage/backends/postgres_checkpoint_retention.py:13`、`postgres_pool.py:19` |
| `legacy schema 合并` | `postgres_legacy.py` | 1.0 之前 `harness_memory` 迁移 | `src/octop_memory/storage/backends/postgres_legacy.py:35` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 / 类别 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `_configure_business(conn)` | `SET search_path TO octop_memory, public` | 会话设置 | 每池初始化一次 | `src/octop_memory/storage/backends/postgres_pool.py:43-47` |
| 2 | `PostgresPoolLease`（池租约） | `ConnectionPool(min_size=0, max_size=..., open=False)` | 连接管理 | 引用计数释放，仅最后一个 lease 关闭池 | `src/octop_memory/storage/backends/postgres_pool.py:58-74` |
| 3 | `PostgresMemoryBackend` 全量 CRUD + FTS/GIN | 参数化 `SELECT/INSERT/UPDATE/DELETE` | 读写 | 参数化占位符，禁止拼接值 | `src/octop_memory/storage/backends/postgres.py:14-20` |
| 4 | `tune_checkpoint_autovacuum(dsn)` | PG 表级 autovacuum 参数 | 写 | 需显式传入 dsn | `src/octop_memory/pipeline/lifecycle/vacuum.py:641` |
| 5 | `legacy_group_schema` / `merge_legacy_schema` | 旧 `harness_memory` 表探测与合并 | 读写 | `dry_run=True` 默认 | `src/octop_memory/core.py:1309-1335`、`src/octop_memory/storage/backends/postgres_legacy.py:35` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `Memory(backend="postgres", backend_config=...)` → 连接配置字典

#### A. 发往后端的组装字典表

```json
{
  "dsn": "postgresql://localhost/octop_memory",
  "backend": "postgres",
  "namespace": "demo"
}
```

| 字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `backend_config.dsn` | `str` | 必填 | `postgresql://localhost/octop_memory` | 由 CLI `--dsn` / `OCTOP_MEMORY_DSN` / config.json 覆盖 | `src/octop_memory/server/config.py:74-80` |
| `backend` | `str` | 必填 | `"sqlite"` | `resolve_space` 白名单只允许 `sqlite|postgres` | `src/octop_memory/server/config.py:69-71` |
| `namespace` | `str` | 必填 | `"default"` | 作为 SQL 谓词隔离键，非表前缀 | `src/octop_memory/_config_io.py:47-59` |
| `backend_config.db_path` | — | 禁止 | — | PG 分支显式拒绝 `db_path`，抛 `ValueError` | `src/octop_memory/server/config.py:75-77` |
| `control.postgres.dsn` | `str` | 控制库为 PG 时 | `postgresql://localhost/octop_memory` | `ControlConfig` | `src/octop_memory/server/config.py:25`,`:53` |
| `control.postgres.schema` | `str` | 可选 | `octop_memory_control` | `ControlConfig` | `src/octop_memory/server/config.py:26`,`:54` |
| `--dsn-env` 间接键 | `str` | PG 桥必填 | `OCTOP_MEMORY_DSN` | `os.environ.get(args.dsn_env)`，空则 `SystemExit` | `src/octop_memory/adapters/bridge/server.py:85-93`,`:252-257` |

#### B. 池构造参数字典表

| 池参数键 | 类型 | 值 | 源码锚点 |
|---|---|---|---|
| `min_size` | `int` | `0`（空闲池可缩到零） | `src/octop_memory/storage/backends/postgres_pool.py:67` |
| `max_size` | `int` | 业务 8 / 检查点 4 | `src/octop_memory/storage/backends/postgres_pool.py:21-22` |
| `timeout` | `float` | `30.0` | `src/octop_memory/storage/backends/postgres_pool.py:23` |
| `max_waiting` | `int` | `64` | `src/octop_memory/storage/backends/postgres_pool.py:24` |
| `max_idle` | `float` | `600.0` | `src/octop_memory/storage/backends/postgres_pool.py:25` |
| `row_factory` | callable | `dict_row` | `src/octop_memory/storage/backends/postgres_pool.py:18` |
| `search_path` | `str` | `octop_memory, public` | `src/octop_memory/storage/backends/postgres_pool.py:46` |

### 4.2 CRUD → 参数化 SQL 与返回行解包

| 出入向项 | 精确规则 | 源码锚点 |
|---|---|---|
| 标识符组装 | `psycopg.sql` 组合表名/列名，值一律用 `%s` 占位符传参 | `src/octop_memory/storage/backends/postgres.py:15-16` |
| JSON 字段写入 | `psycopg.types.json.Jsonb` 包装 `payload`/`before`/`after` | `src/octop_memory/storage/backends/postgres.py:16` |
| 返回行解包 | `dict_row` 使每行为 `dict[str, Any]`，按 `row["..."]` 读列 | `src/octop_memory/storage/backends/postgres_pool.py:18` |
| FTS 检索 | PG 版本化 GIN 索引 + 有效性校验，未升级时抛 `SearchIndexUpgradeRequired` | `src/octop_memory/storage/backends/postgres.py:1302` |
| 事务边界 | 普通游标租短事务；显式事务持有一个连接与后端锁，不在半途重连 | `docs/agent/PROJECT_MAP.md:380-384` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 降级返回值 | 代码行号 |
|---|---|---|---|
| `psycopg.Error` | 驱动级失败 | 归入 `DRIVER_ERRORS` / `REPORTABLE_ERRORS`，桥侧映射为 `ERR_INTERNAL (-32603)` | `src/octop_memory/storage/driver_errors.py:13-21`,`:38` |
| `LockNotAvailable` | 检查点维护锁竞争 | 捕获后跳过/重试，不无限等待 | `src/octop_memory/storage/backends/postgres_checkpoint_retention.py:13` |
| `PoolClosed` | 池已关闭 | 由 lease 引用计数收口，仅最后一个释放真关闭 | `src/octop_memory/storage/backends/postgres_pool.py:19`,`:50-55` |
| `SearchIndexUpgradeRequired` | 旧索引缺文本投影 | 低层 raw search 抛异常；显式工具检索改返回 `upgrade_hint` | `src/octop_memory/storage/backends/postgres.py:1302`、`src/octop_memory/application/runtime.py:306` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给后端新增配置键**：改 `src/octop_memory/server/config.py:59-91` 的 `resolve_space` → 核对第 2 节 `SpaceRegistry._open`、`bridge/server.py:251-258`、`ControlStore.matches_storage` 三处调用点 → 更新 [配置项全集](../../contracts/configuration.md) 与 [参数组装与字段映射矩阵](../topology-and-mapping.md) → 跑 `pytest tests/test_server.py`。
- **修改 SQL 表结构或查询**：必须同时在 `src/octop_memory/storage/backends/sqlite.py` 保持同行为，并在 `tests/test_backend_parity.py` 加断言；PG 专有 SQL 只允许留在 `storage/backends/`（`docs/agent/PROJECT_MAP.md:41`）。
- **特殊协议陷阱**：PG 用 namespace-first 键而非表前缀，`db_path` 在 PG 分支会直接抛 `ValueError`（`src/octop_memory/server/config.py:75-77`）；同进程同连接设置的多个实例共享池，关闭一个实例不影响其他实例（`src/octop_memory/storage/backends/postgres_pool.py:50-55`）；定时 PG 维护无跨主机暂停能力，会跳过裁剪（`docs/agent/PROJECT_MAP.md:372`）。
- **凭据纪律**：含密码的 DSN 不得作为 CLI flag 或写入 config.json 经 argv 转发，只能由环境变量注入宿主进程（`src/octop_memory/adapters/bridge/server.py:85-93`），详见 [认知边界声明](../../operations/boundary.md) 与 [高危雷区](../../operations/pitfalls-and-adr.md)。
