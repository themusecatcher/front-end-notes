# Note 10

<va-back-top />

## [innerText](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLElement/innerText)

`HTMLElement` 接口的 `innerText` 属性表示一个节点及其后代所渲染文本的内容。

- 作为一个 `getter`，它**近似于用户用光标突出该元素的内容，然后将其复制到剪贴板上所得到的文本**。
- 作为一个 `setter`，这将用给定的值替换该元素的子元素，并将任何换行符转换为 `<br>` 元素。

::: tip 备注
`innerText` 很容易与 `Node.textContent` 混淆，但这两个属性间实际上有很重要的区别。大体来说，`innerText` 知道文本的渲染外观，而 `textContent` 不知道。
:::

### 输出

一个字符串，代表元素的渲染文本内容。

如果元素本身没有被渲染（例如，从文档中分离出来或从视图中隐藏起来），返回值与 `Node.textContent` 属性相同。

### 示例

这个示例对比了 `innerText` 和 `Node.textContent`。请注意 `innerText` 是如何意识到像 `<br>` 这样的元素，并忽略了隐藏的元素的。

```html
<h3>源元素：</h3>
<p id="source">
  <style>
    #source {
      color: red;
    }
    #text {
      text-transform: uppercase;
    }
  </style>
  <span id="text">
    来看看<br />
    这段文字<br />
    在下方怎么表示。
  </span>
  <span style="display:none">隐藏文字</span>
</p>
<h3>textContent 结果：</h3>
<textarea id="textContentOutput" rows="6" cols="30" readonly>…</textarea>
<h3>innerText 结果：</h3>
<textarea id="innerTextOutput" rows="6" cols="30" readonly>…</textarea>
```

```js
const source = document.getElementById("source")
const textContentOutput = document.getElementById("textContentOutput")
const innerTextOutput = document.getElementById("innerTextOutput")

textContentOutput.value = source.textContent
innerTextOutput.value = source.innerText
```

![Alt text](image-10.png)
![Alt text](image-11.png)

## [Node.textContent](https://developer.mozilla.org/zh-CN/docs/Web/API/Node/textContent)

`Node` 接口的 `textContent` 属性表示一个节点及其后代的文本内容。

::: tip 备注
`textContent` 和 `HTMLElement.innerText` 容易混淆，但这两个属性在重要方面有不同之处 。
:::

### 语法

```js
let text = someNode.textContent
someOtherNode.textContent = string
```

### 返回值

一个字符串或 `null`.

### 描述

`textContent` 的值取决于具体情况：

- 如果节点是一个 `document`，或者一个 `DOCTYPE` ，则 `textContent` 返回 `null`。

  ::: tip 备注
  如果你要获取整个文档的文本以及 CDATA data ，可以使用 `document.documentElement.textContent`。
  :::

- 如果节点是个 CDATA section、注释、processing instruction (en-US) 或者 text node，`textContent` 返回节点内部的文本内容，例如 `Node.nodeValue`。
- 对于其他节点类型，`textContent` 将所有子节点的 `textContent` 合并后返回，除了注释和 processing instructions。（如果该节点没有子节点的话，返回一个空字符串。）
在节点上设置 `textContent` 属性的话，会删除它的所有子节点，并替换为一个具有给定值的文本节点。

### 与 innerText 的区别

不要对 `Node.textContent` 和 `HTMLElement.innerText` 之间的差异感到困惑。虽然名字看起来很相似，但有重要的不同之处：

- `textContent` 会获取所有元素的内容，包括 `<script>` 和 `<style>` 元素，然而 `innerText` 只展示给人看的元素。
- `textContent` 会返回节点中的每一个元素。相反，`innerText` 受 `CSS` 样式的影响，并且不会返回隐藏元素的文本，
  - 此外，`innerText` 依赖渲染结果（哪些元素可见、文本如何换行），所以读取时会**强制布局（回流）**，否则拿不到准确值。（布局在计算上可能会非常昂贵，因此应尽可能避免。）
