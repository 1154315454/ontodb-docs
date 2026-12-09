# 连接到 OntoDB 服务器

OntoDB 提供多协议入口；**应用与 SDK 优先 HTTP**，运维终端用 TCP CLI，存量 BI/驱动再按需开 PG/MySQL wire。

## HTTP（推荐 SDK）

HTTP **默认不监听**。须启动时传入 `--http <addr>` 或环境变量 `SERVER_HTTP`（常用 `127.0.0.1:7912` / `0.0.0.0:7912`）。开启后：

```text
http://<host>:7912
```

| 路径 | 用途 |
|------|------|
| `GET /api/health` | 健康检查 |
| `GET /metrics` | Prometheus |
| `POST /api/query` | OntoQL |
| `POST /api/semantic/*` | 语义 API |
| `/api/admin/*` | 管理面（认证开启后） |

```python
from ontodb import OntoDB
db = OntoDB("http://localhost:7912", api_key="...")
print(db.health())
```

```bash
curl -s http://127.0.0.1:7912/api/health
```

## TCP CLI（默认 7913）

`--listen` / `SERVER_LISTEN` 默认 **`127.0.0.1:7913`**，供 `ontodb-cli` 使用。CLI 地址参数是 **`-a` / `--address`（`host:port`）**，没有 `--host` / `--port`：

```bash
ontodb-cli -a 127.0.0.1:7913
ontodb-cli -a 127.0.0.1:7913 -q "SHOW CLASSES"
```

Docker 默认 `CMD` 未覆盖 `--listen` 时，容器内仍为 `127.0.0.1:7913`，宿主机映射无效；生产容器 / K8s / Helm 常显式 `--listen 0.0.0.0:7913`。
**统一约定：7913 = TCP CLI，不是默认 PostgreSQL wire。**

## PostgreSQL Wire（可选）

**不是**默认占用 7913。通过 `--pgwire <addr>` 或 `PGWIRE_LISTEN` 单独开启，地址自定。语法仍是 OntoQL 子集。详见 [PostgreSQL 协议](../09-集成/06-PostgreSQL%20协议.md)。

```bash
# 仅当服务器以 --pgwire 0.0.0.0:7915 启动时
psql -h 127.0.0.1 -p 7915 -U ontodb
```

## MySQL Wire（可选）

`--mysql` / `MYSQL_LISTEN`；仅启用后才监听。Compose 示例常映射 **7914**，但进程未加 `--mysql` 时映射无用。

## 认证

| 模式 | 启动方式 | 说明 |
|------|----------|------|
| 无认证 | 省略 `--auth` | 仅限内网演示 |
| API Key | `--auth` + keys 文件等 | 社区快速启用 |
| 完整 RBAC | `--auth`（策略库接管） | 企业用户/角色/授权 |

请求头：`Authorization: Bearer <key>` 或 `X-API-Key: <key>`。详见 [启用身份验证](../07-管理指南/11-启用身份验证.md)。

## 快速自检

```bash
curl -f http://127.0.0.1:7912/api/health
ontodb-cli -a 127.0.0.1:7913 -q "SELECT 1"
# 若未开 --pgwire，下方应失败——属预期
# psql -h 127.0.0.1 -p 7913
```

## 相关链接

- 快速入门：[01-快速入门.md](01-快速入门.md)
- [CLI 概述](../08-工具/04-CLI%20概述.md)
- [HTTP REST](../09-集成/08-HTTP%20REST.md)
