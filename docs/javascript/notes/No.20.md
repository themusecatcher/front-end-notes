# Note 20

<va-back-top />

## [storage 事件](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/storage_event)

当存储区域（`localStorage` 或 `sessionStorage`）被修改时，将触发 `storage` 事件。查看 [Web Storage API](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Storage_API) 来获取更多信息。

::: warning 注意触发范围
`storage` 事件只在**其他**文档修改存储时才触发；当前页面自己调用 `setItem` / `removeItem` / `clear` **不会**触发本页面的 `storage` 事件。因此用它做跨标签页通信时，本页状态需要自己同步更新。
:::

### 触发范围

判断标准只有一条：**两边是不是同一份存储区域**。

| 修改方 | `localStorage` | `sessionStorage` |
| :--- | :--- | :--- |
| 本页自己 | 不触发 | 不触发 |
| 其他同源标签页 / 窗口 | 触发 | 不触发（每个标签页各一份） |
| 同一标签页内的同源 iframe | 触发 | 触发（与父页面共用一份） |
| 跨源文档 | 不触发 | 不触发 |

- `localStorage` 按**源**共享：同源的所有标签页、窗口、`iframe` 读写的是同一份数据。
- `sessionStorage` 按**标签页 + 源**共享：只有同一标签页内的父页面与同源 `iframe` 共用一份，事件也只在它们之间互发。
- `window.open` / `target="_blank"` 打开的同源页面会把 `sessionStorage` **拷贝一份**过去（规范原文 *copied over*），之后互不通信、也不互发事件。
- 只有存储**真正发生变化**才触发：`setItem` 写入相同的值、删除不存在的键、清空空存储都不触发；`removeItem` 时 `newValue` 为 `null`，`clear()` 时 `key` 为 `null` 且只发一次。
- 跨页通信优先用 `localStorage` 或 `BroadcastChannel`，不要依赖跨窗口的 `sessionStorage`。

### 同源 ≠ 同域

口头的“跨域”与“跨源”是同一件事（cross-origin）。`storage` 的隔离边界是**源（origin）**，而非“域”：协议、主机名、端口三者**完全一致**才算同源。

| 概念 | 比较部分 | 例子 |
| :--- | :--- | :--- |
| 同源 | 协议 + 主机名 + 端口 | `https://a.com` 与 `https://a.com:443` |
| 同域（同主机名） | 只看主机名 | `http://a.com`、`https://a.com:8080` 都同域，但不同源 |
| 同站 same-site | 可注册域 + 协议 | `a.com` 与 `b.a.com` 同站，但不同源 |

- 协议或端口不同，存储就相互隔离：`http://a.com` 与 `https://a.com` 各有一份，子域之间也各自独立。
- 判断 `iframe` 能否共用存储看的是源，不是主机名：`new URL(iframe.src).origin === location.origin`。

### 常规信息

- 接口: `StorageEvent`
- 是否冒泡: `No`
- 目标: `DefaultView` (`<window>`)
- 默认行为: 无

### 属性

| 属性 | 类型 | 说明 |
| :--- | :--- | :--- |
| `target` <va-tag :bordered="false" color="cyan">只读</va-tag> | `EventTarget` | 事件目标，即 `window`（不在 `DOM` 树中） |
| `type` <va-tag :bordered="false" color="cyan">只读</va-tag> | `DOMString` | 事件的类型 |
| `bubbles` <va-tag :bordered="false" color="cyan">只读</va-tag> | `Boolean` | 事件通常是否会出现冒泡 |
| `cancelable` <va-tag :bordered="false" color="cyan">只读</va-tag> | `Boolean` | 事件是否可取消 |
| `key` <va-tag :bordered="false" color="cyan">只读</va-tag> | `DOMString (string)` | 被修改的键名；调用 `clear()` 时为 `null` |
| `oldValue` <va-tag :bordered="false" color="cyan">只读</va-tag> | `DOMString (string)` | 修改前的旧值；新增键时为 `null` |
| `newValue` <va-tag :bordered="false" color="cyan">只读</va-tag> | `DOMString (string)` | 修改后的新值；删除键或 `clear()` 时为 `null` |
| `url` <va-tag :bordered="false" color="cyan">只读</va-tag> | `DOMString (string)` | 键更改的文档的地址 |
| `storageArea` <va-tag :bordered="false" color="cyan">只读</va-tag> | `Storage` | 受影响的存储对象 |

