# Note 4

<va-back-top />

## [虚拟 DOM](https://cn.vuejs.org/guide/extras/rendering-mechanism#virtual-dom)

::: tip 它的价值可以归结为两点：

1. **框架设计**：让开发者用声明式的方式描述“视图应该是什么样”，不必手写增删改 `DOM` 的过程。
2. **解耦运行时环境**：渲染层与平台解耦，同一棵 `VNode` 树可以交给 `Web`、`Native`、`Canvas` 等不同渲染器。
:::

`Virtual DOM` 是对真实 `DOM` 的抽象，本质是一棵由 `JavaScript` 对象组成的树，每个节点称为 `VNode`。`VNode` 用属性描述节点类型、属性与子节点，最终**通过渲染操作使这棵树映射到真实环境上**；换句话说，`Virtual DOM` 就是一个描述整个文档的 `JS` 对象。

### `Virtual DOM` 的优势

1. 把多次 `DOM` 操作收敛为一次计算。
   真实 `DOM` 的创建、样式与布局计算远比纯 `JS` 运算昂贵，因此把变更先放在 `JavaScript` 中，用 `patching` 算法算出真正需要改动的节点，能显著减少 `DOM` 操作次数。
   > 本质上就是在 `JS` 和 `DOM` 之间加了一层缓存。
2. 性能收益来自批量与可预测性，而不是“`JS` 比 `DOM` 快”。
   单次操作的 `Virtual DOM` 反而更慢；它的价值在于大量、频繁的数据更新下依然能对视图做合理、高效的更新。这才是为什么要有 `Virtual DOM`，它保证了：
   - 不管你的数据变化多少，每次重绘的性能都可以接受
   - 依然可以用类似 `innerHTML` 的思路去写你的应用

### `Virtual DOM` 的真正价值

`Virtual DOM` 的性能收益常被高估，而它真正的价值在于：

1. 为函数式的 `UI` 编程方式打开了大门
2. 可以将 `JS` 对象渲染到浏览器 `DOM` 以外的 `backend`（环境中），也就是支持了跨平台的开发，比如 `ReactNative` 就是基于 `React` 的跨平台开发框架。

### `Vue` 中的 `虚拟 DOM`

<br/>

在 `Vue.js` 中，**虚拟 DOM（Virtual DOM）** 是框架实现高效渲染的核心机制。它通过抽象真实 `DOM` 的复杂性，结合 `Diff` 算法和批量更新策略，在开发便利性与运行时性能之间取得平衡。

### 一、虚拟 DOM 的本质

1. **轻量级 JavaScript 对象** <br/>
  虚拟 `DOM` 是真实 `DOM` 的抽象表示，本质是一个包含节点类型、属性、子节点等信息的 **普通 JS 对象**（下例为简化结构，真实 `VNode` 还带 `shapeFlag`、`el`、`key` 等字段）。例如：

   ```js
   const vnode = {
     type: 'div',
     props: { id: 'app', class: 'container' },
     children: [
       { type: 'p', children: 'Hello Vue' }
     ]
   }
   ```

2. **与真实 DOM 的关键区别**

   | **特性**| **真实 DOM** | **虚拟 DOM** |
   |---|--|--|
   | 操作代价 | 昂贵（写操作可能引发样式/布局重算）| 轻量（仅 `JS` 对象操作）|
   | 更新策略 | 直接修改 | 批量 `Diff` 后更新 |
   | 平台依赖性 | 强（浏览器环境）| 与平台解耦（可渲染到 `Native`、`Canvas`、小程序）|

### 二、虚拟 DOM 的核心工作流程

#### 1. **初始化阶段**

- **模板编译**：构建期（`@vue/compiler-sfc`）把 `.vue` 模板编译成 **渲染函数（render function）**；只有在浏览器里使用完整版构建 + 运行时 `template` 选项时才会即时编译
- **生成虚拟 DOM**：首次渲染时，执行渲染函数生成初始虚拟 `DOM` 树

   ```js
   // 编译后的渲染函数示例（Vue 3 的 render 不再接收 h，需显式引入）
   import { h } from 'vue'

   render() {
     return h('div', { id: 'app' }, this.message)
   }
   ```

