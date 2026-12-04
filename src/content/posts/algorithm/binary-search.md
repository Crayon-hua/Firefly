---
title: 二分查找有哪些变体？
published: 2026-12-04
description: 标准二分、左边界 lower bound、旋转数组与二分答案；循环不变量写法。
tags: [算法, 面试, 二分]
category: 技术
series: 算法
seriesOrder: 3
draft: false
---

二分不只是「找 target」，而是 **在单调性上缩小一半搜索空间**——数组有序、或答案空间单调。

## 30 秒怎么答

标准模板：`while (lo <= hi)`，中点比较后缩左或缩右，**O(log n)**。
变体：**左边界**（第一个 ≥ x）、**右边界**（最后一个 ≤ x），常用半开区间 `[lo, hi)` 防 off-by-one。
扩展：**旋转数组找最小值**、**在排序矩阵中查找**、**二分答案**（最大化最小值等）。
写之前先说清 **单调性** 和 **循环不变量**：`[lo, hi)` 里始终包含答案。

## 原理

### 标准查找

```text
lo, hi 夹逼；mid 比较；相等则返回
```

### lower / upper bound

`lowerBound`：第一个 `>= target` 的下标，半开区间写法：

```text
while (lo < hi) {
  mid = lo + (hi - lo) / 2
  if (nums[mid] < target) lo = mid + 1
  else hi = mid
}
```

返回 `lo`；若 `lo == n` 说明全部小于 target。

### 二分答案

当「是否可行」对参数 λ 单调时，在整数范围上二分 λ，检查 `feasible(λ)`，用于分配、产能、最小化最大值类题。

本地 labs：`08-algorithm/labs/03-binary-search/search.js`。

## 工程里怎么用

- **系统**：有序索引、版本号查找上线包、配额档位计算。
- **前端**：大列表虚拟滚动的偏移估算（结合前缀数组可 O(log n) 定位）。
- **调试**：用二分缩小复现参数（最小数据量触发 bug）。

## 面试常追问

1. `lo <= hi` 和 `lo < hi` 两种写法分别对应什么边界语义？
2. 旋转数组如何判断哪半边有序？
3. 浮点二分精度如何控制迭代次数？
4. 什么情况下不适合二分（没有单调性）？