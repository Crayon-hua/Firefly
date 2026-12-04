---
title: React Hooks 规则与常见坑有哪些？
published: 2026-12-04
description: 只在顶层调用、依赖数组、批更新与闭包陈旧值，附可运行 Lab 路径。
tags: [React, 前端, 面试, Hooks]
category: 技术
series: React
seriesOrder: 1
draft: false
---

Hooks 让函数组件拥有状态与副作用，但 **调用顺序必须稳定**，否则内部链表会对不上。

## 30 秒怎么答

两条铁律：**只在函数最顶层调用 Hook**；**只在 React 函数组件或自定义 Hook 里调用**。

`useState` / `useReducer` 管状态；`useEffect` 管副作用；`useMemo` / `useCallback` 做引用稳定与昂贵计算缓存。

React 18 **自动批处理** 多次 setState（事件、Promise、setTimeout 内默认合并一次 render）。

依赖数组写错会导致 **陈旧闭包** 或 **无限循环**。

## 原理

### 为什么不能条件调用

React 用 Fiber 上 **Hook 链表** 按调用顺序存 state/effect。某次 render 少调一个 Hook，后续全错位。

### useEffect 执行时机

```text
render（纯）→ commit DOM → layout effects → paint → passive effects（useEffect）
```

`useLayoutEffect` 在 paint 前同步执行，适合测量 DOM；一般用 `useEffect` 避免阻塞绘制。

### 批更新（Batching）

同一事件或 React 调度上下文中的多次 `setState` 合并；需要立即刷 DOM 时用 `flushSync`（慎用）。

练习：`interview-roadmap/04-react/hooks/labs`（4192）— `01-useState-batch`、`02-useEffect-deps`。

### 闭包陷阱

```js
// 依赖 [] 时 effect 里读到的是初次 render 的 props/state
useEffect(() => {
  const id = setInterval(() => console.log(count), 1000);
  return () => clearInterval(id);
}, []); // count 永远不变 → 应加 [count] 或函数式更新
```

## 工程里怎么用

1. **抽自定义 Hook**：`useUser(id)` 封装请求、loading、error，组件里只留 UI。
2. **依赖诚实**：开启 `eslint-plugin-react-hooks`；复杂对象用 `useMemo` 稳定或拆成原始依赖。
3. **effect 职责单一**：一个 effect 一件事；清理函数取消订阅、abort fetch。
4. **避免滥用 useMemo**：先 Profiler 证明子组件 render 昂贵；过早优化增加心智负担。
5. **表单/高频输入**：受控 + debounce；或用 `useDeferredValue` / `startTransition`（React 18）。

## 面试常追问

1. 为什么 Hooks 不能放在 if/for 里？
2. `useEffect` 和 `useLayoutEffect` 选型？
3. 函数式更新 `setState(fn)` 解决什么问题？
4. React 18 批处理和 17 有何不同？
5. 自定义 Hook 命名为什么要 `use` 开头？