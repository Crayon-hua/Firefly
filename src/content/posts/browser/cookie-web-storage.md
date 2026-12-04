---
title: Cookie、localStorage、sessionStorage 怎么选？
published: 2026-12-04
description: 三者容量、过期、是否随请求发送的对比，以及 Cookie 安全属性与登录态存放建议。
tags: [浏览器, 前端, 面试, 安全]
category: 技术
series: 浏览器原理
seriesOrder: 8
draft: false
---

都是「浏览器里存点东西」，但服务对象完全不同。

## 30 秒怎么答

**Cookie**：可自动随请求带走，适合会话标识；约 4KB，要配过期和安全属性。  
**localStorage**：同源持久，不自动上传，约 5MB+。  
**sessionStorage**：标签页会话级，关页即清，新标签不共享。

要给服务器凭证 → Cookie；纯前端偏好/草稿 → Web Storage 或 IndexedDB。

## 对比

| | Cookie | localStorage | sessionStorage |
|--|--------|--------------|----------------|
| 容量 | ~4KB | ~5MB+ | ~5MB+ |
| 过期 | Max-Age / Expires | 直到删除 | 会话结束 |
| 随请求 | 可自动带 | 否 | 否 |
| 作用域 | Domain + Path | 同源 | 同源 + 同标签 |

## Cookie 安全属性

- `Secure`、`HttpOnly`、`SameSite=Strict|Lax|None`
- `None` 必须配 `Secure`
- 第三方 Cookie / CHIPS 分区是隐私演进方向

Web Storage 是同步 API；XSS 能直接读，别把敏感 token 裸放 localStorage。
其它标签改 localStorage 会触发 `storage` 事件（本页自己改不触发）。

## 工程里怎么用

登录态优先 HttpOnly + Secure + SameSite Cookie。  
主题语言放 localStorage；向导步骤可用 sessionStorage。  
大数据与离线场景看 IndexedDB / Cache API。

## 面试常追问

1. 为什么不建议 Token 放 localStorage？
2. SameSite Lax 与 Strict 差别？
3. 两标签下 localStorage / sessionStorage 可见性？
4. Cookie 过多有什么性能问题？
