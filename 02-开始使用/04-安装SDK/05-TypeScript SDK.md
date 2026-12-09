# 安装 TypeScript SDK

官方客户端：`sdk/typescript/`，面向 HTTP API，提供类型友好封装。包名 `ontodb`，默认导出 `OntoDBClient`。

源码 README：  
<https://github.com/jianzhuguo/ontodb/blob/main/sdk/typescript/README.md>

> 另有 `sdk/javascript/`（导出 `OntoDB`）。API 命名不同；按团队习惯二选一即可，勿混用两套类型定义。

## 安装

```bash
npm install ontodb
# 或 yarn / pnpm
```

## 快速开始

```ts
import { OntoDBClient } from 'ontodb';

const db = new OntoDBClient({
  baseUrl: 'http://localhost:7912',
  apiKey: process.env.ONTODB_API_KEY, // 可选
});

const result = await db.query('SELECT * FROM Product WHERE price > 100');
console.log(result.data);

await db.query(
  'CREATE VECTOR INDEX ON Product (embedding) DIM 128 METRIC cosine'
);
```

## 向量检索

```ts
const hits = await db.vectorSearch({
  class: 'Product',
  column: 'embedding',
  query_vector: [0.1, 0.2 /* ... */],
  top_k: 10,
  filter: 'price > 50',
});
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
const traversal = await db.traverse({
  start: 'alice',
  direction: 'out',
  max_depth: 3,
  edge_label: 'KNOWS',
});
const path = await db.shortestPath('alice', 'bob');
```

## 健康检查与备份

```ts
const health = await db.health(); // 'ok' | 'degraded'
const isReady = await db.ready();
const isAlive = await db.alive();

const backup = await db.backup('/backups/2026-08-08');
const incremental = await db.backupIncremental(
  '/backups/incremental',
  '2026-08-08T00:00:00Z',
);
const verification = await db.verifyBackup('/backups/2026-08-08');
```

## 错误与配置

```ts
import { OntoDBClient, OntoDBError } from 'ontodb';

try {
  await db.query('SELECT * FROM nonexistent');
} catch (err) {
  if (err instanceof OntoDBError) {
    console.error(`API error (${err.statusCode}): ${err.message}`);
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `baseUrl` | `http://localhost:7912` | OntoDB HTTP |
| `apiKey` | — | 认证密钥 |
| `timeout` | `30000` | 请求超时（ms） |

## 端口提醒

`OntoDBClient` 只走 **HTTP `:7912`**。`7913` 是 `--listen` 的 TCP CLI；`--pgwire` 为可选 PG 协议，均非本 SDK 默认路径。

## 相关链接

- [JavaScript SDK](04-JavaScript%20SDK.md)
- [连接到 OntoDB](../05-连接到%20OntoDB%20服务器.md)
