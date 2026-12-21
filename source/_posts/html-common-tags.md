---
title: HTML 常见标签及用法
date: 2026-12-07 10:00:00
tags: [HTML, 前端基础, 标签]
categories: [tech]
description: 按文档骨架、语义结构、文本、列表、媒体、表格、表单等顺序，整理 HTML 常用标签的写法与易错点。
cover: /images/acg/cover-html.jpg
top_img: /images/acg/banner.jpg
---

网页的结构由 HTML 定义。本文按「骨架 → 语义结构 → 文本 → 列表 → 媒体 → 表格 → 表单 → 交互」的顺序，整理日常开发中最常用标签的写法与易错点，示例可以直接套用。

<!-- more -->

## 文档骨架

任何页面都从一个标准骨架开始。`<!DOCTYPE html>` 声明使用 HTML5 标准模式，`<html lang="zh-CN">` 告诉浏览器与辅助技术页面语言，`<head>` 放元信息，`<body>` 放可见内容。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>页面标题</title>
  <link rel="stylesheet" href="app.css">
  <script src="app.js" defer></script>
</head>
<body>
  <h1>Hello, world</h1>
</body>
</html>
```

### head 里的常客

| 标签 / 属性 | 作用 | 说明 |
| --- | --- | --- |
| `<meta charset>` | 声明字符编码 | 放在 head 最前面，避免中文乱码 |
| `<meta name="viewport">` | 移动端视口 | 让页面按设备宽度布局，移动端必备 |
| `<title>` | 页面标题 | 显示在标签页、搜索结果和收藏夹 |
| `<link rel="stylesheet">` | 引入 CSS | 也可以用来设置 icon、preload 等 |
| `<script defer>` | 引入脚本 | DOM 解析完成后按顺序执行 |
| `<style>` | 内嵌样式 | 少量关键样式可内联，大量样式建议外链 |

> **要点：** 普通脚本会阻塞解析，放在 body 末尾或用 `defer`；使用 `type="module"` 的脚本天然延迟执行，并且拥有独立作用域。

## 语义化结构

语义化标签让结构「自带含义」：浏览器、搜索引擎和读屏软件都能理解哪块是导航、哪块是正文。它并不比 `<div>` 多任何样式，但能显著提升可维护性与可访问性。

| 标签 | 含义 | 使用建议 |
| --- | --- | --- |
| `<header>` | 页头或区块头部 | 可以出现在 body 内，也可以出现在 article 内 |
| `<nav>` | 导航链接组 | 放主要导航，建议配 `aria-label` 区分多个导航 |
| `<main>` | 页面主要内容 | 每页只应有一个，且不应包含重复的页头页脚 |
| `<article>` | 独立完整的内容 | 博客文章、评论、卡片等可独立分发的内容 |
| `<section>` | 按主题分组 | 通常应带一个标题（h2/h3），否则考虑用 div |
| `<aside>` | 侧边栏 / 补充内容 | 相关推荐、广告、作者信息等 |
| `<footer>` | 页脚或区块底部 | 版权、备案、联系方式 |
| `<div>` | 通用块级容器 | 没有更合适的语义标签时再用 |
| `<span>` | 通用行内容器 | 给一段文字加样式或挂事件时使用 |

```html
<body>
  <header>
    <a class="logo" href="/">Logo</a>
    <nav aria-label="主导航">
      <ul>
        <li><a href="/docs">文档</a></li>
        <li><a href="/blog">博客</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <h1>文章标题</h1>
      <p>摘要……</p>
      <section>
        <h2>第一节</h2>
        <p>正文……</p>
      </section>
    </article>
    <aside aria-label="相关推荐">……</aside>
  </main>

  <footer>© 2026 Example</footer>
