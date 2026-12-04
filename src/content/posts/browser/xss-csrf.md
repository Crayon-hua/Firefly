---
title: XSS 和 CSRF 是什么？怎么防？
published: 2026-12-04
description: 跨站脚本与跨站请求伪造的威胁模型差异，以及转义、CSP、HttpOnly、SameSite、CSRF Token 等防御。
tags: [浏览器, 前端, 面试, 安全]
category: 技术
series: 浏览器原理
seriesOrder: 9
draft: false
---

两者都常被塞进「前端安全」一问，但攻击面不一样：XSS 是**脚本进了你的页**；CSRF 是**借你的登录态发请求**。

## 30 秒怎么答

**XSS**：注入恶意脚本，在用户浏览器执行，可偷 Cookie、改页面。  
**CSRF**：诱导已登录浏览器向目标站发带凭证请求；攻击站不一定能读响应。

防 XSS：转义/消毒、CSP、`HttpOnly`、少用 `innerHTML`/`eval`。  
防 CSRF：`SameSite`、CSRF Token、关键写操作不要只靠简单带 Cookie 请求。

## XSS 类型

1. 存储型：进库，别人打开中招。
2. 反射型：参数被服务端反射进 HTML。
3. DOM 型：前端把不可信数据写进危险汇点。

危险汇点：`innerHTML`、`document.write`、`eval`、`javascript:` URL、未消毒富文本。

## CSRF 要点

浏览器会自动带符合条件的 Cookie；跨站表单 POST 等即可触发。  
CORS 挡的是读响应，**不能单独当作 CSRF 方案**。

## 防御清单

**XSS**：上下文转义、DOMPurify、CSP nonce/hash、框架默认转义、Cookie HttpOnly。  
**CSRF**：SameSite、自定义头 / Token、校验 Origin、支付再加二次验证。

## 工程里怎么用

评论、昵称、运营 HTML 是高发区。  
管理后台若用 Cookie 会话，仍要 CSRF 方案或改走 Authorization Header。  
CSP 可先 Report-Only 收报告再收紧。

对比实验：同一段 payload 用 `innerHTML` 与 `textContent` 写入。

## 面试常追问

1. 只有 HttpOnly 能否挡住 XSS 全部危害？
2. SameSite=Lax 能否替代 CSRF Token？
3. CSP `script-src 'nonce-…'` 怎么落地？
4. 点击劫持和 XSS/CSRF 有什么关系？
