# 使用 Docker

OntoDB 官方仓库提供开发用 `docker compose` 与生产向 `deploy/PRODUCTION.md` 栈（Nginx + Prometheus + Grafana + Backup）。

> **构建提醒**：公开树缺少 `onto-raft` / `onto-sharding` / `onto-enterprise`，根目录 `docker build` / `compose --build` 当前会失败。请使用已构建镜像或完整源码树。默认 `CMD` 仅 `--data-dir /data --http 0.0.0.0:7912`，容器内 `--listen` 仍为 `127.0.0.1:7913`——宿主机映射 7913 须覆盖 `--listen 0.0.0.0:7913`。

## 开发

```bash
# 需已有可用镜像；公开仓库无法仅靠 clone+build 成功
cd ontodb
docker compose up -d
curl -f http://localhost:7912/api/health
```

常用端口：

| 端口 | 含义 |
|------|------|
| `7912` | HTTP API（须 `--http` / `SERVER_HTTP`） |
| `7913` | **TCP CLI**（`--listen`）；对外须 `0.0.0.0`；不是默认 `--pgwire` |
| `9090` / `3000` | 生产栈中的 Prometheus / Grafana（若启用） |

```bash
ontodb-cli -a 127.0.0.1:7913 -q "SHOW CLASSES"
```

需要 PostgreSQL 线协议时再显式加 `--pgwire <addr>`（见集成章）。

## 生产（PRODUCTION.md）

1. `cp .env.example .env` 并修改端口/资源/密码
2. `cp config/api_keys.example.json config/api_keys.json`，替换 `CHANGE_ME_*`
3. 准备 TLS 证书到 `deploy/nginx/certs/`
4. `docker compose up -d`
5. `curl -k https://localhost/api/health`

架构：客户端 → Nginx(:443) → OntoDB(:7912) + Prometheus/Grafana/Backup。

### 进程环境变量（`ontodb-server`）

| 变量 | 说明 |
|------|------|
| `STORAGE_DATA_DIR` | 数据目录 |
| `SERVER_HTTP` | HTTP 监听（未设则不开 HTTP） |
| `SERVER_LISTEN` | TCP CLI 监听（默认 `127.0.0.1:7913`） |
| `RATE_LIMIT_RPM` | 每分钟请求上限 |
| `RATE_LIMIT_BURST` | 突发容量 |

不要把 `ONTODB_HTTP`、`ONTODB_DATA_DIR` 当成服务器变量。生产 Compose `.env` 里的 `ONTODB_HTTP_PORT` / `ONTODB_TCP_PORT` / `ONTODB_MEMORY_LIMIT` 等是**宿主机端口映射与容器资源限制**，与上述 clap 环境变量不同。

### API Key 档位（实然行为，`auth.rs`）

| 级别 | 当前实现允许 |
|------|--------------|
| ReadOnly | **所有 GET**（含 `GET /api/admin/*`）；POST 仅当路径以 `/query`、`/vector/search`、`/hybrid/query` 结尾 |
| ReadWrite | 除路径含 `/admin` 外的全部方法（含 `POST /api/backup`、`/restore`、`/flush`、`/shutdown`） |
| Admin | 全部 |

> **风险提示**：文档旧版称「备份/刷盘需 Admin」与实现不符。当前 ReadWrite 可备份/刷盘/关机，ReadOnly 可读 admin GET。该矩阵可能日后收紧；生产请勿把 ReadWrite 密钥下发给不可信客户端，并自行用网关/允许列表收窄。

## 备份与监控（Compose）

```bash
# 每日备份
0 3 * * * cd /path/to/ontodb && docker compose run --rm backup

# 指标
curl -s http://localhost:7912/metrics | head
```

还原请用 OntoQL `RESTORE FROM` 或 `POST /api/restore`，**没有** `ontodb-server --restore-from`。

## 相关链接

- [PRODUCTION.md](https://github.com/jianzhuguo/ontodb/blob/main/deploy/PRODUCTION.md)
- [传输加密](16-传输加密.md) · [生产部署检查清单](18-生产部署检查清单.md)
- [Docker Compose 独立部署](../02-开始使用/02-独立部署/03-Docker%20Compose（Linux）.md)
