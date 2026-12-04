---
title: Promise 与 async/await：异步代码为什么「像同步」？
published: 2026-12-04
description: Promise 三种状态、then 链式调度、await 拆成微任务，以及错误处理与并发模式。
tags: [JavaScript, Promise, async, 面试]
category: 技术
series: 事件循环
seriesOrder: 2
draft: false
---

`async/await` 是 Promise 的语法糖，但面试经常考：**await 到底断在哪儿**、错误怎么传递、和 `then` 是否完全等价。

## 30 秒怎么答

**Promise**：三种状态 `pending` → `fulfilled` / `rejected`，不可逆。
`then` 注册回调进微任务；返回的新 Promise 由回调返回值决定链式结果。

**async 函数**：必然返回 Promise。
`await x` 等价于 `Promise.resolve(x).then(continuation)` —— **`await` 之后的代码是微任务**，前面的同步继续执行。

错误：`reject` 或 `throw` 沿链传播；`async` 里未捕获的 `throw` 会让返回的 Promise reject。

## 原理

### 执行顺序示例

```js
async function f() {
  console.log("A");
  await null;
  console.log("B");
}
console.log("C");
f();
console.log("D");
// C A D B
```

`A` 同步；`await` 挂起并把 `B` 排到微任务；`C、D` 同步；最后 `B`。

### then 链

每个 `then` 返回新 Promise；若返回普通值，等价 `Promise.resolve(value)`；若返回 Thenable，会吸收。

`async function` 里 `return 1` 即 `Promise.resolve(1)`。

### 错误处理

- `p.catch(fn)` 处理 reject；`fn` 抛错会传到下一个 catch。
- `try/catch` 包住 `await` 可同步写法捕获异步错误。
- **未处理的 rejection**：浏览器 `unhandledrejection` 事件；生产环境要上报。

### 并发 vs 串行

- 串行：`for (const id of ids) { await fetch(id); }` —— 慢，简单。
- 并发：`await Promise.all(ids.map(fetch))` —— 同时发请求；注意失败策略用 `allSettled` 或单独 catch。

`Promise.all` 一个 reject 即全 reject；`allSettled` 等全部结束再给结果数组。

## 工程里怎么用

- 业务层用 `async/await` 提高可读性；库边界仍可暴露 Promise。
- 避免在循环里无意义 `await`（除非故意串行）；批量接口用并发 + 限流（p-limit）。
- 取消请求：`AbortController` 与 `fetch` 配合，而不是靠「忽略旧 Promise」。
- React 18+：`use` / Suspense 与 Promise 集成；注意严格模式下双重调用对副作用的影响。

实验：`event-loop/labs/02-async-await`。

## 面试常追问

1. `async` 没有 `await` 还算异步吗？函数体同步跑完，返回已 resolve 的 Promise。
2. `return await promise` 和 `return promise` 区别？错误栈与吞错行为在边界情况有细微差别；一般直接 `return promise`。
3. `Promise.resolve().then(() => console.log(1)); console.log(2);` 顺序？`2` 然后 `1`。
4. 如何实现 `sleep(ms)`？`new Promise(r => setTimeout(r, ms))` —— 宏任务唤醒，不是忙等。
5. `async` 顶层 await？ES 模块支持；脚本加载顺序与初始化要单独考虑。

## 和事件循环的衔接

把 `async` 函数看成「用同步语法写的一组 `then`」。
分析任何题目：标出同步块 → 标出每个 `await` / `then` 入队的微任务 → 再标 `setTimeout` 宏任务。