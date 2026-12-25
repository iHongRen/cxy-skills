# 阶段 0：勘察与业务适配

改造前先摸清目标项目，输出一张勘察表；表中的每一项都会影响后续实现。**未查清或存在多种方案的点，先向用户确认。**

## 1. 勘察清单

| 项 | 查什么 | 怎么找 | 记录内容 |
|---|---|---|---|
| 技术栈 | Vue 版本、Element UI 版本、构建工具（webpack 4/5、vue-cli）、样式方案（scss、scoped） | `package.json`、`vue.config.js` | 是否 Vue2 + Element UI 2.x；是否支持 `() => import()` 动态导入 |
| 聊天路由 | 哪些路由是聊天页；path、name、meta.name、组件文件 | `src/router/*.js` 搜聊天关键词 | 每个聊天类型的 `{ key, title, path, routeName }`，作为 `CHAT_ROUTES` 注册表 |
| 聊天页面结构 | 页面根节点类名、三栏（左列表/中聊天/右详情）结构、业务子组件 | 聊天页面 `.vue` | 是否统一为「根类 > 布局容器 > 左/中/右」；根类名（参考实现为 `.privateGroupChat`，内部 `.IMBox / .leftBox / .centerBox / .rightBox`） |
| 聊天模块数量 | 有几个聊页、是否共用子组件、是否共用 socket | `views/` 下聊天目录 | 每个模块单独抽一个 `ChatWorkspace.vue`，共用一个宿主 |
| 宿主挂载点 | 登录后的主布局页（含 `<router-view>` 的页面），路由出口容器 | 全局布局组件 | 如 `home.vue` 的 `.views` 内、`<router-view>` 同级 |
| 顶栏入口位置 | 顶部导航组件、搜索框/按钮区 | 顶栏组件（如 `header.vue`） | 插入位置（参考实现：用户搜索框 `.searchInput` 之后、消息通知 `.msgBox` 之前） |
| 权限机制 | 菜单权限判断方法、权限数据来源、聊天菜单名称 | 全局工具（参考 `$common.findAuthNew(name)`）、登录逻辑 | 权限函数、聊天菜单 key；是否有异步权限（如业务员身份） |
| 事件总线 | 跨组件通信机制 | `main.js`、全局组件 | 参考实现为 `window.eventBus`；无则新建或复用 Vue 实例 |
| 登录用户信息 | 用户标识存放位置与字段（admin_id 等） | 登录逻辑、`sessionStorage` | 读取工具（参考 `util/chatUser.js`，带缓存） |
| WebSocket | 连接封装、登录接口、心跳、重连、消息回调、关闭方法 | `util/*Socket*.js` | 是否单例；是否已有状态订阅；当前连接是否可多处初始化 |
| 接口封装 | 请求方法、baseUrl、接口文件 | `src/api/` | 搜索/列表/文件上传等接口签名，供功能改造对接 |
| 聊天弹窗 | 聊天工作区内的所有 `el-dialog`；哪些带 `append-to-body`、哪些设置 `:close-on-click-modal="false"` | 搜聊天目录 `el-dialog` | 清单（文件 + 用途），区分「常规弹窗」与「必须确认的提示弹窗」 |
| 样式现状 | 全局样式变量、旧聊天色值（如紫色 `#f2e4ff`）、公共样式是否被其他页面复用 | `assets/css/`、聊天组件 scoped 样式 | 需要隔离的范围；可复用的消息/引用组件及其其他调用方 |
| 既有测试 | Jest / vitest 配置、测试目录 | `tests/`、`package.json` | 工具函数与组件测试的放置位置 |

## 2. 业务依赖 → 目标项目映射

本 skill（以及参考实现）里的命名是参考约定。落地时按下表替换；**保持结构不变、命名跟随目标项目**。