#### 2. **更新阶段**

- **数据变更触发**：当响应式数据变化时，重新执行渲染函数生成 **新虚拟 DOM 树**  
- **`Diff` 算法（差异对比）**：对比新旧虚拟 `DOM` 树，算出尽量小的变更集（同层比较、`Key` 匹配等启发式策略，不保证全局最优）
- **批量更新真实 `DOM`**：通过 **patch 函数** 将差异应用到真实 `DOM`，避免频繁重绘/回流  

### 三、`Diff` 算法的核心优化策略

<br/>

`Vue` 的 `Diff` 算法通过以下策略减少计算量，避免把树 `diff` 退化成跨层搜索：

1. **同层级比较**  
   - 仅比较同一层级的节点，不跨层级移动（放弃跨层复用，把朴素树 `diff` 的 `O(n³)` 降为同层线性比较）
2. **Key 的作用**
   - 通过同级唯一的 `key`（且类型相同）匹配节点；匹配成功时复用宿主 `DOM` 元素与组件实例，属性、文本和子节点仍按 `diff` 更新，从而避免整节点销毁/重建

   ```html
   <!-- 列表渲染时推荐使用唯一 Key -->
   <div v-for="item in list" :key="item.id">{{ item.text }}</div>
   ```

3. **首尾快速比对**
   - `Vue 3` 不再沿用 `Vue 2` 的四指针假设比较，而是先同步新旧子节点首、尾相同的节点，再对中间乱序段建索引映射并用最长递增子序列（LIS）最小化移动（`Vue 2` 的算法见后文对比）

### 四、虚拟 DOM 的性能优势与代价

#### **优势**

1. **减少直接 DOM 操作**
  批量合并多次数据变更，避免频繁触发浏览器渲染机制（如 **`100` 次数据变化 → `1` 次 `DOM` 更新**）。
2. **跨平台能力**
  虚拟 `DOM` 抽象了平台差异，使得 `Vue` 可适配不同渲染目标（如 `Web`、`Native`、`Canvas`）。
3. **开发体验优化**
  开发者无需手动优化 `DOM` 操作，专注于数据逻辑。

#### **代价**

1. **内存占用**
   需额外存储虚拟 `DOM` 树，对低性能设备可能产生压力。
2. **初始渲染开销**  
   首次渲染需经过模板编译 → `虚拟 DOM` → `真实 DOM` 的转换流程，比纯字符串拼接稍慢。
3. **极端场景性能瓶颈**  
   超大规模动态列表或高频更新场景（如股票行情），需手动优化（如虚拟滚动）。

### 五、虚拟 DOM 在 Vue 3 中的优化

<br/>

`Vue 3` 对虚拟 `DOM` 进行了多项改进：
1. **静态提升（Static Hoisting）**  
   - 把静态节点/静态 `props` 提取到渲染函数之外，避免重复创建。`Vue 3.5` 起静态 `VNode` 改为缓存在渲染函数的 `_cache` 上，静态 `props` 仍提升到模块作用域：

   ```js
   const _hoisted_1 = { class: 'static' } // 静态 props 提升

   // render 内部（3.5 产物）
   _cache[0] || (_cache[0] = _createElementVNode('span', null, 'Static Content', -1 /* CACHED */))
   ```

2. **Patch Flag 标记**
   - 在虚拟 `DOM` 节点中标记动态属性类型（如 `class`、`style`），`Diff` 时只处理带标记的节点：

   ```js
   { type: 'div', patchFlag: 1 } // 1 表示只有文本内容是动态的
   ```

3. **Block Tree（动态节点收集）**
   - 编译期把带 `PatchFlag` 的动态后代按块收集成 `dynamicChildren`，更新时只遍历这个数组，静态部分整块跳过。

4. **缓存事件处理函数（需开启 `cacheHandlers`）**
   - 编译器选项 `cacheHandlers: true` 时，内联事件处理器会被缓存，避免每次渲染重新创建；该选项默认关闭，`@vitejs/plugin-vue` 也未默认开启。

