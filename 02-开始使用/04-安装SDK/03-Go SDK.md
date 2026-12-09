# 安装 Go SDK

官方客户端：`sdk/go/`。默认连接 HTTP `:7912`。

源码：<https://github.com/jianzhuguo/ontodb/tree/main/sdk/go>

## 安装

当前 SDK README 写明的模块路径：

```bash
go get gitee.com/ontovalue/ontodb-go
```

主仓镜像：<https://github.com/jianzhuguo/ontodb>。若 go module 路径后续迁到 GitHub，以 `sdk/go/README.md` / `go.mod` 为准。

## 快速开始

```go
package main

import (
    "fmt"
    "log"

    "gitee.com/ontovalue/ontodb-go"
)

func main() {
    client, err := ontodb.New("http://localhost:7912", ontodb.WithAPIKey("your-key"))
    if err != nil {
        log.Fatal(err)
    }
    defer client.Close()

    rows, err := client.Query("SELECT * FROM users LIMIT 10")
    if err != nil {
        log.Fatal(err)
    }
    for _, row := range rows {
        fmt.Println(row["name"], row["age"])
    }
}
```

## 配置选项

```go
client, _ := ontodb.New("http://localhost:7912",
    ontodb.WithAPIKey("your-key"),
    ontodb.WithTimeout(60*time.Second),
    ontodb.WithMaxRetries(5),
    ontodb.WithHTTPClient(customClient),
)
```

## SQL / 批量

```go
rows, err := client.Query("SELECT * FROM products WHERE price > 100")
err = client.Execute("INSERT INTO users (name, age) VALUES ('Alice', 30)")
err = client.InsertMany("users", []map[string]interface{}{
    {"name": "Bob", "age": 25},
    {"name": "Charlie", "age": 35},
})
```

## 向量 / SPARQL / 图

```go
results, err := client.VectorSearch("documents", "embedding", []float64{0.1, 0.2, 0.3}, 5)
rows, err := client.Sparql(`PREFIX ex: <http://example.org/> SELECT ?name WHERE { ?p ex:name ?name }`)
result, err := client.GraphTraverse("Person::1", "out", 3)
path, err := client.GraphShortestPath("Person::1", "Person::5")
```

## Context 与健康检查

所有方法均有 `*Context` 变体：

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
rows, err := client.QueryContext(ctx, "SELECT * FROM users")

health, _ := client.Health()
ready, _ := client.IsReady()
_ = client.Backup("/backups/2026-08-10.ontodb") // Admin
```

## 端口提醒

| 入口 | 用途 |
|------|------|
| `http://host:7912` | Go SDK |
| `host:7913` + `--listen` | TCP CLI（`ontodb-cli`） |
| `--pgwire` | 可选；应用用 `lib/pq` 等直连时才需要 |

## 相关链接

- [Python SDK](01-Python%20SDK.md) · [连接到 OntoDB](../05-连接到%20OntoDB%20服务器.md)
- [Go README](https://github.com/jianzhuguo/ontodb/blob/main/sdk/go/README.md)
