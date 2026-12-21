# 复习计划（按模块顺序）

> 配套文件：[面试题库](/review/question-bank)（232 题，含 ★重点 / ⚠易错 标记与原文出处）
> 建议先看本文件的第 1、2 节确定顺序，再用题库做每日自测。

---

## 0. 一页速览：模块学习顺序

| 顺序 | 模块 | 建议时长 | 为什么排在这里 |
|---|---|---|---|
| 1 | **HTML** | 1.5 h | 内容最少，先拿下；BFC、tabindex、src/href 会被 CSS 与 Vue 反复引用，先建立"回查锚点" |
| 2 | **CSS** | 10 h | 依赖 HTML 的盒模型/BFC 概念；自成体系且与框架无关，早做完早清账，后面不再挂心 |
| 3 | **JavaScript** | 14 h | 一切的地基：闭包/this/原型/事件循环是 TS、Vue、工程化所有解释的底层依据 |
| 4 | **TypeScript** | 5 h | 紧跟 JS：条件类型用到的 extends/联合/收窄，都是 JS 类型概念的延伸；趁热打铁 |
| 5 | **Vue2** | 5 h | 先 Vue2 再 Vue3：Vue3 笔记中大量"Vue2 vs Vue3"对比，且 defineProperty 模型更简单 |
| 6 | **Vue3** | 10 h | 主项目栈，练到能画图 + 手写 30 行 reactive；此阶段是面试差异化得分点 |
| 7 | **HTTP** | 9 h | 独立体系，放在框架之后形成"间隔重复"；且是第 8 步工程化的前置知识 |
| 8 | **Engineering** | 7 h | 需要 JS 模块系统 + HTTP 缓存两个前置，才能讲清 Tree Shaking / CDN / 产物缓存 |
| 9 | **Mobile** | 1.5 h | 低优先级，只读 H5 布局与小程序双线程两篇 |
| 10 | **Plugins** | 20 min | 只扫标题，不投入 |

**为什么是这个顺序（三条原则）**
1. **依赖优先**：后一模块的解释要用到前一模块的结论（CSS→BFC、JS→TS、JS+HTTP→工程化）。
2. **低成本先结账**：HTML/CSS 体量小且与框架无关，先清掉能显著减少"待办焦虑"，也让后面每天只面对一个大主题。
3. **按可牺牲程度倒排**：越靠后越可砍。时间不够时从第 10 项往上删，前面的顺序不动。

**如果只剩 10 天**，顺序改为：JS（4 天）→ Vue3（3 天）→ HTTP（1.5 天）→ 工程化（1 天）→ CSS（0.5 天），其余全部跳过。

---

## 1. 每个模块内部的阅读顺序

### 1.1 HTML（3 篇，1.5 h）
1. [html/notes/No.3](/html/notes/No.3) 语义化、src vs href、**BFC**、跨域标签 ← 先读，BFC 后面还要用
2. [html/notes/No.2](/html/notes/No.2) tabindex、HTML5 属性、dataset、focus-within
3. [html/notes/No.1](/html/notes/No.1) a 标签、documentElement、输入框校验（速查，5 分钟）

### 1.2 CSS（12 篇，10 h）
分三段，不要按编号顺序读：

**第一段：布局地基（3 h）**
1. [css/notes/No.3](/css/notes/No.3) block / inline / inline-block / float、vertical-align
2. [css/notes/No.6](/css/notes/No.6) box-sizing、flex、gap（**最容易答错的默认值在这里**）
3. [css/notes/No.2](/css/notes/No.2) 居中方案全集、视口单位
4. [css/notes/No.5](/css/notes/No.5) em/rem/%/vh/vw 单位全解

**第二段：定位与层叠（3 h）**
5. [css/notes/No.8](/css/notes/No.8) position 五值、sticky、PPI/DPI/DPR、width:100% 参照谁
6. [css/notes/No.9](/css/notes/No.9) BEM、三栏布局、**transform 与合成层**
7. [css/notes/No.4](/css/notes/No.4) 垂直居中与表格布局（速读）

