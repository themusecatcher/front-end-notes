# Note 4

<va-back-top />

## `axios` & `fetch`

在 `JavaScript` 中，`axios` 和 `fetch` 都是用于发送 `HTTP` 请求的工具。

### 一、基本概念

#### 1. **`axios`**

- **类型**：第三方库（需安装）。
- **环境支持**：浏览器和 `Node.js` 均可使用
  
  在服务端它使用原生 `node.js` `http` 模块, 而在客户端 (浏览端) 则使用 `XMLHttpRequest`。
- **核心特性**：
  - 基于 `Promise` 的 `API`。
  - 自动转换 `JSON` 数据。
  - 拦截请求和响应。
  - 支持请求取消和超时设置。
  - 内置 `XSRF`（跨站请求伪造）防护。

#### 2. **`fetch`**

- **类型**：浏览器原生 `API`。
- **环境支持**：现代浏览器原生支持，`Node.js` 需使用 `node-fetch` 等第三方库。
- **核心特性**：
  - 基于 `Promise` 的 `API`。
  - 更轻量，无额外依赖。
  - 需要手动处理 `JSON` 转换和错误状态。

### 二、基本用法对比

#### 1. **发起 GET 请求**

- **`axios`**：

  ```js
  axios.get('https://api.example.com/data')
    .then(response => console.log(response.data))
    .catch(error => console.error('Error:', error))
  ```

  - 直接通过 `response.data` 获取解析后的数据。

- **`fetch`**：

  ```js
  fetch('https://api.example.com/data')
    .then(response => {
      if (!response.ok) throw new Error('HTTP error')
      return response.json() // 手动解析 JSON
    })
    .then(data => console.log(data))
    .catch(error => console.error('Error:', error))
  ```

  - 需要手动调用 `response.json()` 解析数据。
  - 需检查 `response.ok` 处理 `HTTP` 错误状态（如 `404`、`500`）。

#### 2. **发起 POST 请求**

- **`axios`**：

  ```js
  axios.post('https://api.example.com/data', { key: 'value' }, {
    headers: { 'Content-Type': 'application/json' }
  })
  ```

  - 自动将请求体序列化为 `JSON`。

- **`fetch`**：

  ```js
  fetch('https://api.example.com/data', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ key: 'value' }) // 需手动序列化
  })
  ```

  - 需手动调用 `JSON.stringify()` 序列化请求体。

### 三、功能特性对比

| **特性** | **`axios`** | **`fetch`** |
|--|--|--|
| **JSON 转换** | 自动转换请求体和响应数据 | 需手动调用 `response.json()` |
| **错误处理** | 自动拒绝非 `2xx` 状态码的响应 | 需检查 `response.ok` 或状态码 |
| **超时设置** | 直接通过 `timeout` 配置项设置 | 需结合 `AbortController` 和 `setTimeout` |
| **取消请求** | 支持 `CancelToken`（旧）或 `AbortController`（新） | 需使用 `AbortController` |
| **拦截器** | 提供请求/响应拦截器 | 需自行封装中间件逻辑 |
| **浏览器兼容性** | 兼容 `IE11` 及现代浏览器 | 不兼容 `IE`，需 `polyfill` |
| **上传/下载进度监控** | 提供 `onUploadProgress`、`onDownloadProgress` 配置项（底层是 `XHR` 的 `progress` 事件） | 没有进度事件：下载可读 `response.body` 流累计字节数（配合 `Content-Length` 才能算百分比）；上传无法观察，只能改用 `XHR`，或用请求体流配合手动计数（仅 `Chromium` 支持） |
| **CSRF/XSRF 防护** | 自动读取 `XSRF-TOKEN` `Cookie` | 需手动设置请求头 |
| **页面卸载后继续发送** | 不支持（`XHR` 随页面销毁被中断） | 支持 `keepalive`（约 `64KB` 上限） |

### 四、详细差异说明

#### 1. **错误处理**

- **`axios`**：
  - 任何 `HTTP` 状态码非 `2xx` 的响应都会触发 `catch`。
  - 示例：

    ```js
    axios.get('/invalid-url')
      .catch(error => {
        if (error.response) {
          console.log('HTTP Error:', error.response.status) // 如 404
        } else {
          console.log('Network Error') // 如断网
        }
      })
    ```

- **`fetch`**：
  - 仅网络错误（如无法连接到服务器）会触发 `catch`。
  - `HTTP` 错误（如 `404、500`）需手动处理：

    ```js
    fetch('/invalid-url')
      .then(response => {
        if (!response.ok) throw new Error('HTTP Error')
        return response.json()
      })
      .catch(error => console.error(error)) // 捕获网络或手动抛出的错误
    ```

