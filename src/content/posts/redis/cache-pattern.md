---
title: 缓存穿透、击穿、雪崩怎么解决？Cache-Aside 是什么？
published: 2026-12-04
description: 旁路缓存读写策略、热点与一致性，以及穿透/击穿/雪崩的工程解法。
tags: [Redis, 缓存, Cache-Aside, 面试]
category: 技术
series: Redis
seriesOrder: 3
draft: false
---

## 30 秒怎么答

**Cache-Aside（旁路缓存）**：读时先查缓存，miss 读 DB 再写回；写时 **先更新 DB 再删缓存**（常见），下次读回填。避免「先删缓存再写 DB」并发下读到旧 DB 再写回脏缓存。

三类故障：

- **穿透**：查不存在的数据，缓存和 DB 都扛不住 → **布隆过滤器**、空值短 TTL、接口校验。
- **击穿**：热点 key 过期瞬间打穿 DB → **互斥重建**、逻辑过期（值里带时间后台异步刷）、热点永不过期+订阅变更。
- **雪崩**：大量 key 同时过期或 Redis 挂 → **TTL 随机**、集群高可用、限流降级、多级缓存。

## 原理

### Cache-Aside 时序

读：

```text
cache.get(k) → hit 返回
            → miss → db.load(k) → cache.set(k) → 返回
```

写（推荐）：

```text
db.update(k) → cache.del(k)
```

双写一致性的细节：删缓存失败要 **重试/消息队列**；延迟双删应对读写并发窗口。

### 与 Read/Write Through、Write Behind

- **Read/Write Through**：应用只认缓存，缓存层自己加载/写 DB（JPA 二级缓存类似思路）。
- **Write Behind**：先写缓存，异步刷 DB，吞吐高但丢数据风险。

互联网业务 Cache-Aside 最常见，可控。

### 穿透 / 击穿 / 雪崩

| 问题 | 根因 | 方向 |
|------|------|------|
| 穿透 | 恶意/异常 id | 布隆、空缓存、WAF |
| 击穿 | 单热点过期 | 锁、永不过期、提前续期 |
| 雪崩 | 相关性失效/故障 | 随机 TTL、熔断、副本 |

### 一致性级别

默认 **最终一致**；强一致要少用缓存或读主库/版本号校验。

## 工程里怎么用

- Key 设计带版本：`user:v2:{id}`，结构变更时整体换前缀。
- 热点检测：监控 **单 key QPS**；本地 **Caffeine** 一级 + Redis 二级。
- 互斥锁：`SET lock NX EX` + Lua 只释自己的锁；锁粒度是 key 级重建。
- 防雪崩：`EX base + random(0,300)`；大促前 **预热**。
- 降级：Redis 不可用切 **静态兜底** 或直读 DB + 限流。

可运行演示：`interview-roadmap/01-computer-basics/redis/labs/02-cache-aside.js`（Map 模拟 Redis）。

监控：命中率、miss 延迟、慢查询、内存驱逐次数。

## 面试常追问

1. 先删缓存还是先写 DB？两种各有什么坑？
2. 为什么要删缓存而不是更新缓存？
3. 布隆过滤器误判会怎样？能删元素吗？
4. 热点 key 在集群上单分片过热怎么办？
5. 本地缓存和 Redis 如何配合一致？
6. 分布式锁和缓存击穿里的互斥锁一样吗？
7. 缓存与数据库双写不一致的真实案例怎么排？