### 六、虚拟 DOM 应用场景与最佳实践

#### **适用场景**

- 中大型动态应用（频繁数据更新）
- 跨平台开发（如 `uni-app`、`NativeScript-Vue`）
- 需要复杂交互的组件（如表单、拖拽）

#### **规避性能陷阱**

1. **避免滥用大型虚拟 DOM 树**
   - 频繁切换用 `v-show`、初始不渲染用 `v-if`（`v-show` 首次渲染成本更高，且组件会一直保持挂载，不支持 `template`/多根节点）
   - 拆分复杂组件为多个子组件（利用局部更新特性）
2. **合理使用 Key**
   - 列表会重排、过滤，或列表项带有子组件内部状态时，必须用稳定且同级唯一的 `key`（如 `item.id`）；纯静态、不重排的列表用索引作 `key` 也可以

   ```vue
   <!-- 不推荐：列表会重排时用索引作 key -->
   <div v-for="(item, index) in list" :key="index">
   ```

3. **手动优化高频更新**
   - 使用 `v-once` 标记静态内容
   - 动画优先用 `CSS transform`/`opacity`（合成层）或 `requestAnimationFrame`，避免逐帧触发布局

### 总结

<br/>

虚拟 `DOM` 是 `Vue` 渲染管线中的一层抽象，配合响应式调度、编译期优化（`PatchFlag`、`Block Tree`）与 `Diff` 算法，在开发便利性与性能之间取得平衡。理解其工作原理（尤其是 `Key` 机制和 `Diff` 策略）能帮助开发者编写更高效的 `Vue` 代码。对于特殊性能场景，可结合 `Vue` 提供的优化工具（如 `v-memo`、`<KeepAlive>`）或直接操作 `DOM` 进行针对性优化。

## `Vue2` 和 `Vue3` 的 `Diff` 算法区别

`Vue2` 和 `Vue3` 的 `Diff` 算法在核心策略和性能优化上存在显著差异，这些改进使得 `Vue3` 在处理复杂场景时更高效。

### 1. **核心算法策略**

- **Vue2**：采用**双端比较（双指针）算法**，通过头尾四个指针（`oldStart`、`oldEnd`、`newStart`、`newEnd`）比较同层新旧子节点列表，尝试复用节点并减少移动次数。若四端都无法匹配，再线性查找可复用节点，平均 **O(n)**、最坏 **O(n²)**（`O(n³)` 是无 `key` 朴素树 `diff` 的理论值）。
- **Vue3**：先同步处理相同的前/后置节点，再对中间乱序段构建索引映射表，并用 **最长递增子序列（LIS）** 标记不需要移动的节点（源码 `getSequence` 用二分实现），整体 **O(n log n)**，典型场景接近 **O(n)**。

### 2. **静态内容处理**

- **Vue2**：有静态树提升（`staticRenderFns` + `staticRoot`），静态根子树复用克隆节点，`patchVnode` 对静态克隆节点直接早退；但粒度粗，只能提升整棵静态根，且没有动态节点收集。
- **Vue3**：静态节点/静态 `props` 提升到渲染函数外（`3.5` 起静态 `VNode` 缓存到 `_cache`），再配合**块树 Block Tree** 把动态后代收集成 `dynamicChildren`，更新时跳过整块静态内容。

### 3. **动态节点优化**

- **Vue2**：动态节点的更新需逐项比较属性、事件和子节点，即使仅部分内容变化。
- **Vue3**：通过**PatchFlag 标记**动态节点，例如文本变化、属性更新等。`Diff` 时仅检查标记的字段，跳过无关属性的比较。例如，仅文本变化的节点会标记为 `TEXT` 类型，无需遍历属性。

### 4. **数据结构支持**

- **Vue2**：不支持多根节点（`Fragment`），每个组件必须包裹在单一根节点中。
- **Vue3**：原生支持**Fragment**（多根节点）和**Teleport**（把子树渲染到指定容器）。`Diff` 对 `Fragment` 的 `KEYED_FRAGMENT`/`UNKEYED_FRAGMENT` 有专门处理；`Teleport` 只改变挂载容器，不改变 diff 逻辑。

