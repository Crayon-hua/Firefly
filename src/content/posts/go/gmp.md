---
title: Go 的 GMP 调度模型是什么？
published: 2026-12-04
description: G、M、P 分工与 GOMAXPROCS，goroutine 如何映射到 OS 线程。
tags: [Go, 调度, 面试]
category: 技术
series: Go
seriesOrder: 1
draft: false
---

goroutine 很轻，不等于「无限并行」；真正并行度受 P 和 `GOMAXPROCS` 约束。

## 30 秒怎么答

**G**（goroutine）、**M**（OS 线程）、**P**（逻辑处理器）是 Go 调度三要素。
G 要跑必须先挂在 **P** 的本地队列；M 必须绑定 P 才能执行 Go 代码。
**P** 个数默认约等于 `GOMAXPROCS`（常为 CPU 核数），决定**并行**执行 Go 代码的线程上限。
G 阻塞在系统调用时，M 可能剥离 P，P 可交给别的 M，避免整核闲着。
工作窃取：P 本地队列空时从别的 P 偷 G，平衡负载。

## 原理

### 谁干什么

| 实体 | 含义 |
|------|------|
| G | 用户协程，栈初始小、可扩容 |
| M | 内核线程，真正在 CPU 上跑 |
| P | 调度上下文 + 本地 G 队列，M 执行 Go 代码的「门票」 |

### 常见调度路径（口述）

1. `go fn()` 创建 G，优先放进当前 P 的 runqueue。
2. M 绑定 P，循环取 G 执行。
3. G 阻塞（channel、锁、 syscall）：运行时可能把 M 与 P 解绑，syscall 返回后再找 P。
4. `runtime.Gosched()` 主动让出；时间片到了也会被抢占（Go1.14+ 异步抢占）。

### GOMAXPROCS

- `runtime.GOMAXPROCS(n)`：设置可同时执行用户 Go 代码的最大 P 数。
- CPU 密集且无明显阻塞时，接近 `NumCPU` 往往更满；纯 IO 密集可保持默认，靠大量 G 挂起即可。

源码入口（Go 1.22 附近）：`runtime/proc.go` 中 `schedule`、`execute`，`runtime/runtime2.go` 中 `g`、`m`、`p` 结构体。

## 工程里怎么用

1. **CPU 密集批处理**：用 worker 池限制并发 G 数，避免百万 G 抢锁；`GOMAXPROCS` 一般保持默认即可，先 profile 再调。
2. **不要将 goroutine 数当并行度**：8 个 worker 自旋 vs `NumCPU` 的差异可在 `06-go/gmp/labs/01-gomaxprocs` 本地跑一遍。
3. **阻塞 syscall**：大量阻塞会创建更多 M（有上限），注意文件描述符与线程数；网络 IO 优先用 netpoller（epoll 等）那一路。
4. **排查卡顿**：`pprof` goroutine、trace 看 P 利用率与 syscall 停顿。

## 面试常追问

1. G、M、P 各是什么？没有 P 时 M 能跑 Go 代码吗？
2. goroutine 和线程对比：创建成本、栈、调度方？
3. 什么是 work stealing？为什么需要全局队列？
4. Go1.14 异步抢占解决了什么问题？
5. `GOMAXPROCS=1` 时多个 goroutine 怎么「同时」推进？