| 参考实现依赖 | 作用 | 目标项目替换方式 |
|---|---|---|
| `CHAT_ROUTES`（`floatPrefs.js`） | 聊天类型注册表：`key → { title, path }` | 按目标项目聊天路由填写；`key` 用路由 name 或自定义标识，`title` 与权限菜单名、页面标题一致 |
| `WORKSPACE_LOADERS`（`ChatFloatHost.vue`） | 类型 → 工作区组件懒加载 | 每个聊天模块一个 loader；保持按需加载 |
| `$common.findAuthNew(title)` | 菜单权限判断 | 换成目标项目的权限方法；单一聊天类型可简化为布尔判断 |
| `window.eventBus` | 入口按钮与宿主通信 | 项目已有事件总线则复用；没有则创建全局事件总线并在 `main.js` 挂载 |
| `$route` 监听 | 路由联动 | Vue Router 的 `$route` watch，逻辑不变 |
| `IMSocket.js` 的 `initWebSocket(callback, { login })`、`closeWs()`、`subscribeConnectionStatus()`、`retryConnection()` | 聊天连接与状态订阅 | 适配目标项目 socket 封装：至少提供「初始化/关闭/状态订阅/重试」；若原封装无状态订阅，按 §05 连接状态改造补齐 |
| `getChatUserInfo()` | 读取当前登录用户（`admin_id` 等） | 用目标项目登录态读取方式，建议加简单缓存避免热路径重复解析 |
| 接口文件（`api/imChat.js` 等） | 会话、消息、搜索、文件上传 | 只调用不改协议；新增功能（搜索/文件预览等）复用目标项目已有接口 |
| `$common.ossClient(file, size)` | 图片/视频/文件上传 | 换成目标项目的上传方法；保持「进入待发送区先上传图片、视频/文件发送时上传」的规则可简化，但需一致 |
| `$common.formatFileSize` | 文件大小格式化 | 用项目已有工具，没有则补纯函数 |
| `formatMessageTime`（`util/date.js`） | 会话时间格式化 | 复用目标项目时间工具；注意秒/毫秒时间戳单位 |
| `sanitizeHtml`（DOMPurify） | 消息 HTML 净化 | 必须保留 XSS 净化；没有则引入 DOMPurify |
| `Vue.extend(comp.default \|\| comp)` | 宿主动态渲染懒加载组件 | 保持；Vue2 无异步组件实例复用问题 |
| 路由/菜单权限刷新 | 登录后菜单晚于宿主加载 | 若目标项目存在同样时序，在菜单加载完成后触发权限刷新事件（参考 `nav.vue` 发 `chat-float:permissions-updated`） |

## 3. 必须向用户确认的情形

- 目标项目有多个聊天模块，是否全部接入宿主，还是只接一个。
- 存在异步权限（如按身份判断）时，刷新恢复、入口显隐以哪个为准。
- 没有现成事件总线 / 权限方法 / 连接状态订阅时，采用新增封装还是改造现有模块。
- 历史旧实现（userscript、DOM 搬运、keep-alive hack）是否允许移除。
- 聊天弹窗中哪些必须保留「不可点击遮罩关闭 / 不可 ESC 关闭」（确认类、提示类弹窗）。
- 目标项目是否有 `el-dialog` 视觉/交互 baseline 需要维持（如必须保留直角）。

## 4. 建议的分期

1. **基础版（阶段 0–4）**：抽工作区 + 宿主 + 悬浮窗 + 令牌/弹窗层级。可先交付「有悬浮窗且视觉统一」的最小闭环。
2. **体验版（阶段 5）**：会话列表、消息、输入区、附件、搜索、文件预览、H5 分享、连接状态等逐项改造。每项独立提交，便于回滚。
3. **多类型版**：第二种、第三种聊天模块接入宿主，按 `02` §10 执行。

## 5. 风险预判（改造前就要记下）

- 双实例/双连接：页面与悬浮窗各渲染一份 → 会话串台、消息重复。必须坚持「宿主唯一实例」。
- 样式污染：把令牌/覆盖写到全局 → 影响其他后台页面。所有新规则限定到聊天根类或公共 el 类名。
- 弹窗层级：悬浮窗 `z-index` 形成层叠上下文，未 `append-to-body` 的弹窗被遮罩盖住。
- 复用组件：`MsgDetail`、`quote-msg`、`relayMessage` 等常被其他页面复用，改动需通过 prop 开关或聊天根作用域限定。
- 滚动与媒体异步加载：切会话滚动到底易出现竞态，需要「贴底状态 + 高度监听」方案（见 `05`）。
