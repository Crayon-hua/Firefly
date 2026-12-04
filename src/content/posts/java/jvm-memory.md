---
title: JVM 内存结构是怎样的？
published: 2026-12-04
description: 堆、栈、元空间与运行时内存指标，面试口述与线上排查入门。
tags: [Java, JVM, 面试]
category: 技术
series: Java
seriesOrder: 1
draft: false
---

线上 OOM 或 GC 抖动时，先分清「对象在堆上」「帧在栈上」「类在元空间」，排查才不会盲改 `-Xmx`。

## 30 秒怎么答

JVM 把内存分成**线程私有**和**线程共享**。

线程私有主要是**虚拟机栈**（方法栈帧、局部变量表）和 **PC 寄存器**；**本地方法栈**给 JNI 用。
线程共享主要是**堆**（对象与数组）和**方法区**（JDK8 起 HotSpot 用**元空间**存类元数据，在本地内存）。
**直接内存**（NIO DirectBuffer）不一定在堆里，但仍受进程内存限制。
常用 `Runtime` / `jcmd VM.native_memory` / 堆 Dump 看对象与区域占用。

## 原理

### 运行时数据区（HotSpot 口述版）

| 区域 | 线程 | 存放什么 | 异常 / 注意 |
|------|------|----------|-------------|
| 堆 | 共享 | 对象实例、数组 | `OutOfMemoryError: Java heap space` |
| 虚拟机栈 | 私有 | 栈帧、局部变量、部分引用 | `StackOverflowError` / 栈深度 OOM |
| 元空间 | 共享（类元数据） | 类结构、运行时常量等 | `Metaspace` OOM，可调 `-XX:MaxMetaspaceSize` |
| 程序计数器 | 私有 | 当前字节码行号 | 唯一不会 OOM 的区域（约定） |

引用变量在栈帧里存的是**引用值**（类似地址），`new` 出来的对象主体在堆上。基本类型局部变量若未逃逸，可能仍在栈上分配（JIT 逃逸分析，不能当规范背）。

### 与 GC 的关系

GC 主要回收**堆**上的不可达对象。栈上的帧随方法返回自动弹出；元空间里的类元数据在类卸载时回收（条件苛刻，类加载器可回收时才行）。

### 常用参数（心里有数即可）

- `-Xms` / `-Xmx`：堆初始 / 最大
- `-Xss`：单线程栈大小
- `-XX:MaxMetaspaceSize`：元空间上限

## 工程里怎么用

1. **堆 OOM**：拉 Heap Dump（`-XX:+HeapDumpOnOutOfMemoryError`），用 MAT / JProfiler 看 dominator tree，区分泄漏 vs 业务峰值真的需要更大堆。
2. **元空间暴涨**：怀疑动态代理 / Groovy / 大量 ClassLoader（如热部署、OSGi 式加载），查 `ClassLoader` 泄漏。
3. **栈溢出**：递归过深或单次局部变量过大；调 `-Xss` 是缓解，根本上要改算法或拆调用。
4. **直接内存 OOM**：Netty / NIO 未释放 DirectBuffer，结合 `-XX:MaxDirectMemorySize` 与泄漏检测。

本地可用 interview-roadmap 中 `05-java/jvm/labs/01-memory-demo`：`javac MemoryDemo.java && java MemoryDemo` 对照 `maxMemory` / `totalMemory`。

## 面试常追问

1. 堆和栈分别存什么？`int a` 和 `String s = new String()` 各在哪？
2. 元空间与永久代（PermGen）区别？为什么 JDK8 去掉 PermGen？
3. 对象一定在堆上吗？逃逸分析与栈上分配怎么说？
4. 强软弱虚引用和 GC、内存泄漏排查有什么关系？
5. 如何定位一次 `Java heap space` 的真实原因（工具链怎么说）？