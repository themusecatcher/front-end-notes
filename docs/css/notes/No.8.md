# Note 8

<va-back-top />

## [position](https://developer.mozilla.org/zh-CN/docs/Web/CSS/position)

`position` 指定元素的定位类型，默认值 `static`。它决定了元素**是否脱离文档流**，以及发生偏移时**以谁为参照**。这个参照物在规范里叫**包含块（containing block）**，不同定位方式的包含块不一样，详见本文后面的「`width: 100%` 的百分比参考什么？」。

JavaScript 语法：`object.style.position = 'absolute'`

| `position` 值 | 是否脱离文档流（normal flow） | 是否影响兄弟元素位置 | 定位基准（包含块） | 整页滚动时的表现 | 典型使用场景 |
| -- | -- | -- | -- | -- | -- |
| `static` | 不脱离，元素正常留在文档流中 | 不影响，兄弟元素按正常顺序依次排列 | 不会产生偏移；百分比尺寸以最近的块容器祖先的 `content box`（内容盒）为基准 | 跟着文档一起上移 | 默认布局，不需要定位时使用 |
| `relative` | 不脱离，元素原本占的位置继续保留 | 不影响，兄弟元素不会重排；但偏移后可能盖住相邻元素 | 相对于元素自身在文档流中原本的位置进行偏移 | 跟着文档一起上移 | 微调元素位置；或作为绝对定位子元素的参照物 |
| `absolute` | 脱离，元素不再占据原来的空间 | 影响，后面的元素会顶到它原来的位置上 | 相对于最近的非 `static` 定位祖先元素的 `padding box`（内边距盒）定位；**如果找不到这样的祖先，就相对于初始包含块（ICB）定位** | 跟着文档一起上移，会滚出视口 | 弹窗、下拉菜单、角标、遮罩层 |
| `fixed` | 脱离，元素不再占据原来的空间 | 影响，后面的元素会顶到它原来的位置上 | 相对于浏览器视口（viewport）定位；祖先创建了包含块（`transform` / `filter` / `contain` 等）时，改为相对于该祖先定位 | 固定不动，始终停在视口上的同一位置 | 吸顶导航栏、回到顶部按钮、全屏遮罩 |
| `sticky` | 不脱离，元素原本占的位置继续保留 | 不影响，兄弟元素不会重排 | 未到达阈值时相对于自身原本的位置；越过阈值后相对于最近的滚动容器固定 | 阈值范围内跟着文档上移，越过阈值后停在容器内的固定位置 | 表头吸顶、目录跟随、字母索引导航 |
| 全局关键字 | — | — | `inherit` 继承父元素的值，`initial` 重置为初始值，`unset` 自动判断继承或重置，`revert` 回滚到浏览器默认样式 | — | — |

> `sticky` 必须至少指定一个阈值（`top` / `right` / `bottom` / `left`），否则行为等同于 `relative`。

**术语说明**

- **文档流（normal flow）**：元素按默认规则从上到下、从左到右依次排列的布局方式
- **包含块（containing block，CB）**：计算元素尺寸和偏移位置时使用的参照矩形，不同定位方式的包含块不一样
- **初始包含块（initial containing block，ICB）**：浏览器自动创建的虚拟矩形，文档中没有对应的元素。它固定在文档左上角 `(0, 0)`，大小等于视口。所谓「页面滚动时跟着移动」，指的是**拖动窗口滚动条滚动整个页面**时，元素跟着内容一起上移、滚出屏幕；而某个盒子设了定高 + `overflow: auto` 在内部滚动，属于局部滚动，不会带着它走
- **视口（viewport）**：浏览器窗口中真正用来显示网页的可视区域，不包含地址栏、工具栏
- **padding box（内边距盒）**：边框内侧的矩形，等于内容区加上四周的 `padding`，不包含 `border` 和 `margin`
- **content box（内容盒）**：真正承载内容的区域，不包含 `padding` 和 `border`
- **阈值**：`top` / `right` / `bottom` / `left` 四个偏移属性中至少指定一个，它决定元素滚动到哪个位置时开始「粘住」
- **UA（User Agent，用户代理）**：代表用户获取并呈现网页的程序，日常语境下就是浏览器。规范里说的「由 UA 创建」「UA 样式表」，指的都是「由浏览器实现决定」，而不是由某个元素决定

