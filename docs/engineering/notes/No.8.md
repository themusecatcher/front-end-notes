# Note 8

## `import()` 动态导入与代码分割

代码分割只发生在动态导入上，两者的区别与典型写法放在一张表里：

| 维度 / 场景 | 静态 `import`（静态导入） | 动态 `import()`（动态导入） |
| :--- | :--- | :--- |
| **语法** | 顶层声明，路径必须是字符串字面量 | 表达式，可在任意位置，路径可为变量 |
| **加载时机** | 依赖图构建期确定，被导入模块先于导入者执行 | 运行到该行时才异步加载并执行 |
| **打包结果** | 并入当前 `chunk`，参与 `tree-shaking` | 代码分割点，产出独立 `chunk`，运行时按需下载 |
| **失败处理** | 加载失败即整个模块图失败 | 返回 `rejected` 的 `Promise`，可 `catch` |
| **Vite 开发期** | `transform` 改写成 `URL`，浏览器直接加载 | 执行到时才发请求，没有 `chunk` 概念 |
| **首屏必需**（入口、`vue`） | `import { createApp } from 'vue'` | 一般不用，反而多一次请求与等待 |
| **路由 / 组件懒加载** | `import Home from './views/Home.vue'` | `const Home = () => import('./views/Home.vue')` |
| **条件或事件触发才加载** | 无法用条件包裹，只能写顶层 | `if (isAdmin) await import('./admin.js')` |
| **大体积低频库**（如 `xlsx`） | `import * as XLSX from 'xlsx'` | `const XLSX = await import('xlsx')` |
| **拆循环依赖** | `import { b } from './b.js'` | `const { b } = await import('./b.js')` |

在 `Webpack` 和 `Vite` 中，`import()` 动态导入是实现代码分割的关键。为了让你快速了解它们的异同，下面这个表格汇总了核心信息：

| 特性 | `Webpack` | `Vite` |
| :--- | :--- | :--- |
| **实现原理** | 通过打包工具在构建时分析并拆分 | 开发阶段依赖**浏览器原生ES模块**，生产阶段使用 **Rolldown** 打包（`Vite 8` 起；`Vite 7` 及以前为 **Rollup**） |
| **分割方式** | 1. 动态 `import()` 语法<br>2. 配置 `optimization.splitChunks`<br>3. 多入口点 | 1. 动态 `import()` 语法<br>2. **自定义依赖拆分** (`vendor chunk`)<br>3. 多入口点 (`MPA`) |
| **输出结果** | 生成独立的 `.js` `chunk` 文件，可通过魔法注释(`/* webpackChunkName: "my-chunk" */`)命名 | 生成独立的 `.js` `chunk` 文件，遵循 `ES` 模块标准 |
| **优势** | 生态成熟，插件丰富，配置灵活度高 | **开发环境无需打包**，依赖原生`ESM`，加载速度快 |

### 🔧 Webpack 的代码分割机制

<br/>

`Webpack` 主要通过以下方式实现代码分割：

1. **动态导入**：在代码中使用 `import()` 语法，`Webpack` 会自动将被导入的模块分割成单独的 `chunk`。

    ```js
    // 当需要时再加载这个模块
    document.getElementById('btn').addEventListener('click', async () => {
      const module = await import(/* webpackChunkName: "my-chunk" */ './module.js')
      module.doSomething()
    })
    ```

    可以使用 `/* webpackChunkName: "name" */` 魔法注释为分割后的 `chunk` 指定名称。

2. **配置 SplitChunksPlugin**：通过 `optimization.splitChunks` 配置，`Webpack` 可以自动提取公共依赖或按策略拆分代码。

    ```js
    module.exports = {
      optimization: {
        splitChunks: {
          chunks: 'all'
        }
      }
    }
    ```

#### 🔧 核心机制与配置

