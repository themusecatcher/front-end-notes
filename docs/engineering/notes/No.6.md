# Note 6

## Vue Router 中 `hash` 和 `history` 模式的区别

在 `Vue Router` 中，`hash` 模式和 `HTML5` 模式（`history` 模式）是两种不同的路由实现方式，它们在 `URL` 表现、服务器配置和功能特性上有显著区别。

### 1. `Hash` 模式

#### `URL` 格式

```http
http://example.com/#/user/profile
```

#### 特点

- 使用 `URL` 中的 `#` 符号后面的部分作为路由路径
- `#` 后面的内容不会发送到服务器
- 不需要服务器端特殊配置
- 兼容性更好：`Vue Router 3` 在无 `History API` 时可退回 `hashchange`，老浏览器也能用（注意：`Vue Router 4` / `Vue 3` 本身已不支持 `IE`）

#### 配置方式

```js
import { createRouter, createWebHashHistory } from 'vue-router'

const router = createRouter({
  history: createWebHashHistory(),
  routes: [
    //...
  ]
})
```

#### 优点

- 部署简单，无需服务器配置
- 兼容性良好
- 不会出现 `404` 问题

#### 缺点

- `URL` 不够美观，有 `#` 符号
- 不利于 `SEO`

#### `Hash` 模式的路由切换原理

<br/>

`Hash` 模式利用了浏览器的一个特性：`URL` 中 `#` 后面的哈希值变化不会触发页面刷新，也不会重新向服务器发送请求

> 先说结论：现代浏览器下两种模式的切换机制是同一套（`pushState` + `popstate`），只在 `URL` 形态上不同。`hashchange` 只是 `Vue Router 3` 在没有 `History API` 时的降级方案

> 三个 API 的分工（两种模式共用）

| API | 作用 | 关键点 |
|-----|------|--------|
| `pushState` | 改 `URL` + 新增一条历史记录 | 不刷新页面，也不触发任何事件 |
| `replaceState` | 改 `URL` + 替换当前记录 | 不新增条目，后退回不到它 |
| `popstate` | 激活另一条历史记录时触发 | 前进/后退、同文档 `hash` 跳转都会触发 |

`router.push` 先匹配并跑完守卫，再 `pushState` 写 `URL`、更新 `currentRoute` 渲染，全程不靠事件；只有 `URL` 被浏览器改写时（前进/后退、改 `hash`、点锚点）才由 `popstate` 感知。`router.go(n)` 内部就是 `history.go(n)`

> 降级机制（`supportsPushState === false` 时）

```javascript
// 1. 监听 hashchange 事件
window.addEventListener('hashchange', () => {
  const hash = window.location.hash.slice(1) // 去掉 # 号
  // 根据 hash 更新视图
})

// 2. 改变 URL 的 hash
window.location.hash = '/user' // URL 变为 http://example.com/#/user
```

> Vue Router 3 源码节选（`src/history/hash.js`）

```js
setupListeners() {
  // 支持 pushState 就监听 popstate，只有降级才监听 hashchange
  const eventType = supportsPushState ? 'popstate' : 'hashchange'
  window.addEventListener(eventType, () => {
    if (!ensureSlash()) return
    this.transitionTo(getHash())
  })
}

push(location) {
  // 先完成导航，成功后再改 URL
  this.transitionTo(location, (route) => pushHash(route.fullPath))
}

function pushHash(path) {
  if (supportsPushState) {
    pushState(getUrl(path)) // 写入带 # 的完整 URL，页面不刷新
  } else {
    window.location.hash = path // 降级：改 hash
  }
}

function getUrl(path) {
  const href = window.location.href
  const i = href.indexOf('#')
  return `${i >= 0 ? href.slice(0, i) : href}#${path}`
}

function getHash() {
  // 不用 location.hash：Firefox 会预解码
  const href = window.location.href
  const index = href.indexOf('#')
  return index === -1 ? '' : href.slice(index + 1)
}
```

> Vue Router 4 的实现（简化，hash 模式只是 `base` 带 `#` 的 history 模式）

