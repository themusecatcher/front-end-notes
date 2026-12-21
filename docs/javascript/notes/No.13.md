# Note 13

<va-back-top />

## [Element: contextmenu event](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/contextmenu_event) 禁止网页响应用户点击鼠标右键

`contextmenu` 事件会在用户尝试打开上下文菜单时被触发。该事件通常在鼠标点击右键或者按下键盘上的菜单键时被触发，如果使用菜单键，该上下文菜单会被展示 到所聚焦元素的左下角，但是如果该元素是一棵 `DOM` 树的话，上下文菜单便会展示在当前这一行的左下角。

任何没有被禁用的鼠标右击事件 (通过调用事件的 `preventDefault()` 方法) 将会使得 `contextmenu` 事件在目标元素上被触发。

```js
// 禁用整个页面对于 contextmenu 事件的响应
document.addEventListener('contextmenu', (event) => {
  event.preventDefault()
})
```

## 获取目标元素最近的可滚动父元素并监听其滚动事件

```vue
<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'
const targetRef = ref<HTMLElement | null>(null)
const scrollTarget = ref<HTMLElement | null>(null)
onMounted(() => {
  observeScroll()
})
onBeforeUnmount(() => {
  // 组件卸载时 DOM 会自动销毁，这里只需要清理监听
  cleanup()
})
function cleanup() {
  scrollTarget.value && scrollTarget.value.removeEventListener('scroll', scrollEvent)
  scrollTarget.value = null
}
function scrollEvent (e: Event) {
  // e.target 的类型是 EventTarget，TS 下需要断言成 HTMLElement
  const el = e.target as HTMLElement
  console.log('scrollTop', el.scrollTop)
  console.log('scrollLeft', el.scrollLeft)
}
// 监听可滚动父元素的滚动事件
function observeScroll() {
  cleanup()
  scrollTarget.value = getScrollParent(targetRef.value)
  scrollTarget.value && scrollTarget.value.addEventListener('scroll', scrollEvent)
}
function getParentElement(el: HTMLElement): HTMLElement | null {
  // Document
  if (el === document.documentElement) return null
  return el.parentElement
}
function getScrollParent(el: HTMLElement | null): HTMLElement | null {
  if (el === null) return null
  const parentElement = getParentElement(el)
  if (parentElement === null) return null
  // Document
  if (parentElement === document.documentElement) return document.documentElement
  const isScrollable = (el: HTMLElement): boolean => {
    const { overflow, overflowX, overflowY } = getComputedStyle(el)
    return /(auto|scroll|overlay)/.test(overflow + overflowY + overflowX)
  }
  // Element
  if (isScrollable(parentElement)) return parentElement
  return getScrollParent(parentElement)
}
</script>
```

## [overflow](https://developer.mozilla.org/zh-CN/docs/Web/CSS/overflow) 属性

`overflow` 是 `CSS` 的简写属性，其设置了元素溢出时所需的行为——即当元素的内容太大而无法适应它的区块格式化上下文时。

### 构成的属性

这个属性是以下 CSS 属性的简写：