### 5. **列表 Diff 的改进**

- **Vue2**：在处理乱序列表时，可能因频繁移动节点导致性能下降，尤其在无 `key` 时采用就地复用策略，容易造成组件状态错位。
- **Vue3**：结合 `key` 值和**位置映射表**，通过 `LIS` 算法确定最少移动次数。例如，若新列表顺序为 `b, c, a`，`Vue3` 会优先复用旧节点并按需移动，而非全量重建。

### 6. **编译时优化**

- `Vue3` 的编译器在构建阶段分析模板，提取动态部分并生成优化后的虚拟 `DOM` 结构。例如：
  - **缓存事件处理函数**（需开启 `cacheHandlers`），避免重复创建。
  - **静态属性提升**，将不变的属性直接绑定到外层，减少 `Diff` 范围。

### 性能对比

- **基准测试**：官方发布时的口径是“最多约 `2` 倍”，实际提升随场景波动（可参考 `js-framework-benchmark` 自行对比）。
- **场景示例**：动态列表越多、静态内容占比越高，`PatchFlag` 与 `Block Tree` 跳过的比较就越多；节点乱序时 `LIS` 能减少移动次数，但具体幅度取决于列表形态。

### 详细对比分析

<br/>

`Vue` 的 `Diff` 算法是其虚拟 `DOM` 实现的核心，`Vue 3` 在这方面做了显著的优化。下面这个表格汇总了它们在核心机制和优化策略上的主要区别：

| 特性维度 | Vue 2 🟢 | Vue 3 🔵 |
| :--- | :--- | :--- |
| **核心算法** | **双端比较** ：通过四个指针（旧前、旧后、新前、新后）进行比较 | **首尾预同步 + 索引映射 + 最长递增子序列** ：先同步相同的前/后置节点，再用 `LIS` 最小化移动 |
| **优化策略** | **递归比较** ：静态根子树可跳过，但动态节点仍需比较属性与子节点 | **编译时优化** ：在编译阶段标记动态内容，实现**静态提升**、**Patch Flag**、**事件缓存**（需开启 `cacheHandlers`）等 |
| **PatchFlag** | 无  | **有** ：在虚拟`DOM`节点上标记动态绑定的类型，实现**精准定点更新** |
| **静态提升** | **有**（仅整棵静态根，`staticRenderFns`） | **有** ：节点级提升 + 静态 `props` 提升，**只创建一次，多次复用** |
| **事件缓存** | 无  | **有** ：缓存不会变化的事件处理器，避免不必要的更新检查 |
| **Block Tree** | 无 | **有** ：将动态节点组织为树结构，减少比较范围  |
| **Fragment支持** | 不支持（单根节点） | **支持**（多根节点），减少不必要的包装元素 |

### 🔎 核心算法原理与差异

<br/>

**`Vue 2` 的双端 `Diff` 算法** 像是从列表的**两端向中间**进行比对 。它设置了四个指针（旧前、旧后、新前、新后），通过四种假设性的对比（如旧前对新前、旧后对新后等）来尝试查找可复用的节点 。这种方式在常见的操作，比如**头尾部的增删**中，表现不错。但它的核心局限在于，静态优化只覆盖整棵静态根子树，混合了动态内容的节点仍需逐层比较属性和子节点，也没有动态节点收集机制。

**`Vue 3` 的增强 `Diff` 算法** 则更加智能化，它结合了编译时优化和更高效的运行时算法：

1. **Patch Flag：精准的更新提示**<br/>
    这是 `Vue 3` 的一项关键优化。在编译阶段，`Vue 3` 会分析模板，并在包含**动态绑定**的虚拟 `DOM` 节点上打上一个名为 `PatchFlag` 的数字标记 。这个标记指明了这个节点具体哪些内容是动态的，比如是文本、`class` 还是`props`。这样，在后续的 `Diff` 过程中，算法可以**直接跳过那些完全没有标记的静态节点**，只关注这些带有标记的动态节点，并且只更新标记所对应的特定内容 。

