---
title: 浏览器缓存机制是怎样的？
published: 2026-12-04
description: 强缓存与协商缓存、Cache-Control / ETag，以及「哈希长缓存 + HTML 短缓存」的工程策略。
tags: [浏览器, 前端, 面试, HTTP]
category: 技术
series: 浏览器原理
seriesOrder: 6
draft: false
---

发版后用户还在跑旧 JS，很多时候不是「前端没发上去」，而是缓存策略没配对。

## 30 秒怎么答

主要分 **强缓存** 和 **协商缓存**。

强缓存命中直接用本地，**不打到服务器**（常见 `from disk/memory cache`）。
失效后带 `If-None-Match` / `If-Modified-Since` 协商，未改回 `304`，改了回 `200`。
静态资源常用「内容哈希 + 长缓存」，HTML 短缓存或不缓存。

## 决策流程

```text
请求 → 强缓存有效？→ 是 → 本地
      → 否 → 协商
           → 304 用本地 body
           → 200 写新缓存
```

### 强缓存

| 头 | 含义 |
|----|------|
| `max-age=…` | 相对过期秒数 |
| `no-cache` | 可存，但每次先协商 |
| `no-store` | 不缓存 |
| `public/private` | 共享缓存（CDN）能否存 |
| `Expires` | 绝对时间；现代优先 Cache-Control |

### 协商

| 响应 | 请求 | 说明 |
|------|------|------|
| `ETag` | `If-None-Match` | 更精确 |
| `Last-Modified` | `If-Modified-Since` | 秒级，可能漏判 |

另有 memory/disk 缓存、Service Worker Cache API、bfcache（整页快照），别和 HTTP 缓存混为一谈。

## 工程策略

1. `app.[hash].js` → `max-age=31536000, immutable`
2. `index.html` → `no-cache` 或很短 max-age
3. API → 通常 `no-store` / 私有短缓存

## 面试常追问

1. `no-cache` vs `no-store` vs `max-age=0`？
2. 为什么静态资源要内容哈希，而不是只靠协商？
3. ETag 和 Last-Modified 同时存在怎么选？
4. 普通刷新和强制刷新对缓存有何不同？
