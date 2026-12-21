# Note 10

## 样式隔离（CSS-in-JS & CSS Modules & Scoped CSS & Shadow DOM (Web Components) & 全局命名空间）

### 1. CSS-in-JS

#### 概念

<br/>

将 `CSS` 样式直接写在 `JavaScript/TypeScript` 代码中，由库在运行时或构建时生成样式与类名来实现作用域：既可能是给每个组件生成唯一类名，也可能是固定前缀加哈希类名。

#### 核心实现

<br/>

业务代码里几乎都是声明式写法：把 `CSS` 写进 `JS`，由库在运行时生成样式并注入 `<style>`：

```js
import styled from 'styled-components'

const Button = styled.button`
  background: ${props => (props.primary ? 'blue' : 'gray')};
  padding: 10px 20px;
`

// 使用：<Button primary>Click me</Button>
```

模板字符串只是其中一种语法，`Emotion` 的 `css` 属性、`MUI` 的 `sx`、`css({ color: 'red' })` 这类对象写法都在同一层。注入位置是 `document.head` 的 `<style>`，不是某个指定元素。

组件库内部不这么写，而是用引擎把 `token` 编译成 `CSS`（`ant-design-vue` 的 `cssinjs`、`naive-ui` 的 `css-render`），类名仍是全局的 `ant-btn` / `n-button`，所以 `CSS-in-JS` 并不等于样式隔离。

```js
// ant-design-vue：token → 样式对象，hook 负责生成与注入
const useStyle = genComponentStyleHook('Button', token => ({
  [token.componentCls]: { backgroundColor: token.colorPrimary },
}))

// naive-ui：css-render 的 BEM DSL，拼出 .n-button / .n-button--disabled
cB('button', `background: var(--n-color);`, [
  cM('disabled', `opacity: .5;`),
])
```

要零运行时，就得换成构建期方案（`vanilla-extract`、`Panda CSS`、`StyleX`），它们产出静态 `CSS` 文件。

#### 特点

- **动态样式**：可以根据组件状态/属性动态生成样式
- **JS完全控制**：样式逻辑可以用 `JavaScript` 表达
- **运行时生成**：大多数方案在运行时生成样式并插入到 `DOM`
- **`RSC` 限制**：运行时注入的方案在 `Server Components` 下需要标记客户端组件或做服务端样式收集，这是它在 `React` 新项目里使用减少的直接原因
- **框架绑定**：通常与 `React` 等框架深度集成

#### 主流库

- **styled-components**
- **Emotion**
- **JSS**

### 2. CSS Modules

#### 概念

<br/>

在构建时（如`Webpack`）将 `CSS` 类名编译为唯一哈希值，实现局部作用域。

#### 实现方式

```css
/* Button.module.css */
.button {
  background: blue;
  color: white;
  padding: 10px 20px;
}
```

```js
// Button.jsx
import styles from './Button.module.css'

function Button() {
  return <button className={styles.button}>Click me</button>
}

// 编译后的HTML类似：
// <button class="Button_button__1a2b3">Click me</button>
```

#### 特点

- **构建时处理**：在打包阶段转换类名
- **真正的局部作用域**：类名经过哈希处理，不会冲突
- **支持预处理器**：可以使用 `Sass/Less` 等
- **简单直观**：编写方式接近传统 `CSS`

### 3. Scoped CSS

#### 概念

<br/>

通过为组件添加唯一的属性选择器，限制样式的作用范围。

#### Vue中的实现

```vue
<template>
  <div class="container">
    <button class="button">Click me</button>
  </div>
</template>

<style scoped>
/* 只会作用于当前组件 */
.container {
  padding: 20px;
}

.button {
  background: blue;
  color: white;
}

/* 编译后类似：
.container[data-v-f3f3eg9] { ... }
.button[data-v-f3f3eg9] { ... }
*/
</style>
```

#### 特点

- **框架集成**：主要在 `Vue` 中使用
- **选择器限制**：通过属性选择器实现作用域
- **子组件限制**：父组件的 `scoped` 样式**只作用于子组件的根元素**（根元素会同时带上父组件的 `scope` 属性），不影响子组件内部元素；需要穿透时用 `:deep()`
- **作用域边界**：由其他组件（如浮层 `Popup`）渲染出的节点带的是宿主的 `scope id`，`Teleport` 到 `body` 后也不在当前组件的 `DOM` 子树内，此时 `scoped` 和 `:deep()` 都选不中，只能退回全局样式块

### 4. Shadow DOM（Web Components）

