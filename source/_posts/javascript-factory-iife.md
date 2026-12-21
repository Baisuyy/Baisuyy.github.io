---
title: JavaScript 工厂模式与 IIFE 模块写法
date: 2026-12-14 11:00:00
tags: [JavaScript, 设计模式, IIFE]
categories: [tech]
description: 讲清工厂模式的使用场景与三种常见形态，并用纯 IIFE 写法实现带私有状态的工厂和模块。
cover: /images/acg/cover-factory.jpg
top_img: /images/acg/banner.jpg
---

工厂模式和 IIFE 经常一起出现在老项目、工具库和框架源码里：前者负责“怎么创建对象”，后者负责“怎么把实现藏起来”。这篇文章先把工厂模式讲清楚，再给出一版不依赖 `class`、ES Module 和构建工具的纯 IIFE 写法。

<!-- more -->

## 一、工厂模式是什么

工厂模式是一种**创建型设计模式**：不直接在业务代码里 `new` 或写字面量，而是把“创建对象”这件事交给一个工厂，由它决定创建什么、如何初始化、返回哪种类型。

调用方只需要说“我要一个对象”，不关心构造细节。

它主要解决这些问题：

- 创建逻辑复杂，需要默认值、校验、组装
- 需要根据参数返回不同的子类型
- 想隐藏具体实现，降低调用方和类的耦合
- 想统一管理对象创建，比如缓存、权限、日志

JavaScript 里最常见的例子：

```js
document.createElement('div');
React.createElement('div', null, 'hello');
```

这两个 API 都没有直接暴露构造函数，而是让调用方描述“要什么”，由内部决定怎么创建。

## 二、三种常见形态

### 1. 简单工厂

一个函数，根据参数返回不同对象。它不算 GoF 23 种模式之一，但在业务代码里最常见。

```js
function createNotification(type, message) {
  const base = {
    message,
    send() {
      console.log(`[${type}] ${this.message}`);
    },
  };

  switch (type) {
    case 'email':
      return { ...base, type, to: '' };
    case 'sms':
      return { ...base, type, phone: '' };
    case 'push':
      return { ...base, type, deviceId: '' };
    default:
      throw new Error(`未知通知类型: ${type}`);
  }
}

const n = createNotification('email', '欢迎注册');
n.send(); // [email] 欢迎注册
```

优点是调用简单、集中管理创建逻辑；缺点是每新增一种类型都要改 `switch`，类型多了会膨胀。

### 2. 工厂方法

把每种产品的创建逻辑拆到独立的工厂里，调用方选择对应的工厂：

```js
const factories = {
  email: (message) => ({ type: 'email', message, to: '' }),
  sms: (message) => ({ type: 'sms', message, phone: '' }),
};

function send(type, message) {
  const factory = factories[type];
  if (!factory) throw new Error(`不支持的渠道: ${type}`);
  return factory(message);
}
```

新增渠道时只需要注册新的工厂函数，不用修改 `send` 本身。

### 3. 抽象工厂

用来创建“一组相关对象”，比如同一套主题里的按钮、输入框、弹窗：

```js
function createTheme(mode) {
  const dark = mode === 'dark';

  return {
    button: {
      background: dark ? '#111' : '#fff',
      color: dark ? '#fff' : '#111',
    },
    input: {
      background: dark ? '#1b1b1b' : '#fff',
      border: dark ? '#444' : '#ddd',
    },
  };
}

const theme = createTheme('dark');
```

抽象工厂的重点是“一整套产品要配套”，而不是只创建一个对象。

## 三、工厂函数和构造函数

| | 工厂函数 | 构造函数 / class |
| --- | --- | --- |
| 调用方式 | `createUser()` | `new User()` |
| 私有状态 | 闭包 | `#private` 或 WeakMap |
| `instanceof` | 不适用 | 支持 |
| 方法共享 | 需要手动 `Object.create` 或原型 | 原型自动共享 |
| 适合场景 | 创建逻辑复杂、返回不同类型 | 类型明确、需要大量实例 |

工厂函数返回的是普通对象，没有统一的构造函数，因此不能用 `instanceof` 判断类型。需要类型判断时，可以给对象加一个 `type` 字段，或者改用 `class`。

## 四、纯 IIFE 写法

IIFE（立即执行函数表达式）执行一次就结束，但它的内部变量会留在闭包里。用它把工厂和私有状态包起来，只暴露工厂函数，就是最经典的“模块模式 + 工厂”。

### 4.1 为什么用 IIFE

- 私有变量不会泄露到全局
- 不需要 `class`、ES Module 或构建工具
- 兼容老浏览器和传统脚本环境
- 适合写小工具、插件、SDK

### 4.2 返回一个工厂函数

