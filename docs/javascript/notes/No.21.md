# Note 21

<va-back-top />

## 回流（重排）与重绘

浏览器把页面变成屏幕上像素的过程（详见[关键渲染路径](/http/notes/No.2#关键渲染路径)）：

1. `HTML` 解析成 `DOM`，`CSS` 解析成 `CSSOM`，两者合并生成渲染树（`Render Tree`）
2. 计算渲染树中每个可见节点的尺寸和位置 —— **布局（回流）**
3. 把节点画成像素 —— **绘制（重绘）**
4. 需要时把内容提升为独立层，交给合成器处理 —— **合成**

页面第一次加载必然经历一次布局。之后窗口尺寸变化、`DOM` 变更、样式变化都会让其中某些环节重跑：重跑布局叫**回流**，只重跑绘制叫**重绘**。

::: tip 注
现代浏览器不会整页重排，只重排“脏”掉的那部分子树；改动越靠近 `DOM` 树上层，影响面越大。
:::

### 两者的关系

- **回流（`reflow`，也叫重排）**：元素的**几何信息**（尺寸、位置、字体、内容）变了，浏览器重新计算布局树。
- **重绘（`repaint`）**：只改**外观**（颜色、背景、阴影、`visibility`），几何没变，只把像素重新画一遍。
- **回流必然引起重绘，重绘不一定会引起回流**，且回流的代价明显更高。

| 改动 | 结果 |
| --- | --- |
| `width`、`height`、`top`、`left`、`margin`、`padding`、`border-width`、`font-size` | 回流 + 重绘 |
| 增删可见节点、修改文本内容 | 回流 + 重绘 |
| `color`、`background-color`、`box-shadow`、`visibility` | 只重绘 |
| `display: none` 与 `display: block` 互切 | 回流 + 重绘（节点进出布局树） |
| `transform`、`opacity`（已提升为合成层时） | 只合成，不回流也不重绘 |

`display: none` 会把元素移出布局树，所以触发回流；`visibility: hidden` 只是不绘制，元素仍占位，所以只触发重绘。

## 会触发回流的操作

- 页面首次渲染
- 浏览器窗口尺寸变化（`resize`）
- 元素尺寸、位置变化
- 元素内容变化（文字数量、图片尺寸）
- 元素字体大小变化
- 添加或删除可见的 `DOM` 节点
- 切换会改变布局的样式（`display`、`position`、`float` 等）
- 激活伪类且**改变了几何**（例如 `:hover` 改了 `width`；只改颜色则只重绘）
- 读取下面这些“依赖布局”的属性或调用相关方法

### 读取这些属性会触发强制同步布局

- `clientWidth`、`clientHeight`、`clientTop`、`clientLeft`
- `offsetWidth`、`offsetHeight`、`offsetTop`、`offsetLeft`、`offsetParent`
- `scrollWidth`、`scrollHeight`、`scrollTop`、`scrollLeft`
- `getBoundingClientRect()`、`getClientRects()`
- `getComputedStyle()`
- `innerText`（读取时需要最新的布局结果）

另外，`scrollIntoView()`、`scrollIntoViewIfNeeded()`、`scrollTo()`、`focus()` 这类**改变滚动位置或焦点**的方法同样会引起布局与重绘 —— 它们不是“读取”，而是直接改动了页面状态。

### 为什么“读”也会引起回流

浏览器对布局是`“记账不结账”`：改样式、增删节点时，它只在相关元素上打个“脏”标记，并不急着算；等当前任务跑完、屏幕该刷新了，才一次性结清 —— 重新计算样式、算布局、画像素。触发它的是“任务结束 + 该刷新了”这个时机，既不是改动条数，也不是固定间隔，所以同一帧内改 100 次和改 1 次，布局都只发生一次。

但上面那些属性必须返回**精确值**，而尚未结清的脏标记又会影响结果。于是浏览器只能**立刻结算、同步执行布局**，哪怕你读的东西和标记的改动无关。这就是**强制同步布局（forced synchronous layout）**。

真正的性能杀手是“写-读-写-读”交替，改动还没来得及合并就被反复结算，一帧内会布局多次，也叫**布局抖动（layout thrashing）**：

```js
// ❌ 每次读 offsetWidth 都强制布局，循环 10 次就是 10 次布局
items.forEach((el) => {
  el.style.width = `${el.offsetWidth + 10}px`
})

// ✅ 先集中读，再集中写：只布局一次
const widths = items.map((el) => el.offsetWidth)
items.forEach((el, i) => {
  el.style.width = `${widths[i] + 10}px`
})
```

## 如何减少回流与重绘

### CSS 侧

- 动画尽量用 `transform`、`opacity`，不要动 `top`、`left`、`width`、`height`；需要时可提升为合成层（见 [`transform` 与合成层](/css/notes/No.9)）
- 频繁变化的元素用 `absolute` 脱离文档流，把回流影响限制在自身 —— 但它不会因此生成合成层，仍会重绘
- `fixed` / `sticky` 在可滚动的页面上通常会被提升为独立合成层（`Chromium` 为实现“滚动不重绘”做的优化，非规范保证）；祖先带 `transform` / `filter` 或页面本身不滚动时则不一定
- 少用 `table` 布局：旧引擎中 `table` 的改动可能触发整表重算，历史经验是数倍于普通元素的耗时；现代内核差距已缩小，但超大表格仍有成本
- 改动尽量落在 DOM 树靠下的节点，影响面更小
- 慎用 `will-change`：它会提前分层、占用额外的内存/显存，用完应移除
- 需要隔离时可用 `contain: layout paint`、`content-visibility: auto`
- 不要用 `IE` 时代的 `CSS` 表达式 `expression()`（已废弃）；`calc()` 只负责算值，是否回流取决于它写在哪个属性上（写在 `width` 上是回流，写在 `transform` 上只合成）

### JavaScript 侧

- 批量改样式：一次性切换 `class` 或 `cssText`，避免逐条赋值 `style`
- 批量插节点：先放进 `DocumentFragment`，最后一次性插入（见下文「`Document.createDocumentFragment()`」）
- 复杂修改可以先 `display: none`，改完再显示；代价是焦点丢失、`iframe` 重载、动画重置等副作用
- 缓存布局属性的读取结果，确实要多次用就存进变量
- 把写操作统一放进 `requestAnimationFrame`，和帧对齐（见[与 rAF 结合优化滚动渲染](/javascript/notes/No.2)）

::: warning 注意
同一个任务内的多次 `DOM` 写入本来就会被浏览器合并成一次布局，所以“少改几次 `DOM`”本身收益有限；真正要避免的是**写入和布局读取交替**。
:::

## [Document.createDocumentFragment()](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/createDocumentFragment)

创建一个新的空白文档片段（`DocumentFragment`）：可以在其中添加 `DOM` 节点，在屏幕外把子树构建好，最后一次性挂到页面上 —— 这是最常用的“批量插入”手段。

- 语法

  ```js
  const fragment = document.createDocumentFragment() // 等价于 new DocumentFragment()
  ```

- 描述

  `DocumentFragment` 是 `DOM` 节点对象（`nodeType` 为 `11`），但**不属于主 `DOM` 树**。通常的用法是：创建片段 → 把元素附加到片段 → 把片段附加到 `DOM` 树；真正进入 `DOM` 树的是它的**所有子节点**，片段自身会被子节点替代。

  **因为片段存在于内存、不在 `DOM` 树中，往片段里追加子元素不会引起页面回流（不做元素位置和几何上的计算）**，所以用它批量插入通常性能更好；当然最终那次插入仍会产生一次布局（同一任务内的多次写入本来也会被浏览器合并，见上文“为什么‘读’也会引起回流”）。

### 使用场景：一次性插入 10 个节点

```html
<ul id="ul"></ul>
```

```js
const ul = document.getElementById('ul')
const fragment = document.createDocumentFragment()

for (let i = 0; i < 10; i++) {
  const li = document.createElement('li')
  li.textContent = i
  fragment.appendChild(li)
}

ul.appendChild(fragment) // 子节点先在内存里拼好，挂到页面只发生一次 DOM 变更
```

### 与 `createElement` 的关系

| 方法 | 描述 |
| --- | --- |
| `document.createElement(tagName)` | 创建标签名为 `tagName` 的节点 |
| `document.createDocumentFragment()` | 创建文档片段节点 |

两者都是“创建节点”，区别在 `nodeType` 和能不能直接承载 HTML。

#### `nodeType` 不同

```js
const el = document.createElement('div')
console.log(el.nodeType) // 1，元素节点

const fragment = document.createDocumentFragment()
console.log(fragment.nodeType) // 11，文档片段节点（2 是属性节点）
```

#### `innerHTML` 不同

`createElement` 创建的元素可以直接用 `innerHTML` 添加子元素；`createDocumentFragment` 创建的片段**没有** `innerHTML`（它定义在 `Element` 上），赋值只会变成一个普通自有属性，不会生成子节点：

```js
const el = document.createElement('div')
el.innerHTML = '<h1>hello world</h1>'
console.log('el:', el) // <div><h1>hello world</h1></div>
console.log('el.childNodes.length:', el.childNodes.length) // 1

const fragment = document.createDocumentFragment()
fragment.innerHTML = '<h1>hello world</h1>'
console.log('fragment:', fragment) // #document-fragment（仍是空的）
console.log('fragment.innerHTML:', fragment.innerHTML) // '<h1>hello world</h1>'，只是字符串
console.log('fragment.childNodes.length:', fragment.childNodes.length) // 0
```

要往片段里塞 HTML 字符串，可以用 `new Range().createContextualFragment(html)`（直接得到片段），或用 `<template>` 解析后取 `content`；`insertAdjacentHTML()` 只挂在元素上，片段没有这个方法。

### 什么时候还需要自己建片段

- 如果只是插入一批已经创建好的节点，`append(a, b, c)` 一次就能完成，不必特意建片段（它内部同样会先合成一个片段再整体插入）；片段更适合“先离线构建、再整体挂载”，或需要把一组节点作为整体传递的场景。注意 `append('字符串')` 生成的是**纯文本**，不会解析 `HTML`。