2. **最长递增子序列：最小化节点移动**<br/>
    在处理列表更新，特别是节点顺序发生变化时，`Vue 3` 会使用 **"最长递增子序列"** 算法来寻找新旧子节点列表中**相对位置没有发生变化的最长节点序列** 。找到这个序列后，`Vue 3` 就知道了哪些节点是稳定不需要移动的，然后只会去移动那些**不在这个序列中的、真正需要移动的节点** 。这极大地减少了 `DOM` 移动操作次数。在列表乱序或完全反转等场景下，`Vue 3` 移动节点的次数少于 `Vue 2`（`js-framework-benchmark` 中可观察到差异），但实际表现仍受列表规模与 `DOM` 结构影响。

### 💎 性能影响与升级价值

<br/>

`Vue 3` 在 `Diff` 算法上的这一系列改进，使得它在**处理大型应用或频繁更新的列表时，通常比 `Vue 2` 更省比较与 `DOM` 操作**。这主要得益于编译期的动态标记与 `Block Tree` 跳过了大量静态内容，以及 `LIS` 减少了节点移动。

## Vue 中父子组件的生命周期执行顺序

在 `Vue2` 和 `Vue3` 中，父子组件的生命周期执行顺序基本一致，主要区别在于钩子命名与书写方式（组合式 API 用 `onXxx` 注册，初始化逻辑放在 `setup()`）。

### **`Vue2` 生命周期执行顺序**

1. **加载阶段**  
   - 父组件：`beforeCreate` → `created` → `beforeMount`  
   - 子组件：`beforeCreate` → `created` → `beforeMount` → `mounted`  
   - 父组件：`mounted`  

2. **更新阶段**（父组件数据变化触发子组件更新时）  
   - 父组件：`beforeUpdate`  
   - 子组件：`beforeUpdate` → `updated`  
   - 父组件：`updated`  

3. **卸载阶段**  
   - 父组件：`beforeDestroy`  
   - 子组件：`beforeDestroy` → `destroyed`  
   - 父组件：`destroyed`  

### **Vue3 生命周期执行顺序（组合式 API）**

1. **加载阶段**  
   - 父组件：`setup()` → `onBeforeMount`
   - 子组件：`setup()` → `onBeforeMount` → `onMounted`
   - 父组件：`onMounted`

   *（注意：组合式 API 没有 `onBeforeCreate`/`onCreated`，初始化逻辑直接写在 `setup()` 中；`setup()` 比 `beforeCreate` 更早执行，所有 `onXxx` 钩子都需在 `setup()` 同步阶段注册）*

2. **更新阶段**  
   - 父组件：`onBeforeUpdate`
   - 子组件：`onBeforeUpdate` → `onUpdated`
   - 父组件：`onUpdated`

3. **卸载阶段**  
   - 父组件：`onBeforeUnmount`
   - 子组件：`onBeforeUnmount` → `onUnmounted`
   - 父组件：`onUnmounted`

（更新阶段的顺序以父组件数据变化并传入子组件为前提；子组件自身数据变化时，只触发该子组件的 `onBeforeUpdate` → `onUpdated`。）

### **关键区别**

1. **钩子名称变化**  
   - `Vue2` 的 `beforeDestroy` 和 `destroyed` 在 `Vue3` 中对应 `onBeforeUnmount` 和 `onUnmounted`（Options API 下为 `beforeUnmount`/`unmounted`，旧名在 `Vue3` 中不再生效）。

2. **Composition API 的影响**  
   - 组合式 API 没有 `beforeCreate`/`created` 的对应钩子，初始化逻辑放在 `setup()` 中；`setup()` 比 `beforeCreate` 更早执行，但不影响父子组件的执行顺序逻辑。

### **总结**

- **挂载顺序**：父组件初始化 → 子组件挂载 → 父组件完成挂载。  
- **更新顺序**：父组件触发更新 → 子组件更新 → 父组件完成更新。  
- **卸载顺序**：父组件开始卸载 → 子组件卸载 → 父组件完成卸载。  

