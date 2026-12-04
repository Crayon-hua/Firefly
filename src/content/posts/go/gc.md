---
title: Go GC 是怎么工作的？
published: 2026-12-04
description: 三色标记、写屏障与 GOGC，从分配压力到线上调优。
tags: [Go, GC, 面试]
category: 技术
series: Go
seriesOrder: 3
draft: false
---

STW 已不是「全程停世界」，但分配太快照样 CPU 花在扫堆上；先看分配率再看拍脑袋调 GOGC。

## 30 秒怎么答

Go 使用**并发三色标记清除**：从根出发标记可达对象，未标记的回收。
**写屏障**在并发标记期间保证「不会漏标」新引用（混合写屏障）。
GC 触发与**堆增长目标**相关，默认 `GOGC=100` 表示新堆大小约为上次存活代的 2 倍时触发下一 cycle（口述为「按上次 live heap 的比例」即可）。
**STW** 极短，主要用于开启/结束标记等；大部分标记与用户代码并发。
降分配（复用 buffer、sync.Pool、少逃逸）往往比盲目调 `GOGC` 更有效。

## 原理

### 三色

| 颜色 | 含义 |
|------|------|
| 白 | 未访问，回收候选 |
| 灰 | 已发现，子引用未扫完 |
| 黑 | 已扫描完成 |

并发标记时，mutator 修改指针靠写屏障把「黑→白」危险边遮住。

### 关键指标

- `runtime.MemStats`：`Alloc` 当前堆占用、`TotalAlloc` 累计分配、`NumGC` 次数、`PauseNs` 停顿数组。
- `GODEBUG=gctrace=1`：每次 GC 一行日志，看 `pause` 与 `heap_live`。
- `GOGC` / `debug.SetGCPercent`：调触发频率；`GOGC=-1` 可关自动 GC（仅特殊场景）。

### 与 JVM GC 的面试对比句

Go GC 面向**低延迟**、**全流程并发**为主，极少手工分代；Java 分代收集器选择与调优维度更多，但 Go 仍要关心**分配速率**和**指针密度**。

## 工程里怎么用

1. **pprof heap**：看 `inuse_space` 热点类型，区分泄漏 vs 缓存过大。
2. **压测前后对比** `NumGC`、P99 延迟；分配热点用 `alloc_space` profile。
3. **大对象**：切片/map 预分配 `make([]T, 0, cap)` 减少扩容复制。
4. **sync.Pool**：短命、可重建对象复用；注意 Pool 在 GC 时可能清空，不能当长期缓存。

实验：`interview-roadmap/06-go/gc/labs/01-alloc-gc`，循环 `make([]byte, 1<<20)` 观察 `ReadMemStats` 中 `Alloc` / `NumGC` 变化。

## 面试常追问

1. 三色标记为什么需要写屏障？浮动垃圾能说吗？
2. `GOGC=100` 具体什么意思？调大调小利弊？
3. STW 在 Go GC 里还在哪些点发生？
4. 什么对象在栈上什么在堆上？逃逸分析对 GC 压力的影响？
5. `sync.Pool` 和 GC 的关系？为什么不适合做连接池长期持有？