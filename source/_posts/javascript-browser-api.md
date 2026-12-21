---
title: JavaScript 浏览器 API 与常见用法
date: 2026-12-07 11:00:00
tags: [JavaScript, 浏览器, 前端基础]
categories: [tech]
description: 整理 DOM、事件、存储、网络、观察者、文件与剪贴板等常用浏览器 API 的写法、参数与坑点。
cover: /images/acg/cover-js-api.jpg
top_img: /images/acg/banner.jpg
---

浏览器提供了大量开箱即用的 API：操作 DOM、监听事件、读写存储、发送请求、观察元素变化……本文按使用频率整理它们的写法、关键参数和常见坑，代码可以直接拿去改。

<!-- more -->

## DOM 查询与操作

浏览器把 HTML 解析成一棵 DOM 树，JavaScript 通过 `document` 访问它。日常开发里，选择元素优先用 CSS 选择器版本的 `querySelector` / `querySelectorAll`，它们比 `getElementById` 更通用。

```js
// 查询
const box = document.querySelector('.box');            // 第一个匹配
const items = [...document.querySelectorAll('.item')];  // 静态 NodeList，转成数组
const card = event.target.closest('.card');             // 向上找最近的祖先

// 创建与插入
const li = document.createElement('li');
li.textContent = '新项目';
list.append(li);      // 插入到末尾
list.prepend(li);     // 插入到开头
li.before(other);     // 插到 li 前面
li.after(other);      // 插到 li 后面
li.remove();          // 移除自身
```

### 批量插入：DocumentFragment

要插入很多节点时，先放进文档片段，再一次性挂到页面上，可以减少浏览器的重排次数。

```js
const frag = document.createDocumentFragment();

data.forEach((item) => {
  const li = document.createElement('li');
  li.textContent = item.name;
  frag.append(li);
});

list.append(frag); // 只触发一次 DOM 变更
```

### 属性、类名与样式

```js
el.classList.add('active');
el.classList.remove('hidden');
el.classList.toggle('open', isOpen);
el.classList.replace('old', 'new');

el.dataset.userId = '42';        // 对应 HTML 的 data-user-id
el.getAttribute('href');
el.setAttribute('aria-expanded', 'true');
el.style.setProperty('--gap', '12px');
```

### 读写文本

```js
el.textContent = userInput;              // 只当纯文本，最安全
el.innerHTML = '<strong>粗体</strong>';  // 会解析 HTML，注意 XSS
el.innerText;                            // 受 CSS 影响，读写较慢
```

> **安全提醒：** 永远不要把用户输入直接拼进 `innerHTML`。需要插入 HTML 时，优先用 `textContent`；确实要渲染富文本，请使用可信的消毒库。

### 示例：添加 / 删除列表项

```html
<input id="todoInput" type="text" placeholder="输入待办，回车添加">
<button id="addTodo" type="button">添加</button>
<ul id="todoList"></ul>
```

```js
const todoInput = document.getElementById('todoInput');
const todoList = document.getElementById('todoList');

function addTodo() {
  const text = todoInput.value.trim();
  if (!text) return;

  const li = document.createElement('li');
  li.textContent = text;
  todoList.append(li);

  todoInput.value = '';
  todoInput.focus();
}

document.getElementById('addTodo').addEventListener('click', addTodo);

todoInput.addEventListener('keydown', (e) => {
  if (e.key === 'Enter') addTodo();
});

// 事件委托：点击条目即删除
todoList.addEventListener('click', (e) => {
  if (e.target.tagName === 'LI') e.target.remove();
});
```

## 事件系统

事件是页面交互的核心。`addEventListener(type, handler, options)` 的第三个参数可以控制捕获阶段、是否只触发一次、是否允许被动监听等。

```js
const btn = document.querySelector('#save');

btn.addEventListener('click', (e) => {
  console.log(e.target);        // 实际触发事件的元素
  console.log(e.currentTarget); // 绑定监听器的元素
});

// once：只触发一次后自动移除
btn.addEventListener('click', handler, { once: true });

// passive：承诺不调用 preventDefault，滚动更流畅
window.addEventListener('scroll', onScroll, { passive: true });
```

### 事件委托

把监听器绑在父元素上，利用冒泡统一处理子元素的事件。适合列表、表格这类动态增删的场景，也能避免为每个元素重复绑定。

```js
list.addEventListener('click', (e) => {
  const item = e.target.closest('li[data-id]');
  if (!item) return;
  console.log('点击了', item.dataset.id);
});
```

### preventDefault 与 stopPropagation

```js
form.addEventListener('submit', (e) => {
  e.preventDefault();      // 阻止浏览器默认行为（提交、跳转等）
  // e.stopPropagation();  // 阻止事件继续冒泡，非必要不要用
});
```