**第三段：工程化相关（4 h）**
8. [css/notes/No.7](/css/notes/No.7) scoped / :deep() / :slotted() / :global() / v-bind() ← 必考原理
9. [css/sass/No.1](/css/sass/No.1) @use / @forward / 私有成员
10. [css/sass/No.2](/css/sass/No.2) Sass 主题切换、.sass vs .scss
11. [css/notes/No.1](/css/notes/No.1) CSS 变量、文本溢出、三角形、filter（速读）
12. [css/notes/No.10](/css/notes/No.10) 空文件，跳过

### 1.3 JavaScript（21 篇，14 h）
**核心 9 篇，按"从机制到应用"排：**
1. [javascript/notes/No.17](/javascript/notes/No.17) 0.1+0.2、类私有属性 ← 最短，先建立信心
2. [javascript/notes/No.18](/javascript/notes/No.18) 事件循环、rAF、rIC ← 输出题最多，必须第一天碰
3. [javascript/notes/No.14](/javascript/notes/No.14) 闭包、this、arguments
4. [javascript/notes/No.15](/javascript/notes/No.15) 循环闭包、继承、script 的 async/defer
5. [javascript/notes/No.16](/javascript/notes/No.16) for-in/of、in、回调地狱
6. [javascript/notes/No.19](/javascript/notes/No.19) Promise / async / Promise.all / Object.create ← **单篇 1.9 万字，留整天**
7. [javascript/notes/No.11](/javascript/notes/No.11) WeakSet/Map、WebSocket、ESM vs CJS
8. [javascript/notes/No.10](/javascript/notes/No.10) Web Worker、属性检测、textContent vs innerText
9. [javascript/notes/No.13](/javascript/notes/No.13) Object.is、IIFE、可滚动父元素

**速查 12 篇（只扫标题，2 h 内）**：[No.1](/javascript/notes/No.1)、[No.2](/javascript/notes/No.2)、[No.3](/javascript/notes/No.3)、[No.4](/javascript/notes/No.4)、[No.5](/javascript/notes/No.5)、[No.6](/javascript/notes/No.6)、[No.7](/javascript/notes/No.7)、[No.8](/javascript/notes/No.8)、[No.9](/javascript/notes/No.9)、[No.12](/javascript/notes/No.12)、[No.20](/javascript/notes/No.20)、[No.21](/javascript/notes/No.21)（其中 [No.21](/javascript/notes/No.21) 回流/重绘优先扫）
—— 处理方式：读 `##` 标题，陌生的点开看 3 行，记入"速查清单"即可，不背。

### 1.4 TypeScript（5 篇，5 h）
1. [typescript/notes/No.1](/typescript/notes/No.1) interface vs type、Partial/Required/Readonly/Pick/Omit/Record
2. [typescript/notes/No.2](/typescript/notes/No.2) unknown vs any、extends、条件类型与分配律、infer
3. [typescript/notes/No.3](/typescript/notes/No.3) Extract/Exclude、typeof/InstanceType、keyof/in
4. [typescript/notes/No.4](/typescript/notes/No.4) never vs void、穷尽检查
5. [typescript/notes/No.5](/typescript/notes/No.5) 泛型（约束、默认值、何时不该用）
→ 读完立即手写 8 个工具类型，写不出等于没读。

### 1.5 Vue2（5 篇，5 h）
1. [vue2/notes/No.4](/vue2/notes/No.4) **Vue2 响应式原理**、事件总线、全局事件清理
2. [vue2/notes/No.5](/vue2/notes/No.5) data 与生命周期初始化顺序
3. [vue2/notes/No.2](/vue2/notes/No.2) computed vs method、keep-alive、key 用 index 的问题
4. [vue2/notes/No.1](/vue2/notes/No.1) $nextTick、$refs、$route vs $router、全局注册
5. [vue2/notes/No.3](/vue2/notes/No.3) mixins、Vue.use、监听子组件生命周期

