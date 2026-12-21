# Note 5

<va-back-top />

## `Vue3` [通用优化](https://cn.vuejs.org/guide/best-practices/performance.html#general-optimizations)

> 以下技巧能同时改善页面加载和更新性能。

### 大型虚拟列表 {#virtualize-large-lists}

<br/>

所有的前端应用中最常见的性能问题就是渲染大型列表。无论一个框架性能有多好，渲染成千上万个列表项**都会**变得很慢，因为浏览器需要处理大量的 `DOM` 节点。

但是，我们并不需要立刻渲染出全部的列表。在大多数场景中，用户的屏幕尺寸只会展示这个巨大列表中的一小部分。我们可以通过**列表虚拟化**来提升性能，这项技术使我们只需要渲染用户视口中能看到的部分。

要实现列表虚拟化并不简单，幸运的是，你可以直接使用现有的社区库：

- [vue-virtual-scroller](https://github.com/Akryum/vue-virtual-scroller)
- [vue-virtual-scroll-grid](https://github.com/rocwang/vue-virtual-scroll-grid)
- [vueuc/VVirtualList](https://github.com/07akioni/vueuc)

虚拟滚动的本质是通过 **按需渲染** 和 **`DOM` 复用** 优化性能，核心在于**动态计算可视区域范围并精准更新内容**。实现时需权衡固定行高与动态行高的复杂度，并结合实际场景选择合适的优化策略。

表格虚拟滚动（Virtual Scrolling）是一种优化大量数据渲染性能的技术，其核心思想是 **仅渲染可视区域内的内容，而非完整渲染所有数据**。

以下是其实现原理和关键步骤：

- 可视区域渲染：只渲染用户当前可见的行（或列），动态替换不可见区域的内容。
- `DOM` 复用：通过占位元素或动态更新 `DOM` 节点内容，保持有限的 `DOM` 数量。
- 滚动模拟：通过占位元素或计算偏移量，模拟完整数据集的滚动条行为。

### 减少大型不可变数据的响应性开销

<br/>

`Vue` 的响应性系统默认是深度的。虽然这让状态管理变得更直观，但在数据量巨大时，深度响应性也会导致不小的性能负担，因为每个属性访问都将触发代理的依赖追踪。好在这种性能负担通常只有在处理超大型数组或层级很深的对象时，例如一次渲染需要访问 `100,000+` 个属性时，才会变得比较明显。因此，它只会影响少数特定的场景。

`Vue` 确实也为此提供了一种解决方案，通过使用 [`shallowRef()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowref) 和 [`shallowReactive()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreactive) 来绕开深度响应。浅层式 `API` 创建的状态只在其顶层是响应式的，对所有深层的对象不会做任何处理。这使得对深层级属性的访问变得更快，但代价是，我们现在必须将所有深层级对象视为不可变的，并且只能通过替换整个根状态来触发更新：

```js
const shallowArray = shallowRef([
  /* 巨大的列表，里面包含深层的对象 */
])

// 这不会触发更新...
shallowArray.value.push(newObject)
// 这才会触发更新
shallowArray.value = [...shallowArray.value, newObject]

// 这不会触发更新...
shallowArray.value[0].foo = 1
// 这才会触发更新
shallowArray.value = [
  {
    ...shallowArray.value[0],
    foo: 1
  },
  ...shallowArray.value.slice(1)
]
```

## `reactive()` 的局限性

`reactive()` API 有一些局限性：

1. **有限的值类型**：它只能用于对象类型 (对象、数组和如 `Map`、`Set` 这样的[集合类型](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects#keyed_collections))。它不能持有如 `string`、`number` 或 `boolean` 这样的[原始类型](https://developer.mozilla.org/en-US/docs/Glossary/Primitive)。

2. **不能替换整个对象**：由于 `Vue` 的响应式跟踪是通过属性访问实现的，因此我们必须始终保持对响应式对象的相同引用。这意味着我们不能轻易地“替换”响应式对象，因为这样的话与第一个引用的响应性连接将丢失：

   ```js
   let state = reactive({ count: 0 })

   // 上面的 ({ count: 0 }) 引用将不再被追踪
   // (响应性连接已丢失！)
   state = reactive({ count: 1 })
   ```

3. **对解构操作不友好**：当我们将响应式对象的原始类型属性解构为本地变量时，或者将该属性传递给函数时，我们将丢失响应性连接：

   ```js
   const state = reactive({ count: 0 })

   // 当解构时，count 已经与 state.count 断开连接
   let { count } = state
   // 不会影响原始的 state
   count++

   // 该函数接收到的是一个普通的数字
   // 并且无法追踪 state.count 的变化
   // 我们必须传入整个对象以保持响应性
   callSomeFunction(state.count)
   ```

由于这些限制，我们建议使用 `ref()` 作为声明响应式状态的主要 API。

## `ref` & `reactive`

### 核心关系

<br/>

`ref` 和 `reactive` 都是 `Vue3` 的响应式 `API`，用于创建响应式数据，但它们在实现方式和适用场景上有所不同。

### 主要区别

| 特性 | `ref` | `reactive` |
|------|-----|----------|
| **数据类型** | 任意类型（基本类型、对象、数组） | 仅限对象类型 |
| **访问方式** | 需要通过 `.value` 访问 | 直接访问属性 |
| **模板中使用** | 自动解包（无需 `.value`） | 直接使用 |
| **重新赋值** | 可以重新赋值整个对象 | 不能重新赋值整个响应式对象 |

### 代码示例

```vue
<template>
  <div>
    <!-- ref 在模板中自动解包 -->
    <p>Count: {{ count }}</p>
    <p>Name: {{ user.name }}</p>
    <p>Age: {{ user.age }}</p>
    
    <button @click="increment">Increment</button>
    <button @click="updateUser">Update User</button>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

// ref 示例 - 可以处理基本类型
const count = ref(0)

// reactive 示例 - 只能处理对象
const user = reactive({
  name: 'Alice',
  age: 25
})

// ref 也可以处理对象（内部使用 reactive）
const userRef = ref({
  name: 'Bob',
  age: 30
})

const increment = () => {
  // ref 需要 .value
  count.value++
  
  // reactive 直接访问
  user.age++
  
  // ref 对象也需要 .value
  userRef.value.age++
}

const updateUser = () => {
  // reactive 可以修改属性，但不能重新赋值整个对象
  user.name = 'Carol'
  
  // ref 可以重新赋值整个对象
  userRef.value = { name: 'David', age: 35 }
}
</script>
```

### 底层关系

<br/>

实际上，`ref` 在内部使用了 `reactive`：

```javascript
// 简化的 ref 实现原理
function ref(value) {
  return {
    get value() {
      // 跟踪依赖
      track()
      // 如果是对象，用 reactive 包装
      return isObject(value) ? reactive(value) : value
    },
    set value(newVal) {
      value = newVal
      // 触发更新
      trigger()
    }
  }
}
```

### 转换关系

<br/>

两者可以相互转换：

```js
import { ref, reactive, toRef, toRefs } from 'vue'

// reactive 转 ref
const state = reactive({ x: 1, y: 2 })
const xRef = toRef(state, 'x') // 创建单个 ref
const refs = toRefs(state) // 创建所有属性的 ref

// ref 转 reactive（直接使用 .value）
const countRef = ref(10)
const reactiveObj = reactive({ count: countRef.value })
```

### 使用场景建议

- **使用 ref**：
  - 基本类型数据
  - 需要重新赋值的对象
  - 模板中需要直接使用的数据

- **使用 reactive**：
  - 复杂的对象结构
  - 不需要重新赋值的对象
  - 组合式函数中返回状态对象

### 总结

<br/>

`ref` 和 `reactive` 都是 `Vue3` 响应式系统的核心，`ref` 更通用且可以处理所有数据类型，而 `reactive` 专门用于对象类型。

## `Pinia` 和 `Vuex`：区别、原理与选型

`Pinia` 是 `Vue` 现在的官方默认状态管理方案，可以理解成提前落地的 `Vuex 5`：`Vuex` `3.x` / `4.x` 只保持维护、不再新增功能，两者也能装在同一个项目里逐模块迁移。`Vue 3` 推荐 `Pinia` 的理由集中在三条：没有 `mutation` 这层样板、`store` 扁平化且按需创建、类型推断开箱即用。下面按「差异 → 原理 → 用法 → 迁移 → 面试速答」展开。

### 版本与现状

| 库 | 对应 `Vue` 版本 | 现状 |
|------|------|------|
| `Vuex 3.x` | `Vue 2` | 仅维护，不再新增功能 |
| `Vuex 4.x` | `Vue 3` | 仅维护，不再新增功能 |
| `Pinia` | `Vue 3`（`2.x` 曾支持 `Vue 2.7`，`3.x` 起移除） | 官方默认推荐 |

`Pinia` 起步于「用组合式 `API` 重新设计 `Vuex`」的实验，但并不强制使用组合式 `API`：`Options API` 下仍可使用 `mapStores()`、`mapState()`、`mapActions()`。

### 核心差异对比

| 特性 | `Vuex` | `Pinia` |
|------|------|------|
| **修改 `state`** | 必须 `commit` 一个同步的 `mutation` | 组件内直接赋值、`$patch()` 或调用 `action` |
| **异步处理** | 异步逻辑只能写在 `action` 里，`mutation` 必须同步 | `action` 就是普通函数，可以直接写 `async` / `await` |
| **模块与命名空间** | 单一根 `state` + 嵌套模块 + `namespaced` | 多个扁平 `store`，`id` 即命名空间，`store` 之间可直接 `import` 互相调用（允许循环依赖） |
| **类型推断** | 有基础类型，但字符串式 `commit` / `dispatch` / `getters` 推断弱，复杂项目需手写包装 | 由 `API` 设计直接推断，无需额外包装 |
| **组合式 `API`** | 需 `useStore()` 配合 `computed` 包装 | 原生支持，另有 `map` 辅助函数供 `Options API` 使用 |
| **体积** | `Vuex 4.1.0` 约 `5.6KB`（`min+gzip`） | 约 `1.5KB`（`min+gzip`） |
| **DevTools** | 需配合新版 `devtools` 使用 | `action` 时间线、`time travel`、可直接编辑 `store` |
| **动态注册** | `registerModule()` 手动注册模块 | 无需注册，首次调用 `useXxxStore()` 时创建 |

### 实现原理：状态是怎么被追踪的

`Pinia` 不实现自己的依赖追踪，而是把状态直接放进 `Vue3` 的响应式容器：读写交给 `track` / `trigger`，通知与调度交给 `Vue` 的调度器。`Vuex 4` 走的是同一条路（`reactive()` 包 `state`、`computed()` 实现 `getters`、`effectScope` 管理 `scope`），所以「基于 `Vue 3` 响应式」是两者的共性，不是 `Pinia` 的差异；`Pinia` 的差别在于整个 `store` 就是 `reactive` 包裹的 `setup` 返回值，因此不需要 `mutation` 这层提交链路。`createPinia()` 先建立一棵根状态树：

```js
// 简化后的 createPinia 关键逻辑
const state = ref({})          // 根状态树
state.value[$id] = {}          // 每个 store 占一个命名空间
```

`state()` 返回的只是普通对象，它之所以是响应式的，是因为被放进了这个根 `ref` 的 `.value` 下 —— `ref` 对对象值会做深度代理。`defineStore` 随后做三件事：

- 用 `toRefs(state.value[$id])` 把 `state` 的每个字段转成 `ref` 暴露出去；
- 把 `getters` 编译成 `computed`，惰性求值、依赖不变就命中缓存；
- 最后用 `reactive()` 包裹整个 `store` 实例，所以 `store.count` 不需要 `.value`。

```js
// 等价于 Pinia 内部做的组合
const store = reactive({
  count: toRef(state.value, 'count'),          // 读 store.count 时自动解包
  doubleCount: computed(() => state.value.count * 2),
  increment() {
    state.value.count++
  }
})
```

`useStore()` 也不是每次都新建：同一个 `id` 只在首次调用时创建，之后从 `pinia._s` 里直接取，所以多个组件拿到的是**同一个对象**。跨组件共享状态靠的是这个单例，而不是响应式本身。

依赖收集发生在**读取属性**时（渲染函数执行、`computed` 求值、`watch` 的 `getter` 执行），而不是调用 `useStore()` 时；依赖单位是 `effect`，组件只是通过自己的渲染 `effect` 参与。写入时 `trigger` 把相关 `effect` 标记为“脏”并入队，真正的重渲染发生在微任务里批量 `flush` 时，因此同一个 `tick` 内连续改 `10` 次只渲染一次。

### 与发布订阅的关系

`Vue` 的响应式系统内部同样是“依赖 → 订阅者”的订阅-通知模型，所以 `Pinia` 不是“没有用发布订阅”，而是**把订阅从业务层下沉到了响应式系统**：订阅关系不用手写，粒度细化到「属性 → `effect`」，解绑由 `effect` 的清理逻辑负责。

| 维度 | `Pinia`（响应式） | 典型发布订阅 |
|--|--|--|
| 订阅建立 | 读取属性时自动建立 | 显式 `on` / `subscribe` |
| 订阅粒度 | 属性 → `effect` | 事件主题 → 回调 |
| 通知时机 | 入队，微任务批量 `flush` | `emit` 时同步回调，需自行攒批 |
| 解绑 | `effect` 销毁时自动清理 | 手动 `off`，容易漏掉 |
| 适用边界 | 状态驱动 `UI` 更新 | 事件广播、跨组件或跨应用通信 |

需要事件广播、跨应用通信或非 `Vue` 上下文时，响应式不适用：应用内用 `provide / inject`，事件通道用 `mitt` 这类事件总线。

`Pinia` 在实现层确实用了订阅：`DevTools` 的 `action` 时间线、插件机制、`$subscribe` / `$onAction` 都建立在订阅表上。业务代码里通常只用两个：

1. **`store.$subscribe()`**：监听**某一个** `Store` 实例的状态变更（不是全局状态）。内部是 `watch(() => pinia.state.value[$id], callback, { deep: true })`，默认 `pre` 时机、默认随组件卸载自动取消；传 `{ flush: 'sync' }` 可改为每次变更立即回调。

   ```js
   const unsubscribe = store.$subscribe((mutation, state) => {
     console.log('状态变更:', mutation.type, state)
   }, { detached: true }) // 组件卸载后仍保留订阅

   unsubscribe() // 手动取消
   ```

   一次 `$patch()` 只回调一次，原因不是 `watch` 恰好合并了变更：`$patch` 会先暂停监听，改完后手动触发订阅。

2. **`store.$onAction()`**：在 `action` 执行**之前**触发，默认随组件卸载移除；第二个参数传 `true` 才是 `detach`（注意与 `$subscribe` 的 `{ detached: true }` 写法不同），返回值同样是取消函数。

   ```js
   const unsubscribe = store.$onAction(({ name, args, after, onError }) => {
     console.log('Action 触发:', name, args)
     after(result => console.log('Action 完成:', result))
     onError(error => console.warn('Action 失败:', error))
   })
   ```

> 这两个订阅都挂在 `store` 的 `effectScope` 上，`store.$dispose()` 会执行 `scope.stop()`，一次性清掉该 `store` 内的所有 `effect` 与订阅。

### 代码对照

> `Vuex`：`state` / `getters` / `mutations` / `actions` 四件套

```js
// store.js
import { createStore } from 'vuex'

export default createStore({
  state: () => ({ count: 0 }),
  getters: {
    doubleCount: (state) => state.count * 2
  },
  // mutation 必须同步，异步逻辑只能放到 action
  mutations: {
    increment(state) {
      state.count++
    }
  },
  actions: {
    async incrementAsync({ commit }) {
      await new Promise((resolve) => setTimeout(resolve, 1000))
      commit('increment')
    }
  }
})
```

> `Pinia` 的选项式写法（`options store`）：没有 `mutation` 和 `commit`，`action` 里直接改 `state`

```js
// stores/counter.js
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  getters: {
    doubleCount: (state) => state.count * 2
  },
  actions: {
    increment() {
      this.count++
    },
    async incrementAsync() {
      await new Promise((resolve) => setTimeout(resolve, 1000))
      this.increment()
    }
  }
})
```

另一种是**组合式写法**（`setup store`），和组件里的 `<script setup>` 一致：`ref` 对应 `state`、`computed` 对应 `getters`、函数对应 `actions`。

```js
// stores/counter.js
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const doubleCount = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  async function incrementAsync() {
    await new Promise((resolve) => setTimeout(resolve, 1000))
    increment()
  }

  // 必须返回全部 state，否则 SSR、DevTools 和插件都无法追踪
  return { count, doubleCount, increment, incrementAsync }
})
```

两种写法能力等价，差别只在风格：

- **选项式（`options store`）**：用 `state` / `getters` / `actions` 三个选项，最接近 `Vuex` 的写法，老项目迁移时改动最小；
- **组合式（`setup store`）**：用 `ref` / `computed` / 函数，和组件里的 `<script setup>` 一致，可以在 `store` 内使用 `watch` 和任意组合式函数，类型同样由返回值推断。

注意 `$reset()` 只有 `options store` 才有，`setup store` 需要自己维护一份初始值来实现重置。

### 组件内使用与常见坑

```vue
<script setup>
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const counter = useCounterStore()

// ✅ storeToRefs 保留响应性，只处理 state 和 getters
const { count, doubleCount } = storeToRefs(counter)
// ✅ action 本身就是函数，可以直接解构
const { increment } = counter

// ❌ 直接解构会丢失响应性，与上文 reactive 解构的问题同源
// const { count } = counter
</script>

<template>
  <p>{{ count }} / {{ doubleCount }}</p>
  <button @click="increment">+1</button>
  <button @click="counter.count++">直接赋值</button>
  <button @click="counter.$patch({ count: 0 })">$patch 重置</button>
</template>
```

`Pinia` 允许直接修改 `state`，但复杂逻辑仍建议收敛到 `action`；`$patch()` 适合批量更新，一次 `$patch()` 只触发一次订阅，`DevTools` 里也只记录一条。

> 在路由守卫、请求拦截器等组件外场景，`useCounterStore()` 必须写在函数体内调用，不要在模块顶层调用，否则 SSR 下会拿到错误实例，造成请求间状态污染。

### 从 `Vuex` 迁移

| `Vuex` | `Pinia` |
|------|------|
| `state` | `state`（或 `setup store` 里的 `ref`） |
| `getters` | `getters`，访问其他 `getter` 用 `this` |
| `mutations` | 删除，改为 `action` 或组件内直接赋值 |
| `commit('increment')` | `store.increment()` |
| `dispatch('fetchList')` | `store.fetchList()` |
| `mapState` / `mapGetters` | `storeToRefs()`，`Options API` 用 `mapState()` |
| `mapActions` | 直接解构 `action` |
| `namespaced` 模块 | 一个模块对应一个 `defineStore()`，`id` 即命名空间 |
| `registerModule()` | 无需注册 |

目录结构随之从「单根 `store` + 模块目录」变成「一个 `store` 一个文件」：

```
# Vuex
store/
├── index.js       # createStore，注册所有模块
└── modules/
    ├── user.js
    └── cart.js

# Pinia
stores/
├── user.js        # defineStore('user', ...)
└── cart.js        # defineStore('cart', ...)
```

`Pinia` 与 `Vuex` 可以同时安装，老项目不必一次性迁移，官方也支持按模块逐步替换。

### 选型建议

- **新项目 / `Vue 3` 项目**：直接用 `Pinia`
- **存量 `Vuex` 项目**：可以继续运行，按模块逐步迁移；成本主要在动态模块注册、`HMR` 和第三方插件替换
- **少量共享状态**：不必引入状态库，`provide / inject` 或组合式函数即可，局部 `UI` 状态与表单中间态留在组件内

另外不要用 `export const state = reactive({})` 代替 `store`：单页应用能跑通，但 `SSR` 下会跨请求污染状态，同时失去 `DevTools`、插件和测试工具的支持。

### 面试速答

> 面试一般只问到「有什么区别 / 有什么优势」「为什么 `Vue 3` 推荐 `Pinia`」，答到这两层即可，不必主动展开实现细节。

**Q：`Pinia` 和 `Vuex` 有什么区别、`Pinia` 有哪些优势？**

一句话定性：`Pinia` 相当于 `Vuex` 的精简重写版 —— 同样是集中式状态管理，但去掉了 `Vuex` 里为了“可追踪”而加的中间层。

- **改状态不用绕**：`Vuex` 必须 `commit` 一个同步的 `mutation`；`Pinia` 直接在组件里 `store.count++`、`$patch()`，或把逻辑写进 `action`。
- **组织方式更扁**：`Vuex` 是单一 `state` + 嵌套模块 + `namespaced`；`Pinia` 一个文件一个 `store`，`id` 天然就是命名空间，用到才创建，`store` 之间可以直接互相引用。
- **类型和补全自动推导**：`defineStore` 的返回值就是 `store`，里面声明的 `state` / `getters` / `actions`（与 `Vuex` 同名，`Vuex` 只是多一层 `mutations`）用的时候直接就是 `store.xxx` 的类型，不用额外声明；`Vuex` 侧要经过 `commit('increment')` 这类字符串调用，名字拼错、参数传错，`TS` 都不会提醒。
- **更轻、更现代**：约 `1.5KB`（`Vuex 4` 约 `5.6KB`，均为 `min+gzip`）；定义 `store` 有选项式（`state` / `getters` / `actions`）和组合式（`ref` / `computed` / 函数）两种写法，组件里用 Options API 时也保留了 `map` 辅助函数。

如果被追问底层：`Vuex 4` 同样建在 `Vue 3` 的响应式系统上，所以「用了响应式」不算 `Pinia` 独有的优势；真正的差别是 `Pinia` 的 `store` 本身就是 `reactive` 包裹的 `setup` 返回值，状态变更由响应式直接追踪，不需要 `mutation` 这条提交链路。

**Q：为什么 `Vue 3` 推荐使用 `Pinia` 而不是 `Vuex`？**

因为 `Pinia` 已经是官方默认方案：它本身就是按 `Vuex 5` 的思路设计的，而 `Vuex` `3.x` / `4.x` 现在只维护、不再新增功能。`Pinia` 的 `API` 更少（没有 `mutation`、没有嵌套模块），新项目接入成本和代码量都更低；`TypeScript` 推断、`DevTools` 时间线开箱可用；老项目还能与 `Vuex` 共存、按模块渐进迁移，所以新项目没有理由再从 `Vuex` 起步。

### 参考

- [`Vuex` 4 官方文档](https://vuex.vuejs.org/zh/)
- [`Pinia` 中文文档](https://pinia.vuejs.org/zh/)
- [从 `Vuex` 迁移到 `Pinia`](https://pinia.vuejs.org/zh/cookbook/migration-vuex.html)
- [`Pinia` 与 `Vuex` 的对比](https://pinia.vuejs.org/zh/introduction.html)

### 小结

`Pinia` 相当于 `Vuex 5` 的提前落地：删掉 `mutation`、去掉嵌套模块、把类型推断交给 `API` 设计本身，底层仍然复用 `Vue` 的响应式系统与调度器。`Vuex` `3.x` / `4.x` 仍可维护运行，但新项目应直接选 `Pinia`；迁移时最大的心智变化是「直接改 `state`」和「用 `storeToRefs()` 代替 `mapState()`」。
