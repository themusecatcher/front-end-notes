# Note 7

<va-back-top />

## Cookie 属性详解

[`HTTP Cookie`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Cookies) 的概念与基本存取见 [Note 1](/http/notes/No.1#http-cookie)，本文只聚焦**属性语义、作用域匹配与跨站发送规则**——这三点是排查「Cookie 写不进 / 带不上」问题的关键。

### 一、`Set-Cookie` 语法

```http
Set-Cookie: sessionId=abc123; Max-Age=3600; Path=/; Domain=example.com; Secure; HttpOnly; SameSite=Lax
```

一个 `Set-Cookie` 只能设置**一个** Cookie；要设置多个必须返回多行响应头，不能写成一行逗号分隔。

### 二、属性总览

| 属性 | 作用 | 关键规则 |
|--|--|--|
| `Expires` | 绝对过期时间（`GMT` 格式） | 受客户端时钟影响 |
| `Max-Age` | 相对过期秒数 | **优先级高于 `Expires`**；`0` 或负数表示立即删除 |
| `Domain` | 允许发送的主机范围 | 省略则为**仅当前主机**（不含子域）；指定的值必须是当前主机的后缀，否则**整条 Cookie 被拒绝**（不会退化为 host-only） |
| `Path` | 允许发送的路径范围 | 省略时按当前请求路径推导默认值 |
| `Secure` | 仅通过 `HTTPS` 发送 | 明文 `HTTP` 下不会被发送 |
| `HttpOnly` | 禁止 `JS` 读取 | `document.cookie` 读不到，但请求仍会携带 |
| `SameSite` | 跨站请求是否携带 | 取值为 `Strict` / `Lax` / `None`，`None` 必须同时带 `Secure` |
| `Partitioned` | 按顶级站点分区存储（`CHIPS`） | 必须带 `Secure`，常与 `SameSite=None` 配合 |

### 三、作用域匹配规则

Cookie 能否被发送，取决于 **域名匹配 + 路径匹配 + 未过期 + `Secure` 条件**，四者同时满足才会带上。

**域名匹配**

- 未设置 `Domain` → **host-only**，只发给设置它的那个主机，`sub.example.com` 收不到。
- 设置 `Domain=example.com` → `example.com`、`a.example.com` 都会收到；反向不成立，在 `a.example.com` 上不能设置 `Domain=b.example.com`。
- 域名不是当前主机后缀时**整条 Cookie 直接丢弃**（不是忽略 `Domain` 属性），写入公共后缀（如 `Domain=com`）同样会被拒绝。

**路径匹配**

`Path` 采用前缀匹配，并且要求边界为 `/`：

| `Path` | 会匹配的请求路径 | 不匹配 |
|--|--|--|
| `Path=/` | 所有路径 | — |
| `Path=/api` | `/api`、`/api/user` | `/apix`（边界不是 `/`） |

同名 Cookie 有多条（不同 `Path`）时，请求会带上多条，**`Path` 更具体（更长）的排在前面**；服务端解析时通常取第一条。

### 四、`SameSite`：跨站请求的分水岭

| 取值 | 顶级导航（跨站） | 子资源 / `iframe` / `fetch`（跨站） | 说明 |
|--|--|--|--|
| `Strict` | 不发送 | 不发送 | 从外站点进来时是「未登录」状态 |
| `Lax`（现代浏览器默认） | `GET` 等安全方法发送 | 不发送 | 兼顾体验与安全 |
| `None` | 发送 | 发送 | 必须同时带 `Secure`，否则整个 Cookie 被丢弃 |

- **跨站 `POST` 表单默认不带 `Lax` Cookie**，这会让「第三方站点提交回跳」的登录态失效；`303` 只改变跳转方式，**不会让最初的跨站 `POST` 带上 Cookie**。
- **`iframe` 内嵌、跨站图片、跨站 `fetch` 默认都不带 `Lax` Cookie**，很多「登录态丢失」都是这个原因。
- `SameSite` 只是纵深防御，防 `CSRF` 仍需 token 或同源校验；部分浏览器对刚设置不到 `2` 分钟的 Cookie 有宽限期，不要依赖。`CSRF` 的攻击原理与完整防护见 [Note 10](/http/notes/No.10)。

### 五、安全前缀

浏览器用前缀强制开发者写出安全的 Cookie，不满足条件时**整条 Cookie 被拒绝**：

| 前缀 | 必须满足 | 目的 |
|--|--|--|
| `__Secure-` | 带 `Secure`，且由安全上下文设置 | 防止明文降级覆盖 |
| `__Host-` | 带 `Secure`、`Path=/`、**且不带 `Domain`** | 锁定到当前主机，防止子域写入覆盖 |

```http
Set-Cookie: __Host-session=abc; Secure; Path=/; HttpOnly; SameSite=Lax
```

### 六、分区 Cookie 与容量限制

- **分区 Cookie（`CHIPS`）**：`Partitioned` 让 Cookie 按「顶级站点」分区，同一个 `iframe` 嵌入到 `a.com` 与 `b.com` 会拿到**两份互不相通**的 Cookie，是第三方 Cookie 受限后的折中方案（`Chrome 114+` 起支持，其他浏览器较晚）。
- **第三方 Cookie 不可作为长期方案**：`Safari` / `Firefox` 默认阻止，`Chrome` 的淘汰计划多次推迟，应优先评估存储访问 API、`Partitioned` Cookie 或第一方代理。
- **容量**：单条约 `4KB`，每个域名约 `50` 条起。Cookie 会随**每个匹配的请求**发送，体积直接影响首字节时间，所以不要把用户信息塞进 Cookie。

### 七、跨源带 Cookie

Cookie 是否发送由 **Cookie 自身规则**决定，`CORS` 只决定「是否允许读取响应」。跨源请求要带 Cookie，需要三处同时满足：

1. 前端显式声明 `credentials: 'include'`（`fetch`）或 `withCredentials = true`（`XHR`）；
2. 服务端返回**具体源**的 `Access-Control-Allow-Origin` + `Access-Control-Allow-Credentials: true`；
3. Cookie 自身允许跨站：通常需要 `SameSite=None; Secure`。

完整规则与失败现象见 [Note 8 · CORS 深入](/http/notes/No.8)。

### 八、`Cookie` 与 `localStorage` 对比

| 维度 | `Cookie` | `localStorage` |
|--|--|--|
| 自动随请求发送 | 是（同源且路径匹配） | 否，需手动放入请求头 |
| 容量 | 约 `4KB` / 条 | 约 `5MB` / 源 |
| 服务端可写 | 是（`Set-Cookie`） | 否 |
| `HttpOnly` 保护 | 支持 | 不支持（`XSS` 可直接读取） |
| 有效期 | 可精确控制 | 永久，需手动清理 |
| 典型用途 | 会话标识、`CSRF` token | 非敏感偏好、缓存数据 |

### 九、排查清单

1. **看不到 `Set-Cookie`**：先看 `Domain` / `Path` / `Secure` / `SameSite=None` 组合是否被浏览器拒绝（`DevTools` → `Application` → `Cookies` 里会直接不显示）。
2. **跨站请求带不上**：检查 `SameSite`、`credentials: 'include'`、`Access-Control-Allow-Credentials`。
3. **`document.cookie` 读不到**：检查是否设置了 `HttpOnly`、`Path` 是否覆盖当前页面。
4. **删不掉**：`Max-Age=0` 时必须与原始 Cookie 的 `Domain` / `Path` **完全一致**，否则删的是另一条。
5. **写入失败（`Application` 面板里根本没有这条 Cookie）**：`SameSite=None` 未带 `Secure`、`Secure` Cookie 由明文页面设置、`__Host-` / `__Secure-` 前缀条件不满足，都会导致**整条 Cookie 被拒绝**而非降级。
