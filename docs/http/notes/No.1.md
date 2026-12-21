# Note 1

<va-back-top />

## [cookie](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Cookies) & [localStorage](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/localStorage) & [sessionStorage](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/sessionStorage)

前端开发时，网页刷新会清空内存中的 JS 状态（变量、组件 `state` 等），需要本地存储来跨刷新、跨会话保存数据。常见的本地存储方式有 `cookie`、`localStorage`、`sessionStorage`，此外还有 `IndexedDB`、`Cache Storage` 等。

### 三者的异同

1. 生命周期：
    - `cookie`：可设置失效时间，没有设置的话，默认是关闭浏览器后失效
    - `localStorage`：除非被手动清除，否则会长期保留（浏览器也可能因存储压力淘汰）。
    - `sessionStorage`： 仅在当前网页会话下有效，关闭页面或浏览器后就会被清除。
2. 存放数据大小：
    - `cookie`：`4KB` 左右
    - `localStorage`和`sessionStorage`：每个源约 `5MB`（两者各自计算）。
3. http请求：
    - `cookie`：在域名/路径匹配的请求中会携带在 `HTTP` 头中，如果使用 `cookie` 保存过多数据会带来性能问题
    - `localStorage`和`sessionStorage`：仅在客户端（即浏览器）中保存，不参与和服务器的通信
4. 易用性：
    - `cookie`：需要程序员自己封装，原生的 `Cookie` 接口不友好
    - `localStorage`和`sessionStorage`：原生接口可以接受，亦可再次封装来对 `Object` 和 `Array` 有更好的支持
5. 应用场景：
    - 从安全性来说，因为匹配的 `HTTP` 请求都会携带 `cookie` 信息，这样无形中浪费了带宽，所以 `cookie` 应该尽可能少的使用。`cookie` 默认只作用于当前主机（可通过 `Domain` 共享给子域），并且 `JavaScript` 不能跨源读取，限制比较多。但用来识别用户登录时，`HttpOnly` + `Secure` 的 `cookie` 仍比 `storage` 更安全。其他情况下，可以使用 `storage`，就用 `storage`。
    - `storage` 的容量远大于 `cookie`，但并不是“越大越好”：`localStorage` 只能存字符串、读写同步会阻塞主线程、没有过期时间，并且能被 `XSS` 读取；会话标识这类敏感数据仍应放在 `HttpOnly` + `Secure` 的 `Cookie` 里。
    - **`localStorage` 和 `sessionStorage` 的主要差别是生命周期和作用域**：`localStorage` 同源共享、除非被清除否则长期保留；`sessionStorage` 按标签页隔离，关闭标签页后清除。`localStorage` 可以用来跨页面传递参数，`sessionStorage` 用来保存临时数据，防止刷新后丢失参数。

## HTTP Cookie

`HTTP Cookie`（也叫 `Web Cookie` 或浏览器 `Cookie`）是服务器发送到用户浏览器并保存在本地的一小块数据。浏览器会存储 `cookie` 并在下次向同一服务器再发起请求时携带并发送到服务器上。通常，它用于告知服务端两个请求是否来自同一浏览器——如保持用户的登录状态。`Cookie` 使基于无状态的 `HTTP` 协议记录稳定的状态信息成为了可能。

### Cookie 主要用于以下三个方面：

- 会话状态管理
  如用户登录状态、购物车、游戏分数或其他需要记录的信息
- 个性化设置
  如用户自定义设置、主题和其他设置
- 浏览器行为跟踪
  如跟踪分析用户行为等

`Cookie` 曾一度用于客户端数据的存储，因当时并没有其他合适的存储办法而作为唯一的存储手段，但现在推荐使用现代存储 API。由于服务器指定 `Cookie` 后，浏览器的每次请求都会携带 `Cookie` 数据，会带来额外的性能开销（尤其是在移动环境下）。新的浏览器 `API` 已经允许开发者直接将数据存储到本地，如使用 `Web storage API`（`localStorage` 和 `sessionStorage`）或 `IndexedDB` 。

### 定义 Cookie 的生命周期

<br/>

`Cookie` 的生命周期可以通过两种方式定义：
- 会话期 `Cookie` 会在当前的会话结束之后删除。浏览器定义了“当前会话”结束的时间，一些浏览器重启时会使用会话恢复。这可能导致会话 `cookie` 无限延长。
- 持久性 `Cookie` 在过期时间（`Expires`）指定的日期或有效期（`Max-Age`）指定的一段时间后被删除。

### JavaScript 通过 Document.cookie 访问 Cookie

<br/>

通过 `Document.cookie` 属性可创建新的 `Cookie`。如果未设置 `HttpOnly` 标记，你也可以从 `JavaScript` 访问现有的 `Cookie`。

**JavaScript 可以通过跨站脚本攻击（XSS）的方式来窃取 Cookie.** 原理与防范见 [Note 10 · XSS](/http/notes/No.10)。

```js
document.cookie = 'yummy_cookie=choco'
document.cookie = 'tasty_cookie=strawberry'
console.log(document.cookie)
// logs 'yummy_cookie=choco; tasty_cookie=strawberry'
```

### Request Headers：

<br/>

![alt text](image.png)

::: tip 延伸阅读
`Domain` / `Path` 作用域匹配、`SameSite` 三种模式、`__Host-` 安全前缀、分区 Cookie（`CHIPS`）见 [Note 7 · Cookie 属性详解](/http/notes/No.7)。
:::

## [Window.localStorage](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/localStorage)

只读的 `localStorage` 属性允许你访问一个 `Document` 源（`origin`）的对象 `Storage`；存储的数据会保存在浏览器中，可跨会话保留。`localStorage` 类似 `sessionStorage`，但其区别在于：**存储在 localStorage 的数据可以长期保留**；而当页面会话结束——也就是说，**当页面被关闭时，存储在 sessionStorage 的数据会被清除**。

应注意，无论数据存储在 `localStorage` 还是 `sessionStorage`，它们都按源（协议 + 主机 + 端口）隔离。这里的“主机”指域名或 `IP`，与同源策略中的“跨域”判定是同一套规则：协议、主机、端口任意一项不同，就是跨源。

另外，`localStorage` 中的键值对总是以字符串的形式存储。 (需要注意，和 `js` 对象相比，**键值对总是以字符串的形式存储意味着数值类型会自动转化为字符串类型**).

### 语法

```js
myStorage = localStorage
```

### 示例

<br/>

下面的代码片段访问了当前域名下的本地 `Storage` 对象，并通过 `Storage.setItem()` 增加了一个数据项目。

```js
localStorage.setItem('myCat', 'Tom')
```

该语法用于读取 `localStorage` 项，如下：

```js
let cat = localStorage.getItem('myCat')
```

该语法用于移除 `localStorage` 项，如下：

```js
localStorage.removeItem('myCat')
```

该语法用于移除所有的 `localStorage` 项，如下：

```js
// 移除所有
localStorage.clear()
```

## [Window.sessionStorage](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/sessionStorage)

`sessionStorage` 属性允许你访问一个，对应当前源的 `session Storage` 对象。它与 `localStorage` 相似，不同之处在于 **`localStorage` 里面存储的数据没有过期时间设置，而存储在 `sessionStorage` 里面的数据在页面会话结束时会被清除**。

- 页面会话在浏览器打开期间一直保持，并且重新加载或恢复页面仍会保持原来的页面会话。
- **如果新标签/窗口是通过带 `opener` 的方式打开的，`sessionStorage` 会初始复制 opener 的存储；用 `noopener` 打开则不会复制**，这点和 `session cookie` 的运行方式不同。
- 手动打开多个相同的 `URL` 标签页，会创建各自的 `sessionStorage`。
- 关闭对应浏览器标签或窗口，会清除对应的 `sessionStorage`。

### 语法

```js
// 保存数据到 sessionStorage
sessionStorage.setItem('key', 'value')

// 从 sessionStorage 获取数据
let data = sessionStorage.getItem('key')

// 从 sessionStorage 删除保存的数据
sessionStorage.removeItem('key')

// 从 sessionStorage 删除所有保存的数据
sessionStorage.clear()
```

