# 安装 TypeScript SDK

`sdk/typescript/` 是对官方 **JavaScript SDK（包名 `ontodb`）** 的薄封装，npm 包名为 **`ontodb-ts`**，导出兼容类名 `OntoDBClient`（继承 `OntoDB`）。源码标注 **@deprecated**：新项目请优先用 JS SDK `ontodb`。

源码：
<https://github.com/jianzhuguo/ontodb/blob/main/sdk/typescript/src/index.ts>

## 安装

```bash
# 推荐：直接用 JS SDK
npm install ontodb

# 或兼容包（类型友好别名）
npm install ontodb-ts
```

## 快速开始

```ts
// 推荐
import { OntoDB } from 'ontodb';

const db = new OntoDB('http://localhost:7912', {
  apiKey: process.env.ONTODB_API_KEY,
});

// query 返回行数组 T[]，不是 { data: ... }
const rows = await db.query('SELECT * FROM Product WHERE price > 100');
console.log(rows);

await db.query(
  'CREATE VECTOR INDEX ON Product (embedding) DIMENSION 128 METRIC cosine'
);
```

若使用 `ontodb-ts`：

```ts
import { OntoDBClient } from 'ontodb-ts';

// 两种构造均可：URL 字符串，或旧式 { baseUrl, apiKey }
const db = new OntoDBClient('http://localhost:7912', {
  apiKey: process.env.ONTODB_API_KEY,
});
```

## 向量检索

位置参数，不是单一 options 对象：

```ts
const hits = await db.vectorSearch(
  'Product',
  'embedding',
  [0.1, 0.2 /* ... */],
  { topK: 10, filter: 'price > 50' }
);
```

## SPARQL 与图

```ts
const sparql = await db.sparql(`
  SELECT ?name WHERE {
    ?x <name> ?name .
    ?x <age> ?age .
    FILTER (?age > 25)
  }
`);

await db.addVertex({
  id: 'alice',
  labels: ['Person'],
  properties: { name: 'Alice', age: 30 },
});
await db.addEdge({
  id: 'e1',
  from: 'alice',
  to: 'bob',
  label: 'KNOWS',
  properties: { since: 2020 },
});

const neighbors = await db.getNeighbors('alice');
// 方法名是 graphTraverse / graphShortestPath（不是 traverse / shortestPath）
const traversal = await db.graphTraverse('alice', {
  direction: 'out',
  depth: 3,
  edgeLabel: 'KNOWS',
});
const path = await db.graphShortestPath('alice', 'bob');
```

## 健康检查与备份

`health()` 返回对象（含 `status` 等），不是纯字符串。`backup` / `restore`：当前 API Key 实然为 ReadWrite 或 Admin 均可。`backupIncremental` 为企业版端点，社区默认构建 403。

```ts
const health = await db.health();
const isReady = await db.ready();
const isAlive = await db.alive();

const backup = await db.backup('/backups/2026-08-08');
const verification = await db.verifyBackup('/backups/2026-08-08');
```

## 错误与配置

```ts
import { OntoDB, OntoDBError } from 'ontodb';

try {
  await db.query('SELECT * FROM nonexistent');
} catch (err) {
  if (err instanceof OntoDBError) {
    console.error(err.message);
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| 构造第 1 参 | `http://localhost:7912` | HTTP 基址 |
| `apiKey` | — | 认证密钥 |
| `timeout` | （SDK 默认） | 请求超时（ms） |

## 端口提醒

SDK 只走 **HTTP**（须服务端 `--http` / `SERVER_HTTP`）。`7913` 是 TCP CLI；`--pgwire` 为可选 PG 协议。

## 相关链接

- [JavaScript SDK](04-JavaScript%20SDK.md)
- [连接到 OntoDB](../06-连接到%20OntoDB%20服务器.md)