</body>
```

> **要点：** 语义化不是「把 div 全换成 section」。如果一个容器只是为了布局或加样式，继续用 `<div>` 才是正确的。

## 文本与排版

标题按层级使用 `<h1>` 到 `<h6>`，不要为了字号跳级；段落用 `<p>`，不要把整页文字塞进一个 p 里。

| 标签 | 语义 / 用途 | 常见场景 |
| --- | --- | --- |
| `<strong>` | 重要内容 | 关键结论、警告词 |
| `<em>` | 语气强调 | 需要重读的词 |
| `<b>` / `<i>` | 仅视觉加粗 / 斜体 | 没有语义需求时使用（如产品名） |
| `<mark>` | 高亮标记 | 搜索命中、重点标注 |
| `<small>` | 附属信息 | 版权、免责声明 |
| `<del>` / `<ins>` | 删除 / 插入 | 改价、修订记录 |
| `<sub>` / `<sup>` | 下标 / 上标 | 化学式、脚注、幂 |
| `<code>` | 代码片段 | 行内变量名、命令 |
| `<pre>` | 保留空白与换行 | 代码块、ASCII 图 |
| `<kbd>` | 键盘输入 | 快捷键提示 |
| `<samp>` / `<var>` | 程序输出 / 变量 | 日志示例、数学变量 |
| `<blockquote>` | 块引用 | 引用大段文字，配 cite 属性 |
| `<q>` | 行内引用 | 短句引用，浏览器自动加引号 |
| `<cite>` | 作品名称 | 书名、文章名、电影名 |
| `<abbr>` | 缩写 | title 提供全称 |
| `<time>` | 日期 / 时间 | datetime 提供机器可读格式 |
| `<address>` | 联系信息 | 作者、公司地址（不是任意地址） |

```html
<h1>页面主标题</h1>
<h2>章节标题</h2>
<p>普通段落，<strong>重要内容</strong>用 strong，<em>语气强调</em>用 em。</p>
<p>价格 <del>¥199</del> <ins>¥99</ins>，<mark>限时</mark>。</p>
<p>水分子式 H<sub>2</sub>O，平方 2<sup>2</sup>。</p>
<p>按 <kbd>Ctrl</kbd> + <kbd>C</kbd> 复制。</p>

<pre><code>npm create vite@latest my-app</code></pre>

<blockquote cite="https://example.com/source">
  <p>好的结构是良好体验的起点。</p>
</blockquote>

<p><abbr title="HyperText Markup Language">HTML</abbr> 负责结构。</p>
<p>发布时间：<time datetime="2026-12-07">2026 年 12 月 7 日</time></p>
```

> **注意：** `<pre>` 会原样保留缩进和换行，源码里的缩进会直接显示出来；在 `<code>` 中展示 HTML 时，必须把 `&lt;`、`&gt;`、`&amp;` 转义，否则会被浏览器解析成真实标签。

换行用 `<br>`，但不要用它制造段落间距；分隔内容用 `<hr>`，它是语义上的「主题分隔」，不是一条装饰线。

## 列表

列表用于表达并列或有序的一组条目。无序列表 `<ul>`、有序列表 `<ol>`、描述列表 `<dl>`，子项必须放在 `<li>` 里（描述列表用 `<dt>` / `<dd>`）。

```html
<ul>
  <li>HTML</li>
  <li>CSS
    <ul>
      <li>布局</li>
      <li>动画</li>
    </ul>
  </li>
</ul>

<ol start="3" reversed>
  <li>第三名</li>
  <li>第二名</li>
  <li>第一名</li>
</ol>

<dl>
  <dt>HTML</dt>
  <dd>负责页面结构</dd>
  <dt>CSS</dt>
  <dd>负责页面样式</dd>
