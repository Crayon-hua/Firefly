---
title: 怎么用 EXPLAIN 分析和优化 SQL？
published: 2026-12-04
description: EXPLAIN 各列含义、type 优劣顺序、常见 Extra 与慢查询优化套路。
tags: [MySQL, EXPLAIN, 慢查询, 优化, 面试]
category: 技术
series: MySQL
seriesOrder: 3
draft: false
---

## 30 秒怎么答

`EXPLAIN` 展示优化器**打算怎么执行**：用哪张表、哪个索引、估计扫多少行、是否排序/临时表。核心看 **type**（从好到坏：`system > const > eq_ref > ref > range > index > ALL`）、**key**（实际索引）、**rows**（估计行数）、**Extra**（`Using index` 好，`Using filesort`/`Using temporary` 要警惕）。

优化路径：**让 WHERE/JOIN 走索引** → **覆盖索引减回表** → **改写 SQL**（去掉函数包列、隐式转换）→ **拆大查询** → **缓存/读写分离** 治本。

## 原理

### 执行过程（简化）

解析 → 优化器选索引与连接顺序 → 执行器引擎 API 逐行/索引访问 → 返回。成本估计依赖 **统计信息**（直方图、基数），可能选错计划。

### EXPLAIN 重要列

| 列 | 含义 |
|----|------|
| id | 查询序号，大嵌套子查询时多 id |
| select_type | SIMPLE/PRIMARY/SUBQUERY/DERIVED… |
| table | 访问的表或派生表 |
| type | 访问类型，见上 |
| possible_keys | 候选索引 |
| key | 选用索引 |
| rows | 估计扫描行 |
| filtered | 条件下推后剩余比例（8.0） |
| Extra | 附加信息 |

### type 速记

- **const**：主键/唯一等值，一行。
- **ref**：非唯一索引等值。
- **range**：范围、`IN`、`BETWEEN`。
- **index**：扫全索引树（比 ALL 好，但仍可能很大）。
- **ALL**：全表扫描。

### Extra 常见

- `Using index`：覆盖索引。
- `Using where`：存储引擎回传后再过滤。
- `Using index condition`：索引下推 ICP。
- `Using filesort`：额外排序，尽量用索引顺序消掉。
- `Using temporary`：临时表，GROUP BY/DISTINCT 常见。

### EXPLAIN ANALYZE

MySQL 8.0.18+ 真跑一遍，给实际时间与循环次数，区分估计与真实。

## 工程里怎么用

1. 慢查询 > 1s 先抓 `slow_query_log`，用 `pt-query-digest` 聚合。
2. 对 top SQL `EXPLAIN`；`rows` 巨大先想索引，再想改写。
3. 避免 `SELECT *` 拖垮覆盖索引；分页深翻用 **延迟关联** 或游标。
4. `LIKE '%kw'` 无法走 B+ 左前缀；全文/ES 替代。
5. 大表 `COUNT(*)` 用汇总表或近似。
6. 定期 `ANALYZE TABLE`；版本升级后留意优化器行为变化。

配合建表与样例：`interview-roadmap/01-computer-basics/mysql/labs/01-index-explain.sql`。

上线前在从库验证计划；必要时 `optimizer_switch` / index hint（慎用）。

## 面试常追问

1. `EXPLAIN` 和 `EXPLAIN ANALYZE` 区别？
2. 为什么 rows 很小仍慢？（回表次数、随机 I/O）
3. 索引失效的典型写法？（对列函数、`OR` 混用、类型转换）
4. `JOIN` 驱动表怎么选？Nested Loop 和 Hash Join（8.0.18+）？
5. `ORDER BY` 如何能用到索引？
6. 如何看懂 `Using index; Using where` 组合？