- 与 `textContent` 不同的是，在 Internet Explorer (小于和等于 11 的版本) 中对 innerText 进行修改，不仅会移除当前元素的子节点，而且还会永久性地破坏所有后代文本节点。在之后不可能再次将节点再次插入到任何其他元素或同一元素中。

### 与 innerHTML 的区别

正如其名称，`Element.innerHTML` 返回 `HTML`。通常，为了在元素中检索或写入文本，人们使用 `innerHTML`。但是，**textContent 通常具有更好的性能，因为文本不会被解析为 HTML**。

### 示例

给出这个 HTML 片段

```html
<div id="divA">This is <span>some</span> text!</div>
```

你可以使用 `textContent` 去获取该元素的文本内容：

```js
let text = document.getElementById("divA").textContent
// The text variable is now: 'This is some text!'
```

或者设置元素的文字内容：

```js
document.getElementById("divA").textContent = "This text is different!"
// The HTML for divA is now:
// <div id="divA">This text is different!</div>
```

## File对象转Blob

```html
<input ref="upload" type="file" accept="image/*" @change="uploadFile" />
```

```js
uploadFile (e) {
  const files = e.target.files // 直接接收 files 参数时改成 uploadFile(files)
  console.log('files:', files)
  if (files.length) {
    const file = files[0]
    const type = file.type
    const reader = new FileReader()
    reader.readAsArrayBuffer(file)
    reader.onload = () => {
      const blob = new Blob([reader.result], { type })
      console.log('blob:', blob)
    }
  }
}
```

## js属性检测

```js
var boy = {
      name: 'curry'
    }

// ①检测对象属性是否存在
if ('age' in boy) { // 如果指定的属性在指定的对象或其原型链中，则 in 运算符返回 true
  console.log('age exist')
}

// ②检测是否为对象
if (Object.prototype.toString.call(boy.age) === '[object Object]') {
  console.log('boy.age is object')
}

// ③检测对象是否为空（JSON.stringify 遇到 { a: undefined } 也会输出 '{}'，不可靠）
if (Object.keys(boy.age ?? {}).length === 0) {
  console.log('boy.age is {}')
}

// ④检测变量是否存在
// curry 未声明时，直接访问会抛 ReferenceError，因此不能这样判断：
// if (curry === 'undefined') { ... }

// 正确做法：使用 typeof（未声明也不会报错）
if (typeof curry === 'undefined') {
  console.log('curry is undefined')
} else {
  console.log('curry is defined')
}
```

## [Web Worker](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Workers_API)

`Web Worker` 使得**在一个独立于 `Web` 应用程序主执行线程的后台线程中运行脚本**操作成为可能。这样做的好处是**可以在独立线程中执行费时的处理任务，使主线程（通常是 `UI` 线程）的运行不会被阻塞/放慢**。(解决 `javascript` 单线程执行的一些弊端)

### 语法

  ```js
  const myWorker = new Worker(aURL, options)
  ```

### 参数

<br/>

如果文档不允许启动 `worker`，则会引发 `SecurityError`
如果 `worker` 脚本的 `MIME` 类型不是 JavaScript MIME 类型（如 `text/javascript`、`application/javascript`），则会引发 `NetworkError`。
如果 `aURL` 无法解析，则引发 `SyntaxError`。

- `aURL`: 是一个 `DOMString` 表示 **worker 将执行的脚本的 URL**。它**必须遵守同源策略**。
- `options` <va-tag :bordered="false" color="cyan">可选</va-tag>: 包含可在创建对象实例时设置的选项属性的对象。可用属性如下：
  - `type`：用以指定 `worker` 类型的 `DOMString` 值。该值可以是 `classic` 或 `module`. 如果未指定，将使用默认值 `classic`.
  - `credentials`：用以指定 `worker` 凭证的 `DOMString` 值。该值可以是 `omit`, `same-origin` 或 `include`。如果未指定，或者 `type` 是 `classic`, 将使用默认值 `omit` (不要求凭证)。
  - `name`：在 `DedicatedWorkerGlobalScope` 的情况下，用来表示 `worker` 的 `scope` 的一个 `DOMString` 值，**主要用于调试目的**。

