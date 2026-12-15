# Note 11

## Yalc 本地组件库调试工具使用笔记

### 一、什么是 Yalc

<br/>

`Yalc` 是一个本地 `npm` 包调试工具，它可以在本地环境中模拟发布 `npm` 包，并在其他项目中像安装普通 `npm` 包一样使用它。

**与 npm link 的对比：**

| 对比项 | Yalc | npm link |
|--------|------|----------|
| 依赖引用方式 | 复制到 `.yalc` 和 `node_modules`，接近正常安装 | 符号链接：包目录先软链到全局 `node_modules`，项目 `node_modules` 再软链到这份全局链接 |
| 更新传播 | 通过 `yalc push` 推送到所有引用方 | 源码改动即时生效、无需推送（使用方读 `dist` 时需配合 `build --watch`） |
| 依赖解析 | 包位于 `node_modules` 正常位置，依赖提升与 `peerDependencies` 行为同真实安装 | 按源码目录的真实路径解析，易出现重复依赖/双框架实例（需 `resolve.alias` / `dedupe` 兜底） |
| 包内容 | 走打包过滤（`files` 字段），与正式发布一致 | 整个源码目录（含 `src`、测试文件），`main` 指向的 `dist` 未构建时也会被读到 |
| 使用方记录 | 写入 `package.json`（`file:.yalc/<name>`）和 `yalc.lock`，环境可追溯 | 不改 `package.json`，`npm ci` 必清、`npm install` 常把链接剪掉，环境不可复现 |
| 已知缓存问题 | 版本号不变时打包器复用旧缓存，需 `--sig` 或手动改 `version`（见第四节） | 无版本快照问题，但符号链接会带来预构建、依赖去重、`server.fs.allow` 等额外配置 |
| 清理方式 | `yalc remove --all` 后重装正式依赖 | `npm unlink` 后重装依赖 |
| 适用场景 | 适合同时在多个应用中验证 | 适合小规模或一次性验证 |

`Yalc` 会在项目中创建一个 `yalc.lock` 文件（类似于 `yarn.lock` 和 `package-lock.json`），用于确保一致性。

### 二、安装

<br/>

全局安装 `Yalc`：

```bash
# 使用 npm
npm install -g yalc

# 使用 yarn
yarn global add yalc
```

验证是否安装成功：

```bash
yalc --version
```

### 三、核心工作流程

#### 3.1 发布本地包（组件库/包侧）

<br/>

在需要调试的 `npm` 包根目录下：

```bash
# 先构建（如果需要）
yarn build

# 发布到本地 Yalc 仓库
yalc publish
```

执行 `yalc publish` 后，包会被复制到本地 `Yalc` 存储库中（macOS/Linux 为 `~/.yalc`，Windows 为 `%LOCALAPPDATA%\Yalc`，可用 `yalc dir` 查看实际路径）。

#### 3.2 在项目中使用（使用方侧）

<br/>

在需要使用该包的项目中：

```bash
yalc add <package-name>
```

例如：

```bash
yalc add @mbcx/mbcx-mma-jsbridge
```

执行后：
- 项目根目录会出现 `.yalc/` 文件夹
- `package.json` 中的依赖会变为 `file:.yalc/<package-name>` 形式
- 生成 `yalc.lock` 文件

#### 3.3 更新包（核心操作）

<br/>

当本地包代码有变更时，在包目录下执行：

```bash
# 重新构建
yarn build

# 推送更新到所有已添加该包的项目
yalc push
```

`yalc push` 是 `yalc publish --push` 的简写，会同时完成发布和推送。

### 四、⚠️ 重点：重新 yalc push 后的缓存清理

<br/>

**这是使用 Yalc 时最容易被忽略的问题。** 当你执行 `yalc push` 更新了本地包后，使用方的构建工具（Webpack、Next.js、Vite、Nuxt 等）可能因为缓存而无法感知到变化。

#### 4.1 问题根源

<br/>

`Webpack` 的持久化缓存依赖**文件系统快照**，而 `node_modules` 默认被视为「包管理器托管的稳定路径」（`snapshot.managedPaths`）。对这类路径，`Webpack` **不会逐个文件做快照**，只记录每个包的 `name@version`；只有这个字符串变了，基于该包构建的产物才会失效。

所以 `yalc push` 把文件替换掉、但版本号仍是 `1.0.0` 时，`Webpack` 认为包没变，直接复用旧缓存——**更新不生效的根因是版本号没变，而不是文件没更新**。

#### 4.2 Webpack 缓存清理方案

<br/>

**方案一：使用 `--sig` 选项（推荐）**

```bash
yalc push --sig
```

`--sig` 是 `signature`（签名）的缩写：它会在发布到 `yalc` 仓库的包版本号后追加**内容哈希签名**（形如 `1.0.0+3f2a1b9c`，`+` 之后是 semver 的 build metadata）。包内容一变哈希就变，`name@version` 随之变化，`Webpack` 的缓存自然失效。

> 版本行为：`yalc` 自 `1.0.0-pre.51` 起**默认关闭签名**，必须显式传 `--sig`。想省掉每次都敲参数，可在包目录的 `.yalcrc` 中写 `sig=true`。

**方案二：修改 package.json 版本号**

每次发布前手动更新 `package.json` 中的 `version` 字段。原理与 `--sig` 相同，只是签名由你手写。

**方案三：禁用 Webpack 缓存（仅开发环境）**

在 `webpack.config.js` 中配置：

```js
module.exports = {
  cache: false,  // 禁用缓存
};
```

或只把 `yalc` 包从「托管路径」里摘出来，让它按普通文件校验（`webpack` 5.90+）：

