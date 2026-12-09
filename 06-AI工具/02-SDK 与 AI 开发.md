# SDK 与 AI 开发

Python 官方 SDK 提供客户端与 `ontodb.ai` 辅助模块。源码：`sdk/python/`（<https://github.com/jianzhuguo/ontodb/tree/main/sdk/python>）。

## 安装与连接

```bash
pip install ontodb
```

```python
from ontodb import OntoDB

db = OntoDB("http://localhost:7912", api_key='YOUR_KEY')
rows = db.query("SELECT * FROM users LIMIT 10")
db.insert_many("users", [{"name": "Bob", "age": 25}])
```

向量 / 混合：

```python
db.execute("CREATE VECTOR INDEX ON documents (embedding) DIMENSION 128 METRIC cosine")
hits = db.vector_search(
    table='documents',
    column='embedding',
    vector=query_vec,
    top_k=5,
)
hits = db.hybrid_search(
    table='documents',
    vector_column='embedding',
    vector=query_vec,
    sql_filter="SELECT * FROM documents WHERE category = 'search'",
    top_k=10,
)
```

## `ontodb.ai` 模块

| 模块 | 路径 | 用途 |
|------|------|------|
| `OntoDBRAG` | `ontodb.ai.rag` | 无外部框架的简易 ingest/query |
| `OntoDBEmbeddings` | `ontodb.ai.embeddings` | hash / OpenAI / Cohere 等封装 |
| LangChain VectorStore | `ontodb.ai.langchain` | 实验性适配 |
| LlamaIndex Reader/Store | `ontodb.ai.llamaindex` | 源码内有模块；**非正式产品级保证** |

```python
from ontodb import OntoDB
from ontodb.ai import OntoDBRAG

client = OntoDB("http://localhost:7912")
rag = OntoDBRAG(client)
rag.ingest("documents", [
    {"content": "OntoDB is a semantic database", "title": "About"},
])
print(rag.query("documents", "What is OntoDB?")["answer_context"])
```

注意：当前 `OntoDBRAG.query` 实现偏 SQL/`LIKE` 简化路径；生产召回请改用 `vector_search` / `/api/vector/search` + 真实 embedding（见 `examples/rag-app`）。

LangChain：

```python
from ontodb import OntoDB
from ontodb.ai.langchain import OntoDBVectorStore
# 配合 langchain_core Embeddings 使用；依赖与接口以当前 SDK 版本为准
```

## 其他语言

Go / Java / JS / TS SDK 提供 query / 向量等原语，**无**内置 `ai` 包——用 HTTP 语义 API 自行拼装 RAG。安装说明见「开始使用 → 安装 SDK」。

## 相关链接

- [RAG 管道](06-RAG%20管道.md) · [LlamaIndex](../09-集成/02-LlamaIndex.md) · [LangChain](../09-集成/01-LangChain/01-概述.md)
