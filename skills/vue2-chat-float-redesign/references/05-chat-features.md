# 阶段 5：聊天功能与 UI 改造清单

本阶段按模块推进，每项独立提交、独立回归。以下「参考」指 cxt-cloud.manager 的实现，落地时按目标项目结构调整。

## 1. 会话列表（`leftList.vue`）

- 搜索：`el-input` 使用 `prefix-icon="el-icon-search"` 左侧图标；`@input` 触发（不用 watch，避免切换分组程序性清空时重复触发）；防抖约 300ms；有内容时 suffix 显示清除图标 `el-icon-circle-close`，点击立即清空并恢复当前分组/列表（同时保证防抖回调早退不重复请求）；无结果用空态不弹提示。
- 搜索区 `.searchBox { padding: 12px 8px 8px }`，高度约 56px；右侧「一键已读」图标固定尺寸（如 `flex: 0 0 auto; width/height 18px`）防止在 flex 中被压缩。
- 一键已读：有未读才可点（无未读时 `is-disabled` 且入口直接返回）；点击先确认弹窗（`customClass: 'chat-message-box'`，文案「确定将全部未读消息标为已读吗？」），确认后才设置 loading 并请求；成功 `$message.success('已全部标为已读')`。
- 会话项两行结构：`[头像(含未读角标)] [名称(flex:1 省略) + 置顶小图标 + 时间/更多按钮同位区] / [摘要 flex:1 省略 + 状态]`。
  - 移除常驻「班级」「置顶」角标与悬停置顶按钮；置顶状态用名称前 12px `el-icon-top` 小图标。
  - 时间第一行右侧（12px 三级色），hover 时 `visibility: hidden` 保留占位并显示「更多」按钮（`opacity` 过渡）；更多按钮打开与右键相同的菜单（班级）或 `el-dropdown`（财客服）。
  - 摘要用 `sanitizeHtml` 净化后 `v-html`；置顶/取消置顶复用现有接口与列表更新逻辑；按钮样式用 `type="primary" plain` 对齐主题蓝。
  - 会话名 `color: #000000`（纯黑）；财客服摘要行状态：`[转接]` chip（橙 `#e6a23c`）、未读红色加粗、已读三级色弱化。
- 置顶/取消置顶同时出现在右键菜单（按 `sort === 1` 互斥渲染），点击菜单项先 `hideMenu()` 再调用包装方法，避免事件对象被当参数传入。
- 未读汇总：`getUnreadTotal()` 按会话 key 去重汇总已加载会话未读；`openSession(session)` 由宿主「新消息」跳转调用。
- 空态用 `ChatEmptyState` 并在列表区域垂直居中；「加载中...」保留。
- 列表加载态用骨架屏；列表容器改纵向 flex（滚动区 `flex: 1 1 auto; min-height: 0`），底部按钮区 `flex: 0 0 auto`（适配窄列宽，见 `03` §6）。
- 学员栏搜索：同样 `prefix-icon` + `@input` 防抖约 300ms（切换班级时先 `cancel()` 防抖），`clearable` 或清除按钮按需；搜索框左右 8px 留白；「学分发放记录」链接加 `margin-right: 8px`。
- 学员栏头像点击与昵称一致：头像绑定与昵称相同的点击方法（如 `person_type == 5` 才打开用户信息）。

## 2. 分组栏（`chatGrouping.vue`）

- 行内结构：`[图标] [名称 flex:1 省略 + title] [未读胶囊] [右侧 meta: 数量 / 更多按钮同位]`。
  - 系统分组（`classification_id` 为 `all`/`top`）用固定图标且不可拖拽/不可右键；普通分组用可拖拽提示图标。
  - 未读自绘红色胶囊（`min-width 18px; height 18px; border-radius 9px; 11px`，`>99` 显示 `99+`），不用 `el-badge` 绝对定位。
  - 数量 12px `tabular-nums`；hover 时数量 `visibility: hidden` 显示「更多」按钮（调用 `$refs.xxx.showMenu(event, item)` 复用右键菜单）。
- 系统分组与普通分组之间加分隔线（在首个普通分组项用伪元素，不往 `draggable` 里插节点）。
- 选中态：左侧 3px 主题蓝指示条（`::before`）+ 浅蓝底 + 主文字色加粗。
- 折叠态 50px：只显示居中图标、隐藏滚动条；未读角标定位在分组项内部右上角（避免被列表裁剪）；tooltip 显示完整名称。
- 标题栏 44px 与搜索区/会话标题栏对齐；折叠按钮 24×24 定位在左侧；拖拽动画 200ms。
- 底部按钮：新建分组 `type="primary" size="small"`，分组操作日志 `type="primary" plain size="small"`，等宽、可换行。
- 背景用 `--chat-bg-subtle`，hover 用 `--chat-bg-active`（在浅灰底上更明显）。

