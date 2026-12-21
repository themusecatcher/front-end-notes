# Note 9

<va-back-top />

## 重定向状态码与协商缓存

[Note 3](/http/notes/No.3) 讲了 `301` / `302` / `304`，[Note 1](/http/notes/No.1#http缓存) 讲了强缓存，本文补齐两块最容易混淆的细节：**五个重定向状态码的方法语义差异**，以及 **`ETag` / `Last-Modified` 的协商缓存规则**。

### 一、五个 3xx 重定向

| 状态码 | 语义 | 方法是否保持 | 可缓存 | 典型场景 |
|--|--|--|--|--|
| `301 Moved Permanently` | 永久移动 | **历史实践中可能被改成 `GET`** | 是（浏览器会缓存） | 域名迁移、`http → https` |
| `302 Found` | 临时移动 | **历史实践中可能被改成 `GET`** | 否（浏览器通常不缓存） | 临时维护、A/B 分流 |
| `303 See Other` | 去另一个地址**用 `GET` 查看结果** | **强制改为 `GET`** | 否 | 表单提交后跳转（`PRG` 模式） |
| `307 Temporary Redirect` | 临时移动 | **必须保持原方法与请求体** | 否 | 临时迁移一个 `POST` 接口 |
| `308 Permanent Redirect` | 永久移动 | **必须保持原方法与请求体** | 是 | 永久迁移 `POST` 接口 / 域名 |

::: tip 为什么 `301` / `302` 不可靠
`HTTP/1.0` 时代规范只允许 `GET` / `HEAD` 做重定向，很多客户端在收到对 `POST` 的 `301` / `302` 时会自行改发 `GET`（并丢掉请求体）。`307` / `308` 就是为了消除这种歧义而新增的。
:::

**选择建议**

- 永久换域名、且只涉及 `GET`：用 `301`（`SEO` 权重转移）。
- 永久换域名、但可能收到 `POST`：用 `308`。
- 表单提交成功后跳转到结果页：用 `303`（配合 `PRG`，避免刷新重复提交）。
- 临时维护、需要保留 `POST` 语义：用 `307`。

### 二、协商缓存的两个校验器

当强缓存过期（或请求带了 `Cache-Control: no-cache`），浏览器会带上校验器向服务端「问一句」：资源变了没有？

| 校验器 | 请求头 | 响应头 | 精度 | 说明 |
|--|--|--|--|--|
| `ETag` | `If-None-Match` | `ETag` | 字节/版本级 | 更精确，优先级更高 |
| `Last-Modified` | `If-Modified-Since` | `Last-Modified` | 秒级 | 受服务器时钟影响，也可能因「内容变了但时间没变」而漏更新 |

**强校验器与弱校验器**

```http
ETag: "33a64df5"        # 强校验器：字节级完全一致
ETag: W/"33a64df5"      # 弱校验器：语义等价即可（W/ 表示 weak）
```

- 弱校验器不能用于 `If-Range`（断点续传），因为它无法保证分段内容与整段内容字节一致。
- 同时存在 `If-None-Match` 与 `If-Modified-Since` 时，服务端**必须以 `If-None-Match` 为准**。

**服务端生成 `ETag` 的两种方式**

| 方式 | 特点 |
|--|--|
| 内容哈希（`md5` / `sha` 片段） | 内容变则变，多机部署一致，推荐 |
| `nginx` 默认的 `mtime + size` | 轻量，但**多台机器 mtime 不同会导致 `ETag` 不一致**，负载均衡下会退化为 `200` 全量响应 |

::: warning 多机部署的隐性失效
静态资源走多台 `Nginx` 时，如果 `ETag` 基于文件 `mtime`，用户每次命中不同机器都会拿到不同 `ETag`，协商缓存形同虚设。此时应改用内容哈希（或统一构建产物的 `mtime`），而不是关掉 `ETag`。
:::

### 三、`304 Not Modified` 的响应规则

服务端确认未修改时返回 `304`：

```http
HTTP/1.1 304 Not Modified
ETag: "33a64df5"
Cache-Control: public, max-age=3600
Vary: Accept-Encoding
Date: Wed, 18 Nov 2026 08:00:00 GMT
```

- **不能带响应体**（`Content-Length` 通常也不出现）；
- 应重复携带 `ETag`、`Cache-Control`、`Vary` 等缓存元信息，浏览器的缓存副本会用它更新元数据；
- 浏览器收到 `304` 后**直接复用本地副本**，不再下载内容。

### 四、条件写请求（乐观锁）

同一套校验器还能用于「防止并发覆盖」：

| 请求头 | 含义 | 不满足时 |
|--|--|--|
| `If-Match` | 只有当前 `ETag` 与给定值一致才执行 | `412 Precondition Failed` |
| `If-None-Match: *` | 只有资源**不存在**时才执行（用于创建） | `412` |
| `If-Unmodified-Since` | 资源在该时间后未被修改才执行 | `412` |

```http
PUT /api/docs/1 HTTP/1.1
If-Match: "33a64df5"
Content-Type: application/json

{ "title": "新标题" }
```

### 五、`Vary`：让缓存按维度区分

`Vary` 声明「响应的内容取决于哪些请求头」，缓存必须按这些头分别存储：

```http
Vary: Accept-Encoding, Accept-Language
```

- 漏写 `Vary: Accept-Encoding` 可能导致「压缩版被当成未压缩版」下发；
- `CORS` 动态回写源时必须 `Vary: Origin`，否则 `CDN` 会串源；
- `Vary: *` 表示不可缓存（等价于禁用共享缓存），慎用。

### 六、`immutable` 与 `stale-*`

**`immutable`**：告诉浏览器「在这个有效期内，就算用户刷新也不要发起协商请求」。

```http
Cache-Control: public, max-age=31536000, immutable
```

必须配合**文件名带内容哈希**（如 `app.9f2c1a.js`）。否则一旦发版，用户刷新也拿不到新文件。

**`stale-while-revalidate` / `stale-if-error`**（`RFC 5861`）：

```http
Cache-Control: max-age=60, stale-while-revalidate=600, stale-if-error=86400
```

| 指令 | 行为 |
|--|--|
| `stale-while-revalidate=600` | 过期后 `600` 秒内先用旧副本响应，同时后台异步更新 |
| `stale-if-error=86400` | 源站报错（`5xx` / 超时）时，`24` 小时内继续用旧副本兜底 |

两者能显著改善「首屏速度」与「源站抖动时的可用性」，但**不适合金融、库存等强一致数据**。

### 七、常见误区

| 误区 | 事实 |
|--|--|
| `no-cache` = 不缓存 | 会缓存，但**每次使用前必须协商验证** |
| `no-store` 与 `no-cache` 等价 | `no-store` 是**完全不存储**，更高一级 |
| `max-age=0` = 不缓存 | 立即过期但**可存储**，效果接近 `no-cache` |
| 强缓存命中也会有请求 | 命中时不发请求，`DevTools` 显示 `from disk cache` / `from memory cache` |
| 按 `F5` 会绕过所有缓存 | `F5` 对主文档会带 `Cache-Control: max-age=0` 触发协商；`Ctrl/Cmd + Shift + R` 才会带 `no-cache` 强制刷新 |
| `304` 说明「没请求」 | 有请求、无响应体，仍消耗一个 `RTT` |
| 只要设了 `ETag` 就会走协商 | 强缓存未过期时浏览器根本不会发请求，协商只在过期或强制刷新时发生 |

### 八、缓存决策顺序

```
1. 是否有 Cache-Control / Expires（强缓存）？
   ├─ 是且未过期 → 直接使用本地副本（不发请求）
   └─ 否或已过期 ↓
2. 是否有 ETag / Last-Modified？
   ├─ 有 → 发条件请求（If-None-Match / If-Modified-Since）
   │        ├─ 304 → 复用本地副本并更新元信息
   │        └─ 200 → 使用新响应并写入缓存
   └─ 无 → 发普通请求，按响应头决定是否缓存
```

::: tip 静态资源的最佳实践组合
`HTML` 用 `no-cache`（每次协商，保证发版即时生效）；带哈希的 `JS` / `CSS` / 图片用 `max-age=31536000, immutable`（一年强缓存，靠改文件名失效）。这样既不会「发了版用户看不到」，也不会「每次刷新都重新下载资源」。
:::
