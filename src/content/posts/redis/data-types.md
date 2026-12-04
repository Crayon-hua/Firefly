---
title: Redis 有哪些数据类型？各适合什么场景？
published: 2026-12-04
description: String、Hash、List、Set、ZSet 的语义与复杂度，以及 Stream、Bitmap、HyperLogLog 等扩展。
tags: [Redis, 数据结构, 面试]
category: 技术
series: Redis
seriesOrder: 1
draft: false
---

## 30 秒怎么答

Redis 核心价值是 **内存 KV** + **丰富数据结构**，单线程执行命令（6.0 起多线程仅 I/O），原子性在单条命令或 Lua/事务内保证。

经典五类型：

- **String**：缓存、计数、分布式锁值、Bit 操作底层
- **Hash**：对象字段（用户信息），比多个 String 省键名
- **List**：队列、时间线（`LPUSH`+`LRANGE`），注意大单列表性能
- **Set**：标签、共同好友、去重
- **ZSet**：排行榜、延迟队列（score 为时间戳）

扩展：**Stream**（消息流）、**Bitmap**、**HyperLogLog**（基数）、**GEO**。

## 原理

### 编码与底层

Redis 对外类型与内部编码分离，按长度/值自动选 **int / embstr / raw**、**ziplist / hashtable**、**skiplist + dict** 等，以省内存。大 key 会触发编码升级，注意内存尖刺。

### 单线程模型

命令串行执行，避免锁；耗时命令（`KEYS *`、`FLUSHALL`、大 `LRANGE`）会阻塞全局。生产用 **SCAN** 迭代、`UNLINK` 异步删大 key。

### 各类型操作复杂度（量级）

| 类型 | 典型操作 | 复杂度 |
|------|----------|--------|
| String | GET/SET | O(1) |
| Hash | HGET/HSET | O(1) |
| List | LPUSH/RPOP | O(1) 头尾 |
| Set | SADD/SISMEMBER | O(1) |
| ZSet | ZADD/ZRANGE | O(log N) |

### 过期

惰性删除 + 定期抽样；过期键仍占内存直到访问或清理。集中过期可能卡顿，TTL 加随机抖动。

### Stream 与 List 分工

**Stream** 支持消费组、ACK、待处理列表，更接近轻量 MQ；**List** 更简单但历史消息回溯和消费组语义弱。新项目做队列优先评估 Stream 或专业 MQ（Kafka/RabbitMQ），Redis 适合作缓冲与轻量任务。

### JSON 模块

Redis Stack 的 **JSON** 类型可在单 key 内路径更新，减少整坨 String 读写；是否采用取决于运维是否接受模块/云厂商版本。

### 与「入门」关系

仓库根目录已有 `redis入门技术.md` 偏安装与命令罗列；本篇侧重**面试语义与选型**。

练习命令：`interview-roadmap/01-computer-basics/redis/labs/01-data-types.redis`。

## 工程里怎么用

- **String**：`SET key json EX 3600` 缓存；`INCR` 限流计数；`SETNX` + TTL 简易锁（要配合唯一 value 与 Lua 释锁）。
- **Hash**：`HSET user:id field` 局部更新；`HGETALL` 大对象慎用。
- **List**：`BRPOP` 阻塞队列；Stream 更适持久化消费组场景。
- **ZSet**：热榜 `ZREVRANGE`；按 score 扫延迟任务。
- 统一 **key 命名**：`biz:entity:id`；控制 value 大小（< 10KB 经验值，视网卡而定）。
- 监控：**内存碎片**、`maxmemory-policy`（`allkeys-lru` vs `volatile-lru`）。

## 面试常追问

1. Redis 单线程为什么还快？（内存、I/O 多路复用、简单数据结构）
2. ZSet 底层跳表 + hash 表各干什么？
3. List 能做可靠队列吗？和 Stream 比？
4. 大 key 有什么问题？怎么拆？
5. 过期 key 什么时候删？
6. Bitmap 和 String 什么关系？布隆过滤器 Redis 有吗？（RedisBloom 模块）