- 触发分割与生成 `Chunk`：`Webpack` 在编译阶段遇到 `import()` 语法时，会将其识别为一个代码分割点。被 `import()` 引用的模块及其依赖（除非已被主入口或其他 `chunk` 引用）会被提取出来，单独打包成一个新的 `JavaScript` 文件（即 `chunk`）。这避免了该模块的代码被打包进主入口文件（如 `app.js`），从而减小了初始加载体积。
- `Chunk` 命名与魔法注释：默认情况下，这些动态导入产生的 `chunk` 文件会按数字序号命名（例如 `0.js`, `1.js`）。为了便于识别和管理，你可以使用 `Webpack` 特有的魔法注释 `/* webpackChunkName: "your-chunk-name" */` 来自定义 `chunk` 的名称。

  ```js
  // 使用 webpackChunkName 注释给分割出的文件命名[citation:9]
  import(/* webpackChunkName: "my-special-chunk" */ './modules/someSpecialModule.js')
    .then(module => {
      // 使用模块
    })
  ```

  在 `Vue` 项目中，这常用于将多个相关组件打包到同一个 `chunk` 中

  ```js
  // 把组件按组分块：'group-foo' chunk 将包含 Foo, Bar, Baz 组件[citation:10]
  const Foo = () => import(/* webpackChunkName: "group-foo" */ './Foo.vue')
  const Bar = () => import(/* webpackChunkName: "group-foo" */ './Bar.vue')
  const Baz = () => import(/* webpackChunkName: "group-foo" */ './Baz.vue')
  ```

- 运行时加载：打包完成后，在浏览器中运行应用时，当 `JavaScript` 执行到 `import()` 语句，`Webpack` 的运行时会动态地创建一个 `<script>` 标签，向服务器请求对应的 `chunk` 文件。`import()` 函数返回一个 `Promise`，在 `chunk` 文件加载并执行成功后，这个 `Promise` 会 `resolve` 并返回被导入模块的导出内容。

#### ⚙️ Webpack 配置优化

- 使用 `SplitChunksPlugin`：除了动态导入，`Webpack` 的 `optimization.splitChunks` 配置（内置了 `SplitChunksPlugin`）用于提取多个 `chunk` 之间的公共依赖或第三方库到独立的 `chunk`，避免代码重复。
  
  ```js
  // vue.config.js 或 webpack.config.js
  module.exports = {
    configureWebpack: {
      optimization: {
        splitChunks: {
          chunks: 'all', // 对所有类型的 chunk 进行优化[citation:1]
          cacheGroups: {
            vendors: {
              test: /[\\/]node_modules[\\/]/, // 将 node_modules 中的第三方库提取到 vendors chunk[citation:7]
              name: 'vendors',
              chunks: 'all',
            },
            commons: {
              name: 'commons',
              minChunks: 2, // 被至少两个 chunk 引用的模块才会被提取
              priority: 20,
            }
          }
        }
      }
    }
  }
  ```

### ⚡ Vite 的代码分割机制

<br/>

`Vite` 在处理代码分割时，开发环境和生产环境有所不同：

1. **开发环境**：`Vite` 的开发服务器直接利用**浏览器对 ES 模块的原生支持**，不对代码进行打包。当遇到 `import()` 语句时，浏览器会直接按需请求对应的模块文件，`Vite` 服务器则会按需转换（`transform`），实现了真正的按需加载。<br/>
  「转换」指 `Vite` 插件管线里「读入源码 → 输出浏览器可执行代码」的整条处理链，钩子名就叫 `transform`；`compile`（编译）只是其中做语言翻译的一步。它实际做的事情有：
    * **语言编译**：`TS` / `JSX` 由 `Oxc`（`Vite 8` 起；此前为 `esbuild`）剥掉类型生成 `JS`；`.vue` 由 `@vitejs/plugin-vue` 拆成渲染函数 + `JS` + `CSS`（`<style>` 另外发一个 `?vue&type=style` 子请求）；`SCSS` / `Less` 编译成 `CSS`，还能接 `PostCSS` 等插件。
    * **模块改写**：把 `import` / `import()` 的说明符解析成真实 `URL`——裸导入指向预构建产物（如 `/node_modules/.vite/deps/vue.js?v=xxx`），相对路径补上解析后的查询串；`?url`、`?raw` 这类资源导入也在这里变成 `JS` 导出。
    * **环境与热更新注入**：替换 `process.env.NODE_ENV`、`import.meta.env.*` 等环境变量；模块里一旦出现 `import.meta.hot`，就注入热更新用的 `import.meta.hot` 上下文，代码才能声明自己是热替换边界（`accept`），让更新止步于该模块而不是整页刷新。
    * **明确不做**：不校验类型（`TS` 只转译）、不做打包、不重复处理已预构建的依赖；结果按模块缓存，重复请求命中 `ETag` 时直接回 `304`。
