---
title: 虚拟内存是怎么工作的？
published: 2026-12-04
description: 分页、页表、TLB、缺页异常，以及 mmap、换页与 OOM 的工程含义。
tags: [操作系统, 内存, 虚拟内存, 面试]
category: 技术
series: 操作系统
seriesOrder: 2
draft: false
---

## 30 秒怎么答

**虚拟内存**让每个进程看到连续、私有的地址空间，物理内存不够时把冷页换到磁盘（swap）。CPU 通过 **页表** 把虚拟页映射到物理页框；**MMU + TLB** 加速翻译。访问不存在或未映射的页触发 **缺页异常**，内核分配物理页、加载磁盘内容或终止进程（段错误）。

好处：**隔离**、**超过物理内存的使用**、**按页共享**（代码段、共享库）、**写时复制**（fork）。

## 原理

### 分页

固定大小页（常见 4KB；大页 2MB/1GB 降 TLB 压力）。虚拟地址拆成 **VPN + 页内偏移**；页表项存物理页号 + 权限位（R/W/X、User/Supervisor）。

多级页表（x86-64 四级）节省稀疏地址空间表项空间。

### TLB

Translation Lookaside Buffer 缓存最近翻译；切换进程可能 **刷新 TLB**（ASID/PCID 可减轻）。

### 缺页异常类型

- **Major**：要从磁盘读入（swap/file-backed）。
- **Minor**：页已在内存，只需建表项（如 COW 后首次写）。
- **非法访问**：SIGSEGV。

### 置换算法

LRU 近似（时钟、工作集）；内核 `kswapd` 在压力升高时回收页；**抖动（thrashing）** 是频繁换入换出导致 CPU 空转。

### 相关机制

- **mmap**：把文件映射进地址空间，按需缺页加载。
- **堆增长**：`brk`/`mmap`；分配器（ptmalloc、tcmalloc）减少系统调用。
- **Buffer / Page Cache**：文件读写在页缓存，与进程内存统一回收框架。

### 与 CPU 缓存

进程隔离不阻止 **CPU cache line** 上的伪共享（false sharing）：多线程改同一 cache line 不同字会互相失效。高性能代码用 padding 或按线程分片数组缓解，这和虚拟内存是另一条线。

### 安全：ASLR 与 NX

加载器把栈、堆、映射 **随机化**（ASLR），配合 **NX bit**（栈不可执行）抬高溢出利用成本。`mmap` 的 `PROT_EXEC` 要谨慎。

## 工程里怎么用

- 容器 **memory limit** 触发 cgroup OOM killer，Java/Node 堆要小于 limit 留出 native 开销。
- 观察 **RSS vs VSZ**：VSZ 大不一定占物理内存；mmap 大文件映射 RSS 渐进上涨。
- **透明大页（THP）** 对延迟敏感负载有时反而抖动，数据库场景常建议调优。
- Go：`GOGC`、ballast；JVM：堆上限、直接内存、Metaspace。
- 排查：`top`/`smem`、`/proc/pid/smaps`、valgrind（开发期泄漏）。

`interview-roadmap` 里 `02-async-io` 演示的是 I/O 等待不占满 CPU，和「等缺页」同属阻塞路径，但调度点不同。

## 面试常追问

1. 虚拟地址到物理地址每一步谁参与？
2. 什么是写时复制？fork 后父子何时真正复制页？
3. 用户 malloc 1GB 会立刻占 1GB 物理内存吗？
4. 大页有什么好处和坏处？
5. OOM killer 按什么挑进程杀？
6. 堆和 mmap 分配各适合什么场景？
7. 64 位进程的虚拟空间有多大？为什么还说不够（mmap、ASLR）？