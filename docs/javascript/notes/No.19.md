# Note 19

<va-back-top />

## `Promise` & `async/await`

`Promise` 和 `async/await` 都是用于处理异步操作的方案，它们不是对立的，而是相辅相成的。`async/await` 是基于 `Promise` 的语法糖，让它用起来更像同步代码。

### 核心概念

1. **Promise（承诺）**
  * **是什么**：一个表示异步操作最终完成或失败的对象。它代表一个尚未完成但预计在未来完成的操作的值。
  * **状态**：有三种状态：`pending`（进行中）、`fulfilled`（已成功）、`rejected`（已失败）。状态一旦改变，就不可逆转。
  * **方法**：使用 `.then()` 来处理成功的情况，使用 `.catch()` 来处理失败的情况，使用 `.finally()` 来执行无论成功失败都需要执行的操作。

2. **async / await**
  * **是什么**：`ES2017` 引入的语法，它允许你以编写同步代码的方式来编写异步代码。它**没有取代 Promise**，而是在其之上进行了封装。
  * **`async`**：用于声明一个函数是异步的。这个函数的返回值会自动被包装成一个 `Promise`。
  * **`await`**：只能用在 `async` 函数内部。它用于“等待”一个 `Promise` 完成并返回其结果。在 `await` 表达式之后，代码会暂停执行（但不会阻塞整个线程），直到 `Promise` 被解决（`fulfilled` 或 `rejected`）。

### 代码写法对比

#### 使用 `Promise`（`.then` 链式调用）

```js
function getUser(userId) {
  return new Promise((resolve) => {
    setTimeout(() => resolve({ id: userId, name: 'John' }), 1000);
  });
}

function getOrders(username) {
  return new Promise((resolve) => {
    setTimeout(() => resolve(['order1', 'order2']), 1000);
  });
}

// 使用 .then 链式调用
getUser(123)
  .then(user => {
    console.log('User:', user);
    return getOrders(user.name); // 返回一个新的 Promise
  })
  .then(orders => {
    console.log('Orders:', orders);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

**特点**：
* 通过链式调用将多个异步操作连接起来。
* 每个 `.then` 返回一个新的 `Promise`，使得链式调用成为可能。
* 错误通过一个 `.catch` 统一处理。

#### 使用 `async/await`

```js
// 使用 async/await
async function fetchUserAndOrders() {
  try {
    const user = await getUser(123)
    console.log('User:', user)

    const orders = await getOrders(user.name)
    console.log('Orders:', orders)
  } catch (error) {
    console.error('Error:', error)
  }
}