</dl>
```

| 属性 | 适用 | 说明 |
| --- | --- | --- |
| `start` | ol | 起始序号 |
| `reversed` | ol | 倒序编号 |
| `type` | ol | 编号样式：1 / A / a / I / i |
| `value` | li | 强制指定当前项的序号 |

> **建议：** 导航菜单本质上是一组链接，用 `<nav>` 包一个 `<ul>` 最合适；只有在布局需要时才用 CSS 去掉默认圆点，不要为此丢掉列表语义。

## 链接与多媒体

### 链接：a

`href` 决定跳转目标：相对路径、绝对 URL、页内锚点、`mailto:`、`tel:` 都可以。新窗口打开时记得加 `rel="noopener"`。

```html
<a href="/docs">站内相对链接</a>
<a href="https://example.com" target="_blank" rel="noopener noreferrer">新窗口打开</a>
<a href="#form">页内锚点</a>
<a href="mailto:hi@example.com">发送邮件</a>
<a href="tel:+8613800000000">拨打电话</a>
<a href="/files/report.pdf" download="年度报告.pdf">下载文件</a>
```

> **要点：** 链接文字要能说明去向，避免「点击这里」；纯按钮行为用 `<button>`，跳转用 `<a>`，不要用 div 模拟。

### 图片：img / picture / figure

`alt` 是图片的替代文本：图片加载失败时显示，读屏软件会朗读，也是搜索引擎理解图片的依据。装饰性图片写 `alt=""`，让辅助技术跳过。

```html
<img
  src="cover.jpg"
  alt="产品封面：蓝色渐变的卡片"
  width="800" height="450"
  loading="lazy" decoding="async">

<picture>
  <source media="(min-width: 768px)" srcset="cover-wide.webp" type="image/webp">
  <img src="cover.jpg" alt="产品封面" width="800" height="450">
</picture>

<figure>
  <img src="chart.png" alt="2026 年月度销售额柱状图">
  <figcaption>图 1：2026 年月度销售额</figcaption>
</figure>
```

写明 `width` / `height` 可以让浏览器提前预留空间，避免图片加载时页面跳动；`loading="lazy"` 让首屏外的图片延迟加载。

### 音视频：video / audio

```html
<video controls width="640" poster="poster.jpg" preload="metadata">
  <source src="demo.webm" type="video/webm">
  <source src="demo.mp4" type="video/mp4">
  您的浏览器不支持 video 标签。
  <track kind="captions" src="demo.zh.vtt" srclang="zh" label="中文字幕" default>
</video>
```

`controls` 显示原生控件，`poster` 是封面图，`<source>` 按顺序尝试不同格式，最后的文字是降级提示。音频用 `<audio>`，结构相同。

### 嵌入：iframe / svg / canvas

```html
<iframe
  src="https://example.com/embed"
  title="示例页面的嵌入内容"
  width="560" height="315"
  loading="lazy"
  sandbox="allow-scripts allow-same-origin">
</iframe>
```

| 标签 | 用途 | 备注 |
| --- | --- | --- |
| `<iframe>` | 嵌入另一个页面 | 必写 title；第三方内容建议加 sandbox |
| `<svg>` | 矢量图形 | 图标优先用 SVG，可随文字缩放且清晰 |
| `<canvas>` | 像素级绘图 | 图表、游戏、图像处理，用 JS 绘制 |
| `<map>` / `<area>` | 图片热区 | 少用，交互复杂时优先用按钮或链接 |

## 表格

表格只用于展示二维数据，不要拿它做页面布局。表头用 `<th>` 并配合 `scope` 指明作用范围，`<caption>` 给表格一个标题。

```html
<table>
  <caption>2026 年季度营收</caption>
  <colgroup>
    <col style="width: 40%">
    <col span="2">
  </colgroup>
  <thead>
    <tr>
      <th scope="col">季度</th>
      <th scope="col">营收</th>
      <th scope="col">同比</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Q1</th>
      <td>120 万</td>
      <td>+8%</td>
    </tr>
    <tr>
      <th scope="row">Q2</th>
      <td>135 万</td>
      <td>+12%</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td>合计</td>
      <td colspan="2">255 万</td>
    </tr>
  </tfoot>
