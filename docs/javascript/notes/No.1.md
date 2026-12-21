# Note 1

<va-back-top />

## 数组去重

```js
const arr = [1, 2, 3, 4, 5, 2, 5, 6, 7, 8, 3, 9]
console.log('使用set除重:', [...new Set(arr)])
const res = arr.filter((item, index) => arr.indexOf(item) === index)
console.log('filter去重:', res)
function removingDuplicate (arr) {
  const len = arr.length
  let i = 0
  const res = []
  while (i < len) {
    if (!res.includes(arr[i])) {
      res.push(arr[i])
    }
    i++
  }
  return res
}
console.log('removingDuplicate:', removingDuplicate(arr))
```

## 监听滚动条变化

```js
// 节流：delay 窗口内只执行第一次（窗口内的后续调用直接丢弃，不做尾调用）
export function throttle(fn: Function, delay: number = 300): Function {
  let valid = true // 当前是否处于可执行窗口
  return function (...args: any[]) {
    if (!valid) return false // 处于节流窗口内，直接忽略本次调用
    fn(...args) // 执行原函数
    valid = false // 关闭窗口，delay 后重新开启
    setTimeout(() => {
      valid = true
    }, delay)
  }
}
function showTop () {
  var scrollTop = document.body.scrollTop || document.documentElement.scrollTop
  console.log('滚动条位置：' + scrollTop)
}
window.onscroll = throttle(showTop, 300)
```

## 复制文本到剪切板

```html
<p id="text">待复制文本</p>
<a @click="onCopy">{{ copyText }}</a>
```

```js
import { ref } from 'vue'
const copyText = ref('copy')
function onCopy () {
  const text = document.getElementById('text')
  navigator.clipboard.writeText(text.innerText || '').then(() => {
    /* clipboard successfully set */
    copyText.value = 'Copied'
  }, (err) => {
    /* clipboard write failed */
    copyText.value = err
  })
}
```

