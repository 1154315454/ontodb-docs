# PostgreSQL 协议

OntoDB 可选启用 **PostgreSQL wire**（`crates/onto-server/src/pgwire.rs`），便于用 `psql`、JDBC/PG 驱动或 BI 工具连接。

## 启用（与 TCP CLI 分离）

源码 clap 定义（`crates/onto-server/src/main.rs`）：

| 参数 | 默认 / 形态 | 用途 |
|------|-------------|------|
| `--listen` / `SERVER_LISTEN` | **默认 `127.0.0.1:7913`** | **TCP CLI**（`ontodb-cli`） |
| `--pgwire` / `PGWIRE_LISTEN` | **可选**，无默认端口 | PostgreSQL wire |
| `--mysql` / `MYSQL_LISTEN` | 可选 | MySQL wire（Compose 常用 7914） |
| `--http` | 常用 `0.0.0.0:7912` | HTTP API / SDK |

```bash
ontodb-server --data-dir /data \
  --http 0.0.0.0:7912 \
  --listen 0.0.0.0:7913 \
  --pgwire 0.0.0.0:7915 \
  --auth
```

**统一约定：`7913` = TCP CLI（`--listen`）；`--pgwire` 可选且地址自定。**  
不要假设「7913 一定是 PG」。若要把 PG wire 绑在 7913，须显式 `--pgwire 0.0.0.0:7913`，并避免与 `--listen` 抢同一地址。

## 关于 docker-compose 注释

`docker-compose.yml` 将主机端口 7913 注释为 “PostgreSQL Wire Protocol”，但镜像 `CMD` 常仅为 `--http …`（仍带 clap 默认 `listen=127.0.0.1:7913`）。Helm 模板显式 `--listen=0.0.0.0:7913`，面向 CLI/TCP，并非自动开启 pgwire。**以实际进程参数为准**，不要只信 Compose 注释。

## 使用注意

1. **语法仍是 OntoDB / OntoQL 子集**，不是完整 PostgreSQL 方言。  
2. 启用 `--pgwire` 时务必开 `--auth`（`security_audit` 会检查）。  
3. 驱动侧按简单查询路径验证；预处理/扩展以实测为准。  
4. BI 工具连上不等于支持全部 PG 系统目录。

```bash
psql "host=127.0.0.1 port=7915 user=alice"   # 端口=你传入的 --pgwire
```

## 验收

1. 未加 `--pgwire` 时 `psql` 连 7913 失败（7913 仍是 CLI）。  
2. 显式 `--pgwire` 后可执行简单 `SELECT`。  
3. 开启 `--auth`；安全审计不因「pgwire 无认证」告警。  
4. 复杂 PG 方言特性逐项实测，勿假设兼容。

## 与 Helm / Compose

Helm 默认只加 `--listen`（7913 CLI），**不加** `--pgwire`。  
Compose 注释可能误导——以进程 argv 为准。需要 BI 时在 values / compose command 中显式追加 `--pgwire`。

JDBC URL 示例：`jdbc:postgresql://host:7915/ontodb`（端口=你的 `--pgwire`）。


> 端口提醒：HTTP SDK/REST 用 **7912**；TCP CLI 用 **7913**（`--listen`）；`--pgwire` 可选且地址自定。

权威源码：<https://github.com/jianzhuguo/ontodb>。
部署与生产说明见 `deploy/PRODUCTION.md`。
不确定的能力继续标 **待核实**，勿写成已 GA。

## 相关链接

- [MySQL 协议](07-MySQL%20协议.md) · [连接到 OntoDB](../02-开始使用/05-连接到%20OntoDB%20服务器.md)
- [CLI 命令](../08-工具/05-CLI%20命令.md)
