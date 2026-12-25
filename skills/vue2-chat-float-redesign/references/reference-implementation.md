# 参考实现文件索引

以下路径来自参考项目 `cxt-cloud.manager`（前端根 `public/cxt_admin_3.0/`，分支 `chat_float`），仅作为查阅与对照使用；目标项目中请按自身目录与命名适配。

## 1. 聊天浮窗核心

| 路径 | 作用 |
|---|---|
| `src/views/IM-system/components/chatFloat/ChatFloatHost.vue` | 常驻宿主：状态机、权限、路由联动、工作区挂载、偏好、未读/新消息/会话名、事件总线 |
| `src/views/IM-system/components/chatFloat/ChatFloatWindow.vue` | 窗口外壳：标题栏、菜单、拖拽、八向缩放、最大化、分栏与空态覆盖层 |
| `src/views/IM-system/components/chatFloat/ChatFloatTrigger.vue` | 顶栏固定聊天入口按钮（事件总线通信） |
| `src/views/IM-system/components/chatFloat/floatPrefs.js` | `CHAT_ROUTES`、几何常量、偏好/session 读写、`clampRect`、`getMinSize`、`clampColumnWidth` 等纯函数 |
| `src/views/home.vue` | 挂载 `<chat-float-host>` |
| `src/components/header.vue` | 挂载 `<chat-float-trigger>`（搜索框之后） |
| `src/components/nav.vue` | 菜单加载完成后发 `chat-float:permissions-updated` |
| `src/main.js` | 引入 `chat-ui.scss` |

## 2. 聊天工作区与路由壳

| 路径 | 作用 |
|---|---|
| `src/views/IM-system/imCommunication/privateGroupChat.vue` | 班级聊天路由占位壳 |
| `src/views/IM-system/imCommunication/component/ChatWorkspace.vue` | 班级聊天工作区（props/events/列宽拖动/会话标题/搜索入口） |
| `src/views/IM-system/wealthService/index.vue` | 财客服路由占位壳 |
| `src/views/IM-system/wealthService/components/ChatWorkspace.vue` | 财客服工作区 |
| `src/views/IM-system/bulkMessagingManage/index.vue` | 群发管理路由占位壳 |
| `src/views/IM-system/bulkMessagingManage/ChatWorkspace.vue` | 群发管理工作区（`viewMode`、`isBan`、`mass-view-change`） |

## 3. 样式与通用组件

| 路径 | 作用 |
|---|---|
| `src/views/IM-system/styles/chat-ui.scss` | 设计令牌；消息、列表、骨架屏、右键菜单、`chat-dialog`、`chat-drawer`、`chat-message-box`、`chat-loading-mask`、`chat-toolbar-popover`、`chat-tooltip` 等样式 |
| `src/views/IM-system/components/ChatEmptyState.vue` | 通用空态组件 |
| `src/views/IM-system/components/ChatRecordSearchDialog.vue` | 聊天记录搜索弹窗 |
| `src/views/IM-system/components/chatConnection/connectionView.js` | 连接状态 → 展示映射纯函数 |
| `src/views/IM-system/components/chatConnection/ChatConnectionStatus.vue` | 状态点/横幅展示组件 |
| `src/components/FilePreviewDialog.vue` | 文件在线预览弹窗 |
| `src/components/ShareH5Dialog.vue` | 手机尺寸 H5 弹窗 |
| `src/components/ForwardMessageItem.vue` | 转发/搜索共用单条消息 |

## 4. 业务模块（阶段 5 涉及）

| 路径 | 作用 |
|---|---|
| `src/util/IMSocket.js` | WebSocket 单例重构：状态订阅、重连退避、心跳清理、`options.login` |
| `src/util/chatAttachment.js` / `chatInputResize.js` / `chatImages.js` / `filePreview.js` / `shareH5.js` / `chatUser.js` / `chatContextMenu.js` | 聊天通用纯函数与工具 |
| `src/views/IM-system/imCommunication/component/leftList.vue`、`chat.vue`、`chatGrouping.vue`、`groupDetail.vue`、`userDetail.vue`、`textareaSen.vue` 等 | 班级聊天业务组件 |
| `src/views/IM-system/wealthService/components/leftList.vue`、`chat.vue`、`userDetail.vue`、`textareaSen.vue` 等 | 财客服业务组件 |
| `src/views/IM-system/bulkMessagingManage/component/groupingList.vue`、`chatWindow.vue`、`massTexting.vue`、`userDetail.vue` | 群发管理业务组件 |
| `src/components/MsgDetail.vue`、`quote-msg.vue`、`relayMessage.vue` | 多页面复用组件（靠 prop/聊天根作用域隔离） |

## 5. 详细设计文档（参考项目 openspec）

参考项目以 OpenSpec 记录了每个变更的 proposal / design / spec / tasks，改造对应模块时可查阅：

| 主题 | 变更目录（`openspec/changes/`） |
|---|---|
| 悬浮窗架构、路由联动、刷新恢复、类型切换 | `integrate-chat-float-window` |
| 四列分栏、学员栏开关、列宽拖动、窄列按钮 | `redesign-chat-float-panes` |
| 标题栏重设计、会话标题下沉、窄窗降级 | `polish-chat-float-header` |
| 视觉令牌、骨架屏、滚动贴底、右键外关、tooltip 统一 | `polish-chat-ui` |
| 消息气泡、卡片、引用、多图、多选、昵称标签 | `polish-chat-message-ui` |
| 空态组件与接入 | `polish-chat-empty-states` |
| 分组栏 | `polish-chat-grouping-pane` |
| 会话列表搜索/信息架构/置顶/一键已读确认 | `optimize-chat-session-list` |
| 输入区高度、工具栏单行、工具栏弹窗、财客服对齐 | `optimize-chat-input-area` |
| 附件拖放与待发送模型 | `add-chat-input-drop-upload` |
| 文件在线预览 | `add-chat-file-preview` |
| 聊天记录搜索 | `add-chat-history-search` |
| 分享 H5 弹窗 | `add-share-h5-dialog` |
| 视频封面比例 | `fix-video-cover-aspect-ratio` |
| 弹窗层级、圆角、点击遮罩关闭 | `fix-chat-dialog-layer` |
| 转发消息弹窗视觉 | `polish-forward-message-dialog` |
| 连接状态与 WebSocket 重构 | `show-chat-connection-status` |
| 群发管理接入悬浮宿主 | `integrate-bulk-messaging-float` |

## 6. 参考测试

`public/cxt_admin_3.0/tests/unit/` 下可直接对照的测试：

- 浮窗：`floatPrefs.spec.js`、`chatFloatComponents.spec.js`、`ChatFloatHost.spec.js`、`chatWorkspaceColumns.spec.js`、`chatSessionHeader.spec.js`
- 通用工具：`chatAttachment*.spec.js`、`chatInputResize*.spec.js`、`chatImages*.spec.js`、`connectionView.spec.js`、`filePreview*.spec.js`、`shareH5*.spec.js`
- 组件：`chatEmptyState.spec.js`、`chatDialogLayer.spec.js`、`chatContextMenuOutsideClose.spec.js`、`chatConnectionStatus.spec.js`、`chatRecordSearchDialog.spec.js`、`forwardMessageItem.spec.js`、`forwardMessageDialog.spec.js`、`chatScrollBottom.spec.js`、`chatUnreadTotal.spec.js`、`chatNewMessageJump.spec.js`、`imSocket.spec.js`