### 先看懂概念：盒模型四层与 `padding box`

后面 `absolute` 会反复提到「包含块是祖先的 `padding box`」，先把盒子由内到外拆开：

```text
margin box       最外层：再加 margin，永远不参与定位基准
└─ border box    边框外沿：含 border
   └─ padding box  ← 定位基准取这一层：含 padding，不含 border / margin
      └─ content box 内容区：static 元素的 width 百分比基准
```

- **content box**：真正放内容的地方
- **padding box**：`content box` + `padding`，边界是**边框内沿**
- **border box**：`padding box` + `border`，`box-sizing: border-box` 时 `width` 指的就是这一层
- **margin box**：再往外加 `margin`

所以「包含块是 `padding box`」很具体：绝对定位元素的 `top: 0; left: 0` 对齐的是**边框内侧**的左上角，基准尺寸 = 内容宽高 + 左右上下 `padding`。

```html
<div class="parent">
  <div class="child"></div>
</div>
```

```css
.parent {
  position: relative;
  width: 200px;
  padding: 20px;            /* 左右各 20px，算进包含块 */
  border: 10px solid #333;  /* 不算进包含块 */
}

.child {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;              /* 200 + 20 × 2 = 240px，正好铺满 padding box */
  height: 40px;
  background: #f60;
}
```

效果：`.child` 从**边框内侧**开始铺开，刚好盖住父元素的整个 `padding box`（内容区 + 两侧 `padding`），`240px` 的总宽比 `200px` 的内容区宽出两圈 `padding`；那圈 `10px` 边框和外部 `margin` 都不在基准范围内。

### 对照速查表

**① 包含块与百分比基准**

| 定位方式 | 包含块（定位基准） | `width: 100%` 以谁为基准 |
| -- | -- | -- |
| `static` / `relative` / `sticky` | 最近的块容器祖先的 content box（内容盒） | 父元素内容区的宽度，不包含 `padding` 和 `border` |
| `absolute` | 最近的非 `static` 定位祖先的 `padding box`（内边距盒）；找不到这样的祖先时，改用初始包含块（ICB） | 父元素内容区宽度 + 左右 `padding`，不包含 `border`；改用初始包含块时则是视口宽度 |
| `fixed` | 浏览器视口（viewport）；祖先创建了包含块（`transform` / `filter` / `contain` 等）时，改为该祖先的 `padding box` | 视口宽度；祖先创建包含块时改为该祖先 `padding box` 的宽度 |

> 包含块的详细判定规则见下文「`width: 100%` 的百分比参考什么？」。

**② 初始包含块 / `html` / 视口，三者不要混**

| 对比项 | 初始包含块（initial containing block，ICB） | `html` 元素盒 | 视口（viewport） |
| -- | -- | -- | -- |
| 由谁创建 | 浏览器自动创建的虚拟矩形，文档中并不存在这个元素 | `html` 元素本身，属于文档树的一部分 | 浏览器窗口，与文档内容无关 |
| 位置 | 固定在文档左上角 `(0, 0)`，不受 `html` 的 `margin` 影响 | 会随 `html` 自身的 `margin / border` 一起偏移 | 固定在可视区域的左上角，不随文档移动 |
| 尺寸 | 等于视口大小 | 通常等于内容总高度，页面很长时可以远超一屏 | 等于可视区域大小，窗口缩放时会变化 |
| 整页滚动时（窗口滚动条） | 跟着文档一起上移，会滚出视口 | 跟着文档一起上移 | 保持不动，始终停在视口同一位置 |
| 作为谁的定位基准 | 没有定位祖先的 `absolute` 元素会以它为基准 | `html` 被设为定位元素后，其后代的 `absolute` 元素会以它为基准 | `fixed` 元素以它为基准（祖先创建了包含块的情况除外）；没有定位祖先的 `absolute` 元素也会用它计算百分比尺寸 |

