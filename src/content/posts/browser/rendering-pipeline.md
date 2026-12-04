---
title: 浏览器渲染流水线是怎样的？
published: 2026-12-04
description: 从 DOM/CSSOM 到 Render Tree、Layout、Paint、Composite：页面如何变成像素，以及更新时的失效范围。
tags: [浏览器, 前端, 面试, 性能]
category: 技术
series: 浏览器原理
seriesOrder: 3
draft: false
---

浏览器拿到 HTML/CSS/JS 后，并不是「一下子画出来」，而是一条可分段失效的流水线。

## 30 秒怎么答

经典路径：**DOM → CSSOM → Render Tree → Layout → Paint → Composite**。

JS 改 DOM/几何样式可能从中间某段重算；只改 `transform` / `opacity`（且已独立层）常可只走合成，更省。

## 阶段拆解

1. **Parse HTML → DOM**：字节 → Token → 节点；同步 script 会打断。
2. **Parse CSS → CSSOM**：层叠与计算；外链 CSS 阻塞首屏渲染。
3. **Style**：算出 Computed Style。
4. **Layout**：算几何。
5. **Layerize**：按条件提升合成层。
6. **Paint**：生成绘制指令（还不是最终像素）。
7. **Raster + Composite**：栅格化并合成上屏。

## 失效范围

| 改动 | 大致重走 |
|------|----------|
| DOM / 宽高 margin 等 | Style → Layout → Paint → Composite |
| 只改 color / background | Style → Paint → Composite |
| 只改 transform / opacity（独立层） | 常仅 Composite |

60fps 大约每帧 16.7ms。主线程 Style/Layout/Paint 超时就会掉帧。

## 工程里怎么用

动画优先合成属性；长列表虚拟化；避免滚动回调里读写交错触发强制布局。
Performance 面板里紫色 Layout、绿色 Paint，是定位问题的第一眼。

## 面试常追问

1. Render Tree 和 DOM 区别？`display:none` 与 `visibility:hidden`？
2. 什么是强制同步布局？怎么避免？
3. 为什么说选择器从右向左匹配影响 Style 成本？
4. `will-change` 滥用会怎样？