fetchUserAndOrders()
```

**特点**：
* 代码是“纵向”发展的，看起来非常像同步代码，可读性更高。
* `await` 会“暂停”函数的执行，直到 `getUser(123)` 这个 `Promise` 完成，然后将结果赋给 `user` 变量。
* 使用标准的 `try...catch` 块来进行错误处理，这对有其他编程语言背景的开发者更友好。

### 主要区别总结

| 特性 | Promise | async / await |
| :--- | :--- | :--- |
| **代码风格** | 链式调用（`.then`），横向发展，回调风格 | 同步写法，纵向发展，更清晰简洁 |
| **可读性** | 在处理复杂异步流程时，链式调用可能变得冗长和难以阅读（回调地狱的改良版） | **极高**。逻辑流程一目了然，尤其是在有条件的异步操作或循环中 |
| **错误处理** | 使用 `.catch()` 方法，可以链式捕获错误 | 使用标准的 `try...catch` 语句，能捕获同步和异步错误 |
| **调试** | 由于是链式调用，`.then` 块中的错误堆栈可能不直观 | 调试体验更好，因为代码就像同步代码一样，可以逐行执行 |
| **变量作用域** | 每个 `.then` 块都有自己的作用域，需要传递数据 | 整个 `async` 函数是一个作用域，前面 `await` 的结果可以直接在后面使用 |

### 优势和劣势

#### `Promise` 的优势

* 是异步编程的基石，所有现代异步`API`（如 `fetch`）都基于它。
* 可以处理一些 `async/await` 不擅长的场景，例如 `Promise.all`、`Promise.race` 等并行操作。

#### `async/await` 的优势

* **彻底解决了“回调地狱”问题**，代码直观易懂。
* **错误处理机制更强大、统一**（`try/catch`）。
* **调试体验**远胜于 `Promise` 链。

#### `async/await` 的潜在陷阱

1. **`await` 会阻塞，但仅限于当前 `async` 函数内部**。如果多个异步操作没有依赖关系，使用 `await` 会让它们串行执行，降低效率。

  ```js
  // 低效：串行执行，总共需要2秒
  const user = await getUser(userId)
  const orders = await getOrders(userId)

  // 高效：并行执行，总共只需要1秒（变量不能与上面重名）
  const [userParallel, ordersParallel] = await Promise.all([getUser(userId), getOrders(userId)])
  ```

2. **忘记 `await`**：在需要等待结果的地方忘记写 `await`，会导致得到的是一个 `Promise` 对象而不是实际值，这是常见的错误来源。
3. **错误容易被忽略**：如果不使用 `try...catch` 包裹 `await`，`Promise` 的拒绝（`rejection`）将不会被处理，可能导致难以追踪的 `bug`。

### 结论

<br/>

**`async/await` 是比 `Promise` 更高级的语法，它的出现是为了让开发者更舒服、更高效地编写异步代码。**

它们的关系可以类比为：
* **Promise** 是机器语言（提供基础能力）。
* **async/await** 是高级编程语言（基于基础能力，提供更友好的语法）。

在实际开发中，你应该：
* **优先使用 `async/await`** 来编写主要的异步逻辑，因为它更清晰、更易维护。
* 同时，**必须深入理解 `Promise`**，因为 `async/await` 是基于它的，而且在处理并行异步任务（`Promise.all`）等场景时，仍然需要直接使用 `Promise`。

## [Object.create()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/create)

`Object.create()` 用来**以一个已有对象为原型，创建一个新对象**。

可以这样理解：先造一个**空壳对象**，再把它内部那根「找不到属性时去哪儿找」的指针（`[[Prototype]]`）指向模板。空壳自己没有任何属性，读不到时会自动顺着指针去模板上找。

```js
const animal = {
  type: "animal",
  say() {
    return `I am a ${this.type}`
  },
}

const cat = Object.create(animal) // 空壳，原型指向 animal
cat.type = "cat" // 这个属性加在 cat 自己身上

console.log(cat.say()) // "I am a cat" —— say 是从 animal 借来的
console.log(Object.keys(cat)) // ["type"] —— 自身属性只有 type
console.log(Object.getPrototypeOf(cat) === animal) // true
```

两点要留意：

- 这是**借用**，不是拷贝。改 `animal` 上的方法，所有以它为原型的对象会一起变。
- `for...in` 能遍历到继承来的 `say`，但 `Object.keys()` 只返回自身可枚举属性，所以只有 `["type"]`。

### 语法

```js
Object.create(proto)
Object.create(proto, propertiesObject)
```

### 参数

| 参数 | 类型 | 说明 |
|--|--|--|
| `proto` | `object \| null` | 新对象的原型，**只能**是对象或 `null` |
| `propertiesObject` <va-tag :bordered="false" color="cyan">可选</va-tag> | `object` | 属性描述符集合，创建时就给新对象定义好自身属性，等价于 `Object.defineProperties()` 的第二个参数 |

### 返回值

<br/>

一个新对象：`[[Prototype]]` 指向 `proto`，自身属性由 `propertiesObject` 定义（不传则没有任何自身属性）。

### 异常

`proto` 只能是对象或 `null`，传其它类型（数字、字符串、`undefined` 等）都会抛 `TypeError`：

```js
Object.create(null) // ✅ 合法：得到一个没有原型链的对象
Object.create({}) // ✅ 合法

Object.create(1) // TypeError: Object prototype may only be an Object or null
Object.create("abc") // TypeError
```

### 三个最常用的场景

#### 1. 以模板对象为原型：共享，而不是复制

```js
const base = { greet: () => "hi" }

const a = Object.create(base)
const b = Object.create(base)

console.log(a.greet()) // "hi"
console.log(Object.getPrototypeOf(a) === Object.getPrototypeOf(b)) // true，同一个模板

base.greet = () => "hello" // 只改一次模板
console.log(b.greet()) // "hello"，b 自己没动也跟着变
```

方法只存在模板上一份，所有实例共享，这是省内存的有意设计。

#### 2. `Object.create(null)`：纯净字典

普通对象会从 `Object.prototype` 继承一批属性，拿来当哈希表时容易误判：

```js
const normal = {}
console.log("toString" in normal) // true —— 一行都没写
console.log("constructor" in normal) // true

