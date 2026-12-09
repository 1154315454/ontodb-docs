# MySQL 协议

OntoDB 可选启用 **MySQL 客户端协议**（`crates/onto-server/src/mysqlwire.rs`），便于用常见 MySQL 驱动做简单查询连通。

## 启用

```bash
ontodb-server --data-dir /data \
  --http 0.0.0.0:7912 \
  --listen 0.0.0.0:7913 \
  --mysql 0.0.0.0:7914 \
  --auth
```

环境变量：`MYSQL_LISTEN`。Compose 示例常将 **7914** 映射为 MySQL Wire。

## 连接

```text
主机: <ontodb-host>
端口: 7914   # 以你传入的 --mysql 为准
用户/密码: 按 --auth 与密钥/用户体系配置
```

```bash
mysql -h 127.0.0.1 -P 7914 -u alice -p
```

兼容握手与简单查询路径；**SQL 语义以 OntoDB / OntoQL 为准**，勿假设全量 MySQL 函数、存储过程、触发器或 `information_schema` 行为。

## 端口分工（勿混淆）

| 端口 / 参数 | 协议 |
|-------------|------|
| `--http` → 7912 | HTTP API（SDK / REST） |
| `--listen` → 默认 7913 | **TCP CLI**（`ontodb-cli`） |
| `--pgwire <addr>` | PostgreSQL wire（**可选**，地址自定） |
| `--mysql` → 常用 7914 | MySQL wire |

`docker-compose.yml` 注释把 7913 标成 PostgreSQL Wire，与二进制默认「7913=`--listen` TCP」不一致；以实际启动参数为准。

## 安全与实践

1. 生产启用 `--auth`；勿对公网裸露 7914。  
2. 经 TLS 终止（Nginx 等）或专用网络。  
3. ORM 首次接入只跑 `SELECT` / 简单 DDL 冒烟，再放开写入。  
4. 与 HTTP SDK 并存时，优先用 HTTP 做应用集成，MySQL 协议留给存量工具。

## 验收

1. `--mysql 0.0.0.0:7914` 后客户端可握手。  
2. 简单 `SELECT` / `SHOW` 类语句按 OntoQL 语义返回。  
3. 未映射的 MySQL 系统库/函数失败时可预期。  
4. 生产不裸奔公网；与 `--auth` 同开。

## 与 HTTP 并存

应用代码继续用 SDK/`7912`；MySQL 协议仅服务无法改驱动的遗留报表。避免两套写入路径抢同一业务状态机。

字符集/排序规则按 OntoDB 存储语义理解，勿假设 MySQL utf8mb4 细节完全一致。

## 相关链接

- [PostgreSQL 协议](06-PostgreSQL%20协议.md) · [HTTP REST](08-HTTP%20REST.md)
- [连接到 OntoDB](../02-开始使用/05-连接到%20OntoDB%20服务器.md)