## 3. 消息展示（`chat.vue` + `MsgDetail.vue` + `quote-msg.vue`）

- 左右气泡：学员（左）白底 + 细边框，管理员（右）浅蓝底 `--chat-accent-soft` + 浅蓝边框，文字默认 `--chat-text-primary`；**自定义字体颜色 `font_color` 优先级高于气泡默认色**；发送后本地回显消息也要带上当前 `font_color`（补齐发送链路）。
- 链接：聊天工作区内正文链接统一主题蓝（覆盖 `getUrl()` 生成的内联颜色，作用域内 `!important`），含普通文本、@、公告、引用块；其他复用页面不受影响。文本/引用链接 `target` 保留并在新标签打开（`rel="noopener"`）。
- 宽度自适应：`.msgContent { flex: 1 1 auto; min-width: 0 }`；气泡 `max-width: min(500px, calc(100% - 8px))`；图片 200px、卡片 300px 上限并随容器收缩；语音宽度按时长在 80–240px 内计算。
- 卡片类（分享、课程、合集、文件、视频、聊天记录等）统一边框 `--chat-border`、圆角 `--chat-radius-md`、标题两行省略、封面 `object-fit: cover`；公告商品列表等内联固定宽度改弹性。
- 系统消息：统一归类（入群 3、撤回类 4/12/64、被警告 65、会话结束 81）居中浅灰/浅色胶囊，不落入普通消息行；保持原有可见性规则与撤回「重新编辑」逻辑。
- 昵称与标签（对齐客户端 NameTitle，参考值）：昵称默认 `#666`（封禁/禁言时主题蓝 `#2883E0`）；头衔描边小标签 9px/3px 圆角/高 16px（老师 `#4c94f1`、班长/助教/班班 `#f78126`），去掉括号与前缀 `--`；认证名白字 + 自定义底色（空则 `#2883E0`）；学号白字橙底 `#f39c19`；己方消息名行 `row-reverse`。小字号标签上下内边距做光学居中（上 2 下 0）。
- 引用块（`quote-msg.vue`）：新增 `showSender` prop（默认 `false`），聊天页开启后在顶部统一显示被引用发送者（空或撤回不显示），移除各分支内联「昵称：」；样式为左侧 2px 主题蓝竖条 + `--chat-bg-subtle` 底 + 圆角；内容最多两行省略；可点击类型 hover 手型，纯展示类型不设手型；样式限定在聊天根作用域，不改组件内 scoped 与其他复用页面。
- 多图查看：按消息顺序收集图片 URL（图片、表情、公告图、引用图、文本内嵌 `<img>`，排除不可见/已删除），通过 prop 传入共用组件（默认空数组保持原单图行为），统一用 `el-image` 预览定位；文本内嵌图片用事件委托拦截点击。
- 多选：统一渲染 checkbox，用 `disabled` 表达不可选（保留原可选判断）；样式为圆形空心、选中主题蓝；底部操作栏图标统一 16×16 并垂直居中。
- 右键菜单：统一到 `.privateGroupChat #contextmenuStyle`（见 `04` §3）；`e-vue-contextmenu` 点击外部不可靠，新增 `util/chatContextMenu.js`，在 document 捕获阶段监听 `pointerdown/mousedown/mouseup/click`，关闭聊天根内打开的 `.ctx-menu-container`，并仅吞掉关闭菜单那一次主键点击的后续事件；监听用引用计数共享，工作区 `mounted` 绑定、`beforeDestroy` 解绑。
- 滚动：见 `04` §6。
- 消息列表加载：骨架屏；`@我`/新消息提示、加载更高等样式中性化。
- 文本内嵌链接、引用块内容、撤回/删除态、XSS 净化（`sanitizeHtml`）都要回归。

## 4. 输入区与附件（`chat.vue` + `textareaSen.vue` + 工具函数）

