---
title: 事件捕获、冒泡和事件委托
published: 2026-12-04
description: DOM 事件三阶段、target 与 currentTarget、事件委托写法，以及 stopPropagation 与 preventDefault 的区别。
tags: [浏览器, 前端, 面试, DOM]
category: 技术
series: 浏览器原理
seriesOrder: 10
draft: false
---

动态列表里给每个按钮绑监听，很快就会又慢又难维护。事件委托是面试高频，也是日常基本功。

## 30 秒怎么答

传播三阶段：**捕获（外→内）→ 目标 → 冒泡（内→外）**。  
默认 `addEventListener` 在冒泡；`capture: true` 走捕获。  
**委托**：监听挂祖先，用 `target`/`closest` 识别子节点，动态插入也生效。  
`stopPropagation` 停传播；`preventDefault` 挡默认行为——不是一回事。

## 传播路径

```text
window → … → parent → target → parent → … → window
   \_____ 捕获 _____/        \_____ 冒泡 _____/
```

- `event.target`：真正触发的节点  
- `event.currentTarget`：当前监听所在节点  

## 委托注意点

1. 挂在稳定祖先上。
2. 用 `closest` 匹配选择器。
3. `focus`/`blur` 经典不冒泡 → 常用 `focusin`/`focusout`。
4. `mouseenter`/`mouseleave` 不冒泡。
5. 滚动监听可考虑 `{ passive: true }`。

React 等框架也有根上委托；跨根 / Portal 时 `stopPropagation`「拦不住」要想到这层。

## 工程里怎么用

表格行操作、无限滚动点击、动态菜单几乎都该委托。  
本地可嵌套三层 div，分别绑捕获/冒泡，点最内层看日志顺序；再动态加 `li` 验证无需重绑。

## 面试常追问

1. `stopPropagation` / `stopImmediatePropagation` / `preventDefault`？
2. 为什么 focus 委托常用 focusin？
3. Shadow DOM 里委托要注意什么？
4. `{ once: true }`、`AbortSignal` 有什么用？
