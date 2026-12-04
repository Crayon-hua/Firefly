---
title: TCP 和 UDP 的区别？为什么 TCP 可靠？
published: 2026-12-04
description: 传输层 TCP 与 UDP 的语义对比、三次握手四次挥手、拥塞控制，以及工程选型。
tags: [计算机网络, TCP, UDP, 面试]
category: 技术
series: 计算机网络
seriesOrder: 2
draft: false
---

## 30 秒怎么答

**TCP** 面向连接、可靠、字节流：有三次握手建连、序号/ACK 重传、滑动窗口流控、拥塞控制，保证有序且不丢（对应用透明）。开销大、延迟相对较高。用于 HTTP、MySQL、RPC 等。

**UDP** 无连接、尽力交付、报文边界：不保证顺序与到达，无拥塞控制。开销小、可广播/组播。用于 DNS 查询、实时音视频、QUIC 底层、游戏状态同步等。可靠性与顺序由应用在 UDP 之上自己实现（如 QUIC、KCP）。

## 原理

### 对比表

| 维度 | TCP | UDP |
|------|-----|-----|
| 连接 | 需要握手 | 无 |
| 可靠性 | 确认重传 | 不保证 |
| 顺序 | 按序递交 | 不保证 |
| 传输单位 | 字节流 | 数据报 |
| 头部 | 较大（选项多） | 8 字节固定 |
| 拥塞控制 | 有 | 无 |

### 三次握手（建连）

1. Client → SYN, seq=x
2. Server → SYN+ACK, seq=y, ack=x+1
3. Client → ACK, ack=y+1

目的：双方确认收发能力、协商初始序号，**防止历史重复 SYN 导致错误连接**（半连接队列、SYN flood 是运维话题）。

### 四次挥手（断连）

主动关闭方 FIN → 对方 ACK → 对方 FIN → 本方 ACK。常见 **TIME_WAIT**（2MSL）：保证迟到的报文不会影响新连接，并让中国式「端口耗尽」在高并发短连接场景被讨论——解决靠 `SO_REUSEADDR`、连接池、长连接。

### TCP 如何实现可靠

- **序号与确认**：每字节有编号，累积 ACK。
- **超时重传 / 快速重传**：丢包时重传；收到重复 ACK 触发快速重传。
- **滑动窗口**：接收方通告窗口，流量控制。
- **拥塞控制**：慢启动、拥塞避免、快恢复；AIMD 思想，避免把网络打满。

### UDP 适用场景

- 丢一两个包可接受（直播容忍插帧）。
- 低延迟优于绝对可靠（语音）。
- 应用层自定义协议（HTTP/3 的 QUIC 在 UDP 上实现可靠流）。

## 工程里怎么用

- **Web/API**：TCP + TLS（HTTPS）；Keep-Alive 与连接池减少握手成本。
- **DNS**：多数查询 UDP 53，大包或截断时回退 TCP。
- **微服务**：内网 gRPC 默认 HTTP/2 over TCP；极低延迟场景可评估 QUIC。
- **排查**：`ss -tn` / Wireshark 看重传、RTT、窗口为零（接收慢）。
- 调参：高带宽长肥管道关注 BDP，`sysctl` 的 `tcp_window_scaling`、`netdev_max_backlog` 等（视 OS）。

容器环境里 NAT 超时导致「空闲 TCP 被踢」时，应用层心跳或 TCP keepalive 要配合。

## 面试常追问

1. 为什么是三次握手，两次不够吗？
2. TIME_WAIT 过多有什么问题？怎么缓解？
3. TCP 粘包是怎么回事？应用怎么拆包？
4. UDP 上如何做可靠传输？和 TCP 比 trade-off？
5. SYN flood 攻击原理与 SYN Cookie 大致思路？
6. 延迟高、丢包多的移动网络，为什么 HTTP/3 选 QUIC（UDP）？