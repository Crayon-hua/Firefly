---
title: 原型与原型链：JS 如何实现继承？
published: 2026-12-04
description: prototype、__proto__、属性查找与 class 语法糖，对比组合继承与现代写法。
tags: [JavaScript, 前端, 面试]
category: 技术
series: JavaScript 基础
seriesOrder: 3
draft: false
---

JavaScript 用**原型链**做对象之间的继承，而不是传统类的拷贝模型。理解查找路径，才能读懂 `class`、内置类型和不少框架源码。

## 30 秒怎么答

每个函数（构造器）有 `prototype` 属性，指向用作原型的对象。
实例通过内部链接 `[[Prototype]]`（开发中常写成 `__proto__`）连到该对象。
访问 `obj.x` 时：先查自有属性，没有再沿原型链向上，直到 `Object.prototype`，最后是 `null`。

`class` 是语法糖：方法挂在 `prototype` 上，`extends` 会设置子类 `prototype` 的原型为父类 `prototype`。

## 原理

### 三层容易混淆的概念

| 概念 | 谁有 | 含义 |
|------|------|------|
| `Fn.prototype` | 函数 | 实例共享的方法仓库 |
| `instance.__proto__` | 对象 | 指向构造函数的 `prototype` |
| `constructor` | `prototype` 上 | 默认指回构造函数 |

推荐用 `Object.getPrototypeOf(obj)` 代替直接读 `__proto__`。

### 属性遮蔽

实例上同名属性会遮住原型上的；`delete` 实例属性后会再次沿链查找。

### 继承写法演进（了解）

1. 原型链继承：子类 `prototype = new Parent()` —— 引用类型被共享。
2. 构造函数盗用：`Parent.call(this)` —— 补实例属性，方法仍在原型。
3. 组合继承 + 修复 `constructor`：面试常让口述。
4. ES6 `class extends`：内部完成原型链设置。

### 与 class 的关系

```js
class Dog extends Animal {
  speak() { return "woof"; }
}
// 等价思路：Dog.prototype 链到 Animal.prototype
```

静态方法在构造函数对象上，不在 `prototype` 上。

## 工程里怎么用

- 判断属性来源：`Object.hasOwn(obj, key)` vs `key in obj`。
- 安全创建无原型对象：`Object.create(null)` 做纯字典。
- 不要扩展 `Object.prototype` —— 污染全局原型链。
- TS / 现代代码多用 `class` 与接口，但调试时仍要看 DevTools 里的 `[[Prototype]]`。

实验：`js-basic/labs/03-prototype`。

## 面试常追问

1. `new` 做了什么？创建对象、设 `[[Prototype]]`、执行构造器、返回对象。
2. `Function.__proto__ === Function.prototype` 为什么？引擎引导的特殊闭环，了解即可。
3. `Object.create` 和 `new` 区别？前者可指定任意原型且不跑构造器。
4. `instanceof` 原理？沿实例原型链查找是否等于某 `prototype`。
5. ES6 class 能完全替代原型写法吗？语义上仍是原型；`class` 有 TDZ、`super` 等规则。