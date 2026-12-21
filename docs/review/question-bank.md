# 前端笔记题库（按模块整理）

> 来源：本仓库 `docs/` 下内容页（当前 84 篇：79 篇 `No.x` 笔记 + 5 篇插件页；不含首页与各模块 `started` 页），题目与答案要点均从原文抽取，不做外部补充。
> 覆盖说明：以下笔记暂未出题——JavaScript `No.1–7`、`No.9`、`No.10`、`No.12`、`No.21`（速查篇与新增回流重绘篇），HTML `No.1`，CSS `No.10`（空文件），HTTP `No.4`、`No.9`、`No.10`（新增重定向与安全篇），Engineering `No.5`、`No.11`（工具速查），Mobile 小程序 `No.1–4`（Taro 用法），Plugins 5 篇仅作认知；新增篇目待后续补题。
> 标记含义：`★重点` = 必会、面试高频；`⚠易错` = 笔记里明确点出的坑；`★⚠` = 既是重点又是坑。
> 用法：只看 Q 闭卷自答，答完再对照 A；答不出的记入错题本，第三次仍答不出就单独写"我的说法"。
> 文末「笔记缺口」是笔记没覆盖但面试会问的内容，需外补。

---

## 一、JavaScript

### 1. 执行机制与事件循环

**Q1** JS 是单线程，为什么还能处理异步？ ★重点

A：单线程是异步产生的原因，事件循环是异步的实现方式：同步代码进调用栈，异步任务分别进宏任务/微任务队列。

来源：[javascript/notes/No.18](/javascript/notes/No.18)

**Q2** 宏任务与微任务的执行顺序？ ★⚠

A：取一个宏任务执行（首次为整体同步脚本）→ 清空全部微任务队列 → 渲染 → 取下一个宏任务；微任务始终优先于宏任务。

来源：[javascript/notes/No.18](/javascript/notes/No.18)

**Q3** 哪些任务属于宏任务？

A：setTimeout/setInterval、click/scroll 等 DOM 交互回调、I/O、XHR 回调；Node 侧还有 setImmediate。

来源：[javascript/notes/No.18](/javascript/notes/No.18)

**Q4** requestAnimationFrame 和 requestIdleCallback 是宏任务吗？⚠易错

A：不是。rAF 在每帧"渲染步骤"中执行（宏微任务清空后、绘制前），rIC 在主线程空闲时执行，二者不参与宏/微任务先后比较。

来源：[javascript/notes/No.18](/javascript/notes/No.18)

**Q5** 在微任务中再创建微任务会怎样？⚠易错

A：新微任务立即加入队列末尾并在本轮被清空执行；而在宏任务中创建的新宏任务要推入队列，等下一轮循环。

来源：[javascript/notes/No.18](/javascript/notes/No.18)

**Q6** await 之后的代码什么时候执行？★重点

A：await 的表达式是 Promise 时，函数暂停并把后续代码包装成微任务入队；非 Promise 值会隐式转成 Promise.resolve(value) 再触发微任务。

来源：[javascript/notes/No.18](/javascript/notes/No.18)

**Q7** rAF 的关键特性与使用注意？⚠易错

A：在下一次重绘前调用，频率跟随刷新率；是一次性的，需在回调里再次调用；后台标签页会被暂停；必须用回调的第一个时间戳算进度，否则高刷屏动画会变快。

来源：[javascript/notes/No.18](/javascript/notes/No.18)

**Q8** requestIdleCallback 的用途和注意点？

A：在主线程空闲时执行低优先级工作，回调收到 IdleDeadline；强烈建议设置 timeout，否则可能等待数秒。

来源：[javascript/notes/No.18](/javascript/notes/No.18)

### 2. 闭包与 this

**Q9** 什么是闭包？★重点

A：函数与其词法作用域的组合，使函数能访问并记住定义时所处上下文中的变量，即使在该作用域之外被调用。

来源：[javascript/notes/No.14](/javascript/notes/No.14)

**Q10** 闭包保存的是变量的值还是环境？⚠易错

A：保存定义时的词法环境而非当时的值；外部变量后续被修改，闭包访问到的是最新值。

来源：[javascript/notes/No.14](/javascript/notes/No.14)

**Q11** 闭包会导致内存泄漏吗？⚠易错

A：会。被闭包引用的变量不会被回收，需及时解除引用；闭包还会加长作用域链，增加变量查找路径。

来源：[javascript/notes/No.14](/javascript/notes/No.14)

**Q12** 函数中 this 的指向由什么决定？★重点

A：由调用方式决定：new 指向实例；直接调用指向 window/global（严格模式 undefined）；obj.method() 指向前面的对象；call/apply/bind 指向第一个参数。

来源：[javascript/notes/No.14](/javascript/notes/No.14)

**Q13** 为什么箭头函数的 this 改不了？★⚠

A：箭头函数没有自己的 this，基于闭包从词法作用域取；词法作用域编译时确定，call/apply/bind 都无效。

来源：[javascript/notes/No.14](/javascript/notes/No.14)

**Q14** 构造函数返回对象时 this 如何变化？⚠易错

A：返回非对象值则 this 仍指向新实例；返回对象则该对象替代 this 成为实例。

来源：[javascript/notes/No.14](/javascript/notes/No.14)

**Q15** setTimeout 回调里 this 丢失怎么解决？⚠易错

A：普通函数回调中 this 指向 window；改用箭头函数保留外层 this，或 bind 显式绑定。

来源：[javascript/notes/No.14](/javascript/notes/No.14)

**Q16** arguments 和剩余参数的区别？

A：arguments 是所有实参的类数组（非真数组、含 callee）；...args 只收集未对应形参的实参且是真数组；ES6 优先用剩余参数。

来源：[javascript/notes/No.14](/javascript/notes/No.14)

### 3. 作用域、原型与继承

**Q17** for 循环中 var + setTimeout 为什么输出同一个值？★重点

A：var 没有块级作用域，i 属于整个函数，所有回调闭包捕获同一个 i，循环结束时已变为 5。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

**Q18** 上述问题有哪些解法？★重点

A：改 let（每次循环独立的 i）、IIFE 把当前 i 传入隔离作用域、或用 setTimeout 第三个参数传 i。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

**Q19** 原型链继承的缺点？⚠易错

A：所有子类实例共享父类引用类型属性（数组/对象），且无法向父类构造函数传参。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

**Q20** 构造函数继承（Parent.call）的缺点？⚠易错

A：只能继承实例属性，无法继承父类原型上的方法。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

**Q21** 组合继承的问题？⚠易错

A：父类构造函数被调用两次（new Parent + call），性能浪费，还要手动修正 prototype.constructor。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

**Q22** 为什么寄生组合式继承是最佳实践？★重点

A：用 Object.create(Parent.prototype) 只调用一次父类构造函数，既继承原型方法又避免多余原型属性，原型链完整。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

**Q23** ES6 class 继承的本质？

A：基于寄生组合式继承的语法糖，super(name) 负责调用父类构造函数。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

**Q24** async 和 defer 的区别？★⚠

A：都异步下载不阻塞解析；async 下载完立即执行且顺序不保证，defer 在解析完成后按文档顺序执行（DOMContentLoaded 前）。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

**Q25** async/defer 的使用限制？⚠易错

A：仅对带 src 的外部脚本生效，内联脚本被忽略；type="module" 默认类似 defer，可用 async 覆盖；两者混用行为不可预测。

来源：[javascript/notes/No.15](/javascript/notes/No.15)

### 4. Promise 与异步编程

**Q26** Promise 有哪几种状态？★重点

A：pending、fulfilled、rejected 三种，状态一旦改变不可逆转。

来源：[javascript/notes/No.19](/javascript/notes/No.19)

**Q27** async/await 与 Promise 是什么关系？★重点

A：async/await 是 Promise 的语法糖，没有取代 Promise；async 函数返回值自动包装成 Promise。

来源：[javascript/notes/No.19](/javascript/notes/No.19)

**Q28** await 会造成性能问题吗？⚠易错

A：会。await 只在当前 async 函数内暂停，无依赖的异步会串行执行；应改用 Promise.all 并行。

来源：[javascript/notes/No.19](/javascript/notes/No.19)

**Q29** async/await 最常见的两个坑？⚠易错

A：忘记 await 会拿到 Promise 对象而非实际值；不用 try/catch 包裹会让 rejection 无人处理。

来源：[javascript/notes/No.19](/javascript/notes/No.19)

**Q30** Promise.all 的特点与用法？★重点

