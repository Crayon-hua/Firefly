---
title: MySQL 索引为什么用 B+ 树？
published: 2026-12-04
description: InnoDB 聚簇索引与二级索引、B+ 树页结构与最左前缀，以及和 Hash、B 树的选型对比。
tags: [MySQL, 索引, B+树, InnoDB, 面试]
category: 技术
series: MySQL
seriesOrder: 1
draft: false
---

## 30 秒怎么答

InnoDB 主键索引是 **聚簇索引**：叶子节点存整行数据，表即索引。非主键索引是 **二级索引**，叶子存 **主键值**，回表再查聚簇索引。

选 **B+ 树** 因为：树矮（扇出大，一页很多键）、**叶子双向链表** 适合范围扫描与排序、只有叶子存数据/指针 **内节点只存键** 更省、磁盘/页对齐友好。Hash 只适合等值；B 树非叶子也存数据，范围扫描不如 B+ 规整。

## 原理

### B+ 树结构（InnoDB 页默认 16KB）

- 非叶子：索引键 + 孩子页指针，用于定位。
- 叶子：索引键 + 记录（聚簇）或主键（二级），叶子间链表连接。
- 查询：从根下沉，O(log n) 次 I/O；范围查询沿叶子链表走。

### 聚簇与回表

- 表数据物理按主键顺序组织（逻辑上）；主键建议单调递增，减少页分裂（UUID 随机主键插入慢是常见话题）。
- 覆盖索引：二级索引叶子已含查询列，**Extra: Using index**，免回表。

### 复合索引与最左前缀

索引 `(status, created_at)` 可服务：

- `status = ?`
- `status = ? AND created_at > ?`

不能服务仅 `created_at`（除非跳过最左的优化极少依赖统计）。等值列放前、范围列放后是常见建索引经验。

### 其它索引类型

- **唯一索引**：约束 + 查询加速。
- **前缀索引**：长字符串只索引前 N 字符，省空间但选择性差需评估。
- **全文索引**：FULLTEXT，和 ES 分工不同。

对比 **Hash**：Memory 引擎曾支持；InnoDB 自适应 Hash 是内部优化，不等同用户建 Hash 索引。

## 工程里怎么用

- 为高频 WHERE / JOIN ON / ORDER BY（与 WHERE 一致）建合适复合索引；避免「每个列单独索引」优化器乱选。
- 用 `EXPLAIN` / `EXPLAIN ANALYZE`（8.0.18+）看 type、rows、是否 filesort。
- 大表变更索引用 **pt-online-schema-change** 或 gh-ost，防锁表。
- 监控慢查询 log、 `performance_schema`；定期 `ANALYZE TABLE` 更新统计信息。

实验脚本：`interview-roadmap/01-computer-basics/mysql/labs/01-index-explain.sql`。

### 页分裂与合并

插入导致叶子满会 **页分裂**，兄弟页重新链入链表；删除过稀疏会 **合并** 或瘦身。自增主键顺序插入往往只扩最右叶子；随机主键会让中间页频繁分裂，写放大明显。监控 `information_schema.INNODB_METRICS` 里 `index_page_splits` 可作为健康信号。

### 与联合索引排序

若 WHERE 条件已用索引过滤且 `ORDER BY` 列与索引顺序一致，可避免 filesort。`GROUP BY` 同理（松散/紧凑索引扫描视版本与条件而定）。

## 面试常追问

1. B 树和 B+ 树差别？为什么 MySQL 选 B+？
2. 什么是回表？怎么减少？
3. 最左前缀和最左匹配原则？
4. 主键用自增 ID 还是 UUID？各有什么问题？
5. 索引是不是越多越好？写入代价是什么？
6. 覆盖索引和下推（ICP）是什么？