2. **生产环境**：`Vite` 使用 **Rolldown**（`Rust` 编写，`Vite 8` 起）进行构建打包；`Vite 7` 及以前使用 **Rollup**（`TypeScript` 编写）。两者都兼容动态导入语法，会自动将动态 `import()` 语句识别为代码分割点，并将这些异步模块及其依赖打包成独立的 `chunk` 文件（如 `About.[hash].js`）。<br/>
  `Vite` 默认还提供了开箱即用的优化：
    * **自定义拆包策略**：`Vite 8` 起通过 `build.rolldownOptions.output.codeSplitting.groups` 声明分块组；`Vite 7` 及以前使用 `build.rollupOptions.output.manualChunks`（该选项在 `Vite 8` 中函数形式已废弃、对象形式已移除）。例如：将第三方库（来自 `node_modules`）打包到一个单独的 `vendor` `chunk` 中，以提高浏览器缓存利用率。

#### ⚙️ 手动配置与优化代码分割

<br/>

虽然 `Vite` 提供了开箱即用的代码分割，但你也可以通过配置实现更精细化的控制。下面按版本给出写法，`Vite 8` 起旧的 `build.rollupOptions` 仍可用（自动转换为 `build.rolldownOptions`，但会给出废弃警告）。

1. `Vite 8` 起：用 `codeSplitting.groups` 声明分块组<br/>
  `Rolldown` 不再推荐回调式的 `manualChunks`，改为声明式的分块组：每组用 `test` 匹配模块、`name` 指定 `chunk` 名，还可用 `priority`、`minSize`、`maxSize` 控制合并与拆分，比 `manualChunks` 更接近 `webpack` 的 `splitChunks`。

  ```js
  // vite.config.js
  import { defineConfig } from 'vite'

  export default defineConfig({
    build: {
      rolldownOptions: {
        output: {
          codeSplitting: {
            groups: [
              // 将大体积的依赖拆分成独立的 chunk
              { name: 'lodash', test: /node_modules[\\/]lodash/ },
              { name: 'element-plus', test: /node_modules[\\/]element-plus/ },
              // 其他依赖归到 vendor 块
              { name: 'vendor', test: /node_modules/ }
            ]
          }
        }
      }
    }
  })
  ```

  > 使用 `codeSplitting` 时 `Rolldown` 会额外生成 `runtime.js`，保证运行时代码先于其他 `chunk` 执行，避免分块后循环引用导致的执行顺序错误。

2. `Vite 7` 及以前：用 `manualChunks` 函数形式<br/>
  通过 `build.rollupOptions.output.manualChunks`，你可以手动将特定的第三方库拆分到独立的`chunk`中。这有助于更好地利用浏览器缓存。

  ```js
  // vite.config.js
  import { defineConfig } from 'vite'

  export default defineConfig({
    build: {
      rollupOptions: {
        output: {
          // 使用函数形式进行手动分块
          manualChunks(id) {
            if (id.includes('node_modules')) {
              // 将大体积的依赖拆分成独立的 chunk
              if (id.includes('lodash')) {
                return 'lodash'
              }
              if (id.includes('element-plus')) {
                return 'element-plus'
              }
              // 其他依赖归到 vendor 块
              return 'vendor'
            }
          }
        }
      }
    }
  })
  ```

3. `Vite 7` 及以前：用 `manualChunks` 对象形式<br/>
  对于明确的库，对象形式更直观（`Vite 8` 已移除该形式，需改用上面的 `codeSplitting.groups`）。

  ```js
  // vite.config.js
  import { defineConfig } from 'vite'

  export default defineConfig({
    build: {
      rollupOptions: {
        output: {
          manualChunks: {
            // 将 React 相关库打包到单独的 chunk 中
            'react-vendor': ['react', 'react-dom'],
            // 将 Lodash 库的代码单独打包
            'lodash': ['lodash-es'],
            // 将组件库的代码打包
            'library': ['antd']
          }
        }
      }
    }
  })
  ```

#### 🚀 Vite 配置优化建议

1. **优化依赖预构建**：对于某些未能被 `Vite` 自动识别的依赖，你可以使用 `optimizeDeps.include` 强制其预构建。
  ```js
  // vite.config.js
  export default defineConfig({
    optimizeDeps: {
      include: ['lodash-es', 'your-library'], // 显式包含需要预构建的依赖
      exclude: ['old-library'], // 排除不需要预构建的库[citation:2]
    }
  })
  ```