**③ 包含块的「生成链」**

```text
浏览器视口（可视区域，尺寸随窗口变化）
  └─ 初始包含块 ICB     文档原点 (0, 0)，大小 = 视口 → 是 html 的包含块
      └─ html 元素盒     包含块 = ICB；高度通常等于内容总高，可以比 ICB 更高
          └─ body
              └─ 其他元素  自身被定位后，它的 padding box 成为后代绝对定位元素的包含块
```

一句话记住三者的分工：**视口定「多大」，初始包含块定「从哪算」，`html` 定「谁来当下一个参照」**。

但要注意，这是一条**基准链**，不是「盒子套盒子」：

- 视口不属于盒子容器，它是浏览器的可视窗口，只负责决定 ICB 的大小、并充当 `fixed` 的基准；
- `html` 也未必比 ICB「小」——页面内容超过一屏时，`html` 的高度会远超 ICB；
- 滚动时 ICB 本身不动，是视口在文档上前移，所以它看起来「滚出了视口」。

### `static`：默认值，不参与定位

- 元素按正常流排列，`top` / `right` / `bottom` / `left` 写了也不生效
- 它是 `absolute` 找参照时被**排除**的那一类：只有定位值不是 `static` 的祖先，才会成为后代绝对定位元素的包含块

### `relative`：相对自身原位置偏移

- **不脱离文档流**，元素原本占的空间仍然保留
- 偏移量相对**自身原本的位置**计算，方向容易记反：
  - `left: 20px` 向右移，`left: -20px` 向左移
  - `right: 20px` 向左移（与 `left` 相反），`bottom: 20px` 向上移
- 偏移**只改变视觉效果，不改变占位**：后续兄弟元素仍按它原来的位置排版，结果是**重叠覆盖**，而不是像 `absolute` 那样把后面的元素顶上来
- 谁在上由层叠顺序（`z-index`）决定；偏移若超出父级 `overflow: auto` 的范围，会把可滚动区域撑大
- 元素自身作为包含块时，它的 `padding box` 会一起移动，内部的绝对定位子元素也跟着整体移动
- 最常见的用途是给绝对定位的子元素**当参照物**

```html
<div class="box a">A</div>
<div class="box b">B</div>
<div class="box c">C</div>
```

```css
.box {
  width: 100px;
  height: 60px;
  margin-bottom: 10px;
}

.b {
  position: relative;
  left: 60px;
}
```

效果：`B` 视觉上右移 `60px`，压住 `C` 的左侧一段；但 `C` 仍排在原位，`A`、`C` 的位置都不因 `B` 的偏移而改变。能被「挤走」的只有 `B` 原来占的那块空间，而那块空间依然空着。

### `absolute`：相对包含块定位，脱离文档流

- **脱离文档流**：不再占据原来的空间，后面的元素会顶上来，并可能被它盖住
- 包含块按由近到远的顺序查找：
  1. 最近的一个 `position` 不为 `static` 的祖先元素，取它的 **padding box**（含 `padding`，不含 `border` 和 `margin`）
  2. **一个都没有时，参照「初始包含块」**——它位于**文档左上角**（不是视口左上角），大小等于视口。此时元素贴着整篇文档的左上角，**滚动整个页面时跟着内容一起走**（指窗口滚动条，不是某个盒子内部的滚动），这也正是它和 `fixed` 的分界线
     - ⚠️ 初始包含块**不是 `html` 元素**，而是**浏览器**按视口尺寸生成的虚拟矩形（规范里写作「由 UA 创建」，UA 指 User Agent 用户代理，也就是浏览器本身）。`html` 自己的包含块恰好就是它，所以 `html` 不定位时两者数值几乎重合，很容易误以为「参照的就是 `html`」
     - 一旦给 `html` 设了 `position: relative`，包含块就变成 `html` 的 `padding box`，基准尺寸从「视口高」变成「`html` 盒子高」，页面很长时差别一目了然