```js
module.exports = {
  snapshot: {
    // 比清空 managedPaths 更精准，只影响这一个包
    unmanagedPaths: ['node_modules/<package-name>'],
  },
};
```

若版本低于 5.90 没有 `unmanagedPaths`，才退化为 `managedPaths: []`——代价是所有 `node_modules` 都逐文件校验，构建会变慢。

**方案四：手动清理 Webpack 缓存**

```bash
# 删除 Webpack 缓存目录
rm -rf node_modules/.cache

# 或删除项目缓存（如 Angular 项目）
rm -rf .angular/cache
```

#### 4.3 Next.js 缓存清理方案

<br/>

`Next.js` 的构建产物与持久化缓存都在 `.next/` 目录中（缓存主要在 `.next/cache`），`yalc push` 后变化可能不会自动反映。

**方案一：删除缓存目录（先轻后重）**

```bash
# 停止 Next.js 开发服务器
rm -rf .next/cache   # 先只删缓存
yarn dev

# 仍不生效，再删整个构建目录
rm -rf .next
```

**方案二：使用脚本自动重启**

可以编写脚本在每次 `yalc push` 后自动重启 `Next.js` 开发服务器。

**方案三：使用 `next-remote-watch`（不推荐）**

第三方库 `next-remote-watch` 可以解决本地包更新不刷新的问题，但项目多年未更新，优先用方案一。

#### 4.4 Vite 缓存清理方案

<br/>

`Vite` 会预构建并缓存依赖，且**不识别 Yalc 包的变化**。

**方案一：使用 `--force` 启动**

```bash
vite dev --force
```

这会强制 `Vite` 重新构建依赖。

**方案二：手动删除 Vite 缓存**

```bash
rm -rf node_modules/.vite
```

**方案三：在 Vite 配置中自定义缓存目录**

```js
export default {
  cacheDir: './.my_cache',  // 更容易清理的自定义目录
};
```

**方案四：让 Vite 不预构建该包**

`Vite` 的预构建缓存只认依赖的版本与配置哈希，对 `file:` 依赖的内容变化不敏感，把该包排除在预构建之外最直接：

```js
// vite.config.js
export default {
  optimizeDeps: {
    exclude: ['<package-name>'],  // 跳过预构建，直接加载该包
  },
};
```

> 前提是该包本身是 `ESM` 产物；`CJS` 包被排除后可能报错。

#### 4.5 Nuxt 缓存清理方案

<br/>

`Nuxt` 的开发服务器底层是 `Vite`，同样受预构建缓存影响；此外 `.nuxt/` 里还有自动导入、组件、类型等生成物。最省事的是用官方清理命令：

```bash
npx nuxt cleanup
```

它一次性删除 `.nuxt`、`.output`、`node_modules/.vite`、`node_modules/.cache`，比逐个目录 `rm -rf` 可靠。

#### 4.6 各框架缓存清理速查表

| 框架/工具 | 缓存位置 | 清理命令 |
|-----------|---------|---------|
| Webpack | `node_modules/.cache` | `rm -rf node_modules/.cache` |
| Next.js | `.next/`（缓存位于 `.next/cache`） | `rm -rf .next/cache` 或 `rm -rf .next` |
| Vite | `node_modules/.vite` | `rm -rf node_modules/.vite` |
| Nuxt | `.nuxt/`、`node_modules/.vite` | `npx nuxt cleanup` |
| Angular | `.angular/cache` | `rm -rf .angular/cache` |

### 五、其他常用命令

| 命令 | 说明 |
|------|------|
| `yalc update` | 更新已添加的包 |
| `yalc remove <package>` | 移除指定的 Yalc 包 |
| `yalc remove --all` | 移除所有 Yalc 包 |
| `yalc installations show <package>` | 显示包的安装位置 |
| `yalc installations clean <package>` | 从本地仓库下架该包（并清理安装记录） |

### 六、最佳实践

#### 6.1 忽略 `Yalc` 相关文件

<br/>

将以下文件添加到 `.gitignore` 中，防止被意外提交：

```
.yalc/
yalc.lock
```

#### 6.2 开发完成后清理

<br/>

调试完成后，在使用方项目中执行：

```bash
yalc remove --all
```

然后重新安装正式的 `npm` 依赖。

#### 6.3 建议的工作流

1. **包侧**：修改代码 → `yarn build` → `yalc push --sig`
2. **使用方侧**：如遇更新不生效 → 根据框架清理对应缓存
3. **调试完成**：`yalc remove --all` → 安装正式依赖

#### 6.4 定时清理全局 Yalc 存储

`Yalc` 的全局存储位于 `~/.yalc`（Windows 为 `%LOCALAPPDATA%\Yalc`），可以定期清理以释放磁盘空间：

```bash
rm -rf ~/.yalc
```

> ⚠️ 这会删掉**所有**已发布的包，仍在引用它们的项目将无法再 `yalc update`。只想下架某一个包时，用 `yalc installations clean <package>` 更安全。

### 七、常见问题排查清单

当 `yalc push` 后页面没有更新时，按以下顺序排查：

1. ✅ 确认包侧已执行 `yarn build` 构建最新代码
2. ✅ 确认已执行 `yalc push`（而非仅 `yalc publish`）
3. ✅ 检查使用方 `node_modules` 中的包文件是否已更新
4. ✅ 确认包版本号已变化（`yalc push --sig`，或手动改 `version`）
5. ✅ 清除对应构建工具的缓存（参考速查表）
6. ✅ 尝试硬刷新浏览器（`Ctrl+Shift+R` / `Cmd+Shift+R`）
7. ✅ 如仍不生效，尝试完全删除 `node_modules` 和 `lock` 文件后重新安装