2. **构建过程与输出优化**
    * **代码分割与手动分块**：用 `codeSplitting.groups`（`Vite 8` 起）或 `manualChunks`（`Vite 7` 及以前）把大体积依赖拆出去，避免单个 `vendor` 块过大，具体写法见上文「手动配置与优化代码分割」。

    * **使用 `Oxc` 压缩**：`Oxc` 是 `Rust` 写的 `JS` / `TS` 工具链（解析 + 转换 + 压缩，不负责打包），`Vite 8` 用它接替 `esbuild` 的转换与压缩职责；`Vite 7` 及以前默认使用 `esbuild`（`Go`），两者都比 `terser` 快很多；`minify: 'esbuild'` 在 `Vite 8` 中已废弃，且需自行安装 `esbuild`。

      ```js
      export default defineConfig({
        build: {
          minify: 'oxc' // Vite 8 默认值，通常无需设置；Vite 7 及以前为 'esbuild'
        }
      })
      ```

    * **移除调试代码**：`console` / `debugger` 在转换或压缩阶段删除，注释在压缩时通常已被去掉。按版本给两种原生写法，需要更细粒度控制时再用 `terser`：

      `Vite 8`（`Oxc` 压缩器，压缩选项走 `Rolldown` 的输出配置）：

      ```js
      export default defineConfig({
        build: {
          rolldownOptions: {
            output: {
              minify: {
                compress: {
                  dropConsole: true, // 等价于 terser 的 drop_console
                  dropDebugger: true
                }
              }
            }
          }
        }
      })
      ```

      `Vite 7` 及以前（`esbuild` 在转换阶段直接删除）：

      ```js
      export default defineConfig({
        esbuild: {
          drop: ['console', 'debugger']
        }
      })
      ```

      需要只删部分调用（如保留 `console.error`）、或用 `pure_funcs` 精细处理时，改用 `terser`（`Vite 8` 仍支持，需自行安装 `terser`）：

      ```js
      export default defineConfig({
        build: {
          minify: 'terser',
          terserOptions: {
            compress: {
              drop_console: true,
              drop_debugger: true
            },
            format: {
              comments: false // 删除注释
            }
          }
        }
      })
      ```

      > 注意：`dropConsole` / `drop_console` 会把整个调用连同实参一起删除，实参里的副作用也会丢；另外 `console` 打印的对象会被 DevTools 持有引用——只有控制台打开时才会引发内存泄漏，这也是生产环境不保留 `console` 的原因之一。

    * **资源内联与压缩**：构建时由 `Vite` 把小于 `assetsInlineLimit`（默认 `4KB`）的资源转成 `data:` URI 内联进 `CSS` / `JS`，省掉一次 `HTTP` 请求；再用 `vite-plugin-compression` 生成 `Gzip` 或 `Brotli` 压缩文件。

3. **开发阶段优化**
    * **精简插件**：仅在必要时使用插件，并确保插件是高效的。避免多个插件做同一件事。
    * **避免桶文件 (Barrel Files)**：直接导入模块的具体路径（如 `import { slash } from './utils/slash.js'`），而非通过索引文件（如 `import { slash } from './utils'`），以减少不必要的文件加载和编译，提升页面加载速度。
    * **预热常用文件**：对于转换时间较长的文件或者预计某些文件将被短时间内请求，使用 `server.warmup` 选项提前转换和缓存它们，可以在服务器启动时提高初始页面加载速度，并防止转换瀑布——它启动后在后台用与真实请求相同的转换管线把这些文件预跑一遍，因此只对首次加载有效，文件改动后仍要重新转换。

    ```js
    // vite.config.js
    export default defineConfig({
      server: {
         warmup: {
          clientFiles: ['./src/components/*.vue', './src/utils/big-utils.js'], // 仅在客户端使用的文件
          ssrFiles: ['./src/server/modules/*.js'] // 仅在服务端渲染中使用的文件
        }
      }
    })
    ```

4. **使用构建分析工具**：使用 `rollup-plugin-visualizer` 分析构建产物，识别体积过大的模块并针对性优化。它是 `Rollup` 插件，但官方同时支持 `Vite` 与 `Rolldown`，`Vite 7` / `Vite 8` 都能用；`Vite 8` 需插件 `7.1` 及以上（旧版本的类型从 `rollup` 导入，而 `Vite 8` 不再附带 `rollup`，`TS` 配置会直接报错）。

    ```js
    import { defineConfig } from 'vite'
    import { visualizer } from 'rollup-plugin-visualizer'

    export default defineConfig({
      plugins: [
        // ... 其他插件
        visualizer({
          filename: 'stats.html', // 类型 string 默认 stats.html
          open: true, // 自动打开分析页面
          template: 'treemap', // 类型 string 默认 treemap，可选：'sunburst', 'treemap', 'network', 'raw-data', 'list'
          gzipSize: true,
          brotliSize: true
        })
      ]
    })
    ```

