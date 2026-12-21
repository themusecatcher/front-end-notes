# Note 2

<va-back-top />

## 向指定元素添加事件句柄（监听事件）[`EventTarget.addEventListener()`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener)

该方法将指定的监听器注册到 `EventTarget` 上，当该对象触发指定的事件时，指定的回调函数就会被执行。事件目标可以是一个文档上的元素 `Element`、`Document` 和 `Window`，也可以是任何支持事件的对象（比如 `XMLHttpRequest`）。

::: tip 备注
推荐使用 `addEventListener()` 来注册一个事件监听器，理由如下：

- 它允许为一个事件添加多个监听器。特别是对库、`JavaScript` 模块和其他需要兼容第三方库/插件的代码来说，这一功能很有用。
- 相比于 `onXYZ` 属性绑定来说，它提供了一种更精细的手段来控制 `listener` 的触发阶段。（即可以选择捕获或者冒泡）。
- 它对任何事件都有效，而不仅仅是 `HTML` 或 `SVG` 元素。
:::

`addEventListener()` 的工作原理是将实现 `EventListener` 的函数或对象添加到调用它的 `EventTarget` 上的指定事件类型的事件侦听器列表中。如果要绑定的函数或对象已经被添加到列表中，该函数或对象不会被再次添加。

::: tip 备注
如果先前向事件侦听器列表中添加过一个匿名函数，并且在之后的代码中调用 `addEventListener` 来添加一个功能完全相同的匿名函数，那么之后的这个匿名函数也会被添加到列表中。

实际上，即使使用完全相同的代码来定义一个匿名函数，这两个函数仍然存在区别，在循环中也是如此。在使用该方法的情况下，匿名函数的重复定义会带来许多麻烦，详见下文中的内存问题一节。
:::

当一个 `EventListener` 在 `EventTarget` 正在处理事件的时候被注册到 `EventTarget` 上，它不会被立即触发，但可能在事件流后面的事件触发阶段被触发，例如可能在捕获阶段添加，然后在冒泡阶段被触发。

- 语法：

```js
addEventListener(type, listener)
addEventListener(type, listener, options)
addEventListener(type, listener, useCapture)
```

