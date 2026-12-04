---
title: HTTP 和 HTTPS 有什么区别？
published: 2026-12-04
description: 应用层 HTTP 的报文结构、方法语义、状态码，以及 HTTPS 如何通过 TLS 保证机密性与完整性。
tags: [计算机网络, HTTP, HTTPS, TLS, 面试]
category: 技术
series: 计算机网络
seriesOrder: 1
draft: false
---

## 30 秒怎么答

**HTTP** 是面向资源的应用层协议，基于「请求-响应」：方法表达语义（GET 读、POST 写等），状态码表达结果，头里带缓存、鉴权、内容协商等信息。默认明文，端口 80。

**HTTPS** 不是新协议，而是 **HTTP over TLS**：在 TCP 之上先完成 TLS 握手，协商密钥，再传加密的 HTTP。端口 443，提供**机密性**（别人看不懂）、**完整性**（防篡改）、**身份**（证书链验证服务器是谁，防中间人）。

一句话：**HTTPS = HTTP + TLS + 证书**。

## 原理

### HTTP 报文

```text
请求行：GET /path HTTP/1.1
请求头：Host / User-Agent / Cookie / Authorization …
空行
可选 body（POST/PUT 等）

响应行：HTTP/1.1 200 OK
响应头：Content-Type / Cache-Control / Set-Cookie …
body
```

方法语义（REST 常见约定）：

| 方法 | 幂等 | 典型语义 |
|------|------|----------|
| GET | 是 | 安全读取，不应改资源 |
| POST | 否 | 创建或提交，body 常带表单/JSON |
| PUT/PATCH | PUT 幂等 | 全量/部分更新 |
| DELETE | 是 | 删除 |

幂等指多次相同请求副作用一致；安全指不应修改服务器状态（GET/HEAD）。

### 状态码分层

- **2xx** 成功（200 OK，201 Created，204 No Content）
- **3xx** 重定向（301 永久，302/307/308 临时；注意是否允许改方法）
- **4xx** 客户端（400 参数，401 未认证，403 无权限，404 不存在）
- **5xx** 服务端（500 内部错误，502 网关坏，503 过载）

### TLS 在 HTTPS 里做什么

1. **握手**：客户端发 ClientHello（支持的套件、SNI 域名）→ 服务器证书 + ServerHello → 密钥交换（ECDHE 等）→ 双方用对称密钥加密后续流量。
2. **证书**：服务器证书由 CA 签发，客户端用内置信任根校验链；域名在 SAN/CN 里必须匹配访问的 host。
3. **记录层**：对称加密（如 AES-GCM）+ MAC/AEAD，防窃听与篡改。

HTTP/1.1 常见性能点：**Keep-Alive** 复用 TCP；**管道化**用得少；大文件靠分块传输 `Transfer-Encoding: chunked`。

### GET 和 POST 常被问的差异

- 语义：GET 应用来取资源，参数常在查询串；POST 提交实体，常在 body。
- 缓存：GET 默认可被缓存（配合 Cache-Control）；POST 一般不当静态缓存。
- 长度：URL 有实践长度上限；大 payload 用 POST。
- **注意**：「POST 比 GET 安全」是误解；真正机密靠 HTTPS，且 CSRF 与 body 可见性要单独设计。

## 工程里怎么用

- 全站 HTTPS，HTTP 301 跳到 HTTPS；HSTS 减少 sslstrip 风险。
- Cookie 设 `Secure`、`HttpOnly`、`SameSite`；敏感 API 用 Bearer / 会话 + CSRF 防护。
- 静态资源长缓存 + 内容哈希；HTML/API 按业务设 `Cache-Control`。
- 本地实验可在 `interview-roadmap/01-computer-basics/network/labs` 跑 `npm start`，用 `/api/echo` 观察方法与响应头。

排查：Chrome DevTools → Network 看协议（h2/h3）、TLS 版本、重定向链、TTFB。

## 面试常追问

1. HTTPS 握手大概几步？对称密钥和非对称各用在哪？
2. 301 和 302 对 SEO、缓存有什么差别？307/308 呢？
3. 为什么说 GET 幂等？重复 POST 付款接口会怎样？
4. 中间人攻击在 HTTPS 下如何被证书链拦住？
5. HTTP/1.1 队头阻塞和 TLS、TCP 的关系？（可引到 HTTP/2）