`Vue2` 和 `Vue3` 的生命周期顺序一致，差异主要在钩子命名与书写方式（组合式 API 用 `onXxx` 注册，初始化逻辑放在 `setup()`），核心调度逻辑没有变化。

## `effectScope`、`onScopeDispose` 与 `onUnmounted`：作用域与清理对比

`onScopeDispose`、`effectScope` 和 `onUnmounted` 经常被放在一起讨论，但它们并不在同一层：`effectScope` 负责**创建和管理一组响应式副作用的作用域**，`onScopeDispose` 在**作用域停止**时执行清理，`onUnmounted` 则是**组件实例卸载后**触发的生命周期钩子。理解三者的关键是：**每个组件实例内部都有一个独立的 `EffectScope`，`setup()` 就在这个作用域中执行**。

### 各自定位

| API | 绑定对象 | 触发时机 | 组件外可用 | 典型用途 |
| --- | --- | --- | --- | --- |
| `onUnmounted()` | 组件实例 | 组件实例卸载完成后（子组件已卸载、相关响应式副作用已停止） | ❌ 仅 `setup()` 同步阶段 | 清理组件内的定时器、事件监听、连接等 |
| `onBeforeUnmount()` | 组件实例 | 组件即将卸载，实例仍完全可用 | ❌ 仅 `setup()` 同步阶段 | 需要访问 `DOM` / 实例 / 仍在运行的 watcher 的收尾，如释放层级、恢复滚动位置 |
| `onScopeDispose()` | 当前活跃的 `EffectScope` | 所属作用域停止时；组件内位于 `onBeforeUnmount` 之后、`onUnmounted` 之前 | ✅ 只要有活跃 `scope`（`setup`、`effectScope().run()`、Pinia store 等） | 编写与组件解耦的通用 composable |
| `effectScope()` | 创建并返回作用域 | 调用 `scope.stop()` 时统一停止内部 `effects` 与清理回调 | ✅ 任意位置 | 手动管理一组 `watch` / `watchEffect` / `computed` 的生命周期 |
| `getCurrentScope()` | 读取当前活跃 `scope` | 立即返回 | ✅ | 判断当前是否处于作用域内，或编写兼容组件内外的逻辑 |

> 一句话记忆：`effectScope` 是「作用域」，`onScopeDispose` 是「作用域的卸载钩子」，`onUnmounted` 是「组件的卸载钩子」。组件内两者都能用，组件外只能用与 `scope` 相关的 API。

### 组件卸载时的真实执行顺序

每个组件实例在创建时都会建立一个独立的 `EffectScope`（`detached`），`setup()` 执行期间它就是当前活跃作用域，因此在 `setup()` 中同步创建的 `computed`、`watch`、`watchEffect` 都会被它自动收集，并在组件卸载时统一停止。

组件卸载时的实际顺序（Vue 3.5 源码 `unmountComponent`）：

1. 执行 `onBeforeUnmount` 钩子
2. 调用 `instance.scope.stop()`
   - 停止 `scope` 内注册的响应式副作用（`watch` / `watchEffect` 等）
   - 执行 `onScopeDispose` 注册的回调
   - 停止挂载在该 `scope` 下的子 `scope`（非 `detached` 的嵌套 `effectScope()`）
3. 卸载子组件、移除 `DOM` 节点
4. 执行 `onUnmounted` 钩子（通过 `post` 渲染队列执行，因此晚于 `DOM` 更新）

```text
onBeforeUnmount → scope.stop()（停止 effects → onScopeDispose）→ 卸载 DOM / 子组件 → onUnmounted
```

由此可以推出两点：

- 在组件内使用 `onScopeDispose`，清理回调会比 `onUnmounted` 更早执行，且此时组件相关的 `watcher` 已经停止；
- `onUnmounted` 执行时，组件及其子组件都已完成卸载，所有响应式副作用也已停止。

### `effectScope()` 基本用法

```js
import { effectScope, onScopeDispose, ref, watch } from 'vue'

const count = ref(0)
const scope = effectScope()

scope.run(() => {
  watch(count, (value) => console.log('count:', value), { flush: 'sync' })
  onScopeDispose(() => console.log('scope disposed'))
})

count.value++ // count: 1
scope.stop()  // scope disposed
count.value++ // 不再触发 watch
```

