# Docker Compose（Linux）

使用仓库根目录 `docker-compose.yml` 一键启动。

## 启动

```bash
git clone https://github.com/jianzhuguo/ontodb.git
cd ontodb
docker compose up -d
docker compose ps
curl -f http://localhost:7912/api/health
```

## 服务说明

| 项 | 值 |
|----|----|
| 镜像 | `ontodb/ontodb:latest`（本地 build） |
| 容器名 | `ontodb` |
| 端口 | 7912 HTTP；7913/7914 以 Compose 映射与进程参数为准 |
| 数据卷 | `ontodb-data` → `/data` |
| 健康检查 | `GET /api/health` |

## 端口语义（重要）

`docker-compose.yml` 注释可能把 **7913** 写成 PostgreSQL Wire，但二进制默认是：

| 参数 | 含义 |
|------|------|
| `--http` | HTTP（7912） |
| `--listen` | **TCP CLI**，clap 默认 `127.0.0.1:7913` |
| `--pgwire` | PostgreSQL wire，**须显式指定** |
| `--mysql` | MySQL wire，须显式指定 |

以容器实际 `CMD` / 覆盖参数为准；需要 `psql` 时显式加 `--pgwire`。见 [PostgreSQL 协议](../../09-集成/06-PostgreSQL%20协议.md)。

## 常用命令

```bash
docker compose logs -f ontodb
docker compose down          # 保留卷
docker compose down -v       # 删除数据卷（慎用）
docker compose exec ontodb ontodb-cli --host 127.0.0.1 --port 7913 -q "SHOW CLASSES"
```

## 相关链接

- Compose：<https://github.com/jianzhuguo/ontodb/blob/main/docker-compose.yml>
- [连接到服务器](../05-连接到%20OntoDB%20服务器.md)
