---
title: 合成层和 GPU 加速是什么？
published: 2026-12-04
description: 为什么 transform/opacity 动画更顺，合成层怎么提升，以及层爆炸带来的内存与合成成本。
tags: [浏览器, 前端, 面试, 性能]
category: 技术
series: 浏览器原理
seriesOrder: 5
draft: false
---

「加个 `translateZ(0)` 就硬件加速」是半对半错的口头禅。关键是：**有没有独立合成层，以及这次更新能不能只走 Composite**。

## 30 秒怎么答

页面拆成多层分别绘制再合成；部分层可由 GPU 参与变换混合。
提升为合成层后，改 `transform`/`opacity` 常常跳过 Layout/Paint，只更新合成。
层太多吃内存、合成更贵，甚至更卡——按需提升，动画结束要收敛。

## 为什么分层

主线程 Layout/Paint 贵；合成线程可独立处理部分滚动与合成动画。
脏区域可按层失效，避免整页重画。

## 常见提升因素（概念级）

- `transform` / `opacity` 动画、`will-change`
- 3D / `translateZ`
- `video` / `canvas`
- 部分 `fixed`、mask、filter 等

具体条件随 Chromium 版本变，面试抓住「独立绘制 + 合成线程可单独更新」即可。

```text
改 width：Style → Layout → Paint → Composite
合成动画：                 → Composite
```

## 代价

内存上涨、层爆炸、父层变化仍可能牵连、偶发文字模糊。  
大列表别给每个 item 强行 `translateZ(0)`，优先虚拟化。

## 工程里怎么用

弹层、轮播、拖拽预览优先合成属性。
DevTools：Rendering → Paint flashing，再开 Layers 看层数与原因。
对比 `left` 动画和 `transform` 动画，现象通常很直观。

## 面试常追问

1. 合成层、层叠上下文、BFC 分别解决什么？
2. 为什么有时 `translateZ(0)` 更卡？
3. 主线程忙时滚动仍可能卡的原因？
4. `filter` / `sticky` 对分层有什么影响？
