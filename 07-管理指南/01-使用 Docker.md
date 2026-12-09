# 使用 Docker

OntoDB 官方仓库提供开发用 `docker compose` 与生产向 `deploy/PRODUCTION.md` 栈（Nginx + Prometheus + Grafana + Backup）。

## 开发

```bash
git clone https://github.com/jianzhuguo/ontodb.git
cd ontodb
docker compose up -d
curl -f http://localhost:7912/api/health
```

常用端口：

| 端口 | 含义 |
|------|------|
| `7912` | HTTP API |
| `7913` | **TCP CLI**（`--listen`）；不是默认 `--pgwire` |
| `9090` / `3000` | 生产栈中的 Prometheus / Grafana（若启用） |

```bash
ontodb-cli --host 127.0.0.1 --port 7913 -q "SHOW CLASSES"
```

需要 PostgreSQL 线协议时再显式加 `--pgwire <addr>`（见集成章）。

## 生产（PRODUCTION.md）

1. `cp .env.example .env` 并修改端口/资源/密码  
2. `cp config/api_keys.example.json config/api_keys.json`，替换 `CHANGE_ME_*`  
3. 准备 TLS 证书到 `deploy/nginx/certs/`  
4. `docker compose up -d`  
5. `curl -k https://localhost/api/health`  

架构：客户端 → Nginx(:443) → OntoDB(:7912) + Prometheus/Grafana/Backup。

### 关键环境变量

| 变量 | 默认 | 说明 |
|------|------|------|
| `ONTODB_HTTP_PORT` | 7912 | HTTP |
| `ONTODB_TCP_PORT` | 7913 | TCP CLI |
| `ONTODB_MEMORY_LIMIT` | 2g | 容器内存 |
| `ONTODB_CPU_LIMIT` | 2.0 | CPU |
| `ONTODB_RATE_LIMIT` | 300 | 每密钥每分钟请求 |
| `BACKUP_RETENTION_DAYS` | 7 | 备份保留 |

### API Key 档位

| 级别 | 允许 |
|------|------|
| ReadOnly | SELECT, EXPLAIN, ANALYZE, MATCH, VECTOR SEARCH |
| ReadWrite | + INSERT/UPDATE/DELETE/UPSERT/IMPORT |
| Admin | + CREATE/DROP ONTOLOGY、INDEX、BACKUP、FLUSH |

## 备份与监控（Compose）

```bash
# 每日备份
0 3 * * * cd /path/to/ontodb && docker compose run --rm backup

# 指标
curl -s http://localhost:7912/metrics | head
```

## 相关链接

- [PRODUCTION.md](https://github.com/jianzhuguo/ontodb/blob/main/deploy/PRODUCTION.md)
- [传输加密](16-传输加密.md) · [生产部署检查清单](18-生产部署检查清单.md)
- [Docker Compose 独立部署](../02-开始使用/01-独立部署/03-Docker%20Compose（Linux）.md)