#### 2. **请求取消**

- **`axios`**（使用 `AbortController`）：

  ```js
  const controller = new AbortController()
  axios.get('/url', { signal: controller.signal })
    .catch(error => {
      if (axios.isCancel(error)) {
        console.log('Request canceled')
      }
    })
  controller.abort() // 取消请求
  ```

- **`fetch`**：

  ```js
  const controller = new AbortController()
  fetch('/url', { signal: controller.signal })
    .catch(error => {
      if (error.name === 'AbortError') {
        console.log('Request canceled')
      }
    })
  controller.abort() // 取消请求
  ```

#### 3. **拦截器（`axios` 独有）**

- 全局拦截请求和响应：

  ```js
  // 请求拦截器
  axios.interceptors.request.use(config => {
    config.headers.Authorization = 'Bearer token'
    return config
  })

  // 响应拦截器
  axios.interceptors.response.use(
    response => response.data, // 直接返回数据
    error => Promise.reject(error)
  )
  ```

#### 4. **页面卸载时的请求（`keepalive` / `sendBeacon`）**

普通请求跟随页面生命周期：页面跳转或关闭时，未完成的 `fetch` / `XHR` 会被中止，埋点、日志这类“最后一笔”数据就丢了。为此有两条专门通道：

- **`fetch` 的 `keepalive`**：把请求移交给浏览器网络栈，页面销毁后仍会发完。能设置请求头和方法，但请求体约 `64KB` 上限，且不能是流式 `body`。

  ```js
  window.addEventListener('pagehide', () => {
    fetch('/log', {
      method: 'POST',
      body: JSON.stringify(data),
      headers: { 'Content-Type': 'application/json' },
      keepalive: true // 页面走了也把请求发完
    })
  })
  ```

- **`navigator.sendBeacon()`**：专为该场景设计的 `Beacon API`，同样是“发出去就不管结果”。不能自定义请求头，数据量同样约 `64KB`，返回布尔值表示是否成功加入发送队列。

  ```js
  document.addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'hidden') {
      navigator.sendBeacon('/log', new Blob([JSON.stringify(data)], { type: 'application/json' }))
    }
  })
  ```

三点容易混淆的地方：

1. **这里的 `keepalive` 与 HTTP 头 `Connection: keep-alive` 无关**：前者是 `Fetch` 规范的选项（让请求跨页面存活），后者是 `TCP` 连接复用。
2. **`axios` 没有对应能力**（它基于 `XHR`），卸载阶段只能用 `sendBeacon` 兜底。
3. **两者都不保证送达**：拿不到响应、无法重试，还有 `64KB` 上限。可靠上报要靠“页面存活期间定时批量 `fetch` + 失败落本地队列 + 服务端按幂等 `ID` 去重”，卸载时只是补发最后一笔。

触发时机优先用 `visibilitychange`（`visibilityState === 'hidden'`）或 `pagehide`；`beforeunload` 在移动端经常不触发。

### 五、适用场景

- **选择 `axios`**：
  - 需要兼容旧浏览器（如 `IE11`）。
  - 需要开箱即用的功能（自动 `JSON` 转换、拦截器、进度监控）。
  - 希望简化错误处理逻辑。

- **选择 `fetch`**：
  - 项目要求轻量，避免引入第三方库。
  - 仅需简单请求，且运行在现代浏览器或 `Node.js`（通过 `node-fetch`）。
  - 需要更底层的控制（如自定义请求处理逻辑）。

### 六、总结

| **维度** | **`axios`** | **`fetch`** |
|--|--|--|
| **易用性** | 高（封装完善，功能丰富） | 低（需手动处理细节）|
| **功能性** | 强（拦截器、取消、进度监控等）| 基础（需自行扩展）|
| **兼容性** | 广泛（支持旧浏览器）| 依赖现代环境 |
| **适用场景** | 复杂项目、需要快速开发 | 轻量级应用、追求原生实现 |

根据项目需求选择工具：追求便捷和功能完善选 `axios`，追求轻量和控制权选 `fetch`。

## nginx 使用 gzip 压缩

当 `Nginx` 开启了 `gzip` 压缩，并且目录中同时存在源文件（如 `example.js`）和对应的预压缩文件（如 `example.js.gz`），`Nginx` 具体返回哪个文件，取决于使用的**压缩模块**和**相关配置**。