#### 概念

<br/>

浏览器原生支持的 `DOM` 和样式封装技术，创建完全隔离的 `DOM` 子树。

#### 实现

```js
class MyComponent extends HTMLElement {
  constructor() {
    super()
    
    // 创建Shadow DOM
    const shadow = this.attachShadow({ mode: 'open' })
    
    // 添加样式和内容
    shadow.innerHTML = `
      <style>
        /* 这些样式完全隔离，不影响外部 */
        button {
          background: blue;
          color: white;
          padding: 10px 20px;
        }
        /* 外部样式无法影响这里 */
      </style>
      
      <button>Click me</button>
    `
  }
}

customElements.define('my-component', MyComponent)
```

#### 特点

- **完全隔离**：`DOM` 和样式都完全独立
- **原生支持**：浏览器原生特性，无需构建工具
- **真正的封装**：外部无法访问内部 `DOM` 结构
- **事件重定向**：事件需要特别处理才能冒泡到外部

### 5. 全局命名空间（BEM + CSS 变量）

#### 概念

<br/>

不生成唯一类名，也不加属性选择器，而是靠**约定**划分命名空间：统一前缀（`el-` / `arco-` / `t-`）加上 `BEM` 规范约束类名结构，再通过 `CSS` 变量（`--el-color-primary`）开放主题能力。严格来说它不属于技术层面的隔离，冲突风险由命名规范和 `code review` 兜住。

原子类（`Tailwind`、`UnoCSS`）是同一类方案的极端形态：类名由配置里的前缀和规则拼出来，依旧不产生任何隔离，只是把「约定」从人工写 `BEM` 换成了工具生成。

#### BEM 命名规范

<br/>

`BEM` 是 `Block`（块）、`Element`（元素）、`Modifier`（修饰符）的缩写，本质是一套**类名命名约定**：不改变浏览器行为，只规定类名怎么拼。

```css
/* Block：独立、可复用的组件 */
.card { }

/* Element：块的组成部分，脱离块没有意义，用 __ 连接 */
.card__title { }
.card__body { }

/* Modifier：块或元素的变体，用 -- 连接 */
.card--dark { }
.card__title--large { }
```

```html
<div class="card card--dark">
  <h3 class="card__title card__title--large">标题</h3>
</div>
```

三条约定：

- **元素只有一层**：写 `.card__body`，不写 `.card__body__text`，更深的层级拆成新的块
- **修饰符表达变体**：`--primary`、`--large` 这类结构或尺寸差异
- **状态用 `is-` 前缀**：`is-disabled`、`is-active` 与变体分开，因为状态可以叠加在任意变体上（`element-plus` 的 `.el-button.is-disabled`、`TDesign` 的 `.t-is-disabled` 都是这个套路）

这样写的好处是选择器始终是**单个类**，权重恒定 `0,1,0`，不依赖 `DOM` 嵌套，结构变了样式也不会失效：

```css
/* 反例：靠嵌套定位，权重高、耦合结构、难覆盖 */
.card .body .title { color: red; }

/* 正例：一个类解决，使用方同名覆盖即可 */
.card__title { color: red; }
```

代价是类名冗长，而且**没有任何隔离能力**——它只是把类名当成事实上的命名空间，规范一松就退化成散落的全局类名。

#### 实现

```scss
// 编译前：SCSS / Less 里用 mixin 拼类名
@include b(button) {
  @include m(primary) {
    color: var(--el-color-white);
  }
}
```

```css
/* 编译后：类名全局可见，前缀 + BEM 结构 */
.el-button { ... }
.el-button--primary { ... }
.el-input__inner { ... }
.el-button.is-disabled { ... }

:root {
  --el-color-primary: #409eff;
}
```

```html
<button class="el-button el-button--primary">Click me</button>
```

#### 特点

- **无技术隔离**：类名仍是全局的，只保证自己的前缀不撞别人，同一前缀内部依旧可能冲突
- **主题能力强**：颜色、圆角、间距收敛到 `CSS` 变量，换肤和暗色模式只需覆盖变量
- **方便外部覆盖**：使用方写同名选择器或改变量即可定制，这正是组件库必须保留的能力
- **零运行时开销**：构建时编译成静态 `CSS`，`SSR` 天然友好
- **依赖规范**：没有 `BEM` 和前缀约定，这套方案会迅速退化成一堆散落的全局类名

### 对比分析

