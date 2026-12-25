# 阶段 1–2：聊天悬浮窗架构

## 1. 目标架构与文件布局

```
views/<chatModule>/
  components/chatFloat/           # 参考实现放在 IM-system/components/chatFloat/
    ChatFloatHost.vue             # 常驻宿主：状态机、权限、路由联动、工作区挂载、偏好、未读/新消息、事件总线
    ChatFloatWindow.vue           # 窗口外壳：标题栏、拖拽、缩放、最大化、分栏样式、空态覆盖层、菜单
    ChatFloatTrigger.vue          # 顶栏固定入口按钮（仅展示与转发）
    floatPrefs.js                 # 偏好读写、几何计算、类型注册表（纯函数，便于单测）
  components/chatConnection/      # 连接状态：状态映射纯函数 + 展示组件（见 05）
  components/ChatEmptyState.vue   # 通用聊天空态
  styles/chat-ui.scss             # 设计令牌与聊天作用域样式（main.js 全局引入）
views/<各聊天模块>/
  ChatWorkspace.vue               # 抽离后的工作区（原页面主体 + 事件转发 + 只读汇总方法）
  <原路由文件>.vue                 # 改为隐藏占位壳
views/home.vue                    # 挂载 <chat-float-host>（.views 内、<router-view> 同级）
components/header.vue             # 挂载 <chat-float-trigger>（搜索框之后）
```

宿主与入口按钮都是 `Home` 子组件，用事件总线互通；「宿主 = 唯一数据源，按钮 = 纯展示」。

## 2. 抽离工作区与路由占位壳

1. 把原聊天路由页的模板、data、computed、methods、样式整体迁移到同目录 `ChatWorkspace.vue`，**保留所有业务子组件**（列表、聊天、详情等）不动。
2. 原路由文件只留一个隐藏占位壳（如 `<div class="chat-route-shell"></div>`），保留路由引用、`meta.name`、`path`、`name`，让菜单高亮、标签栏、`$CurrentPosition`、权限判断全部照旧。
3. 工作区改造点只有四处：
   - 接收宿主 props：`columnWidths`、`compact`、`showMember`、`sessionName`（按需加各自专属 prop，如 `isBan`）；
   - 新增 emits：`new-message`、`connection-change`、`conversation-manage`、`session-change`、`unread-change`、`empty-change`、`col-widths-change`（按需加 `mass-view-change`）；
   - 暴露方法：`getUnreadTotal()`、`openSession(session)`，转发给左列表；
   - 在 `created` 订阅连接状态、在 `beforeDestroy` 取消订阅并调用 `closeWs()`，保留原 `eventBus.$off`、document 解绑等清理。
4. 工作区根节点保留原结构类名（参考实现为 `.privateGroupChat` > `.IMBox > .leftBox / .centerBox / .rightBox`）；**后续所有分栏样式、浮窗内 `/deep/` 覆盖、空态检测都依赖它**，跨模块统一使用同一根类约定。
5. 原页面行为（路由进入 → 展示聊天 → 离开销毁并断连）在接入宿主后由宿主接管，阶段 1 完成时应保证「从聊天路由进入/离开」与改造前一致。

## 3. 宿主挂载与形态样式

- 宿主挂在 `home.vue` 的 `.views` 内、`<router-view>` 同级；根元素类名带形态：`is-idle / is-page / is-floating / is-minimized`。
- `is-page`：铺满父容器（`width/height 100%`），承接原页面容器样式；占位壳与宿主同处一个位置，占位壳设 `display: none` 避免叠加。
- `is-idle / is-floating / is-minimized`：根元素脱离文档流（`position: fixed; left: 0; top: 0; width: 0; height: 0; overflow: visible; z-index: 1900`）。注意 fixed 宿主自身会形成层叠上下文，因此层级放在宿主上，并确保弹窗 `append-to-body`（见 `04`）。
- 悬浮窗定位在视口右下（默认 24px 边距），页面形态隐藏窗口顶栏。
- 全局引入 `chat-ui.scss`（在 `main.js`），使令牌在页面形态与悬浮窗都可用。

## 4. 宿主状态机

状态：`idle`（待机，不显示窗口，入口常驻）、`page`（聊天路由页面形态）、`floating`（悬浮窗：窗口/最大化/简洁模式）、`minimized`（窗口隐藏，入口显未读角标）。另有 `maximized`、`compact` 布尔与 `activeType`。