### 示例

<br/>

下面的代码访问当前域名的 `session Storage` 对象，并使用 `Storage.setItem()` 访问往里面添加一个数据条目。

```js
sessionStorage.setItem('myCat', 'Tom')
```

下面的示例会自动保存一个文本输入框的内容，如果浏览器因偶然因素被刷新了，文本输入框里面的内容会被恢复，因此写入的内容不会丢失。

```js
// 获取文本输入框
let field = document.getElementById('field')

// 检测是否存在 autosave 键值
// (这个会在页面偶然被刷新的情况下存在)
if (sessionStorage.getItem('autosave')) {
  // 恢复文本输入框的内容
  field.value = sessionStorage.getItem('autosave')
}

// 监听文本输入框的 change 事件
field.addEventListener('change', function () {
  // 保存结果到 sessionStorage 对象中
  sessionStorage.setItem('autosave', field.value)
})
```

## [IndexedDB](https://developer.mozilla.org/zh-CN/docs/Web/API/IndexedDB_API)

`IndexedDB` 是一种底层 `API`，**用于在客户端存储大量的结构化数据（也包括文件/二进制大型对象（blobs））**。该 `API` **使用索引实现对数据的高性能搜索**。虽然 `Web Storage` **在存储较少量的数据很有用，但对于存储更大量的结构化数据来说力不从心**。而 `IndexedDB` 提供了这种场景的解决方案。完整的 `API` 参考、浏览器支持细节见 MDN 的 [IndexedDB API](https://developer.mozilla.org/zh-CN/docs/Web/API/IndexedDB_API)。

`IndexedDB` 是一个事务型数据库系统，类似于基于 `SQL` 的 `RDBMS`。然而，不像 `RDBMS` 使用固定列（fixed columns），`IndexedDB` 是一个基于 `JavaScript` 的面向对象数据库。`IndexedDB` 允许你**存储和检索用键索引的对象**；**可以存储结构化克隆算法支持的任何对象**。你只需要指定数据库模式，打开与数据库的连接，然后检索和更新一系列事务。

现代浏览器均已实现该标准，但 `Safari` 历史上的 `IndexedDB` 缺陷偏多（例如 `iOS 14.6` / `macOS 11.4` 上首次 `indexedDB.open()` 可能一直停在 `pending`，`iOS 15` 才修复），所以涉及 `Safari` 的存储逻辑要有超时兜底和降级方案，不能假定「打开一定成功」。

### 关键概念

- **数据库（database）**：一个源（协议 + 主机 + 端口）下可以有多个数据库，各自独立命名、独立维护版本号，跨源不可访问。
- **对象仓库（object store）**：类似关系库里的「表」，存放一组同构记录；需要指定主键（`keyPath` 或自增 `autoIncrement`）。
- **索引（index）**：给某个字段或字段数组建立的有序映射，用来避免全量扫描。索引是**稀疏**的——记录上没有该字段就不会被索引收录，所以「按字段查不到」时要先确认字段真的写进去了。
- **事务（transaction）**：读写的最小单位，分 `readonly` 和 `readwrite`；同一仓库上的写事务串行排队，`readonly` 之间可以并发。
- **游标（cursor）**：按主键或索引顺序逐条遍历，可以边遍历边 `update` / `delete`，不必把整张表读进内存。
- **键范围（`IDBKeyRange`）**：`only` / `lowerBound` / `upperBound` / `bound`，配合索引做区间查询，等价于 `SQL` 的 `where ... between`。
- **版本（version）**：表结构只能在 `onupgradeneeded` 回调里改，版本号必须是整数且**只能升不能降**。

### 和 `localStorage` 的本质差异

1. **同步 vs 异步**：`localStorage` 读写是同步的，几十 `KB` 就能在主线程上量出卡顿；`IndexedDB` 全部走异步回调（可包成 `Promise`），不阻塞渲染。
2. **字符串 vs 结构化数据**：`localStorage` 只能存字符串，对象要 `JSON.stringify`，`Date`、`Map`、`Blob`、循环引用全都会丢失语义；`IndexedDB` 直接存结构化克隆支持的对象，取出来还是原类型。
3. **容量**：`localStorage` 同源约 `5MB`；`IndexedDB` 走同源配额，通常是磁盘可用空间的一定比例，几百 `MB` 到 `GB` 级。
4. **查询能力**：`localStorage` 只有 `getItem(key)` 按整份取，没有索引也没有范围查询；`IndexedDB` 有索引、键范围、游标。
5. **一致性**：`localStorage` 没有事务，连续写多条时中途失败会留下半截数据；`IndexedDB` 的事务要么全部提交，要么整体回滚。

### 存储选型：什么数据该进 IndexedDB

| 方案 | 容量 | 数据类型 | 读写特性 | 典型用途 |
| --- | --- | --- | --- | --- |
| `Cookie` | ~`4KB` | 字符串 | 同步，随请求自动发送 | 会话标识、鉴权（`HttpOnly` + `Secure`） |
| `localStorage` | ~`5MB` | 仅字符串 | 同步，阻塞主线程 | 主题、语言、小型配置 |
| `sessionStorage` | ~`5MB` | 仅字符串 | 同步，按标签页隔离 | 表单临时草稿、跨页传参 |
| `IndexedDB` | 同源配额（百 `MB` ~ `GB`） | 结构化克隆支持的对象、`Blob` | 异步、事务、索引 | 离线数据、大列表、文件缓存 |
| `Cache Storage` | 同源配额 | `Request` / `Response` | 异步 | `Service Worker` 缓存静态资源 |
| `OPFS` | 同源配额 | 文件流 | 异步，类文件系统 | `SQLite`（WASM）、大文件随机读写 |

判断口诀：**数据超过几 `MB`、需要按字段查询、或者要存二进制，才考虑 `IndexedDB`；只是几个开关和字符串配置，`localStorage` 更简单。**

### 最小可用示例

原生 `API` 是回调风格，先把两个基础封装准备好，后面的场景都基于它们：

```js
// 把 IDBRequest 的回调风格包成 Promise
const toPromise = (request) =>
  new Promise((resolve, reject) => {
    request.onsuccess = () => resolve(request.result)
    request.onerror = () => reject(request.error)
  })

// 等事务整体提交，而不是等单条请求成功
const txDone = (tx) =>
  new Promise((resolve, reject) => {
    tx.oncomplete = () => resolve()
    tx.onerror = () => reject(tx.error)
    tx.onabort = () => reject(tx.error)
  })

// 打开数据库；表结构只能在 onupgradeneeded 里创建
function openDB(name, version, upgrade) {
  const request = indexedDB.open(name, version)
  request.onupgradeneeded = (event) => upgrade(request.result, event.oldVersion)
  request.onblocked = () => console.warn('旧标签页未关闭，版本升级被阻塞')
  return toPromise(request)
}

const db = await openDB('app', 1, (db) => {
  const store = db.createObjectStore('messages', { keyPath: 'id', autoIncrement: true })
  store.createIndex('by_conversation_time', ['conversationId', 'createdAt'])
})
```

实际项目里通常用 [`idb`](https://github.com/jakearchibald/idb)（`1KB` 级别，只做 `Promise` 封装）或 `Dexie`（带查询构造器、`schema` 版本迁移），不必手写这些胶水代码。

### 场景一：离线优先的写请求队列（弱网、断网提交）

**问题**：移动端地铁、电梯里点「提交」，`fetch` 直接失败，用户的操作凭空消失；换页后连重试的机会都没有。

**分析**：这类需求的关键不是「存数据」，而是「存**意图**」——把还没被服务端确认的写请求按顺序落库，等网络恢复再重放。`IndexedDB` 的优势在这里体现为三点：自增主键天然给出 `FIFO` 顺序、事务保证「要么入队成功、要么根本没记录」、`online` 事件触发后可以只捞 `status = 'pending'` 的记录。

```js
// 表结构：outbox 就是待发送队列
db.createObjectStore('outbox', { keyPath: 'id', autoIncrement: true })
  .createIndex('by_status', 'status')

// 失败时把写请求落库，而不是丢弃
async function enqueue(db, req) {
  const tx = db.transaction('outbox', 'readwrite')
  tx.objectStore('outbox').add({
    url: req.url,
    method: req.method,
    body: req.body, // 结构化对象直接存，不需要 JSON.stringify
    status: 'pending',
    retries: 0,
    createdAt: Date.now(),
  })
  await txDone(tx)
}

// 恢复在线后重放；队列有上限（几十到几百条），getAll 可以接受
async function flush(db) {
  const tx = db.transaction('outbox', 'readonly')
  const tasks = await toPromise(
    tx.objectStore('outbox').index('by_status').getAll(IDBKeyRange.only('pending')),
  )
  await txDone(tx)
  tasks.sort((a, b) => a.id - b.id) // 索引给的是 status 序，FIFO 还要按主键排

  for (const task of tasks) {
    try {
      await fetch(task.url, { method: task.method, body: JSON.stringify(task.body) })
      const tx2 = db.transaction('outbox', 'readwrite')
      tx2.objectStore('outbox').delete(task.id)
      await txDone(tx2)
    } catch {
      const tx3 = db.transaction('outbox', 'readwrite')
      tx3.objectStore('outbox').put({ ...task, retries: task.retries + 1 })
      await txDone(tx3)
    }
  }
}
```

**要注意的三点**：

- **不要在网络请求外面包事务**。`fetch` 一 `await`，事务就因为没有新请求入队而自动提交，之后再调 `delete` 会抛 `TransactionInactiveError`。发送和写库必须拆成两个事务。
- **幂等**。重放时可能遇到「服务端其实收到了、但响应丢了」，给每条请求带一个客户端生成的 `requestId` 并建**唯一索引**，服务端按它去重。
- **设上限**。队列满了（比如 `200` 条）就丢弃最旧的或提示用户，否则离线一整天会把配额撑爆。

### 场景二：图片、音视频等 `Blob` 缓存

**问题**：商品列表、聊天图片、地图瓦片反复请求同一个资源，`localStorage` 只能存 `Base64`（体积膨胀约 `33%` 且占主线程），完全不可行。

**分析**：`IndexedDB` 可以直接存 `Blob`，写入时由浏览器管理底层文件，不会把整个二进制复制进 `JS` 堆。这类缓存的价值在于「元数据 + 二进制放在一起」——文件大小、最后访问时间、来源 `URL` 都能同一条记录存下，方便做过期清理。

```js
// 主键直接用 url，省掉一次额外查询
db.createObjectStore('images', { keyPath: 'url' })

async function cacheImage(db, url, blob) {
  const tx = db.transaction('images', 'readwrite')
  tx.objectStore('images').put({ url, blob, size: blob.size, savedAt: Date.now() })
  await txDone(tx)
}

async function readImage(db, url) {
  const tx = db.transaction('images', 'readonly')
  const row = await toPromise(tx.objectStore('images').get(url))
  await txDone(tx)
  if (!row) return null
  // 用完必须 revokeObjectURL，否则这块内存一直被占着
  return URL.createObjectURL(row.blob)
}
```

**和 `Cache Storage` 怎么分工**：`Cache Storage` 缓存的是「`Request` → `Response`」这一对，天然适合 `Service Worker` 拦截 `fetch` 做静态资源离线；当你要自己按 `URL` / `hash` 组织、附带业务元数据、或者缓存的对象压根不是 `HTTP` 响应（用户上传的草稿、前端生成的文件）时，用 `IndexedDB` 更顺手。

### 场景三：海量列表的游标分页与索引查询

**问题**：聊天记录、操作日志、离线商品库动辄几万到几十万条。写成 `store.getAll()` 一次全读，等于把整表结构化克隆进内存，主线程直接卡住；用 `slice(offset, offset + 20)` 做分页，底层同样是全量读。

**分析**：`IndexedDB` 的游标是**流式**的——每 `continue()` 一次只取一条，内存占用只和分页大小有关。配合复合索引，可以把扫描范围压到一个连续区间。

```js
// 复合索引：会话内按时间排序
store.createIndex('by_conversation_time', ['conversationId', 'createdAt'])

// 按会话倒序取一页，不依赖 offset
async function pageMessages(db, conversationId, beforeTime = Date.now(), size = 20) {
  const tx = db.transaction('messages', 'readonly')
  const index = tx.objectStore('messages').index('by_conversation_time')
  // 排除 beforeTime 本身，避免翻页时首尾重复
  const range = IDBKeyRange.bound(
    [conversationId, 0],
    [conversationId, beforeTime],
    false,
    true,
  )

  const rows = []
  const request = index.openCursor(range, 'prev')
  request.onsuccess = () => {
    const cursor = request.result
    if (!cursor || rows.length >= size) return
    rows.push(cursor.value)
    cursor.continue()
  }
  await txDone(tx)
  return rows.reverse() // 游标倒序取出，翻回正序展示
}
```

**两个容易被忽略的点**：

- **复合索引只有最左连续前缀能被范围查询命中**。`['conversationId', 'createdAt']` 能服务「某会话 + 时间段」，但只按 `createdAt` 查就退化不了——想两个维度都快，就建两条索引，和 MySQL 联合索引的左前缀规则同理。
- **计数用 `index.count(range)`**，不要捞出全部再 `.length`；总数、未读数这类统计，`count` 只遍历索引不克隆记录。

### 场景四：本地数据集筛选与聚合

**问题**：后台报表页要先拉多个接口的数据做本地合并，用户每改一次筛选条件就全量重算，几十万行数据每算一次都要重新请求或全表遍历。

**分析**：把「数据源」和「视图」拆开——大结果集一次性落库，之后的筛选只走索引区间，聚合用游标累加，内存占用与结果集大小无关。

```js
// 复合索引 ['shopId', 'createdAt']，按店铺 + 时间段取
const range = IDBKeyRange.bound([shopId, startAt], [shopId, endAt])

let count = 0
let amount = 0
const tx = db.transaction('orders', 'readonly')
const request = tx.objectStore('orders').index('by_shop_time').openCursor(range)
request.onsuccess = () => {
  const cursor = request.result
  if (!cursor) return
  count += 1
  amount += cursor.value.amount // 边遍历边累加，不把行留在内存里
  cursor.continue()
}
await txDone(tx)
```

这条路的边界要清楚：`IndexedDB` 的查询能力只到「索引 + 键范围 + 游标」，没有 `JOIN`、没有 `GROUP BY`、没有聚合函数。真要做多维分析，应该上 `SQLite`（WASM + `OPFS`）或 `DuckDB-WASM`，而不是在游标里硬写业务聚合。

### 场景五：编辑器草稿与版本历史

**问题**：富文本、低代码画布、思维导图的文档树动辄几 `MB`，`localStorage` 的 `5MB` 上限和同步写入都扛不住；而且自动保存如果只保留最新一份，用户误删后无法回退。

**分析**：`IndexedDB` 适合「多版本快照」这种写入频繁、需要按时间倒序取最近若干条的数据。做法是**不覆盖**，每次自动保存写一条新记录，`id` 里带上时间戳，再用复合索引取最近 N 个版本，旧版本用游标批量删除。

```js
db.createObjectStore('docVersions', { keyPath: 'id' })
  .createIndex('by_doc_time', ['docId', 'savedAt'])

async function saveVersion(db, docId, snapshot) {
  const tx = db.transaction('docVersions', 'readwrite')
  tx.objectStore('docVersions').put({
    id: `${docId}:${Date.now()}`,
    docId,
    snapshot, // 结构化文档树，几 MB 也能存
    savedAt: Date.now(),
  })
  await txDone(tx)
}
```

这样的组合还有额外收益：**本地落库比网络快一个数量级**，可以先写本地、再异步同步到服务端，即使同步失败，用户的编辑成果也不会丢；恢复时甚至可以拿本地版本和服务端版本做冲突对比。

### 常见坑

| 现象 | 原因 | 对策 |
| --- | --- | --- |
| 抛 `TransactionInactiveError`，提示事务已结束 | 事务在「没有新请求入队」时自动提交，`await fetch()` 之后再发请求就晚了 | 事务内只做 `IndexedDB` 请求；网络请求放到事务外，回来再开新事务 |
| 发版后旧页面报错、升级被卡住 | 旧标签页的连接没关闭，`versionchange` 无人响应 | 监听 `versionchange` 立即 `db.close()`，新连接监听 `blocked` 提示用户刷新 |
| 抛 `DataCloneError` | 存了函数、`Promise`、DOM 节点、`Proxy`（如 Vue 的 `reactive` 对象）、类实例的方法 | 先转纯对象：`toRaw()` / `JSON.parse(JSON.stringify())`，类实例只存字段 |
| 批量导入很慢，页面还卡 | 每条记录一个事务，事务提交是主要开销；大对象的结构化克隆在主线程 | 单事务内批量 `put`（快一个数量级以上）；分片提交，别一次几十万条 |
| 数据莫名消失 | 无痕模式隔离、`Safari` 对长期未访问站点的脚本存储清理、磁盘压力淘汰 | `navigator.storage.persist()` 申请持久化，关键数据必须回写服务端 |
| 抛 `QuotaExceededError` | 超出同源配额 | 写入前用 `navigator.storage.estimate()` 看 `usage / quota`，超限时先清理旧数据 |
| 多个标签页数据不一致 | 每个标签页各自持有连接，没有自动同步机制 | `BroadcastChannel` 广播「数据已变更」，其他页面重新读取 |

### 什么时候不该用

- **只是配置项、开关、少量字符串** → `localStorage` 少一层异步，代码短得多。
- **首屏渲染必须同步拿到的数据** → `IndexedDB` 一定是异步的，无法同步取值，需要骨架屏或服务端直出兜底。
- **需要 `JOIN`、`GROUP BY`、复杂事务** → `IndexedDB` 不是关系库，用 `SQLite`（WASM + `OPFS`）或 `DuckDB-WASM`。
- **需要跨标签页实时共享状态** → 用 `BroadcastChannel` 传消息、`IndexedDB` 只负责落库，两者配合而不是让 `IndexedDB` 兼任通信。

## [DOMContentLoaded](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/DOMContentLoaded_event) & [load](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/load_event) & Finish

**`DOMContentLoaded`、`load` 是标准事件，`Finish` 只是 `Chrome DevTools` `Network` 面板底部状态栏的统计值（不是 `Web API`）。三者都从导航开始计时。**

![Chrome DevTools Network 面板底部状态栏：Finish 1.58 s、DOMContentLoaded 427 ms、Load 481 ms](1.png)

- `DOMContentLoaded`：`HTML` 解析到 `</html>`，且所有 `defer` / `type="module"` 脚本下载并执行完成后触发。不等 `async` 脚本、图片、`iframe`，也不等样式表。
  - 样式表本身不阻塞解析，但会阻塞其后的同步脚本，从而**间接推迟** `DOMContentLoaded`。
  - 「`DOM` 明明已经建完，事件却迟迟不触发」，通常是还有 `defer` / `module` 脚本没下载执行完。

  ```js
  window.addEventListener('DOMContentLoaded', () => {
    console.log('DOMContentLoaded:', performance.now())
  })
  ```

- `load`：页面**依赖资源**（样式表、脚本、图片、`iframe`）全部加载完成后触发。
  - 不等 `XHR` / `fetch` 和 `loading="lazy"` 的图片——接口就绪要等请求自己的回调，不能挂在 `load` 上。
  - `window.onload` 是 `window` 上的事件处理器属性（不是方法），后赋值会覆盖先赋值的；推荐 `addEventListener`，避免覆盖其他 `onload` 处理器。
  - 脚本若在 `load` 之后才执行，再注册 `load` 监听就永远不会触发。

  ```js
  window.addEventListener('load', () => {
    console.log('load:', performance.now())
    // 首页底部的地图、大量图片等重资源，可以在这里初始化
    // 若在 Vue 组件中更新状态，请在 mounted 中监听，并通过组件实例更新
  })
  ```

- `Finish`：从导航开始到**最后一个请求完成**的时刻，统计范围包括 `doc`、`img`、`js`、`css`，以及 `XHR` / `fetch`。
  - `HTTP/1.1` 下同一个域名的并发连接数约 `6` 个（`Chrome` / `Edge` / `Firefox` / `Safari` 都是 `6`，属浏览器实现约定，不是协议规定），请求多了要排队；`HTTP/2` 是单连接多路复用，请求上限由服务端 `SETTINGS_MAX_CONCURRENT_STREAMS`（常见 `100` ~ `128`）决定，不受 `6` 连接限制。
  - 现状：协议由 `TLS` `ALPN` 协商，同一个浏览器对不同站点可能分别走 `HTTP/1.1` / `HTTP/2` / `HTTP/3`。2026 年主流站点以 `HTTP/2` 为主（约占请求量的一半），`HTTP/3` 约占两成，`HTTP/1.1` 主要剩在机器人、`API` 客户端和老旧服务上，`6` 连接限制更多是理解历史的背景知识。

三者的关系：

- `DOMContentLoaded` 早于 `load`，但**差值只等于「解析结束后仍在下载的那部分外部资源」**，不是外部资源的总耗时：资源与解析并行下载，解析到 `</html>` 时可能只剩最后一点，差值接近 `0` 也很常见。
- `Finish` 与 `load` 的差值反映的是**`load` 之后是否还有请求**：两者接近，说明 `load` 后基本没有新请求；`Finish` 明显更大，说明还有埋点、接口、懒加载图片这类长尾请求（图中 `Finish: 1.58 s` 远大于 `Load: 481 ms` 即属此类）。
- `Finish` 略小于 `load` 是正常现象：请求下载完还要解码图片、执行脚本，`load` 才触发。所以**不能用 `Finish` 与 `load` 的差值推断请求量多少**，请求量看 `Network` 面板的请求总数。
- 请求与解析并行（请求由浏览器进程的网络服务处理，解析在渲染进程主线程），但**并非互不相关**：解析时发现的资源会立即发起请求，同步脚本和样式表会阻塞解析，`defer` 脚本会推迟 `DOMContentLoaded`。

要拿到精确时间，用 `PerformanceNavigationTiming` 比 `new Date()` 可靠（`new Date()` 受系统时钟调整影响，且与导航起点不是同一基准）：

```js
const nav = performance.getEntriesByType('navigation')[0]
console.log('DOMContentLoaded 结束', nav.domContentLoadedEventEnd)
console.log('load 结束', nav.loadEventEnd)
console.log('HTML 文档响应结束', nav.responseEnd)
```

`document.readyState` 可以对照验证：解析中为 `loading`，解析完、`DOMContentLoaded` 即将触发为 `interactive`，资源加载完、`load` 即将触发为 `complete`。

## [HTTP缓存](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Caching)

**HTTP 缓存会存储与请求关联的响应，并将存储的响应复用于后续请求**。
可复用性有几个优点。首先，由于不需要将请求传递到源服务器，因此客户端和缓存越近，响应速度就越快。最典型的例子是浏览器本身为浏览器请求存储缓存。
此外，当响应可复用时，源服务器不需要处理请求——因为它不需要解析和路由请求、根据 `cookie` 恢复会话、查询数据库以获取结果或渲染模板引擎。这减少了服务器上的负载。
缓存的正确操作对系统的稳定运行至关重要。

### 强制缓存

缓存按「谁在使用这份副本」分两类：**私有缓存**（浏览器，只服务当前用户）和**共享缓存**（多个用户复用同一份副本，典型是反向代理 `Nginx` / `Varnish` / `Envoy`、`CDN` 边缘节点；公司出口的正向代理也曾是共享缓存，`HTTPS` 普及后基本失效）。代理服务器不一定开缓存，不配置缓存时它只转发请求。

「正向 / 反向」看的是**站在哪一侧**：正向代理代表客户端（浏览器要显式配置，服务器看不到真实客户端），反向代理代表源站（客户端无感知，以为它就是服务器）。

- 方案一：
  - `Expires`：响应头，代表**该资源的过期时间，服务器告诉浏览器**<br/>
    `GMT` 格式的标准时间，如：`Wed, 16 Mar 2022 08:46:11 GMT`<br/>
    在这个时间前缓存有效，但如果本地时间被修改，会导致缓存失效。<br/>
    将 `Expires` 设置为 `-1` 或 `0` 时，它都是**非法的 HTTP 日期**，浏览器会按「已过期」处理，效果是每次加载资源都会请求 `URL`，通过 `Last-Modified` 和 `ETag` 来由服务器判断是否更新。`0` 是 `RFC` 明确举的非法值例子，`-1` 在旧配置中也很常见；两者都依赖浏览器对非法值的容错，更规范的做法是使用 `Cache-Control: no-cache`。
- 方案二：
  - `Cache-Control`：请求/响应头，缓存控制手段，精确控制缓存策略<br/>
    控制相对时间，单位为秒，例如：`max-age=10`，表示**10秒以内，使用缓存到浏览器的资源**<br/>
    若响应中有 `Cache-Control: max-age` 或 `s-maxage`，则以它为准，忽略 `Expires`<br/>
  `Cache-Control`：其他可设置的值：
    - `public`：响应**可以被任何对象（包括：发送请求的客户端，代理服务器等）缓存**，即使是通常不可缓存的内容
    - `private`：响应**只能被单个用户缓存，不能作为共享缓存（即代理服务器不能缓存它。）**，私有缓存可以缓存响应内容，比如：对应用户的本地浏览器
    - `no-cache`：**允许缓存，但每次使用前必须先向原始服务器做协商验证**（即走协商缓存，验证通过才复用本地副本）。注意它不是“不缓存”，完全不存储要用 `no-store`。
    - `no-store`：**不使用任何缓存**。缓存不应存储有关客户端请求或服务器响应的任何内容
    - `max-age=<seconds>`：设置**缓存存储的最大周期，超过这个时间缓存被认为过期（单位秒）**。与`Expires`相反，**时间是相对于请求的时间**。
    - `s-maxage=<seconds>`（`s` = `shared`，共享缓存）：**缓存服务器对资源缓存的最大时间**。**覆盖`max-age`或者`Expires`头，但是仅适用于共享缓存 (比如各个代理)**，私有缓存会忽略它；只写 `s-maxage` 时，浏览器侧就没有明确的有效期。
    - `must-revalidate`：**可以缓存，一旦资源过期（比如已经超过`max-age`）**，在成功向原始服务器验证之前，缓存不能用该资源响应后续请求。
    - `proxy-revalidate`：与 `must-revalidate` 作用相同，但它**仅适用于共享缓存（例如代理），并被私有缓存忽略**。要求缓存服务器针对缓存资源向服务器进行确认。

### 协商缓存（强缓存过期之后会使用协商缓存，协商缓存需要客户端向服务端发送请求，资源未修改则服务端返回 304，否则返回新的资源）

「强缓存过期」指缓存条目超过了新鲜期（`Cache-Control: max-age` 或 `Expires` 指定的时间），变成陈旧（`stale`），**但不会被删除**，只是不能直接复用，此时才走协商缓存。注意 `Cache-Control: no-cache` 与是否过期无关，每次都要验证；`must-revalidate` 则禁止过期后用陈旧的副本顶替。

- 方案一：
  - `Last-Modified`：响应头，资源最近修改时间，由服务器告诉浏览器 `GMT格式`。
  - `If-Modified-Since`：请求头，资源最近修改时间，由浏览器告诉服务器。
    即上次响应时服务器给浏览器的 `Last-Modified`。`If-Modified-Since` 会把 `Last-Modified` 的值发送给服务器，询问服务器在该日期后资源是否有更新，有更新的话就会将新的资源发送回来。
- 方案二：
  - `ETag`：响应头，资源版本标识，**由服务器告诉浏览器**
    `ETag` 的具体生成方式由服务器决定：如果由内容哈希生成，内容变则 `ETag` 变；如果由 `mtime + size` 生成（如 `Nginx` 默认实现），内容变但 `mtime/size` 不变时 `ETag` 可能不变，`mtime` 变而内容不变时 `ETag` 也会变。内容哈希最可靠，`mtime + size` 在多机部署或同一秒内修改时可能失效。
  - `If-None-Match`：请求头，缓存资源标识，**由浏览器告诉服务器**
    即上次请求时，服务器给浏览器的 `ETag`，如果 `If-None-Match` 和资源的 `ETag` 一致，服务器返回 `304`（继续使用本地缓存）。
    `If-None-Match` 会将当前 `ETag` 发送给服务器，询问该资源 `ETag` 是否变动，有变动的话就将新的资源发送回来。并且 `ETag` 优先级比 `Last-Modified` 高。
    若有 `If-None-Match`，则忽略 `If-Modified-Since`，除非服务器不支持 `If-None-Match`。

### better方案

<br/>

一般都是输入网址，访问一个 `html` 文件，`html` 文件引入 `js`、`css` 和图片等资源。
方案：**HTML 使用 `Cache-Control: no-cache`（允许缓存，但每次使用前都向服务器协商），这样每次访问都能拿到最新的 HTML。当 JS/CSS 内容更新时，修改 HTML 中引入的文件名或版本号**。

例如：

```html
<script src="https://test.com/a.js?version=0.0.1"></script>
```

- 首次访问 `html`，下载 `0.0.1` 版本的 `js` 文件
- 再次访问 `html`，`js` 文件的版本还是 `0.0.1`，则使用本地缓存
- 再次访问时，`js` 文件版本变为 `0.0.2`，则下载版本 `0.0.2` 的 `js` 文件
- 如此循环往复

除了版本号，也可以用内容哈希（`content hash`）来区分：值由文件内容算出，内容变则哈希随之变，例如 `app.a1b2c3d4.js`，具体见下文「情况B」。

### 应用实例

<br/>

在实际的网站开发中，线上环境通常会出现 `CSS`、`JS` 更新，若服务器端已更新，而浏览器还是在使用缓存而不同步，将出现页面展示或 `JS` 异常等问题，为了保证浏览器能及时同步资源，我们可以这样做：

- 将 `Cache-Control` 设置为 `no-cache`（或把 `Expires` 设为 `0` / `-1`），意思是**每次使用缓存前都向服务器协商**：浏览器带上 `If-None-Match` / `If-Modified-Since`，服务器与自己的 `ETag` / `Last-Modified` 比对，一致返回 `304`，不一致返回新资源。这样就保证了服务器与浏览器资源文件同步。
  - `Expires` 的 `0` 和 `-1` 都构不成合法 `HTTP` 日期，按 `RFC` 规定会被视为「已过期」（`0` 就是规范举的例子），但可读性差，规范写法仍是 `Cache-Control: no-cache`。
  - 两个校验器通常同时存在（也可以只给一个），并非二选一；都在时 `ETag` 优先——请求里只要有 `If-None-Match` 则 `If-Modified-Since` 就会被忽略。
- 上面的方法虽然同步了，但是也使所有资源文件每次都要访问服务器，重新建立连接本身就有时间损耗。

### 改进如下

<br/>

把**入口 `HTML`** 的 `Cache-Control` 设为 `no-cache`（或较短的 `max-age`），保证每次访问都能拿到最新的资源引用；**其他静态资源**（`JS`、`CSS`、图片等，`URL` 带内容哈希或版本号）的 `max-age` 设得尽量长（常见是一年；有版本号时 `30` 天也够用），正常导航下浏览器会直接使用缓存、连协商都省掉。反之，若把 `HTML` 也设成长缓存，页面里引用的资源就永远换不掉。

资源更新时，改的是**资源自身 URL**，不是页面 `URL`。例如 `https://test.com/app.js?time=1676257395166`，这个参数服务端并不需要处理，作用只是改变缓存键：每次需要客户端同步某个文件时，只改该文件的 `URL` 参数，浏览器发现这是新 `URL`，就不会命中旧缓存。

换 `URL` 有两种写法：写进**文件名或路径**（内容哈希如 `app.a1b2c3d4.js`，或版本目录如 `.../1.11.41/js/main.js`），或者加 `query` 参数（`?time=` / `?v=`）。前者不依赖 `CDN` 配置；后者要求 `CDN` 把 `query string` 计入缓存键，否则不同版本会共用一份 `CDN` 缓存。

这样做的好处是：

- **其他静态资源一直走缓存、不用协商，加载最快；需要更新时只更换 URL，就能让浏览器立刻拿到新文件**。

::: tip 服务端定策略，客户端执行
- 请求头也能带 `Cache-Control`：普通刷新会让浏览器带 `max-age=0` 之类的请求指令去验证，`Ctrl+Shift+R` 或禁用缓存则直接绕过。
- 响应里完全没写 `Cache-Control` 时，浏览器按 `Last-Modified` 距今时间的约 `10%` 做**启发式缓存**，所以 `HTML` 必须显式给 `no-cache`。
- 同一份头在不同缓存上解读不同：`s-maxage` 只对 `CDN`/代理生效，`private` 禁止 `CDN` 缓存，`immutable` 是浏览器扩展指令而非标准指令。
- 前端唯一能自己定义缓存策略的入口是 `Service Worker` 的 `Cache API`（`Workbox`）；`<meta http-equiv="Cache-Control">` 现代浏览器基本忽略。
:::

### 核心原理：URL 作为缓存键

<br/>

浏览器缓存的核心机制是：**将完整的 URL 作为缓存的键(key)**。

- `https://www.test.com/app.js` 和 `https://www.test.com/app.js?time=123456`
- 在浏览器看来，这是**两个完全不同的资源**

### 具体实现流程

#### 1. 长期缓存设置

```http
# 服务器响应头（推荐）
Cache-Control: public, max-age=31536000

# 可选：兼容 HTTP/1.0 缓存；与 max-age 同时存在时以 max-age 为准
Expires: Fri, 31 Dec 2027 23:59:59 GMT
```

#### 2. 文件更新机制

<br/>

**情况A：文件内容不变，只想强制更新**

```html
<!-- 旧版本 -->
<script src="https://www.test.com/app.js?v=1.0.0"></script>

<!-- 新版本 - 只改变参数 -->
<script src="https://www.test.com/app.js?v=1.0.1"></script>
```

**情况B：基于内容生成哈希（更优方案）**

```html
<!-- 文件内容：function hello() { return "hello"; } -->
<script src="https://www.test.com/app.a1b2c3d4.js"></script>

<!-- 文件更新后：function hello() { return "hello world"; } -->
<script src="https://www.test.com/app.e5f6g7h8.js"></script>
```

### 现代前端构建工具的实践

#### Webpack 示例

```javascript
// webpack.config.js
module.exports = {
  output: {
    filename: '[name].[contenthash].js', // 根据文件内容生成哈希
    chunkFilename: '[name].[contenthash].js'
  },
};
```

`Vue CLI 3+` 的生产环境默认就是 `[contenthash:8]`；老项目如果显式配置了 `[hash]` 或 `[chunkhash]`，语法上仍可用，但它们是 `compilation/chunk` 级 `hash`，长期缓存效果不如 `[contenthash]`。

#### 构建结果

```
dist/
├── app.3a4b5c6d.js    # 内容改变，哈希就变
├── vendor.7e8f9a0b.js
└── index.html
```

### 服务器配置

#### Nginx 配置

```nginx
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|webp|avif|woff2?)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

`expires 1y` 已经会生成 `Cache-Control: max-age=31536000` 和 `Expires`；再 `add_header` 会多一条 `Cache-Control`，浏览器会合并，功能正常。若想只保留一条，可改为 `add_header Cache-Control "public, max-age=31536000, immutable";` 并去掉 `expires`。

#### 关键点：`immutable` 标记

```http
Cache-Control: public, max-age=31536000, immutable
```

告诉浏览器：在缓存有效期内，这个资源**永远不会改变**，无需验证。`immutable` 只适用于 **URL 会随内容或发版变化**的资源（内容哈希文件名，或版本号路径），`URL` 固定时不要使用，否则发版后用户可能一年都拿不到新文件。

### 更新传播流程

1. **开发阶段**：文件修改 → 构建工具生成新的哈希文件名
2. **部署阶段**：上传新文件，更新 `HTML` 中的引用
3. **用户访问**：
   - 首次访问或缓存过期：下载所有新资源
   - 已有缓存：继续使用旧版本，直到访问更新后的 `HTML`

### 优势分析

#### 性能优势

- **缓存命中率极高**：未变更的资源永远从缓存读取
- **减少网络请求**：无需 `304` 验证，直接使用缓存
- **并行下载**：浏览器可以同时下载多个永久缓存资源

#### 更新优势

- **精确更新**：只有实际变更的文件需要重新下载
- **零延迟切换**：`HTML` 更新后立即生效
- **版本控制**：通过 `URL` 参数天然支持多版本共存

### 实际应用场景

#### 单页应用(SPA)

```html
<!-- 版本 1.2.3 -->
<script src="/static/js/runtime~main.a1b2c3.js"></script>
<script src="/static/js/main.d4e5f6.js"></script>

<!-- 版本 1.2.4 - 只有 main 文件更新 -->
<script src="/static/js/runtime~main.a1b2c3.js"></script> <!-- 缓存命中 -->
<script src="/static/js/main.g7h8i9.js"></script> <!-- 重新下载 -->
```

#### 第三方库 CDN

```html
<!-- jQuery 固定版本 -->
<script src="https://cdn.jsdelivr.net/npm/jquery@3.6.0/dist/jquery.min.js"></script>
```

### 注意事项

1. **HTML 文件不应长期强缓存**
   ```nginx
   location / {
       index index.html;
       try_files $uri $uri/ =404;
       # 允许缓存，但每次使用前协商：expires -1 会输出 Cache-Control: no-cache
       expires -1;
       # 等价写法：add_header Cache-Control "no-cache";
   }
   ```

2. **确保旧版本清理，但保留回滚窗口**
   - 不要在新版本部署后立刻删除旧哈希文件：仍停留在旧 `HTML` 的用户会请求旧资源，删早了会出现 `404` / `ChunkLoadError`
   - 至少保留几天（覆盖用户可能停留的旧页面），再用 `CI/CD` 定期清理

3. **回滚策略**
   - 保留最近几个版本的文件
   - 快速回滚时只需回退 `HTML` 引用

### 总结

<br/>

这种策略的精妙之处在于：

- **利用 URL 作为缓存键**，通过改变 `URL` 来"欺骗"浏览器下载新内容
- **将缓存控制从 HTTP 头转移到文件名/URL**，实现更精确的控制
- **完美平衡了缓存效率与更新及时性**

实测看到的共性是「`HTML` 不长缓存 + 其他静态资源长缓存」，但 `TTL`（缓存有效期，对应 `max-age`）和「换 `URL` 的方式」各家不同：

| 站点 | `HTML` | `JS` / `CSS` | 图片 | 换 `URL` 的方式 |
| --- | --- | --- | --- | --- |
| 百度 | 不返回缓存头（等效不可缓存） | `max-age=31536000`（`1` 年） | `max-age=31536000`（`1` 年；部分图片 `315360000`，`10` 年） | 文件名内容哈希，如 `ubase_sync-d600f57804.css` |
| 淘宝 | `max-age=0`（`0` 秒，每次协商），`s-maxage` 约 `100~140` 秒（约 `2` 分钟，浮动） | `max-age=2592000`（`30` 天），`s-maxage=86400`（`1` 天） | `max-age=31536000`（`1` 年） | `JS` / `CSS` 路径版本号 `.../1.11.41/`；图片用上传 `ID` |
| Google | `private, max-age=0`（`0` 秒），`Expires: -1`（无效日期，视为过期） | `xjs`：`public, immutable, max-age=31536000`（`1` 年）；`gstatic` 无 `immutable` | `public, max-age=31536000`（`1` 年，无 `immutable`） | 版本化路径 `k=xjs.hd.zh...`；图片文件名无版本 |

再从实际效果看：重载后三家的 `JS` / `CSS` 都直接命中缓存（`transferSize` 为 `0`，无网络请求）；`HTML` 则是百度、Google 全量重下（无校验器，`200`），淘宝带 `If-None-Match` 协商——内容未变返回 `304`，变了返回新的 `200`。头信息与真实行为一致。

所以共性只有两条：`HTML` 不能长缓存、其他静态资源要长缓存；具体 `TTL` 和用「内容哈希」还是「版本号」取决于构建与发布方式，没有唯一标准。这不是「永远最新」的保证——`HTML` 仍要靠 `no-cache` 或短缓存及时协商。

::: tip 延伸阅读
`ETag` 强/弱校验器、`304` 响应规则、`Vary`、`immutable`、`stale-while-revalidate` 见 [Note 9 · 重定向状态码与协商缓存](/http/notes/No.9)。
:::

## 负载均衡的常见类型

负载均衡的核心是按一定策略把流量分发到多台后端服务器，以提升整体吞吐并避免单点故障。按实现形态和作用范围，常见分为**软件负载均衡**（机器级别）、**硬件负载均衡**（集群级别）、**DNS 负载均衡**（地理级别）三类。三者并非互斥，实际架构中常分层组合使用（如 `DNS` 负责地域调度，`LVS` + `Nginx` 负责机房内部转发）。

### 一、软件负载均衡（机器级别）

通过软件实现，常见的有 `LVS`、`Nginx`、`HAProxy`，按工作的协议层次又分四层和七层：

| 层级 | 转发依据 | 能力与特点 | 代表软件 |
| --- | --- | --- | --- |
| 四层负载均衡 | `IP` 地址 + 端口（传输层） | 只根据连接信息做转发分配，不解析应用层内容；吞吐高、延迟低，但无法按 `URL` / 请求头路由 | `LVS`（`Nginx`、`HAProxy` 也可） |
| 七层负载均衡 | `HTTP` 请求头、`URL`、`Host` 等应用层信息 | 可按访问内容把请求转发到特定主机，支持按域名 / 路径 / 请求头路由、`TLS` 卸载、缓存、压缩与内容改写；需解析应用层协议，性能低于四层 | `Nginx`、`HAProxy` |

- `LVS`（Linux Virtual Server）：基于 `Linux` 内核的 `IPVS`，只做四层转发，支持 `DR`（直接路由）、`NAT`、`TUN`（隧道）等转发模式，不解析 `HTTP`。
- `Nginx`、`HAProxy`：四层、七层都支持（`Nginx` 通过 `stream` 模块做四层，`HAProxy` 用 `TCP` 模式做四层、`HTTP` 模式做七层）；`Nginx` 常作为七层入口，健康检查、调度策略等配置见下文。
- 性能量级：`Nginx` 通常为**万级**并发，`LVS` 可达**十万级**（均为经验量级，受硬件、连接类型、是否启用 `HTTPS` 等影响）；生产中常见 `LVS` 做四层、`Nginx` 做七层的组合。

**优点**：

- 便宜、简单灵活：买台主机装好软件、改下配置即可使用，对小型企业或并发量不高的业务足够。
- 高峰期容易扩容：直接增加后端节点即可（同时更新负载均衡配置）。

**缺点**：

- 性能一般：除 `LVS` 这类内核态实现外，`Nginx` / `HAProxy` 多在用户态处理，整体吞吐低于专用硬件。
- 安全防护有限：缺少硬件负载均衡那样的防火墙、专业 `DDoS` 清洗能力，需额外配合系统防火墙、`WAF` 或云防护等（`Nginx` 本身可做基础限流与访问控制）。
- 自身高可用需额外建设：软件负载均衡所在主机可能是单点，通常需用 `Keepalived`（`VRRP`）等做主备 / 多活。

### 二、硬件负载均衡（集群级别）

使用专用硬件设备（应用交付控制器 `ADC`）实现负载均衡，常见的有 `F5`（`BIG-IP`）、`A10`（`Thunder`）等，并非普通交换机。

**优点**：

- 功能强大：支持四层 / 七层、全局负载均衡（`GSLB`），提供全面的负载均衡算法、健康检查、会话保持、`SSL` 卸载与应用加速能力。
- 性能强悍：高端型号可达百万级以上并发，吞吐稳定。
- 附带安全功能：内置防火墙、`WAF`、防 `DDoS` 攻击等能力。

**缺点**：

- 价格高，而且为了高可用通常还要一主一备（双机热备）部署。
- 扩展能力差：容量受设备型号限制，访问量突增超过设备上限时无法动态扩容，只能升级型号或叠加设备。

### 三、DNS 负载均衡（地理级别）

`DNS`（Domain Name System，域名系统）是一个层次化、分散化的互联网资源命名系统，维护域名与资源（例如 `IP` 地址）的映射关系。它最突出的功能是把易于记忆的域名解析为数字化的 `IP` 地址，这一过程称为 `DNS` 查询（`DNS lookup`）；反过来，通过 `IP` 地址查找对应域名的过程称为 `DNS` 反向查询（`rDNS`，依赖 `PTR` 记录，且域名与 `IP` 并非严格一一对应）。

`DNS` 负载均衡通过 `DNS` 解析实现：**同一个域名可以配置多个 `IP` 地址（多条 `A` / `AAAA` 记录）**，把访问分散到不同服务器。常见做法有：

- 轮询 / 权重：返回多条记录轮流分配，或按权重返回不同记录。
- 智能解析：根据用户地理位置、运营商、网络延迟，以及节点负载与健康状态，返回合适的 `IP`。

访问 `baidu.com` 这类大型站点时，背后往往有成千上万台服务器，单台服务器的性能和存储量都难以支撑海量访问。借助 `DNS` 负载均衡，不同地区、不同用户会解析到不同的服务器 `IP`（同一客户端在 `TTL` 缓存期内通常仍拿到同一个 `IP`）。

`DNS` 服务器只负责**返回 `IP`**，并不转发流量，客户端会直接连接目标服务器。因此 `DNS` 负载均衡属于**粗粒度的地理级别调度**，通常作为第一层流量分配，再配合软件 / 硬件负载均衡完成机房内部转发。

**缺点 / 局限**：

- 受 `DNS` 缓存与 `TTL` 影响：`TTL` 长则故障切换慢，`TTL` 短则查询量增大，切换时机不完全可控。
- 健康感知弱：普通 `DNS` 轮询不检查后端健康状态，节点故障后仍可能被解析到，需配合智能 `DNS` 与健康探测才能摘除故障节点。
- 调度粒度粗：标准 `DNS` 不感知实时负载，以「解析」为单位分配；同一用户多次访问可能落到不同节点，需要会话共享等机制配合。
- 无流量代理能力：无法做四 / 七层的内容路由、`SSL` 卸载、缓存等操作。

::: tip 补充
`CDN` 中基于 `DNS` 的全局负载均衡（`GSLB`）与区域负载均衡（`SLB`）见 [Note 2 · CDN](/http/notes/No.2)。云厂商的托管负载均衡（如阿里云 `SLB`、腾讯云 `CLB`、`AWS` 的 `ALB` / `NLB`）本质上是软件 / 硬件负载均衡的云服务化，同样按四层 / 七层划分并支持弹性扩容，生产中已很常见。
:::

> `Nginx` 的 `upstream` 配置与常见负载均衡策略见下文 [正向代理与反向代理](#正向代理与反向代理) 中的「四、Nginx 反向代理与负载均衡」。

## 正向代理与反向代理

### 一、一句话区分：看代理站在哪一侧

给**客户端**做代理的是正向代理，给**服务器**做代理的是反向代理：

```text
正向代理（代表客户端发起请求，浏览器需显式配置代理地址）
客户端 ──请求──▶ 正向代理 ──转发──▶ 目标服务器
                    （隐藏真实客户端，目标服务器只知道代理的 IP）

反向代理（代表源站接收请求，客户端无感知）
客户端 ──请求──▶ 反向代理 ──按策略分发──▶ 内网服务器集群
                    （隐藏真实服务器，客户端以为反向代理就是服务器）
```

| 对比项 | 正向代理（Forward Proxy） | 反向代理（Reverse Proxy） |
|--|--|--|
| 代理对象 | 代表客户端 | 代表源站服务器 |
| 部署位置 | 通常靠近客户端（公司出口、本地网络） | 通常部署在服务端入口（机房边缘、网关） |
| 客户端配置 | 通常需显式配置代理服务器 IP 和端口（透明代理除外） | 无需任何配置，访问域名即可 |
| 目标服务器是否知情 | 服务器通常不知道真实客户端是谁 | 客户端不知道真实服务器是谁 |
| 隐藏对象 | 隐藏真实客户端，使客户端对服务器不可见 | 隐藏真实服务器，使服务器对客户端不可见 |
| 典型透明性 | 通常对客户端不透明（需要配置；透明代理除外），对服务器透明/隐蔽 | 对客户端透明，对外表现为一台 Web 服务器 |
| 常见形态 | `HTTP` 代理、`SOCKS` 代理、系统代理、企业上网行为网关、透明代理（`VPN` 隧道另见下方说明） | `Nginx` / `Envoy` / `HAProxy`、`CDN` 回源层、`API` 网关 |
| 主要用途 | 访问控制、上网认证、日志审计、突破访问限制、缓存加速 | 负载均衡、隐藏真实 IP、缓存、`HTTPS` 卸载、`WAF` 防护 |

### 二、正向代理

正向代理（`Forward Proxy`）是客户端与目标服务器之间的中间服务器。客户端为了访问目标服务器，向代理服务器发起请求并指定目标服务器，由代理服务器向目标服务器转发请求，再把目标服务器返回的内容交还给客户端。

客户端必须设置正向代理服务器，前提是知道代理服务器的 IP 地址和代理程序端口。

**典型用途：**

- **突破访问限制**：例如公司出口代理、系统代理、`VPN`，访问外部受限网络资源。
- **提高访问速度**：代理服务器可设置较大的本地缓存区，将部分响应保存下来，其他用户再访问相同内容时直接从缓存返回。不过 `HTTPS` 普及后，端到端加密让普通正向代理难以缓存站点内容，缓存能力已大幅弱化。
- **对客户端访问授权与上网认证**：企业通过代理完成认证、准入控制和权限分级。
- **记录访问审计与隐藏客户端 IP**：做上网行为管理，同时对目标服务器隐藏内网真实客户端地址。

**前端开发中的正向代理：**

- 浏览器/系统代理、`curl -x http://127.0.0.1:7890` 属于正向代理。
- 注意：`Vite` / `webpack-dev-server` 的 `proxy` 配置**不是正向代理**，它由开发服务器接收浏览器请求并转发到后端，浏览器的视角把它当作源站、无需配置代理，属于本地反向代理（见下文反向代理部分）。

> `VPN` 与 `HTTP` 正向代理并不等同：`VPN` 在更底层建立加密隧道（网络层/传输层），不局限于 `HTTP`；而 `HTTP` 正向代理工作在应用层，`HTTPS` 请求通过 `CONNECT` 建立隧道透传。

### 三、反向代理

反向代理（`Reverse Proxy`）以代理服务器的形式接收来自 `Internet` 的连接请求，然后把请求转发给内部网络上的服务器，并将内部服务器返回的结果返回给请求方。对外它表现为一台普通的服务器，访问者并不知道自己访问的是代理，也不需要客户端做任何配置。

现在几乎所有大型网站都部署了反向代理，`Nginx` 是常用实现之一。

**典型用途：**

- **对客户端隐藏服务器真实 IP**：源站只允许反向代理访问，降低源站直接暴露的风险。
- **负载均衡**：根据后端真实服务器的负载情况，把请求分发到不同服务器；`Nginx` 实现负载均衡通常通过 `upstream` 配置后端服务器集群。
- **提高访问速度**：反向代理可为静态内容以及短时间有大量访问的动态内容提供共享缓存（配合 `Cache-Control` 的 `public` / `s-maxage` 等指令，详见上文 HTTP 缓存）。
- **提供安全保障**：作为应用层防火墙（`WAF`），防护基于 `Web` 的攻击（如 `DoS` / `DDoS`、常见注入探测），便于统一排查；还可以为后端服务器统一提供 `HTTPS` 加密和 `SSL` 加速（`SSL` 终端代理），以及 `HTTP` 访问认证。
- **跨域处理**：生产环境常用反向代理把 `API` 与前端页面收敛到同一域名下，浏览器视角同源；详见 [Note 3 · 浏览器的跨域](/http/notes/No.3)。
- **金丝雀/灰度发布**：按域名、路径、请求头或权重把流量切分到不同后端版本。

**前端开发中的反向代理：**

- `Vite` / `webpack-dev-server` 的 `proxy` 配置：开发服务器作为本地反向代理，把 `/api` 等请求转发到后端，使浏览器视角保持同源，从而解决本地开发的跨域问题（详见 [Note 3 · 浏览器的跨域](/http/notes/No.3)）。

### 四、Nginx 反向代理与负载均衡

#### 1. 基础反向代理配置

```nginx
server {
    listen 80;
    server_name example.com;

    location /api/ {
        proxy_pass http://127.0.0.1:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### 2. 负载均衡配置

`Nginx` 通过 `upstream` 定义后端服务器集群，把请求按策略转发：

```nginx
upstream app_cluster {
    least_conn;
    server 10.0.0.11:8080 weight=3 max_fails=2 fail_timeout=10s;
    server 10.0.0.12:8080 weight=1;
    keepalive 32;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://app_cluster;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### 3. 常见负载均衡策略

| 策略 | 配置方式 | 特点与适用场景 |
|--|--|--|
| 轮询（默认） | 不写策略指令 | 按顺序依次分发，适合后端节点性能一致的场景 |
| 加权轮询 | `server ... weight=N` | 按权重分配，适合后端配置不均的集群 |
| `ip_hash` | `ip_hash;` | 按客户端 IP 哈希固定到同一后端，可保持会话粘滞，但 NAT 后大量用户会集中到同一节点 |
| `least_conn` | `least_conn;` | 优先分发给当前连接数最少的后端，适合长连接/请求耗时差异大的场景 |
| `hash` | `hash $request_uri [consistent];` | 按指定键（如 `URL` 或 Cookie）哈希做一致性路由，便于缓存命中 |
| 第三方策略 | `fair` 等 | 需额外模块支持；`fair` 按响应时间分配，旧的 `url_hash` 可用内置 `hash` 替代 |

> `Nginx` 开源版自带被动健康检查：在上游节点于 `fail_timeout` 时间内失败达到 `max_fails` 次后，该节点会被暂时摘除；业务需要主动探测时通常配合 `nginx_upstream_check_module` 等第三方模块或改用 `HAProxy` / `Envoy`。

### 五、使用反向代理时的常见注意事项

- **真实客户端 IP**：经由反向代理后，后端默认看到的 `REMOTE_ADDR` 是代理 IP，需要通过 `X-Real-IP` / `X-Forwarded-For` 传递；`X-Forwarded-For` 可被客户端伪造前缀，服务端只应信任自己代理链写入的部分，并配置哪些代理跳数可信。
- **`Host` 头与协议**：`proxy_set_header Host $host` 影响后端生成的重定向地址、Cookie 域与虚拟主机匹配；`X-Forwarded-Proto` 用于让后端知道原始请求是 `HTTP` 还是 `HTTPS`。
- **`HTTPS` 卸载与回源**：可以是 `SSL` 终端代理（浏览器到代理加密、代理到内网走明文 `HTTP`），也可以透传 `TLS`；后端生成绝对地址时要正确读取代理头，避免出现 `http://` 混合内容。
- **`WebSocket` 升级**：代理必须转发 `Upgrade` / `Connection` 头，并把上游 `HTTP` 版本设为 `1.1`，否则 `WebSocket` 握手会失败。
- **缓存边界**：反向代理是共享缓存，响应带 `private` / `no-store` 时不能被代理缓存；`s-maxage`、`proxy-revalidate` 只对代理这类共享缓存生效。代理服务器不配置缓存时，只做转发。
- **跨域配置**：使用反向代理让前后端同源是生产常用方案之一，但代理不会替你自动加 `CORS` 头，需要跨源访问时仍要按 `CORS` 规范处理（详见 [Note 8 · CORS 深入](/http/notes/No.8)）。
