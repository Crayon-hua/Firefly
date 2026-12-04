---
title: Vue 3 生命周期与 Composition API 如何对应？
published: 2026-12-04
description: Options API 钩子映射、setup 执行时机，以及 onMounted 里该做什么。
tags: [Vue, 前端, 面试, 生命周期]
category: 技术
series: Vue
seriesOrder: 3
draft: false
---

生命周期题在 Vue 3 里常和 **setup 时机、副作用清理、keep-alive** 一起考。

## 30 秒怎么答

`setup` 在 `beforeCreate` 之前执行，此时还没有 `this`，靠 `ref`/`inject` 等组合式 API。

Options 与 Composition 对应关系：`beforeMount` → `onBeforeMount`，`mounted` → `onMounted`，`beforeUnmount` → `onBeforeUnmount`，`unmounted` → `onUnmounted`。

`onUpdated` 在子树 patch 后触发，慎用来改响应式状态，易循环更新。

`onActivated` / `onDeactivated` 用于 `keep-alive` 缓存组件的「假卸载」。

## 原理

### 执行顺序（挂载）

```text
setup
→ onBeforeMount
→ render + patch
→ onMounted（DOM 已插入，可测尺寸、绑第三方库）
```

更新时：`onBeforeUpdate` → render → `onUpdated`。

卸载：`onBeforeUnmount`（仍可访问实例）→ 卸载子树 → `onUnmounted`（清定时器、解绑事件）。

### setup 与 getCurrentInstance

`setup` 同步执行一次；异步回调里若要访问实例，应在同步阶段保存 `getCurrentInstance()`（或避免依赖实例，优先 composable）。

服务端：`onServerPrefetch` 在 SSR 拉数据；与 `async setup` / Suspense 配合。

### 与 watch / watchEffect 的关系

生命周期钩子管 **阶段**；`watch` 管 **数据变化**。在 `onMounted` 里注册 `watch` 很常见，销毁时 Vue 会自动停止作用于该组件的 watcher（`watch` 返回的 `stop` 可手动调用）。

## 工程里怎么用

1. **DOM 依赖**：图表、地图、测量高度 → `onMounted` + `nextTick`；resize 监听在 mount 注册，`onUnmounted` 移除。
2. **数据请求**：优先在 `setup` 里发请求（或 `onServerPrefetch`）；避免在 `onUpdated` 里反复拉数。
3. **keep-alive 列表详情**：列表页 `onActivated` 刷新滚动位置或轻量轮询；`onDeactivated` 暂停计时器。
4. **清理**：`watchEffect` 返回的 onCleanup、`onUnmounted` 里 abort controller，防止路由切换后 setState。
5. **Pinia**：store 与组件生命周期解耦；组件卸载不销毁全局 store，注意取消订阅。

## 面试常追问

1. `created` 和 `setup` 谁先？为什么 Vue 3 推荐少用 `beforeCreate/created`？
2. `onUpdated` 和 `nextTick` 区别？
3. 父先子还是先子后父？挂载与卸载顺序各怎样？
4. `keep-alive` 触哪些钩子？缓存的是 DOM 还是 VNode？
5. Composition API 如何在多个组件间复用生命周期逻辑？