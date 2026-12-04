---
title: HTTP/2 和 HTTP/3 解决了什么问题？
published: 2026-12-04
description: 多路复用、头部压缩、服务器推送，以及 HTTP/3 基于 QUIC 摆脱 TCP 队头阻塞。
tags: [计算机网络, HTTP/2, HTTP/3, QUIC, 面试]
category: 技术
series: 计算机网络
seriesOrder: 3
draft: false
---

## 30 秒怎么答

**HTTP/1.1** 一个 TCP 连接上请求常串行，多个连接并行又费资源；头部冗余、无前缀压缩。

**HTTP/2** 仍在 TCP/TLS 之上：二进制分帧、**单连接多路复用**（Stream）、HPACK 头部压缩、可选 Server Push。解决的是 **HTTP 层的队头阻塞**，但 **TCP 丢包仍会让整条连接上所有流等待重传**。

**HTTP/3** 把传输换成 **QUIC（UDP）**：连接级加密、0-RTT 恢复、**流级独立重传**，丢一个流不致堵住其它流；握手与迁移（换 IP）更友好。

## 原理

### HTTP/1.1 的痛点

- 浏览器对同源并发连接数有限（约 6），资源多时要开多 TCP。
- 队头阻塞：前一个响应没结束，后一个在同连接上排队（.pipeline 几乎不用）。
- 文本协议，Cookie 等头重复发送。

### HTTP/2 核心机制

```text
连接 Connection
  └─ Stream（请求/响应一一对应，带 ID）
        └─ Frame：HEADERS / DATA / SETTINGS / RST_STREAM …
```

- **多路复用**：交错发送帧，单连接并行多请求。
- **HPACK**：静态表 + 动态表压缩头；敏感头仍会传，但体积下降。
- **优先级与依赖**：hint 资源顺序（浏览器调度仍在演进）。
- **Server Push**：服务器主动推 CSS（实践中易被滥用，很多站点关闭）。

局限：**TCP 字节流上的丢包** → 内核重传 → 该连接上所有 H2 流都等，这叫 **TCP 层队头阻塞**。

### HTTP/3 与 QUIC

- QUIC 在 **UDP** 上实现连接、加密（默认 TLS 1.3 集成）、流控。
- 每个 **双向流** 独立序号与重传，互不影响。
- **连接迁移**：用 Connection ID，Wi-Fi 切 4G 可延续（视实现）。
- **0-RTT**：会话恢复时首包可带数据，需注意重放风险。

ALPN 协商：`h2` vs `h3`，CDN/浏览器自动择优。

### 与 TLS 的关系

HTTP/2 广泛要求 HTTPS；HTTP/3 加密是 QUIC 标配，无可选明文。

## 工程里怎么用

- 生产站点：CDN 开 HTTP/2 几乎零成本；HTTP/3 在 Cloudflare/Vercel 等一键开启，观察 Core Web Vitals 尤其是弱网。
- **不要**为了 H2 再把 JS 物理合并成大 bundle——HTTP/2 适合**小文件多路复用** + 缓存；仍要 code split。
- Server Push 谨慎：多数场景用 preload link 更可控。
- 排查：DevTools Protocol 列显示 `h3`，`chrome://net-export` 看 QUIC 版本。
- 防火墙需放行 **UDP 443**；只开 TCP 会失去 H3。

反向代理（Nginx/Caddy）要显式 `http3`/`quic` 监听；证书与 SNI 与 H2 相同。

## 面试常追问

1. HTTP/2 多路复用和浏览器 6 连接限制的关系？
2. 为什么说 H2 没完全解决队头阻塞？
3. HPACK 动态表是什么？有没有安全侧信道讨论？
4. HTTP/3 为什么不用 TCP + TLS？
5. 0-RTT 重放攻击是什么场景？
6. H2 Server Push 为什么用得少？