| 特性 | `CSS-in-JS` | `CSS Modules` | `Scoped CSS` | `Shadow DOM` | 全局命名空间 |
|------|-----------|-------------|------------|------------|------------|
| **作用域** | 运行时生成样式（哈希类名去重） | 构建时生成唯一类名 | 属性选择器限制 | 完全隔离的 `DOM` 树 | 约定前缀 + `BEM` |
| **样式封装** | ✓ | ✓ | ✓ | ✓✓（最强） | ✗（仅命名约定） |
| **DOM封装** | ✗ | ✗ | ✗ | ✓ | ✗ |
| **动态样式** | ✓✓ | 有限 | 有限 | ✓ | 有限（靠 `CSS` 变量） |
| **构建依赖** | 需要 | 需要 | 需要 | 不需要 | 需要 |
| **性能** | 运行时开销 | 构建时处理 | 构建时处理 | 原生性能好 | 构建时处理 |
| **学习曲线** | 中 | 低 | 低 | 中高 | 低 |
| **框架绑定** | 历史与 `React` 生态绑定最深 | 框架无关 | 主要在 `Vue` | 框架无关 | 框架无关 |
| **SSR支持** | 部分库支持 | ✓ | ✓ | 原生支持 | ✓ |
| **样式继承** | 支持 | 支持 | 有限 | 默认隔离，需手动开放 | 支持 |

### 主流组件库的实现归属

<br/>

按上面的分类核对目前主流的 `Vue` 组件库（版本取本地源码或官方仓库主干）：

| 组件库 | 归类 | 实现要点 |
|--------|------|---------|
| `ant-design-vue` 4.x | `CSS-in-JS` | 内置 `cssinjs`，`useStyle` 返回 `[wrapSSR, hashId]`；类名是全局 `ant-btn` 加哈希类，哈希只用于样式去重和换肤，不是隔离 |
| `naive-ui` 2.x | `CSS-in-JS` | `css-render` + `BEM` 插件，运行时 `style.mount({ head: true })` 注入 `<style>`；每个实例内联 `--n-*` 变量 |
| `element-plus` 2.x | 全局命名空间 | `theme-chalk` 用 `SCSS` 的 `b()/e()/m()` 生成 `BEM`，`$namespace: 'el'`，颜色统一走 `--el-*` |
| `arco-design` 2.x | 全局命名空间 | `Less` + `@prefix`（`arco-`），用扁平后缀（`.arco-btn-primary`）而非 `__`，变量为 `--color-*` / `--arcoblue-*` |
| `TDesign` 1.x | 全局命名空间 | 样式在 `tdesign-common`，`Less` 变量直接别名到 `CSS` 变量（`@brand-color-6: var(--td-brand-color-6)`），`[theme-mode="dark"]` 换肤 |
| `vue-amazing-ui` 4.x | 全局命名空间 | 组件样式统一使用全局 `<style lang="less">` 并移除 `scoped`，类名统一 `va-` 前缀（`.va-button` 等），动画与过渡名也带 `va-<组件短名>-*` 前缀；样式仅作用于库元素，主题走 `--va-*` 变量；浮层面板由 `Popup` 渲染后 `Teleport` 到 `body` |

有两点容易误判：

- **`CSS-in-JS` 不等于类名隔离**：`ant-design-vue`、`naive-ui` 的哈希类名和变量注入解决的是样式去重、按 `token` 换肤、`SSR` 收集，组件类名依旧是全局的 `ant-` / `n-` 前缀，隔离强度和「前缀约定」同级
- **组件库极少用严格隔离**：样式必须允许使用方从外部覆盖，所以主流库都选「全局前缀 + 变量」，`Scoped CSS` 是少数派，也基本没有库把 `Shadow DOM` 作为默认方案

### 使用场景建议

#### 选择`CSS-in-JS`当：

- 需要样式直接读 `props`，且是纯 `CSR` 场景（`RSC` / 重 `SSR` 项目要谨慎）
- 需要高度动态的样式（主题切换、动画等）
- 希望样式与组件逻辑紧密结合
- 不介意一定的运行时开销

#### 选择`CSS Modules`当：

- 希望接近传统 `CSS` 开发体验
- 项目对性能要求较高（减少运行时开销）
- 需要与多种框架配合使用
- 团队更熟悉 `CSS` 预处理器

#### 选择`Scoped CSS`当：

- 使用 `Vue.js` 框架
- 需要简单直接的样式隔离
- 希望保持单文件组件结构

#### 选择`Shadow DOM`当：

- 开发可复用的`Web Components`
- 需要最强的样式和 `DOM` 隔离
- 构建跨框架的组件库
- 不希望依赖构建工具

