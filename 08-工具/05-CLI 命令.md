# CLI 命令

`ontodb-cli` 通过 **TCP 协议**连接服务器的 `--listen` 地址（默认 **`127.0.0.1:7913`**），发送 OntoQL 并打印结果。它与 PostgreSQL wire（`--pgwire`）是**不同监听口**：勿把「Compose 注释里的 7913=PG」与默认 CLI 端口混为一谈。

## 连接

```bash
ontodb-cli --help
ontodb-cli --host 127.0.0.1 --port 7913
```

启用认证后按客户端提示或 flag 提供凭据（以 `--help` 为准）。

## 常用用法

```bash
# 交互
ontodb-cli --host 127.0.0.1 --port 7913

# 单次查询（若支持 -q / 等价参数）
ontodb-cli --host 127.0.0.1 --port 7913 -q "SHOW CLASSES"
ontodb-cli --host 127.0.0.1 --port 7913 -q "SELECT * FROM Document LIMIT 5"
```

管理类语句示例（权限需 Admin）：

```sql
RESTORE FROM '/data/backup/20260808_030000';
SYSTEM ACTIVATE 'Session::s42' 'ops_repair';
```

## 与 HTTP / SDK

| 入口 | 端口 / 参数 | 典型客户端 |
|------|-------------|------------|
| HTTP API | `:7912` / `--http` | SDK、curl、WebUI |
| TCP CLI | `:7913` / `--listen` | `ontodb-cli` |
| PG wire | `--pgwire <addr>` | `psql` 等（**可选**，地址自定） |
| MySQL wire | `--mysql <addr>` | MySQL 客户端（常用 7914） |

Docker 默认 `CMD` 仅开 HTTP；仍会带 clap 默认 `listen=127.0.0.1:7913`（容器内环回）。K8s/Helm 模板显式 `--listen=0.0.0.0:7913`。

## 相关链接

- [CLI 概述](03-CLI%20概述.md) · [CLI 安装](04-CLI%20安装.md)
- [连接到 OntoDB](../02-开始使用/05-连接到%20OntoDB%20服务器.md)
- 产品仓库：<https://github.com/jianzhuguo/ontodb>