> **区别：** `preventDefault()` 取消默认动作，`stopPropagation()` 阻止事件向上传递。两者互不影响，按需使用。

### 常见事件类型

| 事件 | 触发时机 | 典型用途 |
| --- | --- | --- |
| `click` / `pointerdown` | 点击 / 按下 | 按钮、菜单、拖拽起点 |
| `input` | 输入内容变化 | 实时搜索、字数统计 |
| `change` | 值确认或失焦 | 下拉选择、文件选择、复选框 |
| `submit` | 表单提交 | 校验后阻止默认提交 |
| `keydown` / `keyup` | 键盘按下 / 抬起 | 快捷键、回车提交 |
| `scroll` | 滚动 | 吸顶导航、回到顶部 |
| `DOMContentLoaded` | HTML 解析完成 | 初始化页面逻辑 |
| `visibilitychange` | 页面可见性变化 | 暂停轮询、刷新数据 |
| `online` / `offline` | 网络状态变化 | 离线提示 |
| `dragstart` / `drop` | 拖拽开始 / 放下 | 文件上传、排序 |

### 自定义事件

```js
el.dispatchEvent(new CustomEvent('cart:add', {
  detail: { id: 1, qty: 2 },
  bubbles: true,
}));

el.addEventListener('cart:add', (e) => {
  console.log(e.detail); // { id: 1, qty: 2 }
});
```

## 数据存储

浏览器提供多种本地存储方式。最常用的是 `localStorage` 和 `sessionStorage`，它们都只能存字符串，存对象需要配合 `JSON`。

```js
localStorage.setItem('theme', 'dark');
const theme = localStorage.getItem('theme'); // 不存在时返回 null
localStorage.removeItem('theme');
localStorage.clear();

// 存对象
localStorage.setItem('user', JSON.stringify({ id: 1, name: '张三' }));
const user = JSON.parse(localStorage.getItem('user') ?? 'null');
```

| 方式 | 容量 | 生命周期 | 读写方式 |
| --- | --- | --- | --- |
| `localStorage` | 约 5MB | 永久，除非手动清除 | 同步，字符串键值对 |
| `sessionStorage` | 约 5MB | 当前标签页关闭即失效 | 同步，字符串键值对 |
| `Cookie` | 约 4KB | 可设置过期时间 | 同步，随请求自动发送 |
| `IndexedDB` | 较大（按配额） | 永久 | 异步，可存结构化数据 |

### 示例：localStorage 计数器

```js
const countEl = document.getElementById('count');
const STORAGE_KEY = 'demo-count';
let count = Number(localStorage.getItem(STORAGE_KEY) || 0);

function render() {
  countEl.textContent = count;
}

document.getElementById('plus').addEventListener('click', () => {
  count += 1;
  localStorage.setItem(STORAGE_KEY, count);
  render();
});

document.getElementById('reset').addEventListener('click', () => {
  count = 0;
  localStorage.removeItem(STORAGE_KEY);
  render();
});

render();
```

> **注意：** `localStorage` 是按同源共享的同步 API，频繁读写会阻塞主线程；并且页面上任何脚本都能读取，不要把令牌、密码等敏感信息放在里面。

## 网络请求

`fetch` 是现代浏览器发起 HTTP 请求的标准方式，返回 Promise。要注意：只有网络层失败才会 reject，HTTP 404 / 500 仍然会进入 `then`，因此必须检查 `response.ok`。

```js
async function getUser(id) {
  const res = await fetch(`/api/users/${id}`, {
    headers: { Accept: 'application/json' },
  });

  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}
```

### 发送 JSON 数据

```js
const res = await fetch('/api/users', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: '张三' }),
});
```

### 超时与取消：AbortController

```js
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 5000);

try {
  const res = await fetch('/api/slow', { signal: controller.signal });
  console.log(await res.json());
} catch (err) {
  if (err.name === 'AbortError') console.warn('请求超时');
} finally {
  clearTimeout(timer);
}
```

### 并发请求

```js
const [user, posts] = await Promise.all([
  fetch('/api/user').then((r) => r.json()),
  fetch('/api/posts').then((r) => r.json()),
]);
```

### 表单与查询参数

```js
// 上传文件：浏览器会自动设置 multipart 边界
const fd = new FormData(form);
fd.append('avatar', fileInput.files[0]);
await fetch('/api/upload', { method: 'POST', body: fd });

// 拼接查询参数
const params = new URLSearchParams({ q: '前端', page: 1 });
fetch(`/api/search?${params}`);

// 解析地址栏参数
const query = new URLSearchParams(location.search);
console.log(query.get('q'));
```

### 长连接：WebSocket 与 SSE

