---
title: React.memo、useMemo、useCallback 该怎么用？
published: 2026-12-04
description: 何时能少 render、何时只会更慢，以及 props 引用稳定的前提。
tags: [React, 前端, 面试, 性能优化]
category: 技术
series: React
seriesOrder: 3
draft: false
---

这三者经常被误用成「性能三连招」；正确思路是 **先证明 render 贵，再收窄更新范围**。

## 30 秒怎么答

`React.memo`：**组件** props 浅比较相等则跳过 render。

`useMemo`：缓存 **计算结果**；`useCallback`：缓存 **函数引用**（等价于 `useMemo(() => fn, deps)`）。

它们只在与 **子组件 memo** 或 **依赖引用比较的 Hook** 配合时才有意义；父组件每次传入新对象/新函数会让 memo 失效。

默认先写清晰代码，用 Profiler 找瓶颈，再定点优化。

## 原理

### 一次父组件更新的路径

```text
父 setState → 父 render → 默认所有子 render
→ 子有 memo 且 props 浅相等 → 跳过子 render
```

`useCallback` 保证 `onClick` 引用稳定；否则 `memo(Child)` 每次仍重渲染。

练习页：`interview-roadmap/04-react/performance/labs/01-memo-callback`（`createElement` 对比 plain vs memo）。

### useMemo 的成本

记忆化本身有开销；依赖比较 + 存储。仅当计算显著贵（大数组过滤、复杂推导）或需要 **同一引用** 给 `useEffect` 依赖时才值得。

### 与 Concurrent 的关系

过度 memo 可能掩盖数据流问题；`startTransition` 降低优先级有时比层层 memo 更健康。

## 工程里怎么用

1. **列表行组件**：`memo` + 行数据 props 稳定；不要用 `index` 当 key 导致行状态错乱。
2. **Context**：拆分 Provider 或 `useMemo` value，避免任意字段变化导致全屋重渲染。
3. **回调下传**：事件用 `useCallback` 配合 memo 子组件；或把状态移到子组件本地。
4. **第三方库实例**：`useMemo(() => new Editor(...), [deps])` 避免重复构造；销毁放 effect cleanup。
5. **测量**：React DevTools Profiler、`why-did-you-render`（仅开发）；优化后对比 commit 时长。

## 面试常追问

1. `useCallback` 不传依赖数组会怎样？
2. 上下文 value 是 `{ a, b }` 字面量，为何子组件总重渲染？
3. `memo` 第二参数自定义比较函数何时用？风险？
4. Vue 的 `computed` 和 React `useMemo` 异同？
5. 什么时候 **不该** 用 memo？