A：并行处理无依赖任务、最大化并发；大数据集要分批处理，批间用 setTimeout 让出主线程。

来源：[javascript/notes/No.19](/javascript/notes/No.19)

**Q31** Promise.race 的典型用途？

A：超时控制（fetch 与 timeoutPromise 竞速）、多数据源竞速降级。

来源：[javascript/notes/No.19](/javascript/notes/No.19)

**Q32** Promise.allSettled 与 Promise.all 的区别？★重点

A：allSettled 等所有请求结束，逐项返回 fulfilled/rejected，单个失败不影响整体，适合容错与多源聚合。

来源：[javascript/notes/No.19](/javascript/notes/No.19)

**Q33** 回调地狱的成因与解法？

A：异步依赖层层嵌套、错误处理分散；用 Promise 链统一 catch、async/await + try/catch，或拆分命名函数。

来源：[javascript/notes/No.16](/javascript/notes/No.16)

### 5. 模块、存储与跨页通信

**Q34** ES6 模块与 CommonJS 的输出差异？★⚠

A：CJS 输出值的拷贝（内部变化影响不到外部），ESM 输出值的引用（原始值变了 import 的值也变）。

来源：[javascript/notes/No.11](/javascript/notes/No.11)

**Q35** 两者加载时机差异？⚠易错

A：CJS 运行时加载、require 同步；ESM 编译时静态解析生成接口、import 异步加载并独立解析依赖。

来源：[javascript/notes/No.11](/javascript/notes/No.11)

**Q36** Node 如何区分 ESM 和 CJS？

A：.mjs 总是 ESM（默认严格模式），.cjs 总是 CJS，.js 取决于 package.json 的 type 字段。

来源：[javascript/notes/No.11](/javascript/notes/No.11)

**Q37** storage 事件什么时候触发？⚠易错

A：只在其他同源文档（标签页/窗口/iframe）修改 localStorage 或 sessionStorage 时触发；本页 setItem 不会触发本页事件。

来源：[javascript/notes/No.20](/javascript/notes/No.20)

**Q38** WeakMap 与 Map 的区别？⚠易错

A：WeakMap 键只能是对象或 Symbol、弱引用不计入 GC、不可遍历、无 size/forEach/clear，适合给 DOM 节点挂数据防泄漏。

来源：[javascript/notes/No.11](/javascript/notes/No.11)

### 6. 数据类型与运算细节

**Q39** 为什么 0.1 + 0.2 !== 0.3？★重点

A：IEEE 754 双精度只有 52 位尾数，0.1/0.2 的二进制是无限循环小数，存储时被舍入，相加得 0.30000000000000004。

来源：[javascript/notes/No.17](/javascript/notes/No.17)

**Q40** 浮点比较怎么规避？

A：Math.abs(a-b) < Number.EPSILON、转整数运算、toFixed（注意四舍五入），或用 decimal.js / big.js。

来源：[javascript/notes/No.17](/javascript/notes/No.17)

**Q41** 这是 JS 的缺陷吗？⚠易错

A：不是，所有遵循 IEEE 754 的语言都有此问题；0.5 这类二进制有限小数不受影响。

来源：[javascript/notes/No.17](/javascript/notes/No.17)

**Q42** in 与 hasOwnProperty 的区别？⚠易错

A：in 会检查原型链（"toString" in {} 为 true），hasOwnProperty 只检查自身属性。

来源：[javascript/notes/No.16](/javascript/notes/No.16)

**Q43** 赋值为 undefined 与 delete 后 in 的返回值？⚠易错

A：赋值为 undefined 仍返回 true；delete 删除属性后返回 false。

来源：[javascript/notes/No.16](/javascript/notes/No.16)

**Q44** for...in 与 for...of 的区别？★重点

A：in 遍历可枚举属性名（含原型链，数组拿到字符串索引）；of 遍历实现了 Symbol.iterator 的元素值且不遍历原型链。

来源：[javascript/notes/No.16](/javascript/notes/No.16)

**Q45** 普通对象能直接 for...of 吗？

A：不能，报 not iterable；需自己实现 Symbol.iterator，返回带 next() 的迭代器。

来源：[javascript/notes/No.16](/javascript/notes/No.16)

**Q46** Object.is 与 === 的区别？⚠易错

A：只在对带符号的 0 和 NaN 的处理上不同：Object.is(0,-0) 为 false，Object.is(NaN,NaN) 为 true。

来源：[javascript/notes/No.13](/javascript/notes/No.13)

**Q47** ?? 与 || 的区别？⚠易错

A：?? 只在左侧为 null/undefined 时取右值；|| 会转布尔，0、''、NaN 等假值也会被替换。

来源：[javascript/notes/No.8](/javascript/notes/No.8)

### 7. 类与私有属性

**Q48** # 私有字段的特点？★重点

A：语言原生私有，外部访问是语法错误，子类也无法访问父类私有属性，需 Node 12+ 或现代浏览器。

来源：[javascript/notes/No.17](/javascript/notes/No.17)

**Q49** 用闭包实现私有属性的代价？

A：兼容性好，但每个实例都创建独立方法，占用更多内存。

来源：[javascript/notes/No.17](/javascript/notes/No.17)

**Q50** Symbol 实现的属性是严格私有吗？⚠易错

A：不是，Object.getOwnPropertySymbols() 仍能取到键；只适合模块内不导出 Symbol 的封装。

来源：[javascript/notes/No.17](/javascript/notes/No.17)

---

## 二、TypeScript

**Q51** interface 与 type 如何选择？★重点

A：需要声明合并或描述对象契约用 interface；联合、交叉、元组、条件类型只能用 type。

来源：[typescript/notes/No.1](/typescript/notes/No.1)

**Q52** 两者的扩展方式？

A：interface 用 extends 扩展接口，type 用交叉类型 & 组合。

来源：[typescript/notes/No.1](/typescript/notes/No.1)

**Q53** any 与 unknown 的区别？★⚠

A：any 关闭类型检查、可任意读写并赋给具体类型；unknown 不能直接操作、不能赋给具体类型，必须先收窄或断言。

来源：[typescript/notes/No.2](/typescript/notes/No.2)

**Q54** `Partial<T>` 的实现原理？★重点

A：映射类型 `[P in keyof T]?: T[P]`，遍历键并加可选修饰符，常用于 PATCH 式部分更新。

来源：[typescript/notes/No.1](/typescript/notes/No.1)

**Q55** `Required<T>` 的实现原理？

A：`[P in keyof T]-?: T[P]`，用 -? 移除可选修饰符。

来源：[typescript/notes/No.1](/typescript/notes/No.1)

**Q56** Partial/Required 是深度转换吗？⚠易错

A：不是，只做浅层转换；嵌套对象需自定义 DeepPartial / DeepRequired 递归处理。

来源：[typescript/notes/No.1](/typescript/notes/No.1)

**Q57** Pick 与 Omit 的关系？

A：`Pick<T,K>` 保留 K 中的属性；Omit 实现为 `Pick<T, Exclude<keyof T, K>>`，两者互补。

来源：[typescript/notes/No.1](/typescript/notes/No.1)

**Q58** `Record<K,T>` 相比索引签名严格在哪？⚠易错

A：K 是已知键的联合类型，对象必须包含所有键且不允许多余键；索引签名允许任意键。

来源：[typescript/notes/No.1](/typescript/notes/No.1)

**Q59** `Readonly<Type>` 与 as const 的区别？⚠易错

A：Readonly 作用于类型、只浅层只读、保留 string；as const 作用于值、深层只读并把字面量收窄成具体类型。

来源：[typescript/notes/No.1](/typescript/notes/No.1)

**Q60** Extract 与 Exclude 的区别？★重点

A：Exclude 是 `T extends U ? never : T`（排除），Extract 是 `T extends U ? T : never`（提取），都依赖分布式条件类型与 never 自动清理。

来源：[typescript/notes/No.3](/typescript/notes/No.3)

**Q61** typeof 与 InstanceType 的关系？⚠易错

A：typeof 在类型上下文取值的类型（对类得到含静态成员的构造函数类型）；`InstanceType<typeof Class>` 取出实例类型。

来源：[typescript/notes/No.3](/typescript/notes/No.3)

**Q62** keyof 与 in 的分工？

A：keyof T 得到属性名联合类型；in 在映射类型中遍历联合类型，常组合成 `[K in keyof T]`。

来源：[typescript/notes/No.3](/typescript/notes/No.3)

**Q63** never 与 void 的区别？★⚠

