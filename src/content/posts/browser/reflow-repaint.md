---
title: 回流和重绘是什么？怎么少踩坑？
published: 2026-12-04
description: Reflow 与 Repaint 的区别、常见触发点、强制同步布局，以及批量更新与 transform 动画等优化手段。
tags: [浏览器, 前端, 面试, 性能]
category: 技术
series: 浏览器原理
seriesOrder: 4
draft: false
---

性能面试几乎必问回流 / 重绘。先把两个概念分清，再说读写交错为什么会「布局抖动」。

## 30 秒怎么答

**回流（Layout）**：几何变了，要重算位置尺寸。  
**重绘（Paint）**：外观变了但几何不变，重新画即可。

回流几乎总会连带重绘，通常更贵。读 `offsetWidth`、`getBoundingClientRect` 等可能强制立刻回流。
优化：少改几何、批量 DOM 更新、动画用 `transform`/`opacity`、避免强制同步布局。

## 常见触发

**容易回流**：增删 DOM、改宽高 margin padding、字体、`display`、窗口尺寸变化，以及在有脏布局时读几何属性。

**主要重绘**：`color`、`background`、`visibility`、`outline` 等。

**更偏合成**：独立层上的 `transform` / `opacity`。

## 强制同步布局

```text
写样式 → 读几何 → 写样式 → 读几何 …
```

每次读都可能把本可合并的 Layout 拆碎。Performance 里会看到密集 Layout。

## 怎么减

1. 用 class 批量改样式。
2. `DocumentFragment` 一次挂载。
3. 先批量读，再批量写；或对齐 `requestAnimationFrame`。
4. 动画走合成属性；`will-change` 短用。
5. 虚拟列表 / `contain` 缩小影响范围。

## 工程里怎么用

表格改列宽、无限滚动、拖拽排序最容易踩。移动端低端机上，少回流往往比抠 JS 算法更明显。

本地对比：循环里 `appendChild` 后读 `offsetHeight`，再对比 `DocumentFragment` 一次插入。

## 面试常追问

1. `visibility:hidden` 和 `display:none` 对流回/重绘差别？
2. 为什么回流常伴随重绘，重绘却不一定回流？
3. 读 `offsetHeight` 一定会回流吗？
4. Performance 上如何确认强制同步布局？