> Brotli (br) 压缩在 Nginx 中遵循与 gzip 几乎相同的逻辑，既有动态压缩也有静态压缩两种方式<br/>注：Brotli 通常不是 Nginx 默认包含的，需要额外安装

### 两种不同的压缩方式的对比

| 特性维度 | 动态压缩 (`ngx_http_gzip_module`) | 静态压缩 (`ngx_http_gzip_static_module`) |
| :--- | :--- | :--- |
| **工作模式** | 实时压缩：收到请求时，`Nginx`**现场**将源文件压缩后返回 | 预压缩：直接返回已预先压缩好的 `.gz` 文件 |
| **CPU消耗** | **较高**（每次请求都可能需要压缩） | **极低**（直接读取现成文件） |
| **响应速度** | 较慢（需要压缩时间） | **非常快**（省去压缩时间） |
| **模块名** | `ngx_http_gzip_module` | `ngx_http_gzip_static_module` |
| **模块默认** | 通常内置 | 源码编译默认不带；发行版包通常已包含，用 `nginx -V` 确认 |
| **启用指令** | `gzip on;` | `gzip_static on;` |

### 启用动态压缩

<br/>

动态压缩模块通常是内置的，您只需在 `Nginx` 配置文件中（通常在 `http`、`server` 或 `location` 块中）开启即可：

```nginx
gzip on; # 启用动态 Gzip 压缩
gzip_types text/plain text/css application/json; # 指定要压缩的文件类型
```

注意 `gzip_types` 的默认值只有 `text/html`：不显式配置时，`JS`、`CSS`、`JSON` 都不会被动态压缩。`text/html` 本身始终压缩，不需要写进列表，写了会触发 `duplicate MIME type` 警告。

其他常见的配置指令还包括 `gzip_comp_level`（设置压缩级别）和 `gzip_min_length`（设置启用压缩的最小文件长度）。

### 启用静态压缩

<br/>

静态压缩只做两件事：检查请求文件旁边有没有同名 `.gz`，以及在客户端接受 `gzip` 时直接返回它。所以需要「模块可用 + `.gz` 存在 + 配置开启」三个条件同时满足。

**第一步：确认模块**

```bash
nginx -V 2>&1 | tr ' ' '\n' | grep gzip_static
```

输出里出现 `--with-http_gzip_static_module` 才可用。发行版包（`nginx.org`、`Debian` / `Ubuntu`、`Homebrew`）通常已包含；自己用 `./configure` 源码编译时默认不带，需要加上该参数重新编译。模块缺失时只能退回上一节的动态压缩。

**第二步：生成 `.gz` 文件**

`.gz` 必须与源文件同目录、同名并追加 `.gz`（`app.js` 对应 `app.js.gz`），且只针对文本类资源生成——图片、字体、音视频本身就是压缩格式，再压没有收益：

```bash
find dist -type f \( -name '*.js' -o -name '*.css' -o -name '*.html' \
  -o -name '*.svg' -o -name '*.json' \) -exec gzip -9 -k {} +
```

`-k` 保留原文件，`-9` 用最高等级（静态只压一次，值得）。构建工具也能代劳：`Vite` 侧用 `vite-plugin-compression`，在产物阶段直接生成 `.gz` / `.br`。

**第三步：开启配置**

```nginx
http {
  include mime.types;

  gzip on;              # 没有 .gz 时的动态压缩兜底
  gzip_vary on;         # 产出 Vary: Accept-Encoding，静态压缩同样需要
  gzip_comp_level 6;
  gzip_min_length 1k;
  gzip_types text/css application/javascript application/json image/svg+xml;

  server {
    location ~* \.(?:js|css|svg|json)$ {
      gzip_static on;   # 命中同名 .gz 直接返回，不再实时压缩
      expires 1y;
    }
  }
}
```

`gzip_static` 可放在 `http`、`server` 或 `location` 块中，通常就放在处理静态资源（如 `CSS`、`JS`）的 `location` 里。它**不读** `gzip_types` 与 `gzip_min_length`——这两项只约束动态压缩，静态压缩只看 `.gz` 是否存在。

改完执行 `nginx -t` 校验语法、`nginx -s reload` 生效。

> `gzip_static always;` 会无视 `Accept-Encoding` 无条件发送 `.gz`，仅适合测试或内网；用在公网会让不支持 `gzip` 的客户端收到乱码。

### 优先级与处理逻辑

<br/>

`gzip` 与 `gzip_static` 是两套独立机制：前者负责实时压缩，后者只负责发送已存在的 `.gz` 文件，自己不做任何压缩。两者同时开启时，**Nginx 会优先使用静态压缩**，处理逻辑是：

