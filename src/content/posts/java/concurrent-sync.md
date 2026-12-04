---
title: Java 并发里的 synchronized 和 volatile 怎么用？
published: 2026-12-04
description: 锁、可见性与有序性，从竞态演示到工程选型。
tags: [Java, 并发, 面试]
category: 技术
series: Java
seriesOrder: 2
draft: false
---

`i++` 在并发下丢更新，多半是「原子性 + 可见性」没一并考虑，而不是少写一行 log。

## 30 秒怎么答

**synchronized** 管同一把锁上的**互斥**进入，并保证解锁前的写入对后续加锁线程**可见**（ monitor 语义）。
**volatile** 保证单次读写的**可见性**和**禁止特定重排序**，**不**保证 `i++` 这种读改写整体原子。
竞态用锁、`java.util.concurrent` 原子类或并发容器；一写多读的停止标志可用 `volatile`。
`java.util.concurrent` 包里的 `Lock`、`Atomic*` 往往更灵活（超时、中断、读写锁）。

## 原理

### synchronized

- 可修饰实例方法、静态方法、代码块；锁对象分别是实例、`Class` 对象、括号内对象。
- 字节码层：`monitorenter` / `monitorexit`；JIT 有锁消除、锁粗化、偏向锁等优化（新版本偏向锁策略有调整，面试提一句即可）。
- `happens-before`：对同一把锁，解锁 happens-before 后续加锁。

### volatile

- 写后立即对其他线程可见（通过内存屏障 / 缓存一致性协议实现，口述到「禁止把变量只留在 CPU 缓存而不刷回」即可）。
- 典型：`running` 停止标志、双重检查锁里的 `instance`（需配合正确发布语义）。
- **不能**替代锁：`count++` 仍需 `synchronized`、`AtomicInteger` 或 `LongAdder`。

### 对比速记

| 能力 | synchronized | volatile |
|------|----------------|----------|
| 互斥 | 是 | 否 |
| 可见性 | 是（释放锁） | 是 |
| 复合操作原子性 | 临界区内是 | 否 |

## 工程里怎么用

1. **共享可变状态**：优先把状态封装在线程安全类里，对外用小接口，而不是到处 `synchronized`。
2. **高并发计数**：`LongAdder` 优于反复 `synchronized` 的自旋热点。
3. **停止线程**：不要用 `Thread.stop`；用 `volatile boolean` 或 `interrupt` + 可中断阻塞。
4. **双重检查单例**：内部类 holder 或枚举单例更省心；若 DCL，实例字段必须 `volatile`。

Demo：`interview-roadmap/05-java/concurrent/labs` 下 `SyncDemo`（无锁丢计数 vs 有锁正确）与 `VolatileDemo`（停止标志可见性）。

## 面试常追问

1. `synchronized` 和 `ReentrantLock` 区别？什么场景用哪个？
2. `volatile` 能保证有序性吗？和 `happens-before` 怎么对应？
3. 什么是指令重排序？为什么 DCL 需要 volatile？
4. 锁升级过程（偏向 → 轻量 → 重量）口述要点？
5. `wait` / `notify` 为什么必须在 synchronized 块里调用？