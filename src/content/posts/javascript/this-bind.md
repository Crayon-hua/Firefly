---
title: JavaScript 里 this 怎么绑定？call / apply / bind
published: 2026-12-04
description: 默认、隐式、显式、new 与箭头函数五种规则，以及工程里如何避免 this 丢失。
tags: [JavaScript, 前端, 面试]
category: 技术
series: JavaScript 基础
seriesOrder: 1
draft: false
---

`this` 不是定义时确定，而是**调用时**由执行上下文决定。面试要能按规则归类，并说出丢失场景和修复方式。

## 30 秒怎么答

五条规则，按优先级理解：

1. **new 绑定**：`new Fn()` 时 `this` 指向新对象。
2. **显式绑定**：`call` / `apply` / `bind` 传入的第一个参数作为 `this`。
3. **隐式绑定**：`obj.method()` 时 `this` 指向 `obj`。
4. **默认绑定**：独立函数调用，非严格模式指向全局对象（浏览器里是 `window`），严格模式为 `undefined`。
5. **箭头函数**：没有自己的 `this`，捕获定义时的词法 `this`。

`bind` 返回新函数；`new` 绑定过的构造函数，`this` 仍给实例，不会被 `bind` 的上下文覆盖。

## 原理

### 隐式丢失

```js
const fn = obj.greet;
fn(); // 不是 obj.greet()，没有隐式绑定
```

赋值、回调传参、解构都可能导致「方法变普通函数」。

### call / apply / bind

- `fn.call(ctx, a, b)` — 参数列表。
- `fn.apply(ctx, [a, b])` — 参数数组。
- `const g = fn.bind(ctx)` — 永久绑定 `this`（部分绑定参数可选）。

### 箭头函数

适合**不希望自己 `this` 的回调**（如 `setTimeout`、数组方法里若要用外层 `this`）。不适合作为对象方法或构造函数。

### 手写 bind 要点（口述）

返回函数 `bound`；若 `new bound(...args)` 则把 `this` 交给原函数构造；否则用指定的 `ctx` 调用原函数。

## 工程里怎么用

- React 类组件：早期用 `bind` 或类字段箭头绑定事件处理函数。
- 抽离方法传给子组件：优先箭头、`.bind`、或包装 `(e) => this.onClick(e)`。
- 工具库：`Array.prototype.slice.call(arguments)` 等老式写法用 `apply`；现代用 rest 参数即可。
- **默认用严格模式**（模块 / `"use strict"`），减少默认绑定踩坑。

本地可跑 interview-roadmap 的 `js-basic/labs/01-this-bind`，对照 Console 与页面日志。

## 面试常追问

1. `bind` 之后还能 `call` 改 `this` 吗？不能。
2. `new (fn.bind(obj))` 时 `this` 是谁？新实例，不是 `obj`。
3. 箭头函数能用 `call` 改 `this` 吗？不能，忽略了。
4. 类和 `this`？类方法自动处于严格模式；`this` 由调用方式决定（注意解绑）。
5. 手写 `myBind` 需要处理哪些边界？`new`、函数拷贝 `length` / `name`（加分项）。