A：never 是不可能存在的值（抛错、死循环），void 是正常完成但无返回值；T | never = T，而 void 在联合类型中会保留。

来源：[typescript/notes/No.4](/typescript/notes/No.4)

**Q64** never 与 void 的赋值规则？⚠易错

A：never 不能接受任何值但可赋给任何类型；void 只能赋给 void/any/unknown，严格模式下可接受 undefined。

来源：[typescript/notes/No.4](/typescript/notes/No.4)

**Q65** 条件类型的分配律？★⚠

A：T 为裸类型参数且是联合类型时按成员分别计算；用 `[T] extends [U]` 包裹可禁用分发。

来源：[typescript/notes/No.2](/typescript/notes/No.2)

**Q66** infer 的作用？★重点

A：在 extends 中推断中间类型，如 ReturnType 写成 `T extends (...args:any)=>infer R ? R : never`。

来源：[typescript/notes/No.2](/typescript/notes/No.2)

**Q67** 泛型最有价值的用途？⚠易错

A：保留入参与返回值之间的类型关联；类型参数只出现一次且与其他参数无关时，用泛型没有意义。

来源：[typescript/notes/No.5](/typescript/notes/No.5)

**Q68** 泛型约束中 extends 的含义？⚠易错

A：是"约束"不是继承；未加约束时 T 只能使用所有类型共有的能力，多重约束用交叉类型 &。

来源：[typescript/notes/No.5](/typescript/notes/No.5)

**Q69** 泛型的运行时特性与书写注意点？⚠易错

A：泛型只在编译期存在，运行时无法判断 T；.tsx 中箭头泛型要写 `<T,>` 或 `<T extends unknown>` 避免被当作 JSX。

来源：[typescript/notes/No.5](/typescript/notes/No.5)

**Q70** 如何用 extends/never 做穷尽检查？

A：switch 的 default 分支写 `const _exhaustive: never = shape`，漏分支时编译报错。

来源：[typescript/notes/No.4](/typescript/notes/No.4)

---

## 三、HTML

**Q71** HTML 语义化的核心价值？★重点

A：用恰当标签表达结构与含义，提高可访问性、SEO、可维护性，促成样式/行为分离。

来源：[html/notes/No.3](/html/notes/No.3)

**Q72** 常用 HTML5 语义化标签？

A：header、nav、section、article、aside、footer，另有 h1~h6 表达标题层级。

来源：[html/notes/No.3](/html/notes/No.3)

**Q73** src 和 href 的区别？★重点

A：src 是嵌入资源（img/script/video/iframe），会载入当前文档；href 是超链接/关联关系（a/link）。

来源：[html/notes/No.3](/html/notes/No.3)

**Q74** BFC 的形成条件？★重点

A：根元素、float 非 none、position 为 absolute/fixed、display 为 inline-block/table-cell/flow-root、overflow 非 visible、perspective/transform 非 none。

来源：[html/notes/No.3](/html/notes/No.3)

**Q75** BFC 的作用和典型应用？★重点

A：内部布局不影响外部、计算高度包含浮动子元素、阻止 margin 折叠、不与浮动重叠；用于清除浮动、防 margin 重叠、自适应两栏。

来源：[html/notes/No.3](/html/notes/No.3)

**Q76** display:flex 的容器算 BFC 吗？⚠易错

A：不算，它形成 FFC/GFC，有同样的隔离效果但不是 BFC。

来源：[html/notes/No.3](/html/notes/No.3)

**Q77** tabindex 取负值、0、正值的区别？★重点

A：负值（常 -1）可聚焦但不能 Tab 到达；0 可聚焦并按 DOM 顺序导航；正值越大越靠后，且正整数节点排在 0 之前。

来源：[html/notes/No.2](/html/notes/No.2)

**Q78** 默认就能聚焦的元素有哪几个？

A：带 href 的 a、iframe、button、input（排除 type=hidden）、select、textarea，共 6 个。

来源：[html/notes/No.2](/html/notes/No.2)

**Q79** div 加 tabindex 后如何设置聚焦样式？⚠易错

A：用 :focus-within（自身或后代获得焦点时匹配），也可 outline:none 隐藏默认蓝框。

来源：[html/notes/No.2](/html/notes/No.2)

**Q80** 能加载跨域资源的标签有哪些？

A：img、script、link、iframe、audio/video、object/embed 都可跨域加载，但同源策略限制读取。

来源：[html/notes/No.3](/html/notes/No.3)

**Q81** crossorigin 的取值和含义？⚠易错

A：anonymous 不带凭据、use-credentials 带凭据、不设置则不使用 CORS；服务端需返回正确 CORS 头。

来源：[html/notes/No.3](/html/notes/No.3)

---

## 四、CSS

**Q82** box-sizing 的默认值是什么？★⚠

A：默认 content-box，width/height 只含内容区；border-box 才把 padding 和 border 算进宽高。

来源：[css/notes/No.6](/css/notes/No.6)

**Q83** 默认盒模型下元素实际宽高怎么算？★⚠

A：实际宽度 = width + padding + border；所以子元素 width:100% 再加 padding 会溢出父容器。

来源：[css/notes/No.6](/css/notes/No.6)

**Q84** width:100% 的百分比参考什么？⚠易错

A：参考包含块：静态/相对定位参考块级祖先的 content box，绝对定位参考非 static 祖先的 padding box，fixed 参考视口。

来源：[css/notes/No.8](/css/notes/No.8)

**Q85** block / inline / inline-block 的差异？★重点

A：inline 不独占行、宽高由内容撑开、上下 padding/margin 无效；block 独占行、可设宽高与四向边距；inline-block 是不独占一行的块级元素。

来源：[css/notes/No.3](/css/notes/No.3)

**Q86** inline-block 与 float 的关键区别？⚠易错

A：inline-block 不脱离文本流；float 脱离文本流并导致父元素高度塌陷。

来源：[css/notes/No.3](/css/notes/No.3)

**Q87** vertical-align:middle 是对齐什么？⚠易错

A：相对行内最高的兄弟元素对齐，需 display 为 inline/inline-block；常见做法是加一个 width:0;height:100% 的兄弟元素作参照。

来源：[css/notes/No.3](/css/notes/No.3)、[css/notes/No.4](/css/notes/No.4)

**Q88** 水平垂直居中的 flex 方案？★重点

A：display:flex; justify-content:center; align-items:center;，代码最简，适合已知/未知尺寸。

来源：[css/notes/No.2](/css/notes/No.2)

**Q89** 绝对定位 + inset:0 + margin:auto 居中原理？★重点

A：四方向归零后 margin:auto 把剩余空间均分到左右和上下；要求子元素有确定宽高。

来源：[css/notes/No.2](/css/notes/No.2)、[css/notes/No.4](/css/notes/No.4)

**Q90** absolute + translate(-50%,-50%) 的特点？

A：left/top 50% 后再用 transform 回退自身一半，不依赖子元素尺寸，但位移走合成/绘制层。

来源：[css/notes/No.2](/css/notes/No.2)

**Q91** 居中方案怎么选？★重点

A：单行/固定高可用行高或 calc；不确定内容宽度优先 flex；需不影响其他元素时用绝对定位 + margin:auto 或 transform。

来源：[css/notes/No.4](/css/notes/No.4)、[css/notes/No.2](/css/notes/No.2)

**Q92** em 的计算规则？★⚠

A：相对当前元素 font-size（未设则取父元素）；设置 font-size 时用 em 参考父元素，其余属性用 em 参考自身 font-size。

来源：[css/notes/No.5](/css/notes/No.5)

**Q93** em / rem 的区别？★重点

A：em 相对自身或父元素字体大小、易层层放大；rem 只相对根元素 html 的字体大小，便于整体等比缩放。

来源：[css/notes/No.5](/css/notes/No.5)

**Q94** vw/vh/vmin/vmax 与动态视口单位？

A：1vw=视口宽 1%、1vh=视口高 1%、vmin/vmax 取较小/较大；dvh 随地址栏动态变化，svh 是地址栏展开、lvh 是收起时。

来源：[css/notes/No.2](/css/notes/No.2)

**Q95** 使用 100vw 有什么坑？★⚠

A：Windows 有垂直滚动条时滚动条占视口宽度，100vw > 100% 会出现横向滚动条，应慎用。

来源：[css/notes/No.6](/css/notes/No.6)

**Q96** position 的取值与含义？★重点

A：static 默认；relative 相对自身原位置偏移但占位不变；absolute 相对最近非 static 祖先、不占空间；fixed 相对视口；sticky 滚动前后在 relative/fixed 间切换。

