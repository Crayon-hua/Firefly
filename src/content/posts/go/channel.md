---
title: Go channel 怎么用？有缓冲和无缓冲区别？
published: 2026-12-04
description: CSP 通信、select 与超时，避免用 channel 硬写锁语义。
tags: [Go, 并发, 面试]
category: 技术
series: Go
seriesOrder: 2
draft: false
---

channel 是「用通信共享内存」，不是用来替代每一种锁；选错缓冲会死锁或丢背压。

## 30 秒怎么答

**无缓冲** channel：`send` 和 `recv` 必须**同时就绪**，用于同步握手。
**有缓冲** channel：缓冲未满可先发、未满可先收，容量是**异步窗口**，不是「更快无限队列」。
**关闭**后：还可读已发送值，读到零值 + `false`；向已关闭 channel 发送会 panic。
**select** 多路复用 + `time.After` 做超时；`default` 实现非阻塞尝试。
原则：谁发送谁 close（通常）；消费者用 `range` 或 `ok` 判断结束。

## 原理

### 底层直觉

- channel 是带锁的环形队列 + 等待队列（发送者 / 接收者 goroutine 挂起在 sudog 链表上）。
- 无缓冲时，数据直接从发送方栈拷贝到接收方（在手shake 路径），强调同步。
- 有缓冲时，元素先入队，解耦短暂的生产消费速度差。

### 常见模式

| 模式 | 写法要点 |
|------|----------|
| 流水线 | 多 stage，每 stage 一个 goroutine + channel 串联 |
| fan-out / fan-in | 多 worker 读同一 job channel，结果汇总到 merge channel |
| 超时 | `select { case <-ch: case <-time.After: }` |
| 退出广播 | `close(done)`，多个 goroutine `select` 监听 |

### 和 mutex 的边界

- 保护**短时不变式**、缓存结构：用 `mutex`。
- **传递所有权**、编排阶段、限流：用 channel 更清晰。

## 工程里怎么用

1. **背压**：有缓冲容量 = 允许的积压深度；过大掩盖消费慢，过小易阻塞上游。
2. **worker 池**：`jobs := make(chan Job, N)`，固定 N 个 worker，避免无界 `go`。
3. **超时与取消**：优先 `context` 取消 + `select`，别只依赖固定 `time.After` 泄漏 timer（Go 版本新行为有优化，仍应 `ctx` 主导）。
4. **别用 channel 做计数锁**：需要时用 `semaphore` 或带缓冲 token channel 显式建模。

本地 lab：`interview-roadmap/06-go/channel/labs/01-unbuffered-buffered`、`02-select-timeout`，在 labs 目录 `go run ./01-unbuffered-buffered` 等。

## 面试常追问

1. 无缓冲和有缓冲在调度上差在哪？谁会被挂起？
2. 关闭 channel 的规则？重复 close 会怎样？
3. `nil` channel 上 send/recv 会怎样？
4. select 多个 case 就绪时怎么选？公平吗？
5. context 和 channel 分工？什么时候用 `ctx.Done()`？