---
title: 浏览器 vs Node：两套事件循环差别在哪？
published: 2026-12-04
description: libuv 阶段、process.nextTick、setImmediate 与浏览器渲染帧的关系，帮助答全栈面试。
tags: [JavaScript, Node.js, 事件循环, 面试]
category: 技术
series: 事件循环
seriesOrder: 3
draft: false
---

同是 JavaScript，**浏览器**和 **Node** 的调度模型并不相同。全栈或 Node 岗常会追问 `nextTick`、`setImmediate` 和 libuv 阶段。

## 30 秒怎么答

**浏览器**：宏任务 / 微任务为主轴，夹杂 `requestAnimationFrame` 与渲染；没有 `process.nextTick`。

**Node（现代）**：基于 **libuv** 事件循环，分多个阶段（timers、pending callbacks、poll、check、close callbacks 等）。
此外有两条「插队」队列：

1. **`process.nextTick`**：在任意阶段之间、**优先级最高**，清空后再进微任务（Promise）。
2. **`setImmediate`**：在 **check** 阶段执行，常在 I/O 回调之后。

因此 Node 里典型顺序题会同时出现 `nextTick`、Promise、`setImmediate`、`setTimeout` —— 不能照搬浏览器口诀。

## 原理

### 浏览器补充

- 每个 tab 有事件循环；`postMessage`、`MessageChannel` 也可调度宏任务。
- **渲染**：微任务清空后、下一宏任务前，可能执行 rAF、样式计算与绘制（见 lab 03）。
- `MutationObserver` 是微任务，适合观察 DOM 变化而不阻塞绘制太久。

### Node 阶段（简化记忆）

| 阶段 | 常见来源 |
|------|----------|
| timers | 到期的 `setTimeout` / `setInterval` |
| poll | I/O 完成、可能阻塞等待 |
| check | `setImmediate` |
| close | 如 `socket.on('close')` |

`process.nextTick` 不属于上图阶段，每次阶段切换前可把 nextTick 队列跑完——过多 nextTick 会饿死 I/O（面试常点）。

### 对比 Promise 微任务

- 浏览器：一个微任务队列，与 HTML 规范对齐。
- Node：Promise 回调在 **微任务队列**；与 `nextTick` 分离，**nextTick 先于 Promise**。

### Workers

- 浏览器 Web Worker：独立线程 + 自己的事件循环，通过 `postMessage` 与主线程通信。
- Node `worker_threads`：类似，共享内存可选 `SharedArrayBuffer`。

## 工程里怎么用

### 浏览器

- 长任务切片：`requestIdleCallback`（兼容性注意）或 `setTimeout(0)` 分片处理大数组。
- 优先 `requestAnimationFrame` 做视觉更新，避免在 microtask 里反复读写 DOM 造成布局抖动。

### Node

- I/O 密集：回调 / Promise 即可，理解 poll 阶段有助于解释「为什么有时 setImmediate 比 setTimeout(0) 先执行」。
- CPU 密集：**不要**占满主线程，用 Worker 线程或拆进程。
- 库作者少用 `process.nextTick` 对外暴露语义，除非明确需要早于 Promise；更推荐 `queueMicrotask` 做跨环境一致的小调度。

### 同构代码

同一份 TS 在 Vite 与 Nest 跑时，别依赖 `setImmediate` 在浏览器存在（需 polyfill 或条件分支）。

实验：`event-loop/labs/03-render-timing`（浏览器侧）；Node 可在 REPL 里对比：

```js
setTimeout(() => console.log("timeout"), 0);
setImmediate(() => console.log("immediate"));
process.nextTick(() => console.log("nextTick"));
Promise.resolve().then(() => console.log("promise"));
```

（I/O 上下文中顺序可能与纯 main 脚本略有不同，要以实测为准。）

## 面试常追问

1. `process.nextTick` 和 `queueMicrotask` 选谁？跨平台库倾向 `queueMicrotask`；Node 特有「更早」语义用 nextTick。
2. `setImmediate` 和 `setTimeout(fn, 0)` 在 Node 里谁快？依赖是否从 I/O 回调出来；经典题为点在 poll 里 immediate 常更早。
3. Node 11+ 微任务与浏览器对齐了吗？大致与 HTML 微任务更一致，但 **nextTick 仍在 Promise 之前**。
4. 为什么单线程还能高并发？I/O 非阻塞 + 多路复用，计算仍靠线程池（部分 fs/crypto）。
5. Deno / Bun 呢？大致仍事件循环 + 微任务模型，细节实现不同，答法应说明「以 Node/浏览器为主、其他运行时查文档」。