- 高度可拖动：`.sendBox` 顶部 6px 拖动热区（`cursor: ns-resize` + hover 高亮）；`util/chatInputResize.js` 纯函数：
  `DEFAULT_INPUT_HEIGHT 240`、`MIN_INPUT_HEIGHT 160`、`MAX_INPUT_RATIO 0.7`、`MIN_MSG_HEIGHT 120`；
  `getMaxInputHeight(h) = max(160, min(floor(h*0.7), h-120))`；`clampInputHeight` 限制范围；`getTextareaHeight(sendBoxHeight, hasCitation, hasPending, btnBoxHeight)` 处理引用与待发送附件的占位扣减（有引用 -42、有附件 -54、两者 -86；工具栏换行高度从编辑区扣除）。
  `.msgListBox` 高度用 `calc(100% - ${sendBoxHeight}px)` 联动；容器高度变化用 `ResizeObserver`（兜底 `window.resize`）。
- 编辑区无边框（去掉 `textareaSen` 外框），聚焦用 `.sendMsg:focus-within` 外环；`.sendBox` 内纵向 flex：`.btnBox { flex: 0 0 auto }`、`.sendMsg { flex: 1 1 auto; min-height: 0 }`，发送按钮绝对定位右下角不再被裁切。
- 工具栏单行自适应：按聊天区宽度（`ResizeObserver`）切换紧凑类，阈值按实际图标数校准（参考：班级约 390px、财客服约 470px）；紧凑态图标 28/26px、间距 2px、`@ALL` 胶囊收窄、按钮 `padding: 4px 6px`，确保 360px 聊天区仍单行。财客服「转接/结束会话」由绝对定位改为 flex 项（`margin-left: auto`）。
- 工具栏弹窗：统一 `popper-class="chat-toolbar-popover chat-toolbar-popover--<类型>"`，样式集中在 `chat-ui.scss` 的 `.chat-toolbar-popover`（在根上重置令牌）；触发图标打开时 `is-active` 浅蓝底；表情/语音/课程/快捷回复/字体颜色弹窗统一圆角与交互。
- 字体颜色：预定义色块网格 + 自定义取色入口（隐藏原生 `<input type="color">`），选完调用原 `changeColor` 并关闭弹窗；A 图标改为内联 SVG，底部色条绑定当前颜色。
- 占位 placeholder：结合 `text-change` 与 `compositionstart/compositionend`，中文拼音组字期间隐藏 placeholder；清空用 `quill.setText('')` 触发 `text-change`。
- 图片粘贴/拖拽净化：用 DOMPurify 白名单（仅 `img` 与 `src`，协议限 `http(s)`/`blob`）。
- 统一附件模型（`pendingAttachments`）：
  - 项 `{ id, kind: 'image' | 'video' | 'file', file, url, name, size, width, height, duration, msgtype }`。
  - 图片进入时校验、压缩（GIF 类按业务配置不压缩）、读宽高、上传 OSS 后入列；视频/文件只做本地校验与读元数据，发送时才上传。
  - `util/chatAttachment.js`：按聊天类型配置 `ATTACHMENT_RULES`（图片/视频/文件扩展名、大小上限、提示文案）；`classifyAttachmentFile` 以扩展名（小写）为主、图片可 MIME 兜底；`validateAttachmentFile` 返回 `{ ok, message }`；`resolveFileMsgType` 映射文件消息类型。
  - 拖放（`drop`）与工具栏选择共用 `handleIncomingFiles(files)`：`sendDisabled` 时忽略；逐项校验并提示，无效项跳过不影响有效项；成功加入后清引用。
  - 待发送预览 `.pending-images` 保留容器类名：图片 36px 缩略图；视频/文件 36px 卡片（图标 + 文件名省略 + 大小 + 删除按钮），高度与图片项一致以不打破输入区占位扣减。
  - 发送：按顺序逐个处理，成功即从列表移除；失败提示并保留该项供重试，继续处理下一个；视频发送前提示一次「视频审核中,请稍后」；全部附件后发送文字/@/引用；发送中 `sendDisabled` 防重复；切换会话、选引用、发送完成、销毁时 `clearPendingAttachments()`。
  - 发送/上传期间按钮禁用；失败与网络异常统一提示并恢复状态。

## 5. 聊天记录搜索（`ChatRecordSearchDialog.vue`）