- [overflow-x](https://developer.mozilla.org/zh-CN/docs/Web/CSS/overflow-x)
- [overflow-y](https://developer.mozilla.org/zh-CN/docs/Web/CSS/overflow-y)

### 默认值

`visible` // 等价于 `overflow-y: visible` 和 `overflow-x: visible`

### 示例

```vue
<script setup lang="ts">
import { ref, onMounted } from 'vue'
const testRef = ref()
onMounted(() => {
  const style = window.getComputedStyle(testRef.value)
  console.log('style', style)
  console.log('overflow', style.overflow) // scroll auto
  console.log('overflowX', style.overflowX) // scroll
  console.log('overflowY', style.overflowY) // auto
})
</script>
<template>
  <div class="test" ref="testRef"></div>
</template>
<style lang="less" scoped>
.test {
  overflow-x: scroll; // 其中一个为 scroll，则另一个默认为 auto
}
</style>
```

## [Document：scroll 事件](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/scroll_event) 和 [Element：滚轮事件 wheel](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/wheel_event)

### `scroll` 事件

<br/>

当文档视图滚动后，`scroll` 事件就会触发。要检测滚动何时结束，请参阅 `Document：scrollend` 事件。关于元素滚动，请参见 `Element：scroll` 事件。

- 语法

  ```ts
  target.addEventListener('scroll', (event: Event) => {})
  onscroll = (event: Event) => {}
  ```

### `wheel` 事件

<br/>

滚轮（`wheel`）事件会在滚动鼠标滚轮或操作其他类似输入设备时触发。滚轮事件取代了已被弃用的非标准 `mousewheel` 事件。

::: tip 备注
不要将滚轮事件与 `scroll` 事件混淆。滚轮事件的默认行为是取决于实现的，所以不一定会触发 `scroll` 事件。
即便如此，滚轮事件的 `delta*` 值也不一定能反映文档内容的实际滚动方向。因此，请不要依赖滚轮事件的 `delta*`
值来获得滚动方向。请通过检测目标的 `scroll` 事件的 `scrollLeft` 和 `scrollTop` 这两个值代替。
:::

- 语法

  ```ts
  addEventListener('wheel', (event: WheelEvent) => {})
  onwheel = (event) => {}
  ```

- 事件属性

  - `WheelEvent.deltaX` <va-tag :bordered="false" color="cyan">只读</va-tag>
    返回一个浮点数（`double`），表示水平方向的滚动量。

  - `WheelEvent.deltaY` <va-tag :bordered="false" color="cyan">只读</va-tag>
    返回一个浮点数（`double`），表示垂直方向的滚动量。

  - `WheelEvent.deltaZ` <va-tag :bordered="false" color="cyan">只读</va-tag>
    返回一个浮点数（`double`）表示 `z` 轴方向的滚动量。

  - `WheelEvent.deltaMode` <va-tag :bordered="false" color="cyan">只读</va-tag>
    返回一个无符号长整型数（`unsigned long`），表示 `delta*` 值滚动量的单位。允许的值为：

    常量 | 值 | 描述
    :--- | :--- | :---
    WheelEvent.DOM_DELTA_PIXEL | 0x00 | `delta*` 值以像素为单位
    WheelEvent.DOM_DELTA_LINE | 0x01 | `delta*` 值以行为单位。每次鼠标单击都会滚动一行内容，其中行高计算的方法取决于浏览器
    WheelEvent.DOM_DELTA_PAGE | 0x02 | `delta*` 值以页为单位。每次鼠标单击都会滚动一页内容

## [Object.is()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/is)

`Object.is()` 静态方法用规范中的 **SameValue** 算法比较两个值，与 `===` 的结果几乎完全一致，**只在 `±0` 和 `NaN` 上有差异**。

- 语法

  ```ts
  Object.is(value1, value2)
  ```

- 参数

  - `value1`：要比较的第一个值。

  - `value2`：要比较的第二个值。

- 返回值

  一个布尔值，指示两个参数是否为相同的值。

- 描述

  `Object.is()` 确定两个值是否为相同值。如果以下其中一项成立，则两个值相同：

  - 都是 `undefined`
  - 都是 `null`
  - 都是 `true` 或者都是 `false`
  - 都是长度相同、字符相同、顺序相同的字符串
  - 都是相同的对象（意味着两个值都引用了内存中的同一对象）
  - 都是 `BigInt` 且具有相同的数值
  - 都是 `symbol` 且引用相同的 `symbol` 值
  - 都是数字且
    - 都是 `+0`
    - 都是 `-0`
    - 都是 `NaN`
    - 都有相同的值，非零且都不是 `NaN`

上面的列表里，前七项与 `===` 的判定结果完全一致，真正的分界点只在最后一项的数字分支：`===` 把 `-0` 和 `+0` 视为相等、把 `NaN` 视为彼此不相等，`Object.is()` 恰好相反。

### 与 `===` 的差异

只有这 3 组结果不同：

表达式 | `===` | `Object.is()`
:--- | :--- | :---
`NaN === NaN` | `false` | **`true`**
`+0 === -0` | `true` | **`false`**
`0 === -0` | `true` | **`false`**

::: tip 三个易错点

- **对对象是引用比较，不是深比较**：JS 的值要么是原始值，要么是对象引用。原始类型比内容，对象比的是引用是否指向同一个对象（和函数按值传参同理：传对象时复制的是引用）。所以 `Object.is({}, {})` 为 `false`，只有 `Object.is(a, a)` 这种同一引用才为 `true`，不要拿它判断对象内容是否相等。
- **`symbol` 按身份比较**：`Symbol('a') === Symbol('a')` 为 `false`，只有同一个 `symbol` 值才相等。
- **不做类型转换**：`Object.is('1', 1)` 为 `false`，与 `===` 一致；`==` 会先做隐式转换（如 `'' == false` 为 `true`）。

:::

### 三套相等算法

`JavaScript` 内部其实有三套相等语义，混用是很多诡异 bug 的来源：

算法 | `NaN` 与 `NaN` | `+0` 与 `-0` | 对外暴露者
:--- | :--- | :--- | :---
**SameValue** | 相等 | 不相等 | `Object.is()`
**SameValueZero** | 相等 | 相等 | `includes()`、`Map` / `Set` 的键
**IsStrictlyEqual** | 不相等 | 相等 | `===`、`indexOf()`、`switch`

```ts
[NaN].includes(NaN) // true  ← SameValueZero
[NaN].indexOf(NaN) // -1     ← 严格相等
new Map([[NaN, 'a']]).get(NaN) // 'a' ← Map 的键用 SameValueZero
```

### 框架中的用途

两家的更新系统都把「值是否变化」收敛到了同一个判断上，这一层的语义因此直接决定了上层所有 API 的行为。

#### Vue 3：`hasChanged` 是唯一的触发开关

`@vue/shared` 里只有一行：

```ts
export const hasChanged = (value: any, oldValue: any): boolean =>
  !Object.is(value, oldValue)
```

响应式的「变化检测」全部汇聚到这里：

触发点 | 位置
:--- | :---
`ref` / `shallowRef` 赋值 | `reactivity/ref.ts` 的 setter
`reactive` 对象属性赋值 | `reactivity/baseHandlers.ts` 的 `set` 拦截器
`reactive` 的 `Map` / `Set` 增改 | `reactivity/collectionHandlers.ts`
`watch` 回调是否执行 | `reactivity/watch.ts` 的新旧值比对

由此可以推出与 `===` 完全不同的可观测行为：

```ts
const n = ref(NaN)
n.value = NaN // 不触发更新：Object.is(NaN, NaN) 为 true

const z = ref(0)
z.value = -0 // 触发更新：Object.is(0, -0) 为 false
```

这同时解释了 `triggerRef` 存在的必要性：`shallowRef` 内部引用没变时 `hasChanged` 恒为 `false`，只能手动强制触发。

#### React：`objectIs` 覆盖 state 与依赖两套判断

React 不直接用全局 `Object.is`，而是在 `packages/shared/objectIs.js` 里内置了一份 polyfill（早期环境缺失时兜底，实现见下文「手写等价实现」），全库统一以 `objectIs` / `is` 引用：

判断场景 | 涉及的 API
:--- | :---
state 是否变化 | `useState` / `useReducer`：新值与旧值 `is` 相等时直接 bail out（跳过本次更新），不重渲染
依赖数组是否变化 | `useEffect` / `useLayoutEffect` / `useMemo` / `useCallback` / `useImperativeHandle` 共用的 `areHookInputsEqual`
props 浅比较 | `React.memo` 默认浅比较 `shallowEqual` 内部逐字段用 `is`
外部快照是否变化 | `useSyncExternalStore` 的快照校验 `checkIfSnapshotChanged`

```ts
const [n, setN] = useState(NaN)
setN(NaN) // 不重新渲染：Object.is(NaN, NaN) 为 true
```

同样是 `Object.is` 这个判定尺度，在依赖数组上会得出两个方向相反的结论——它只认「同一个值」和「同一个引用」，不认「内容相同」。

- **`NaN` 被当成稳定值（漏更新）**：`useEffect(() => {}, [NaN])` 只在挂载时执行一次，之后每次渲染都因 `Object.is(NaN, NaN) === true` 被跳过。例如依赖是 `parseInt('abc', 10)` 这类可能恒为 `NaN` 的结果时，输入即使变了，`effect` 也不会重新执行。
- **新对象永远被判为变化（多余更新）**：`useEffect(() => {}, [{ id }])` 中的对象字面量每次渲染都是新引用，`Object.is` 恒为 `false`，`effect` 每次渲染都会重跑；`map` / `filter` 的结果直接作为依赖甚至会形成死循环。

想按「内容」而不是「引用」判断，只能自己稳定引用（`useMemo` / `useCallback`），或引入深比较方案，`Object.is` 本身做不到。

#### 一个对照：并非所有状态库都选 `Object.is`

库 | 默认相等判断 | 结果差异
:--- | :--- | :---
`Vue 3` / `React` | `Object.is` | `NaN` 视为未变化，不触发更新
`react-redux` 的 `useSelector` | `refEquality = (a, b) => a === b` | `selector` 返回 `NaN` 时，每次 `store` 变化都重渲染
`zustand` 的 `useStore` | `Object.is` | 与 `React` 行为一致

这正是 `react-redux` 文档反复强调「selector 尽量返回原始值、必要时传 `equalityFn`」的底层原因。

### 手写等价实现

需要自己实现 polyfill 时，标准写法是利用 `1 / -0 === -Infinity` 来区分 `+0` 和 `-0`：

```ts
function is(x: unknown, y: unknown): boolean {
  if (x === y) {
    // x === y 且为 0 时，唯一需要排除的是 +0 与 -0
    return x !== 0 || 1 / (x as number) === 1 / (y as number)
  }
  // 走到这里只剩 NaN 与 NaN 的情况
  return x !== x && y !== y
}
```

### 示例

```ts
// 案例 1：评估结果和使用 === 相同
Object.is(25, 25) // true
Object.is('foo', 'foo') // true
Object.is('foo', 'bar') // false
Object.is(null, null) // true
Object.is(undefined, undefined) // true
Object.is([], []) // false
const foo = { a: 1 }
const bar = { a: 1 }
const sameFoo = foo
Object.is(foo, foo) // true
Object.is(foo, bar) // false
Object.is(foo, sameFoo) // true

// 案例 2：带符号的 0
Object.is(0, -0) // false 与 ===/== 不同
Object.is(+0, -0) // false 与 ===/== 不同
Object.is(-0, -0) // true

// 案例 3：NaN
Object.is(NaN, 0 / 0) // true 与 ===/== 不同
Object.is(NaN, Number.NaN) // true 与 ===/== 不同
```

## `IIFE` 立即执行函数表达式

`JavaScript` 中的 `IIFE`（立即调用函数表达式）是一种常见的设计模式，用于创建独立的作用域并立即执行函数。以下是其核心要点及详细说明：

---

### **一、IIFE 的定义与结构**

<br/>

**IIFE**（Immediately Invoked Function Expression）即定义后立即执行的函数表达式。其基本结构如下：

```js
(function() {
  // 内部代码
})()

// 或
(() => {
  // 箭头函数形式
})()
```

- **外层括号**：将函数声明转换为表达式，避免语法错误。
- **末尾的 `()`**：立即调用函数。

### **二、IIFE 的核心作用**

#### 1. **创建独立作用域**

- **避免全局污染**：`IIFE` 内部的变量和函数不会暴露到全局作用域。

  ```js
  (function() {
    var privateVar = '局部变量'
    console.log(privateVar) // 正常输出
  })()
  console.log(privateVar) // 报错：privateVar 未定义
  ```

#### 2. **封装私有变量与方法**

- **模块模式**：通过返回对象暴露公共接口，隐藏内部实现。

  ```js
  const counterModule = (function() {
    let count = 0
    return {
      increment: () => count++,
      getCount: () => count
    }
  })()
  counterModule.increment()
  console.log(counterModule.getCount()) // 1
  ```

#### 3. **解决循环中的闭包问题**

- **传统 `var` 循环**：通过 `IIFE` 捕获每次迭代的值。

  ```js
  for (var i = 0; i < 3; i++) {
    (function(j) {
      setTimeout(() => console.log(j), 100) // 输出 0,1,2
    })(i)
  }
  ```

### **三、IIFE 的变体与参数传递**

#### 1. **传递全局对象**

- **安全引用**：将 `window` 或 `undefined` 作为参数传入，确保变量未被篡改。

  ```js
  (function(global, undefined) {
    // global 指向 window；undefined 作为形参，确保拿到的是真正的 undefined（防止外部被改写）
    console.log(global === window) // true
    console.log(undefined) // undefined
  })(window)
  ```

#### 2. **其他操作符触发执行**

- **利用一元运算符**：如 `!`、`+`、`void`、`~`、`-` 等。

  - `!`（逻辑非）

    ```js
    !function() {
      console.log('IIFE 执行')
    }()
    ```

    执行逻辑：
    - `!` 的优先级低于函数调用，所以先执行函数（函数体返回 `undefined`）。
    - 再对返回值取反：`!undefined` → `true`。
    - 表达式值为 `true`，未被使用，仅起到触发函数执行的作用。

  - `+`（一元正号）

    ```js
    +function() {
      console.log("IIFE 通过 + 触发")
      return 42 // 返回值会被转换为数值
    }()
    // 输出：IIFE 通过 + 触发
    // 表达式值为 42，但未使用该值
    ```

    执行逻辑：
    - 将函数转换为数值（函数本身返回的值为 `42`）。
    - 表达式结果为 `+42`（即 `42`）。

  - `void`（返回 `undefined`）

    ```js
    void function() {
      console.log("IIFE 通过 void 触发")
    }()
    // 输出：IIFE 通过 void 触发
    ```

    执行逻辑：
    - 执行函数并返回 `undefined`。
    - 明确表示不关心返回值，直接执行函数。

  - `~`（按位非）

    ```js
    ~function() {
      console.log("IIFE 通过 ~ 触发")
    }()
    // 输出：IIFE 通过 ~ 触发
    ```

    执行逻辑：
    - 执行函数，对返回值进行按位非运算（若函数未返回值，则默认 `undefined` → `0` → `~0` → `-1`）。

  - `-`（一元负号）

    ```js
    -function() {
      console.log("IIFE 通过 - 触发")
    }()
    // 输出：IIFE 通过 - 触发
    ```

### **四、IIFE 与现代 JavaScript 的对比**

#### 1. **与 ES6 块级作用域**

- **`let`/`const`**：提供块级作用域，减少对 `IIFE` 的依赖。

  ```js
  {
    let privateVar = '块级作用域'
    console.log(privateVar) // 正常输出
  }
  console.log(privateVar) // 报错
  ```

#### 2. **ES6 模块化**

- **`import`/`export`**：更标准的模块化方案，替代 `IIFE` 的封装功能。

  ```js
  // module.js
  let count = 0
  export const increment = () => count++
  export const getCount = () => count
  ```

### **五、应用场景总结**

| **场景** | **IIFE 方案** | **现代替代方案** |
| -- | -- | -- |
| **作用域隔离** | 使用 `IIFE` 包裹代码 | `{}` 块 + `let`/`const` |
| **模块封装** | `IIFE` 返回公共接口 | `ES6` 模块 (`export/import`) |
| **循环变量捕获** | `IIFE` 传参或 `var` + 闭包 | `let` 声明循环变量 |
| **依赖注入** | `IIFE` 参数传递全局对象 | 模块导入 (`import`) |

### **六、注意事项**

- **代码压缩优化**：`IIFE` 的参数传递（如 `window`）可被压缩工具重命名，提升压缩率。
- **箭头函数限制**：箭头函数 `IIFE` 无自己的 `this`，需根据场景选择。

### **总结**

<br/>

`IIFE` 是 `JavaScript` 早期实现模块化和作用域隔离的核心工具，其通过立即执行函数表达式创建独立作用域，避免全局污染并封装逻辑。尽管现代特性（如块级作用域、ES6模块）减少了其使用频率，但理解 `IIFE` 仍对维护旧代码和深入理解闭包机制至关重要。关键点：

- **立即执行**：函数定义后立即调用。
- **作用域隔离**：保护变量不泄露至全局。
- **灵活传参**：优化依赖管理和代码安全。
