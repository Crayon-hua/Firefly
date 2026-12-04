---
title: 浏览器多进程架构是怎样的？
published: 2026-12-04
description: Chromium 多进程模型：Browser、Renderer、GPU、Network，以及站点隔离与 Renderer 内部线程。
tags: [浏览器, 前端, 面试]
category: 技术
series: 浏览器原理
seriesOrder: 2
draft: false
---

早期单进程浏览器「一个页面挂掉整浏览器一起挂」。现代 Chromium 用多进程换稳定性和安全边界。

## 30 秒怎么答

**Browser** 管 UI 与总控，**Renderer** 跑页面（Blink + V8），**GPU** 负责合成上屏，**Network Service** 处理网络。
不同站点尽量进不同 Renderer（站点隔离）；进程间 IPC；Renderer 默认有沙箱，敏感能力经 Browser 代理。

## 主要进程

| 进程 | 职责 |
|------|------|
| Browser | 窗口、导航调度、协调其它进程 |
| Renderer | 解析、JS、布局绘制；默认沙箱 |
| GPU | 合成层、图形 API 上屏 |
| Network | DNS、TCP/TLS、HTTP、缓存协作 |
| Utility / Extension | 解码等辅助任务；扩展常独立进程 |

## 站点隔离

不同站点（大致 scheme + eTLD+1）尽量不同 Renderer，降低跨站读内存风险。
同源 iframe 可同进程；跨站 iframe 常 OOPIF 分进程。

## Renderer 里的线程

- **主线程**：JS、DOM、Style、Layout、多数 Paint 准备。
- **合成线程**：滚动、合成动画，不完全堵在主线程。
- **光栅线程池**：绘制指令变成位图。
- **Worker**：Web Worker / Worklet，不直接碰 DOM。

多进程换来稳定性、沙箱安全、多核并行，代价是内存更高，所以会回收空闲进程。

## 工程里怎么用

「整页白屏 / 一个 Tab 卡死」要区分：主线程长任务 vs 进程被杀。
Chrome 任务管理器看各进程 CPU/内存；线上可用 PerformanceObserver 抓 Long Task。
重计算可丢 Worker，避免堵死主线程。

## 面试常追问

1. 浏览器进程和 OS 线程什么关系？Renderer 至少有哪些线程？
2. 站点隔离和同源策略分别防什么？
3. 为什么滚动有时比 JS 动画更顺？
4. 标签开太多内存暴涨，浏览器怎么优化进程？
