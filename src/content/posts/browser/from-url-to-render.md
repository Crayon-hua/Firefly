---
title: 从输入 URL 到页面展示发生了什么？
published: 2026-12-04
description: 浏览器地址栏回车之后：解析、缓存、建连、拉取资源，再到 DOM/CSSOM、布局绘制与合成上屏。
tags: [浏览器, 前端, 面试]
category: 技术
series: 浏览器原理
seriesOrder: 1
draft: false
---

面试里这题很常考。目标不是背名词，而是能按时间线把链路讲顺，并指出哪里会卡住首屏。

## 30 秒怎么答

大致五段：**解析 URL → 查缓存 / DNS → 建连拿资源 → 解析渲染 → 加载完成与后续交互**。

浏览器先拆协议、域名、路径；没有有效强缓存就做 DNS，再走 TCP（HTTPS 还有 TLS）发 HTTP 请求。
收到 HTML 后边下边解析：建 DOM，并行拉 CSS/JS/图片；CSS 建 CSSOM，和 DOM 合成渲染树，再 Layout → Paint → Composite 上屏。
脚本可能阻塞解析，CSS 会阻塞渲染；最后触发 `DOMContentLoaded` / `load`。

## 链路拆开

### 导航与网络

1. **URL 解析**：协议、主机、端口、路径、查询、hash（hash 一般不发给服务器）。
2. **缓存**：先强缓存（`Cache-Control` / `Expires`），再协商（`ETag` / `Last-Modified`）。
3. **DNS**：浏览器缓存 → 系统 → 路由器 → ISP → 权威；可用 `dns-prefetch`。
4. **连接**：TCP；HTTPS 再 TLS（可叠加 HTTP/2、HTTP/3）。
5. **HTTP**：状态码、头、体；可能 3xx 重定向。

### 进程怎么协作（Chromium）

- **Browser**：地址栏、导航、总控。
- **Network**：真正发请求、Cookie、缓存。
- **Renderer**：解析、JS、排版绘制。
- **GPU**：合成上屏。

### 渲染主路径

```text
字节流 → DOM
CSS → CSSOM
DOM + CSSOM → Render Tree
→ Layout → Paint → Composite → 屏幕
```

### 关键阻塞点

- **JS** 默认阻塞 HTML 解析 → `defer` / `async` / `type=module`。
- **CSS** 阻塞首次渲染；JS 读样式时也可能被 CSS 卡住。
- **图片** 不阻塞 HTML 解析，但影响布局和 LCP。

### 完成时机

- `DOMContentLoaded`：HTML 解析完，DOM 就绪（不等图片）。
- `load`：依赖资源基本加载完。
- SPA / Service Worker 还会有二次导航路径。

## 工程里怎么用

首屏优化就是拆这条链：少重定向、连接复用、关键 CSS 提前、JS `defer`、图片尺寸与优先级、缓存与 CDN。
用 Performance / Lighthouse 看 TTFB、FCP、LCP，判断卡在网络、解析还是渲染。

本地可用 DevTools Network 看瀑布流，对比同步 `<script>` 与 `defer` 的解析时机。

## 面试常追问

1. `DOMContentLoaded` 和 `load` 区别？SPA 里还准吗？
2. 为什么 CSS 阻塞渲染、JS 阻塞解析？
3. HTTP/2 多路复用后还要不要资源合并？
4. 强缓存命中时还会走 DNS 和 TCP 吗？