```js
const createUser = (function () {
  'use strict';

  // 所有实例共享的私有状态
  let seq = 0;

  // 返回工厂函数
  return function createUser(rawName, role = 'guest') {
    if (typeof rawName !== 'string' || !rawName.trim()) {
      throw new Error('name 不能为空');
    }

    const id = ++seq;
    const name = rawName.trim();
    let loginCount = 0; // 每个实例私有的状态

    return {
      id,
      name,
      role,

      login() {
        loginCount += 1;
        return `${name} 第 ${loginCount} 次登录`;
      },

      getLoginCount() {
        return loginCount;
      },

      toJSON() {
        return { id, name, role };
      },
    };
  };
})();

const keli = createUser('可丽');
const guest = createUser('访客', 'guest');

console.log(keli.login());          // 可丽 第 1 次登录
console.log(keli.login());          // 可丽 第 2 次登录
console.log(guest.login());         // 访客 第 1 次登录
console.log(keli.getLoginCount());  // 2
```

这里的关键点：

- `seq` 被所有实例共享，外部访问不到
- `loginCount` 每个实例独立，也是私有的
- `createUser` 是 IIFE 的返回值，调用时不需要 `new`
- 没有污染全局，也没有使用 class 或模块语法

### 4.3 IIFE 模块 + 工厂方法

如果还想管理创建出来的对象，可以让 IIFE 返回一个带 `create` / `find` 的模块：

```js
const UserFactory = (function () {
  'use strict';

  const users = new Map();
  let seq = 0;

  function create(name, role = 'guest') {
    if (typeof name !== 'string' || !name.trim()) {
      throw new Error('name 不能为空');
    }

    const user = {
      id: ++seq,
      name: name.trim(),
      role,
    };

    users.set(user.id, user);
    return user;
  }

  function find(id) {
    return users.get(id) ?? null;
  }

  function count() {
    return users.size;
  }

  return { create, find, count };
})();

const u = UserFactory.create('可丽');

console.log(UserFactory.find(u.id)); // { id: 1, name: '可丽', role: 'guest' }
console.log(UserFactory.count());    // 1
```

这是典型的“揭示模块模式”：IIFE 内部定义私有变量和方法，最后只返回需要公开的接口。

### 4.4 挂到全局的老写法

在传统浏览器项目里，常见的做法是把模块挂到 `window` 上：

```js
(function (global) {
  'use strict';

  let seq = 0;

  function create(name) {
    return { id: ++seq, name };
  }

  global.UserFactory = { create };
})(window);

const user = UserFactory.create('可丽');
```

这种写法在 jQuery 时代非常普遍。现代项目更推荐 ES Module，但阅读老代码时必须认识它。

### 4.5 共享方法：Object.create

上面的写法里，每个实例都会创建一份方法函数。实例非常多时，可以把方法放到一个共享原型上：

```js
const createUser = (function () {
  'use strict';

  const proto = {
    login() {
      this.loginCount += 1;
      return `${this.name} 第 ${this.loginCount} 次登录`;
    },
  };

  let seq = 0;

  return function createUser(name) {
    const user = Object.create(proto);
    user.id = ++seq;
    user.name = name;
    user.loginCount = 0;
    return user;
  };
})();

const user = createUser('可丽');
console.log(user.login()); // 可丽 第 1 次登录
```

代价是 `loginCount` 变成了公开属性。想要“方法共享 + 状态私有”，通常需要 `WeakMap` 或 `class` 的私有字段。

## 五、IIFE 工厂的注意点

1. **IIFE 只执行一次**：`seq` 这类共享状态会一直保留，每次调用工厂仍会创建新对象。
2. **闭包会占用内存**：每个实例私有状态都靠闭包保存，实例特别多时要评估内存。
3. **没有统一构造函数**：`instanceof` 无法判断类型，必要时给对象加 `type` 字段。
4. **方法共享要手动处理**：用 `Object.create(proto)` 或把方法挂到原型上。
5. **不要用 `new` 调用工厂**：虽然返回对象时也能工作，但语义混乱。
6. **不利于 tree-shaking**：IIFE 是一个整体，现代打包工具很难按需删除内部代码。
7. **调试成本略高**：闭包里的变量不能直接在控制台访问，需要在内部打日志或暴露调试接口。

## 六、什么时候不要用

- 对象创建非常简单，直接写字面量更清晰
- 需要继承、`instanceof` 判断或大量实例，用 `class`
- 项目已经使用 ES Module，优先用 `export` / `import`
- 只是为了“看起来像设计模式”而增加一层工厂，反而增加理解成本

## 七、小结

工厂模式的核心是**把对象创建和使用分开**；IIFE 的核心是**用函数作用域封装私有状态**。两者结合，就得到了 JavaScript 里最经典的模块写法：

```js
const Module = (function () {
  let privateState = 0;

  function create() {
    return { value: ++privateState };
  }

  return { create };
})();
```

理解这套写法之后，再去看 jQuery 插件、早期 SDK 和框架源码，会容易很多。运算符、函数、闭包等基础可以继续阅读 [JavaScript 基础理论：运算符、函数与核心概念](/2026/12/14/javascript-basics/)。
