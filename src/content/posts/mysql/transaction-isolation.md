---
title: MySQL 事务隔离级别有哪些？分别解决什么问题？
published: 2026-12-04
description: ACID、四种隔离级别、MVCC 快照读与当前读，以及 InnoDB 默认 RR 下的幻读讨论。
tags: [MySQL, 事务, 隔离级别, MVCC, 面试]
category: 技术
series: MySQL
seriesOrder: 2
draft: false
---

## 30 秒怎么答

事务要保证 **ACID**：原子性、一致性、隔离性、持久性。SQL 标准定义四种隔离级别：

| 级别 | 脏读 | 不可重复读 | 幻读 |
|------|------|------------|------|
| READ UNCOMMITTED | 可能 | 可能 | 可能 |
| READ COMMITTED | 不会 | 可能 | 可能 |
| REPEATABLE READ | 不会 | 不会 | 理论上可能* |
| SERIALIZABLE | 不会 | 不会 | 不会 |

InnoDB 默认 **REPEATABLE READ**，用 **MVCC + 锁** 实现；很多场景下通过快照读避免不可重复读；当前读（`LOCK IN SHARE MODE` / `FOR UPDATE`）配合 **next-key lock** 减轻幻读。

*标准幻读 vs InnoDB RR 的实际表现要区分「快照读」和「当前读」。

## 原理

### 原子性与 redo/undo

- **redo log**：崩溃恢复，已提交事务持久化（WAL）。
- **undo log**：回滚与 MVCC 旧版本链；多版本对同一行按 `trx_id` 链在一起。

### MVCC 快照读

每事务（RR）第一次一致性读生成 **Read View**，记录活跃事务 ID；可见性规则决定读哪个版本，故 RR 下普通 SELECT 多次结果一致。

RC 级别每次语句新 Read View，所以同事务内可能不可重复读。

### 当前读与锁

`SELECT ... FOR UPDATE`、INSERT/UPDATE/DELETE 走当前读，要加锁：

- **Record lock**：精确行。
- **Gap lock**：索引间隙，防幻插入。
- **Next-key lock**：记录 + 左开间隙，RR 默认区间。

### 脏读 / 不可重复读 / 幻读

- **脏读**：读到别的事务未提交数据（RC 以上避免）。
- **不可重复读**：同事务两次读同一行，值变了（RR 快照读避免）。
- **幻读**：两次范围读，行数变了；快照读在 RR 下不变；当前读要靠间隙锁。

### 持久性

提交时 redo 刷盘策略由 `innodb_flush_log_at_trx_commit` 和 `sync_binlog` 等权衡性能与安全。

## 工程里怎么用

- 金融/库存：**短事务** + 明确索引 + `FOR UPDATE` 防超卖；注意死锁日志 `SHOW ENGINE INNODB STATUS`。
- 报表长查询：用 **RC** 或只读副本，避免 RR 长事务撑大 undo 链。
- 分布式事务优先 **业务补偿 / 本地消息表 / Saga**，少依赖 XA。
- 设置合理 `lock_wait_timeout`；批处理分片提交。

双会话演练：`interview-roadmap/01-computer-basics/mysql/labs/02-transaction-isolation.sql`。

## 面试常追问

1. MVCC 和锁分别解决什么？能完全不用锁吗？
2. RR 和 RC 在生产怎么选？Oracle 默认 RC 的理由？
3. 什么是幻读？InnoDB 算彻底解决了没有？
4. 死锁怎么产生？MySQL 怎么处理？
5. `autocommit=1` 时一句 UPDATE 还算事务吗？
6. binlog 的 STATEMENT/ROW 与事务可见性关系？