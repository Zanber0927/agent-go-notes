# 附录 A：前后端分离实操清单 + HTTP 状态码速查（12-29 课堂原话整理）

> 性质：**附录**，不计入正式课时。来源是 12-29 课堂上老师口头布置的原话（不是录音笔笔记），内容包括：把 `internal/view` 拆到 `web/`、Vue3 重构、昨天的 HTTP 状态码作业。
> 对应的正式两课是 [第 13 课](./13-登录流程与登录态与Cookie.md)（登录流程与 Cookie 登录态）与 [第 14 课](./14-RESTful改造与雪花算法与脱敏.md)（RESTful 改造、雪花 user_id、加密脱敏）。
> 这里保留两样老师课上布置、正式笔记里只点到为止的东西：**① 前后端分离的分步操作 / 验收清单；② HTTP 状态码作业的完整答案。**

## 本附录要点

- 前后端分离的任务一句话：**把 `internal/view` 里的前端内容拆到根目录 `web/`，再用 Vue3 重写现有页面**；请假的同学按「新建 `web/` → 搬 `view` → Vue3 重构」三步追进度（第 14 课开头也重申了一遍）。
- HTTP 状态码作业：**301 / 302 各代表什么**，以及 1xx–5xx 各类的常考码——本附录末尾给出完整答案。

## 一、今日任务：一句话讲清要干什么

```
根目录新建 web/  →  把 internal/view 里的前端内容拆/搬到 web/  →  用 Vue3 重构现有页面
```

具体到项目（投票页），就是把原来后端模板渲染的页面，重写成 Vue3 的三个页面：

| 原 `internal/view` 里的页面 | 重构后 `web/src/views/` | 路由 |
|---|---|---|
| 登录页模板 | `Login.vue` | `/login` |
| 投票列表模板 | `VoteList.vue` | `/vote-list` |
| 投票详情模板 | `VoteInfo.vue` | `/vote-info/:id`（或 `/vote-info?id=`） |

### 给 AI 的指令（可直接照抄）

> 我们要做前后端分离。在项目根目录下创建 `web` 文件夹，用 Vite + Vue3 初始化前端工程；把 `internal/view` 里的所有页面内容拆出来，用 Vue3 单文件组件（`.vue`）重构现有页面：登录页、投票列表页、投票详情页。页面数据改为调用后端接口获取，接口统一走 `/api` 前缀；在 `vite.config.js` 配置 `server.proxy`，把 `/api` 代理到后端 `http://localhost:8080`。页面路由用 vue-router，登录后跳回进入登录页之前的页面。重构完成后删除 `internal/view` 目录，确认后端不再渲染 HTML 模板。

## 二、分步操作（照着做）

### Step 1：建前端工程

```bash
# 在项目根目录
npm create vite@latest web -- --template vue
cd web
npm install
npm install vue-router axios
npm run dev          # 默认 http://localhost:5173
```

### Step 2：搬 view 的内容

- 读一遍 `internal/view/` 下的模板：哪块是「登录表单」、哪块是「投票列表循环」、哪块是「选项 + 投票按钮 + 统计」。
- 模板里的 HTML 结构直接抄进 `.vue` 的 `<template>`；
- 后端模板语法换成 Vue 语法（对照表见下节）；
- 模板里引用的 CSS / JS / 图片放进 `web/src/assets/` 或 `web/public/`。

### Step 3：Vue3 重构对照表

| 原 `view` 模板写法 | Vue3 写法 |
|---|---|
| `{{ .title }}`（Go 模板变量） | `{{ title }}`（`ref` / `reactive` 里的响应式数据） |
| `{{ range .options }} ... {{ end }}` | `v-for="opt in options" :key="opt.id"` |
| `{{ if .isLogin }} ... {{ end }}` | `v-if="isLogin"` / `v-else` |
| `<input name="username">` | `v-model="form.username"` |
| `<form method="post" action="/login">` | `@submit.prevent="onSubmit"` + `axios.post('/api/login', form)` |
| `<a href="/vote-info?id=1">` | `<router-link :to="'/vote-info/' + v.id">` |
| 后端 `redirect` / `c.ServeFile` | `router.push('/vote-list')`、`import img from '@/assets/...'` |
| 验证码 `<img src="/captcha">` | `<img :src="captchaUrl" @click="refreshCaptcha">`（后端返回 base64 就直接绑） |