- `top` / `left` 都留空（`auto`）时，元素停在自己**原本在流里的位置**（静态位置），不会跑到左上角，宽高由内容撑开
- `left` 和 `right` 同时设置且 `width: auto` 时，元素会被横向拉伸到两个边界之间，垂直方向同理

```html
<div class="parent">
  <div class="child">绝对定位</div>
</div>
```

```css
.parent {
  width: 300px;
  height: 200px;
  background: #f0f0f0;
}

.child {
  position: absolute;
  top: 0;
  right: 0;
  padding: 4px 8px;
  background: #f60;
  color: #fff;
}
```

效果：`.parent` 没有定位，`.child` 不会待在那个灰色盒子里，而是跑到**页面右上角**；给 `.parent` 补上 `position: relative`，它才会回到父容器的右上角。这就是「绝对定位跑飞」的由来。

初始包含块和 `html` 的差别，用高度基准就能验证：

```css
.box {
  position: absolute;
  top: 0;
  height: 100%;
  /* html 未定位 → 视口高，只有一屏，滚动后元素早已滚出视野 */
  /* html 加 position: relative → 基准变成 html 的 padding box，高度是内容总高 */
}
```

效果：`html` 未定位时 `height: 100%` 只有一屏高，加上 `position: relative` 后变成整篇文档的高度；两种情况下元素都会跟着页面一起滚走，说明基准都不是「窗口」，而 `html` 只有在被定位后才会成为基准。

### `fixed`：相对视口定位，脱离文档流

- **脱离文档流**，参照**视口**定位，整页滚动时位置不变，适合吸顶导航、回到顶部按钮、全屏遮罩
- ⚠️ 视口**也不是 `html`**：`html` 是文档里的元素，长页面时它的高度远超一屏；视口是浏览器窗口的可视区域。三条反证：
  1. 页面很长时 `html` 高度是内容总高，`fixed` 元素却始终贴着窗口底部，滚动时纹丝不动
  2. `html { position: relative }` **不会**改变 `fixed` 的包含块——只认 `transform` / `filter` / `contain` 这一类
  3. `html { margin: 40px }` 时，`fixed` 的 `left: 0` 仍贴窗口左缘（`margin` 不影响视口），绝对定位元素则跟着文档原点一起下移
- **陷阱**：只要有祖先元素创建了包含块，`fixed` 就不再以视口为基准，而是退化成相对该祖先定位，看起来和 `absolute` 一样。会触发这一现象的属性：
  - `transform` / `filter` / `backdrop-filter` / `perspective` 取非 `none` 的值
  - `will-change` 声明了 `transform` / `filter` / `perspective`（只是提前声明也会生效）
  - `contain: layout` / `paint`（`strict`、`content` 内部就包含这两项）
  - `container-type: size` / `inline-size`（容器查询，隐含 layout containment）
  - `content-visibility: auto`（元素被跳过时隐含 layout + paint containment）
  - 一句话记忆：**这些属性都会让元素成为其后代的包含块，`fixed` 后代也不例外**
  - 典型场景：给页面根容器加 `transform` 做过渡动画，里面的固定元素就跟着一起滚走了

```css
.back-to-top {
  position: fixed;
  right: 24px;
  bottom: 24px;
}
```

效果：按钮始终固定在视口右下角，页面滚到任何位置都能看到。

`fixed` 与 `absolute` 的基准不是同一个「零点」，下面这段能直接看出来：

```css
html {
  position: relative;
  margin: 40px;
}

.abs {
  position: absolute;
  top: 0;
  left: 0;   /* 基准是 html 的 padding box，随 margin 一起下移 40px */
}

.fix {
  position: fixed;
  top: 0;
  left: 0;   /* 基准是视口，margin 完全不影响 */
}
```

效果：`.fix` 贴住窗口左上角，`.abs` 却从它右下方 `40px` 处开始——同一个 `top: 0; left: 0`，落在两个不同的位置。

### `sticky`：相对定位与固定定位的结合