```js
function createWebHashHistory(base) {
  // 默认取当前路径 + 查询串，再补上 #
  base = location.host ? base || location.pathname + location.search : ''
  if (!base.includes('#')) base += '#'
  return createWebHistory(base) // 复用同一套 pushState / popstate 实现
}

// 唯一的差异：从 URL 的哪一段解析路由
// 简化：省略了 stripBase(base)，以及自定义 # 前缀与 URL 不匹配时的分支
function createCurrentLocation(base, location) {
  const { pathname, search, hash } = location
  const hashPos = base.indexOf('#')
  if (hashPos > -1) {
    // base 含 #：路由在 hash 里（/#/user → /user）
    let pathFromHash = hash.slice(base.slice(hashPos).length)
    if (pathFromHash[0] !== '/') pathFromHash = '/' + pathFromHash
    return pathFromHash
  }
  // base 不含 #：路由在 pathname + search 里（/user?id=1）
  return pathname + search + hash
}
```

> 路由切换流程

1. **用户点击链接** → 触发 `router-link` 组件
2. **调用 `router.push()`** → 解析目标地址并跑守卫，不依赖事件（守卫返回 `false` 时 `URL` 不变）
3. **守卫通过后写入 `URL`** → `pushState` 改写 `URL`（降级时才改 `window.location.hash`）
4. **更新视图** → 更新 `currentRoute` 触发渲染
5. **前进/后退** → 由 `popstate` 事件回调重新匹配（降级时才靠 `hashchange`）

### 2. `HTML5` 模式 (`History` 模式)

#### `URL` 格式

```http
http://example.com/user/profile
```

#### 特点

- `URL` 是真实路径，由 `History API`（`pushState`, `replaceState`）改写
- `URL` 更加简洁美观
- 需要服务器端配合配置
- 需要现代浏览器支持

#### 配置方式

```js
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    //...
  ]
})
```

#### 服务器配置示例

<br/>

**Nginx 配置：**

```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

**Apache 配置：**

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

**Node.js Express 配置：**

```js
const express = require('express')
const history = require('connect-history-api-fallback')

const app = express()
app.use(history())
```

#### 优点

- `URL` 简洁美观，没有 `#` 符号
- `URL` 更规范，更利于 `SEO`（真正生效仍需 `SSR` / 预渲染）
- 更符合传统 `URL` 习惯

#### 缺点

- 需要服务器端配置
- 如果配置不当，刷新页面会出现 `404`
- 配置正确后服务器又不再返回 `404`，需要在应用内加通配路由兜底（如 `/:pathMatch(.*)`）
- 兼容性要求较高

#### HTML5 模式的路由切换原理

<br/>

`History` 模式则利用了 `HTML5` 新增的 `History API`（主要是 `pushState` 和 `replaceState` 方法），使得前端可以操作浏览器的历史记录栈，并修改 `URL` 而不引起页面刷新

> 核心机制 - History API

```js
// 1. 添加历史记录并改变 URL（title 参数会被浏览器忽略）
history.pushState(state, title, '/user') // URL 变为 http://example.com/user

// 2. 替换当前历史记录
history.replaceState(state, title, '/user')

// 3. 监听 popstate 事件（前进/后退、同文档的 hash 跳转都会触发）
window.addEventListener('popstate', (event) => {
  const path = window.location.pathname + window.location.search
  // 根据路径更新视图
})
```

> Vue Router 3 源码的简化示意（真实实现先 `transitionTo` 成功再改 `URL`）

```js
// HTML5History 类核心方法
class HTML5History {
  constructor(router) {
    this.router = router
    // 监听浏览器前进后退
    window.addEventListener('popstate', (e) => {
      const current = this.getCurrentLocation()
      this.transitionTo(current)
    })
  }
  
  push(location) {
    // 真实源码先 transitionTo，成功后再改 URL，避免导航被取消后 URL 已变
    this.transitionTo(location, () => {
      history.pushState({ key: Date.now() }, '', location)
    })
  }
  
  replace(location) {
    this.transitionTo(location, () => {
      history.replaceState({ key: Date.now() }, '', location)
    })
  }
  
  getCurrentLocation() {
    return window.location.pathname + window.location.search
  }
  
  go(n) {
    window.history.go(n)
  }
}
```

> 路由切换流程