```js
// 双向实时通信
const ws = new WebSocket('wss://example.com/ws');
ws.addEventListener('open', () => ws.send('hello'));
ws.addEventListener('message', (e) => console.log(e.data));
ws.addEventListener('close', () => console.log('连接关闭'));

// 服务器单向推送
const es = new EventSource('/api/events');
es.onmessage = (e) => console.log(e.data);
```

> **跨域：** 浏览器会执行同源策略。跨域请求需要服务端返回正确的 CORS 响应头，前端无法单方面绕过（开发时可用代理）。

## 定时器与动画

```js
const t = setTimeout(() => console.log('1 秒后执行'), 1000);
clearTimeout(t);

const id = setInterval(() => console.log('每秒执行'), 1000);
clearInterval(id);
```

做动画时不要用 `setInterval` 改样式，改用 `requestAnimationFrame`：它会与屏幕刷新率同步，页面不可见时自动暂停。

```js
function tick(time) {
  // time 是高精度时间戳，便于计算动画进度
  requestAnimationFrame(tick);
}
requestAnimationFrame(tick);
```

### 平滑滚动

```js
window.scrollTo({ top: 0, behavior: 'smooth' });

document.querySelector('#target').scrollIntoView({
  behavior: 'smooth',
  block: 'start',
});
```

> **建议：** 离开页面或组件销毁时清理定时器与监听器；后台标签页里的 `setInterval` 会被浏览器节流，不要依赖它做精确计时。

## 观察者 API

三个 `Observer` 把过去需要监听滚动、轮询的事情变成了高效的原生能力，并且不会阻塞主线程。

### IntersectionObserver：元素是否进入视口

```js
const io = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (!entry.isIntersecting) return;

    entry.target.src = entry.target.dataset.src; // 真正加载图片
    io.unobserve(entry.target);
  });
}, { rootMargin: '200px' }); // 提前 200px 开始加载

document.querySelectorAll('img[data-src]')
  .forEach((img) => io.observe(img));
```

典型用途：图片懒加载、滚动进入动画、无限滚动加载更多、广告曝光统计。

### MutationObserver：监听 DOM 变化

```js
const mo = new MutationObserver((mutations) => {
  mutations.forEach((m) => console.log(m.type, m.target));
});

mo.observe(document.body, {
  childList: true,
  subtree: true,
  attributes: true,
});

// 不需要时断开，避免内存泄漏
// mo.disconnect();
```

### ResizeObserver：监听元素尺寸

```js
const ro = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width, height } = entry.contentRect;
    console.log(width, height);
  }
});

ro.observe(document.querySelector('.chart'));
```

| API | 监听对象 | 常见场景 |
| --- | --- | --- |
| `IntersectionObserver` | 元素与视口的交叉状态 | 懒加载、曝光、无限滚动 |
| `MutationObserver` | DOM 增删与属性变化 | 第三方脚本监听、富文本同步 |
| `ResizeObserver` | 元素尺寸变化 | 图表自适应、容器查询替代方案 |

## 浏览器信息与导航

地址栏、历史记录、屏幕尺寸、媒体查询，这些信息都挂在 `window` 及其子对象上。

| API | 用途 | 说明 |
| --- | --- | --- |
| `location.href` | 当前完整地址 | 赋值会跳转页面 |
| `location.search` | 查询字符串 | 配合 URLSearchParams 解析 |
| `history.pushState` | 无刷新修改地址 | 配合 popstate 做前端路由 |
| `matchMedia` | 媒体查询 | 响应式逻辑、深色模式判断 |
| `window.innerWidth` | 视口宽高 | 布局计算，注意滚动条 |
| `devicePixelRatio` | 设备像素比 | Canvas 高清绘制 |
| `getBoundingClientRect` | 元素位置尺寸 | 相对视口，常用于定位弹层 |
| `document.visibilityState` | 页面可见状态 | 切换标签页时暂停任务 |
| `navigator.onLine` | 是否联网 | 仅表示网络接口状态，不保证能上网 |
| `crypto.randomUUID` | 生成 UUID | 临时唯一 ID |

```js
// 地址与参数
const q = new URLSearchParams(location.search).get('q');

// 无刷新修改地址
history.pushState({ page: 2 }, '', '?page=2');
window.addEventListener('popstate', (e) => {
  console.log('前进或后退', e.state);
});

// 媒体查询
const isMobile = matchMedia('(max-width: 768px)').matches;
matchMedia('(prefers-color-scheme: dark)')
  .addEventListener('change', (e) => {
    console.log('深色模式：', e.matches);
  });

// 元素相对视口的位置
const rect = el.getBoundingClientRect();
console.log(rect.top, rect.left, rect.width, rect.height);
```

> **提示：** 不要用 `userAgent` 判断浏览器能力，优先做特性检测，例如 `if ('IntersectionObserver' in window)`。

## 文件与剪贴板

