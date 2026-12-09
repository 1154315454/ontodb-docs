# 安装 Java SDK

官方客户端：`sdk/java/`。要求 **Java 11+**。默认连接 HTTP `:7912`。

源码：<https://github.com/jianzhuguo/ontodb/tree/main/sdk/java>

## Maven

```xml
<dependency>
  <groupId>io.ontodb</groupId>
  <artifactId>ontodb-java</artifactId>
  <version>0.6.1</version>
</dependency>
```

## Gradle

```groovy
implementation 'io.ontodb:ontodb-java:0.6.1'
```

> 版本号以 Maven 中央 / 仓库实际发布为准，安装前请核对最新版。

## 快速开始

```java
import io.ontodb.OntoDBClient;
import java.util.*;

public class Main {
    public static void main(String[] args) throws Exception {
        try (OntoDBClient client = new OntoDBClient("http://localhost:7912", "your-key")) {
            List<Map<String, Object>> rows = client.query("SELECT * FROM users LIMIT 10");
            for (Map<String, Object> row : rows) {
                System.out.println(row.get("name") + " " + row.get("age"));
            }
        }
    }
}
```

## 配置

```java
OntoDBClient client = new OntoDBClient(
    "http://localhost:7912",  // Server URL
    "your-key",               // API key（可为 null）
    60,                       // Timeout（秒）
    5                         // Max retries
);
```

鉴权开启后务必传入非空 key；级别见 `config/api_keys.json`（ReadOnly / ReadWrite / Admin）。实然：ReadOnly=全部 GET + 查询类 POST；ReadWrite=除 `/admin` 外均可（含 backup/flush）；详见 [启用身份验证](../../07-管理指南/11-启用身份验证.md)。

## SQL / 批量写入

```java
List<Map<String, Object>> rows =
    client.query("SELECT * FROM products WHERE price > 100");

client.execute("INSERT INTO users (name, age) VALUES ('Alice', 30)");

List<Map<String, Object>> users = new ArrayList<>();
users.add(Map.of("name", "Bob", "age", 25));
users.add(Map.of("name", "Charlie", "age", 35));
client.insertMany("users", users);
```

## 向量 / SPARQL / 图

```java
double[] vector = {0.1, 0.2, 0.3, 0.4, 0.5};
List<Map<String, Object>> vs =
    client.vectorSearch("documents", "embedding", vector, 5);

List<Map<String, Object>> sparql = client.sparql(
    "PREFIX ex: <http://example.org/> SELECT ?name WHERE { ?p ex:name ?name }"
);

Map<String, Object> walk = client.graphTraverse("Person::1", "out", 3);
List<String> path = client.graphShortestPath("Person::1", "Person::5");
```

## 健康检查与备份

```java
Map<String, Object> health = client.health();
System.out.println(health.get("status")); // "ok"

if (client.isReady()) {
    System.out.println("ready");
}

client.backup("/backups/2026-08-10.ontodb");   // ReadWrite 或 Admin（非仅 Admin）
client.restore("/backups/2026-08-10.ontodb");
```

## 端口提醒

| 端口 | 用途 |
|------|------|
| `7912` | Java SDK 使用的 HTTP API |
| `7913` | TCP CLI（`ontodb-cli --listen` 侧），**不是**本 SDK 默认入口 |
| `--pgwire` | 可选 PG 协议；与 Java SDK 无关 |

## 相关链接

- [Python SDK](01-Python%20SDK.md) · [连接到 OntoDB](../06-连接到%20OntoDB%20服务器.md)
- [Java README](https://github.com/jianzhuguo/ontodb/blob/main/sdk/java/README.md)