| 触发 | 行为 |
|---|---|
| 非聊天路由点击入口（`idle`） | 取 `lastType`（无权限则取首个有权限类型）加载工作区 → `floating`，**路由不变** |
| 聊天路由点击入口（`page`） | 现有工作区转为 `floating`，`router.replace(lastNonChatPath)`（默认 `/index`） |
| `minimized` 点击入口 | → `floating`，保留最小化前的窗口 / 最大化形态 |
| `floating` 点击入口 | → `minimized`，窗口隐藏，入口显示未读总数 |
| 窗口「在页面中打开」 | → `page`，`router.push(聊天路由)`，toast 提示 |
| 路由进入聊天路由（无同类实例） | 销毁其他类型工作区（触发 `closeWs`）→ 加载对应工作区 → `page` |
| 路由进入聊天路由（已有同类型实例） | 复用实例，仅切 `mode = page`、关最大化 |
| 路由离开聊天路由（当前 `page`） | `mode = idle` 并销毁工作区（断连） |
| 非聊天路由变化 | 仅更新 `lastNonChatPath`（过滤 `/login`、`/`、聊天路由），不影响 `floating` / `minimized` |
| 路由进入另一聊天类型 | 销毁旧实例并关闭旧连接，创建新类型并以 `page` 展示 |
| 窗口「最小化」 | → `minimized`（不销毁工作区、不断连） |
| 窗口双击标题栏 / 最大化按钮 | 切换 `maximized`；`Esc`（非输入态）退出最大化 |

细节：

- 异步创建用递增 `loadSeq` 防竞态：`await` 加载组件后 `seq !== loadSeq` 则放弃本次结果。
- `destroyWorkspace()`：`workspaceComp = null; activeType = ''; empty = false; connection = 默认; currentSession = null; await nextTick()`（让子组件 `beforeDestroy` 完成 `closeWs`）。
- 切换/创建流程固定为：**先加载新模块 → 再销毁旧工作区 → 再挂载新组件**，保证单连接不并发。

## 5. 工作区挂载与契约

宿主模板：

```html
<chat-float-window v-if="workspaceComp" ...>
  <component :is="workspaceComp" ref="workspace" :key="activeType"
    :column-widths="columnWidths" :compact="workspaceCompact" :show-member="workspaceShowMember"
    :session-name="sessionName" @...="..." />
</chat-float-window>
```

- 页面形态把 `compact` 固定为 `false`、`showMember` 固定为 `true`，保持原三栏布局；悬浮窗按偏好传入。
- 宿主向窗口传：`rect / page-mode / hidden / maximized / compact / show-member / member-disabled / chat-type / available-types / column-widths / title / empty / new-message / connection`；窗口向宿主 emit：`rect-change / toggle-compact / toggle-member / switch-type / minimize / toggle-maximize / restore / activate / new-message-click`。
- 窗口使用 `v-show` 或固定数量根子节点，避免形态切换时插槽内工作区被重建（`<component>` 的 `key=activeType` 只在切换类型时变化）。
- 空态：工作区 `ifChat`（无可操作聊天）变化时 emit `empty-change`，宿主传给窗口在悬浮窗内显示覆盖层；页面形态由工作区自己的 `.noData` 显示。

## 6. 权限、偏好与注册表

- `CHAT_ROUTES` 注册表：`{ [type]: { title, path } }`；`hasGroupingType(type)` 等能力元数据（用于最小宽度、分栏）也放在 `floatPrefs.js`。
- 权限计算：遍历 `CHAT_ROUTES`，用目标项目权限方法判断菜单权限；有异步权限（如业务员身份）时缓存结果、异步回填后重新计算，并做「权限未变不替换数组」避免重复广播。
- 入口可见性：`triggerState.visible = permissions.length > 0`；无权限时不显示入口、不恢复悬浮态。
- 菜单权限晚到（首次登录菜单接口晚于宿主挂载）：菜单加载完成后在总线发 `chat-float:permissions-updated`，宿主重新计算权限。
- 偏好存储 `localStorage`：`rect / compactRect / lastType / compact / showMember / groupWidth / listWidth / memberWidth`。加载时逐字段校验与收敛，旧数据缺字段补默认值并写回，忽略废弃字段。
- 刷新恢复 `sessionStorage`：`{ mode, activeType, maximized }`。进入 `floating` / `minimized` 时写入，进入 `page` / `idle` 时清除；`created` 先处理当前路由，若当前是聊天路由优先 `page`，否则尝试恢复；权限未通过则清除记录。

