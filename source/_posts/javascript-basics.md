---
title: JavaScript 基础理论：运算符、函数与核心概念
date: 2026-12-14 10:00:00
tags: [JavaScript, 前端基础, 语法]
categories: [tech]
description: 梳理 JavaScript 的数据类型、常见运算符、逻辑运算、类型转换、函数、作用域、闭包与常用内置方法，配可运行示例。
cover: /images/acg/cover-js-basics.jpg
top_img: /images/acg/banner.jpg
---

这篇整理 JavaScript 的语言基础：数据类型、运算符、逻辑运算、类型转换、函数、作用域、闭包、常用内置方法与异步基础。重点不是罗列 API，而是把容易混淆的规则讲清楚，并给出可以直接运行的示例。

<!-- more -->

## 变量与数据类型

`const` 默认优先，需要重新赋值时用 `let`，`var` 只在对旧代码做兼容时使用。

| 关键字 | 作用域 | 重复声明 | 提升行为 | 建议 |
| --- | --- | --- | --- | --- |
| `const` | 块级 | 不允许 | 暂时性死区 | 默认使用 |
| `let` | 块级 | 不允许 | 暂时性死区 | 需要重新赋值时 |
| `var` | 函数级 | 允许 | 声明提升，值为 undefined | 避免在新代码中使用 |

JavaScript 有 7 种原始类型：`string`、`number`、`boolean`、`null`、`undefined`、`symbol`、`bigint`；除此之外都是对象，数组和函数本质上也是对象。

```js
typeof 'hi';           // "string"
typeof 42;             // "number"
typeof true;           // "boolean"
typeof undefined;      // "undefined"
typeof null;           // "object"（历史遗留，不能用来判断 null）
typeof Symbol();       // "symbol"
typeof 10n;            // "bigint"
typeof {};             // "object"
typeof [];             // "object"
typeof function () {}; // "function"

Array.isArray([]);     // true，判断数组更可靠
```

原始类型按值复制，对象按引用传递：

```js
let a = 1;
let b = a;
b = 2;
console.log(a); // 1

const o1 = { n: 1 };
const o2 = o1;
o2.n = 2;
console.log(o1.n); // 2，o1 和 o2 指向同一个对象
```

需要记住的「假值」只有 8 个：`false`、`0`、`-0`、`0n`、`""`、`null`、`undefined`、`NaN`。除此之外都是真值，包括空数组 `[]` 和空对象 `{}`。

## 常见运算符

| 类别 | 运算符 | 说明 |
| --- | --- | --- |
| 算术 | `+ - * / % **` | 加、减、乘、除、取余、幂 |
| 自增自减 | `++ --` | 前置先运算后返回，后置先返回后运算 |
| 赋值 | `= += -= *= /= %= **=` | 复合赋值 |
| 比较 | `== != === !== > < >= <=` | 相等、不等、大小比较 |
| 逻辑 | `&&`、`\|\|`、`!` | 与、或、非，支持短路 |
| 空值合并 | `??` | 只有 null / undefined 才回退 |
| 可选链 | `?.` | 安全访问可能不存在的属性 |
| 三元 | `条件 ? A : B` | 简化二选一 |
| 展开/剩余 | `...` | 展开数组、对象或收集参数 |
| 类型与成员 | `typeof`、`instanceof`、`in` | 类型判断、原型判断、属性判断 |
| 其他 | `delete`、`void`、`,` | 删除属性、返回 undefined、逗号表达式 |

### 算术与赋值

```js
5 / 2;      // 2.5，不会自动取整
5 % 2;      // 1
2 ** 10;    // 1024

let n = 1;
n += 2;     // 3
n++;        // 3，返回旧值后再加
++n;        // 5，先加再返回
```

浮点数要小心精度：

```js
0.1 + 0.2;              // 0.30000000000000004
(0.1 + 0.2).toFixed(2); // "0.30"
```

金额计算建议换算成整数分，或者使用专门的十进制库。

### 比较：== 与 ===

```js
1 == '1';               // true，发生隐式类型转换
1 === '1';              // false，类型不同
null == undefined;      // true
null === undefined;     // false
NaN === NaN;            // false
Object.is(NaN, NaN);    // true
Object.is(0, -0);       // false
```

日常开发统一使用 `===` 和 `!==`。只有判断「既不是 null 也不是 undefined」时，`x == null` 是一个常见简写，等价于 `x === null || x === undefined`。

### 三元、空值合并与可选链

```js
const label = age >= 18 ? '成年' : '未成年';

const nameA = input ?? '匿名'; // 只有 null / undefined 才回退
const nameB = input || '匿名'; // 0、''、false 也会回退

const city = user?.profile?.address?.city;
const first = list?.[0];
const result = callback?.();
```