- **不脱离文档流**，原空间始终保留
- 行为是：**在阈值内像 `relative`，越过阈值后像 `fixed` 一样固定在滚动容器的某个位置**，直到父容器边界把它「带走」
- 生效条件，缺一不可：
  1. 必须指定至少一个阈值（`top` / `right` / `bottom` / `left`），否则等同于 `relative`
  2. 移动路径上不能有 `overflow: hidden / auto / scroll` 的祖先——它会成为新的滚动容器，而它自身不滚动，粘性看起来就「失效」了
  3. 父容器要有可滚动的余量，元素高度必须小于容器，否则没有可「粘」的过程
- 粘住后只在自己的**父容器范围内**生效，父容器滚出视口时，元素也跟着离开

```html
<div class="wrap">
  <table>
    <thead>
      <tr><th>姓名</th><th>年龄</th></tr>
    </thead>
    <tbody><!-- 若干行 --></tbody>
  </table>
</div>
```

```css
.wrap {
  max-height: 300px;
  overflow: auto;
}

thead th {
  position: sticky;
  top: 0;
  z-index: 1;
  background: #fff;
}
```

效果：在 `.wrap` 内滚动时表头始终贴在容器顶部。`background` 和 `z-index` 都要给，否则下方内容会透上来、盖住表头。

### 常见坑与排查顺序

1. `absolute` 元素跑到页面左上角 → 检查父元素有没有 `position: relative`
2. `fixed` 元素跟着页面一起滚走 → 检查祖先有没有 `transform` / `filter` / `contain` / `will-change` 等会创建包含块的属性（完整清单见 `fixed` 小节）
3. `sticky` 没反应 → 按「是否写了阈值 → 祖先有没有 `overflow` → 容器有没有滚动余量」依次排查
4. `z-index` 只对定位元素（以及 `flex` / `grid` 子项）生效，写在 `static` 元素上无效；另外它受父级层叠上下文限制，`z-index: 9999` 也可能被更外层压住
5. 绝对定位元素的 `width: 100%` 参照的是包含块的 padding box，父元素有 `padding` 时会比内容区宽，容易溢出（见上文「盒模型四层与 `padding box`」及下文章节）
6. 把「初始包含块」「`html`」「视口」当成同一个东西 → 见 `absolute`、`fixed` 小节的反证：`html` 定位能改变 `absolute` 的基准，却改变不了 `fixed`

## `PPI` & `DPI` & `DPR`

### `PPI` (Pixels Per Inch，**每英寸像素数**)

- **定义**：`PPI` 是指在一英寸长度内可以容纳的像素数量。它是一个度量单位，用来衡量显示设备的像素密度。`PPI` 通常用于屏幕显示设备，如手机、电视和电脑显示器
- **应用**：`PPI` 常用于描述屏幕的清晰度。`PPI` 越高，屏幕显示的图像就越细腻，细节也就越丰富。

### `DPI` (Dots Per Inch，**每英寸点数**)

- **定义**：`DPI` 是一个更通用的术语，通常用来描述打印分辨率，即每英寸长度内可以打印的点（墨点）数量。
- **应用**：`DPI` 用于衡量打印机、扫描仪等输出设备的分辨率。`DPI` 越高，打印或扫描的图像质量就越高。
- **显示DPI**：图像在屏幕上显示时的分辨率，取决于屏幕的尺寸和分辨率

### `DPR` (Device Pixel Ratio，**设备像素比**)

- **定义**：`DPR` 是指显示设备的物理像素与CSS像素的比率。CSS像素是一种虚拟的像素单位，用于网页设计中。
- **应用**：`DPR` 用于处理高分辨率显示设备上的图像缩放问题。例如，一个具有`2`倍`DPR`的设备，其物理像素是CSS像素的两倍。

### 区别说明

