---
title: 同源策略和 CORS 跨域
published: 2026-12-04
description: 同源判定、CORS 简单请求与预检、带 Cookie 的跨域注意点，以及和反向代理 / postMessage 的对比。
tags: [浏览器, 前端, 面试, 安全]
category: 技术
series: 浏览器原理
seriesOrder: 7
draft: false
---

「跨域了」常常被说成请求没发出去。更准确的说法是：很多请求到了服务器，但浏览器**不让前端读响应**。

## 30 秒怎么答

**同源** = 协议 + 域名 + 端口都相同。同源策略限制脚本随意读另一源的 DOM/响应。
解法：CORS、开发代理、反向代理同域、`postMessage`；JSONP 仅历史 GET。
简单请求直接带 `Origin`；非简单请求先 `OPTIONS` 预检。

## 同源判定

```text
https://a.example.com/page
≈ https://a.example.com/other     同源
≠ http://a.example.com            协议
≠ https://b.example.com           域名
≠ https://a.example.com:8443      端口
```

子域不同也不同源。

## CORS 关键头

- `Access-Control-Allow-Origin`：`*` 或具体源（带 cookie 不能 `*`）
- `Access-Control-Allow-Credentials`
- `Allow-Methods` / `Allow-Headers`（预检）
- `Expose-Headers`、`Max-Age`

`application/json` POST、自定义头通常会触发预检。

## 其它手段

| 手段 | 要点 |
|------|------|
| CORS | 标准方案 |
| 反向代理 | 浏览器视角同域 |
| `postMessage` | 窗口/iframe 显式通信 |
| JSONP | 仅 GET，有风险 |

## 工程里怎么用

本地 devServer proxy；生产网关同域或 API 配齐 CORS。
带 cookie：具体 Origin + Credentials，前端 `credentials: 'include'`。
「Network 200 但 JS Failed to fetch」优先查 CORS。

## 面试常追问

1. CORS 失败时服务器执行了吗？为何 Network 还能看到响应？
2. 为什么带 cookie 时 Allow-Origin 不能是 `*`？
3. 预检如何缓存、如何减少 OPTIONS？
4. CORS 和 CSRF 分别防什么？