## 7. 未读、新消息、会话名（事件驱动）

- **未读总数**：`leftList` 提供 `getUnreadTotal()`——按会话 key 去重汇总已加载会话的未读数（群聊按 `group_id`，单聊按 `member_id`），不受分组折叠与搜索过滤影响；工作区转发给宿主，并监听数据变化 emit `unread-change`。宿主维护 `unreadTotal`，仅在 `minimized` 时显示在入口角标；`>99` 显示 `99+`。
- **新消息提示**：工作区在 socket 回调的有效消息分支 emit `new-message`（心跳、`client_id`、`msg_id === '0'`、`report_check_unread`、配置推送不 emit）。宿主过滤自己发送的消息（如 `send_uid === 't' + admin_id`、`'b' + admin_id`）与当前正在查看的会话（群聊比 `group_id`，单聊比 `send_uid` 与 `member_id`），在 `floating` 态设置 `hasNewMessage` 与 `latestSession`。窗口标题栏显示「新消息」，点击调用工作区 `openSession(session)` 跳转并清除；窗口 `pointerdown` 触发 `activate` 清除；离开 `floating` 清除。**不要用窗口阴影脉冲动画**（每帧重绘整窗阴影会闪烁）。
- **会话名**：工作区在选中会话时 emit `session-change({ group_id, member_id, send_uid, name })` 或 `null`；工作区自身保存 `localSessionName` 并用 `sessionName || localSessionName` 即时显示（不等宿主）。宿主保存并传给工作区，页面与悬浮窗、简洁模式、最大化一致显示在**聊天区顶部 44px 会话标题栏**（不是窗口顶栏）。最小化时清空名称。宿主可保留一次只读 DOM 兜底，但不做定时轮询。

## 8. 聊天类型切换（悬浮窗标题栏）

- 仅当 `availableTypes.length > 1` 时显示类型切换入口（见 `03` 标题栏规范）。
- `switchChatType(type)`：校验在权限内、非当前类型、当前 `floating`；先加载新模块，再销毁旧工作区（关闭旧连接），再挂载新组件；更新 `lastType` 并保存；清空新消息/会话名；按新类型布局调用 `fitWindowToMinSize()`。不改变路由。
- 页面形态隐藏顶栏，不提供切换；进入另一聊天类型的路由走路由联动。

## 9. 连接生命周期

- 每组聊天类型一个工作区实例；工作区 `created` 订阅连接状态、`beforeDestroy` 取消订阅并 `closeWs()`。
- 宿主不直接建连/断连；「销毁工作区」就是断连手段。
- 多模块共用 socket 封装时，切换类型前必须确保旧实例已销毁（先销毁后挂载或先加载后销毁均可，但两者不可同时存活）。
- 若不同聊天类型的 IM 登录接口不同（如参考实现的群发管理），在 socket 封装 `initWebSocket(callback, { login })` 中支持注入登录函数，不复制第二套 socket 封装。
- 连接状态的中断/重连、UI 展示、`IMSocket` 生命周期重构见 `05`「连接状态」。

## 10. 接入第二种/第三种聊天类型

1. 在 `CHAT_ROUTES` 注册类型（title 与权限菜单名一致、path 与路由一致），必要时补充能力元数据（如 `hasGroupingType`）。
2. `WORKSPACE_LOADERS` 增加懒加载项。
3. 原路由页改占位壳，新建该模块 `ChatWorkspace.vue`（根结构复用统一根类 + `.IMBox > .leftBox/.centerBox/.rightBox`，以复用浮窗样式与空态检测）。
4. 按 §5 契约补齐 props/emits/methods；专属能力用额外 prop/事件（参考：`isBan` prop、`mass-view-change` 事件、`viewMode` 内部视图切换）。
5. 群发/批量类视图若会隐藏右栏：通过事件通知宿主临时禁用学员栏开关并按无右栏重算窗口最小尺寸；切换回聊天视图自动恢复。
6. 删除被替代的旧 socket 封装（避免双封装）。
7. 目标项目若有不同类型的异步权限，统一走宿主权限计算与刷新恢复挂起逻辑（参考实现 `bulkBanStatus` / `pendingRestore`）。
