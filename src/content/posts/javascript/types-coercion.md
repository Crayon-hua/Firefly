---
title: 类型判断与隐式转换：==、=== 与 ToPrimitive
published: 2026-12-04
description: typeof 局限、抽象相等算法、对象转原始值顺序，以及工程中的类型安全习惯。
tags: [JavaScript, 前端, 面试]
category: 技术
series: JavaScript 基础
seriesOrder: 4
draft: false
---

JS 是弱类型语言，**隐式转换**无处不在。面试既要会背几道题，也要能说清「什么时候该用 `===`」。

## 30 秒怎么答

- `typeof null === 'object'` 是历史 bug；精确类型用 `Object.prototype.toString.call(x)` 或 `Array.isArray`。
- **`===`**：类型不同直接 `false`；推荐默认使用。
- **`==`**：类型不同时走抽象相等比较（转数字、转字符串等），规则多且反直觉。
- 对象参与运算时先 **ToPrimitive**（`valueOf` / `toString`，或 `Symbol.toPrimitive`），再与其他类型比较。

## 原理

### typeof 与更好用的判断

- `typeof` 对 `function` 有用；`null`、数组、日期等容易误判。
- `undefined` / `null`：直接 `===`。
- 数组：`Array.isArray(a)`。
- 纯对象：通常 `Object.prototype.toString.call(x) === '[object Object]'`。

### == 的常见路径（简化）

1. 同类型用 `===` 逻辑。
2. `null` 与 `undefined` 互等。
3. 一方是数字一方是字符串 → 字符串转数字。
4. 布尔先转数字。
5. 对象转原始值再比。

因此 `[] == false`、`'' == false` 等为 `true`。

### ToPrimitive

`hint` 为 `number` / `string` / `default` 时，`valueOf` 与 `toString` 的调用顺序不同。
自定义 `[Symbol.toPrimitive](hint)` 可控制 `+`、`String(obj)` 等行为。

### 浮点与解析

`0.1 + 0.2 !== 0.3` 是 IEEE 754 问题；金额用整数分或 `decimal` 库。
`parseInt('08')` 在早期引擎可能八进制；始终传 **radix 10**。

## 工程里怎么用

- **Lint 规则**：`eqeqeq` 强制 `===`，仅在明确需要 `null | undefined` 合并判断时用 `x == null`。
- API 边界：用 Zod / io-ts / TS 在入口规范化类型，少靠运行时猜。
- 表单与 URL：用户输入是字符串，计算前 `Number()` 并校验 `Number.isNaN`。
- JSON：没有 `undefined`、函数、BigInt（需扩展处理）。

练习：`js-basic/labs/04-types-coercion`。

## 面试常追问

1. 为什么 `[] + []` 是 `""`？都转字符串再拼接。
2. `null` 和 `undefined` 在 `==` 和 `===` 下分别怎样？`==` 互相相等；`===` 与任意其他类型都不等。
3. `Object.is` 和 `===`？`Object.is(NaN, NaN)` 为 true；`+0` 与 `-0` 可区分。
4. 如何判断 Plain Object？`Object.prototype.toString` 或 `constructor === Object`（注意 `Object.create(null)`）。
5. TS 能在编译期杜绝隐式转换吗？能大幅减少，但 `any`、边界输入仍要注意。