</table>
```

| 结构标签 | 作用 |
| --- | --- |
| `<caption>` | 表格标题，位于 table 内第一个子元素 |
| `<thead>` / `<tbody>` / `<tfoot>` | 表头、表体、表尾分组 |
| `<colgroup>` / `<col>` | 按列批量设置样式 |
| `colspan` / `rowspan` | 跨列 / 跨行合并单元格 |

> **注意：** 跨行跨列会破坏「每行单元格数量一致」的结构，读屏软件解析会更困难。数据复杂时，优先考虑精简列，而不是大量合并。

## 表单

表单是 HTML 里交互最密集的部分。三个关键点：控件要有 `name`（提交时的键名），要用 `<label>` 关联控件（点击文字即可聚焦），按钮要显式写 `type`。

### input 常用类型

| type | 用途 | 说明 |
| --- | --- | --- |
| `text` | 单行文本 | 默认类型 |
| `password` | 密码 | 输入内容被遮挡 |
| `email` | 邮箱 | 自带格式校验，移动端弹邮箱键盘 |
| `number` | 数字 | 配合 min / max / step 使用 |
| `tel` | 电话 | 不做格式校验，仅优化键盘 |
| `url` | 网址 | 校验是否为合法 URL |
| `search` | 搜索框 | 部分浏览器提供清除按钮 |
| `date` / `time` / `datetime-local` | 日期时间 | 还有 month、week |
| `color` | 颜色选择 | 返回 #rrggbb |
| `range` | 滑块 | 配合 min / max / step |
| `file` | 文件上传 | multiple 多选，accept 限制类型 |
| `checkbox` | 多选 | 同组可多选，值为 value |
| `radio` | 单选 | 相同 name 的一组互斥 |
| `hidden` | 隐藏字段 | 随表单提交但不可见 |
| `submit` / `reset` / `button` | 按钮 | 通常直接用 `<button>` 更灵活 |

### 一个完整的表单

```html
<form action="/api/login" method="post">
  <fieldset>
    <legend>登录</legend>

    <label for="email">邮箱</label>
    <input id="email" name="email" type="email"
           autocomplete="email" required>

    <label for="pwd">密码</label>
    <input id="pwd" name="password" type="password"
           autocomplete="current-password" minlength="8" required>

    <label>
      <input type="checkbox" name="remember" value="1">
      记住我
    </label>

    <button type="submit">登录</button>
  </fieldset>
</form>
```

> **要点：** `<button>` 在表单里的默认 `type` 是 `submit`。如果只是普通按钮，务必写 `type="button"`，否则会意外提交表单。

### 下拉选择与输入建议

```html
<label for="city">城市</label>
<select id="city" name="city">
  <option value="">请选择</option>
  <optgroup label="华东">
    <option value="sh">上海</option>
    <option value="hz">杭州</option>
  </optgroup>
</select>

<label for="fruit">水果</label>
<input id="fruit" name="fruit" list="fruit-list">
<datalist id="fruit-list">
  <option value="苹果">
  <option value="香蕉">
  <option value="橙子">
</datalist>
```

### 多行文本与显示型控件

```html
<label for="msg">留言</label>
<textarea id="msg" name="message" rows="4" maxlength="200"></textarea>

<label for="progress">上传进度</label>
<progress id="progress" value="70" max="100">70%</progress>

<label for="score">评分</label>
<meter id="score" value="0.7" min="0" max="1"
       low="0.3" high="0.8" optimum="1">70%</meter>
```

> **原生校验：** `required`、`pattern`、`min` / `max`、`minlength` 等属性无需 JS 就能校验；可用 `form.checkValidity()`、`input.reportValidity()` 触发，也可以配合 `:invalid`、`:valid` 写样式。

## 交互与容器

### 折叠面板：details / summary

```html
<details>
  <summary>什么是语义化标签？</summary>
  <p>用合适的标签表达内容的结构和含义，而不只是用 div。</p>
</details>
```

无需任何 JavaScript，浏览器原生支持展开 / 收起；加 `open` 属性可默认展开，多个 details 设相同的 `name` 可实现手风琴效果。

### 模态框：dialog

```html
<dialog id="confirmDialog">
  <form method="dialog">
    <p>确定要删除这条记录吗？</p>
    <button value="cancel">取消</button>
    <button value="ok">确定</button>
  </form>
</dialog>
```

```js
const dialog = document.getElementById('confirmDialog');
dialog.showModal();          // 模态打开，自带遮罩与焦点管理