1. **用户点击链接** → 触发 `router-link` 组件
2. **调用 `router.push()`** → 解析目标地址并跑守卫（守卫返回 `false` 时 `URL` 不变）
3. **守卫通过后写入 `URL`** → 执行 `history.pushState()`
4. **更新视图** → 更新 `currentRoute` 触发渲染
5. **前进/后退处理** → 通过 `popstate` 事件监听

### 3. 主要区别对比

| 特性 | `Hash` 模式 | `HTML5` 模式 |
|------|-----------|------------|
| `URL` 表现形式 | 带 `#` 符号 (如 `http://example.com/#/home`) | 无 `#`，为标准路径 (如 `http://example.com/home`) |
| 服务器配置 | 无需特殊配置  | 必须配置，将所有非静态资源请求重定向到 `index.html` |
| 底层原理 | `Vue Router 4` 复用 `createWebHistory`，同样用 `pushState` + `popstate`（`hashchange` 仅 `Vue Router 3` 降级用） | 基于 `HTML5 History API` (`pushState`, `replaceState`)，监听 `popstate` 事件 |
| 浏览器兼容性 | 与 `history` 模式一致，同样依赖 `History API`（`Vue Router 4` / `Vue 3` 均不支持 `IE`；仅 `Vue Router 3` 在无 `pushState` 时可退回 `hashchange`） | 依赖 `History API`，需要较现代的浏览器（`IE10+` 才有，且 `Vue 3` 已不支持 `IE`） |
| `SEO` 友好性 | 较差，搜索引擎一般不索引 `#` 后内容 | `URL` 更规范、便于分享与收录，但要真正利于 `SEO` 仍需 `SSR` / 预渲染 |
| 路径包含 | `#` 之后的部分（含查询参数，如 `#/user?id=1`） | `pathname` + `search`（如 `/user?id=1`） |

### 4. 两种模式路由切换对比

#### 1. `URL` 改变方式

```javascript
// Hash 模式（Vue Router 内部做法，与 history 模式相同）
history.pushState({}, '', '/#/user')  // 不会触发 popstate，需手动更新视图

// Hash 模式（降级 / 手写简易路由）
window.location.hash = '/user'  // 会触发 popstate + hashchange（先 popstate）

// History 模式
history.pushState({}, '', '/user')  // 不会触发 popstate
```

#### 2. 事件监听机制

```javascript
// Hash 模式 - 现代浏览器与 history 模式一致
window.addEventListener('popstate', callback)  // 前进/后退、改 hash、点锚点都会触发
// 所以只监听 popstate 就够；降级实现才需要 hashchange
window.addEventListener('hashchange', callback)

// History 模式 - 需要手动处理
window.addEventListener('popstate', callback)  // 只监听浏览器行为
// pushState/replaceState 需要手动触发路由更新
```

#### 3. 完整实现示例

**`Hash` 模式完整流程（Vue 2 + Vue Router 3 的 `mode` 选项写法，仅示意）：**

```js
class VueRouter {
  constructor(options) {
    this.mode = options.mode || 'hash'
    this.routes = options.routes
    
    if (this.mode === 'hash') {
      this.history = new HashHistory(this)
    } else {
      this.history = new HTML5History(this)
    }
  }
  
  push(location) {
    this.history.push(location)
  }
  
  replace(location) {
    this.history.replace(location)
  }
}
```

**router-link 组件实现（Vue 2 + Vue Router 3 写法，仅示意；v4 中 `href` 由 `router.resolve(to).href` 计算）：**

```vue
<template>
  <a 
    :href="href" 
    @click.prevent="navigate"
    :class="{ active: isActive }"
  >
    <slot></slot>
  </a>
</template>

<script>
export default {
  props: {
    to: String
  },
  computed: {
    href() {
      const base = this.$router.mode === 'hash' ? '#' : ''
      return base + this.to
    },
    isActive() {
      return this.$route.path === this.to
    }
  },
  methods: {
    navigate() {
      this.$router.push(this.to)
    }
  }
}
</script>
```

#### 路由切换关键区别对比