需要注意的语义：

- **同步捕获**：只有 `scope.run()` 回调**同步执行期间**创建的副作用会被收集。在回调里 `await` 之后或 `setTimeout` / 事件回调中再创建的 `watch`，不属于这个 `scope`，需手动停止或重新放进 `run()`。
- **嵌套与级联**：在当前 `scope` 内调用 `effectScope()`（不传 `detached`）会挂到父 `scope` 下，父级 `stop()` 时级联停止；传 `true` 创建 `detached` `scope`，不随父级停止，必须手动 `stop()`。
- **组件内的 scope**：在 `setup()` 内调用 `effectScope()` 会挂到组件实例的 `scope` 下，组件卸载时自动停止；若传 `true`，组件卸载不会自动清理，容易泄漏。
- **`onScopeDispose` 注册约束**：必须在活跃 `scope` 内**同步**调用。找不到活跃 `scope` 时，开发环境会输出警告「`onScopeDispose() is called when there is no active effect scope to be associated with.`」，且回调不会被注册；Vue 3.5+ 可通过第二个参数 `failSilently: true` 关闭该警告。
- **回调执行上下文**：组件卸载触发 `onScopeDispose` 时，`getCurrentInstance()` 为 `null`，不要依赖组件实例或 `this`；需要组件实例 / `DOM` 的收尾请用 `onBeforeUnmount`。

### 组件外也能工作的 Composable

`onScopeDispose` 相对 `onUnmounted` 的独有价值，是让 composable 不绑定组件实例：

```js
// useEventListener.js
import { onScopeDispose } from 'vue'

export function useEventListener(target, type, handler, options) {
  target.addEventListener(type, handler, options)

  onScopeDispose(() => {
    target.removeEventListener(type, handler, options)
  })
}
```

- 在 `<script setup>` 中调用：注册到组件实例的 `scope`，组件卸载时自动清理；
- 在 `effectScope().run()` 或 `Pinia store` 等独立 `scope` 中调用：随 `scope.stop()` 清理，不需要组件存在；
- 如果直接用 `onUnmounted` 实现，在组件外调用会警告，且清理永远不会注册。

如果一个 `composable` 既想在组件内工作、又想在组件外使用，其注册逻辑也不能依赖 `onMounted` / `onBeforeUnmount` 这类生命周期钩子；只在组件内使用的 `composable`，直接用 `onUnmounted` 语义更清晰。

```js
import { effectScope } from 'vue'

const scope = effectScope()
scope.run(() => {
  useEventListener(window, 'resize', onResize)
})

// 不再需要时一次性清理监听与 scope 内所有副作用
scope.stop()
```