#### 选择`全局命名空间`当：

- 开发组件库或 `UI` 框架，需要让使用方从外部覆盖样式
- 有统一的 `BEM` 命名规范和主题变量体系
- 希望构建时输出静态 `CSS`，避免运行时开销

#### 按生态看（`Vue` / `React`）：

- **`Vue`**：有 `scoped` 兜底，业务项目通常直接用它做组件级隔离，主题交给全局 `CSS` 变量
- **`React`**：没有等价的编译期作用域，新项目多用原子类（`Tailwind` + `shadcn/ui`），需要构建期隔离时用 `CSS Modules`；运行时 `CSS-in-JS` 受 `RSC` 限制在退潮，只剩存量项目和纯 `CSR` 场景（`State of CSS 2025` 调查中 `Tailwind` 是使用人数最多的 `CSS` 框架，约 `51%`）

### 混合使用案例

<br/>

实际项目中经常混合使用多种技术：

```js
// 示例：在Web Components中使用CSS-in-JS
class MyComponent extends HTMLElement {
  constructor() {
    super()
    const shadow = this.attachShadow({ mode: 'open' })
    
    // 使用CSS-in-JS库生成样式
    const styles = css`
      button {
        background: ${this.getAttribute('color') || 'blue'};
        color: white;
      }
    `
    
    shadow.innerHTML = `
      <style>${styles}</style>
      <button><slot></slot></button>
    `
  }
}
```

### 总结

<br/>

每种技术都有其适用场景，选择时需要考虑：

1. **项目需求**：是否需要完全的 `DOM` 隔离？样式的动态程度如何？
2. **技术栈**：使用的框架对哪种方案支持更好？
3. **团队熟悉度**：团队成员对哪种技术更熟悉？
4. **性能要求**：是否可以接受运行时开销？

实际落地时，业务项目偏轻量：`Vue` 侧用 `scoped`，`React` 侧用原子类或 `CSS Modules`，都是为了少写选择器、少碰运行时；组件库则是例外——`element-plus`、`arco-design`、`TDesign` 直接用第五种，`ant-design-vue`、`naive-ui` 虽然归在 `CSS-in-JS`，类名同样是全局前缀。原因是组件库必须允许使用方从外部覆盖样式，严格隔离反而成了障碍，`Shadow DOM` 基本没有库作为默认方案。

## [Element.attachShadow()](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/attachShadow)

`Element.attachShadow()` 方法给指定的元素挂载一个 `Shadow DOM`，并且返回对 `ShadowRoot` 的引用。

### 可以被挂载的 `shadow DOM` 元素

<br/>

要注意的是，不是每一种类型的元素都可以附加到 `shadow root`（影子根）下面。出于安全考虑，一些元素不能使用 `shadow DOM`（例如`<a>`），以及许多其他的元素。下面是一个可以挂载 `shadow root` 的元素列表：

- 任何带有有效的名称且可独立存在的（`autonomous`）自定义元素
- `<article>`
- `<aside>`
- `<blockquote>`
- `<body>`
- `<div>`
- `<footer>`
- `<h1>`
- `<h2>`
- `<h3>`
- `<h4>`
- `<h5>`
- `<h6>`
- `<header>`
- `<main>`
- `<nav>`
- `<p>`
- `<section>`
- `<span>`

### 语法

```js
attachShadow(options)
```

### 参数

`options`: 一个包括下列字段的对象：
  - `mode`<br/>
    指定 `Shadow DOM` 树封装模式的字符串，可以是以下值：
    - `open`: `shadow root` 元素可以从 `js` 外部访问根节点，例如使用 `Element.shadowRoot`:

    ```js
    element.attachShadow({ mode: "open" })
    element.shadowRoot // 返回一个 ShadowRoot 对象
    ```

    - `closed`: 拒绝从 `js` 外部访问关闭的 `shadow root` 节点

    ```js
    element.attachShadow({ mode: "closed" })
    element.shadowRoot // 返回 null
    ```

  - `delegatesFocus` <va-tag :bordered="false" color="cyan">可选</va-tag><br/>
    一个布尔值，当设置为 `true` 时，指定减轻自定义元素的聚焦性能问题行为。当 `shadow DOM` 中不可聚焦的部分被点击时，让第一个可聚焦的部分成为焦点，并且 `shadow host`（影子主机）将提供所有可用的 `:focus` 样式。

### 返回值

<br/>

返回一个 `ShadowRoot` 对象或者 `null`。