### 1.6 Vue3（6 篇，10 h）
1. [vue3/notes/No.2](/vue3/notes/No.2) 响应式原理、Proxy+Reflect、v-if/v-show、Vue3 不支持 IE11
2. [vue3/notes/No.3](/vue3/notes/No.3) 依赖收集 WeakMap→Map→Set、track/trigger、事件总线
3. [vue3/notes/No.4](/vue3/notes/No.4) **虚拟 DOM、Diff（LIS）、编译优化、生命周期顺序、effectScope/清理** ← 单篇最重
4. [vue3/notes/No.5](/vue3/notes/No.5) ref vs reactive、reactive 局限、Vuex vs Pinia（含 Pinia 机制/API/选型）、性能优化、虚拟列表
5. [vue3/notes/No.6](/vue3/notes/No.6) key 的全部用途、无操作自动退出
6. [vue3/notes/No.1](/vue3/notes/No.1) h()、shallowRef、toRaw、useSlots/useAttrs（其余百度地图/UEditor 跳过）

### 1.7 HTTP（10 篇，9 h）
1. [http/notes/No.1](/http/notes/No.1) 存储（Cookie/localStorage/IndexedDB）、**HTTP 缓存**、DOMContentLoaded/Load
2. [http/notes/No.7](/http/notes/No.7) Cookie 属性详解（SameSite/Domain/Path）
3. [http/notes/No.3](/http/notes/No.3) 跨域本质、JSONP、状态码、img 上报
4. [http/notes/No.8](/http/notes/No.8) **CORS 预检与凭证**（最容易连环追问）
5. [http/notes/No.5](/http/notes/No.5) HTTP/1.1 瓶颈 → HTTP/2 多路复用 → HTTP/3 QUIC
6. [http/notes/No.6](/http/notes/No.6) HTTPS/TLS 1.2 vs 1.3、证书链、HSTS、混合内容
7. [http/notes/No.2](/http/notes/No.2) 输入 URL 到渲染、CDN 与 CNAME
8. [http/notes/No.4](/http/notes/No.4) axios vs fetch、gzip
9. [http/notes/No.9](/http/notes/No.9) 五个 3xx 重定向（301/302/303/307/308）、ETag/Last-Modified 协商缓存、304、Vary
10. [http/notes/No.10](/http/notes/No.10) XSS（存储/反射/DOM 型、转义与 CSP）、CSRF 防护、DDoS（安全专题较长，建议拆两次读，并与 No.3/No.8 跨域章节互链）

### 1.8 Engineering（11 篇，7 h）
1. [engineering/notes/No.1](/engineering/notes/No.1) 编译解析过程、**Tree Shaking 与失效原因**
2. [engineering/notes/No.2](/engineering/notes/No.2) **Vite vs Webpack**、依赖预构建、HMR、缓存策略
3. [engineering/notes/No.3](/engineering/notes/No.3) CJS/ESM/UMD、循环依赖、未使用代码清理
4. [engineering/notes/No.9](/engineering/notes/No.9) Loader vs Plugin
5. [engineering/notes/No.4](/engineering/notes/No.4) Babel 三阶段、core-js、GC
6. [engineering/notes/No.8](/engineering/notes/No.8) 动态 import 与代码分割、Base64 内联
7. [engineering/notes/No.7](/engineering/notes/No.7) gzip 与图片、CDN、SPA/SSR/SSG 与 SEO
8. [engineering/notes/No.10](/engineering/notes/No.10) 样式隔离四方案、Shadow DOM
9. [engineering/notes/No.6](/engineering/notes/No.6) hash vs history、SSO 三种模式
10. [engineering/notes/No.5](/engineering/notes/No.5) CSS 变量方案、husky/lint-staged（速读）
11. [engineering/notes/No.11](/engineering/notes/No.11) Yalc（扫一眼标题即可）

### 1.9 Mobile（2 篇，1.5 h）
1. [mobile/notes/h5/No.1](/mobile/notes/h5/No.1) 移动端布局、rem 适配、1px 边框、viewport
2. [mobile/notes/miniprogram/No.5](/mobile/notes/miniprogram/No.5) 小程序双线程、JSBridge（这 2 点是能考的）
3. 其余 `miniprogram/No.1–4`：Taro 用法，跳过

### 1.10 Plugins（20 分钟）
只读 5 个文件的标题，知道"有哪些插件、解决什么问题"即可。

---

## 2. 21 天排期表（每天 3 h）