const dict = Object.create(null) // 没有任何原型
console.log("toString" in dict) // false ✅
console.log(dict.hasOwnProperty) // undefined —— 连这个方法都没有
```

代价是 `toString`、`hasOwnProperty` 这些一概没有：判断自身属性要用 `Object.hasOwn(dict, key)`；想打印它只能用 `JSON.stringify(dict)`，`String(dict)` 或模板字符串会直接抛 `TypeError`。

#### 3. `propertiesObject`：创建时预设属性行为

第二个参数不是「初始值」，而是**属性描述符**——用来控制属性能不能改、能不能枚举、能不能删。最常用的是把某些属性藏起来：

```js
const base = { color: "red" }

const box = Object.create(base, {
  size: { value: 10, enumerable: true }, // 自身属性，可枚举
  secret: { value: "hidden", enumerable: false }, // 自身属性，不可枚举
})

console.log(box.color) // "red" —— 来自原型
console.log(box.secret) // "hidden" —— 自身属性，照样能读
console.log(Object.keys(box)) // ["size"] —— 遍历不到 secret，也遍历不到原型上的 color
```

描述符支持的字段：

| 字段 | 在 `Object.create` 中的默认值 | 作用 |
|--|--|--|
| `value` | `undefined` | 属性值 |
| `writable` | `false` | 能否被重新赋值 |
| `enumerable` | `false` | 能否被 `for...in` / `Object.keys` 枚举 |
| `configurable` | `false` | 能否被删除或重新定义 |

> 这里所有开关默认都是「关」，与对象字面量 `{ a: 1 }`（三个开关全开）**恰好相反**，是最容易踩的坑：上面 `box.size` 是不可写、不可删除的，`box.size = 20` 在非严格模式下静默失败。

### 类式继承（`class` 出现前的经典写法）

在 `ES6` 的 `class` 之前，搭原型链的标准手段就是 `Object.create()`：把子类的 `prototype` 换成一个「以父类 `prototype` 为原型的新对象」。下面的例子演示如何用它实现单继承：

```js
// Shape —— 父类
function Shape() {
  this.x = 0
  this.y = 0
}

// 父类方法
Shape.prototype.move = function (x, y) {
  this.x += x
  this.y += y
  console.info("Shape moved.")
}

// Rectangle —— 子类
function Rectangle() {
  Shape.call(this) // 借用父类构造函数，拿到父类的实例属性
}

// 关键一步：让 Rectangle.prototype 的原型指向 Shape.prototype
Rectangle.prototype = Object.create(Shape.prototype, {
  // 直接赋值会把 constructor 也一起换掉（变成继承自 Shape.prototype.constructor），
  // 所以顺手补一个指回 Rectangle 的 constructor
  constructor: {
    value: Rectangle,
    enumerable: false,
    writable: true,
    configurable: true,
  },
})

const rect = new Rectangle()

