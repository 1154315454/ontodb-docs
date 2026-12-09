# Docker Desktop（Windows）

在 Windows 上通过 Docker Desktop 运行 OntoDB，步骤与 Linux Compose 基本一致。推荐启用 **WSL2** 后端以获得更好的卷性能。

## 前置

1. 安装并启动 [Docker Desktop](https://www.docker.com/products/docker-desktop/)  
2. Settings → General：启用 WSL2  
3. 确认 `docker` / `docker compose` 可用：

```powershell
docker version
docker compose version
```

## 启动

在 PowerShell 或 WSL 中：

```powershell
git clone https://github.com/jianzhuguo/ontodb.git
cd ontodb
docker compose up -d
curl http://localhost:7912/api/health
```

WSL 内亦可：

```bash
ontodb-cli --host 127.0.0.1 --port 7913 -q "SHOW CLASSES"
```

## 端口约定

| 端口 | 含义 |
|------|------|
| `7912` | HTTP API（SDK / REST） |
| `7913` | **TCP CLI**（`--listen`） |
| `7914` | 若 Compose 映射了 MySQL wire |
| `--pgwire` | 可选；默认不占用 7913 |

确保本机上述端口空闲。防火墙 / 公司代理可能导致 `curl` 失败——先在本机 loopback 验证。

## 数据与脚本

- 数据持久化依赖 Docker named volume（如 `ontodb-data`）；备份前确认卷挂载路径。  
- 仓库另有 `start_server.ps1` 供本机二进制调试（非 Docker），见 [二进制安装](05-二进制安装.md)。  
- 生产向栈（Nginx TLS、Prometheus、Backup）见 `deploy/PRODUCTION.md`，勿把开发 Compose 直接当生产。

## 常见问题

1. **WSL 与 Windows 路径混用**：优先在 WSL 文件系统内 clone，避免 `/mnt/c` 上的 I/O 瓶颈。  
2. **端口被占用**：`netstat -ano | findstr 7912` 排查。  
3. **健康检查失败**：`docker compose logs ontodb` 看 `--http` / `--listen` 是否起来。  

## 下一步

- [连接到 OntoDB](../05-连接到%20OntoDB%20服务器.md)  
- [安装 Python SDK](../04-安装SDK/01-Python%20SDK.md)  
- 生产加固见 [PRODUCTION.md](https://github.com/jianzhuguo/ontodb/blob/main/deploy/PRODUCTION.md)

## 相关链接

- Compose：<https://github.com/jianzhuguo/ontodb/blob/main/docker-compose.yml>
- [Docker Compose（Linux）](03-Docker%20Compose（Linux）.md)
- [连接到 OntoDB](../05-连接到%20OntoDB%20服务器.md)