dialog.addEventListener('close', () => {
  console.log(dialog.returnValue); // "ok" 或 "cancel"
});
```

`showModal()` 会自动把焦点移入弹窗、锁定页面滚动并支持 Esc 关闭；普通 `show()` 则是非模态显示。表单里按钮的 `value` 会写入 `returnValue`。

### 模板：template

```html
<template id="rowTemplate">
  <tr>
    <td class="name"></td>
    <td class="email"></td>
  </tr>
</template>
```

`<template>` 里的内容不会渲染，也不会执行脚本，适合配合 JS 克隆生成重复结构（如列表行、卡片）。

### 通用容器：div / span / hr

| 标签 | 显示方式 | 何时使用 |
| --- | --- | --- |
| `<div>` | 块级 | 纯布局容器，没有更合适的语义标签时 |
| `<span>` | 行内 | 给局部文字加样式或绑定行为 |
| `<hr>` | 块级 | 主题层面的分隔，而非视觉装饰线 |

## 全局属性

全局属性可以写在几乎所有标签上，是控制行为、状态与可访问性的基础工具。

| 属性 | 作用 | 示例 |
| --- | --- | --- |
| `id` | 唯一标识 | 锚点、label 关联、JS 获取 |
| `class` | 样式类 / 分组 | 可写多个，空格分隔 |
| `style` | 内联样式 | 动态计算样式时才用，尽量交给 CSS |
| `title` | 补充提示 | 悬浮显示，不能替代可访问名称 |
| `lang` | 语言 | `lang="zh-CN"` |
| `dir` | 文字方向 | `ltr` / `rtl` / `auto` |
| `data-*` | 自定义数据 | JS 通过 `dataset` 读取 |
| `hidden` | 隐藏元素 | 布尔属性，等价于不显示 |
| `tabindex` | 键盘焦点顺序 | 0 可聚焦，-1 可编程聚焦但不进 Tab 序列 |
| `contenteditable` | 可编辑内容 | 富文本编辑器的起点 |
| `draggable` | 可拖拽 | 配合拖放 API 使用 |
| `spellcheck` | 拼写检查 | 输入框可关闭 |
| `aria-*` / `role` | 无障碍语义 | 原生标签不够用时补充，如 `aria-expanded` |

```html
<button
  class="menu-btn"
  data-menu="main"
  aria-expanded="false"
  aria-controls="main-menu">
  菜单
</button>

<div id="main-menu" hidden>……</div>
```

> **要点：** 能用原生标签表达的状态，就不要自己造。比如按钮的禁用用 `disabled`，不要只加一个灰色 class。

## 常见误区与最佳实践

1. **标题跳级：** h1 之后直接 h3，会破坏文档大纲。按层级递进使用。
2. **用 br 做间距：** 间距是样式问题，交给 CSS 的 margin / gap。
3. **用 table 布局：** 页面布局用 Flex / Grid，表格只放数据。
4. **图片不写 alt：** 内容图写清楚描述，装饰图写 `alt=""`。
5. **按钮忘记 type：** 表单里的 `<button>` 默认提交，普通按钮写 `type="button"`。
6. **label 不关联控件：** 用 `for` + `id`，或把控件包进 label。
7. **用 div 当按钮：** 失去键盘支持和语义，改用 `<button>` 或 `<a>`。
8. **忘记 name：** 表单控件没有 `name`，提交时不会带上它的值。
9. **图片不设尺寸：** 写明 `width` / `height`，避免布局抖动。
10. **特殊字符不转义：** 内容里显示标签时，用 `&lt;`、`&gt;`、`&amp;`。
11. **一个页面多个 main：** `<main>` 标识页面主体，每页只用一个。
12. **布尔属性写成 disabled="false"：** 布尔属性只看有没有，写了就生效，不需要赋值。

> **自检清单：** 结构有语义吗？标题层级正确吗？图片有 alt 吗？表单有 label 吗？键盘能操作吗？不依赖 CSS 也能读懂内容吗？这五个问题能覆盖大部分 HTML 质量问题。