| 天 | 内容 | 当天交付物 |
|---|---|---|
| 1 | HTML 全 3 篇 + CSS No.3 | 手写 BFC 触发条件与 3 个用途 |
| 2 | CSS No.6 / No.2 / No.5 | 白板写 5 种居中 + em/rem/vw 区别口述 |
| 3 | CSS No.8 / No.9 / No.4 | 讲清 sticky 条件、transform 何时真的提升合成层 |
| 4 | CSS No.7 + Sass 两篇 + No.1 | 讲清 scoped 与 :deep() 的编译结果 |
| 5 | JS No.17 / No.18 | 3 道事件循环输出题（含 await、rAF） |
| 6 | JS No.14 / No.15 | 手写 bind；讲清 4 种继承的缺点 |
| 7 | JS No.16 / No.19（上） | Promise 状态与 all/race/allSettled 对比表 |
| 8 | JS No.19（下）/ No.11 | 手写 Promise.all + 并发池；CJS vs ESM 对照 |
| 9 | JS No.10 / No.13 / No.21 + 速查 12 篇扫标题 | 速查清单一张（不超过 20 条）+ 回流触发点清单 |
| 10 | TS No.1 / No.2 / No.3 | 手写 Partial/Pick/Omit/Exclude/Extract |
| 11 | TS No.4 / No.5 + **自测卷 A（JS+TS 70 题）** | 错题本第一版 |
| 12 | Vue2 No.4 / No.5 | 画 Vue2 响应式数据流图 |
| 13 | Vue2 No.2 / No.1 / No.3 | computed/watch/nextTick 三者关系口述 |
| 14 | Vue3 No.2 / No.3 | 手写 30 行 reactive（Proxy + effect） |
| 15 | Vue3 No.4 | 画 Diff 流程图 + 讲清 LIS 为什么能减少移动 |
| 16 | Vue3 No.5 / No.6 / No.1 + **自测卷 B（Vue 52 题）** | ref/reactive 选型话术 |
| 17 | HTTP No.1 / No.7 / No.9 | 画强缓存/协商缓存决策流程 + 五个 3xx 重定向对照 |
| 18 | HTTP No.3 / No.8 / No.10（DDoS 速读） | 手写"跨域 + 带 Cookie"的完整头清单；整理 XSS/CSRF 防护要点 |
| 19 | HTTP No.5 / No.6 / No.2 / No.4 | 3 分钟讲完"输入 URL 到渲染" |
| 20 | Engineering No.1 / No.2 / No.3 / No.9 | Vite vs Webpack 对照 + Tree Shaking 失效清单 |
| 21 | Engineering No.4 / No.8 / No.7 / No.10 / No.6 + **全真模拟 2 轮** | 模拟录音回听 + 弱项回炉清单 |

> 移动端与 Plugins 不占整块时间：塞进第 21 天晚上或任何一天的"低电量时段"。
> HTTP 的 No.9/No.10 为新增笔记：No.9 并入缓存日；No.10 安全专题较长，可拆到第 19 天或低电量时段。

---

## 3. 每日固定动作（比读多少更重要）

| 环节 | 时长 | 做法 |
|---|---|---|
| 闭卷自答 | 10 min | 只看当天文件的 `##` 标题，逐个一句话解释；说不出的记为缺口 |
| 精读 | 60 min | 只读"与自答不一致"和"讲不出机制"的部分；已有认知跳过 |
| 手写 | 20 min | 白板写核心实现（见下方轮转表） |
| 口述录音 | 10 min | 90 秒讲一个主题，回听找卡壳点 |
| 题库自测 | 20 min | 从 [面试题库](/review/question-bank) 抽当天模块的题，只看 Q |
| 错题归档 | 5 min | 只写"我没答上来的点"，不抄原文 |

**手写题 21 天轮转表（每天 20 分钟，与笔记进度无关，独立推进）**
1. 防抖 debounce → 2. 节流 throttle（时间戳 + 定时器两版）→ 3. 深拷贝（含循环引用）→ 4. call/apply → 5. bind → 6. new → 7. instanceof → 8. 柯里化 → 9. 数组扁平化 → 10. 数组去重（含对象）→ 11. Promise.all → 12. Promise.race + 超时 → 13. 并发池控制 → 14. 发布订阅 EventEmitter → 15. 寄生组合继承 → 16. 简易 reactive → 17. 简易 diff（key 复用）→ 18. 简易模板字符串替换 → 19. 千分位格式化 → 20. 层序遍历对象转树 → 21. 自由抽题重写前 20 个

