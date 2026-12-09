# CLI 安装

`ontodb-cli` 与服务器同仓构建；默认连接 `127.0.0.1:7913`（服务器 `--listen`）。

## 从源码构建

```bash
git clone https://github.com/jianzhuguo/ontodb.git
cd ontodb
cargo build --release
# 产物：target/release/ontodb-cli
# 同目录还有 ontodb-server
```

将 `target/release` 加入 `PATH`，或拷贝到 `/usr/local/bin`：

```bash
sudo cp target/release/ontodb-cli /usr/local/bin/
ontodb-cli --help
```

## Docker / Compose

镜像内已包含 CLI：

```bash
docker compose exec ontodb ontodb-cli -q "SHOW CLASSES"
docker compose exec ontodb ontodb-cli \
  --host 127.0.0.1 --port 7913 \
  -q "SELECT COUNT(*) FROM Product"
```

K8s / Helm：

```bash
kubectl -n ontodb port-forward svc/ontodb 7913:7913
ontodb-cli --host 127.0.0.1 --port 7913 -q "SHOW CLASSES"
```

## 验证

```bash
ontodb-cli --help
# 需服务器已启动
ontodb-cli -q "SELECT 1"
```

若连接失败：

1. 确认服务器 `--listen` 已绑定可达地址（容器内 `0.0.0.0:7913`）。  
2. 确认没有误连 `--pgwire` 端口。  
3. 若开启 `--auth`，按 CLI 文档传入凭证（以实现为准）。

## 版本对齐

CLI 与 server 尽量同提交构建，避免协议漂移。容器内 CLI 与镜像内 server 已对齐；宿主机自编译时注意 `cargo build --release` 同一 workspace。

Apple Silicon / Windows 请在对应目标上交叉或原生编译；优先用官方容器内 CLI。

权威源码：<https://github.com/jianzhuguo/ontodb>。

## 相关链接

- [CLI 概述](03-CLI%20概述.md) · [CLI 命令](05-CLI%20命令.md)
- 产品仓库：<https://github.com/jianzhuguo/ontodb>
