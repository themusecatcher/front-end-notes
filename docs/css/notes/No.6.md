# Note 6

<va-back-top />

## CSS `object-fit` 属性

[`object-fit` 参考文档](https://developer.mozilla.org/zh-CN/docs/Web/CSS/object-position)

> `object-fit` 属性指定元素的内容应该如何去适应指定容器的高度与宽度。<br>`object-fit` 一般用于 `img` 和 `video` 标签，一般可以对这些元素进行保留原始比例的剪切、缩放或者直接进行拉伸等。

您可以通过使用 `object-position` 属性来切换被替换元素的内容对象在元素框内的对齐方式。

值 | 描述
-- | --
`fill` | 默认，**不保证保持原有的比例，内容拉伸填充整个内容容器**。
`contain` | **保持原有尺寸比例。内容被缩放**。
`cover` | **保持原有尺寸比例。但部分内容可能被剪切**。
`none` | **保留原有元素内容的长度和宽度**，也就是说内容不会被重置。
`scale-down` | **保持原有尺寸比例**。内容的尺寸与 `none` 或 `contain` 中的一个相同，取决于它们两个之间谁得到的对象尺寸会更小一些。

> `object-position`：属性一般与 `object-fit` 一起使用，用来设置元素的位置。<br>`object-position`： 一般用于 `img` 和 `video` 标签。

值 | 描述
-- | --
`position` | 指定 `image` 或 `video` 在容器中的位置。**第一个值为 x 坐标位置的值，第二个值为 y 坐标位置的值**。

表示的方式有：

```less
object-position: 50% 50%; // 即水平垂直居中
object-position: right top;
object-position: left bottom; // center center
object-position: 250px 125px;
```

## 引入并使用特定字体

```html
<p class="u-font">字体</p>
```

```css
.u-font {
  font-family: SourceHanSerifCN;
  font-size: 28px;
  font-weight: 600;
  color: #333333;
  line-height: 40px;
}
@font-face {
  font-family: SourceHanSerifCN;
  src: url(~@/assets/fonts/SourceHanSerifCN-SemiBold.otf);
}
```

::: tip
浏览器支持：现代浏览器均已支持 `@font-face`，字体格式推荐按 `woff2 → woff → ttf` 的顺序做回退，`woff2` 压缩率最高（IE 时代的 `.eot`、`.ttf/.otf` 兼容写法已无必要）。

另外 `src: url(~@/assets/...)` 中的 `~@` 是 **webpack 别名解析**的写法，只在 vue-cli / webpack 项目下有效，Vite 中应直接使用相对路径或 `@/`（需配置 `resolve.alias`）。
:::

## `box-sizing` 属性

`box-sizing` 决定 **`width` / `height` 究竟算到哪一层盒子**：只算内容区，还是把 `padding` 与 `border` 也算进去。两种取值都**不包含 `margin`**，外边距始终在盒子外部。

语法：`box-sizing: content-box | border-box`（初始值 `content-box`，**不是继承属性**）

值 | 说明
-- | --
`content-box` | **默认值，标准盒模型（`CSS2.1` 行为）**。`width` / `height` 只表示**内容区**尺寸，`padding` 与 `border` 在内容区之外额外增加。例如 `width: 350px; border: 10px solid black` 的元素实际占据 **370px**（350 + 10 × 2）。
`border-box` | **IE 怪异模式（Quirks）使用的盒模型**。`width` / `height` 包含**内容区 + `padding` + `border`**，但不含 `margin`。同样的样式实际占据 **350px**，内容区被压缩为 **330px**（350 − 10 × 2）。内容区尺寸最小为 `0`，不会为负，因此无法用 `border-box` 让元素「消失」。

> `inherit`、`initial`、`unset`、`revert` 属于 **CSS 全局关键字**，对所有属性都适用，并非 `box-sizing` 独有的取值。

::: tip 两种盒模型的尺寸换算
以 `width: 160px; height: 80px; padding: 20px; border: 8px solid` 为例：

- `content-box`：总宽 = 160 + 20 × 2 + 8 × 2 = **216px**，总高 = 80 + 20 × 2 + 8 × 2 = **136px**，内容区仍是 160 × 80
- `border-box`：总宽 = **160px**，总高 = **80px**，内容区被压缩为 104 × 24

新项目通常直接统一成 `border-box`，让「写多少就占多少」：

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

但**对外发布的组件库要谨慎**：若使用方站点没有设置该值，组件在对方项目里的尺寸表现会与本地不同，建议在组件内部显式声明 `box-sizing`。
:::

## `:root` 伪类

`:root` 这个 `CSS` 伪类匹配文档树的根元素。对于 `HTML` 来说，`:root` 表示 `<html>` 元素——两者的差别不在「选中谁」，而在**权重**：它们命中同一个元素，但 `:root` 的优先级更高。

**先简单说下「特异性」（`specificity`）**

特异性是浏览器在**多条规则命中同一个元素、且声明了同一个属性**时，用来决定「听哪一条」的计分规则。它按三元组 `(a, b, c)` **逐位比较**（不是把分数相加），高位大者直接胜出：

| 组成 | 计入 | 记作 |
|--|--|--|
| `#id` | ID 选择器 | a |
| `.class`、`[attr]`、`:hover` | 类 / 属性 / 伪类 | b |
| `div`、`::before` | 类型选择器 / 伪元素 | c |

通用选择器 `*` 与组合符（空格、`>`、`+`、`~`）不计分；`:where()` 内部计 `0` 分，`:is()` / `:not()` 取括号内最高值；行内 `style` 高于以上所有选择器（`!important` 除外）。

于是 `html` 是 `(0, 0, 1)`，`:root` 是 `(0, 1, 0)`——伪类占 `b` 位，所以在其他条件相同时，**`:root` 会压过 `html`**。

**这就是 `:root` 更适合当「全局宿主」的原因**

1. **更容易压住已有样式**：组件库、老项目普遍用 `html` / `body` 写全局样式，在 `:root` 里声明同名属性天然胜出，不必靠 `!important`。
2. **不绑定标签名**：`:root` 匹配的是「文档树的根元素」，独立 `SVG` / `XML` 文档的根节点同样命中；`html` 只在 `HTML` 命名空间下生效。
3. **变量天然全局**：根元素是所有元素的祖先，在这里声明的自定义属性会被整棵树继承，这也是社区惯例写成 `:root { --x: ... }` 的原因。

在声明全局 `CSS` 变量时 `:root` 会很有用：

```css
:root {
  --main-color: hotpink;
  --pane-padding: 5px 12px;
}
```

使用变量：

```css
.test {
  color: var(--main-color);
}
```

::: warning 覆盖 `:root` 时的权重陷阱
`[data-theme='dark']` 的特异性同样是 `(0, 1, 0)`，与 `:root` 平级，此时只能靠书写顺序决胜，顺序写反主题就切不动。所以主题覆盖通常写成 `html[data-theme='dark']`（`(0, 1, 1)`）或 `:root[data-theme='dark']`（`(0, 2, 0)`），参见 [SASS · 主题切换](/css/sass/No.2) 中的写法。

另外 `:root` 只匹配文档树根，**Shadow DOM 内部拿不到它**（shadow root 不是元素），组件里需要改用 `:host` 或依赖变量继承。
:::

## 固定宽度内，实现不同字数人名左右对齐排列

<p class="u-name">王二</p>
<p class="u-name">王小二</p>

<style lang="less">
.u-name {
  width: 120px;
  height: 40px;
  font-size: 28px;
  font-weight: 400;
  color: #333333;
  line-height: 40px;
  text-align: justify;
  &::after {
    content: '';
    display: inline-block;
    width: 100%;
  }
}
</style>

```html
<p class="u-name">王二</p>
<p class="u-name">王小二</p>
```

```less
.u-name {
  width: 120px;
  height: 40px;
  font-size: 28px;
  font-weight: 400;
  color: #333333;
  line-height: 40px;
  text-align: justify;
  &::after {
    content: '';
    display: inline-block;
    width: 100%;
  }
}
```

::: tip 这段「魔法」的原理
`text-align: justify` 只对**除最后一行以外**的行生效。这里只有一行文本，而这唯一的一行**同时也是「最后一行」**，所以「王二」默认不会被拉开。

`::after` 生成的空 `inline-block` 宽度是 `100%`，放不进首行剩余的空间，会被挤到**下一行**；于是「王二」所在的那一行不再是最末行（最末行变成了这个看不见的空元素），`justify` 才开始对它生效。它是**布局手段，不是装饰**，删掉就会退回不拉伸的状态。

现代浏览器也可以直接用 `text-align-last: justify`（`Safari 16+` 支持），只有需要兼容更老的版本时才继续保留上面的 `::after` 方案。
:::

## 如何动态设置伪元素 `::before` 和 `::after` 样式

> 用 CSS 变量把值传给伪元素：`var(--border-width)`

**为什么是 `&::before` 而不是 `&:before`**

`::` 是 **伪元素**（`pseudo-element`）的标准写法，`:` 是 **伪类**（`pseudo-class`）的写法。`before` / `after` / `first-line` / `first-letter` 属于 `CSS2.1` 时代的伪元素，当时用单冒号书写，浏览器为向后兼容一直保留，所以 `:before` 至今仍然生效；但 `::selection`、`::placeholder`、`::marker` 等较新的伪元素**只认双冒号**，写成单冒号会直接失效。统一用 `::` 既能通过 `stylelint` 的 `selector-pseudo-element-colon-notation: double` 检查，也避免同一份代码里混用两种写法。

| 写法 | 类型 | 是否生效 |
|--|--|--|
| `&::before` | 伪元素（标准写法） | 是 |
| `&:before` | 伪元素（兼容写法） | 是，但仅限 `before` / `after` / `first-line` / `first-letter` |
| `:hover`、`:nth-child()` | 伪类 | 是 |
| `::hover` | — | 否，伪类不能写双冒号 |

`&` 只是 Sass / Less 的**父选择器占位符**，`&::before` 编译后就是 `.m-divider::before`，冒号数量不会被预处理成别的形式。

```html
<!-- Vue：用对象写法设置自定义属性更清晰，变量名必须带 -- 前缀 -->
<div
  class="m-divider"
  :style="{ '--border-width': borderWidth + 'px' }">
</div>
```

```less
.m-divider {
  display: flex;
  align-items: center;
  margin: 16px 0;
  width: 100%;
  min-width: 100%;
  &::before,
  &::after {
    position: relative;
    width: 50%;
    border-top-width: var(--border-width, 1px); // 兜底值：变量未定义时避免整条声明失效
    border-top-style: solid;
    border-top-color: rgba(5, 5, 5, 0.06);
    transform: translateY(50%); // 像素级视觉微调，容器已 align-items: center 时可省略
    content: ''; // 伪元素必须声明 content 才会生成
  }
}
```

::: tip 为什么变量能作用到伪元素
自定义属性（`--*`）是**可继承**的：声明在宿主元素上的 `--border-width`，会被它的 `::before` / `::after` 继承到，所以伪元素里能读到。

反过来，伪元素**没有独立的 DOM 节点**，`document.querySelector('.m-divider::before')` 选不中、JavaScript 也无法直接改它的样式——只能像上面这样通过宿主元素的 CSS 变量、类名切换或 `:style` 间接控制。这就是「动态设置伪元素样式」只能走 CSS 变量这条路的原因。
:::

## flex布局介绍

- 父级元素设置为 `flex` 布局后，其流内子元素（flex item）上的 `float`、`clear`、`vertical-align` 都不再生效：flex item 不处于块级格式化上下文中，浮动无从谈起；垂直对齐改由 `align-items` / `align-self` 控制
- 父级元素设置为 `flex` 布局后，所有子元素都会成为 **flex item**，其 `display` 会被「块级化」（blockification：`inline` → `block`、`inline-block` → `block`、`inline-flex` → `flex`），但改的只是**外在显示类型**，内在类型保留
- 块级化**不等于**它变成块级盒子：flex item 本质是 **flex-level box**，位置与尺寸由 flex 容器接管。因此宽度既不是块级盒子的「撑满父容器」，也不是 `inline-block` 的「收缩包裹」，而由 `flex-basis` / `flex-grow` / `flex-shrink` 与内容尺寸共同决定

[MDN flex 布局基本概念](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox)

[`flex` 布局](https://www.runoob.com/w3cnote/flex-grammar.html)

> flex 属性用于设置或检索弹性盒模型对象的子元素如何分配空间。<br>flex 属性是 flex-grow、flex-shrink 和 flex-basis 属性的简写属性。<br>**`flex: 1;` 让所有弹性盒模型对象的子元素都有相同的长度，且忽略它们内部的内容**
```css
/* flex: 1; */
.item {
  flex-grow: 1;   /* 允许元素扩展（占满剩余空间） */
  flex-shrink: 1; /* 允许元素收缩（避免溢出容器） */
  flex-basis: 0;  /* 初始大小为 0（基于剩余空间分配） */
}
```

[flex 简写属性](https://developer.mozilla.org/zh-CN/docs/Web/CSS/flex)

语法：`flex: flex-grow flex-shrink flex-basis|auto|initial|inherit;`

默认: `0 1 auto`

属性值 | 描述
-- | --
[`flex-grow`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/flex-grow) | 一个数字，默认 `0`，规定**项目将相对于其他灵活的项目进行扩展的量**。
[`flex-shrink`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/flex-shrink) | 一个数字，默认 `1`，规定**项目将相对于其他灵活的项目进行收缩的量**。`flex-shrink: 0`: 表示该项目不缩小
[`flex-basis`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/flex-basis) | 项目的长度，默认 `auto`，合法值："`auto`"、"`inherit`" 或一个后跟 "`%`"、"`px`"、"`em`" 或任何其他长度单位的数字。
`auto` | 与 `1 1 auto` 相同。
`none` | 与 `0 0 auto` 相同。
`initial` | 设置该属性为它的默认值，即为 `0 1 auto`。请参阅 initial。
`inherit` | 从父元素继承该属性。请参阅 inherit。

## 网格间距 [`gap`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/gap)

CSS `gap` 简写属性用于**设置行与列之间的间隙**（网格间距）。

规范的早期版本将该属性命名为 `grid-gap`，且为了保持与旧网站的兼容性，浏览器仍然会接受 `grid-gap` 作为 `gap` 的别名。

### 语法

```css
/* 一个 <length> 值 */
gap: 20px;
gap: 1em;
gap: 3vmin;
gap: 0.5cm;

/* 一个 <percentage> 值 */
gap: 16%;
gap: 100%;

/* 两个 <length> 值 */
gap: 20px 10px;
gap: 1em 0.5em;
gap: 3vmin 2vmax;
gap: 0.5cm 2mm;

/* 一个或两个 <percentage> 值 */
gap: 16% 100%;
gap: 21px 82%;

/* calc() 值 */
gap: calc(10% + 20px);
gap: calc(20px + 10%) calc(10% - 5px);

/* 全局值 */
gap: inherit;
gap: initial;
gap: revert;
gap: revert-layer;
gap: unset;
```

该属性用来表示 `<'row-gap'>` 和可选的 `<'column-gap'>` 的值。如果缺失 `<'column-gap'>`，则其会被设置成跟 `<'row-gap'>` 一样的值。

`<'row-gap'>` 和 `<'column-gap'>` 都可以用 `<length>` 或者 `<percentage>` 来指定。

### 值

- `<length>`: 网格线之间的间隙宽度。
- `<percentage>`: 网格线之间的间隙宽度，为相对于当前元素尺寸的百分比。

### 示例

#### 单值写法

只写一个 `gap` 值时，行间距与列间距相同，等价于写成两个相同的值：

```css
.gap-single {
  gap: 20px; // 等价于 gap: 20px 20px
  gap: 1em;  // 等价于 gap: 1em 1em
}
```

需要行列间距不同时才写两个值，顺序为「行间距 列间距」，如 `gap: 20px 5px`。

#### 弹性布局

```html
<div id="flexbox">
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

```css
#flexbox {
  display: flex;
  flex-wrap: wrap; // 超出后换行，默认 nowrap 不换行
  width: 300px;
  gap: 20px 5px; // [行间距, 列间距]: 20px 5px
}
#flexbox > div {
  border: 1px solid green;
  background-color: lime;
  flex: 1 1 auto;
  width: 100px;
  height: 50px;
}
```

#### 网格布局

```html
<div id="grid">
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

```css
#grid {
  display: grid;
  height: 200px;
  grid-template: repeat(3, 1fr) / repeat(3, 1fr);
  gap: 20px 5px; // [行间距, 列间距]: 20px 5px
}
#grid > div {
  border: 1px solid green;
  background-color: lime;
}
```

## 只设置单边阴影 `box-shadow`

语法：`box-shadow: h-shadow v-shadow blur spread color inset;`
值 | 说明
-- | --
h-shadow | 必需的。**水平阴影的位置**。允许负值
v-shadow | 必需的。**垂直阴影的位置**。允许负值
blur | 可选。**模糊距离**
spread | 可选。**阴影的大小**
color | 可选。**阴影的颜色**。在CSS颜色值寻找颜色值的完整列表
inset | 可选。从外层的阴影（开始时）改变阴影内侧阴影

- 只设置**底部**阴影：

  ```css
  box-shadow: 0 5px 5px 0 rgba(0,0,0,0.08);
  ```

- 只设置**顶部**阴影：
  
  ```css
  box-shadow: 0 -5px 5px 0 rgba(0,0,0,0.08);
  ```

- 只设置**左部**阴影：
  
  ```css
  box-shadow: -5px 0 5px 0 rgba(0,0,0,0.08);
  ```

- 只设置**右部**阴影：

  ```css
  box-shadow: 5px 0 5px 0 rgba(0,0,0,0.08);
  ```

## `vw` 单位相关问题<va-tag :bordered="false" color="cyan">慎用</va-tag>

::: danger
在windows系统中，页面有垂直滚动时，垂直滚动条会占用部分视口宽度，使用 `100vw` 时，由于 `100vw > 100%`，导致页面会出现横向滚动条
:::

## 线性渐变[linear-gradient()](https://developer.mozilla.org/zh-CN/docs/Web/CSS/gradient/linear-gradient)

`CSS` `linear-gradient()` 函数用于**创建一个表示两种或多种颜色线性渐变的图片**。其结果属于`<gradient>`数据类型，是一种特别的`<image>`数据类型。

```css
/* 渐变轴为45度，从蓝色渐变到红色 */
linear-gradient(45deg, blue, red);

/* 从右下到左上、从蓝色渐变到红色 */
linear-gradient(to left top, blue, red);

/* 从下到上，从蓝色开始渐变、到高度 40% 位置是绿色渐变开始、最后以红色结束 */
linear-gradient(0deg, blue, green 40%, red);
```

### 线形渐变的构成

<br/>

线性渐变由一个轴 (梯度线) 定义，其上的每个点具有两种或多种的颜色，且轴上的每个点都具有独立的颜色。为了构建出平滑的渐变，`linear-gradient()` 函数构建一系列垂直于渐变线的着色线，每一条着色线的颜色则取决于与之垂直相交的渐变线上的色点

<br/>

默认情况下，从一个颜色的终止点平滑的过渡到另一个颜色的终止点，颜色之间的中点是两个颜色转换的中点。你可以将中点移动到这两个颜色之间的任意位置，方法是在两个颜色之间添加未标记的 %，以指示颜色的中转位置。下面的示例是从起始点到 10% 的位置标记红色，从 90% 到结束标记蓝色。在 10% 到 90% 之间，颜色从红色过渡到蓝色，然而过渡的中点是在 30% 的标记上，而不是在没有 30% 中转点的情况下会默认为 50%。

```css
linear-gradient(red 10%, 30%, blue 90%);
```

### 语法

- `<side-or-corner>`
  **描述渐变线的起始点位置**。它包含 to 和两个关键词：第一个**指出水平位置** `left` or `right`，第二个**指出垂直位置** `top` or `bottom`。关键词的**先后顺序无影响，且都是可选的**。 `to top`, `to bottom`, `to left` 和 `to right` 这些值会被转换成角度 `0 度`、`180 度`、`270 度`和 `90 度`。其余值会被转换为一个以向顶部中央方向为起点顺时针旋转的角度。渐变线的结束点与其起点中心对称。

- `<angle>`
  用角度值指定渐变的方向（或角度）。**向上是 0 度。角度顺时针增加**。

- `<linear-color-stop>`
  由一个`<color>`值组成，并且跟随着一个可选的终点位置（可以是一个百分比值或者是沿着渐变轴的`<length>`）。`CSS` 渐变的颜色渲染采取了与 `SVG` 相同的规则。

- `<color-hint>`
  颜色中转点是一个插值提示，它**定义了在相邻颜色之间渐变如何进行**。长度**定义了在两种颜色之间的哪个点停止渐变颜色应该达到颜色过渡的中点**。如果省略，颜色转换的中点是两个颜色停止之间的中点。

### 示例

- `45 度`渐变

  ```html
  <div style="width: 200px; height: 200px;"></div>
  ```

  ```css
  div {
    background: linear-gradient(45deg, red, blue);
  }
  ```

- 从 `60%` 的梯度线开始的渐变

  ```html
  <div style="width: 200px; height: 200px;"></div>
  ```

  ```css
  div {
    background: linear-gradient(135deg, red, red 60%, blue);
  }
  ```

- 具有多个颜色停止的渐变

  ```html
  <div>A rainbow made from a gradient</div>
  ```

  ```css
  div {
    background: linear-gradient(
      to right,
      red,
      orange,
      yellow,
      green,
      blue,
      indigo,
      violet
    )
  }
  ```

## 径向渐变[radial-gradient()](https://developer.mozilla.org/zh-CN/docs/Web/CSS/gradient/radial-gradient)

`radial-gradient()` `CSS` 函数创建一个图像，该图像由从原点辐射的两种或多种颜色之间的渐进过渡组成。它的形状可以是圆形或椭圆形。函数的结果是 `<gradient>` 数据类型的对象。这是一种特别的 `<image>`。

### 语法

```css
/* 在容器中心的渐变，从红色开始，变成蓝色，最后变成绿色 */
radial-gradient(circle at center, red 0, blue, green 100%)
```

径向渐变通过指定渐变的中心（0% 椭圆所在的位置）和结束形状（100% 椭圆）的大小和形状来指定。

### 值

- `<position>`
  与 `background-position` 或者 `transform-origin` 类似。如果没有指定，**默认为中心点**。

- `<ending-shape>`
  **渐变结束时的形状**。圆形（渐变的形状是一个半径不变的正圆）或椭圆形（轴对称椭圆）。默认值为椭圆。

- `<size>`
  **确定渐变结束形状的大小**。如果省略，则**默认为最远角**。它可以显式给出，也可以通过关键字给出。出于关键字定义的目的，将梯度框边缘视为在两个方向上无限延伸，而不是有限线段。

- `<linear-color-stop>`
色值结束点（`color stop`）的 `<color>` 值，后跟一个或两个可选的停止位置（沿渐变轴的 `<percentage>` 或 `<length>`）。`0% `的百分比，或者 `0` 的长度，代表渐变的中心；值 `100%` 表示结束形状与虚拟渐变射线的交点。两者之间的百分比值线性定位在梯度射线上。包括两个停止位置相当于在两个位置声明了两个颜色相同的色值结束点。

- `<color-hint>`
`color-hint` 是一个插值提示，定义了相邻色标之间的渐变如何进行。长度定义了两种颜色之间的哪个点渐变颜色应该到达颜色过渡的中点。如果省略，颜色过渡的中点是两个色值结束点之间的中点。

### 示例

- 简单的渐变

  ```css
  .radial-gradient {
    <!-- 颜色值后的百分比表示指定颜色的标准中心线位置 -->
    background-image: radial-gradient(cyan 0%, transparent 20%, salmon 40%);
  }
  ```

- 非居中渐变

  ```css
  .radial-gradient {
    background-image: radial-gradient(
      farthest-corner at 40px 40px,
      #f35 0%,
      #43e 100%
    );
  }
  ```

### [CSS渐变](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_images/Using_CSS_gradients)