来源：[css/notes/No.8](/css/notes/No.8)

**Q97** sticky 生效的条件？⚠易错

A：必须指定 top/right/bottom/left 之一作为阈值，否则等同 relative；其包含块同 relative。

来源：[css/notes/No.8](/css/notes/No.8)

**Q98** flex 容器下哪些属性会失效？⚠易错

A：子元素的 float、clear、vertical-align 失效；子元素 display 计算值被块级化。

来源：[css/notes/No.6](/css/notes/No.6)

**Q99** flex:1 等价于什么？★重点

A：flex-grow:1; flex-shrink:1; flex-basis:0；flex 默认值是 0 1 auto。

来源：[css/notes/No.6](/css/notes/No.6)

**Q100** flex-shrink:0 用在哪？

A：让该 flex 项在空间不足时不收缩，如固定宽度标签不换行、不被挤压。

来源：[css/notes/No.1](/css/notes/No.1)

**Q101** space-between / around / evenly 的区别？⚠易错

A：between 首尾贴边中间等距；around 每项周围空间相同（两端为一半）；evenly 所有间隔完全相等。

来源：[css/notes/No.2](/css/notes/No.2)

**Q102** gap 的用法与别名？

A：设置行列间距，一个值行列相同、两个值依次为行距列距；早期名 grid-gap 可作别名，flex 换行布局同样可用。

来源：[css/notes/No.6](/css/notes/No.6)

**Q103** 三栏布局怎么写？★重点

A：grid 版 grid-template-columns: 200px 1fr 200px；flex 版两侧 flex:0 0 200px、中间 flex:1。

来源：[css/notes/No.9](/css/notes/No.9)

**Q104** 传统浮动方案做三栏要注意什么？⚠易错

A：中间元素设左右 margin 等于两侧宽度，容器用 ::after{content:'';display:table;clear:both} 清除浮动。

来源：[css/notes/No.9](/css/notes/No.9)

**Q105** 用了 transform 就一定生成合成层吗？★重点

A：不一定。需要 3D 变换（translate3d/translateZ(0)/perspective）、正在运行的 transform 动画，或与已有合成层重叠才会提升。

来源：[css/notes/No.9](/css/notes/No.9)

**Q106** 如何强制提升到合成层？★重点

A：transform: translateZ(0)（经典 hack）、will-change: transform（官方推荐）、backface-visibility: hidden；过度使用会层爆炸增加内存。

来源：[css/notes/No.9](/css/notes/No.9)

**Q107** Vue scoped 是怎么实现的？★重点

A：PostCSS 转译：给 DOM 加唯一 data-v-hash 属性，并给每条选择器末尾追加该属性选择器；子组件只在其最外层标签加当前组件的标记。

来源：[css/notes/No.7](/css/notes/No.7)

**Q108** :deep() 的原理和用途？★重点

A：改变私有属性选择器的插入位置，把 [data-v-x] 提到父选择器上，写成 .ant-btn[data-v-x] span，从而穿透修改组件库内部样式。

来源：[css/notes/No.7](/css/notes/No.7)

**Q109** :slotted() 与 :global() 分别解决什么？

A：scoped 默认不影响 slot 内容，:slotted(.red) 可给插槽内容定义样式；:global(p) 在 scoped 文件内声明全局样式。

来源：[css/notes/No.7](/css/notes/No.7)

**Q110** Sass 中 @use 与 @import 的核心差异？★重点

A：@import 全局作用域、易变量冲突、重复编译且已弃用；@use 命名空间隔离、支持私有成员与 with() 配置、模块只编译一次。

来源：[css/sass/No.1](/css/sass/No.1)

**Q111** @forward 和 @use 的区别？★重点

A：@use 在自己文件里使用成员；@forward 只做中转，成员仅在该文件被 @use 时暴露，支持 show/hide、as prefix-*。

来源：[css/sass/No.1](/css/sass/No.1)

**Q112** Sass 私有成员怎么定义？⚠易错

A：以下划线 _ 或连字符 - 开头，模块外部无法通过 @use/@forward 访问，也不会被转发。

来源：[css/sass/No.1](/css/sass/No.1)

**Q113** .scss 与 .sass 的区别？

A：SCSS 用 {} 和 ;、是 CSS 超集、主流推荐；Sass 缩进语法无括号分号，不直接兼容 CSS。

来源：[css/sass/No.2](/css/sass/No.2)

**Q114** 用 Sass 做主题切换的思路？★重点

A：用 $themes map 存主题色，@mixin useTheme 里 @each 生成 html[data-theme=x] & 选择器，@function getVar 用 map.get 取当前主题值。

来源：[css/sass/No.2](/css/sass/No.2)

**Q115** 多行文本溢出的 CSS 要点？

A：单行用 overflow + text-overflow:ellipsis + white-space:nowrap；多行用 -webkit-box、-webkit-box-orient:vertical、-webkit-line-clamp。

来源：[css/notes/No.1](/css/notes/No.1)

**Q116** img 底部多出约 5px 空白的原因与解法？⚠易错

A：图片是 inline 元素、受基线对齐影响；解法：父元素 font-size:0、图片 display:block 或 vertical-align:bottom、压小 line-height。

来源：[css/notes/No.2](/css/notes/No.2)

---

## 五、Vue2 / Vue3

### 1. 响应式原理

**Q117** Vue2 响应式怎么实现，有什么局限？★重点

A：Object.defineProperty 递归把 data 属性转 getter/setter 追踪依赖；检测不到属性新增/删除（需 Vue.set）、数组索引与 length 变化（重写 push/pop/splice）。

来源：[vue3/notes/No.2](/vue3/notes/No.2)

**Q118** Vue3 为何改用 Proxy？★重点

A：Proxy 能拦截几乎所有操作（读/写/删除），原生支持数组与属性增删，无需 Vue.set、无需重写数组原型，配合 Reflect 完成收集与触发。

来源：[vue3/notes/No.2](/vue3/notes/No.2)

**Q119** Vue3 为什么不能兼容 IE11？⚠易错

A：Proxy 是 ES6 特性且无法 polyfill，官方已取消兼容构建计划。

来源：[vue3/notes/No.2](/vue3/notes/No.2)

**Q120** 两者依赖收集的数据结构差异？★重点

A：Vue2 每个属性一个 Dep 实例存 Watcher 列表，靠 Dep.target 指向当前 Watcher；Vue3 用全局 WeakMap→Map→Set 存 effect，惰性代理、按需收集。

来源：[vue3/notes/No.3](/vue3/notes/No.3)

**Q121** Vue3 中 track 与 trigger 各做什么？

A：get 拦截里 track(target,key) 把 activeEffect 加入依赖集合；set 拦截里 trigger(target,key) 取出 effects 逐个 run。

来源：[vue3/notes/No.3](/vue3/notes/No.3)

**Q122** Proxy 里为什么要配 Reflect？receiver 有什么用？⚠易错

A：Reflect 直接调用对象内部方法；Reflect.get 的 receiver 可指定 this，才能追踪 getter 内部对其他属性的访问。

来源：[vue3/notes/No.2](/vue3/notes/No.2)

**Q123** reactive() 有哪些局限？★⚠

A：只能用于对象/数组/Map/Set；不能替换整个对象（丢失响应连接）；解构或把属性传入函数会丢失响应性，故推荐 ref() 为主 API。

来源：[vue3/notes/No.5](/vue3/notes/No.5)

**Q124** ref 与 reactive 的区别与底层关系？★重点

A：ref 支持任意类型、需 .value、模板自动解包、可整体重新赋值；reactive 仅限对象、不可整体替换。ref 内部对对象值用 reactive 包装。

来源：[vue3/notes/No.5](/vue3/notes/No.5)

**Q125** toRef / toRefs / toRaw 各做什么？

A：toRef(state,'x') 生成单个 ref、toRefs 生成全部属性的 ref；toRaw 返回代理对应的原始对象，用于临时读写且不触发追踪。

来源：[vue3/notes/No.5](/vue3/notes/No.5)、[vue3/notes/No.1](/vue3/notes/No.1)

### 2. Virtual DOM 与 Diff

**Q126** Virtual DOM 的本质是什么？★重点

A：对真实 DOM 的抽象，一棵以 JS 对象为基础的树，每个节点叫 VNode，最终通过渲染映射到真实环境。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q127** 虚拟 DOM 的真正价值是性能吗？⚠易错