[Clipboard API](https://developer.mozilla.org/zh-CN/docs/Web/API/Clipboard_API)

剪贴板 `Clipboard API` 提供了响应剪贴板命令（剪切、复制和粘贴）与异步读写系统剪贴板的能力。从权限 Permissions API 获取权限之后，才能访问剪贴板内容；如果用户没有授予权限，则不允许读取或更改剪贴板内容。

- 访问剪贴板

  除了在实例化中创建一个 Clipboard 对象，你还可以使用全局的 `Navigator.clipboard` 来访问系统剪贴板。

- `read()`

  从剪贴板读取数据（比如图片），返回一个 Promise 对象。在检索到数据后，promise 将兑现一个 `ClipboardItem` 对象的数组来提供剪切板数据。
- `Clipboard.readText()`

  从操作系统读取文本；返回一个 Promise，在从剪切板中检索到文本后，promise 将兑现一个包含剪切板文本数据的 DOMString。<br>
  解析系统剪贴板的文本内容返回一个Promise 。

  ```js
  // 粘贴（读取剪贴板）
  // 检索剪贴板的文本内容，并将返回的文本插入元素的内容中
  navigator.clipboard.readText().then(
    clipText => document.querySelector('.editor').innerText += clipText
  )
  ```

  上述代码提取了剪贴板的文本并将其附在 class 为 editor 的第一个元素后面。因为当剪贴板中不是文本时， readText() (and read(), for that matter) 会返回一个空字符串，所以这段代码是安全的。

- `write()`

  写入任意数据至操作系统剪贴板。这是一个异步操作，在操作完成后，返回的 promise 的将被兑现。<br>
  写入图片等任意的数据到剪贴板。这个方法可以用于实现剪切和复制的功能。

  ```js
  // 这个例子展示了如何将当前剪贴板的内容替换为给定的内容。
  function setClipboard(text) {
    // write() 只接受 ClipboardItem 数组，不能直接传 DataTransfer
    const item = new ClipboardItem({
      'text/plain': new Blob([text], { type: 'text/plain' })
    })

    navigator.clipboard.write([item]).then(() => {
        /* success */
      }, () => {
        /* failure */
      })
  }
  ```

- `Clipboard.writeText()`

  写入文本至操作系统剪贴板。返回一个 Promise，在文本被完全写入剪切板后，返回的 promise 将被兑现。<br>
  可以写入特定字符串到操作系统的剪切板

  ```js
  // 复制（写入剪贴板）
  // 此示例将剪贴板的内容设置为字符串“<empty clipboard>”
  navigator.clipboard.writeText('<empty clipboard>').then(() => {
      /* clipboard successfully set */
    }, () => {
      /* clipboard write failed */
    })
  ```

## `<video>` 标签相关事件

```js
const video = document.getElementById('veo')
video.addEventListener('pause', () => { // 播放暂停时触发，视频播放完时也会触发
  this.vplay = true
  var current = Math.floor(video.currentTime) // 播放暂停时获取已播放时长并向下取整
  console.log('播放暂停时的已播放时长:', current)
})
video.addEventListener('playing', () => { // 开始播放时触发，包括暂停重新播放，快进到某个时间点开始播放
  this.vplay = false
  var current = Math.floor(video.currentTime) // 开始播放时获取已播放时长并向下取整
  console.log('开始播放时的已播放时长:', current)
})
video.addEventListener('timeupdate', () => { // 播放时触发，即与视频播放同步触发，播放时大约1s内触发4次
  var current = Math.floor(video.currentTime) // 播放时获取已播放时长并向下取整
  console.log('播放时的已播放时长:', current)
})
video.addEventListener('ended', () => { // 播放完成时触发
  var current = Math.floor(video.currentTime) // 播放完成时获取已播放时长并向下取整
  console.log('播放完成时的已播放时长:', current)
})
console.log('视频时长:', video.duration)
// 设置视频的播放开始时间点，单位 s
video.currentTime = 10
video.play() // 播放
video.pause() // 暂停
```

## 字母和ASCII码转换

- ASCII码转字符

```js
String.fromCharCode(65) // 'A'
String.fromCharCode(97) // 'a'
```

- 字符转ASCII码

```js
var str1 = 'A'
str1.charCodeAt() // 65
var str2 = 'a'
str2.charCodeAt() // 97
```

- ASCII表

![Alt text](image.png)

## [scrollIntoView()](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/scrollIntoView) 将指定元素滚动到可视区域

*`Element` 接口的 `scrollIntoView()` 方法会滚动元素的父容器，使被调用 `scrollIntoView()` 的元素对用户可见。*

### 语法

```js
scrollIntoView()
scrollIntoView(alignToTop)
scrollIntoView(scrollIntoViewOptions)
```

### 参数

- `alignToTop` <va-tag :bordered="false" color="cyan">可选</va-tag> 一个布尔值：
  - `true`，元素的*顶端将和其所在滚动区的可视区域的顶端对齐*。相应的 `scrollIntoViewOptions: {block: 'start', inline: 'nearest'}` 这是这个参数的*默认值*。
  - `false`，元素的*底端将和其所在滚动区的可视区域的底端对齐*。相应的 `scrollIntoViewOptions: {block: 'end', inline: 'nearest'}`。

- `scrollIntoViewOptions` <va-tag :bordered="false" color="cyan">可选</va-tag> 一个包含下列属性的对象：
  - `behavior` <va-tag :bordered="false" color="cyan">可选</va-tag>
    定义滚动是立即的还是平滑的动画。该选项是一个字符串，必须采用以下值之一：
    - `smooth`：滚动应该是*平滑的动画*。
    - `instant`：滚动应该通过*一次跳跃立刻发生*。
    - `auto`：滚动行为由 `scroll-behavior` 的计算值决定。
  - `block` <va-tag :bordered="false" color="cyan">可选</va-tag>
    定义*垂直方向的对齐*，start、center、end 或 nearest 之一。默认为 `start`。
  - `inline` <va-tag :bordered="false" color="cyan">可选</va-tag>
    定义*水平方向的对齐*，start、center、end 或 nearest 之一。默认为 `nearest`。

### 返回值

无（undefined）

### 示例

```js
const element = document.getElementById('box')

element.scrollIntoView()
element.scrollIntoView(false)
element.scrollIntoView({ block: 'end' })
element.scrollIntoView({ behavior: 'smooth', block: 'end', inline: 'nearest' })
```

### 场景1：将 id 为 content 的元素，滚动到可视窗口

```html
<a @click="onScroll"></a>
```

```js
onScroll () {
  const el = document.getElementById('content')
  el.scrollIntoView()
}
```

### 场景2：滚动到指定锚点

```html
<!-- (必须用id选择器) -->
<a href="#content"></a>
```

### 场景3：进入页面后，将指定元素显示在视口中

```html
<div id="content"></div>
```

```js
goTop () {
  const el = document.getElementById('content')
  el.scrollIntoView()
}
```

## 原生js相关BOM和DOM操作

- 获取DOM元素

```html
<input
  id="upload"
  class="upload"
  name="upload"
  ref="upload"
  type="file"
  accept="image/*" />
```

`getElementBy...` 获取DOM元素：

```js
const el = document.getElementById('upload') // 返回DOM对象
const els = document.getElementsByClassName('upload') // 返回 HTMLCollection（类数组，实时更新）
const divs = document.getElementsByTagName('div') // 返回 HTMLCollection（类数组，实时更新）
const named = document.getElementsByName('upload') // 返回 NodeList（类数组，实时更新）
console.log('upload:', this.$refs.upload) // vue的ref模板引用获取DOM元素
```

`querySelector` 使用 `CSS选择符` 获取DOM元素

```js
var upType = document.querySelector('input[type="file"]')
var upName = document.querySelector('input[name="upload"]')
var upId = document.querySelector('#upload')
var upClass = document.querySelector('.upload')
```

- 设置DOM元素的样式style

```html
<img id="animate" ref="animateRef" class="u-img-5"/>
```

```js
// 使用ref修改特定元素的样式：
this.$refs.animateRef.style.top = 0
this.$refs.animateRef.style.opacity = 1
// 等价于使用原生JS修改：
const el = document.getElementById('animate')
el.style.top = 0
el.style.opacity = 1
```

- 获取 DOM 元素相对视口的尺寸和位置（不含滚动条）

[`Element.getBoundingClientRect()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/getBoundingClientRect) 返回一个 `DOMRect` 对象，坐标原点在**视口左上角**，单位是像素（可能带小数）：

```js{3,6,8,10,12,14,16}
const el = document.getElementById('animate')
// 先缓存结果：每次调用都会强制浏览器重新布局，不要重复调用
const rect = el.getBoundingClientRect()

// 上边缘到视口顶部的距离，滚动时实时变化；元素在视口上方时为负
console.log('top:', rect.top)
// 下边缘到视口顶部的距离（注意不是到视口底部）
console.log('bottom:', rect.bottom)
// 左边缘到视口左侧的距离
console.log('left:', rect.left)
// 右边缘到视口左侧的距离（注意不是到视口右侧）
console.log('right:', rect.right)
// 宽高分别等于 right - left、bottom - top
console.log('width:', rect.width, 'height:', rect.height)
// x、y 分别是 left、top 的别名，即矩形左上角在视口中的坐标
console.log('x:', rect.x, 'y:', rect.y)
```

几个容易踩的点：

- 坐标随滚动变化，要拿相对**文档**的位置需自己换算：`rect.top + window.scrollY`
- 元素为 `display: none`（未渲染）时，所有值都是 `0`
- 返回的是**变换后**的视觉位置，会包含 `transform` 的影响
- 尺寸同理：元素 `scale(2)` 时 `rect.width` 是布局宽度的 2 倍，`scale(0)` 时全为 `0`，所以在入场/缩放动画期间测量会拿到“错误”的值
- 要拿**不受 `transform` 影响**的布局尺寸，改用这几个（`transform` 只影响绘制，不改变布局盒）：`offsetWidth` / `offsetHeight`（含边框与滚动条）、`clientWidth` / `clientHeight`（含 padding，不含边框与滚动条）、`scrollWidth` / `scrollHeight`（含溢出内容）；都不含 `margin`，且四舍五入为**整数**
- 需要亚像素精度、还要监听变化时用 `ResizeObserver`（`observe` 时会立即回调一次，可直接当“测一次”用）：

```js
const ro = new ResizeObserver(([entry]) => {
  // 老版本 Safari 的 borderBoxSize 是单个对象而非数组；contentRect 是内容盒，语义略有差异
  const width = entry.borderBoxSize?.[0]?.inlineSize ?? entry.contentRect.width
  console.log('布局宽度:', width)
})
ro.observe(el)
```

- 以上只对 `transform` 类动画有效：如果动画的是 `width` / `height` / `padding`，这些值同样会跟着变，此时要读目标值（CSS 变量、`transitionend` 之后的终值），或者测量**没加动画的父元素**
- 单边精确值也能用 `getComputedStyle(el).width`（同样不含 `transform`），但 `box-sizing` 不同含义不同，`display: inline` 时返回 `auto`
- 和 `offsetTop` / `offsetLeft` 不同：后者相对**定位祖先**（`offsetParent`），不随滚动变化

![getBoundingClientRect 各边缘与视口的对应关系](image-1.png)

- [`window`](https://developer.mozilla.org/zh-CN/docs/Web/API/Window) 对象表示一个包含 DOM 文档的窗口，其 document 属性指向窗口中载入的 DOM 文档

```js{2,4,6,8,13,18}
// 浏览器窗口可视区域的高度
window.innerHeight
// 浏览器窗口可视区域的宽度
window.innerWidth
// 获取/设置当前页面地址（URL）或把浏览器重定向到新页面
window.location
// 打开一个新的页面
window.open()
/*
  window.scrollX的别名，
  页面的水平滚动距离，即浏览器窗口左边界离页面左端的距离（页面水平滚动的距离）
*/
window.pageXOffset
/*
  window.scrollY的别名，
  页面的垂直滚动距离，即浏览器窗口上边界离页面顶端的距离（页面垂直滚动的距离）
*/
window.pageYOffset
```

- 判断一个元素是否在浏览器视口中：

```html
<div id="slider" ref="slider"></div>
```

```js
isInViewport () {
  const el = this.$refs.slider
  const rect = el.getBoundingClientRect()
  const viewWidth = window.innerWidth || document.documentElement.clientWidth
  const viewHeight = window.innerHeight || document.documentElement.clientHeight
  if (rect.right < 0 || rect.bottom < 0 || rect.left > viewWidth || rect.top > viewHeight) {
    return false
  }
  return true
}
```

- 用 `IntersectionObserver` 实现更省性能，但它同样基于**变换后**的矩形：`scale(0)` 的元素会被判定为不可见