1. 当收到请求时，`Nginx` 会先检查目录中是否存在对应请求文件的 `.gz` 结尾的预压缩文件。
2. 如果存在 `.gz` 文件且客户端接受 gzip，则直接返回该文件，**不会再对源文件进行实时压缩**；若客户端不接受，`on` 模式下仍返回原文件（`always` 才会无条件返回 `.gz`）。
3. 如果不存在 `.gz` 文件，是否压缩完全取决于 `gzip on;`：开启时 `Nginx` 还会检查客户端是否支持 `gzip`、以及响应的 `Content-Type` 是否在 `gzip_types` 内，都满足才动态压缩；`gzip off` 时直接返回原文件。

### 如何确认客户端支持与压缩是否生效

<br/>

压缩协商只看请求头，压缩结果只看响应头：

| 位置 | 头字段 | 含义 |
|--|--|--|
| `Request Headers`（请求头） | `Accept-Encoding: gzip, deflate, br` | 客户端声明自己能解的算法，没有该头即不接受压缩 |
| `Response Headers`（响应头） | `Content-Encoding: gzip` | 本次响应实际使用的算法，没有该头说明返回的是原文件 |
| `Response Headers`（响应头） | `Vary: Accept-Encoding` | 提示缓存按 `Accept-Encoding` 分桶，需配合 `gzip_vary on;` 才会产出 |

主流浏览器都默认发送 `Accept-Encoding` 并支持 `gzip`，而且它属于 `fetch` 的 forbidden header name，前端脚本无法也不需要手动设置。真正需要留意的是 `curl`、部分 `Go`/`Python` 客户端默认不带该头，以及企业代理、`CDN` 可能把它剥离。

验证时，浏览器按 `F12` 打开 `Network` 面板，`Request Headers` 里看 `Accept-Encoding`，`Response Headers` 里看 `Content-Encoding`；命令行则用 `curl`，在**任意终端**执行即可（本机、服务器或 CI 都行）——`Nginx` 没有交互式控制台，`curl` 是作为客户端向站点发起请求。注意把地址换成实际 `URL` 后要用引号包住：含 `?`、`&` 时不加引号，shell 会把 `&` 当作后台执行符、`?` 当作通配符（zsh 会直接报 `no matches found`）。

```bash
# 看响应头：出现 content-encoding 即说明已压缩
curl -s -D - -o /dev/null -H 'Accept-Encoding: gzip' 'https://your-host/app.js' | grep -iE 'content-encoding|vary|content-length'

# 比体积：压缩前后的实际下载字节数
curl -s -o /dev/null -w 'gzip:     %{size_download} bytes\n' -H 'Accept-Encoding: gzip' 'https://your-host/app.js'
curl -s -o /dev/null -w 'identity: %{size_download} bytes\n' -H 'Accept-Encoding: identity' 'https://your-host/app.js'
```

出现 `Content-Encoding: gzip` 即说明压缩已生效，但**不能用 `Content-Length` 变小来判断**：动态压缩是边压边发，`HTTP/1.1` 下为 `Transfer-Encoding: chunked`、`HTTP/2` 下直接省略该头，要比的是 `%{size_download}`。反过来，若响应既有 `Content-Length`、`ETag` 又不是 `W/` 开头的弱校验，通常说明命中的是预压缩的 `.gz` 文件；`chunked` + 弱 `ETag` 则是实时压缩。看不到 `Content-Encoding` 时依次排查：`.gz` 文件是否存在、`gzip_static` 是否为 `on`、`Content-Type` 是否在 `gzip_types` 内、响应是否小于 `gzip_min_length`。

### 实践建议与提醒

1. **优先使用静态压缩**：对于不经常变化的静态资源（如`CSS`、`JS`、`HTML`文件），**非常推荐使用预压缩**。这**能显著降低服务器`CPU`负载，并加快响应速度**。您可以使用构建工具（如`Webpack`）或在服务器上使用 `gzip` 命令提前生成 `.gz` 文件。
2. **注意预压缩文件的更新**：确保当源文件更新时，对应的 `.gz` 文件也同步更新。建议将生成 `.gz` 文件的步骤集成到您的部署流程中。
3. **并非所有文件都需压缩**：对于已经是压缩格式的图片（如`JPEG`、`PNG`）、视频等文件，再次进行`Gzip`压缩效果不大，有时文件大小反而会增加，因此可以根据情况排除它们。

总而言之，`Nginx`究竟直接返回压缩文件还是实时压缩，取决于您的配置。优先使用 `gzip_static` 直接返回预压缩文件是提升性能的最佳实践。
