# Docker（Linux）独立部署

基于仓库根目录 [Dockerfile](https://github.com/jianzhuguo/ontodb/blob/main/Dockerfile)。**公开仓库当前无法成功 `docker build`**：构建阶段会执行 `cargo build --release`，而 `onto-raft` / `onto-sharding` / `onto-enterprise` 等 path 依赖不在公开树中。请使用已构建好的镜像，或在包含私有 crate 的完整源码树上构建。

## 构建镜像（仅完整源码树）

```bash
# 须具备私有 crate；公开 clone 会失败
git clone https://github.com/jianzhuguo/ontodb.git
cd ontodb
docker build -t ontodb/ontodb:latest .
```

镜像入口为 `ontodb-server`，并包含 `ontodb-cli`。`EXPOSE 7912 7913 7914`；数据卷建议挂到 `/data`。

## 运行（注意 CMD 与端口）

默认 `CMD`：

```text
--data-dir /data --http 0.0.0.0:7912
```

未传 `--listen` 时 clap 默认 **`127.0.0.1:7913`（容器内环回）**。仅映射 `-p 7913:7913` **不能**从宿主机连上 TCP CLI，必须覆盖为 `--listen 0.0.0.0:7913`。`7914` 仅在进程启用 `--mysql` 时才需要映射。

进程环境变量请用 clap 真实名称（**不要**用 `ONTODB_HTTP` / `ONTODB_DATA_DIR`——服务器不读这些）：

| 变量 | 说明 |
|------|------|
| `STORAGE_DATA_DIR` | 数据目录 |
| `SERVER_HTTP` | HTTP 监听地址 |
| `SERVER_LISTEN` | TCP CLI 监听地址 |
| `RATE_LIMIT_RPM` / `RATE_LIMIT_BURST` | 限流 |

```bash
docker run -d --name ontodb \
  -p 7912:7912 -p 7913:7913 \
  -v ontodb-data:/data \
  -e STORAGE_DATA_DIR=/data \
  -e SERVER_HTTP=0.0.0.0:7912 \
  -e SERVER_LISTEN=0.0.0.0:7913 \
  ontodb/ontodb:latest \
  --data-dir /data --http 0.0.0.0:7912 --listen 0.0.0.0:7913
```

需要 MySQL 协议时再追加 `--mysql 0.0.0.0:7914` 并映射 `-p 7914:7914`。

## 健康检查

```bash
curl -f http://localhost:7912/api/health
ontodb-cli -a 127.0.0.1:7913 -q "SELECT 1"
```

容器内默认 `HEALTHCHECK` 探测 `http://localhost:7912/api/health`（依赖 `--http` 已开）。

## 说明

- 更省事的多服务编排见 [Docker Compose](03-Docker%20Compose（Linux）.md)
- 生产参数（MemTable、压缩级别等）见管理指南与 `deploy` 目录

## 相关链接

- Dockerfile：<https://github.com/jianzhuguo/ontodb/blob/main/Dockerfile>
