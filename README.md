# cf_proxy — CORS 反向代理网关

部署于 Cloudflare Pages 边缘节点的反向代理服务，用于解决前端跨域（CORS）与资源防盗链问题。支持流媒体断点续传、Referer 伪装与智能降级重试。

> 本项目由腾讯云 EdgeOne Pages 迁移至 Cloudflare Pages，代理逻辑与路由行为与原版保持一致。

## 功能特性

- 标准 URL 代理，绕过 CORS 跨域限制
- 伪装域名代理，强制伪装 Referer / Origin，绕过白名单防盗链（如 Pixiv、B 站等）
- 全开放 CORS：`Access-Control-Allow-Origin: *`
- HTTP 206 Range 断点续传，流媒体切片即播秒缓冲
- 客户端 User-Agent 智能透传，无特征泄漏
- 智能降级重试：命中 403 / 401 / 451 / 404 防盗链状态码时自动切换伪装模式重试
- 301 / 302 / 307 / 308 重定向改写，隐藏真实目标地址
- 支持方法：GET / HEAD / POST / OPTIONS

## 使用方法

假设部署域名为 `https://your-domain.pages.dev`。

### 模式一：标准通用代理

```
https://your-domain.pages.dev/https://example.com/image.jpg
```

模拟浏览器请求代理目标资源，绕过 CORS 跨域限制。上游返回 403/401/451/404 时会自动以伪装 Referer 重试一次。

### 模式二：伪装域名代理

```
https://your-domain.pages.dev/www.pixiv.net/https://i.pximg.net/img-master/img/xxx.jpg
```

强制将 Referer 和 Origin 伪装为指定域名（上例中为 `www.pixiv.net`），用于绕过白名单防盗链。

## 调试响应头

代理响应中包含以下调试头，便于排查问题：

| 响应头 | 说明 |
|---|---|
| `X-Debug-Fake-Referer` | 当前使用的 Referer 伪装策略 |
| `X-Debug-Upstream-IP` | 向上游传递的 IP 链路 |
| `X-Debug-Upstream-UA` | 向上游传递的 User-Agent |
| `X-Debug-Proxy-Status` | 代理层最终响应状态与所用模式 |
| `X-Cache-Status` | 边缘缓存命中状态（HIT 命中 / MISS 未命中） |

## 边缘缓存

代理响应通过 [Cloudflare Cache API](https://developers.cloudflare.com/workers/runtime-apis/cache/) 缓存在边缘节点：

- **命中**：同一 URL 的重复 GET 请求直接从缓存返回，不再回源，并自动支持 `Range → 206` 切片与 `ETag → 304` 协商
- **写入条件**：仅 GET + 200 + 上游未禁止缓存（`no-store` / `no-cache` / `private` / `max-age=0` 的响应不缓存）
- **TTL**：优先沿用上游 `Cache-Control`，上游未提供时默认缓存 1 小时
- **缓存范围**：按数据中心（colo）缓存，各地区首次访问会各自回源一次预热
- 官方确认 Pages Functions 在 `*.pages.dev` 域名上即可使用 Cache API，无需自定义域名

## 本地开发

```bash
npx wrangler pages dev .
```

启动后访问 `http://localhost:8788` 查看首页，代理路径行为与线上一致。

## 部署

### 前置要求

- Node.js 18+
- 已登录 Cloudflare 账号（`npx wrangler login`）
- 已创建 Pages 项目（如 `cors-gateway`），或在 Dashboard → Workers & Pages 中创建

### 部署命令

```bash
npx wrangler pages deploy . --project-name=cors-gateway
```

## 项目结构

```
.
├── _worker.js    # 代理核心逻辑（Cloudflare Pages Advanced Mode）
├── index.html    # 使用说明首页
├── favicon.ico
├── favicon.svg
└── README.md
```

## 技术说明：为什么使用 _worker.js（Advanced Mode）

Cloudflare Pages 常规的 `functions/` 目录 + `_routes.json` 文件路由方案存在一个限制：`_routes.json` 的通配符规则对包含 `//` 的路径（如 `/https://...`）匹配失效，代理请求会被静态资源回退拦截，直接返回首页。

因此本项目采用 [Advanced Mode](https://developers.cloudflare.com/pages/functions/advanced-mode/)（`_worker.js`），由 Worker 接管全部请求：

- 路径匹配 `^/(?:[^/]+/)?https?://` 的请求进入代理逻辑（与原 EdgeOne 路由配置一致）
- 其余请求交给 `env.ASSETS.fetch()` 返回静态资源

## 注意事项

- 禁止代理自身域名（防无限递归），返回 403
- 请求方法白名单：GET / HEAD / POST，其余返回 405
- Cloudflare Pages Functions 免费计划每日 10 万次请求，超出后静态资源仍可访问（Fail open）
- 客户端 IP 通过 `CF-Connecting-IP` 头获取（EdgeOne 为 `request.eo.clientIp`，已替换）
- 请遵守目标网站服务条款，仅供学习与研究使用
