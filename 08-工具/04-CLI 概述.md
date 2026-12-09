# CLI 概述

`ontodb-cli` 是 OntoDB 的命令行客户端，通过 **TCP** 连接服务器的 `--listen` 地址执行 OntoQL。

## 默认端口

| 通道 | 参数 | 默认 |
|------|------|------|
| HTTP | `--http` / `SERVER_HTTP` | **关闭**，直到显式指定；常用 `0.0.0.0:7912` |
| TCP CLI | `--listen` / `SERVER_LISTEN` | **`127.0.0.1:7913`** |
| PG wire | `--pgwire` | 关闭，直到显式指定地址 |
| MySQL wire | `--mysql` | 关闭，直到显式指定 |

CLI 连接参数为 **`-a` / `--address`（`host:port`）**，没有 `--host` / `--port`：

```bash
# 交互
ontodb-cli -a 127.0.0.1:7913

# 单次查询
ontodb-cli -a 127.0.0.1:7913 -q "SHOW CLASSES"
ontodb-cli -a 127.0.0.1:7913 -q "SELECT 1"
```

Compose 注释若把 7913 写成 PostgreSQL Wire，与二进制默认含义不一致——见 [PostgreSQL 协议](../09-集成/06-PostgreSQL%20协议.md)。**统一：7913 = TCP CLI。**

## 适用场景

- 运维排障、一次性 DDL/DML
- 脚本化导入前的冒烟查询
- 无 SDK 环境的快速验证
- 备份 / 还原语句（HTTP API Key 实然：ReadWrite 亦可；CLI/RBAC 另依会话权限）

```bash
ontodb-cli -a 127.0.0.1:7913 -q "BACKUP TO '/data/backup/manual'"
ontodb-cli -a 127.0.0.1:7913 -q "RESTORE FROM '/data/backup/manual'"
```

应用集成优先 HTTP SDK；BI 需要协议兼容时再开 `--pgwire` / `--mysql`。

## 与 HTTP 的分工

| 需求 | 建议 |
|------|------|
| SDK / Agent / REST | `:7912`（须服务器开 `--http`） |
| 运维终端 OntoQL | `:7913` CLI |
| 存量 PG/MySQL 工具 | 显式 `--pgwire` / `--mysql` |

## 快速验收

```bash
ontodb-cli --help
ontodb-cli -a 127.0.0.1:7913 -q "SELECT 1"
ontodb-cli -a 127.0.0.1:7913 -q "SHOW CLASSES"
```

连错端口（例如误连未开启的 `--pgwire`）会失败——属配置问题，不是 CLI 缺陷。

## 安全

生产勿将 `--listen 0.0.0.0:7913` 直接暴露公网；经 VPN / 堡垒机 / `kubectl port-forward`。启用 `--auth` 后按 CLI 文档传凭证。

## 相关链接

- [CLI 安装](05-CLI%20安装.md) · [CLI 命令](06-CLI%20命令.md)
- [连接到 OntoDB](../02-开始使用/06-连接到%20OntoDB%20服务器.md)