---

## 4. 三档时间方案

| 方案 | 每天 | 调整方式 |
|---|---|---|
| **10 天冲刺** | 5 h | 顺序改为 JS → Vue3 → HTTP → Engineering → CSS；TS 只读 No.1/No.2；HTML/Mobile/Plugins 砍掉；手写题压到 10 个高频 |
| **21 天标准** | 3 h | 按第 2 节执行 |
| **35 天稳妥** | 2 h | 每天 1 个大主题 + 1 个小主题；第 14/28 天做全量自测（间隔重复）；额外加 40 道算法题与项目复盘稿 |

---

## 5. 必背重点清单（35 条，答不出即挂）

**JS（7）**：事件循环宏微任务顺序 · await 的微任务化 · 闭包保存环境而非值 · this 五种绑定 · 寄生组合式继承为什么最优 · Promise.all vs allSettled · ESM 输出引用 / CJS 输出拷贝

**TS（4）**：interface vs type 选择 · Partial 的映射类型实现 · unknown 与 any 的边界 · 条件类型分配律与 `[T]` 去分发

**Vue（8）**：Vue2 defineProperty 的三个盲区 · Vue3 为什么用 Proxy 与 Reflect · WeakMap→Map→Set 依赖结构 · 父子生命周期顺序 · Vue3 Diff 的 LIS · 编译优化三件套（静态提升/PatchFlag/Block Tree）· ref vs reactive 与 reactive 三个局限 · key 不用 index 的原因

**HTTP（6）**：强缓存 vs 协商缓存 · ETag 优先于 Last-Modified · 简单请求三条件与预检流程 · 带凭证跨域三条件 · HTTP/2 多路复用仍存在 TCP 层队头阻塞 · TLS 1.2(2-RTT) vs 1.3(1-RTT/0-RTT)

**工程化（5）**：Vite 冷启动快的原因 · 依赖预构建两个目的 · Tree Shaking 生效三前提与失效六因 · Loader vs Plugin · SPA/SSR/SSG 取舍

**CSS（4）**：box-sizing 默认 content-box · BFC 触发与四大作用 · scoped 的 data-v 属性选择器实现 · transform 提升合成层的真实条件

**HTML（1）**：src 与 href 的区别（含对文档的阻塞行为）

---

## 6. 易错清单（最容易自认为会、实际答错）

1. **flex 容器不是 BFC**，是 FFC/GFC——被追问"算不算 BFC"时答"算"就错。
2. `vertical-align: middle` 不是垂直居中，是相对行内最高兄弟对齐。
3. `width: 100%` 的百分比基准随定位方式变化（content box / padding box / 视口）。
4. `100vw` 在 Windows 有滚动条时会大于 `100%`，产生横向滚动条。
5. `transform` 只有 3D 变换、运行中的动画、与已有合成层重叠才提升，`translate(-50%,-50%)` 不算。
6. `for...in` 会遍历原型链且数组拿到字符串索引；`in` 会命中原型链，`hasOwnProperty` 不会。
7. 赋值为 `undefined` 后 `'key' in obj` 仍为 `true`，只有 `delete` 才变 `false`。
8. `Object.is(0, -0) === false`，`===` 则为 true；`Object.is(NaN, NaN)` 为 true。
9. `??` 只处理 null/undefined，`||` 会把 0、''、NaN 也换掉。
10. 箭头函数 `this` 改不了，`call/apply/bind` 全部无效。
11. 构造函数 `return` 一个对象会替换 `this`，返回原始值则不影响。
12. `await` 会让本可并行的请求串行化。
13. `async` 函数里忘写 `await` 拿到的是 Promise 而不是值。
14. `rAF` / `rIC` 不是宏任务，不参与宏微任务先后比较。
15. `rAF` 回调必须用传入的时间戳算进度，否则高刷屏动画变快。
16. `storage` 事件不在当前页触发，只在其他同源文档触发。
17. `WeakMap` 不可遍历、无 size；Symbol 属性不算严格私有。
18. `Partial` / `Required` / `Readonly` 都是浅层，嵌套对象无效。
19. `Record<K,T>` 要求键全集，索引签名则不要求。
20. `never` 可赋给任何类型，`void` 不行；`T | never = T`。
21. 条件类型默认按联合成员分发，`[T] extends [U]` 才禁用分发。
22. `.tsx` 里箭头函数泛型不加逗号会被当 JSX。
23. Vue2 检测不到**属性新增/删除**、**数组索引与 length**，需 `Vue.set` / 重写数组方法。
24. Vue3 的 `reactive` 不能整体替换，解构会丢响应性。
25. `v-if` 优先级高于 `v-for`，取不到循环变量。
26. `keep-alive` 是抽象组件，内部有 `v-for` 时不生效。
27. `beforeCreate` 里访问不到 data；`mounted` 不保证子组件全部挂载完。
28. `no-cache` 不是不缓存，`no-store` 才是不缓存。
29. 预检通过后真实响应**仍需**校验 ACAO；动态回写 ACAO 必须加 `Vary: Origin`。
30. 带凭证时 ACAO 不能写 `*`，且必须 `Allow-Credentials: true` + `SameSite` 允许跨站。
31. 跨域限制拦的是"读取响应"，不是"发出请求"；`no-cors` 拿不到任何内容。
32. HTTP/2 解决了 HTTP 队头阻塞，没解决 TCP 队头阻塞。
33. CJS 循环依赖拿到 undefined，ESM 访问未初始化 const/let 会 TDZ 报错。
34. 多个 loader 从右往左执行，与数组书写顺序相反。
35. scoped 默认只影响子组件**根元素**，不是完全不影响子组件。