- **应用领域**：`PPI` 主要用于屏幕显示设备的像素密度，而 `DPI` 主要用于打印和扫描设备的分辨率。`DPR` 是一个与Web设计相关的术语，用于处理不同分辨率设备上的图像和布局。
- **度量单位**：`PPI` 和 `DPI` 都是以英寸为单位来度量像素或点的数量，但它们分别用于不同的设备和场景。
- **与设备分辨率的关系**：`PPI` 是设备固有的属性，而 `DPI` 通常与打印质量相关。`DPR` 是一个比率，用来调整Web内容在不同设备上的表现。

## `CSS` 兄弟选择器(`+` & `~`)

在 `CSS` 中，兄弟选择器（Sibling Selectors）用于选择与某个元素具有相同父元素的相邻或后续兄弟元素。以下是两种常见的兄弟选择器及其用法：

### **1. 相邻兄弟选择器（Adjacent Sibling Selector）**

<br/>

语法：`element1 + element2`  
作用：选择紧跟在 `element1` **之后**的第一个 `element2` 元素。  

#### 示例

```html
<div>
  <h2>标题</h2>
  <p>段落1（被选中）</p>  <!-- 紧跟在 h2 后的第一个 p -->
  <p>段落2</p>
</div>
```

```css
h2 + p {
  color: red;  /* 仅段落1变为红色 */
}
```

### **2. 通用兄弟选择器（General Sibling Selector）**  

<br/>

语法：`element1 ~ element2`  
作用：选择 `element1` **之后**的所有 `element2` 兄弟元素（不要求直接相邻）。  

#### 示例

```html
<div>
  <h2>标题</h2>
  <p>段落1（被选中）</p>
  <div>分隔块</div>
  <p>段落2（被选中）</p>  <!-- 所有 h2 后的 p 均被选中 -->
</div>
```

```css
h2 ~ p {
  color: blue;  /* 段落1和段落2均变为蓝色 */
}
```

### **核心区别**

| **特性** | `+`（相邻兄弟） | `~`（通用兄弟） |
| -- | -- | -- |
| **选择范围** | 仅紧邻的下一个元素 | 后续所有符合条件的元素 |
| **间隔元素** | 不允许中间有其他元素 | 允许中间有其他元素 |
| **严格性** | 严格（直接相邻） | 宽松（后续任意位置） |

### **实际应用场景**

1. **表单验证提示**：

   ```css
   input:invalid + span.error {
     display: block;  /* 输入框无效时显示紧邻的错误提示 */
   }
   ```

2. **列表项样式控制**：

  ```css
  li.active ~ li {
    opacity: 0.5;  /* 激活项之后的所有列表项变半透明 */
  }
  ```

1. **标题与段落间距**：

  ```css
  h2 + p {
    margin-top: 0;  /* 消除标题后第一个段落的上边距 */
  }
  ```

### **注意事项**

1. **顺序敏感**：
  兄弟选择器仅对**目标元素之后的兄弟**生效。例如：

  ```html
  <p>段落A</p>
  <h2>标题</h2>
  <p>段落B</p>
  ```

  `h2 + p` 会选中 `段落B`，但 `p + h2` 无效（因 `h2` 在 `p` 之后）。

1. **兼容性**：  

- 所有现代浏览器均支持 `+` 和 `~`（包括 IE8+）。

1. **性能影响**：  
  兄弟选择器的性能通常较好，但应避免在深层嵌套或超大文档中滥用。

### **总结**

- **`+`**：用于精准控制**直接相邻**的兄弟元素。
- **`~`**：用于批量选择**后续所有符合条件的**兄弟元素。

合理使用兄弟选择器可以减少冗余的类名定义，提升代码可维护性。

## `width: 100%` 的百分比参考什么？

在 CSS 中，**`width: 100%` 的百分比是相对于元素的包含块（Containing Block）的宽度计算的**，但具体参考的是包含块的 **内容区域（content box）** 还是 **边框盒（border box）**，取决于元素的定位方式和包含块的定义。

### **一、包含块（Containing Block）的定义**

<br/>

包含块是 `CSS` 布局中计算元素尺寸和位置的参考基准，其确定规则如下：

