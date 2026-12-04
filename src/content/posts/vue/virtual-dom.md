---
title: Virtual DOM 与 diff 算法怎么理解？
published: 2026-12-04
description: VNode、patch 与双端 diff 直觉，以及何时 VDOM 反而更慢。
tags: [Vue, 前端, 面试, VirtualDOM]
category: 技术
series: Vue
seriesOrder: 2
draft: false
---

Virtual DOM 不是「比直接操作 DOM 更快」，而是用 **可预测的声明式更新 + 批量 patch** 降低手写 DOM 的成本。

## 30 秒怎么答

组件 render 产出 **VNode 树**（轻量 JS 描述），与上一帧做 **diff** 得到 patch，再应用到真实 DOM。

Vue 3 在编译期做 **静态提升 / patchFlag**，运行时只 diff 动态节点，比纯 runtime diff 更省。

核心价值：**开发效率 + 跨平台（渲染器）**；性能靠编译优化和合理的组件拆分，而非「VDOM 神话」。

## 原理

### VNode 与 patch 流程

```text
render() → VNode 树
         ↓
prevVNode vs nextVNode → diff → patches
         ↓
patch(realDOM, patches) → 最小化 DOM 操作
```

教学版最小实现见 `interview-roadmap/03-vue/virtual-dom/labs/01-simple-vdom`（`createElement` / `diff` / `patch`，端口 4191）。

### Vue 3 diff 要点（口述版）

- **同层比较**：不跨层级移动节点（移动等价于先删后增），降低复杂度。
- **类型不同**：直接替换整棵子树。
- **key**：列表兄弟节点用稳定 key，避免错误复用 DOM 状态（输入框内容、动画）。
- **patchFlag**：编译器标记「仅文本 / class / props」等，runtime 跳过静态子树。

### 与 React 的共性

都是 **协调（reconciliation）**：比较两棵树，生成副作用列表。差异在编译优化、Fragment、Teleport 等平台特性。

## 工程里怎么用

1. **列表必须 key**：用业务 id，不要用 `index` 当 key（排序/插入会错位）。
2. **减少 render 范围**：大页面拆子组件，让 diff 子树更小；配合 `v-memo`（Vue 3.2+）缓存子树。
3. **避免无意义父级重渲染**：props 稳定、按列订阅状态；必要时 `shallowRef` 存大对象。
4. **别迷信 VDOM**：超高频局部更新（画布、图表）可考虑 imperative API 或 Canvas。
5. **调试**：Vue DevTools 看组件更新原因；Performance 面板看 Layout / Recalculate Style 是否过量。

## 面试常追问

1. VDOM 一定比直接改 DOM 快吗？举反例。
2. 为什么需要 key？不用 key 会怎样？
3. Vue 3 静态提升、patchFlag 分别解决什么？
4. diff 时间复杂度大概多少？同层策略取舍是什么？
5. SSR 字符串渲染和客户端 hydrate 时 VDOM 扮演什么角色？