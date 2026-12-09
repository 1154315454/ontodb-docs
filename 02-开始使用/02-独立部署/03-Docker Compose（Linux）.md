# Docker Compose（Linux）

使用仓库根目录 `docker-compose.yml`。**公开仓库无法仅靠 `docker compose up --build` 成功**：底层仍走 `Dockerfile` 的 `cargo build`，缺私有 path 依赖。下文假设你已有可用镜像，或在完整源码树上构建。

## 启动（有可用镜像时）

```bash
# 公开 clone + build 会失败；请先准备好 ontodb/ontodb:latest
cd ontodb
docker compose up -d
docker compose ps
curl -f http://localhost:7912/api/health
```

根目录 Compose 示例里的 `ONTODB_HTTP` / `ONTODB_DATA_DIR` **不是** `ontodb-server` 识别的环境变量。进程应使用：

| 变量 | 作用 |
|------|------|
| `STORAGE_DATA_DIR` | 数据目录 |
| `SERVER_HTTP` | HTTP 监听（未设且无 `--http` 则不开 HTTP） |
| `SERVER_LISTEN` | TCP CLI（默认容器内 `127.0.0.1:7913`） |
| `RATE_LIMIT_RPM` / `RATE_LIMIT_BURST` | 限流 |

Dockerfile 默认 `CMD` 只有 `--http 0.0.0.0:7912`，**没有** `--listen 0.0.0.0:7913`。Compose 映射了 `7913:7913` 时，仍须在 `command` 中覆盖，例如：

```yaml
command:
  - --data-dir
  - /data
  - --http
  - 0.0.0.0:7912
  - --listen
  - 0.0.0.0:7913
```

或设置 `SERVER_LISTEN=0.0.0.0:7913`。`7914` 仅在启用 `--mysql` 时有效。

## 服务说明

| 项 | 值 |
|----|----|
| 镜像 | `ontodb/ontodb:latest`（需事先可构建/可用） |
| 容器名 | `ontodb` |
| 端口 | 7912 HTTP（须 `--http`）；7913 TCP CLI（须对外绑 `0.0.0.0`）；7914 仅 `--mysql` |
| 数据卷 | `ontodb-data` → `/data` |
| 健康检查 | `GET /api/health` |

## 端口语义（重要）

`docker-compose.yml` 注释可能把 **7913** 写成 PostgreSQL Wire，但二进制默认是：

| 参数 | 含义 |
|------|------|
| `--http` / `SERVER_HTTP` | HTTP；**默认关闭**，常用 `0.0.0.0:7912` |
| `--listen` / `SERVER_LISTEN` | **TCP CLI**，clap 默认 `127.0.0.1:7913` |
| `--pgwire` | PostgreSQL wire，**须显式指定** |
| `--mysql` | MySQL wire，须显式指定 |

以容器实际 `CMD` / 覆盖参数为准；需要 `psql` 时显式加 `--pgwire`。见 [PostgreSQL 协议](../../09-集成/06-PostgreSQL%20协议.md)。

## 常用命令

```bash
docker compose logs -f ontodb
docker compose down          # 保留卷
docker compose down -v       # 删除数据卷（慎用）
docker compose exec ontodb ontodb-cli -a 127.0.0.1:7913 -q "SHOW CLASSES"
```

## 相关链接

- Compose：<https://github.com/jianzhuguo/ontodb/blob/main/docker-compose.yml>
- [连接到服务器](../06-连接到%20OntoDB%20服务器.md)