### Step 4：路由 + 登录态跳转

```js
// web/src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/vote-list' },
    { path: '/login', component: () => import('../views/Login.vue') },
    { path: '/vote-list', component: () => import('../views/VoteList.vue') },
    { path: '/vote-info/:id', component: () => import('../views/VoteInfo.vue') },
  ],
})

router.beforeEach((to) => {
  // 需要登录的页面：未登录 → 去 login，并记下从哪来
  if (to.path !== '/login' && !localStorage.getItem('token')) {
    return { path: '/login', query: { redirect: to.fullPath } }
  }
})
export default router
```

登录成功后：`router.replace(route.query.redirect || '/vote-list')`（没有上一页就回列表，对应第 12 课的跳转规则）。

### Step 5：Vite 代理（前后端联调不跨域）

```js
// web/vite.config.js
export default defineConfig({
  plugins: [vue()],
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        // 后端路由如果没带 /api 前缀，就加一行 rewrite: p => p.replace(/^\/api/, '')
      },
    },
  },
})
```

### Step 6：收尾

- 删除 `internal/view`，检查后端不再 `LoadHTMLGlob` / 渲染模板；
- 后端只需要吐 JSON（统一 `{code, msg, data}`，见第 12 课）；
- 重新 `go run` + `npm run dev`，走一遍验收清单。

## 三、验收清单（一个一个打勾）

- [ ] `http://localhost:5173` 能打开登录页，样式、图片正常加载；
- [ ] 验证码图片能显示，**点击能自动刷新**；
- [ ] 输入正确账号密码 + 验证码 → 登录成功，跳到「进入 login 之前那一页」；
- [ ] 直接访问 `/vote-info/1` 未登录 → 被拦到 `/login?redirect=/vote-info/1`；
- [ ] 投票列表能拉到数据并循环渲染；
- [ ] 投票详情能提交，提交后统计数字变化；
- [ ] 连续点 11 次验证码 → 出现「你的操作太快了 / 你已被限流」提示；
- [ ] **刷新** `/vote-list` 不报 404（history 模式需要后端或 Nginx 回退到 `index.html`）；
- [ ] 后端 `internal/view` 已删除，8080 不再返回 HTML。

## 四、常见坑

| 现象 | 原因 | 解法 |
|---|---|---|
| 页面 404 / 空白 | 路由 history 模式刷新页面，请求打到后端 | 后端加 fallback：非 `/api` 请求返回 `index.html`；或改 `createWebHashHistory` |
| 接口 404 / CORS | 忘了配 proxy，或接口没带 `/api` 前缀 | 检查 `vite.config.js` 的 proxy 和 axios `baseURL` |
| 图片、CSS 404 | 原来相对 `/static/...` 路径，搬到 `src/assets` 后路径变了 | 用 `import` 引入，或放 `public/` 用 `/xx.png` 访问 |
| `{{ }}` 被原样显示 | 还留在后端模板里，没搬进 `.vue` | 确认文件在 `web/src/views/*.vue` 里 |
| 登录了还跳回 login | 前端没存 token / 守卫判断的是 cookie | 登录成功把 token 存 `localStorage`（或确认 cookie 带上） |
| `v-model` 改不动数据 | 数据是 props 传进来的 | 用 `ref` 声明在组件内，或用 `computed` 的 getter/setter |

## 五、作业回顾：HTTP 状态码

> 老师原话：「昨天有个课后作业，问这个 HTTP code 对吧，都有什么意义？比如 301、302 都代表什么意思，可以提前准备准备看一看。」

### 1. 五类总览

| 类别 | 含义 | 谁的问题 | 代表码 |
|---|---|---|---|
| **1xx** | 信息提示（继续处理） | — | 100 Continue、101 Switching Protocols（WebSocket 握手） |
| **2xx** | 成功 | — | 200 OK、201 Created、204 No Content |
| **3xx** | 重定向 | 客户端要再去别处 | 301、302、303、304、307、308 |
| **4xx** | 客户端错误 | 请求方 | 400、401、403、404、405、408、429 |
| **5xx** | 服务端错误 | 服务端 | 500、502、503、504 |

### 2. 必背的十几个