- 参数：
  - `type`：表示监听事件类型的**大小写敏感**的字符串。
  - `listener`：当所监听的事件类型触发时，会接收到一个事件通知（实现了 `Event` 接口的对象）对象。`listener` 必须是一个实现了 `EventListener` 接口的对象，或者是一个函数。有关回调本身的详细信息，请参阅事件监听回调
  - `options` <va-tag :bordered="false" color="cyan">可选</va-tag>
    一个指定有关 `listener` 属性的可选参数对象。可用的选项如下：
    - `capture` <va-tag :bordered="false" color="cyan">可选</va-tag>

      一个布尔值，表示 `listener` 会在该类型的事件捕获阶段传播到该 `EventTarget` 时触发。
    - `once` <va-tag :bordered="false" color="cyan">可选</va-tag>

      一个布尔值，表示 `listener` 在添加之后最多只调用一次。如果为 `true`，`listener` 会在其被调用之后自动移除。
    - `passive` <va-tag :bordered="false" color="cyan">可选</va-tag>

      一个布尔值，设置为 `true` 时，表示 `listener` 永远不会调用 `preventDefault()`。如果 `listener` 仍然调用了这个函数，客户端将会忽略它并抛出一个控制台警告。查看[使用 `passive` 改善滚屏性能](#使用-passive-改善滚屏性能)以了解更多。
    - `signal` <va-tag :bordered="false" color="cyan">可选</va-tag>

      [`AbortSignal`](https://developer.mozilla.org/zh-CN/docs/Web/API/AbortSignal)，该 `AbortSignal` 的 `abort()` 方法被调用时，监听器会被移除。
  - `useCapture` <va-tag :bordered="false" color="cyan">可选</va-tag>
  
    一个布尔值，表示在 `DOM` 树中注册了 `listener` 的元素，是否要先于它下面的 `EventTarget` 调用该 `listener`。当 `useCapture`（设为 `true`）时，沿着 `DOM` 树向上冒泡的事件不会触发 `listener`。当一个元素嵌套了另一个元素，并且两个元素都对同一事件注册了一个处理函数时，所发生的事件冒泡和事件捕获是两种不同的事件传播方式。事件传播模式决定了元素以哪个顺序接收事件。进一步的解释可以查看 `DOM Level 3` 事件及 `JavaScript` 事件顺序文档。如果没有指定，`useCapture` 默认为 `false`。

`document.addEventListener()` 方法用于向文档添加事件句柄。

### passive 用法示例

> 将 `passive` 设为 `true` 可以启用性能优化，并可大幅改善应用性能，正如下面这个例子：

```js
/* 检测浏览器是否支持该特性 */
let passiveIfSupported = false

try {
  window.addEventListener(
    "test",
    null,
    Object.defineProperty({}, "passive", {
      get() {
        passiveIfSupported = { passive: true }
      }
    })
  )
} catch (err) {}

window.addEventListener(
  "scroll",
  (event) => {
    /* do something */
    // 不能使用 event.preventDefault()
  },
  passiveIfSupported
)
```

::: tip 注
以上是 MDN 的示例，`scroll` 只用来演示 `passive` 选项的写法，并不代表它是最合适的使用对象：`scroll` 事件本身不可取消（`event.cancelable === false`），浏览器滚动时不会等待它，因此给它加 `passive` 没有性能收益。真正受益的是 `touchstart`、`touchmove`、`wheel` 这类**可取消**的输入事件。
:::

### `option` 支持的安全检测

<br/>

在旧版本的 `DOM` 的规定中，`addEventListener()` 的第三个参数是一个布尔值，表示是否在捕获阶段调用事件处理程序。随着时间的推移，很明显需要更多的选项。与其在方法之中添加更多参数（传递可选值将会变得异常复杂），倒不如把第三个参数改为一个包含了各种属性的对象，这些属性的值用来被配置删除事件侦听器的过程。

因为旧版本的浏览器（以及一些相对不算古老的）仍然假定第三个参数是布尔值，你需要编写一些代码来有效地处理这种情况。你可以对每一个你感兴趣的 `options` 值进行特性检测。

如果你想检测 `passive` 值，可以参考下面这个例子：

```js
let passiveSupported = false

try {
  const options = {
    get passive() {
      // 该函数会在浏览器尝试访问 passive 值时被调用。
      passiveSupported = true
      return false
    },
  }

  window.addEventListener("test", null, options)
  window.removeEventListener("test", null, options)
} catch (err) {
  passiveSupported = false
}
```

### 示例：添加可被移除的监听器

> 添加一个可被移除的监听器

这个例子用来展示如何使用 `addEventListenter()` 添加一个可被 `AbortSignal` 移除的侦听器。

```html
<table id="outside">
  <tr>
    <td id="t1">one</td>
  </tr>
  <tr>
    <td id="t2">two</td>
  </tr>
</table>
```

```js
// 为 table 添加可被移除的事件监听器
const controller = new AbortController()
const el = document.getElementById("outside")
el.addEventListener("click", modifyText, { signal: controller.signal })

// 改变 t2 内容的函数
function modifyText() {
  const t2 = document.getElementById("t2")
  if (t2.firstChild.nodeValue === "three") {
    t2.firstChild.nodeValue = "two"
  } else {
    t2.firstChild.nodeValue = "three"
    controller.abort() // 当值变为 "three" 后，移除监听器
  }
}
```

::: tip 提示
可以使用 [document.removeEventListener()](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/removeEventListener) 方法来移除 `addEventListener()` 方法添加的事件句柄。
:::

::: tip 提示
使用 `element.addEventListener()` 方法为指定元素添加事件句柄。
:::

```js
// 禁用 H5 页面的下拉刷新
document.body.addEventListener('touchmove', this.touchMove, { passive: false })
touchMove (e) {
  e.preventDefault()
  // 自动清理自己，避免内存泄漏
  this.$once('hook:beforeDestroy', () => {
    // 注册在 document.body 上，移除时也必须指定同一个目标
    document.body.removeEventListener('touchmove', this.touchMove)
  })
}
```

**事件冒泡和事件捕获分别由微软和网景公司提出，这两个概念都是为了解决页面中事件流（事件发生顺序）的问题。**

```html
<div id="parent">
  <p id="child">Click me!</p>
</div>
```

如果子元素 `p` 和父元素 `div` 都有一个 `click` 的处理函数，那么哪一个函数会首先被触发呢？

为了解决这个问题微软和网景提出了两种几乎完全相反的概念，微软提出了名为事件冒泡(`event bubbling`)的事件流，网景提出另一种事件流名为事件捕获(`event capturing`)。

- 事件冒泡可以理解为把一颗石头投入水中，泡泡会一直从水底冒出水面。也就是说，事件会从最内层的元素开始发生，一直向上传播，直到 `document` 对象。因此上面的例子在事件冒泡的概念下发生click事件的顺序应该是：`p -> div -> body -> html -> document`
- 事件捕获与事件冒泡相反，事件会从最外层开始发生，直到最内层的元素。上面的例子在事件捕获的概念下发生 `click` 事件的顺序应该是：`document -> html -> body -> div -> p`

::: tip 注
对于事件代理来说，在事件捕获或者事件冒泡阶段处理并没有明显的优劣之分，但是由于事件冒泡的事件流模型被所有主流的浏览器兼容，从兼容性角度来说还是建议大家使用事件冒泡模型。
:::

**事件传播和默认行为是两件独立的事，分开控制：**

- `event.stopPropagation()`：只阻止事件继续向上传播（父级监听器收不到），不阻止同一元素上已注册的其他监听器，也不影响默认行为。`event.stopImmediatePropagation()` 连同一元素上后注册的监听器一起拦掉。

```js
const el = document.getElementById('child')
el.onclick = function (event) {
  event.stopPropagation() // 父级 div 的 click 监听器不再触发
}
```

- `event.preventDefault()`：只阻止**默认行为**（链接跳转、表单提交、勾选复选框、选中文字），**不阻止冒泡**，其他监听器照常执行。

- `return false`：只在 `DOM0` 写法（`el.onclick = fn`、`onclick="return false"`）中等价于 `preventDefault()`，同样不阻止冒泡；`addEventListener` 里返回值会被直接丢弃，写了也没用。只有 `jQuery` 的 `return false` 才同时包含 `stopPropagation()`。

- `event.target === event.currentTarget`：这不是阻止冒泡，而是**判断事件是否发生在自己身上**——`target` 是事件源，`currentTarget` 是绑定监听的元素，子元素冒泡上来时两者不相等。所以它只用来“只响应自身点击”，**冒泡照旧**，上层监听器照样触发。事件委托里要过滤具体子元素，应该用 `event.target.closest(selector)`。

```js
// 只有点击遮罩本身才关闭，点击弹窗内容（冒泡到遮罩）不关闭
mask.onclick = function (event) {
  if (event.target === event.currentTarget) close()
}
```

| 写法 | 阻止传播 | 阻止默认行为 | 同元素其他监听器 |
| --- | --- | --- | --- |
| `stopPropagation()` | 是 | 否 | 继续执行 |
| `stopImmediatePropagation()` | 是 | 否 | 被阻止 |
| `preventDefault()` | 否 | 是 | 继续执行 |
| `return false`（`DOM0`） | 否 | 是 | 继续执行 |
| `return false`（`addEventListener`） | 否 | 否（返回值被忽略） | 继续执行 |

“阻止默认事件”是习惯叫法，实际阻止的是**默认行为**，事件本身仍会触发、仍会冒泡；在 `passive: true` 的监听器里调用 `preventDefault()` 会被忽略（见下文）。

## 移除事件监听器 [EventTarget.removeEventListener()](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/removeEventListener)

`EventTarget` 的 `removeEventListener()` 方法可以删除使用 `EventTarget.addEventListener()` 方法添加的事件。可以使用事件类型，事件侦听器函数本身，以及可能影响匹配过程的各种可选择的选项的组合来标识要删除的事件侦听器。参见下文的匹配要删除的事件监听器。

调用 `removeEventListener()` 时，若传入的参数不能用于确定当前注册过的任何一个事件监听器，该函数不会起任何作用。

如果一个 `EventTarget` 上的事件监听器在另一监听器处理该事件时被移除，那么它将不能被事件触发。不过，它可以被重新绑定。

::: warning 警告
如果同一个事件监听器分别为“事件捕获（`capture` 为 `true`）”和“事件冒泡（`capture` 为 `false`）”注册了一次，这两个版本的监听器需要分别移除。移除捕获监听器不会影响非捕获版本的相同监听器，反之亦然。
:::

### 语法

```js
removeEventListener(type, listener)
removeEventListener(type, listener, options)
removeEventListener(type, listener, useCapture)
```

### 参数

- `type`：一个字符串，表示需要移除的事件类型。
- `listener`：需要从目标事件移除的事件监听器函数。
- `options` <va-tag :bordered="false" color="cyan">可选</va-tag>：一个指定事件侦听器特征的可选对象。可选项有：
  - `capture`: 一个布尔值，指定需要移除的事件监听器函数是否为捕获监听器。如果未指定此参数，默认值为 `false`。
- `capture`: <va-tag :bordered="false" color="cyan">可选</va-tag>：一个布尔值，指定需要移除的事件监听器函数是否为捕获监听器。如果未指定此参数，默认值为 `false`。

### 示例：按条件移除监听器

```js
const body = document.querySelector('body')
const clickTarget = document.getElementById('click-target')
const mouseOverTarget = document.getElementById('mouse-over-target')

let toggle = false
function makeBackgroundYellow() {
  body.style.backgroundColor = toggle ? 'white' : 'yellow'

  toggle = !toggle
}

clickTarget.addEventListener('click', makeBackgroundYellow, false)

mouseOverTarget.addEventListener('mouseover', () => {
  clickTarget.removeEventListener('click', makeBackgroundYellow, false)
})
```

## 使用 passive 改善滚屏性能

将 `addEventListener` 的 `passive` 选项设为 `true`，核心原理是：**监听器提前声明“绝不调用 `event.preventDefault()`”，浏览器就不必等 `JavaScript` 表态，可以立刻开始滚动。** 它解除的是主线程对滚动的“否决权”。

### 🔧 为什么滚动会被 `JavaScript` 拖住

`touchstart`、`touchmove`、`wheel` 都是 **可取消 (cancelable)** 的输入事件——“要不要滚动”取决于监听器是否调用 `preventDefault()`，所以浏览器只能：先把事件派发给主线程上的监听器，等 `JavaScript` 执行完看它是否取消，再决定是否滚动。

而主线程同时还在跑业务代码、样式计算、布局、绘制，它一忙（长任务），事件派发就要排队，滚动起步被一起推迟，用户感知就是“卡、不跟手”。滚动本身由合成线程执行，但只要还可能等主线程给结论，这段等待就省不掉。

`{ passive: true }` 提前把“不会取消”的结论告诉浏览器，浏览器就能跳过中间这段等待，直接开始滚动。注意监听器**仍然在主线程执行**——`passive` 减少的不是 `JavaScript` 的工作量，而是滚动对 `JavaScript` 结论的等待：监听器里有强制同步布局之类的重活，掉帧依旧存在，只是“能不能滚”不再被主线程卡住。

### 📈 带来的性能收益

1. **消除滚动起步延迟**：移动端 `touchmove` 和桌面 `wheel` 最受益，主线程繁忙时滚动也能及时响应（提升幅度取决于页面与设备，没有固定倍数）。
2. **主线程繁忙不再连带滚动卡死**：滚动交给合成线程，即使主线程在跑长任务，触摸/滚轮操作也能尽量跟手。

另外两点需要注意：`scroll`、`resize` 本身不可取消（`event.cancelable === false`），加 `passive` 没有收益；反过来，Chrome 56 起把根目标（`window`/`document`/`document.body`）上的 `touchstart`、`touchmove` 默认设为 `passive: true`（Safari、Firefox 后续跟进），Chrome 73 起 `wheel`、`mousewheel` 也同样默认——**这条默认值只作用于注册在根目标上的监听器，普通元素上默认仍是 `passive: false`**。在这类默认被动化的监听器里调用 `preventDefault()` 不会报错，但会被忽略并给出警告。

### 💡 实践建议与代码示例

- **何时使用 `passive: true`**
  - 所有**不需要阻止默认滚动**的 `touchstart`、`touchmove`、`wheel` 事件监听器。
  - 主要用于**滚动性能优化**、**触摸手势分析**（如记录轨迹）等场景。

- **何时必须使用 `passive: false`**
  - 当你**确实需要**调用 `event.preventDefault()` 时，例如实现一个**自定义的全屏横向画板**（需要阻止页面纵向滚动）。
  - 绑定在 `window`/`document`/`document.body` 上的 `touchstart`、`touchmove`、`wheel` 默认就是 `passive: true`，这类监听器想阻止默认行为，**必须显式写 `{ passive: false }`**，否则 `preventDefault()` 会被忽略。

- **代码示例**

  ```js
  // ✅ 优化：用于改善滚动性能的监听器，无需阻止滚动
  element.addEventListener('touchmove', handleTouchMove, { passive: true })

  // ❗ 注意：需要阻止滚动的监听器，必须明确声明
  element.addEventListener('touchmove', function(e) {
      e.preventDefault() // 阻止滚动，实现自定义拖拽
      // ... 自定义逻辑
  }, { passive: false }) // 必须显式设置为 false

  // ⚠️ 警告：根目标上的监听器默认就是 passive: true，不声明就阻止不了默认行为
  document.body.addEventListener('touchmove', function(e) {
      e.preventDefault() // 不生效，控制台提示：Unable to preventDefault inside passive event listener
  })
  ```

总结来说，`passive: true` 是前端性能优化中一个“低投入、高回报”的典范。它通过解除滚动对 `JavaScript` 结论的同步等待，显著降低了连续输入事件的响应延迟，是构建流畅滚动体验的关键技术之一。

## 与 requestAnimationFrame 结合优化滚动渲染

将 `requestAnimationFrame`（简称 **rAF**）与滚动渲染相结合，是解决滚动卡顿、实现“如丝般顺滑”`60FPS`体验的核心技术。其根本原理是：**将由滚动事件驱动的、不可预测的高频JS计算，强制对齐到浏览器下一次绘制之前执行，实现“计算”与“渲染”的同步，从而避免掉帧。**

### 🎯 核心问题：滚动事件的“失控”

<br/>

在不使用 `rAF` 时，典型的滚动渲染流程存在严重问题：

```js
element.addEventListener('scroll', () => {
    // 1. 在这里直接计算样式或布局（可能触发强制同步布局/重排）
    // 2. 紧接着操作DOM，修改样式
})
```

**风险**：持续滚动时 `scroll` 大约每帧触发一次，若每次都在回调里直接算样式、写 `DOM`，等于每帧都要重算一遍；而回调里**先读布局属性、再写样式**并反复交替时，每次读都会强制浏览器立刻重算布局（**布局抖动**），主线程时间被拉长，超出帧预算就掉帧。

### ✨ rAF 的解决方案：与浏览器渲染周期锁步

<br/>

`rAF` 的设计是浏览器提供的“信号”，它会在**下一次屏幕重绘（通常每`16.7ms`(60fps)一次）之前**调用你传入的回调函数，这是渲染前进行视觉变更的理想时机。以滚动为例，一帧内各步骤的顺序大致是：**派发 `scroll` 事件 → 执行 `rAF` 回调 → 样式计算 → 布局 → 绘制 → 合成**。所以在 `scroll` 里注册的 `rAF` 会在同一帧的布局、绘制之前执行，不会“晚一帧”。

### 💡 关键实现模式

<br/>

以下是如何在实践中应用这一原理的几种模式：

**1. 基础模式：合并到帧 + rAF**<br/>
这是最常用、最有效的组合。`rAF` 本身不节流，节流效果来自 `ticking` 标记，**确保滚动处理函数每帧最多执行一次**。它按屏幕刷新率触发（60Hz 约 16.7ms，120Hz 约 8.3ms），不是定时器，需要“至少间隔 N 毫秒”时不能拿它替代 `_.throttle`。

```js
let ticking = false // 标记本帧已排队，避免重复注册 rAF

element.addEventListener('scroll', () => {
  if (!ticking) {
    ticking = true
    requestAnimationFrame(() => {
      // 在这里安全地进行DOM读取和写入
      updateElementPosition() // 你的渲染逻辑
      ticking = false
    })
  }
})
```

注意：回调里若抛异常，`ticking = false` 执行不到，之后滚动会**永久不再更新**（表现为滚动突然没反应），建议把复位放进 `try/finally`。

**2. 合并模式：只保留本帧最后一次**<br/>
连续滚动时，未执行的旧回调会被取消，只有本帧最后一次生效。**这不是防抖**——只要滚动不停止，它每帧仍会执行一次；要“滚动停止后再执行”（如触发加载更多），得用 `setTimeout` + `clearTimeout` 做真正的防抖。

```js
let frameId = null
element.addEventListener('scroll', () => {
  if (frameId) {
    cancelAnimationFrame(frameId) // 取消未执行的更新
  }
  frameId = requestAnimationFrame(() => {
    // 每帧只执行最后一次
    doHeavyWork()
  })
})
```

**3. 典型场景：虚拟滚动 + rAF**<br/>
虚拟滚动真正解决的是**渲染量**（只渲染可视区，未渲染区用等高占位撑出），`rAF` 只是可选的**合并手段**：一帧内多次 `scroll` 只更新一次，且更新发生在本帧布局、绘制之前，不会出现“滚过去了才渲染出来”的滞后空白。反过来要注意：如果滚动位置是 `JS` 同步写入的（例如接管 `wheel` 后手写 `scrollTop`），就不要再把窗口更新推迟到 `rAF`，否则窗口会落后于滚动位置、反而露出空白。

```js
// 结合虚拟滚动的伪代码思路
const virtualScroll = (scrollTop) => {
  if (!ticking) {
    ticking = true
    requestAnimationFrame(() => {
      // 1. 根据 scrollTop 计算新的起止索引
      const { startIndex, endIndex } = calculateRange(scrollTop)
      // 2. 更新DOM（这是最耗时的部分）
      updateVisibleItems(startIndex, endIndex)
      ticking = false
    })
  }
}
```

### ⚠️ 重要的注意事项与陷阱

1. **不要在 rAF 回调中进行耗时操作**：`rAF` 是渲染前的最后机会，如果在此处进行复杂计算（如大型数组排序、复杂布局查询），会直接延迟渲染，**本末倒置**。应将复杂计算提前或移至 `requestIdleCallback` 或 `Web Worker`。
2. **分离“读”和“写”**：即使在 `rAF` 中，也应遵循“**先读取所有需要的布局属性，再统一进行写入**”的最佳实践，避免布局抖动。
3. **配合 CSS `transform` 使用**：对跟随滚动的元素用 `transform: translate3d(x, y, z)` 做位移 —— `transform` 不触发布局，元素进入合成层后这类改动只需要合成；`will-change: transform` 能让浏览器提前分层，但会额外占用内存，不宜挂在大量元素上。

    ```css
    .positioned-element {
      will-change: transform; /* 或直接使用 transform */
    }
    ```

4. **兼容性**：`requestAnimationFrame` 在现代浏览器中已全部支持，不需要 `webkit` 前缀或 `setTimeout` 降级；用 `setTimeout(cb, 16)` 兜底也不会传入帧时间戳，行为并不等价。

### 🚀 进阶：使用 `requestIdleCallback` 处理非关键任务

<br/>

对于虚拟滚动中**非关键**的任务（如预加载不可见区域的数据、记录日志），可以放在 `requestIdleCallback` 中，等浏览器空闲时执行。回调参数 `deadline` 由浏览器传入：`deadline.timeRemaining()` 是本次空闲期剩余的毫秒数，`deadline.didTimeout` 表示是否因 `timeout` 到期被强制执行。

```js
function doWork(deadline) {
  // 有预算就做（didTimeout 为 true 时即使剩余 0 也要执行）
  if (deadline.didTimeout || deadline.timeRemaining() > 0) {
    prefetchData()
    return
  }
  // 这次没分到时间：重新排队，不要把任务直接丢掉
  requestIdleCallback(doWork)
}
requestIdleCallback(doWork)
```

**总结来说**，`rAF` 的价值在于把滚动驱动的计算和 `DOM` 更新对齐到每一帧绘制之前，避免“改了却晚一帧才画出来”的时序错乱；`passive: true` 则让滚动起步不必等 `JavaScript` 结论。前者管“什么时机更新”，后者管“滚动能不能立刻开始”，两者配合才能得到流畅的滚动体验。

## window.location对象

`Location` 接口表示其链接到的对象的位置（`URL`）。所做的修改反映在与之相关的对象上。 `Document` 和 `Window` 接口都有这样一个链接的 `Location`，分别通过 `Document.location` 和 `Window.location` 访问。

| 属性 | 描述 |
| --- | --- |
| `location.href` | 包含整个 `URL` 的一个 [`DOMString`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String) |
| `location.protocol` | 包含 `URL` 对应协议的一个 `DOMString`，最后有一个 `:` |
| `location.host` | 包含了域名的一个 `DOMString`，可能在该串最后带有一个 `:` 并跟上 `URL` 的端口号 |
| `location.hostname` | 包含 `URL` 域名的一个 `DOMString` |
| `location.port` | 包含端口号的一个 `DOMString` |
| `location.pathname` | 包含 `URL` 中路径部分的一个 `DOMString`，开头有一个 `/` |
| `location.search` | 包含 `URL` 参数的一个 `DOMString`，开头有一个 `?` |
| `location.hash` | 包含块标识符的 `DOMString`，开头有一个 `#` |
| `location.username` | 包含 `URL` 中域名前的用户名的一个 `DOMString` |
| `location.password` | 包含 `URL` 域名前的密码的一个 `DOMString` |
| `location.origin`<va-tag :bordered="false" color="cyan">只读</va-tag> | 包含页面来源的域名的标准形式 `DOMString` |

假设当前网页路由：`http://172.16.200.17:8080/agent`

![Alt text](image-2.png)

## `process.env`

[参考文档](http://nodejs.cn/api/process.html#process_process_env)

**process.env 属性返回包含用户环境的对象**

::: warning
`process` 对象是 `global` 对象的属性，是一个全局对象，`NODE_ENV` 不是 `process.env` 对象上原有的属性，它是我们自己添加上去的一个环境变量，用来确定当前所处的开发阶段。一般生产阶段设为 `production`，开发阶段设为`development`，然后在脚本中读取 `process.env.NODE_ENV`
:::

`process.env` 包含着关于系统环境的信息，但是 `process.env` 中并不存在 `NODE_ENV` 这个东西。
`NODE_ENV` 是一个用户自定义的变量，在 `webpack` 中它的用途是判断生产环境或开发环境。
`node` 中的 `process` 对象是一个全局对象，**表示当前的node进程，任何地方都能访问到它，通过这个对象提供的属性和方法，使我们可以对当前运行的程序的进程进行访问和控制。**

```js
console.log(process === global.process) // true
```

常用的一些属性：

- `process.env` `<Object>`：返回包含用户环境的对象。
- `process.platform` `<string>`：返回用于标识编译 Node.js 二进制文件的操作系统平台的字符串。
目前可能的值是：'aix'，'darwin'，'freebsd'，'linux'，'openbsd'，'sunos'，'win32'

```js
import { platform } from 'process'
console.log(`This platform is ${platform}`)
```

如果 `Node.js` 是在安卓操作系统上构建的，则也可能返回值 'android'。 但是，`Node.js` 中的安卓支持是实验的。

- `process.uptime()` `<number>`：返回当前 `Node.js` 进程已经运行的秒数。
返回值包括几分之一秒。 使用`Math.floor()` 获得整秒。
- `process.version` `<string>`：返回包含 `Node.js` 版本字符串。

```js
import { version } from 'process'
console.log(`Version: ${version}`)
```

// Version: v14.8.0
要获取不带 `v` 的版本字符串，则使用 `process.versions.node`。

- `process.versions` `<Object>`：返回对象，其中列出 `Node.js` 的版本字符串及其依赖项。

```js
import { versions } from 'process'
console.log(versions)
```

- 开发环境下的配置文件 `.env.development`：

```bash
NODE_ENV=development
VUE_APP_API_BASE_URL=/api
```

- 生产环境下的配置文件 `.env.production`：

```bash
NODE_ENV=production
VUE_APP_API_BASE_URL=''
```

- 本地开发配置文件 `.env.local`：

```bash
VUE_APP_PROXY=http://10.0.0.42:5507
VUE_APP_PORT=8050
# 自定义全局变量，必须以 VUE_APP 开头
VUE_APP_CHANNEL=1
```

::: tip 注
`.env` 只是社区约定的文件名（`env` = environment，前导点是隐藏文件惯例），真正决定变量能否被前端读到的是**构建工具的前缀**：Vue CLI 用 `VUE_APP_` + `process.env` 读取，Vite 用 `VITE_` + `import.meta.env` 读取，前缀之外的变量不会进入客户端 bundle。另外变量值一律是**字符串**（`"false"` 不等于 `false`），需要自己转换；`NODE_ENV` 一般由 `--mode` 决定，不必写进 `.env`。
:::

```js
// 错：非空字符串都是真值，"false" 也会进 if 分支
if (import.meta.env.VITE_DEBUG) { }

// 对：与字符串显式比较
const isDebug = import.meta.env.VITE_DEBUG === 'true'
```

![Alt text](image-3.png)

## DOM事件对象

```html
<div>
  <p>
    <span></span>
  </p>
</div>
```

| 事件名 | 说明 |
| --- | --- |
| `onmouseenter` | `onmouseenter` 事件在鼠标指针移动到元素上时触发。<br>只有当鼠标指针进入 `div` 元素时触发，内部移动不会再次触发。<br>**提示：该事件通常与 `onmouseleave` 事件一同使用, 在鼠标指针移出元素上时触发。** |
| `onmouseleave` | `onmouseleave` 事件在鼠标移出元素时触发。<br>**提示：该事件通常与 `onmouseenter` 事件一起使用， 该事件在鼠标移动到元素上时触发。** |
| `onmouseover` | `onmouseover` 事件会在鼠标指针移动到指定的元素上时发生。<br>当鼠标指针进入 `div` 元素时会触发，当指针进入子元素上时也会触发(`p` 和 `span`)。 |
| `onmouseout` | `onmouseout` 事件会在鼠标指针移出指定的对象时发生。父元素进入子元素，或者子元素进入父元素都会触发。 |

::: tip 提示
`onmouseenter` 事件类似于 `onmouseover` 事件。 唯一的区别是 `onmouseenter` 事件不支持冒泡 。
提示: `onmouseleave` 事件类似于 `onmouseout` 事件。 唯一的区别是 `onmouseleave` 事件不支持冒泡 。
:::

| 鼠标事件 | 描述 |
| --- | --- |
| onclick | 当用户点击某个对象时调用的事件句柄 |
| oncontextmenu | 在用户点击鼠标右键打开上下文菜单时触发 |
| ondblclick | 当用户双击某个对象时调用的事件句柄 |
| onmousedown | 鼠标按钮被按下 |
| onmouseenter | 当鼠标指针移动到元素上时触发 |
| onmouseleave | 当鼠标指针移出元素时触发 |
| onmousemove | 鼠标被移动 |
| onmouseover | 鼠标移到某元素之上 |
| onmouseout | 鼠标从某元素移开 |
| onmouseup | 鼠标按键被松开 |

## 简单倒计时 countDown

```html
<h1>{{ countdownText }}</h1>
```

```js
export default {
  data() {
    return {
      countdownText: '',
      timer: null
    }
  },
  mounted() {
    // 只在挂载时启动一次，避免模板每次重渲染都新建定时器
    this.startCountDown('2023-10-01 18:25:00')
  },
  beforeDestroy() {
    // Vue 3 中对应 beforeUnmount
    clearInterval(this.timer)
  },
  methods: {
    startCountDown(target) {
      let timestamp = new Date(target).getTime() - Date.now()
      const format = (ms) => {
        const h = Math.floor(ms / 1000 / 60 / 60)
        const m = Math.floor((ms / 1000 - h * 60 * 60) / 60)
        const s = Math.floor(ms / 1000 - h * 60 * 60 - m * 60)
        return `还剩余${h}小时${m}分钟${s}秒`
      }
      this.timer = setInterval(() => {
        timestamp -= 1000
        this.countdownText = timestamp <= 0 ? '下班了' : format(timestamp)
      }, 1000)
    }
  }
}
```

## `console` 对象

[console MDN](https://developer.mozilla.org/zh-CN/docs/Web/API/console)

- `console.log()`
  对象占位符：`%o` 或 `%O`
  - 当打印普通的 `object` 对象时没有区别
  - 当打印 `DOM` 对象时

    ```html
    <div ref="slider"></div>
    ```

    - `%o`

    ```js
    console.log('%o', this.$refs.slider) // slider:%o
    ```

    ![Alt text](image-4.png)

    - `%O`

    ```js
    console.log('%O', this.$refs.slider) // slider:%O
    ```

    ![Alt text](image-5.png)

## `&` 在 HTML 中需要写成 `&amp;`

原因：在 HTML 里 `&` 是**字符引用（实体）的起始符**，`&amp;`、`&lt;`、`&nbsp;` 都由它引导。解析器遇到 `&` 就会尝试匹配一个实体，所以属性值里的 `&` 要转义成 `&amp;`，否则 `URL` 里的参数可能被“吃掉”：

```html
<!-- 源码里的 &amp; 解析后才是 &，属性值最终为 ?type=0&tab=-1 -->
<a href="/user/login?type=0&amp;tab=-1">登录</a>

<!-- 危险：&copy 是 © 的实体（HTML5 允许省略分号），参数会被吞掉 -->
<a href="/list?page=1&copy=2">列表</a>
<!-- 实际解析成 /list?page=1©=2 -->
```

同样一个 `&`，写在 `JS` 字符串里就是普通字符——`JS` 只认 `\` 转义，没有实体解析，拼 `URL`、传给 `router.push` 都原样保留：

```js
// 不需要转义；若写成 &amp;，反而会拼出带 &amp; 的错误 URL
const href = '/user/login?type=0&tab=-1'
this.$router.push('/register?type=0&tab=-1')
```

判断依据就一条：**这段文本最终交给 HTML 解析器，就按 HTML 规则转义**。所以 `innerHTML`、`v-html` 里拼的字符串仍要写 `&amp;`，而 `JS` 变量、路由参数不需要。
