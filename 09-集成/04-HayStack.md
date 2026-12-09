# HayStack

> **企业版端点提醒**：可选步骤中的 `/api/semantic/expand` 在默认 / 社区构建返回 **403**。社区管道用 vector retriever 即可。

**无官方 Haystack DocumentStore / Retriever 包。** 集成方式：自定义组件调用 OntoDB HTTP。

## 最小 Retriever 思路

```python
import requests

class OntoDBVectorRetriever:
    def __init__(self, base='http://localhost:7912', api_key=None, class_name='Document'):
        self.base = base.rstrip("/")
        self.class_name = class_name
        self.headers = {"Content-Type": "application/json"}
        if api_key:
            self.headers["Authorization"] = f"Bearer {api_key}"

    def retrieve(self, query_vector, top_k=5, filter_expr=None):
        body = {
            "class": self.class_name,
            "column": "embedding",
            "query_vector": query_vector,
            "top_k": top_k,
        }
        if filter_expr:
            body["filter"] = filter_expr  # 字段名以 OpenAPI 为准
        r = requests.post(f"{self.base}/api/vector/search", json=body, headers=self.headers)
        r.raise_for_status()
        return r.json()
```

将返回行映射为 Haystack `Document`（`content` ← 文本列，`meta` ← id/category）。

## 管道建议

1. Embedder（Haystack）生成 query 向量
2. OntoDBVectorRetriever Top-K
3. （可选，**企业版**）再调 `/api/semantic/expand` 扩上下文；社区构建会 403
4. Generator

勿假设存在 `pip install haystack-ontodb`。

## 相关链接

- [RAG 管道](../06-AI工具/06-RAG%20管道.md) · [概述](00-概述.md)
