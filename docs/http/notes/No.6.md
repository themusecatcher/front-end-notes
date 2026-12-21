# Note 6

<va-back-top />

## HTTPS 与 TLS

`HTTPS` = `HTTP` + `TLS`（历史上是 `SSL`，现已全面弃用）。`TLS` 在 `TCP` 之上提供三个保证，三者缺一不可：

| 目标 | 手段 | 解决的问题 |
|--|--|--|
| **机密性** | 对称加密（`AES-GCM` / `CHACHA20-POLY1305`） | 中间人看不到明文 |
| **完整性** | `AEAD` 认证加密（或早期的 `HMAC`） | 内容被篡改可被发现 |
| **身份认证** | 非对称加密 + `X.509` 证书链 | 确认「对端确实是 example.com」 |

> 混合加密的原因：非对称加密安全但慢，只用于**协商出对称密钥**；真正的数据传输用对称加密。

## TLS 握手：1.2 与 1.3

`TLS 1.2` 一次完整握手（`2-RTT`）：

1. `ClientHello`：`client_random`、支持的套件、`SNI`、`ALPN`；
2. `ServerHello` + `Certificate` + `ServerKeyExchange`（`ECDHE` 临时公钥 + 签名）+ `ServerHelloDone`；
3. 客户端校验证书链与签名，发 `ClientKeyExchange`，双方 `ChangeCipherSpec` + `Finished`；
4. 开始传输对称加密的应用数据。

- 要 **2 个 `RTT`** 才能发数据，`TLS 1.3` 降到 `1` 个。
- `ECDHE` 提供**前向安全**：即使服务器私钥将来泄露，也无法解密历史流量。
- 会话复用可用 `Session ID` 或 `Session Ticket` 跳过完整握手。

`TLS 1.3` 的主要变化：

| 对比项 | `TLS 1.2` | `TLS 1.3` |
|--|--|--|
| 握手耗时 | 2-RTT（恢复时 1-RTT） | 1-RTT（恢复时 0-RTT） |
| 密钥交换 | `RSA` 或 `(EC)DHE` | 仅 `(EC)DHE` |
| 加密套件 | 含 `CBC`、`RC4` 等历史算法 | 仅 `AEAD`（`AES-GCM`、`CHACHA20-POLY1305`） |
| 压缩 / 重协商 | 支持（有 `CRIME` 风险） | 移除 |

::: warning 0-RTT 的重放风险
`0-RTT` 让客户端在第一个包里就带上请求数据，但这些数据可被攻击者截获后**重放**。因此只应对幂等请求（如 `GET`）启用，支付、下单等写操作必须在 1-RTT 之后再发。
:::

## 证书链与校验

浏览器不直接信任网站证书，而是校验一条**信任链**：

```
站点证书（leaf） → 中间 CA → 根 CA（内置在系统/浏览器信任库）
```

校验收敛为几项，任一失败都会拦截：

| 校验项 | 失败时的典型错误 |
|--|--|
| 签名链能追到受信任根 | `ERR_CERT_AUTHORITY_INVALID` |
| 域名匹配（`SAN` 扩展，`CN` 已过时） | `ERR_CERT_COMMON_NAME_INVALID` |
| 在有效期内 | `ERR_CERT_DATE_INVALID` |
| 用途正确（`Key Usage` / `EKU`） | 证书不能用于服务器认证 |
| 未被吊销（`CRL` / `OCSP` / `OCSP Stapling`） | `ERR_CERT_REVOKED` |

::: tip 部署要点
- 必须下发**完整证书链**（站点证书 + 中间 CA），只发站点证书会在部分客户端（尤其是安卓、`curl`）报「无法获取本地颁发者证书」。
- 优先开启 `OCSP Stapling`，避免客户端直连 `CA` 校验带来的延迟与隐私问题。
:::

## SNI 与 ALPN

- **`SNI`**：`ClientHello` 里明文携带目标域名，让一台服务器 / 一个 `IP` 按域名下发不同证书。副作用是域名在链路上可见，可被用于流量分析或阻断（`ECH` 仍在推进）。
- **`ALPN`**：握手时协商应用层协议，`h2`、`http/1.1`、`h3` 的切换就发生在这里，所以「`HTTPS` + `HTTP/2`」几乎是绑定关系。

## HSTS：强制走 HTTPS

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

浏览器收到后，在 `max-age` 内对该域名的所有请求**强制使用 `HTTPS`**，包括用户手动输入 `http://`；`includeSubDomains` 覆盖子域，`preload` 表示申请加入浏览器内置列表。首次访问仍可能走明文（响应头还没拿到），这也是 `preload` 存在的意义。

::: warning 谨慎使用 preload
一旦域名进入浏览器 `preload` 列表，即使之后移除响应头，也要等浏览器版本更新才失效，期间该域名**无法再用 `HTTP` 提供服务**（包括内部调试域名）。
:::

## 混合内容与安全上下文

`HTTPS` 页面加载 `HTTP` 资源会被浏览器按风险分级处理：

| 类型 | 例子 | 浏览器行为 |
|--|--|--|
| **主动混合内容** | `<script>`、`<link rel="stylesheet">`、`<iframe>`、`fetch` / `XHR` | **默认阻止**（可升级时自动升级为 `HTTPS`） |
| **被动混合内容** | `<img>`、`<video>`、`<audio>` | 自动升级或仅告警（各浏览器策略不同） |

处理方式：把资源地址统一改成显式 `https://`（不推荐依赖当前协议的协议相对写法 `//host/path`），或用 `CSP` 的 `upgrade-insecure-requests` 批量升级。

很多前端能力**只在安全上下文**（`HTTPS` 或 `localhost`）中可用，这也是本地开发不受影响的常见原因：

- `Secure` 标记的 `Cookie` 不能在明文页面写入，也不会随明文请求发送；
- `Service Worker`、`Cache API`、`Push API`；
- `navigator.clipboard`、`crypto.subtle`、`getUserMedia`、`Geolocation`、`Web Bluetooth`。

## 性能优化点

| 手段 | 作用 |
|--|--|
| 升级到 `TLS 1.3` | 少一个 `RTT`，套件更简单 |
| 会话恢复（`PSK` / `Session Ticket`） | 回访用户可走 1-RTT 甚至 0-RTT |
| `OCSP Stapling` | 省掉客户端访问 `CA` 的额外请求 |
| 证书链精简 | 减少握手字节数与校验开销 |
| 开启 `HTTP/2` / `HTTP/3` | 复用连接，摊薄握手成本 |
| `HSTS` + `preload` | 省掉 `HTTP → HTTPS` 的 301 跳转 |

::: tip 总结
`HTTPS` 的安全性来自「证书链认证 + 前向安全的密钥交换 + `AEAD` 加密」，性能开销主要来自握手 `RTT`。把 `TLS 1.3`、会话恢复、`OCSP Stapling`、`HTTP/2+` 一起用上，加密几乎不构成性能瓶颈。
:::
