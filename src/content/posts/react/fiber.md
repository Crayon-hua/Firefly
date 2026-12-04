---
title: React Fiber 架构解决什么问题？
published: 2026-12-04
description: 可中断渲染、双缓冲 Fiber 树与 Scheduler 优先级，口述 + 教学模拟页。
tags: [React, 前端, 面试, Fiber]
category: 技术
series: React
seriesOrder: 2
draft: false
---

React 16 引入 Fiber，把 **同步递归 render** 改成 **可中断、可恢复的工作单元**，为高优先级更新让路。

## 30 秒怎么答

老 reconciler 是递归栈，一旦开始无法打断，大列表更新会 **长时间占用主线程**。

Fiber 把每个组件变成一个 **Fiber 节点**（链表结构），工作拆成 **work loop**，可在帧间隙执行；紧急交互可 **打断** 低优先级任务。

两棵树：**current**（已展示）与 **workInProgress**（构建中），完成后 **commit** 一次性切换。

调度由 **Scheduler**（优先级 + 时间切片）配合 `requestIdleCallback` / `MessageChannel` 等机制。

## 原理

### Fiber 节点（概念字段）

- `type` / `key` / `child` / `sibling` / `return`：树与遍历指针
- `alternate`：指向另一棵树的对应节点（双缓冲）
- `flags`：增删改等副作用标记，commit 阶段统一处理
- `lanes`：优先级相关（React 18 并发特性）

### 两个阶段

```text
Render 阶段（可中断）：构建 WIP 树，标记 flags
Commit 阶段（不可中断）：DOM 更新、layout、useLayoutEffect
```

教学模拟（非真实源码）：`interview-roadmap/04-react/fiber/labs/01-fiber-concept` — 用 rAF 切片假工作，对比「紧急按钮」响应。

### 并发特性（React 18+）

`startTransition` 标记低优先级更新；`useDeferredValue` 延迟展示；Suspense 与 **offscreen** 树配合展示 fallback。

## 工程里怎么用

1. **大列表**：虚拟滚动减少 Fiber 数量；`memo` + 稳定 props 减少 reconcile 范围。
2. **输入搜索**：关键词用 state，结果集用 `useDeferredValue` 或 transition，保持输入流畅。
3. **避免 render 阶段副作用**：不要在 render 里写 fetch 或改 DOM，留给 effect / 事件。
4. **Profiler**：看「为什么会渲染」；结合 React DevTools 火焰图定位慢组件。
5. **别自己造 Fiber**：理解即可；性能问题优先数据结构与组件边界。

## 面试常追问

1. Fiber 和老 stack reconciler 最大区别？
2. render 和 commit 为何 commit 不能中断？
3. 双缓冲如何减少用户看到半成品 UI？
4. Lane 模型和旧的 expirationTime 有何直觉差异？
5. Fiber 和 Generator/协程有什么关系？（口述级即可）