A：不完全。单次操作不一定更快，价值在于函数式 UI 编程，并让 JS 对象渲染到浏览器 DOM 之外（SSR/跨平台）。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q128** Vue 的虚拟 DOM 工作流程？★重点

A：模板编译成 render 函数 → 生成 vnode 树 → 数据变更重新执行得到新树 → Diff 找最小变更集 → patch 批量更新真实 DOM。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q129** Diff 为什么能做到 O(n)？★重点

A：同层级比较不跨层移动、key 标识节点复用 DOM、双端指针优先匹配头尾。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q130** 两者 Diff 核心算法区别？★⚠

A：Vue2 用四指针（oldStart/oldEnd/newStart/newEnd）双端比较；Vue3 预处理相同前后置节点后，用最长递增子序列 LIS 让移动节点最少。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q131** Vue3 编译时优化有哪些？★重点

A：静态提升（静态节点提到渲染函数外）、PatchFlag 标记动态类型实现定点更新、缓存事件处理函数、Block Tree 跳过静态块比较。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q132** 两者静态内容与结构支持的差异？

A：Vue2 用 static/staticRoot 标记静态子树，粒度粗且节点占位，不支持多根；Vue3 静态提升 + 原生 Fragment/Teleport，减少包装层级。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q133** 虚拟 DOM 的代价？

A：额外内存存 vnode 树、首屏多一层编译→vnode→真实 DOM、超大动态列表仍需手动优化（如虚拟滚动）。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

### 3. 生命周期

**Q134** 父子组件生命周期执行顺序？★重点

A：挂载：父 beforeCreate→created→beforeMount → 子 beforeCreate→created→beforeMount→mounted → 父 mounted；更新与卸载同理，父开始、子先结束。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q135** Vue3 生命周期相对 Vue2 的变化？⚠易错

A：beforeDestroy/destroyed 改名 beforeUnmount/unmounted；setup 在 beforeCreate 之前执行，父子顺序逻辑不变。

来源：[vue3/notes/No.4](/vue3/notes/No.4)

**Q136** data 初始化发生在哪个钩子之间？⚠易错

A：beforeCreate → data 初始化 → created。beforeCreate 中访问不到 data/methods/computed，created 是最早能安全操作数据的钩子。

来源：[vue2/notes/No.5](/vue2/notes/No.5)

**Q137** 发请求、操作 DOM 该放哪个钩子？★重点

A：不需要 DOM 的异步请求放 created（比 mounted 早）；操作 DOM 必须在 mounted 及之后。

来源：[vue2/notes/No.5](/vue2/notes/No.5)

**Q138** keep-alive 有哪些钩子与 props？★重点

A：激活/切走时触发 activated/deactivated；props 为 include/exclude（字符串、正则、数组，匹配组件 name）与 max（超出后销毁最久未访问实例）。

来源：[vue2/notes/No.2](/vue2/notes/No.2)

**Q139** keep-alive 的使用限制？⚠易错

A：抽象组件，不渲染 DOM、不出现在父组件链中；只适用于单个直属子组件被开关，内部 v-for 不生效。

来源：[vue2/notes/No.2](/vue2/notes/No.2)

**Q140** 父组件如何监听子组件生命周期？

A：用 hook 事件 @hook:mounted="onMounted"；或在子组件 mounted 中 $emit 自定义事件由父组件监听。

来源：[vue2/notes/No.3](/vue2/notes/No.3)

**Q141** 全局事件监听在哪清理？★⚠

A：window 上的 mousemove/keydown/scroll 与 setInterval 必须在 beforeDestroy / onBeforeUnmount 中 removeEventListener、clearInterval。

来源：[vue2/notes/No.4](/vue2/notes/No.4)、[vue3/notes/No.6](/vue3/notes/No.6)

### 4. 组件通信

**Q142** Vue2 父子通信怎么做？★重点

A：父传子 props、子传父 $emit；父调子 this.$refs.child，子调父 this.$parent。

来源：[vue2/notes/No.1](/vue2/notes/No.1)

**Q143** Vue2 非父子组件怎么通信？★重点

A：事件总线 EventBus = new Vue()：$emit 发送、$on 订阅、$once 一次性、$off() 移除全部，销毁前必须 $off 防泄漏。

来源：[vue2/notes/No.4](/vue2/notes/No.4)

**Q144** Vue3 怎么做事件总线？★⚠

A：自实现 EventBus 类（Map + Set，提供 on/emit/off/once），或用 mitt；也可挂到 app.config.globalProperties.$eventBus，组件内用 getCurrentInstance().proxy 取用。

来源：[vue3/notes/No.3](/vue3/notes/No.3)

**Q145** mitt 相比手写总线有什么优势？

A：支持 on('*') 监听所有事件、all.clear() 清空；配合 TS 的 Events 类型可对事件名与参数做类型推断。

来源：[vue3/notes/No.3](/vue3/notes/No.3)

**Q146** script setup 中如何拿 slots / attrs？

A：useSlots() 和 useAttrs()，等价于 setupContext.slots/attrs。

来源：[vue3/notes/No.1](/vue3/notes/No.1)

**Q147** Vue2 插件机制 Vue.use 规则？⚠易错

A：对象插件必须提供 install 方法，函数插件直接作为 install，调用时传入 Vue；须在 new Vue() 前调用，同一插件多次调用只装一次。

来源：[vue2/notes/No.3](/vue2/notes/No.3)

### 5. 状态管理

**Q148** Pinia 的核心机制是发布订阅吗？★重点

A：不是。底层依赖 Vue3 的 reactive/ref，用 Proxy 做依赖追踪：访问 store.count 时自动登记组件为订阅者，状态变更后精准重渲染。

来源：[vue3/notes/No.5](/vue3/notes/No.5)

**Q149** Pinia 与发布订阅模式的区别？⚠易错

A：Pinia 隐式依赖追踪、组件与状态直接绑定、无需手动订阅/取消；Pub-Sub 显式订阅、发布订阅方解耦、需自行过滤或节流。

来源：[vue3/notes/No.5](/vue3/notes/No.5)

**Q150** Pinia 提供了哪些类发布订阅 API？★重点

A：store.$subscribe() 监听 state 变更；store.$onAction() 监听 action 执行（可拿 name/args/after/onError）。

来源：[vue3/notes/No.5](/vue3/notes/No.5)

**Q151** Vuex 与 Pinia 主要区别？★重点

A：Vuex 必须 mutation 改 state、命名空间模块、TS 需额外配置、体积大；Pinia 专为 Vue3、可直接改 state 或用 action、扁平化 store、原生 TS、约 1KB。

来源：[vue3/notes/No.5](/vue3/notes/No.5)

### 6. key 与性能优化

**Q152** 为什么 v-for 的 key 不建议用 index？★⚠

A：排序/插入/删除会让 index 变化，Diff 错误复用旧节点，导致状态错乱、性能下降、过渡异常；应用唯一 id。

来源：[vue2/notes/No.2](/vue2/notes/No.2)

**Q153** 什么情况下 index 可临时当 key？

A：列表静态无排序增删、列表项无内部状态、无过渡动画需求；仍建议优先唯一标识符。

来源：[vue2/notes/No.2](/vue2/notes/No.2)

**Q154** 有 key 与无 key 时 Vue 行为差异？★重点

A：无 key 用最小化移动算法就地复用同类型元素；有 key 按 key 顺序重排并移除 key 已不存在的元素。同父级 key 必须唯一。

来源：[vue3/notes/No.6](/vue3/notes/No.6)

**Q155** key 除了 v-for 还有什么用途？★重点

A：强制替换元素/组件而非复用，可用于触发生命周期钩子、触发 transition 过渡。

来源：[vue3/notes/No.6](/vue3/notes/No.6)

**Q156** 大型列表怎么优化？★重点

A：列表虚拟化：只渲染视口内可见部分，按需渲染 + DOM 复用 + 占位元素模拟滚动条。

来源：[vue3/notes/No.5](/vue3/notes/No.5)

**Q157** 超大数据如何降低响应性开销？★⚠

A：用 shallowRef/shallowReactive 绕开深度响应，把深层对象视为不可变，只通过替换整个根状态触发更新。

来源：[vue3/notes/No.5](/vue3/notes/No.5)

**Q158** v-if 与 v-show 怎么选？★重点

A：v-if 真实条件渲染、惰性、切换时销毁重建子组件与监听器，切换开销高；v-show 始终渲染只切 display，初始开销高。频繁切换用 v-show。

来源：[vue3/notes/No.2](/vue3/notes/No.2)