| 方面 | `Hash` 模式 | History 模式 |
|------|-----------|--------------|
| **URL 改变** | 同样调用 `history.pushState()`，只是 `URL` 里带 `#`（降级实现才改 `location.hash`） | 调用 `history.pushState()` |
| **事件监听** | 与 `history` 模式一致：`popstate` + 手动触发（降级实现才用 `hashchange`） | `popstate` 事件 + 手动触发 |
| **页面刷新** | 不会刷新页面 | 不会刷新页面 |
| **服务器请求** | 只请求 `#` 前部分，`#` 后内容从不发送 | 首次访问/刷新会请求完整路径（需配置回退） |
| **前进后退** | 通过 `popstate` 自动处理（降级实现才用 `hashchange`） | 通过 `popstate` 自动处理 |
| **编程式导航** | 调用 `history.pushState()`（降级实现才设置 `location.hash`） | 调用 `history.pushState()` |

### 5. 实际使用建议

#### 使用 `Hash` 模式的情况

- 项目不需要考虑 `SEO`
- 服务器配置受限
- 需要兼容老浏览器（仅 `Vue Router 3` 有降级价值）
- 快速原型开发

#### 使用 `HTML5` 模式的情况

- 需要友好的 `URL` 进行 `SEO`
- 能够控制服务器配置
- 用户使用现代浏览器
- 生产环境部署

### 6. 示例代码

```js
// 路由配置
const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About },
  { path: '/user/:id', component: User }
]

// Hash 模式
import { createRouter, createWebHashHistory } from 'vue-router'

const router = createRouter({
  history: createWebHashHistory(),
  routes,
})

// History 模式
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes,
})

// 导航守卫两种模式都适用
router.beforeEach((to, from) => { // 全局前置守卫（可选的第三个参数 next）
  // ...
  // 返回 false 以取消导航
  return false
})
router.afterEach((to, from) => { // 全局后置钩子（不会接受 next 函数也不会改变导航本身）
  sendToAnalytics(to.fullPath)
})
```

## 单点登录 `SSO`(Single Sign-On)

### 1. `session` + `cookie` 模式

用户登录时，子系统会将用户引导到认证中心去登录，账号密码验证通过后，建立（已有）一个 `session` 表格，一个键值对，`key` 对应生成的唯一 `sessionID`，`value` 是他对应的身份信息，每个键值对有一个过期时间，到期自动清除，该表格通常存储到 `redis` 数据库，同时将 `sessionID` 下发给用户，用户进行保存，登录完成。
当用户携带 `sessionID` 登录子系统时，子系统会请求认证中心去进行验证，认证中心去查询是否存在对应的键值对，有就返回用户信息给子系统，没有就是未登录或登录已过期

- 优点：有强控制力，比如：某天需要让某个用户或者某一批用户下线，只需要删除这些用户在表格中对应的键值对即可
- 缺点：所有的子系统每次请求都需要发起认证请求，每天需要接送非常大量的请求，需要做服务器集群，扩容，总体成本高，另外如果子系统扩容，认证中心也需要跟着扩容，成本高（大公司无所谓成本只在乎强控制力，中小型公司更在乎成本，牺牲强控制力）

### 2. `token` 模式（分布式的认证模式）

没有服务器键值对表格，首先到认证中心登录，认证中心验证没问题后不会保存任何信息，只会生成一个不可被篡改的 `token`，格式一般来说是 `JWT`（无法被篡改），然后认证中心会将 `token` 发送给用户，用户自行保存，然后当用户访问子系统时，用户携带该 `token`，子系统独立验证该 `token`，（验证方式比如，子系统与认证中心交换一个密钥，通过这个密钥自行去验证用户 `token`）。
此时，如果子系统需要扩容，则认证系统无需扩容，所以会说 `token` 模式是一种分布式的认证模式，即子系统自行认证。认证中心只管颁发，子系统只管认证，认证中心压力小

- 优点：成本低
- 缺点：认证中心对用户的控制力弱，无法让用户立即下线，因为 `token` 还被用户保存着。

### 3. 双 token 模式

`token` 模式未解决这种对用户控制力弱的问题，于是考虑采用折中的双 `token` 模式，用户去认证中心登录认证，认证成功后，认证中心返回两个 `token`，一个过期时间短的请求 `token`（`10min` 或 `20min` 等），一个过期时间长的刷新 `token`，当用户访问子系统时，只需携带过期时间短的 `token`，而子系统只需去验证请求 `token` 即可，当该 `token` 过期后，用户只需携带刷新 `token` 去认证中心换取请求 `token`（即每隔一段时间需要来认证中心认证一次，方便认证中心的控制）