| 码 | 名称 | 含义 / 场景 |
|---|---|---|
| 200 | OK | 请求成功 |
| 201 | Created | 资源创建成功（注册、新增） |
| 204 | No Content | 成功但没有响应体（删除、预检） |
| **301** | **Moved Permanently 永久重定向** | 资源**永久**搬家（换域名、http→https）；浏览器和搜索引擎会记住，下次直接去新地址；**会被缓存**，慎用 |
| **302** | **Found 临时重定向** | 资源**临时**换位置；下次仍访问老地址；登录跳转、活动页常用 |
| 303 | See Other | 看别的地址（通常用 GET 去拿结果），POST 之后跳转用 |
| 304 | Not Modified | 协商缓存命中，内容没变，用本地缓存 |
| 307 | Temporary Redirect | 临时重定向，**保证方法不变**（POST 还是 POST） |
| 308 | Permanent Redirect | 永久重定向，**保证方法不变** |
| 400 | Bad Request | 参数错、格式错、JSON 解析失败 |
| 401 | Unauthorized | **未登录 / 未认证**（名字有误导，其实是「没认证」） |
| 403 | Forbidden | 已认证但**没权限** |
| 404 | Not Found | 资源不存在（也常被用来隐藏真实原因） |
| 405 | Method Not Allowed | 路径对但方法不对（只允许 GET 却 POST） |
| 409 | Conflict | 冲突（用户名已存在、投票重复） |
| 429 | Too Many Requests | **请求太多，被限流**（我们项目的限流标准码） |
| 500 | Internal Server Error | 服务端代码炸了（空指针、panic） |
| 502 | Bad Gateway | 网关/反向代理收到上游的无效响应（后端挂了、没起来） |
| 503 | Service Unavailable | 服务暂不可用（过载、维护、被限流时有人也这么用） |
| 504 | Gateway Timeout | 网关等上游超时（后端太慢） |

### 3. 301 vs 302（今天老师点名的）

| | 301 | 302 |
|---|---|---|
| 全称 | Moved Permanently | Found |
| 语义 | **永久**搬家 | **临时**跳转 |
| 会不会被记住 / 缓存 | 会（浏览器、搜索引擎更新索引） | 默认不永久缓存 |
| 典型场景 | 换域名、http 跳 https、改 URL 结构 | 未登录跳登录页、活动临时页 |
| 对 SEO | 权重传给新地址 | 不传 |
| 一句话记 | 「已永久搬家，请更新地址簿」 | 「暂时不在，先到这边」 |

> 课堂原话把 301/302 说反了（说成「301 暂时转移、302 永久转移」）；按标准答案：**301 永久、302 临时**。想再稳一点，就补一句：**307/308 是方法不变的版本**（302 历史实现里有些客户端会把 POST 改成 GET，303 则明确要求改成 GET）。

### 4. 面试怎么答

别只丢「200 成功、404 找不到」，按这个结构答：

1. 先按 1xx–5xx 五类说清含义：**信息 / 成功 / 重定向 / 客户端错 / 服务端错**；
2. 每类举 2–3 个代表码（3xx 必说 301/302，4xx 必说 401/403/404/429，5xx 必说 500/502/504）；
3. 补两句项目里的取舍：**业务 code 与 HTTP 状态码分开**（HTTP 恒 200 或按语义返回，团队统一）、**限流返回 429 + Retry-After**。

## 六、下一步

今天把前后端分离跑到验收清单全绿，接下来本项目的重头戏还在后面：

1. **Redis**：协议、缓存一致性（Cache-Aside、延迟双删）、缓存穿透 / 击穿 / 雪崩；
2. **MySQL**：投票计数的异步更新 / 异步落库；
3. **业务安全**：一人一票、防刷票、越权、接口幂等。

## 参考

- [IANA HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes)
- [RFC 6585 §4: 429 Too Many Requests](https://datatracker.ietf.org/doc/rfc6585/)
- [RFC 9110: HTTP Semantics §15.4 Redirection](https://www.rfc-editor.org/rfc/rfc9110#section-15.4)
- [Vue3 官方文档](https://cn.vuejs.org/)
- [vue-router 官方文档](https://router.vuejs.org/zh/)
- [Vite: server.proxy](https://vitejs.dev/config/server-options.html#server-proxy)
- [MDN: HTTP 重定向](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Redirections)