**Q159** v-if 与 v-for 同时使用会怎样？⚠易错

A：v-if 优先级更高，取不到 v-for 的作用域变量；应改用计算属性过滤，或把 v-if 移到容器元素/外层 template。

来源：[vue3/notes/No.2](/vue3/notes/No.2)

### 7. 路由、权限与异步更新

**Q160** 登录成功后跳转如何避免返回登录页？★重点

A：router.push({ path: '/mine', replace: true })，用 replace 替换历史记录。

来源：[vue3/notes/No.2](/vue3/notes/No.2)

**Q161** 全局前置守卫怎么写登录拦截？★⚠

A：router.beforeEach 中判断 isAuthenticated = Boolean(store.get('token'))，未登录且 to.name !== 'Login' 时 return { name: 'Login' }，注意避免无限重定向。

来源：[vue3/notes/No.2](/vue3/notes/No.2)

**Q162** $route 与 $router 的区别？★重点

A：$route 是当前路由对象（name/path/query/params）；$router 是全局路由实例，可 push/replace/back/go。

来源：[vue2/notes/No.1](/vue2/notes/No.1)

**Q163** 表单页如何拦截浏览器回退？⚠易错

A：用组件内守卫 beforeRouteLeave，window.confirm 确认后 next() 放行，否则 next(false) 取消导航。

来源：[vue2/notes/No.4](/vue2/notes/No.4)

**Q164** computed 与 method 的区别？★重点

A：computed 基于响应式依赖缓存，依赖不变时多次访问返回上次结果；method 每次重新渲染都会执行。

来源：[vue2/notes/No.2](/vue2/notes/No.2)

**Q165** computed 与 watch 怎么选？★重点

A：数据随其他数据变动时优先 computed；computed 默认只有 getter，需要反向映射时再提供 setter。

来源：[vue2/notes/No.2](/vue2/notes/No.2)

**Q166** Vue 的 DOM 更新是同步还是异步？★⚠

A：异步。变更进队列去重，同一 watcher 只入队一次，下一 tick 刷新；内部优先 Promise.then/MutationObserver/setImmediate，退化用 setTimeout。

来源：[vue2/notes/No.1](/vue2/notes/No.1)

**Q167** $nextTick 有什么用？★重点

A：在下次 DOM 更新循环结束后执行回调，this 自动绑定实例并返回 Promise 可 await；mounted 不保证子组件全部挂载完，需等整视图可用它。

来源：[vue2/notes/No.1](/vue2/notes/No.1)

**Q168** Vue2 如何精准监听对象某个属性？

A：用计算属性包一层再 watch；或写 'player.name' 路径监听；监听整个对象需 deep:true。

来源：[vue2/notes/No.3](/vue2/notes/No.3)

---

## 六、HTTP / 网络

**Q169** 强缓存与协商缓存的核心区别？★重点

A：强缓存命中不发请求（Expires / Cache-Control）；协商缓存必须先发请求验证，未变返回 304 复用本地副本。

来源：[http/notes/No.1](/http/notes/No.1)

**Q170** Cache-Control 常用值含义？★⚠

A：public/private 区分共享与私有缓存；no-cache 允许缓存但每次验证；no-store 完全不缓存；max-age 是相对秒数。

来源：[http/notes/No.1](/http/notes/No.1)

**Q171** 协商缓存的两对头及优先级？★⚠

A：Last-Modified / If-Modified-Since 与 ETag / If-None-Match；ETag 优先级更高，有 If-None-Match 就忽略时间校验。

来源：[http/notes/No.1](/http/notes/No.1)

**Q172** 静态资源缓存的最佳实践？★重点

A：HTML 不长期缓存，保证拿到最新引用；JS/CSS 用内容哈希文件名配一年强缓存，改内容即改 URL。

来源：[http/notes/No.1](/http/notes/No.1)

**Q173** Cookie、localStorage、sessionStorage 的差异？★重点

A：Cookie 约 4KB 且随请求发送、服务端可写；两者约 5MB 仅存客户端；localStorage 永久，sessionStorage 随会话清除。

来源：[http/notes/No.1](/http/notes/No.1)

**Q174** SameSite 三个取值的行为？★⚠

A：Strict 任何跨站都不发；Lax 仅跨站顶层 GET 导航发送且是现代默认值；None 全发但必须带 Secure。

来源：[http/notes/No.7](/http/notes/No.7)

**Q175** Cookie 的 Domain 与 Path 如何匹配？⚠易错

A：不设 Domain 为 host-only 只发当前主机；Path 前缀匹配且边界须为 /；Domain 非当前主机后缀时整条 Cookie 被丢弃。

来源：[http/notes/No.7](/http/notes/No.7)

**Q176** 跨域限制的本质是什么？★重点

A：请求能发出、服务端也能返回，被拦截的是浏览器读取响应；源由协议、主机、端口三元组决定。

来源：[http/notes/No.3](/http/notes/No.3)

**Q177** 什么算"简单请求"？★重点

A：方法为 GET/HEAD/POST、头在安全列表内、Content-Type 仅限表单三类；application/json 一定触发预检。

来源：[http/notes/No.8](/http/notes/No.8)

**Q178** 预检请求发什么、服务端回什么？★⚠

A：先发 OPTIONS 带 Origin 与 Access-Control-Request-Method/Headers；服务端回匹配的 ACAM、ACAH、Max-Age 后才发真实请求。

来源：[http/notes/No.8](/http/notes/No.8)

**Q179** 预检通过后真实响应还要校验吗？⚠易错

A：要。真实响应仍需带正确的 Access-Control-Allow-Origin，预检缓存按 URL + 方法 + 请求头集合生效。

来源：[http/notes/No.8](/http/notes/No.8)

**Q180** 跨源带凭证必须满足哪三条？★⚠

A：credentials:'include'；ACAO 为具体源（不能是 *）且 Allow-Credentials:true；Cookie 的 SameSite 允许跨站。

来源：[http/notes/No.8](/http/notes/No.8)

**Q181** 为什么 ACAO 动态回写时要加 Vary: Origin？⚠易错

A：否则 CDN/代理会把 A 站响应缓存给 B 站，表现为偶发跨域失败或数据串源。

来源：[http/notes/No.8](/http/notes/No.8)

**Q182** fetch 的 no-cors 模式能绕过跨域吗？⚠易错

A：不能。它只允许请求发出并把响应标记为 opaque：状态码恒为 0，头部与响应体都读不到。

来源：[http/notes/No.8](/http/notes/No.8)

**Q183** JSONP 的原理与限制？

A：动态插入 script 借标签可跨域加载的能力，服务端返回回调包裹的 JS；只支持 GET，需前后端约定回调名。

来源：[http/notes/No.3](/http/notes/No.3)

**Q184** 301、302、304 的区别？

A：301 永久重定向会被浏览器缓存、权重转移；302 临时每次跳转；304 协商缓存未修改、继续用本地副本。

来源：[http/notes/No.3](/http/notes/No.3)

**Q185** HTTP/1.1 的核心瓶颈是什么？★重点

A：同连接应用层队头阻塞、只能靠每域名约 6 条连接并发、头部文本冗余；由此催生雪碧图、域名分片。

来源：[http/notes/No.5](/http/notes/No.5)

**Q186** HTTP/2 多路复用改进在哪？★⚠

A：在单条 TCP 连接上用 stream 交替发帧，成百上千请求并行，建连与握手只付一次。

来源：[http/notes/No.5](/http/notes/No.5)

**Q187** HTTP/2 还残留哪种队头阻塞？★⚠

A：所有 stream 共用一条 TCP，一旦丢包必须按序重传，全部 stream 的帧都要等，即 TCP 层队头阻塞。

来源：[http/notes/No.5](/http/notes/No.5)

**Q188** HTTP/3 为什么改用 QUIC？★重点

A：QUIC 基于 UDP 在用户态实现独立流，各流独立重传排序；内置 TLS 1.3，首连 1-RTT、恢复可 0-RTT。

来源：[http/notes/No.5](/http/notes/No.5)

**Q189** HTTPS 的三项保证与混合加密的原因？★重点

A：机密性用对称 AEAD、完整性靠认证加密、身份认证靠证书链；非对称只协商对称密钥，真正传输用对称加密。

来源：[http/notes/No.6](/http/notes/No.6)

**Q190** TLS 1.2 与 TLS 1.3 的握手 RTT 差异？★⚠

