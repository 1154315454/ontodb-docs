# RBAC 概述

OntoDB 内置认证与授权，三档形态可按环境选择（详见上游 README.zh「认证与权限」）。

## 三种形态

| 形态 | 启动 | 适用 |
|------|------|------|
| A. 不开认证 | 不加 `--auth` | 内网演示、本地开发 |
| B. API Key 三档 | `--auth --api-keys-file config/api_keys.json` | Community 快速上手 |
| C. 完整 RBAC | `--auth`（策略库接管） | Enterprise：User/Role、对象级 GRANT、审计 |

B 与 C 可衔接：存在 `api_keys.json` 时迁移进策略库，再继续用 RBAC 细化。

### API Key 三档（形态 B）

| Level | 允许 |
|-------|------|
| `ReadOnly` | SELECT、EXPLAIN、ANALYZE、MATCH、VECTOR SEARCH |
| `ReadWrite` | + INSERT/UPDATE/DELETE/UPSERT/IMPORT |
| `Admin` | + CREATE/DROP、BACKUP、FLUSH 等 |

传递方式：`Authorization: Bearer <key>` 或 `X-API-Key: <key>`。

## 形态 C 最小路径

```text
ontodb-server --data-dir <dir> --http 127.0.0.1:7912 --listen 127.0.0.1:7913 --auth
# 首启打印 admin token → 立刻存好
```

```sql
CREATE ROLE analyst;
CREATE USER alice WITH PASSWORD 'pw';
GRANT ROLE analyst TO alice;
GRANT READ ON NAMESPACE _default TO analyst;
```

生产注入：`--bootstrap-admin-token <secret>` 或 `AUTH_BOOTSTRAP_ADMIN_TOKEN`（不打印）。

## 判定语义（速记）

1. `_admin` 全放行  
2. 显式 `REVOKE` 拒绝  
3. `is_a` 继承：CLASS 授权默认覆盖子类；`ONLY` 收窄到类本身  
4. 否则拒绝  
5. 推理派生读：前提可读 ∧ 具备 `INFER`；explain 证据链脱敏  

管理面：HTTP `/api/admin/*`（用户/角色/授权/轮换）与 DDL（`ALTER USER` / `ROTATE TOKEN` / `SHOW GRANTS`）。

## 相关页面

- [用户、权限和角色](13-用户、权限和角色.md)
- [授予权限](14-授予权限.md)
- [数据脱敏](15-数据脱敏.md)
- [职责分离](17-职责分离.md)
- README：<https://github.com/jianzhuguo/ontodb/blob/main/README.zh.md>
