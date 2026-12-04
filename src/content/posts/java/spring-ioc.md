---
title: Spring IoC 与依赖注入是什么？
published: 2026-12-04
description: 控制反转、Bean 容器与构造器注入，从概念到可替换实现。
tags: [Java, Spring, 面试]
category: 技术
series: Java
seriesOrder: 3
draft: false
---

业务类里到处 `new` 具体实现，换实现就要改调用方；IoC 把「谁创建、谁组装」交给容器。

## 30 秒怎么答

**IoC（控制反转）**：对象生命周期和依赖关系由**容器**管理，而不是调用方自己 `new`。
**DI（依赖注入）**是 IoC 的常见实现：容器通过**构造器 / Setter / 字段**把依赖塞进使用者。
Spring 的 `ApplicationContext` 维护 **BeanDefinition**，完成实例化、注入、初始化（`@PostConstruct`）、销毁。
推荐**构造器注入**必需依赖，便于不可变对象与单元测试；接口编程 + `@Configuration` 定义 `@Bean` 或组件扫描。

## 原理

### 容器里大致发生什么

1. **注册阶段**：XML、注解扫描或 `@Bean` 方法把类名、作用域、依赖关系登记为 `BeanDefinition`。
2. **刷新 / 启动**：单例池预实例化（取决于 `lazy-init`）；创建时解析 `@Autowired` / 构造器参数，递归先建依赖。
3. **生命周期**：`BeanPostProcessor` 可在初始化前后增强（AOP 代理常在此介入）。
4. **作用域**：`singleton`（默认）、`prototype`、Web 下的 `request` / `session` 等。

### 和「自己 new」的差别

- **解耦**：`UserService` 依赖 `UserRepository` 接口，测试可注入 Mock。
- **集中配置**：事务、数据源、切面在一处声明。
- **单例默认**：同一容器内同名 singleton 只有一个实例（注意有状态 Bean 不要乱共享）。

## 工程里怎么用

1. **分层**：Controller → Service → Repository，跨层只依赖接口或稳定 API。
2. **配置类**：第三方库对象用 `@Configuration` + `@Bean`，业务类用 `@Service` / `@Component` 扫描。
3. **避免循环依赖**：构造器循环会直接失败；Setter 循环 Spring 能处理部分场景但不值得依赖。
4. **测试**：`@SpringBootTest` 集成测试；纯单测用 Mockito 手动构造，不必起全容器。

最小概念代码见 `interview-roadmap/05-java/spring/labs/01-ioc-concept/IocConcept.java`：用 `Map` 模拟注册与单例 `getBean`，再配合构造器注入 `UserController`。

## 面试常追问

1. IoC 和 DI 是一个东西吗？关系怎么说？
2. `@Autowired` 默认按类型还是按名称？多个实现怎么选？
3. `BeanFactory` 和 `ApplicationContext` 区别？
4. Spring 如何解决循环依赖？哪些情况不行？
5. `@Component` / `@Service` / `@Repository` 有实质差别吗？