---

## 7. 验收与自测

**每篇的三级验收**
- L1 认得出：能用一句话说出"是什么、解决什么问题"（速查类止步于此）
- L2 讲得清：90 秒讲完机制，并接住 2 层追问（A 档要求）
- L3 写得出：白板写出核心实现，无语法错误（S 档要求）

**三个检查点**
- 第 11 天：自测卷 A（JS + TS 共 70 题），正确率 < 70% 则第 12 天不学新内容，回炉。
- 第 16 天：自测卷 B（Vue 52 题），"响应式原理 / Diff / 生命周期"三组必须全对。
- 第 21 天：全真模拟 2 轮（录音），标准是"每个话题能连续讲 2 分钟不卡壳"。

**面试前 2 小时的急救包**（只看这些）
第 5 节 35 条重点 + 第 6 节 35 条易错 + [面试题库](/review/question-bank) 里所有带 `★⚠` 的 28 题。

---

## 8. 止损规则

1. 单篇超过计划时长 50% 仍未读完 → 立即降级为"扫标题 + 记速查"，不补昨天的进度。
2. 某模块连续 2 天没完成 → 直接跳到该模块的"核心篇"（每个模块列表里前 3 篇），其余放弃。
3. 只剩 7 天 → 放弃顺序，改为"题库驱动"：直接刷 117 道带 ★ 的题，答不出的回到原文只读那一节。
4. 任何一天都不要同时开两个模块，切换成本高于收益。

---

## 9. 与笔记无关但必须补的（每天最后 20 分钟轮转）

| 主题 | 内容 | 放在哪几天 |
|---|---|---|
| 浏览器渲染 | 仍需补完整链路：HTML/CSS 解析 → layout → paint → composite；重排重绘见 [javascript/notes/No.21](/javascript/notes/No.21)，层叠上下文在 [css/notes/No.8](/css/notes/No.8) 有局部说明 | D9、D20 |
| 性能 | Core Web Vitals（LCP/INP/CLS）、长任务、预加载（虚拟列表已见 [vue3/notes/No.5](/vue3/notes/No.5)） | D20、D21 |
| 安全 | XSS / CSRF / DDoS / CSP 已见 [http/notes/No.10](/http/notes/No.10)；仍需补点击劫持等剩余安全面 | D18、D19 |
| 网络底层 | TCP 三次握手/四次挥手、DNS 解析 | D19 |
| 项目复盘 | vue-amazing-ui 作为主项目：按需引入、Tree Shaking、样式隔离、产物校验、Changelog | D21 及面试前 |