`Web Worker` 是一种在浏览器中运行 `JavaScript` 代码的机制，它允许您在后台线程中执行一些任务，而不会阻塞主线程。主线程通常用于处理用户界面的交互和渲染，而 `Web Worker` 可以用于执行一些耗时的计算、网络请求、数据处理等任务，以提高应用的性能和响应速度。
它的主要特点是**能进行并行计算，他允许在后台同时运行多个线程，这些线程可以并行执行任务。这使得可以同时处理多个耗时的操作，而不会阻塞用户界面**。

### Web Worker 概念与用法

<br/>

`Worker` 是一个使用构造函数创建的对象（例如 `Worker()`），它运行一个具名 `JavaScript` 文件——该文件包含将在 `worker` 线程中运行的代码。

除了标准的 `JavaScript` 函数集（如 `String`、`Array`、`Object`、`JSON` 等），你可以在 `worker` 线程中运行任何你喜欢的代码，有一些例外：**你不能直接在 `worker` 线程中操作 `DOM` 元素，或使用 `window` 对象中的某些方法和属性**。有关你可以运行的代码的信息，请参见下面的 [`Worker` 全局上下文和函数](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Workers_API#worker_%E5%85%A8%E5%B1%80%E4%B8%8A%E4%B8%8B%E6%96%87%E5%92%8C%E5%87%BD%E6%95%B0)和[支持的 Web API](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Workers_API#%E6%94%AF%E6%8C%81%E7%9A%84_web_api)。

**数据通过消息系统在 worker 和主线程之间发送**——双方都使用 `postMessage()` 方法发送消息，并通过 `onmessage` 事件处理程序响应消息（消息包含在 `message` 事件的 `data` 属性中）。**数据是复制的，而不是共享的**。

`worker` 可以依次生成新的 `worker`，只要这些 `worker` 与父页面托管在同一个 `origin` 中。此外，`worker` 可以通过 `XMLHttpRequest` 来访问网络，但 `XMLHttpRequest` 的 `responseXML` 和 `channel` 属性始终返回 `null`。

### 多个 Worker 的通信

`Worker` 之间**没有相互引用**，无法直接调用对方，通信必须显式建立通道：

| 方式 | 做法 | 特点 |
| --- | --- | --- |
| 主线程中转 | A 发给主线程，主线程再 `postMessage` 给 B | 最简单，多一次转发，消息都过主线程 |
| `MessageChannel` | 主线程把 `port1` / `port2` 分别 `transfer` 给 A、B | A、B 点对点直连，不经过主线程 |
| `BroadcastChannel` | 同源上下文 `new BroadcastChannel('频道名')` | 一对多广播，无法定向；发送者收不到自己发的消息 |

```js
// 主线程中转
workerA.onmessage = (e) => workerB.postMessage(e.data)
```

```js
// MessageChannel 直连：MessagePort 是可转移对象，必须放进 transfer 数组
const channel = new MessageChannel()
workerA.postMessage({ port: channel.port1 }, [channel.port1])
workerB.postMessage({ port: channel.port2 }, [channel.port2])
```

**消息顺序**：

| 范围 | 是否有保证 |
| --- | --- |
| 同一 `worker` 连续 `postMessage` | 有，按调用顺序到达（同一端口 `FIFO`） |
| 不同 `worker` 之间 | 无，取决于各自线程执行完成的先后 |
| 主线程 `message` 回调 | 串行执行，一次一条；回调内做耗时同步计算会阻塞其他 `worker` 的消息处理 |

**主线程区分消息来源**：每个 `Worker` 实例是独立的 `EventTarget`，`workerA.onmessage` 与 `workerB.onmessage` 互不干扰，不存在"一个 `onmessage` 收所有"的限制。若复用一个回调，可用 `event.target` 比对实例，或在 `new Worker(url, { name })` 命名后用 `worker.name` 区分。

### Web Worker 使用场景

- 定时器场景：切换 `tab` 后主线程的 `setInterval` 会被浏览器限流，放进 `Worker` 里可以按自己的节奏继续执行（`Worker` 全局作用域没有 `requestAnimationFrame`，只能用 `setInterval` / `setTimeout`）

### 示例

*`work.js` 代码*

```js
// self.onmessage = (event) => { ... }
self.addEventListener('message', (e) => {
  console.log('web worker 收到来自主线程的消息:', e.data)
  const result = doSomeHeavyWork(e.data)
  self.postMessage(result) // 将操作结果发送到主线程
})
function doSomeHeavyWork (data) {
  // 执行耗时的计算或任务
  return data * 2
}
```

*`ESModule` 模式的 `worker`（`new Worker(url, { type: 'module' })`）*

```js
// utils.js
export default (a) => a * 2
```

```js
// worker.js
import doSomeHeavyWork from './utils.js' // 导入外部 js

self.addEventListener('message', (e) => {
  const result = doSomeHeavyWork(e.data)
  self.postMessage(result) // 把计算结果发回主线程
})
```

*主线程代码*

```js
const myWorker = new Worker('worker.js')
// 发送消息到 Web Worker
myWorker.postMessage(66)
// 监听从 Web Worker 返回的结果
myWorker.addEventListener('message', (event) => {
  console.log('接收到 web worker 返回的信息:', event.data)
  myWorker.terminate() // 立即终止 web worker
})

// ESModule模式
const worker = new Worker('worker.js', {
  type: 'module' // 指定 worker.js 的类型
})
```

### [Worker.postMessage()](https://developer.mozilla.org/zh-CN/docs/Web/API/Worker/postMessage) <va-tag :bordered="false" color="cyan">宏任务</va-tag>

<br/>

`Worker` 接口的 `postMessage()` 方法可以向 `worker` 发送消息。第一个参数是要发送到 `worker` 的数据。该数据可以是任何可以被结构化克隆算法处理的 `JavaScript` 对象。

- 语法

```js
postMessage(message)
postMessage(message, transfer)
```

- 参数
  - `message` <br/>
    要传递给 `worker` 的对象；这将在传递给 `DedicatedWorkerGlobalScope.message_event` 事件的 `data` 字段中。这可以是任何值或可以通过结构化克隆算法处理的 `JavaScript` 对象（可以包含循环引用）。

    如果未提供 `message` 参数，则解析器将抛出 `SyntaxError`。如果要传递给 `worker` 的数据不重要，可以显式传递 `null` 或 `undefined`。

  - `transfer` <va-tag :bordered="false" color="cyan">可选</va-tag> <br/>
    一个可选的、会被转移所有权的可转移对象数组。如果一个对象的所有权被转移，它将在发送它的上下文中变为不可用（中止），而仅在接收方的 `worker` 中可用。

    像 `ArrayBuffer`、`MessagePort` 或 `ImageBitmap` 类的实例才是可转移对象，才能够被转移。不能将 `null` 作为 `transfer` 的值。

### [Worker：message 事件](https://developer.mozilla.org/zh-CN/docs/Web/API/Worker/message_event)

<br/>

当 `worker` 的父级接收到来自其 `worker` 的消息时（也就是说，当 `worker` 通过 `DedicatedWorkerGlobalScope.postMessage()` (en-US) 发送消息时），会在 `Worker` 对象上触发 `message` 事件。此事件不能取消，也不会冒泡。

- 语法

```js
addEventListener('message', (event) => {})
onmessage = (event) => {}
```

- 示例

下面的代码创建了一个 `worker` 并使用 `addEventListener()` 监听从 `worker` 发来的消息：

```js
const worker = new Worker("static/scripts/worker.js")

worker.addEventListener("message", (event) => {
  console.log(`Received message from worker: ${event.data}`)
})
```

另外，也可以使用 `onmessage` 事件处理器属性进行监听：

```js
const worker = new Worker("static/scripts/worker.js")

worker.onmessage = (event) => {
  console.log(`Received message from worker: ${event.data}`)
}
```

### [Worker.terminate()](https://developer.mozilla.org/zh-CN/docs/Web/API/Worker/terminate)

<br/>

`Worker` 接口中的 `terminate()` 方法用于**立即终止 Worker 的行为**。本方法并**不会等待 worker 去完成它剩余的操作；worker 将会被立刻停止**。

```js
var myWorker = new Worker("worker.js")

myWorker.terminate()
```

## [importScripts()](https://developer.mozilla.org/zh-CN/docs/Web/API/WorkerGlobalScope/importScripts)

`WorkerGlobalScope` 接口的 `importScripts()` 方法**将一个或多个脚本同步导入到工作者的作用域中**。

### 语法

```js
self.importScripts('foo.js') /* 只引入 "foo.js" */
self.importScripts('foo.js', 'bar.js', ...) /* 引入两个脚本 */
self.importScripts("//example.com/hello.js") /* 你可以从其他来源导入脚本 */
```

### 示例

如果你在一个名为 `foo.js` 的单独脚本中编写了一些你想在 `worker.js` 中使用的功能，则可以使用以下行导入它：

```js
importScripts('foo.js')
```

`importScripts()` 和 `self.importScripts()` 实际上是等效的 — 都表示从工作者的内部范围内调用的 `importScripts()`。

## [window.self](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/self)

返回一个指向当前 `window` 对象的引用。

### 语法

```js
objRef = window.self
```

### 示例

```js
if (window.parent.frames[0] != window.self) {
  // 当前对象不是 frames 列表中的第一个时
}
```

::: tip 备注
`window.self` 几乎总是用于上面示例那样的比较，用来判断当前 `window` 是不是父 `frameset` 中的第一个 `frame`。
:::

### `self` 在不同环境中的指向

`self` 是 **Web 规范（HTML）** 定义的全局属性，始终指向当前上下文的全局对象；它不是 `ECMAScript` 语言内置的，因此并非所有环境都有。

| 环境 | 全局对象 | `self` | `globalThis` |
| --- | --- | --- | --- |
| 浏览器主线程 | `Window` | ✅ `self === window` | ✅ `globalThis === window` |
| 浏览器 Worker | `DedicatedWorkerGlobalScope` | ✅ 指向该 `scope` | ✅ `globalThis === self`，都是该 `scope` |
| Node.js | `global` | ❌ 未定义，访问抛 `ReferenceError` | ✅ `globalThis === global` |

主线程里三者全等：`self === window === globalThis`；`Worker` 中不存在 `window`，但 `self === globalThis`；`Node.js` 中 `globalThis === global` 且没有 `self`。所以 `self` 是页面与 `Worker` 之间通用的全局对象引用，`globalThis` 才是所有环境通用的那个。

### Worker 中为什么常见 `self.xxx`

`Worker` 全局对象上的属性会自动成为该作用域的全局变量，所以带不带 `self.` 完全等价：

| 带 `self.` 的写法 | 等价写法 |
| --- | --- |
| `self.postMessage(x)` | `postMessage(x)` |
| `self.importScripts('foo.js')` | `importScripts('foo.js')` |
| `self.addEventListener('message', fn)` | `addEventListener('message', fn)` |
| `self.onmessage = fn` | `onmessage = fn` |

建议显式写 `self.` 的场景：

- 作用域内存在同名局部变量或参数（如 `function run(postMessage)`），裸写会指向局部变量
- `ESModule` 模式的 `Worker`：模块顶层 `this` 是 `undefined`，不能写 `this.onmessage`，而 `self` 依然有效
- 希望同一段代码在主线程与 `Worker` 间复用（`window` 在 `Worker` 中不存在，`self` 两边都成立）

### `self`、`this`、`globalThis` 对比

| 写法 | classic Worker 顶层 | module Worker 顶层 | 页面主线程 |
| --- | --- | --- | --- |
| `self` | 全局对象 | 全局对象 | `window` |
| `this` | 全局对象 | `undefined` | `window` |
| `globalThis` | 全局对象 | 全局对象 | `window` |
| `window` | 不存在 | 不存在 | `window` |