### 读取文件与图片预览

```js
input.addEventListener('change', () => {
  const file = input.files[0];
  if (!file) return;

  if (!file.type.startsWith('image/')) return;

  const url = URL.createObjectURL(file);
  preview.src = url;

  // 图片不再使用时释放内存
  // URL.revokeObjectURL(url);
});
```

`URL.createObjectURL` 适合预览大文件；需要读取文件内容（文本、Base64）时用 `FileReader`。

```js
const reader = new FileReader();
reader.onload = () => console.log(reader.result); // Data URL
reader.readAsDataURL(file);
```

### 生成并下载文件

```js
function download(filename, content, type = 'text/plain') {
  const blob = new Blob([content], { type });
  const url = URL.createObjectURL(blob);

  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  a.click();

  URL.revokeObjectURL(url);
}
```

### 拖拽上传

```js
dropZone.addEventListener('dragover', (e) => e.preventDefault());

dropZone.addEventListener('drop', (e) => {
  e.preventDefault();
  const files = [...e.dataTransfer.files];
  console.log(files);
});
```

### 剪贴板

```js
await navigator.clipboard.writeText('要复制的内容');
const text = await navigator.clipboard.readText();
```

### 示例：一键复制

```html
<input id="copySource" type="text" value="Hello, clipboard!">
<button id="copyBtn" type="button">复制</button>
<span id="copyMsg" role="status"></span>
```

```js
const copyMsg = document.getElementById('copyMsg');

document.getElementById('copyBtn').addEventListener('click', async () => {
  const text = document.getElementById('copySource').value;

  try {
    await navigator.clipboard.writeText(text);
    copyMsg.textContent = '已复制';
  } catch (err) {
    copyMsg.textContent = '复制失败，请手动选择';
  }

  setTimeout(() => { copyMsg.textContent = ''; }, 2000);
});
```

> **注意：** 剪贴板 API 需要安全上下文（HTTPS 或 localhost），且通常要在用户手势（如点击）中调用；`readText` 还可能触发权限提示。

## 常用代码片段

### 防抖：停止操作后再执行

```js
function debounce(fn, delay = 300) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

// 输入框停止输入 300ms 后才发请求
searchInput.addEventListener('input', debounce((e) => {
  fetchResults(e.target.value);
}));
```

### 节流：固定频率执行

```js
function throttle(fn, interval = 200) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= interval) {
      last = now;
      fn(...args);
    }
  };
}
```

### 结构化克隆与日期格式化

```js
const copy = structuredClone(original); // 不支持函数、DOM 节点

new Intl.DateTimeFormat('zh-CN', {
  dateStyle: 'medium',
  timeStyle: 'short',
}).format(new Date()); // 2026年12月7日 14:30
```

### 事件总线：EventTarget

```js
const bus = new EventTarget();

bus.addEventListener('user:login', (e) => {
  console.log('登录用户', e.detail);
});

bus.dispatchEvent(new CustomEvent('user:login', {
  detail: { id: 1, name: '张三' },
}));
```

### 生成唯一 ID 与平滑定位

```js
const id = crypto.randomUUID();

document.querySelector('#section-2').scrollIntoView({
  behavior: 'smooth',
  block: 'center',
});
```

## 最佳实践

1. **脚本用 defer 或 module：** 避免阻塞解析，也避免在 DOM 就绪前查询元素。
2. **做特性检测而非 UA 判断：** `'IntersectionObserver' in window` 比解析 userAgent 可靠。
3. **及时清理副作用：** 移除事件监听、断开 Observer、清除定时器，避免内存泄漏。
4. **批量更新 DOM：** 用 DocumentFragment 或先拼好再一次性插入，减少重排。
5. **滚动监听加 passive：** 不阻止默认行为时，`{ passive: true }` 能显著提升流畅度。
6. **动画用 requestAnimationFrame：** 与刷新率同步，后台自动暂停。
7. **不把用户输入交给 innerHTML：** XSS 的常见入口，优先用 textContent。
8. **敏感数据不进 localStorage：** 同源脚本都能读，令牌优先用 HttpOnly Cookie。
9. **权限操作放在用户手势里：** 剪贴板、通知、地理位置都需要用户触发。
10. **全局错误要兜底：** 监听 `error` 与 `unhandledrejection`，避免静默失败。

```js
window.addEventListener('error', (e) => {
  console.error('脚本错误', e.message, e.filename, e.lineno);
});

window.addEventListener('unhandledrejection', (e) => {
  console.error('未处理的 Promise 拒绝', e.reason);
});
```

> **学习建议：** 遇到不确定的 API，直接查 MDN 文档的「返回值、异常、兼容性」三部分；写代码时先想清楚「这段逻辑属于哪个层」——DOM、网络、存储还是业务，再选择对应 API。
