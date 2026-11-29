---
kind: workflow
scope: WF-05
status: draft
origin: generated
source_paths: [src/octop_memory/server/control.py, src/octop_memory/server/admin.py, src/octop_memory/server/config.py, src/octop_memory/server/registry.py, src/octop_memory/server/app.py, src/octop_memory/adapters/cli/server_cmd.py, src/octop_memory/storage/backends/namespace.py, SERVER.md]
symbols: [ControlStore, create_space, check_storage_namespace, create_token, authenticate, rotate, revoke, update_token, record_use, create_admin_code, redeem_admin_code, verify_session, build_admin_app, resolve_space, TokenAuthMiddleware, build_app, SpaceRegistry]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [architecture/api-and-mcp-service.md, operations/deployment-and-runtime.md]
---

# WF-05 · 独立服务的空间、令牌与管理员会话治理

`octop-memory serve` 把一套记忆库切成多个 space，每个客户端安装分配独立 token（token ID 拥有请求计数、capture 归属与吊销）。本流程覆盖 space 注册、token 签发/轮换/吊销/迁移、管理员一次性码兑换会话，以及每次 MCP 请求的 Bearer 校验。凭据只以 sha256 存库、明文仅创建/轮换时展示一次（`SERVER.md:63`）。逐端点契约见 [Admin HTTP 契约](../contracts/api/admin-http.md)，鉴权中间件见 [接入层](../architecture/api-and-mcp-service.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger A: space create (src/octop_memory/adapters/cli/server_cmd.py:25) / POST /api/admin/spaces (src/octop_memory/server/admin.py:99)
  -> require_session (admin.py:50) -> ControlStore.create_space (src/octop_memory/server/control.py:215)
       ├─ [guard] check_storage_namespace (control.py:247) 校验 SQLite 文件别名 / PG namespace 冲突
       ├─ [resolve] resolve_space (src/octop_memory/server/config.py:59) 选 sqlite/postgres 与 db_path/dsn
       └─ [persist] control.write_transaction() (control.py:138) 写 space 记录；冲突抛 SpaceConflictError (:24)
Trigger B: token create (src/octop_memory/adapters/cli/server_cmd.py:68) / POST /api/admin/spaces/{id}/tokens (admin.py:120)
  -> ControlStore.create_token (src/octop_memory/server/control.py:292) -> (Token, plaintext)
       └─ _new_token (control.py:53) + _hash (:49) 仅存 sha256，返回明文一次
Trigger C: 每次 MCP 请求 (src/octop_memory/server/app.py:36 TokenAuthMiddleware.__call__)
  ├─ [bearer] plaintext = auth[7:] (app.py:42)
  ├─ [authenticate] ControlStore.authenticate (control.py:341) -> 无效/吊销 401
  ├─ [space] X-Octop-Space 绑定校验 (app.py:50-53) -> 403
  ├─ [legacy] X-Octop-Agent-Id 存在 -> 400 (app.py:54-56)
  ├─ [record] ControlStore.record_use (control.py:400) 累加 token 请求计数
  └─ [context] 写 4 个 ContextVar (app.py:63-68) -> SpaceRegistry.call (src/octop_memory/server/registry.py:70)
Trigger D: 管理 UI 会话 (src/octop_memory/adapters/cli/server_cmd.py:135 auth code)
  -> create_admin_code (control.py:436, ttl 600s) -> POST /api/admin/session/exchange (admin.py:71)
       -> redeem_admin_code (control.py:446, session_ttl 7*86400) -> verify_session (control.py:472)
Trigger E: token 生命周期 (server_cmd.py:112/123 / admin.py:145/163/178)
  -> rotate (control.py:349) / revoke (control.py:363) / update_token (control.py:371)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 管理员会话 | `require_session`（`src/octop_memory/server/admin.py:50-54`） | session 为空或不含 `admin` scope | 抛 `HTTPException(401,"admin session required")` | 无写入 |
| 空间绑定 | `require_space`（`admin.py:56-58`） | `session.space_id not in {ALL_SPACES, space_id}` | 抛 `HTTPException(403,"session is bound to another space")` | 无写入 |
| 创建空间权限 | `create_space`（`admin.py:99-113`） | 非全局 admin 且目标 space 不存在 | 抛 `HTTPException(403,"creating a space requires a global admin session")` | 事务回滚 |
| 存储后端选择 | `resolve_space`（`src/octop_memory/server/config.py:69-71`） | `selected not in ("sqlite","postgres")` | 抛 `ValueError("unknown space storage backend")` | 不建库 |
| SQLite 覆盖限制 | `resolve_space`（`config.py:82-83`） | `overrides.keys() - {"db_path"}` 非空 | 抛 `ValueError("SQLite backend_config accepts only db_path")` | 不建库 |
| PG 参数限制 | `resolve_space`（`config.py:74-80`） | 覆盖含 `db_path` 或 `dsn` 非字符串 | 抛 `ValueError("db_path requires the sqlite backend")` / `"PostgreSQL dsn must be a string"` | 不建库 |
| 命名空间规范化 | `normalize_namespace`（`src/octop_memory/storage/backends/namespace.py:10`） | 小写 + 非 `a-z0-9_` → `_` | `team-blue` 与 `team_blue` 归一相同，注册拒绝冲突（SERVER.md:34-45） | 写 space 记录 |
| 注册冲突 | `create_space` / `SpaceConflictError`（`src/octop_memory/server/control.py:24` / `:215`） | 同 ID 绑定不同存储 | 抛 `409`；同 space 同库重试返回 200 且保留原名/连接/令牌（SERVER.md:127-129） | 无重复写入 |
| 令牌缺省 scope | `TokenCreate`（`src/octop_memory/server/admin.py:23-25`） | 默认 `["read","write"]` | `review` 需显式申请；scope 集合见 SERVER.md:63-65 | 写 token 记录 |
| 令牌迁移 | `patch_token`（`admin.py:145-161`） | `body.space_id != token.space_id` | 需对源与目标 space 都有权限，否则 403/404 | 下次请求起用新 space |
| 轮换/吊销 | `rotate` / `revoke`（`control.py:349` / `:363`） | 旧明文立即失效（`SERVER.md:57` / `:142`） | 下一次 MCP 请求 401；同空间其它 token 不受影响 | 更新 token 记录 |
| 一次性码 | `create_admin_code`（`control.py:436`） / `redeem_admin_code`（`:446`） | 码 TTL `600` 秒，会话 TTL `7*86400` 秒 | 过期/重复兑换 400 | 写 session |
| 遗留组清理 | `cleanup_legacy_groups`（`control.py:421`） | 升级旧控制库时把多 client_name / 已禁用条目对应 token 吊销 | 返回清理报告；须为每个安装重新签发凭据（SERVER.md:148-153） | 批量 revoke |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> code_issued: auth code 生成，TTL 600 秒
    code_issued --> session_active: redeem_admin_code 兑换 7 天会话
    code_issued --> expired: 超时未兑换
    session_active --> space_created: 全局会话 create_space
    space_created --> token_active: create_token 返回明文一次
    token_active --> rotated: rotate 生成新明文
    rotated --> token_active: 旧明文立即失效
    token_active --> moved: patch_token 修改 space_id
    moved --> token_active: 下次请求使用新空间
    token_active --> revoked: revoke 或遗留组清理
    revoked --> [*]
```

- **不可违反的业务不变量**：一个 token 只标识「一个 space 中的一个客户端安装」，Token ID 拥有请求计数与吊销归属（`docs/agent/PROJECT_MAP.md:39`）；明文只在创建/轮换时出现一次，库内仅存 `_hash`（`src/octop_memory/server/control.py:49`）；移动 token 需源与目标 space 双重权限（`admin.py:149-152`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 重复注册同 space 同库 | `create_space` / `check_storage_namespace`（`control.py:215` / `:247`） | 返回 200 且保留原 name/连接/令牌，不重置（SERVER.md:127-129） |
| 存储别名冲突 | `_same_sqlite_database`（`control.py:28`） / PG 连接参数比较 | 409 拒绝，客户端须先停止再签发（SERVER.md:128-135） |
| 并发写控制库 | `control.write_transaction()`（`control.py:138`） | 串行事务包裹 create/update/rotate/revoke，失败整体回滚 |
| 空间未注册却带 token | `TokenAuthMiddleware`（`src/octop_memory/server/app.py:57-59`） | 403 `token space is not registered` |
| 每空间并发 MCP 调用 | `SpaceRegistry.call`（`src/octop_memory/server/registry.py:70`） | 每 space 独立锁串行 `Memory`，不同 space 可并行 |
| 旧控制库升级 | `cleanup_legacy_groups`（`control.py:421`） | 折叠使用历史为 per-token 计数，可疑共享凭据全部吊销，需重新签发 |
| 健康检查 | `healthz`（`src/octop_memory/server/admin.py:67`） | 返回 `{"ok":true,"spaces":N}` 供探活，不依赖模型 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 控制库 schema 与事务：`src/octop_memory/server/control.py:148` `_init_schema` 与 `:138` `write_transaction`；新增字段须同步 `_token_payload`（`src/octop_memory/server/admin.py:205`）。
  2. 空间解析：`src/octop_memory/server/config.py:59` `resolve_space` 与 `src/octop_memory/storage/backends/namespace.py:10`；改规范化规则须核对 SERVER.md:34-45 的别名说明。
  3. 鉴权链：`src/octop_memory/server/app.py:36-73` 与 `src/octop_memory/server/registry.py:70`；改 header 约定须同步 SERVER.md:69-73 与全部 MCP 客户端配置。
  4. CLI 命令：`src/octop_memory/adapters/cli/server_cmd.py:20-163` 与 [CLI 命令契约](../contracts/api/cli-commands.md)。
  5. 必跑闭环回归单测：`pytest tests/test_server.py tests/test_dashboard_api.py tests/test_cli_entry.py tests/test_backend_parity.py`；PG 空间分支须真实 `TEST_POSTGRES_DSN` 且不得跳过。
