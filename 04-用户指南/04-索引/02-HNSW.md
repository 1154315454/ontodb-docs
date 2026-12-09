# HNSW

分层可导航小世界图（Hierarchical Navigable Small World），是 OntoDB **浮点向量**的主索引路径。实现：`crates/onto-storage/src/vector/hnsw.rs`；按 `class.column` 管理：`vector/manager.rs`。

## 创建

解析器形态（`parser.rs`）：

```text
CREATE VECTOR INDEX ON <class> (<column>)
  METRIC <metric> DIMENSION <dim>
  [M <m>] [EF_CONSTRUCTION <ef>] [EF_SEARCH <ef>]
```

```sql
CREATE VECTOR INDEX ON Document (embedding)
  METRIC cosine
  DIMENSION 128
  M 16
  EF_CONSTRUCTION 200
  EF_SEARCH 64;
```

| 参数 | 默认（解析器） | 含义 |
|------|----------------|------|
| `METRIC` | cosine | cosine / l2 / `inner_product`（或 `dot`）/ tanimoto / hamming 等；**勿用 `ip`**（静默变 cosine） |
| `DIMENSION` | **必填** | 向量维数，须与写入一致 |
| `M` | 16 | 每层邻居数相关 |
| `EF_CONSTRUCTION` | 200 | 构建期候选宽度 |
| `EF_SEARCH` | （可建时指定） | 查询期候选宽度 |

解析器只接受 `DIMENSION`，不要写 `DIM` 或 `DIMENSIONS`。

## 查询

```sql
VECTOR SEARCH ON Document (embedding)
  QUERY [0.1, 0.2, /* ... 维数对齐 */]
  TOP 10;
```

Python SDK：

```python
db.vector_search(
    table='documents',
    column='embedding',
    vector=[0.1, 0.2, 0.3],
    top_k=5,
    filter_expr='year > 2020',  # 过滤列建议有标量索引
)
```

调大 `EF_SEARCH` 通常提高召回、增加延迟。过滤谓词尽量落在高选择性标量列上。

## 删除与压缩

HNSW **不支持原地删除**：删除以墓碑（`deleted_keys`）过滤，直到 `COMPACT VECTOR INDEX` 重建/剪枝活节点。

```sql
COMPACT VECTOR INDEX ON Document (embedding);
```

大批量 UPDATE（同 pk 新向量）会产生旧节点；compact 会折叠重复 id。详见 [压缩与维护](07-压缩与维护.md)。

## 运维提示

1. 维数变更 = 重建索引，勿混写不同维数。
2. 监控 `/metrics` 延迟与存储；召回异常时先查墓碑膨胀再调 `EF_SEARCH`。
3. 备份前 `POST /api/flush`。
4. 与 Living Data 联用时，高价值向量可优先驻留内存索引（见 Living Data 章）。

## 相关链接

- [索引说明](01-索引说明.md) · [二进制向量索引](03-二进制向量索引.md)
- [度量类型](../../03-概念/08-度量类型.md)