### 💡 实践建议

- **路由级分割**：对于单页面应用（`SPA`），结合 `import()` 和路由配置（如 `Vue Router` 的 `() => import('./MyComponent.vue')` 或 `React.lazy`）实现路由级别的分割，能显著提升首屏加载速度。
- **避免过度分割**：虽然代码分割能优化加载性能，但也要避免产生过多的小文件，因为大量的 `HTTP` 请求也可能带来性能开销。

### 🔍 Vite 与 Webpack 的主要区别

| 特性对比 | Vite | Webpack (开发模式) |
| :---------- | :---------- | :------- |
| **开发服务器启动** | **无需打包**，利用浏览器原生 `ESM`，按需转换编译（`transform`） | 需预先打包所有模块，项目大时慢 |
| **热更新 (HMR)**  | **更迅速**，仅编译修改文件 | 需重新构建相关依赖链，反应速度慢 |
| **生产构建**     | 使用 **Rolldown**（`Vite 8` 起；`Vite 7` 及以前为 **Rollup**），输出高度优化代码 | 使用自身打包机制 |
| **处理 Vue 单文件** | 深度集成，通过 `@vitejs/plugin-vue` 按需编译 | 依赖 `vue-loader` |
| **TypeScript**   | 默认支持 **`.ts` 文件转译** (仅转译，不校验) | 需额外配置 `ts-loader` 等 |

### 💎 总结

<br/>

`Webpack` 和 `Vite` 都通过 `import()` 实现了强大的代码分割能力，但它们的底层哲学不同。`Webpack` 功能全面且高度可配置，`Vite` 则利用原生 `ESM` 在开发阶段提供了更快的速度和更简洁的体验。你可以根据项目的具体需求和团队的技术栈来选择合适的工具。

## [Vite 默认将小资源自动转 Base64 减少请求](https://cn.vitejs.dev/config/build-options#build-assetsinlinelimit)

`Vite` 默认会将项目中较小的静态资源（如图片、字体等）自动转换为 `Base64` 格式内联到代码中，目的是减少不必要的 `HTTP` 请求，优化应用性能。这个行为在开发和生产构建环境中都可能发生。

### ⚙️ 核心机制与配置

<br/>

`Vite` 实现此功能的核心是 `assetsInlineLimit` 选项。

| 配置场景 | 处理方式 | 说明 |
| :--- | :--- | :--- |
| **使用默认值** | 小于 **4KB** 的资源自动内联为 `Base64`。 | 这是 `Vite` 的初始配置，无需额外设置。 |
| **自定义阈值** | 在 `vite.config.js` 中调整 `build.assetsInlineLimit` 的值。 | 设置为 `0` 可**完全禁用**资源内联。 |
| **开发环境的内联行为** | 开发环境由 `dev server` 直接把资源以 `URL` 形式提供，不做 `base64` 内联；`assetsInlineLimit` 主要作用于生产构建。 | 开发与生产的资源处理路径不同。 |

### 📝 实用建议与注意事项

- **权衡内联利弊**：虽然内联小资源可以减少请求，但过大的资源编码为 `Base64` 后会显著增加代码包的体积，并可能影响加载速度。因此，请根据项目实际情况合理设置阈值。
- **排除特定资源**：如果你希望某个资源始终以独立文件的形式存在，即使它小于内联阈值，也可以在导入时使用 `?url` 后缀来显式告知 `Vite`。例如：

  ```js
  import imgUrl from './some-image.png?url'
  ```

- **公共目录 (`public`) 的资源**：放置于 `public` 目录下的资源不会被 `Vite` 处理，也不会被内联为 `Base64`。它们会被直接复制到输出目录，并始终通过绝对路径引用。

### 💎 总结

<br/>

`Vite` 的这套机制让静态资源管理变得很省心。你只需要理解 `assetsInlineLimit` 这个关键选项，就能根据项目需求灵活控制内联行为。大多数情况下，保持默认的 `4KB` 阈值是一个不错的平衡点。
