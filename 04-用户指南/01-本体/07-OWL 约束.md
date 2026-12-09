# OWL 约束

OntoDB 内嵌 **OWL 2 RL** 规则；写路径做闸门，查路径做展开 / `INFER`。覆盖面不是完整 OWL 2 DL——复杂描述逻辑表达式请先评估是否可落成 RL 子集。

## 常用约束 DDL

```sql
-- 互斥：不能同时是 Drug 与 Disease 实例语义
ALTER CLASS Drug DISJOINT WITH Disease;

-- 继承
ALTER CLASS Sensor EXTENDS Device;
-- 或创建时 SUBCLASS OF
CREATE CLASS Sensor SUBCLASS OF Device;

-- 限制公理（解析器测试摘录）
ALTER CLASS Protein RESTRICT MINCARDINALITY has_structure 1;
ALTER CLASS Drug RESTRICT SOMEVALUESFROM treats Disease;

-- 属性特性
CREATE OBJECT PROPERTY partOf DOMAIN Part RANGE Whole CHARACTERISTICS TRANSITIVE;
CREATE OBJECT PROPERTY hasChild DOMAIN Person RANGE Person INVERSE OF hasParent;
```

## 规则效果（摘要）

| 规则族 | 效果 | 示例直觉 |
|--------|------|----------|
| 子类传播 | 子类实例属于父类 | 温度传感器 → 传感器 → 设备 |
| 等价类 / 等价属性 | 互通 | 职工 = 员工 |
| 传递 | 关系自动链式派生 | A⊃B、B⊃C → A⊃C |
| 对称 | 双向派生 | A 互联 B → B 互联 A |
| 逆属性 | 逆方向派生 | 父 ↔ 子 |
| 子属性 | 子属性蕴含父属性 | 管理 ⇒ 认识 |
| disjoint | 冲突拒写 / 一致性问题 | Drug ⊥ Disease |

## 查询与 API

```sql
SELECT * FROM Device;          -- 自动含子类
-- 显式推理见 INFER 子句 / POST /api/semantic/infer
```

推导链可用 `POST /api/semantic/explain` 查看（区分 `stated` / `inferred`）。

## 安全阀

- 事实数预算：防推理爆炸
- 循环继承检测
- 并行推理线程池（运维参数见系统配置）

极端深层次 / 稠密规则本体可能触达预算——需调参或拆分命名空间。

## 调试推导

1. 用小事实集复现
2. `INFER` 或语义 `infer` 端点查看闭包
3. `explain` 区分 stated / inferred
4. 若预算耗尽：拆分 NS 或降低规则密度

不要在未理解规则侧效应时批量导入互斥类实例。

## 相关链接

- [推理引擎](../../03-概念/01-架构/04-推理引擎.md)
- [explain](../06-语义API/10-explain.md) · [INFER 子句](../05-查询与搜索/12-INFER%20子句.md)
- 仓库：<https://github.com/jianzhuguo/ontodb>