`??` 不能和 `&&`、`||` 直接混用，需要加括号：

```js
const value = (a ?? b) || c; // 明确优先级
```

### 展开与剩余

```js
const merged = { ...defaults, ...options };
const copy = [...arr];
const [first, ...rest] = arr;
const { id, ...others } = user;

function sum(...nums) {
  return nums.reduce((total, n) => total + n, 0);
}
```

展开是浅拷贝，嵌套对象仍然共享引用。

### typeof、instanceof 与 in

```js
typeof 'x' === 'string';       // true
[] instanceof Array;           // true
({}) instanceof Object;        // true
'name' in user;                // 是否包含该属性（包括原型链）
Object.hasOwn(user, 'name');   // 只判断自身属性
```

## 逻辑运算符

`&&`、`||`、`??` 都是短路运算，返回的不一定是布尔值，而是其中一个操作数。

```js
const user = { name: '可丽' };

user && user.name; // '可丽'
0 && '不会执行';   // 0
0 || '默认值';     // '默认值'
'' ?? '默认值';    // ''，?? 只认 null / undefined
null ?? '默认值';  // '默认值'
```

转换成布尔值：

```js
!!'hello'; // true
!!0;       // false
!![];      // true，空数组也是真值
```

逻辑赋值是 ES2021 的语法：

```js
let a = 0;
a ||= 5;      // 5，a 为假时赋值

let b = null;
b ??= 5;      // 5，b 为 null / undefined 时赋值

let c = 1;
c &&= 2;      // 2，c 为真时赋值
```

优先级大致是：一元运算 > 乘除 > 加减 > 比较 > 相等 > `&&` > `||` > 三元 > 赋值。实际写代码时，复杂表达式直接加括号，比背优先级可靠。

## 类型转换

隐式转换主要发生在 `+`、比较运算和条件判断里：

```js
'5' + 1;        // '51'，+ 遇到字符串就拼接
'5' - 1;        // 4，- 会转成数字
true + 1;       // 2
null + 1;       // 1
undefined + 1;  // NaN
[] + [];        // ''
[] + {};        // '[object Object]'
```

显式转换更可控：

```js
Number('42');          // 42
Number('');            // 0
Number('abc');         // NaN
parseInt('42px', 10);  // 42
parseFloat('3.14abc'); // 3.14
String(42);            // '42'
Boolean('');           // false
```

判断 `NaN` 要用 `Number.isNaN`：

```js
Number.isNaN(NaN);     // true
Number.isNaN('abc');   // false，不会做类型转换
isNaN('abc');          // true，会先转成数字，容易误判
```

## 函数

### 三种常见定义方式

```js
function add(a, b) {          // 函数声明，会提升
  return a + b;
}

const sub = function (a, b) { // 函数表达式，不会提升
  return a - b;
};

const mul = (a, b) => a * b;  // 箭头函数
```

区别：

- 函数声明可以在定义前调用；函数表达式必须先定义后使用。
- 箭头函数没有自己的 `this` 和 `arguments`，不能作为构造函数。
- 对象方法、需要动态 `this` 的场景用普通函数；回调和短函数用箭头函数更简洁。

### 参数与返回值

```js
function greet(name = '访客', ...rest) {
  console.log(rest);
  return `你好，${name}`;
}

greet();             // "你好，访客"
greet('可丽', 1, 2); // rest = [1, 2]
```

- 默认参数只在实参为 `undefined` 时生效，传 `null` 不会触发默认值。
- 剩余参数必须放在最后。
- 没有 `return` 时函数返回 `undefined`。
- 参数按值传递；传入对象时，复制的是引用的值，函数内部修改属性会影响外部。

### 高阶函数与回调

函数可以作为参数，也可以作为返回值：

```js
function repeat(n, action) {
  for (let i = 0; i < n; i++) {
    action(i);
  }
}

repeat(3, (i) => console.log(i));

function once(fn) {
  let called = false;
  return (...args) => {
    if (called) return undefined;
    called = true;
    return fn(...args);
  };
}
```

### 闭包

闭包是「函数 + 它定义时所在的词法环境」。内部函数可以继续访问外部函数的变量，即使外部函数已经执行完毕。

```js
function createCounter() {
  let count = 0;

  return {
    inc() {
      return ++count;
    },
    get() {
      return count;
    },
  };
}

const counter = createCounter();
counter.inc(); // 1
counter.inc(); // 2
counter.get(); // 2
```

常见用途：私有状态、防抖节流、缓存、模块化。

