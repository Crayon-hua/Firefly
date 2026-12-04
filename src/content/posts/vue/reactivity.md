---
title: Vue 3 响应式原理是什么？
published: 2026-12-04
description: ref / reactive、依赖收集与触发更新，以及 Composition API 里怎么选对工具。
tags: [Vue, 前端, 面试, 响应式]
category: 技术
series: Vue
seriesOrder: 1
draft: false
---

Vue 3 用 **Proxy + effect 依赖收集** 驱动视图更新；面试既要讲清 ref 和 reactive 的差异，也要能落到工程选型。

## 30 秒怎么答

响应式靠 **Proxy 拦截 get/set**：读属性时收集当前正在执行的副作用（render、computed、watch），写属性时 **trigger** 通知依赖重跑。

`ref` 包一层对象 `.value`，适合原始值和需要整体替换的引用；`reactive` 深度代理纯对象。

`computed` 有缓存，依赖不变不重算；`watch` / `watchEffect` 负责异步副作用。

## 原理

### 依赖收集链路

```text
effect 执行 → 访问响应式字段 → track(target, key)
字段变更 → set → trigger → 重新执行相关 effect
```

组件 render 本质也是一个 effect：模板里用到的响应式数据会被自动收集。

### ref vs reactive

| 点 | ref | reactive |
|----|-----|----------|
| 适用 | 任意类型，尤其原始值 | 对象 / 数组 |
| 模板 | 自动解包 `.value` | 直接点属性 |
| 解构 | 保持响应式（ref 本身） | 裸解构会丢响应式，用 `toRefs` |
| 整体替换 | `ref.value = newObj` | 不能整体替换绑定，宜 `Object.assign` 或换 ref |

### computed / watch

- **computed**：惰性求值 + 脏检查；适合派生状态（过滤列表、总价）。
- **watch**：显式源 + 可选 `deep` / `flush`；适合请求、写 localStorage、对接非 Vue API。
- **watchEffect**：自动收集依赖，立即跑一次；注意清理函数避免泄漏。

### 与 Vue 2 对比

Vue 2 `Object.defineProperty` 无法监听新增属性、数组下标替换等，需要 `$set`；Proxy 可监听增删改，配合 `Reflect` 保持正确的 `this` 与原型行为。

## 工程里怎么用

1. **组件状态**：标量、开关、ID 用 `ref`；表单对象、列表项用 `reactive` + `toRefs` 解构给子组件。
2. **派生数据**：能写进 `computed` 就别在模板里堆复杂表达式，也方便单测。
3. **副作用**：请求用 `watch` + `flush: 'post'` 或封装 composable；在 `onScopeDispose` 里 abort fetch。
4. **性能**：大列表只让行组件订阅必要字段；避免在 effect 里无意义地读大对象触发全量更新。
5. **练习**：`interview-roadmap/03-vue/reactivity/labs`（`npm start` → 4190）与 `source-code/labs/01-mini-reactive` 迷你实现。

## 面试常追问

1. `reactive` 解构为什么会丢响应式？`toRefs` 做了什么？
2. `ref` 在模板里为什么有时不用 `.value`？
3. `computed` 和 `watch` 底层是不是都走 effect？缓存如何实现？
4. Vue 3 为何用 Proxy，对 Map/Set 怎么处理？
5. `shallowRef` / `markRaw` 在什么场景用？