console.log("rect 是 Rectangle 类的实例吗？", rect instanceof Rectangle) // true
console.log("rect 是 Shape 类的实例吗？", rect instanceof Shape) // true
rect.move(1, 1) // 打印 "Shape moved."
```

这段代码有三个已知的坑：

- **`constructor` 会丢**：执行 `Rectangle.prototype = Object.create(Shape.prototype)` 后，`rect.constructor` 指向 `Shape`，必须像上面那样手动补回，否则依赖 `constructor` 做类型判断的代码会出错。
- **别用 `Object.setPrototypeOf()` 代替**：`Object.create` 是「创建时就把原型定好」，`setPrototypeOf` 是「事后改已有对象的原型」，后者会让引擎已做好的内联缓存失效、拖慢属性访问，只在确实需要动态改原型时才用。
- **现代代码优先用 `class`**：`class Rectangle extends Shape {}` 一行就能完成上面的全部工作，还不必操心 `constructor` 丢失。

### 小结：几种创建对象的方式

| 方式 | 新对象的原型 | 典型用途 |
|--|--|--|
| `{}` / `new Object()` | `Object.prototype` | 普通对象 |
| `new Foo()` | `Foo.prototype` | 需要构造函数初始化实例状态 |
| `Object.create(proto)` | 指定的 `proto` | 显式搭原型链、共享方法 |
| `Object.create(null)` | 无 | 纯数据字典、缓存表 |
| `class Foo` + `new` | `Foo.prototype` | 现代继承写法 |

## Promise 并发组合：`all` / `allSettled` / `race` / `any`

`Promise` 只负责表示「一个异步结果」，真正做并发调度靠的是四个静态方法。它们的差别可以收敛成两个问题：**要等几个**、**失败时怎么办**。

| 方法 | 成功条件 | 返回形态 | 失败行为 | 结果顺序 | 兼容性 |
|--|--|--|--|--|--|
| `Promise.all` | 全部成功 | `T[]` | 任一 `reject` 立即 `reject`，其余**不会停止** | 与入参一致 | `ES2015` |
| `Promise.allSettled` | 全部结束 | `{ status, value \| reason }[]` | **永不 reject** | 与入参一致 | `ES2020` |
| `Promise.race` | 任一 `settled` | 首个 `settled` 的值或错误 | 首个是 `rejected` 则整体 `reject` | 无保证 | `ES2015` |
| `Promise.any` | 任一 `fulfilled` | 首个成功的值 | 全部失败抛 `AggregateError` | 无保证 | `ES2021` |

一句话记忆：

- `all` 求「齐」：缺一个就散伙
- `allSettled` 求「全」：好坏都收，从不翻脸
- `race` 求「快」：第一个出结果的说了算，不分好坏
- `any` 求「成」：第一个成功的说了算，全败才失败

> 四个方法都**不会取消**已发出的任务。`all` / `race` 的「提前结束」只是不再等待，底层请求仍在跑。

### 最小示例

下面统一用这两个辅助函数模拟异步结果：

```js
const delay = (ms, value) => new Promise((resolve) => setTimeout(() => resolve(value), ms))
const fail = (ms, msg) => new Promise((_, reject) => setTimeout(() => reject(new Error(msg)), ms))
```

#### `Promise.all`：全部成功才返回

```js
const results = await Promise.all([delay(200, "user"), delay(300, "orders")])
// 约 300ms 后得到 ["user", "orders"]，顺序与入参一致，与谁先完成无关

await Promise.all([delay(100, "ok"), fail(100, "boom")])
// 抛 Error: boom，另一个已成功的结果被丢弃
```

#### `Promise.allSettled`：全部结束才返回

```js
const results = await Promise.allSettled([delay(100, "ok"), fail(100, "boom")])
// [
//   { status: "fulfilled", value: "ok" },
//   { status: "rejected", reason: Error: boom }
// ]
```

#### `Promise.race`：第一个 settled 就返回

```js
const first = await Promise.race([delay(300, "慢"), delay(100, "快")])
// "快"

await Promise.race([fail(100, "先失败"), delay(300, "后成功")])
// 抛 Error: 先失败 —— race 不挑好坏
```

#### `Promise.any`：第一个 fulfilled 就返回

```js
const first = await Promise.any([fail(100, "A 挂了"), delay(200, "B 成功")])
// "B 成功" —— 忽略失败，等第一个成功的

await Promise.any([fail(100, "A"), fail(100, "B")])
// 抛 AggregateError，具体错误在 err.errors 里
```

#### 空数组的行为（易忽略）

| 调用 | 结果 |
|--|--|
| `Promise.all([])` | 立即 resolve 为 `[]` |
| `Promise.allSettled([])` | 立即 resolve 为 `[]` |
| `Promise.race([])` | **永远 pending**，后续 `await` 永久挂起 |
| `Promise.any([])` | 立即 reject `AggregateError` |

### 怎么选

| 需求 | 选 |
|--|--|
| 多个接口数据都要，缺一不可 | `Promise.all` |
| 批量上报 / 清理，个别失败不影响整体 | `Promise.allSettled` |
| 超时控制、多源竞速取最快 | `Promise.race` |
| 多镜像 / 多 CDN，只要有一个成功就行 | `Promise.any` |
| 一次别发太多，要控制并发数 | 分批 `Promise.all`（见下文） |

### 经典场景

#### 1. 并行取数：串行改并行

```js
// ❌ 串行：200 + 300 + 150 ≈ 650ms
const user = await fetchUser(id)
const orders = await fetchOrders(id)
const prefs = await fetchPrefs(id)