- 入口：聊天区顶部标题栏右侧搜索图标（有会话 + 有搜索权限时显示），悬浮窗复用工作区自动拥有。
- 共用弹窗组件 props：`visible`（`.sync`）、`mode`（`group | private | service`，按模块扩展如群发单聊）、`groupId`、`memberId`。
- 接口按会话类型分派（复用项目已有接口，不新增后端）；分页用 `last_msg_id`（不用 `curpage`/`total_num`），是否加载完看返回条数 `< pagesize` 或 `has_more_older`。
- 结果消息样式对齐「合并转发消息」：抽取共享 `ForwardMessageItem.vue` 供转发弹窗与搜索弹窗复用；保留搜索特有字段（角色标签、禁言昵称标红、引用消息）；`msg_event`/`msg_detail.type` 统一字符串比较；点击结果不跳转。
- 筛选条件按模式显示（群聊：关键词 + 发送人 + 时间范围；其他：关键词）；切换会话/关闭/重置时清空条件与结果。
- `el-dialog` + `append-to-body` + `custom-class="chat-dialog"`，宽约 1000px、`top="5vh"`、结果区 70vh（最大 660px）内部滚动。

## 6. 文件消息在线预览（`FilePreviewDialog.vue` + `util/filePreview.js`）

- 点击文件卡片（四处渲染：主消息、引用消息、转发记录、上下文弹窗）由直接下载改为打开预览弹窗，弹窗标题栏始终提供「下载」按钮（原链接触发）。
- `util/filePreview.js`：`getFileCategory(filename)`（pdf/txt/docx/xlsx/pptx/unsupported，`xls` 归 xlsx，`doc/ppt/ebk/sp/tn6/zip` 不支持）；`isHttpUrl(url)` 仅允许 http(s)；`decodeText`（UTF-8 严格 → GBK 回退）。
- 本地预览：先 `fetch(url)` 取数据再展示（避免 iframe 直接打开触发下载）：
  - pdf → Blob + `URL.createObjectURL` 放 iframe，关闭/切换时 `revokeObjectURL`；
  - txt → 解码纯文本；xlsx/xls → 已有 `xlsx` 库 `sheet_to_html`，多 sheet tab；
  - docx → 动态 `import('docx-preview/dist/docx-preview.js')` + `renderAsync`；pptx → 动态 `import('pptx-preview')`。
- 状态：loading / error / too-large（>50MB）/ unsupported / success；`unsupported` 不发请求；加载用自增 `loadId` 丢弃过期结果。
- 弹窗 `append-to-body` + `custom-class="chat-dialog file-preview-dialog"`，宽 900px 且 `max-width: 92vw`，高 `calc(100vh - 80px)` 且 `max-height: 900px`。
- webpack 4 注意：`docx-preview@0.4.1` 只有 `exports` 无 `main`，需深路径引入并在 `vue.config.js` 的 `transpileDependencies` 加入 `docx-preview`（可选链语法需转译）。

## 7. 分享链接 H5 弹窗（`ShareH5Dialog.vue` + `util/shareH5.js`）

- 仅 `msgType=50` 分享消息且 URL 满足白名单时变为可点击：`new URL(url).origin` 严格等于指定 H5 域；`ActId` 兼容普通 query 与 hash query（hash 优先）；未出现或为允许值（如空/`0`/`25`）才放行。
- 四处卡片接入（主消息/引用/转发记录/上下文弹窗），每处一个弹窗实例，点击时记录 `url`/`title` 再打开；不可点击时无指针样式、无事件。
- 弹窗宽 390px、高 `calc(100vh - 80px)` + `max-height: 844px`、`el-dialog` + `append-to-body`（`custom-class="chat-dialog"`），主体 `padding: 0`，`iframe` 仅在打开时渲染（`v-if="visible"`）。

## 8. 视频/图片比例

- 视频封面按消息 `width/height` 等比缩放到最长边不超过 200px，**同时设置 width 与 height**（不用 `aspect-ratio`），`object-fit: cover`；缺失宽高时监听 `<video>` 的 `loadedmetadata` 取 `videoWidth/videoHeight`，仍无效回退默认尺寸。
- 图片按原始宽高比展示，消息图片展示地址可加 OSS 缩放参数（长边 1200），大图预览用原图（仅 heic 转 jpg）。

## 9. 合并转发/转发消息弹窗（`relayMessage.vue`）

- `el-dialog` 加 `custom-class="chat-dialog"` 复用统一圆角；删除会覆盖统一阴影的组件内规则。
- 消息区在组件 scoped 内重写为聊天视觉（头像 40px、昵称 13px `#666`、时间 12px `#8f959e` 置于内容下方、白底灰边气泡、卡片白底细边框、公告居中浅灰、去逐行底线），统一 `relayMessage.vue` 与搜索弹窗共享的 `ForwardMessageItem.vue`。
- 高度改弹性（`70vh` / `max-height: 690px`）；图片/视频按原始比例等比且不放大。

## 10. 连接状态与 IM WebSocket