## [BroadcastChannel](https://developer.mozilla.org/zh-CN/docs/Web/API/BroadcastChannel)

`BroadcastChannel` 表示一个**具名频道**，同源（[源](https://developer.mozilla.org/zh-CN/docs/Glossary/Origin)）下的任意浏览上下文——标签页、窗口、`iframe`、`Worker`——都可以订阅它。任何一方调用 `postMessage` 后，所有监听同名频道的对象都会收到 `message` 事件，**发送消息的对象自己除外**。

可以把它理解成**浏览器内置的跨标签页事件总线**：发布方和订阅方只认频道名，互相不知道对方存在，是典型的发布订阅模式。相比 `storage` 事件，它不需要落盘、能直接传对象、语义也更明确。

::: tip 一句话记住三件事
**同源 · 同名频道 · 不回声**
:::

### 基本用法

```js
// 1. 创建：同源下频道名相同即自动互通，无需任何注册过程
const channel = new BroadcastChannel('app-events')

// 2. 发送：同步返回，不阻塞；对象会被结构化克隆后再投递
channel.postMessage({ type: 'refresh', payload: { id: 1 } })

// 3. 接收：event 是 MessageEvent，字段分两类
channel.addEventListener('message', (event) => {
  // MessageEvent 自有字段
  console.log('type        ->', event.type) // 'message'
  console.log('data        ->', event.data) // { type: 'refresh', payload: { id: 1 } }
  console.log('origin      ->', event.origin) // 'https://example.com'
  console.log('source      ->', event.source) // null
  console.log('ports       ->', event.ports) // []
  console.log('lastEventId ->', event.lastEventId) // ''

  // 继承自 Event 的通用字段
  console.log('target        ->', event.target) // BroadcastChannel { name: 'app-events' }
  console.log('currentTarget ->', event.currentTarget) // 同上，回调结束后变为 null
  console.log('eventPhase    ->', event.eventPhase) // 2，即 Event.AT_TARGET
  console.log('bubbles       ->', event.bubbles) // false
  console.log('cancelable    ->', event.cancelable) // false
  console.log('composed      ->', event.composed) // false
  console.log('isTrusted     ->', event.isTrusted) // true
  console.log('timeStamp     ->', event.timeStamp) // 页面加载至今的毫秒数
})

// 4. 用完关闭，解除订阅
channel.close()
```

实际业务里几乎只用到 `event.data`，其余字段主要用于排查问题：`event.source` 恒为 `null` 说明消息来自频道广播、而非某个具体窗口；`event.origin` 可以确认消息来源的源。

### 多页面怎么协作

上面的示例都在同一个页面里自说自话。真实场景是**每个页面各自 `new` 一个同名频道、各写各的代码**——没有「服务端 / 客户端」的角色，也没有握手过程。

```js
// 标签页 A
const channelA = new BroadcastChannel('myapp:events') // 实例 1
channelA.postMessage({ type: 'article:saved', payload: { id: 1 } })

// 标签页 B
const channelB = new BroadcastChannel('myapp:events') // 实例 2，与 A 的实例无关
channelB.addEventListener('message', (event) => {
  console.log(event.data) // { type: 'article:saved', payload: { id: 1 } }
})
```

两个 `channel` 是**独立对象**，唯一的联系就是那个同名频道。谁发谁收完全由各自的代码决定：只写 `postMessage` 就是纯发送方，只写监听就是纯接收方，两边都写就是双向；三个、五个页面同时开着也都能收到。

#### 抽一个公共模块

每个页面重复写 `new BroadcastChannel(...)` 容易把频道名拼错，而**拼错是静默失败**——不报错、只是收不到。抽成模块最省事：

```js
// src/utils/broadcast.js
const CHANNEL_NAME = 'myapp:events'

// 这段代码在每个标签页里各执行一次，各自持有一个独立实例
let channel = null

function getChannel() {
  if (!channel) channel = new BroadcastChannel(CHANNEL_NAME)
  return channel
}

// 广播一条消息
export function broadcast(type, payload) {
  getChannel().postMessage({ type, payload })
}

// 订阅某类消息，返回取消订阅的函数
export function onBroadcast(type, handler) {
  const target = getChannel()
  const listener = (event) => {
    if (event.data?.type !== type) return // 只处理自己关心的事件
    handler(event.data.payload, event)
  }
  target.addEventListener('message', listener)
  return () => target.removeEventListener('message', listener)
}
```

#### 页面 A：把变更发出去

```js
// src/pages/editor.js
import { broadcast } from '../utils/broadcast'

async function save() {
  const result = await api.save()
  broadcast('article:saved', { id: result.id })
}

document.querySelector('#save')?.addEventListener('click', save)
```

#### 页面 B：收到后响应

```js
// src/pages/list.js
import { onBroadcast } from '../utils/broadcast'

const off = onBroadcast('article:saved', ({ id }) => {
  console.log(`另一个标签页保存了文章 ${id}`)
  reloadList()
})

// 页面卸载时取消订阅
window.addEventListener('pagehide', off, { once: true })
```

两个页面加载的是同一份 `broadcast.js`，但**模块单例是「每个标签页一份」**，不是跨页面共享的对象——把它们连起来的是频道名。

#### 页内收不到自己发的消息

`getChannel()` 返回单例，意味着发送方和订阅方是**同一个 `BroadcastChannel` 对象**，而规范规定消息不投给发送对象本身：

```js
onBroadcast('article:saved', fn)
broadcast('article:saved', { id: 1 }) // fn 不会执行
```

跨页面正常，页内失效。两种处理方式：

| 方案 | 做法 | 取舍 |
| :--- | :--- | :--- |
| 订阅方各自建实例 | `onBroadcast` 内改为 `new BroadcastChannel(CHANNEL_NAME)` | 页内也能收到；代价是每个订阅者一个实例、每次广播克隆多份 |
| 保持单例 + 本地补发 | `broadcast` 内同时触发一次本地 emitter | 无回声、语义清晰；但要维护两套派发逻辑 |

多数场景选第二种——「广播给其他标签页」和「通知本页面」本来就是两件事，混在一起容易重复渲染。

::: tip 消息不会补发
后打开的页面收不到之前发过的消息。如果列表页是在编辑页保存**之后**才打开的，它看不到那条 `article:saved`。这类需要最新状态的场景，配合 `localStorage` 存一份、启动时读一次即可（主题同步的示例就是这个套路）。
:::

### 构造函数

| 签名 | 说明 |
| :--- | :--- |
| `new BroadcastChannel(name)` | `name` 为频道名，会被转为字符串；同源下同名即互通，不同名互不干扰 |

### 实例属性

| 属性 | 类型 | 说明 |
| :--- | :--- | :--- |
| `name` <va-tag :bordered="false" color="cyan">只读</va-tag> | `String` | 频道名称，与构造时传入的值一致 |

### 实例方法

| 方法 | 说明 |
| :--- | :--- |
| `postMessage(message)` | 向同源同名频道的所有对象广播。`message` 经结构化克隆序列化；不可克隆的内容抛 `DataCloneError`；频道已关闭时抛 `InvalidStateError` |
| `close()` | 关闭频道，此后不再接收消息，并允许对象被垃圾回收；重复调用无副作用 |

::: warning `postMessage` 只有 `message` 一个参数
和 `Worker.postMessage(message, transfer)` 不同，`BroadcastChannel` **不支持 `transfer` 转移所有权**，`ArrayBuffer` 等一律是拷贝。想零拷贝共享内存只能用 `SharedArrayBuffer` 配合自己的同步逻辑。
:::

### 事件

| 事件 | 说明 |
| :--- | :--- |
| `message` | 收到消息时触发，`event.data` 即发送方传入的数据；也可用 `onmessage` 属性 |
| `messageerror` | 收到无法反序列化的消息时触发；发送端序列化阶段已校验，接收端几乎不会失败 |

`message` 事件对象的几个字段：

| 字段 | 说明 |
| :--- | :--- |
| `data` | 发送方传入的数据（克隆后的新对象） |
| `origin` | 发送方的源 |
| `source` | **恒为 `null`**，这与 `window.postMessage` 不同——频道广播不指向某个具体窗口 |
| `ports` | 空数组 |

因为同源是频道的硬性前提，`origin` 校验意义不大，但排查「为什么收不到」时可以用它确认消息确实来自同一源。

### 消息传递规则

| 规则 | 说明 |
| :--- | :--- |
| 作用范围 | 同源 + 同频道名。协议、主机名、端口任一不同即完全隔离，收不到也不报错 |
| 投递对象 | 所有监听该频道的对象，**发送者自己除外** |
| 传输方式 | 结构化克隆（深拷贝），非引用；**不支持 `transfer`** |
| 执行时机 | 异步。`postMessage` 同步返回，回调在后续任务中执行；同一发送者的多条消息按发送顺序到达 |
| 持久化 | 无。没有监听者时消息直接丢弃，不会补发 |
| 定向能力 | 无。只能广播，需要定向只能自己做 `id` 过滤 |
| 生命周期 | 页面 / `Worker` 关闭即失效；`close()` 后不再接收 |

### 结构化克隆能传什么

- **可以**：普通对象、数组、`Map`、`Set`、`Date`、`RegExp`、`ArrayBuffer`、`TypedArray`、`Blob`、`File`、`ImageData`、`Boolean`、`Number`、`String`、`BigInt`、`undefined`、`null`；**支持循环引用**
- **不可以**：函数、`Symbol`、`DOM` 节点、`Proxy`、`WeakMap` / `WeakSet`
- **会失真**：自定义类的实例能传过去，但**原型丢失**，接收方拿到的是普通对象，实例方法没了

::: warning 唯一的「共享内存」例外
`SharedArrayBuffer` 在结构化克隆时**不复制，直接共享同一块内存**，一方的写入另一方立即可见：

```js
const sab = new SharedArrayBuffer(4)
const view = new Int32Array(sab)

// 另一侧的 channel 收到后直接改底层内存
otherChannel.onmessage = (event) => {
  new Int32Array(event.data)[0] = 42
}

channel.postMessage(sab)
// 发送方 view[0] === 42
```

代价是页面必须处于[跨源隔离](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/crossOriginIsolated)状态（响应头同时带 `Cross-Origin-Opener-Policy: same-origin` 与 `Cross-Origin-Embedder-Policy: require-corp`），否则 `SharedArrayBuffer` 根本不存在。除了「大块数据 + 高频同步」，普通消息一律走克隆即可。
:::

::: warning 常见报错
`Failed to execute 'postMessage' on 'BroadcastChannel': ... could not be cloned.`
出现这句基本就是传了函数、`DOM` 节点或 `Proxy`。用 `JSON.parse(JSON.stringify())` 兜底能绕过报错，但会引入新问题：`Date` 变字符串、`Map` / `Set` 变空对象、`undefined` 直接丢失。更稳妥的做法是只传纯数据对象。
:::

### 常用场景

#### 场景一：多标签页登录 / 登出同步

最经典的用法：用户在任意一个标签页退出登录，其余标签页同步跳转到登录页。

```js
const authChannel = new BroadcastChannel('auth')

// 退出登录：清理本地 + 通知其他标签页
function logout() {
  localStorage.removeItem('token')
  authChannel.postMessage({ type: 'logout' })
  location.replace('/login') // 发送者自己收不到消息，本地逻辑要自己走一遍
}

// 其他标签页收到广播后同步处理
authChannel.addEventListener('message', (event) => {
  if (event.data?.type !== 'logout') return
  localStorage.removeItem('token')
  location.replace('/login')
})
```

::: tip
注意 `logout()` 里那行 `location.replace` 不能省——**发送者自己收不到自己的消息**，这正是「不回声」带来的第一个坑。
:::

#### 场景二：主题 / 语言等全局偏好同步

一个标签页切换主题，其他已打开的标签页立即跟随，不需要刷新。

```js
const themeChannel = new BroadcastChannel('theme')

function applyTheme(theme) {
  document.documentElement.dataset.theme = theme
  localStorage.setItem('theme', theme) // 落盘，供下次打开时读取
}

// 本页面主动切换
function switchTheme(theme) {
  applyTheme(theme)
  themeChannel.postMessage({ type: 'theme', theme })
}

// 其他标签页跟随
themeChannel.addEventListener('message', (event) => {
  if (event.data?.type === 'theme') applyTheme(event.data.theme)
})

// 新打开的标签页没有历史消息可补，启动时自行读一次
applyTheme(localStorage.getItem('theme') ?? 'light')
```

#### 场景三：数据变更后的缓存失效通知

多个标签页共用同一份数据时，一个标签页完成写操作，通知其他标签页重新拉取，避免看到过期内容。

```js
const dataChannel = new BroadcastChannel('data-sync')

// A 标签页：写操作成功后广播失效的缓存键
async function saveArticle(payload) {
  await api.save(payload)
  dataChannel.postMessage({
    type: 'invalidate',
    keys: ['article:list', 'article:detail'],
  })
}

// B 标签页：按需重新拉取
dataChannel.addEventListener('message', async (event) => {
  if (event.data?.type !== 'invalidate') return
  const { keys = [] } = event.data
  await Promise.all(keys.map((key) => cache.refresh(key)))
})
```

#### 场景四：`Worker` 向页面广播进度

`BroadcastChannel` 在 `Worker` 中同样可用。计算线程不必持有页面引用，直接把进度广播给所有打开的页面即可。

```js
// worker.js
const progressChannel = new BroadcastChannel('export-progress')

self.addEventListener('message', async (event) => {
  const { total } = event.data
  for (let i = 0; i < total; i++) {
    await processOne(i)
    progressChannel.postMessage({ type: 'progress', done: i + 1, total })
  }
  progressChannel.postMessage({ type: 'done' })
})
```

```js
// 主线程（页面）
const progressChannel = new BroadcastChannel('export-progress')

progressChannel.addEventListener('message', (event) => {
  const { type, done, total } = event.data ?? {}
  if (type === 'progress') updateProgressBar(done / total)
  if (type === 'done') finishExport()
})
```

#### 场景五：定向「请求 - 响应」

频道本身只能广播，想做 RPC 必须自己加消息 `id`，靠 `pending` 表过滤出属于自己的回包。

```js
const rpcChannel = new BroadcastChannel('rpc')
const pending = new Map()
let seq = 0

function request(type, payload, timeout = 3000) {
  const id = ++seq
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      pending.delete(id)
      reject(new Error('timeout'))
    }, timeout)
    pending.set(id, { resolve, timer })
    rpcChannel.postMessage({ id, kind: 'request', type, payload })
  })
}

rpcChannel.addEventListener('message', (event) => {
  const { id, kind, payload } = event.data ?? {}
  if (kind !== 'response') return
  const task = pending.get(id)
  if (!task) return // 不是自己发的请求，忽略
  clearTimeout(task.timer)
  pending.delete(id)
  task.resolve(payload)
})
```

响应方回包时同样走广播：

```js
function respond(id, result) {
  rpcChannel.postMessage({ id, kind: 'response', payload: result })
}
```

::: warning 广播没有「悄悄地只回复给某个人」
请求会被所有标签页收到。若不希望多个标签页重复处理，需要在消息里带上 `targetId`（每个标签页启动时生成一个随机 `id`），接收方先比对再决定是否响应。
:::

### 与相近方案的选型

| 方案 | 可通信范围 | 传递内容 | 能否定向 | 可跨源 | 典型用途 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `storage` 事件 | 同源标签页 / 窗口 / 同源 `iframe` | 仅字符串，且必须落盘 | 否 | 否 | 兼容性兜底、需要顺带持久化 |
| `BroadcastChannel` | 同源标签页 / 窗口 / `iframe` / `Worker` | 任意可克隆对象 | 否（自建 `id`） | 否 | 登出广播、主题同步、缓存失效 |
| `window.postMessage` | 任意窗口，含跨源 `iframe` | 任意可克隆对象 | 是（需持有 `window` 引用） | 是 | 跨源 `iframe`、弹窗通信 |
| `SharedWorker` | 同源标签页 | 任意可克隆对象 | 是 | 否 | 需要中心化状态或单条长连接 |
| `Service Worker` | 同源，含离线场景 | 任意可克隆对象 | 是 | 否 | 离线缓存、推送 |

### 与其他消息通信机制的本质差异

上面那张表只回答「同源跨页通信选谁」。把视野放大到所有通信机制，想判断它们是不是同一类东西，只需要问三个问题：

1. **有没有中间人？** 双方只认一个名字（事件名 / 频道名 / `topic`），还是必须持有对方引用
2. **同步还是异步？** 调用方在回调执行完才返回，还是立刻返回、回调稍后执行
3. **传引用还是传克隆？** 对方改了数据，我这边会不会跟着变

| 机制 | 通信边界 | 中间人 | 时机 | 传输方式 | 拓扑 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `EventBus` / `mitt` | 同线程 | 总线实例 | 同步 | 引用 | 一对多 |
| `window` 自定义事件 | 同线程 | 全局对象 | 同步 | 引用 | 一对多 |
| `storage` 事件 | 同源跨页 | 存储区 | 异步 | 字符串（必须落盘） | 一对多 |
| `BroadcastChannel` | 同源跨页 / `Worker` | 频道名 | 异步 | 克隆 | 一对多 |
| `MessageChannel` | 跨线程 / 同线程 | 端口对 | 异步 | 克隆 / 转移 | 点对点 |
| `Web Worker` | 主线程 ↔ 子线程 | 无（直接持实例） | 异步 | 克隆 / 转移 | 点对点 |
| `window.postMessage` | 任意窗口，含跨源 | 无（直接持 `window`） | 异步 | 克隆 / 转移 | 点对点 |
| `SharedWorker` | 同源跨页 | `worker` 实例 | 异步 | 克隆 | 需自建 |
| `Service Worker` | 同源，含离线 | `SW` 实例 | 异步 | 克隆 | 需自建 |
| `SSE` / `WebSocket` | 跨进程 / 网络 | 服务端 | 异步 | 文本 / 二进制 | 视协议 |
| `Kafka` / `RabbitMQ` | 跨服务 | broker | 异步 | 序列化 | 一对多 |

三条规律：

- **同步 + 传引用**一定是同线程的 emitter 族（`EventBus`、`mitt`、DOM 事件）。快，但改动会互相污染，没有任何隔离。
- **异步 + 传克隆**一定是跨过了执行边界（线程、页面、进程）。隔离和安全是好处，代价是拷贝开销，以及「改了要再发一次」。
- **有中间人**才有真正的解耦：`EventBus`、`BroadcastChannel` 做到「空间解耦」（互不知道身份），只有消息队列额外做到「时间解耦」（不同时在线也能收到）。

所以 `BroadcastChannel` 和 `EventBus` 是**同一种模式在两个边界上的落地**：一个是跨标签页的广播，一个是同线程的广播。而 `Web Worker` 从一开始就不是广播模型，它是点对点的消息邮箱——这也是它能直接 `transfer` 所有权、而频道只能克隆的原因。

### 补充：`window.postMessage` 与 `iframe` 通信

`postMessage` 这个名字在 Web API 里出现了五次，签名相似但发给不同对象，先分清：

| 方法 | 发给谁 | 接收方在哪监听 |
| :--- | :--- | :--- |
| `window.postMessage` | 另一个窗口 / `iframe` / 弹窗 | 那个窗口的 `message` 事件 |
| `Worker.postMessage` | `Worker` 实例 | worker 内的 `self.onmessage` |
| `MessagePort.postMessage` | 端口另一端 | 另一端的 `message` 事件 |
| `BroadcastChannel.postMessage` | 同源同名频道的所有对象 | 各 channel 的 `message` 事件 |
| `ServiceWorker.postMessage` / `client.postMessage` | `SW` ↔ 页面 | 对方的 `message` 事件 |

这里只讨论第一个。它是**跨源 `iframe` 通信的唯一标准方案**（同源可以直接访问 `contentWindow.document`），也用于 `window.open` 弹窗、嵌入式第三方组件（支付、地图、富文本）、微前端。

```js
// 父页面 → 子 iframe：在目标窗口的引用上调用，第二个参数是目标的源
document.querySelector('#pay')?.contentWindow?.postMessage(
  { type: 'pay', orderId: 'A001' },
  'https://pay.example.com',
)

// 子页面 → 父页面
window.parent.postMessage({ type: 'ready' }, 'https://parent.example.com')

// 接收：父子两侧写法一致
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://pay.example.com') return // 必须校验来源
  console.log(event.data)
})
```

::: warning 两个必须做的安全校验
- **发送时**：`targetOrigin` 写 `'*'` 等于向任意源广播，URL 被恶意页面打开时消息会直接泄露，必须写成具体源
- **接收时**：不校验 `event.origin` 等于接受任意来源的指令，还可以用 `event.source === iframe.contentWindow` 确认发送者
:::

`event.source` 指向发送方窗口，可以直接原路回信——这是它相对 `BroadcastChannel` 的优势（后者的 `event.source` 恒为 `null`）：

```js
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://pay.example.com') return
  event.source?.postMessage({ type: 'ack' }, event.origin)
})
```

需要多路复用或长对话时，用第三个参数把 `MessagePort` 转移过去，之后走专用端口，不再经过 `window`：

```js
const iframe = document.querySelector('#pay')
const { port1, port2 } = new MessageChannel()

iframe?.contentWindow?.postMessage({ type: 'port' }, 'https://pay.example.com', [port2])
port1.onmessage = (event) => console.log(event.data)
```

选择口径：**同源标签页用 `BroadcastChannel`，跨源 `iframe` / 弹窗用 `window.postMessage`**。

### 常见坑

- **发送者收不到自己的消息**：本地状态要自己更新，别指望广播帮你同步当前页面
- **忘记 `close()`**：在 `SPA` 里路由切换、组件卸载时要关闭，否则监听器越积越多，重复触发
- **新打开的标签页补不到历史消息**：频道不持久化，需要"后来者也拿到最新值"就配合 `localStorage` 存一份，启动时读
- **不能跨源**：跨源 `iframe` 用 `window.postMessage`，两个 `BroadcastChannel` 同名也永远收不到
- **不能只让某一个页面收**：需要定向就自己加 `id` 或 `targetId` 过滤
- **`onmessage` 只能挂一个**：多处监听用 `addEventListener`，避免后注册的覆盖前面的

::: tip 需要「同一时刻只有一个标签页干活」时
不要用 `BroadcastChannel` 抢主，直接用 [Web Locks API](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Locks_API)：`navigator.locks.request('app-leader', { mode: 'exclusive' }, task)`，锁由浏览器保证互斥。`BroadcastChannel` 只负责把"谁当上了主"广播出去。
:::

### 兼容性

- Baseline 广泛可用（2022 年 3 月起）：`Chrome 54+`、`Firefox 38+`、`Safari 15.4+`
- 需要兼容更老版本的 `Safari` 时，用上文介绍的 `storage` 事件兜底：它同样只向同源的其他标签页广播，只是**只能传字符串**、且必须真正落盘

::: tip 不必过早降级
`Safari 15.4` 才补齐该 API，绝大多数项目已无需 `polyfill`。真要兜底，用 `typeof BroadcastChannel !== 'undefined'` 做能力检测，把 `postMessage` 换成 `localStorage.setItem`，接收端改监听 `storage` 事件即可；注意降级后**发送者同样收不到自己的消息**，行为与原生一致。
:::