| **元素定位方式** | **包含块的定义** |
| -- | -- |
| **静态定位（static）** | 最近的**块级祖先元素**的**内容区域（content box）**。 |
| **相对定位（relative）** | 同静态定位，但元素自身可通过 `top/right/bottom/left` 偏移。 |
| **绝对定位（absolute）** | 最近的**非 `static` 定位祖先元素**的**内边距区域（padding box）**。 |
| **固定定位（fixed）** | **视口本身**（viewport，视口没有 padding box 的概念），百分比尺寸按视口计算。 |
| **粘性定位（sticky）** | 包含块与相对定位相同（最近的块容器祖先的 content box）；「最近的滚动祖先」决定的是**粘性约束范围**，不是包含块。 |

### **二、`width: 100%` 的具体行为**

- **默认行为**：  
  若未显式设置 `box-sizing`，元素的 `width: 100%` 是相对于包含块的 **内容区域宽度（content box）** 计算的。  
  
  ```css
  .parent {
    width: 200px;       /* 内容区域宽度为 200px */
    padding: 20px;      /* 内边距增加 40px（左右各 20px） */
    border: 5px solid;  /* 边框增加 10px（左右各 5px） */
  }

  .child {
    width: 100%;        /* 实际宽度为 200px（父元素内容区域宽度） */
  }
  ```

  - 子元素的 `width: 100%` 仅覆盖父元素的内容区域，**不包含父元素的 padding 和 border**。  
  - 若子元素自身有 `padding` 或 `border`，可能导致溢出父容器（需结合 `box-sizing` 调整）。

- **绝对定位的特殊情况**：  
  绝对定位元素的 `width: 100%` 是相对于包含块的 **内边距区域宽度（padding box）** 计算的（即包含 `padding` 的宽度）。

  ```css
  .parent {
    position: relative;
    width: 200px;
    padding: 20px;      /* 内边距增加 40px */
  }

  .child {
    position: absolute;
    width: 100%;        /* 实际宽度为 240px（父内容区域 200px + 内边距 40px） */
  }
  ```

### **三、`box-sizing` 的影响**

<br/>

通过 `box-sizing` 属性，可以改变 `width` 的参考基准：

| **`box-sizing` 值** | **`width: 100%` 的参考基准** |
|--|--|
| `content-box`（默认）| 包含块的**内容区域宽度**（不包含 `padding` 和 `border`）。|
| `border-box` | 包含块的**边框盒宽度**（包含 `padding` 和 `border`）。|

#### 示例

```css
.parent {
  width: 200px;
  padding: 20px;
  border: 5px solid;
}

.child {
  box-sizing: border-box;  /* 宽度包含 padding 和 border */
  width: 100%;             /* 实际宽度为 200px（父内容区域宽度） */
  padding: 10px;           /* 内边距从 200px 中扣除 */
  border: 2px solid;       /* 边框从 200px 中扣除 */
}
```

### **四、常见问题与场景**

#### 1. **子元素溢出父容器**

```html
<div class="parent">
  <div class="child">内容</div>
</div>
```

```css
.parent {
  width: 200px;
  padding: 20px;
}

.child {
  width: 100%; /* 200px */
  padding: 20px; /* 总宽度变为 200px + 40px = 240px → 溢出父容器 */
}
```

**解决方案**：

- 为子元素设置 `box-sizing: border-box`，使其宽度包含内边距和边框。

#### 2. **绝对定位元素的宽度适配**

```css
.parent {
  position: relative;
  width: 200px;
  padding: 20px;
}

.child {
  position: absolute;
  width: 100%; /* 240px（父内容区域 200px + 内边距 40px） */
}
```

### **五、总结**

- **`width: 100%` 默认相对于包含块的 `content-box` 宽度**。  
- **绝对定位元素**的 `width: 100%` 相对于包含块的 `padding-box` 宽度。  
- 使用 `box-sizing: border-box` 可让 `width` 包含 `padding` 和 `border`，避免布局溢出。  

理解包含块的定义和 `box-sizing` 的作用，是控制元素尺寸和实现精准布局的关键。
