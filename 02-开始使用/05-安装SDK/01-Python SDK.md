# 安装 Python SDK

官方客户端：`sdk/python/`，包名 `ontodb`。默认走 HTTP API（`:7912`），不是 TCP CLI（`:7913`）。

源码：<https://github.com/jianzhuguo/ontodb/tree/main/sdk/python>

## 安装

```bash
pip install ontodb
```

开发可从源码安装：

```bash
cd sdk/python && pip install -e .
```

## 快速开始

```python
from ontodb import OntoDB

db = OntoDB("http://localhost:7912")
# 启用认证时：
# db = OntoDB("http://localhost:7912", api_key='your-secret-key')

rows = db.query("SELECT * FROM users LIMIT 10")
for row in rows:
    print(row["name"], row["age"])

db.execute("INSERT INTO users (name, age) VALUES ('Alice', 30)")
db.insert_many("users", [
    {"name": "Bob", "age": 25},
    {"name": "Charlie", "age": 35},
])
```

## 向量与混合检索

```python
db.execute(
    "CREATE VECTOR INDEX ON documents (embedding) DIMENSION 128 METRIC cosine"
)

hits = db.vector_search(
    table='documents',
    column='embedding',
    vector=[0.1, 0.2, 0.3],  # 维数须与索引一致
    top_k=5,
)

hybrid = db.hybrid_search(
    table='documents',
    vector_column='embedding',
    vector=[0.1, 0.2, 0.3],
    sql_filter='SELECT * FROM Document WHERE year > 2020',
    top_k=10,
)
```

## SPARQL / 图 / 健康检查

```python
rows = db.sparql("""
    PREFIX ex: <http://example.org/>
    SELECT ?name WHERE { ?p ex:name ?name }
""")

path = db.graph_shortest_path("Person::1", 'Person::5')
print(db.health()["status"])  # "ok"
```

## 配置与错误

| 参数 | 默认 | 说明 |
|------|------|------|
| `base_url` | `http://localhost:7912` | HTTP 入口 |
| `api_key` | `None` | Bearer / X-API-Key |
| `timeout` | `30.0` | 秒 |
| `max_retries` | `3` | 失败重试 |

```python
from ontodb import OntoDB, QueryError, ConnectionError, AuthenticationError

try:
    with OntoDB("http://localhost:7912", api_key='your-key') as db:
        db.query("SELECT * FROM users")
except QueryError as e:
    print("query:", e)
except ConnectionError as e:
    print("conn:", e)
except AuthenticationError as e:
    print("auth:", e)
```

## 常用方法一览

| 方法 | 说明 |
|------|------|
| `query` / `execute` / `query_many` / `insert_many` | OntoQL / SQL 风格 |
| `vector_search` / `hybrid_search` | 向量与混合检索 |
| `sparql` | SPARQL |
| `graph_traverse` / `graph_shortest_path` | 图遍历 |
| `schema` / `health` / `metrics` / `is_ready` | 元数据与运维 |
| `backup` / `restore` | 备份还原（当前实现：ReadWrite 或 Admin 均可；非「仅 Admin」） |
| `ontodb.ai.langchain.OntoDBVectorStore` | LangChain VectorStore |

## 相关链接

- [Java SDK](02-Java%20SDK.md) · [连接到 OntoDB](../06-连接到%20OntoDB%20服务器.md)
- [Python README](https://github.com/jianzhuguo/ontodb/blob/main/sdk/python/README.md)