A：TLS 1.2 需 2-RTT（复用 1-RTT）；TLS 1.3 降到 1-RTT、会话恢复可 0-RTT，且仅保留 (EC)DHE 与 AEAD 套件。

来源：[http/notes/No.6](/http/notes/No.6)

**Q191** 证书链校验与部署要点？

A：链须追到受信根，校验 SAN 域名、有效期、用途、吊销状态；服务端必须下发站点证书 + 中间 CA 的完整链。

来源：[http/notes/No.6](/http/notes/No.6)

**Q192** HSTS 及 preload 的风险？⚠易错

A：响应头让浏览器在 max-age 内强制 HTTPS，首次访问仍有明文时间窗；一旦进入 preload 列表则长期无法用 HTTP 提供服务。

来源：[http/notes/No.6](/http/notes/No.6)

**Q193** CDN 与 CNAME 的工作原理？★重点

A：域名 CNAME 到 CDN，解析权交给智能 DNS，按 IP、运营商、节点负载返回最近节点 IP；未命中缓存则回源。

来源：[http/notes/No.2](/http/notes/No.2)

**Q194** 从输入 URL 到页面渲染经历哪些步骤？★重点

A：DNS→TCP→HTTP 请求→解析 HTML 建 DOM、CSS 建 CSSOM→合成渲染树→布局→分层→绘制→分块光栅化→合成显示。

来源：[http/notes/No.2](/http/notes/No.2)

**Q195** 为什么 CSS 不阻塞 HTML 解析而 JS 会阻塞？★重点

A：解析器不需要 CSSOM 就能继续构建 DOM，所以 CSS 不阻塞解析；但 CSS 会阻塞渲染，并阻塞其后的同步脚本（脚本可能读取样式）。只有同步脚本（无 async/defer，含内联）会停下解析、等它下载并执行完，因为它可能修改 DOM；async/defer 脚本并行下载，不阻塞解析。预加载扫描器只提前发现并请求资源，不解析 CSS。

来源：[http/notes/No.2](/http/notes/No.2)

**Q196** HTTPS 页面加载 HTTP 资源会怎样？⚠易错

A：主动混合内容（script、样式、iframe、fetch）默认阻止或自动升级；被动混合内容（img、video）自动升级或仅告警。

来源：[http/notes/No.6](/http/notes/No.6)

---

## 七、前端工程化

**Q197** Vite 冷启动为什么比 Webpack 快？★重点

A：Webpack 先打包再起服；Vite 直接起服，借浏览器原生 ESM 按需编译，只预构建少量依赖，启动时间几乎与项目规模无关。

来源：[engineering/notes/No.2](/engineering/notes/No.2)

**Q198** Vite 依赖预构建的两个目的？★重点

A：把 CommonJS/UMD 依赖转成 ESM 以兼容开发服务器；把数百个内部小文件的包合并成单个模块，减少请求数。

来源：[engineering/notes/No.2](/engineering/notes/No.2)

**Q199** Vite 与 Webpack 的 HMR 差异？★重点

A：Vite 基于原生 ESM 只让浏览器重请变更模块；Webpack 要重编模块及依赖链、生成 hot-update 增量文件再替换。

来源：[engineering/notes/No.2](/engineering/notes/No.2)

**Q200** Vite 开发模式下依赖与源码各用什么缓存？⚠易错

A：依赖文件（第三方库）走强缓存 max-age + immutable；源码文件走协商缓存（no-cache + ETag/Last-Modified）。

来源：[engineering/notes/No.2](/engineering/notes/No.2)

**Q201** Tree Shaking 的定义与生效前提？★重点

A：基于 ESM 静态分析，用 AST 移除未引用代码；前提是 ESM 语法、无副作用（或正确 sideEffects 标记）、工具链未转成 CJS。

来源：[engineering/notes/No.1](/engineering/notes/No.1)

**Q202** 常见的 Tree Shaking 失效原因？★⚠

A：模块有副作用、动态属性访问或 import()、默认导出对象、第三方库只有 CJS、Babel 把 ESM 转成 CJS、循环依赖。

来源：[engineering/notes/No.1](/engineering/notes/No.1)

**Q203** import * 一定破坏 Tree Shaking 吗？⚠易错

A：不一定。maths.sum 这类静态属性访问仍可分析；maths['sum'] 动态下标通常导致整个模块被保留。

来源：[engineering/notes/No.1](/engineering/notes/No.1)

**Q204** CommonJS 与 ESM 的核心差异？★重点

A：CJS 运行时动态加载、同步阻塞、require/module.exports；ESM 编译时静态加载、异步、import/export，天然支持 Tree Shaking。

来源：[engineering/notes/No.3](/engineering/notes/No.3)

**Q205** CJS 与 ESM 的导出绑定差异？⚠易错

A：CJS 导出值拷贝，模块内后续修改不同步；ESM 导出实时只读绑定，修改会同步到所有导入方。

来源：[engineering/notes/No.3](/engineering/notes/No.3)

**Q206** 循环依赖下 CJS 与 ESM 各是什么表现？⚠易错

A：CJS 允许但可能拿到未初始化的 undefined；ESM 先深度优先求值依赖，访问未初始化的 const/let 会触发 TDZ 报错。

来源：[engineering/notes/No.3](/engineering/notes/No.3)

**Q207** 多次 import 同一模块会打包多份吗？

A：不会。ESM 规范保证模块单例、只执行一次，打包后代码只保留一份。

来源：[engineering/notes/No.3](/engineering/notes/No.3)

**Q208** import() 动态导入如何实现代码分割？

A：编译期把 import() 识别为分割点产出独立 chunk；运行时创建 script 请求该 chunk，返回 Promise 并缓存模块。

来源：[engineering/notes/No.8](/engineering/notes/No.8)

**Q209** Loader 与 Plugin 的区别？★重点

A：Loader 工作在单文件级别做源码转换（ts→js、scss→css），可链式；Plugin 借生命周期钩子作用于整个构建过程，如生成 HTML、压缩、拆包。

来源：[engineering/notes/No.9](/engineering/notes/No.9)

**Q210** 多个 loader 的执行顺序？⚠易错

A：与 use 数组书写顺序相反，从右到左、从下到上，所以 scss 应写在数组最后、最先执行。

来源：[engineering/notes/No.9](/engineering/notes/No.9)

**Q211** Babel 的三个核心阶段？

A：解析（parser 生成 AST）→ 转换（traverse + 插件/preset 修改 AST）→ 生成（generator 输出代码）。

来源：[engineering/notes/No.4](/engineering/notes/No.4)

**Q212** Babel 如何处理新 API 兼容？

A：语法转换管不了 Promise 等 API，需 core-js + regenerator-runtime；preset-env 配 useBuiltIns:'usage' 按需注入。

来源：[engineering/notes/No.4](/engineering/notes/No.4)

**Q213** 如何清理源码里未被使用的代码？

A：JS/TS 用 ESLint no-unused-vars、tsconfig 的 noUnusedLocals、打包工具 Tree Shaking；CSS 用 PurgeCSS 分析全工程去除无用选择器。

来源：[engineering/notes/No.3](/engineering/notes/No.3)

**Q214** SPA、SSR、SSG 的关键差异？★重点

A：SPA 浏览器渲染、首屏慢且 SEO 差；SSR 每请求服务端渲染、首屏快但服务器压力大；SSG 构建时预渲染、极快但更新需重建。

来源：[engineering/notes/No.7](/engineering/notes/No.7)

**Q215** SPA 的 SEO 问题怎么解决？

A：首选迁移 SSR 或 SSG；存量项目可用动态渲染（爬虫走无头浏览器）；配合 History 路由、meta 管理、sitemap。

来源：[engineering/notes/No.7](/engineering/notes/No.7)

**Q216** SSR 后为什么还要客户端 hydration？

A：服务端只把虚拟 DOM 序列化成 HTML 字符串，没有事件绑定；客户端注水后才恢复交互能力。

来源：[engineering/notes/No.7](/engineering/notes/No.7)

**Q217** 常见样式隔离方案怎么选？★重点

A：CSS-in-JS 运行时生成唯一类名、动态强但有运行时开销；CSS Modules 构建时哈希类名、框架无关；Scoped 用属性选择器；Shadow DOM 隔离最彻底且原生。

来源：[engineering/notes/No.10](/engineering/notes/No.10)

**Q218** Vue scoped 样式会影响子组件内部吗？⚠易错

A：默认只作用于子组件根元素，内部元素不受影响；需要穿透时用 :deep()。

来源：[engineering/notes/No.10](/engineering/notes/No.10)