> Pinia 的 store 同样把订阅和副作用放在自己的 `effectScope` 里，`store.$dispose()` 会调用 `scope.stop()`，详见 [No.5 的 Pinia 原理部分](/vue3/notes/No.5#实现原理-状态是怎么被追踪的)。

### 容易混淆的相关清理 API

在「清理」这个主题下，还有几个经常一起出现的 API：

| API | 清理对象 | 触发时机 | 使用建议 |
| --- | --- | --- | --- |
| `onScopeDispose` | 整个 `effect` `scope` | `scope` 停止时 | 通用 `composable` / 手动 `scope` 的收尾 |
| `onBeforeUnmount` / `onUnmounted` | 组件实例 | 组件卸载前后 | 组件自身的定时器、事件监听、连接等 |
| `watch` 回调的第三个参数 `onCleanup`（`watchEffect` 为回调第一个参数） | 当前 `watcher` 回调内的副作用 | 下一次回调执行前 / `watcher` 停止时 | 取消过期请求、撤销上一次临时副作用 |
| `onWatcherCleanup()`（3.5+） | 当前 `watcher` 回调内的副作用 | 同上 | 只能写在 `watcher` 回调同步阶段（`watch` 回调 / `watchEffect` 函数体内），不能放在 `await` 之后 |
| `watch` / `watchEffect` 返回的停止函数 | 单个 `watcher` | 手动调用 | 异步创建的 `watcher` 或提前停止时使用 |
| `onActivated` / `onDeactivated` | `<KeepAlive>` 缓存组件 | 组件被插入 / 移出 `DOM`（失活 ≠ 卸载） | 失活时暂停计时器、轮询等，激活时恢复 |

区分要点：

- **scope 级清理**（`onScopeDispose` / `onUnmounted`）处理的是「这个作用域 / 组件生命周期结束时一次性清理外部资源」；
- **watcher 级清理**（`onCleanup` / `onWatcherCleanup`）处理的是「每次重新执行前清理上一次的副作用」，同一个 `watcher` 会触发多次；
- 在 `setup()` 中**同步**创建的 `watch` / `watchEffect` / `computed` 会自动绑定组件 `scope` 并在卸载时停止，不需要再手写 `onScopeDispose`；异步（`setTimeout`、`await` 之后）创建的 `watcher` 不会被自动收集，需要手动 `stop()`；
- `<KeepAlive>` 下组件失活时不会触发 `onUnmounted`、`onScopeDispose`，缓存被真正卸载时才触发。

### 选型建议与常见坑

**选型建议**

1. 清理组件自身与 `DOM`、定时器、订阅相关的东西 → `onUnmounted`；
2. 必须保证执行时组件实例和 `watcher` 还活着（释放层级、事件解绑依赖 `ref` 等）→ `onBeforeUnmount`；
3. 编写通用 `composable`、或逻辑运行在 `effectScope` / `Pinia store` 等非组件环境 → `onScopeDispose`，必要时用 `getCurrentScope()` 判断；
4. 手动管理一组响应式副作用 → `effectScope().run()` + `scope.stop()`，或直接保存 `watch` 返回的停止函数；
5. 只是取消上一次请求 / 清理上一次回调产生的副作用 → `onCleanup` / `onWatcherCleanup`，不要用 `onUnmounted` 代替。

**常见坑**

- **生命周期钩子与 `onScopeDispose` 都必须同步注册**：写在 `await` 之后或异步回调里，会拿不到当前实例 / `scope`。官方对生命周期钩子的要求是「在 `setup()` 阶段同步调用」。
- **`onScopeDispose` 的回调里没有组件实例**：`getCurrentInstance()` 返回 `null`，依赖实例的清理逻辑会静默失效。
- **`failSilently` 不是修复手段**：`onScopeDispose(fn, true)`（3.5+）只是去掉无 `scope` 时的警告，回调仍然不会被注册；若需兼容 3.4 及以下，不要传第二个参数。
- **`detached` scope 不会自动停止**：在组件内用 `effectScope(true)` 创建的 `scope` 需自己 `stop()`，否则组件卸载后副作用仍在运行。
- **`onUnmounted` 在 SSR 中不会调用**：它只发生在客户端卸载阶段。

### 小结

`onUnmounted` 绑定组件实例，只在组件卸载后触发；`onScopeDispose` 绑定 `effect scope`，只要 `scope` 停止就触发，因此能脱离组件复用。两者在组件内的执行顺序是 `onBeforeUnmount` → `onScopeDispose` → `onUnmounted`；通用 `composable` 用 `onScopeDispose`，组件自身清理用 `onUnmounted` / `onBeforeUnmount`，只为「用个更新的 API」而替换属于纯改名。

### 参考

- [`effectScope()`](https://cn.vuejs.org/api/reactivity-advanced.html#effectscope)
- [`getCurrentScope()`](https://cn.vuejs.org/api/reactivity-advanced.html#getcurrentscope)
- [`onScopeDispose()`](https://cn.vuejs.org/api/reactivity-advanced.html#onscopedispose)
- [组合式 API：生命周期钩子](https://cn.vuejs.org/api/composition-api-lifecycle.html)
- [侦听器 · 副作用清理](https://cn.vuejs.org/guide/essentials/watchers.html#side-effect-cleanup)
- [RFC：Reactivity Effect Scope](https://github.com/vuejs/rfcs/blob/master/active-rfcs/0041-reactivity-effect-scope.md)
