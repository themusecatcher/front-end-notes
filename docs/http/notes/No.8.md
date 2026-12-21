# Note 8

<va-back-top />

## CORS 深入：预检与凭证

[Note 3](/http/notes/No.3) 讲了同源策略与跨域的成因，本文补齐实际开发中最容易踩的部分：**什么请求会触发预检、预检到底发了什么、带 Cookie 时为什么总是失败**。

一句话概括 `CORS`（跨源资源共享）的本质：**服务端用响应头「授权」某个源读取响应，浏览器负责执行这个授权**。请求本身通常已经发出去了，被拦截的是「读取响应」这一步。

### 一、简单请求：不触发预检

同时满足以下条件才算「简单请求」，浏览器直接发送，不预检：

| 条件 | 允许范围 |
|--|--|
| 请求方法 | `GET`、`HEAD`、`POST` |
| 请求头 | 仅限安全列表内的头部（`Accept`、`Accept-Language`、`Content-Language`、`Content-Type`、`Range` 等） |
| `Content-Type` | 仅 `application/x-www-form-urlencoded`、`multipart/form-data`、`text/plain` |
| 其他 | 没有 `ReadableStream` 请求体；`XHR` 未注册 `upload` 事件监听 |

::: tip 最常见的触发点
`Content-Type: application/json` **不在允许列表内**，所以几乎所有现代 `API` 的 `POST` / `PUT` 都会触发预检。加上自定义头（如 `Authorization`、`X-Token`）同样会触发。
:::

即使是简单请求，响应也必须带 `Access-Control-Allow-Origin`，否则响应仍被拦截。

### 二、预检请求（Preflight）

不满足简单请求条件时，浏览器先发一个 `OPTIONS`：

```http
OPTIONS /api/user HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: content-type, x-token
```

服务端必须返回匹配的授权头：

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, X-Token
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 7200
```

| 响应头 | 作用 | 注意 |
|--|--|--|
| `Access-Control-Allow-Origin` | 允许的源 | 未带凭证时可为 `*`，**带凭证时必须精确匹配** |
| `Access-Control-Allow-Methods` | 允许的方法 | 必须包含本次 `Access-Control-Request-Method` |
| `Access-Control-Allow-Headers` | 允许的请求头 | 大小写不敏感，需覆盖全部自定义头 |
| `Access-Control-Allow-Credentials` | 是否允许携带凭证 | 只能是 `true`，不能写 `false` |
| `Access-Control-Max-Age` | 预检结果缓存秒数 | 各浏览器有上限（`Chrome` 约 2 小时），不要依赖超长值 |

预检通过后，浏览器才发送**真实请求**；真实请求的响应**仍要再校验一次** `Access-Control-Allow-Origin`，预检通过不代表真实响应自动放行。

::: warning 预检缓存的作用域
预检结果按「`URL` + 方法 + 请求头集合」缓存，任一维度变化都会重新预检。所以频繁变化的自定义头会让缓存失效。
:::

### 三、凭证（Cookie / `Authorization`）

跨源请求默认**不携带** Cookie，必须显式声明：

```js
// fetch
fetch('https://api.example.com/profile', {
  credentials: 'include' // 'omit' / 'same-origin'（默认） / 'include'
})

// XHR
const xhr = new XMLHttpRequest()
xhr.open('GET', 'https://api.example.com/profile')
xhr.withCredentials = true
```

服务端必须同时满足三条，缺一即失败：

1. `Access-Control-Allow-Origin` 为**具体源**，不能是 `*`；
2. `Access-Control-Allow-Credentials: true`；
3. Cookie 自身规则允许发送：`SameSite` 允许跨站（通常需要 `SameSite=None; Secure`），且 `Secure` 与当前协议匹配。

::: tip 双重拦截
即使 `CORS` 全部配置正确，`SameSite=Lax`（默认值）也会让**跨站 `POST`、`iframe`、跨站 `fetch`** 不带 Cookie。这类「`CORS` 没问题但登录态为空」的问题，先查 `SameSite`。
:::

### 四、读取非安全列表响应头

默认只有少数响应头对 `JS` 可见（`Cache-Control`、`Content-Language`、`Content-Length`、`Content-Type`、`Expires`、`Last-Modified`、`Pragma`）。想读取其他头（如分页总数、下载文件名）必须显式暴露：

```http
Access-Control-Expose-Headers: Content-Disposition, X-Total-Count
```

否则 `response.headers.get('X-Total-Count')` 返回 `null`，且不会有任何报错提示。

### 五、`Vary: Origin` 与 CDN

当 `Access-Control-Allow-Origin` 按请求的 `Origin` 动态回写时，响应会因源而异。**必须加 `Vary: Origin`**，否则 `CDN` / 代理可能把 A 站的响应缓存给 B 站，造成随机跨域失败或数据串源。

```http
Vary: Origin
Access-Control-Allow-Origin: https://app.example.com
```

### 六、常见失败现象对照表

| 现象 | 常见原因 |
|--|--|
| `Network` 里只看得到 `OPTIONS`，看不到真实请求 | 预检失败（`ACAO` / `ACAM` / `ACAH` 不匹配） |
| 简单请求也报 `CORS` 错误 | 响应缺少 `Access-Control-Allow-Origin` |
| 带 Cookie 时 `ACAO: *` 报错 | 凭证模式下 `*` 非法，必须回写具体源 + `ACAC: true` |
| 能请求成功但读不到自定义响应头 | 漏了 `Access-Control-Expose-Headers` |
| 本地正常、上线偶发失败 | 缺 `Vary: Origin`，被缓存串源 |
| 偶发失败且带 302 跳转 | 预检响应**不允许重定向**，会被判为网络错误 |
| `fetch` 不带 Cookie，`CORS` 配置正确 | `credentials` 未设 `include`，或 Cookie 被 `SameSite` 拦截 |

### 七、与 `no-cors` 模式的区别

```js
fetch('https://api.example.com/data', { mode: 'no-cors' })
```

`no-cors` 不会「绕过」跨域限制，它只是允许请求发出、并把响应标记为 **opaque**（不透明响应）：状态码恒为 `0`、头部与响应体都读不到。它只适合「只发送、不读结果」的场景（如打点），不能用来取数据。

### 八、什么时候不需要 `CORS`

- **同源请求**：协议、主机、端口完全一致。
- **开发环境代理**：请求先发给本地 dev server，再由服务端转发，浏览器视角始终同源（见 [Note 3](/http/notes/No.3)）。
- **服务端之间调用**：`Node.js` / `Nginx` 转发不受同源策略约束，不需要 `CORS`（但目标服务可能仍校验 `Origin`）。

::: tip 排查顺序
先看 `Network` 面板有没有 `OPTIONS` → 检查预检响应头 → 检查真实响应头 → 检查 `credentials` 与 `SameSite` → 最后看 CDN 缓存。按这个顺序基本能一次定位。
:::