### 立即执行函数与递归

```js
(function () {
  const temp = '只在内部可见';
})();

function factorial(n) {
  return n <= 1 ? 1 : n * factorial(n - 1);
}
```

纯函数指的是：相同输入永远得到相同输出，并且不修改外部状态。它更容易测试和复用。

## 作用域与提升

作用域分为全局作用域、函数作用域和块级作用域。

```js
console.log(a); // undefined，var 声明提升
var a = 1;

// console.log(b); // ReferenceError，暂时性死区
let b = 2;

{
  const c = 3;
  console.log(c); // 3
}
// console.log(c); // ReferenceError
```

`var` 会提升声明但不提升赋值；`let` / `const` 也会提升，但在声明前访问会进入暂时性死区并报错。

模块拥有独立作用域：

```js
// user.js
export const name = 'keli';
export default function hello() {}

// main.js
import hello, { name } from './user.js';
```

`this` 取决于调用方式，而不是定义位置：

```js
const obj = {
  name: 'keli',
  say() {
    console.log(this.name);
  },
};

obj.say();        // 'keli'
const fn = obj.say;
// fn();          // 严格模式下 this 为 undefined
```

箭头函数不绑定自己的 `this`，它会沿作用域链取外层函数的 `this`。

## 控制流

```js
if (score >= 90) {
  level = 'A';
} else if (score >= 60) {
  level = 'B';
} else {
  level = 'C';
}

switch (type) {
  case 'success':
    handleSuccess();
    break;
  case 'error':
    handleError();
    break;
  default:
    handleOther();
}

for (let i = 0; i < 3; i++) {
  console.log(i);
}

for (const item of list) {
  console.log(item);
}

for (const key in object) {
  if (Object.hasOwn(object, key)) {
    console.log(key, object[key]);
  }
}

while (condition) {
  // ...
}

do {
  // 至少执行一次
} while (condition);
```

注意：

- `switch` 使用严格相等比较，记得写 `break`，否则会继续执行下一个分支。
- `for...of` 用于数组、字符串、Map、Set 等可迭代对象。
- `for...in` 遍历的是键名，会包含原型链上的可枚举属性，不适合遍历数组。
- `break` 结束整个循环，`continue` 跳过本次进入下一次。

## 常用内置方法

### 字符串

```js
const s = '  Hello World  ';

s.trim();                    // 'Hello World'
s.includes('World');         // true
s.indexOf('o');              // 4
s.slice(2, 7);               // 'Hello'
s.split(' ');                // ['', '', 'Hello', 'World', '', '']
s.replace('World', 'JS');    // '  Hello JS  '
s.replaceAll('l', 'L');      // '  HeLLo WorLd  '
s.toUpperCase();             // '  HELLO WORLD  '
s.padStart(16, '*');         // '**  Hello World  '
s.repeat(2);                 // 重复两次
```

字符串是不可变的，所有方法都返回新字符串。

### 数组

```js
const nums = [3, 1, 2];

nums.push(4);                  // 末尾添加，返回新长度
nums.pop();                    // 末尾删除，返回被删元素
nums.unshift(0);               // 开头添加
nums.shift();                  // 开头删除

nums.slice(0, 2);              // 截取，不修改原数组
nums.splice(1, 1);             // 删除/替换，修改原数组

nums.map((n) => n * 2);        // 映射
nums.filter((n) => n > 1);     // 过滤
nums.reduce((sum, n) => sum + n, 0); // 累计
nums.find((n) => n > 1);       // 第一个满足条件的元素
nums.findIndex((n) => n > 1);  // 第一个满足条件的下标
nums.some((n) => n > 2);       // 是否存在
nums.every((n) => n > 0);      // 是否全部满足
nums.includes(2);              // 是否包含

[...nums].sort((a, b) => a - b); // 数字升序，sort 会修改原数组
nums.join('-');                  // 拼接成字符串
[1, [2, [3]]].flat(Infinity);    // 拍平
Array.from('abc');               // ['a', 'b', 'c']
Array.isArray(nums);             // true
```

`sort()` 默认把元素转成字符串按字典序比较，数字排序一定要传比较函数。`slice` 不修改原数组，`splice` 会修改。

### 对象

```js
const user = { name: 'keli', age: 18 };

Object.keys(user);                 // ['name', 'age']
Object.values(user);               // ['keli', 18]
Object.entries(user);              // [['name', 'keli'], ['age', 18]]
Object.assign({}, user, { vip: true });
Object.hasOwn(user, 'name');       // true
Object.fromEntries([['a', 1]]);    // { a: 1 }
Object.freeze(user);               // 浅冻结
```