**Q219** hash 路由与 history 路由的区别？★重点

A：hash 靠 hashchange，URL 带 #、不请求服务器、无需配置但 SEO 差；history 用 pushState + popstate，URL 美观但需服务端回退到 index.html。

来源：[engineering/notes/No.6](/engineering/notes/No.6)

**Q220** SSO 的 session、token、双 token 模式差异？★重点

A：session 模式认证中心存键值对、控制力强但每请求都验证、成本高；JWT 由子系统自行验签、成本低但无法强制下线；双 token 用短请求 token + 长刷新 token 折中。

来源：[engineering/notes/No.6](/engineering/notes/No.6)

**Q221** 图片资源要再做 gzip/brotli 吗？

A：JPEG/PNG/WebP/AVIF 本身已压缩，二次压缩收益极低甚至变大；SVG 是 XML 文本，压缩可达 50%–80%，应启用。

来源：[engineering/notes/No.7](/engineering/notes/No.7)

**Q222** Vite 对小资源做了什么优化？

A：默认小于 4KB 的资源内联为 Base64 减少请求，阈值由 build.assetsInlineLimit 控制；public 目录与 ?url 后缀不参与内联。

来源：[engineering/notes/No.8](/engineering/notes/No.8)

---

## 八、移动端

**Q223** 移动端常见布局方案？★重点

A：流式百分比、Flex、Rem/Em、视口单位 vw/vh、媒体查询、Grid，实际项目常组合使用。

来源：[mobile/notes/h5/No.1](/mobile/notes/h5/No.1)

**Q224** rem 适配的核心做法？★重点

A：用 JS 按 innerWidth/10 动态设置根字号（750 设计稿下 1rem=75px），配合 postcss-pxtorem 的 rootValue:75 自动转 px。

来源：[mobile/notes/h5/No.1](/mobile/notes/h5/No.1)

**Q225** rem 方案的缺点？⚠易错

A：需动态计算根字体大小，页面可能抖动；优点是等比缩放精确、兼容到 IE9。

来源：[mobile/notes/h5/No.1](/mobile/notes/h5/No.1)

**Q226** vw/vh 适配的优缺点？

A：纯 CSS 无 JS 依赖、天然适配；但极端尺寸需额外控制，且不支持 IE9 及以下，可配 calc() 与 rem 兜底。

来源：[mobile/notes/h5/No.1](/mobile/notes/h5/No.1)

**Q227** 移动端 1px 边框问题的成因与解法？★重点

A：Retina 下 1px 逻辑像素渲染成 2 物理像素；用伪元素画 1px 线再 transform:scaleY(0.5) 并设 transform-origin。

来源：[mobile/notes/h5/No.1](/mobile/notes/h5/No.1)

**Q228** 移动端 viewport meta 关键项？

A：width=device-width、initial-scale=1.0、user-scalable=no（可选）。

来源：[mobile/notes/h5/No.1](/mobile/notes/h5/No.1)

**Q229** 小程序的双线程架构？★重点

A：逻辑层跑在独立 JSCore/V8 只处理 JS，渲染层基于 WebView 渲染 WXML/WXSS，每页独立 WebView 线程，两层通过 Native 中转通信。

来源：[mobile/notes/miniprogram/No.5](/mobile/notes/miniprogram/No.5)

**Q230** 双线程为什么这样设计？★重点

A：安全（禁止直接操作 DOM，防 XSS）、性能（避免 JS 与 UI 渲染竞争）、管控能力（沙箱限制浏览器 API）、类原生体验。

来源：[mobile/notes/miniprogram/No.5](/mobile/notes/miniprogram/No.5)

**Q231** 双线程的代价？⚠易错

A：通信开销与延迟——setData 需序列化经 Native 转发，频繁通信在长列表等场景易成瓶颈，且无法直接用浏览器 API。

来源：[mobile/notes/miniprogram/No.5](/mobile/notes/miniprogram/No.5)

**Q232** Taro 的 JSBridge 怎么通信？

A：小程序端由编译产物直接走微信事件通道/WeixinJSBridge；H5 端用注入全局对象 + 拦截 URL Scheme，并用唯一 ID 做 RPC 回调匹配。

来源：[mobile/notes/miniprogram/No.5](/mobile/notes/miniprogram/No.5)

---

## 九、Plugins（只需一句话认知，不出口语题）

- [plugins/plugin/draggable](/plugins/plugin/draggable)：vuedraggable@next 拖拽列表，同 group 可实现两区域互相拖拽交换。
- [plugins/plugin/lazyload](/plugins/plugin/lazyload)：vue3-lazyload 图片懒加载，支持自定义配置与延迟加载。
- [plugins/plugin/gaugechart](/plugins/plugin/gaugechart)：echarts 仪表盘，含数值双向绑定、Canvas/SVG 渲染器选择。
- [plugins/plugin/treechart](/plugins/plugin/treechart)：echarts 树图基础用法与数据配置。
- [plugins/plugin/ganttchart](/plugins/plugin/ganttchart)：echarts 甘特图基础用法。

---

## 十、笔记缺口（必考但笔记未覆盖，需外补）

**JavaScript**
1. 内存管理与垃圾回收（标记清除、新生代/老生代、内存泄漏排查）。
2. Proxy / Reflect 专题（笔记只在 Vue 响应式里出现）。
3. 事件机制完整模型：捕获/冒泡、事件委托、stopPropagation 与 preventDefault。（[javascript/notes/No.2](/javascript/notes/No.2) 只有 addEventListener 用法）
4. typeof / instanceof / Object.prototype.toString 判断数据类型的系统对比。
5. 深拷贝与浅拷贝（手写 deepClone、循环引用处理）——现有 JavaScript 笔记完全未覆盖。
6. 防抖/节流实现与对比，仅闭包"应用场景"提过一句。
7. 手写系列：call/apply/bind、new、instanceof、柯里化、数组扁平化、EventEmitter。

**TypeScript**
8. tsconfig 常用配置与 strict 系列、.d.ts 声明文件、类型收窄（typeof/in/instanceof/判别联合）、enum 与 const enum。

**Vue**
9. 组合式 API 细节：setup 参数、watchEffect vs watch、toRefs 解构保持响应性。
10. v-model 原理（Vue2 .sync、Vue3 多 v-model、defineModel）、provide/inject。
11. 路由体系：懒加载、meta 权限、addRoute 动态路由、beforeResolve/afterEach。
12. SSR / Nuxt 与 hydration 过程。
13. 组件封装：defineExpose、props 校验、$attrs 透传、Teleport/Suspense。

**HTTP / 网络**
14. HTTP 报文结构、内容协商（Accept/Content-Type/q 值）。
15. Service Worker / Cache API 离线缓存策略。
16. TCP 三次握手/四次挥手、DNS 解析细节。
17. TLS 证书申请与自动化（ACME）、mTLS。

**工程化**
18. Webpack 配置体系（entry/output/resolve/optimization）与持久化缓存原理。
19. 包管理与依赖治理（semver、lock 文件、pnpm、Monorepo）。
20. CI/CD、灰度发布与回滚、多环境变量管理。
21. Core Web Vitals（LCP/INP/CLS）与监控埋点体系。

**CSS / 移动端**
22. 层叠上下文触发条件与比较规则（笔记只有一条 z-index 用法）。
23. transform 创建包含块对 fixed 子元素的影响。
24. 移动端 touch 事件、300ms 点击延迟、滚动穿透。

**安全（部分已补充，仍需外补）**
25. XSS / CSRF / DDoS / CSP 已由 [http/notes/No.10](/http/notes/No.10) 覆盖；仍需补点击劫持、CSP 进阶与其他安全头/攻击面。

---

## 附：统计

| 模块 | 题量 | 标★（含 ★⚠） | 标⚠（含 ★⚠） |
|---|---|---|---|
| JavaScript | 50 | 18 | 26 |
| TypeScript | 20 | 7 | 11 |
| HTML | 11 | 5 | 3 |
| CSS | 35 | 19 | 13 |
| Vue2 / Vue3 | 52 | 33 | 18 |
| HTTP / 网络 | 28 | 19 | 14 |
| 工程化 | 26 | 11 | 7 |
| 移动端 | 10 | 5 | 2 |
| 合计 | 232 | 117 | 94 |

去重后：纯 ★重点 89 题，纯 ⚠易错 66 题，★⚠ 双标 28 题，无标记 49 题。
按"每天 11 题"计算，一轮完整自答约 21 天；只刷 ★ 与 ★⚠（117 题）约 11 天。
