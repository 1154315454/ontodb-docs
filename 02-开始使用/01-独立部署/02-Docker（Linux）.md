# Docker（Linux）独立部署

基于仓库根目录 [Dockerfile](https://github.com/jianzhuguo/ontodb/blob/main/Dockerfile) 构建并运行。

## 构建镜像

```bash
git clone https://github.com/jianzhuguo/ontodb.git
cd ontodb
docker build -t ontodb/ontodb:latest .
```

镜像内入口为 `ontodb-server`，并包含 `ontodb-cli`。暴露端口 `7912/7913/7914`，数据卷建议挂到 `/data`。

## 运行

```bash
docker run -d --name ontodb \
  -p 7912:7912 -p 7913:7913 -p 7914:7914 \
  -v ontodb-data:/data \
  -e ONTODB_HTTP=0.0.0.0:7912 \
  -e ONTODB_DATA_DIR=/data \
  ontodb/ontodb:latest
```

## 健康检查

```bash
curl -f http://localhost:7912/api/health
```

容器内默认 `HEALTHCHECK` 同样探测该地址。

## 说明

- 更省事的多服务编排见 [Docker Compose](03-Docker%20Compose（Linux）.md)
- 生产参数（MemTable、压缩级别等）见管理指南与 `deploy` 目录

## 相关链接

- Dockerfile：<https://github.com/jianzhuguo/ontodb/blob/main/Dockerfile>