- 状态模型：`IDLE / CONNECTING / CONNECTED / RECONNECTING / DISCONNECTED` + `online`（`navigator.onLine`）；对外快照 `{ status, online }`。
- socket 封装新增/提供：`getConnectionStatus()`、`subscribeConnectionStatus(fn)`（立即回调一次并返回取消函数）、`retryConnection()`。
- 生命周期重构要点：
  - 单 socket 引用 + 每次新建闭包校验来源，忽略过期 socket 的迟到事件；
  - 回调单独保存，重连复用；主动 `closeWs()` 清空回调、解绑事件、状态回 `IDLE`，不再触发重连；
  - 单一心跳定时器，发送前检查 `readyState === OPEN`；`try/catch` 防竞态；
  - 指数退避重连：`min(1000 * 2^attempt, 15000)`，成功后清零；
  - `online/offline` 监听随连接绑定/解绑：离线只更新状态不弹强制刷新；在线且未连接时立即重连；
  - `initWebSocket` 幂等（已连接/连接中只更新回调）；支持 `options.login` 注入（多模块登录接口不同时）；
  - IM 登录失败用户取消时主动关闭 → `DISCONNECTED`，由横幅提供重试。
- 展示映射纯函数 `connectionView.js`：`online===false` 优先（网络已断开，错误色，显示横幅不可重试）；否则 `CONNECTED` 正常（不显示指示）、`CONNECTING` 连接中（蓝，可重试）、`RECONNECTING` 重连中（黄，显示横幅可重试）、`DISCONNECTED` 已断开（红，显示横幅可重试）、`IDLE` 不显示横幅。
- `ChatConnectionStatus.vue`：`variant="dot"`（标题栏状态点，`compact` 时仅圆点）与 `variant="banner"`（消息区顶部横幅 + 重新连接按钮，emit `retry`）。数据流：工作区订阅 → emit `connection-change` → 宿主传窗口标题栏；工作区同时把 `connection` 传给聊天区展示横幅。
- 心跳不回复时不做应用层超时判定（除非确认服务端回包协议）。

## 11. 群发/批量提醒类模块接入（参考，按需选做）

- 注册为聊天类型并接入宿主（`02` §10）；工作区内部用 `viewMode: 'chat' | 'mass'` 切换聊天视图与群发视图，顶部提供 tab（群发在前或按产品要求）；`mass-view-change` 通知宿主禁用学员栏开关并重算最小宽。
- 群发前二次确认：先取目标客户；无客户拦截并提示；确认框展示目标范围（老师名/分组名加粗或高亮，用户输入先转义防 XSS）与目标人数；取消不上传不发送。
- 防重复发送：发送/上传期间 `sending` 禁用按钮；成功/失败/网络异常都恢复状态并提示；发送成功判断兼容 `code === 1 || code === '1'` 且 `data` 可能为空（避免误判失败），失败标识放到气泡旁。
- 密训资料等 `el-drawer` 加 `chat-drawer` 并允许点击遮罩关闭。
- 分组切换联动：切换老师/分组后清空当前会话并按产品预期定位视图；已有当前会话时切换 tab 不重复默认选中。

## 12. 新增工具与组件清单（参考）

| 文件 | 作用 |
|---|---|
| `util/chatAttachment.js` | 附件分类、校验、文件消息类型映射（纯函数） |
| `util/chatInputResize.js` | 输入区高度阈值与内部高度计算 |
| `util/chatImages.js` | 图片展示/预览地址、HTML 内嵌图片提取 |
| `util/filePreview.js` | 文件类型判定、URL 校验、文本解码 |
| `util/shareH5.js` | H5 分享链接白名单判定 |
| `util/chatUser.js` | 登录用户信息读取缓存、服务账号判断 |
| `util/chatContextMenu.js` | 聊天右键菜单外部点击关闭（引用计数） |
| `components/FilePreviewDialog.vue` | 文件在线预览弹窗 |
| `components/ShareH5Dialog.vue` | 手机尺寸 H5 预览弹窗 |
| `components/ForwardMessageItem.vue` | 合并转发/搜索结果共用单条消息 |
| `views/.../components/ChatEmptyState.vue` | 通用空态 |
| `views/.../components/chatConnection/` | 连接状态映射与展示 |
| `views/.../components/ChatRecordSearchDialog.vue` | 聊天记录搜索弹窗 |
| `views/.../components/chatFloat/` | 宿主、窗口、入口、偏好 |
| `views/.../styles/chat-ui.scss` | 令牌与聊天作用域样式 |