// ✅ 并行：≈ 300ms，取三者中最慢的一个
const [user, orders, prefs] = await Promise.all([fetchUser(id), fetchOrders(id), fetchPrefs(id)])
```

前提是三者**互不依赖**。若要用 `user` 的结果才能查 `orders`，就必须串行——这是最常见的「为了并行而改错」的场景。

#### 2. 超时控制：`race` 只能「不等」，要真取消得靠 `AbortController`

```js
function fetchWithTimeout(url, timeout = 5000) {
  const controller = new AbortController()
  const timer = setTimeout(() => controller.abort(), timeout)

  return fetch(url, { signal: controller.signal }).finally(() => clearTimeout(timer))
}
```

对比只用 `race` 的写法：

```js
// ⚠️ 到点就往下走，但原请求仍在后台跑，连接不释放
await Promise.race([fetch(url), delay(5000).then(() => { throw new Error("超时") })])
```

如果坚持用 `race`，务必在超时分支里调用 `controller.abort()`，否则只是「不再等」，而不是「已取消」。

#### 3. 批量容错：`allSettled` 的正确姿势

```js
const results = await Promise.allSettled(ids.map((id) => report(id)))

const okCount = results.filter((r) => r.status === "fulfilled").length
const errors = results.filter((r) => r.status === "rejected").map((r) => r.reason)
```

常见反例：先给每个 `promise` 挂 `.catch()` 再交给 `allSettled`：

```js
// ❌ catch 已把失败转成 fulfilled，allSettled 拿到的 status 永远是 "fulfilled"
const results = await Promise.allSettled(tasks.map((task) => task().catch((e) => ({ error: e }))))
// results.some((r) => r.status === "rejected") 恒为 false
```

想要容错信息，就**直接传原始 promise**；想自定义失败后的返回值，才用 `catch` 转换——两者别混用，否则 `allSettled` 等于白用。

#### 4. 多源竞速：`Promise.any` 抢快

```js
const cdns = ["https://cdn1.example.com", "https://cdn2.example.com", "https://cdn3.example.com"]

const res = await Promise.any(
  cdns.map((cdn) =>
    fetch(`${cdn}${path}`).then((r) => {
      if (!r.ok) throw new Error(`HTTP ${r.status}`)
      return r
    })
  )
)
```

`any` 会忽略失败的源，只要有一个成功就返回；全部失败才抛 `AggregateError`。相对地，`race` 是「第一个有结果就定案」，第一个失败的源会直接把整体拖垮，抢快场景用错就会经常失败。

#### 5. 有限并发：分批 `all`

```js
async function runInBatches(items, worker, batchSize = 5) {
  const results = []
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize)
    results.push(...(await Promise.all(batch.map(worker))))
  }
  return results
}
```

`Promise.all` **不限制并发数**，`items.map(worker)` 会同时发出全部请求。分批后批与批之间串行，总耗时约等于「批次数 × 最慢的那批」。

### 常见坑

| 坑 | 现象 | 正确做法 |
|--|--|--|
| `all` 一败全败 | 某个 `reject` 后，其他请求仍在跑但结果被丢弃 | 需要保留部分结果 → 用 `allSettled` |
| 未处理的 `rejection` | `all` 提前 `reject`，其余 `promise` 的失败可能无人接管 | 给每个 `promise` 挂 `catch`，或改用 `allSettled` |
| `race` 超时不取消 | 请求继续占用连接与带宽 | 配合 `AbortController` |
| `race` 用 `null` 兜底 | 无法区分「超时」和「数据本身就是 `null`」 | 用哨兵对象，或让超时分支 `throw` |
| `allSettled` 前先 `catch` | 结果永远 `fulfilled`，容错信息丢失 | 直接传原始 `promise` |
| `any` 全失败 | 只看到一句笼统的 `AggregateError` | 读 `err.errors` 逐个排查 |
| `race([])` | 永远 `pending`，后续 `await` 永久挂起 | 空数组场景提前判空 |
| 误以为按完成顺序返回 | `all` / `allSettled` 始终按**入参顺序**返回结果 | 需要按完成顺序处理，用 `for await` 或逐个 `race` |

### 要点速记

| 方法 | 一句话 | 失败时 |
|--|--|--|
| `Promise.all` | 全成功才成功 | 最快失败，其余结果丢弃 |
| `Promise.allSettled` | 好坏都要，等全部结束 | 从不失败 |
| `Promise.race` | 第一个出结果就定案，不分好坏 | 首个 `rejected` 则失败 |
| `Promise.any` | 第一个成功就定案 | 全败抛 `AggregateError` |

> 兼容性：`all` / `race` 是 `ES2015`；`allSettled` 是 `ES2020`（Chrome 76+ / Safari 13+）；`any` 是 `ES2021`（Chrome 85+ / Safari 14+）。目标环境更旧时需要 polyfill，或退回手写计数器实现。
