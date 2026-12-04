---
title: goroutine 泄漏怎么排查和避免？
published: 2026-12-04
description: 阻塞、未取消的 context 与 pprof，从泄漏演示到工程习惯。
tags: [Go, 并发, 面试]
category: 技术
series: Go
seriesOrder: 4
draft: false
---

goroutine 泄漏不会马上 OOM，但会把内存和调度队列慢慢拖死；长期运行的服务必须能「收口」。

## 30 秒怎么答

**泄漏**指 goroutine 永远阻塞，无法退出（常见：等永不关闭的 channel、忽略 `ctx` 取消、HTTP 未设超时）。
现象：`runtime.NumGoroutine()` 或 `pprof/goroutine` 曲线只涨不降。
规避：**父 context 取消向下传**、`defer cancel()`、`select` 监听 `ctx.Done()`；HTTP/gRPC **客户端服务端都设超时**。
结束时用 `WaitGroup` 等 worker 退出；别在库里无界 `go` 不告诉调用方如何停止。

## 原理

### 典型泄漏路径

1. **单向等待**：`ch <- v` 或 `<-ch` 永远没有配对方。
2. **定时器**：`time.NewTicker` 未 `Stop`；旧代码里 `time.After` 在循环里可能堆积 timer（已知改进，仍应用 `Timer` 复用或 ctx）。
3. **锁**：某个 G 持锁阻塞，其它 G 永久等锁（更像死锁，也会在 profile 里堆着）。
4. **忽略 cancel**：`context.WithCancel` 后子 goroutine 不读 `Done()`。

### 正确生命周期

```text
父: ctx, cancel := context.WithTimeout(...)
    go worker(ctx, ...)
    ...
    cancel() 或等超时 → worker select 到 Done → return
父: wg.Wait() 确认收尾
```

关闭 channel 只应由**发送方**在不会再发时执行，用于通知消费者「没有更多数据」；与 context 取消是两种信号，可组合使用。

## 工程里怎么用

1. **长驻服务**：启动时记录 baseline goroutine 数；发布后定时对比，或接入 metrics（`go_goroutines`）。
2. **排查**：`curl /debug/pprof/goroutine?debug=2` 或 `go tool pprof`，看重复栈（同一函数成千上万次）。
3. **请求级 goroutine**：每个请求起的后台任务必须绑定 `request context`，客户端断开时一并结束。
4. **单元测试**：`go test` 里用 `runtime.NumGoroutine()` 前后差（如 `leaktest` 思路）抓回归。

对比 demo：`interview-roadmap/06-go/runtime/labs/01-goroutine-leak`——无消费的 channel 泄漏 vs `context.Cancel` 正常退出。

## 面试常追问

1. goroutine 泄漏和内存泄漏是一回事吗？
2. `context` 取消后，还在阻塞 syscall 的 goroutine 会怎样？
3. 为什么不要在多个 goroutine 里 `close` 同一个 channel？
4. `WaitGroup` 使用错了会怎样（Add 在 go 外面、计数不匹配）？
5. 如何用 pprof 判断是哪种泄漏（栈顶函数如何读）？