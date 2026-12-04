---
title: Redis RDB 和 AOF 怎么选？
published: 2026-12-04
description: 快照 RDB、追加日志 AOF、混合持久化与主从复制下的数据安全权衡。
tags: [Redis, 持久化, RDB, AOF, 面试]
category: 技术
series: Redis
seriesOrder: 2
draft: false
---

## 30 秒怎么答

Redis 数据在内存，掉电会丢。持久化两条路：

- **RDB**：周期性 **fork** 子进程把内存快照写到 `dump.rdb`，恢复快、文件紧凑；可能丢最近一次快照后的写入。
- **AOF**：追加写每条修改命令，**fsync 策略**决定丢多少（每秒/每命令/由 OS）；文件大，需 **rewrite** 压缩。

生产常用 **混合持久化（Redis 4+）**：AOF rewrite 时开头用 RDB 格式嵌入，后续增量 AOF，兼顾重启速度与完整性。还要靠 **主从 + 哨兵/Cluster** 做高可用，不只靠单机持久化。

## 原理

### RDB 触发

`SAVE` 阻塞；`BGSAVE` 后台；配置 `save m n`（m 秒 n 次变更）。fork 时 **写时复制**：父进程继续服务，子进程写快照；内存飙升期要预留。

### AOF 流程

命令写 **AOF buffer** → `appendfsync`：

| appendfsync | 说明 |
|-------------|------|
| always | 每条 fsync，最安全最慢 |
| everysec | 每秒 fsync，最多丢 1 秒 |
| no | 由内核刷盘 |

重写：`BGREWRITEAOF` 用当前内存状态生成最短命令集，替换旧文件。

### 混合持久化

`aof-use-rdb-preamble yes`：rewrite 文件 = RDB 全量 + 增量 AOF，加载先读 RDB 再重放 AOF。

### 复制

主从异步复制，**环形缓冲区**；断线重连部分同步。完全同步前从库可能落后；读写分离要接受最终一致或读主。

## 工程里怎么用

- 缓存场景：可 **关闭持久化** 或仅 RDB 低频，丢了可重建。
- 会话/计数等可重建性弱：`AOF everysec` + 副本。
- 磁盘：AOF 放 SSD；`no-appendfsync-on-rewrite` 减轻 rewrite 抖动。
- 备份：定时拷 `dump.rdb`/AOF 到对象存储；演练 **restore**。
- 升级：先升从库；`redis-check-aof` / `redis-check-rdb` 体检。
- 与 **maxmemory** 配合：淘汰策略与持久化无冲突，但大量过期仍写 AOF。

故障切换：哨兵选主；客户端用 Sentinel 地址；注意 **brain split** 与 `min-slaves-to-write` 类配置历史包袱。

### 演练清单

1. 故意 `kill -9` 主库，看 RTO 是否满足 SLA。
2. 删 AOF 后仅用 RDB 冷启动，核对丢数据窗口。
3. 在从库跑 `DEBUG POPULATE` 压数据后测 rewrite 时长与主库延迟尖刺。
4. 记录 `latest_fork_usec`，评估实例内存与 fork 风险。

## 面试常追问

1. fork 做 RDB 时内存会翻倍吗？COW 如何理解？
2. AOF rewrite 会阻塞吗？期间新命令怎么处理？
3. RDB 和 AOF 同时开，重启用哪个？
4. everysec 最多丢一秒，业务能接受吗？
5. 主从复制是同步还是异步？写丢了怎么办？
6. Redis Cluster 槽迁移与持久化关系？
7. 磁盘满了 Redis 会怎样？