`Object.freeze` 只冻结第一层，嵌套对象仍然可以修改。

### JSON、Math 与 Number

```js
JSON.stringify({ a: 1 });          // '{"a":1}'
JSON.parse('{"a":1}');             // { a: 1 }

Math.round(1.5);                   // 2
Math.floor(1.9);                   // 1
Math.ceil(1.1);                    // 2
Math.max(1, 5, 3);                 // 5
Math.min(...[1, 5, 3]);            // 1
Math.random();                     // 0 到 1 之间

(1.2345).toFixed(2);               // '1.23'
Number.isInteger(3);               // true
```

`JSON.stringify` 会忽略 `undefined`、函数和 Symbol，`Date` 会变成字符串；需要保留更多类型时用 `structuredClone`。

### Map 与 Set

```js
const map = new Map([['a', 1]]);
map.set('b', 2);
map.get('a');        // 1
map.has('b');        // true
map.delete('a');

const set = new Set([1, 2, 2, 3]);
[...set];            // [1, 2, 3]
set.add(4);
set.has(2);          // true
```

`Map` 的键可以是任意类型，`Set` 用于去重和成员判断。

## 异常处理

```js
try {
  JSON.parse('{bad json}');
} catch (err) {
  console.error(err.name);    // SyntaxError
  console.error(err.message);
} finally {
  console.log('无论成功失败都会执行');
}

throw new Error('出错了');
```

自定义错误类型：

```js
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = 'ValidationError';
  }
}

try {
  throw new ValidationError('邮箱格式不正确');
} catch (err) {
  if (err instanceof ValidationError) {
    console.warn(err.message);
  }
}
```

不要用空的 `catch` 吞掉错误；至少要记录日志，或者转换成对用户友好的提示。

## 异步基础

Promise 有三种状态：pending、fulfilled、rejected，状态一旦改变就不会再变。

```js
const task = new Promise((resolve, reject) => {
  setTimeout(() => resolve('done'), 1000);
});

task
  .then((value) => console.log(value))
  .catch((err) => console.error(err))
  .finally(() => console.log('结束'));
```

`async` / `await` 让异步代码读起来像同步代码：

```js
async function load() {
  try {
    const res = await fetch('/api/data');
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error('加载失败', err);
    return null;
  }
}
```

常用组合：

```js
await Promise.all([p1, p2]);        // 全部成功，任一失败就失败
await Promise.allSettled([p1, p2]); // 等待全部结束，返回每个结果的状态
await Promise.race([p1, p2]);       // 第一个完成的结果
await Promise.any([p1, p2]);        // 第一个成功的结果
```

事件循环的简化理解：同步代码先执行，然后清空微任务队列（Promise 回调），再执行一个宏任务（`setTimeout`、事件回调等），如此循环。因此 `Promise.then` 总是比同级的 `setTimeout` 先执行。

## 常见坑与最佳实践

1. **比较统一用 `===`：** 避免隐式转换带来的意外结果；判空可用 `x == null`。
2. **`NaN` 用 `Number.isNaN`：** 全局 `isNaN` 会先做类型转换，容易误判。
3. **浮点数不要直接比较：** `0.1 + 0.2 !== 0.3`，金额用整数或 `toFixed`。
4. **数字排序要传比较函数：** `sort()` 默认按字符串比较，`[10, 2, 1]` 会排成 `[1, 10, 2]`。
5. **区分 `slice` 与 `splice`：** 前者不修改原数组，后者会。
6. **`||` 会吞掉 0 和空字符串：** 需要保留这些值时用 `??`。
7. **不要用 `for...in` 遍历数组：** 用 `for...of`、`forEach` 或 `map`。
8. **`const` 不等于不可变：** 它只锁定绑定，对象内容仍可修改；需要浅冻结用 `Object.freeze`。
9. **箭头函数的 `this` 来自外层：** 对象方法和需要动态 `this` 的场景用普通函数。
10. **深拷贝不要只用 JSON：** 会丢失函数、`undefined`、Symbol，`Date` 会变成字符串；优先 `structuredClone`。
11. **注意暂时性死区：** `let` / `const` 在声明前不可访问。
12. **控制嵌套层级：** 提前 `return`、拆分函数，比层层 `if` 更好读。

掌握这些规则之后，再看 DOM、浏览器 API 和框架源码会轻松很多。浏览器相关实践可以继续阅读 [JavaScript 浏览器 API 与常见用法](/2026/12/07/javascript-browser-api/)，标签与页面结构可以看 [HTML 常见标签及用法](/2026/12/07/html-common-tags/)。
