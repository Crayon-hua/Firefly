---
title: 宏任务与微任务：事件循环怎么排队？
published: 2026-12-04
description: 调用栈、任务队列、微任务清空时机，以及经典 setTimeout + Promise 输出题。
tags: [JavaScript, 事件循环, 面试]
category: 技术
series: 事件循环
seriesOrder: 1
draft: false
---

单线程的 JavaScript 靠**事件循环**调度异步：先跑同步，再清微任务，再取一个宏任务。搞清楚顺序，Promise 题和渲染卡顿都好解释。

## 30 秒怎么答

浏览器里大致分：

- **执行栈**：当前同步代码。
- **宏任务（task）**：`script`、整体代码、`setTimeout` / `setInterval`、I/O、`setImmediate`（Node）、UI 事件等。
- **微任务（microtask）**：`Promise.then` / `catch` / `finally`、`queueMicrotask`、`MutationObserver` 等。

一轮循环：**执行一个宏任务** → **清空微任务队列**（直到为空）→ 必要时渲染 → **再取下一个宏任务**。
因此同一宏任务里产生的微任务，一定先于下一个宏任务执行。

## 原理

### 经典题结构

```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
// 1 4 3 2
```

同步 `1、4`；当前宏任务结束清微任务 `3`；下一轮宏任务 `2`。

### 微任务嵌套

微任务里再 `then` 仍会进入**当前轮**的微任务队列，会一口气清空，可能饿死宏任务（极端递归需注意）。

### 与「并发」的关系

宏任务之间的 UI 绘制、用户输入才有机会插入；长同步代码会阻塞页面。

### Node 与浏览器的差异（预告）

Node 有 `process.nextTick`（优先级高于 Promise 微任务）和 `setImmediate`；浏览器没有 `nextTick`。细节见系列第三篇。

## 工程里怎么用

- 把重逻辑拆成 `queueMicrotask` / `Promise.resolve().then` **并不能**让它变快，只是换时机；CPU 密集仍阻塞。
- `await Promise.resolve()` 之后的代码是微任务，适合「让出当前栈、合并 DOM 更新」的细小调度，但不要滥用制造难读的顺序。
- 调试顺序：对不清楚的链路打序号日志，或跑 `event-loop/labs/01-macro-micro`。
- 测性能时区分「宏任务延迟」与「长任务（Long Task）」——后者要用 Web Worker 或切片。

## 面试常追问

1. `setTimeout(fn, 0)` 是立刻执行吗？否，至少排到下一个宏任务；另有最小延迟（嵌套层级、浏览器节流）。
2. `Promise` 构造器里的代码是微任务吗？不是，构造器是**同步**执行；只有 `then` 回调是微任务。
3. `queueMicrotask` 和 `Promise.then` 谁先？同一轮按入队顺序 FIFO。
4. 微任务里 `setTimeout` 何时跑？当前微任务清空后，下一轮宏任务。
5. `requestAnimationFrame` 算宏还是微？都不算同一套分类；在渲染流水线里、通常在本轮微任务之后、绘制之前，见 lab 03。

动手：`event-loop/labs/01-macro-micro`。