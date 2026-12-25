# 阶段 2–3：悬浮窗交互与外观规范

## 1. 窗口形态与尺寸

- 根节点 `.cxt-cf-window`（命名可换），类名组合：`is-visible / is-page / is-hidden / is-maximized / is-compact / is-service / is-member-visible / is-dragging / is-resizing / is-header-compact`。
- 尺寸由 `rect`（x, y, w, h）内联样式驱动；非页面形态且非最大化时应用。
- 最大化：铺满视口留 16px 边距（`width/height: calc(100vw/vh - 32px)`），显示顶栏，无缩放手柄；再次点击或 `Esc` 还原（最大化的 `Esc` 监听忽略 `defaultPrevented`，让打开的菜单先处理）。
- 页面形态 `is-page`：`position: static; z-index: auto; transform: none; width: 100%; height: 100%`，隐藏顶栏与缩放手柄，空态由工作区展示。
- 简洁模式 `is-compact`：隐藏左栏（分组列 + 会话列表列），仅留聊天区；顶栏同样显示。
- 左右栏显隐由宿主通过类/属性控制：`is-service`（无分组列类型）、`is-member-visible`（学员栏显隐），不要用 `:has()`。
- 消息列表在窗口形态的布局覆盖使用 `.cxt-cf-window:not(.is-page) /deep/` 限定，统一 `height: 100% !important; min-height: 0` 等，确保窗口内 flex 撑满。

## 2. 几何常量与最小尺寸（`floatPrefs.js`）

| 常量 | 值 | 说明 |
|---|---|---|
| `CHAT_MIN_W` | 360 | 聊天区保底宽度 |
| `GROUP_COL_W` / `LIST_COL_W` / `MEMBER_COL_W` | 250 / 240 / 320 | 默认列宽 |
| `COLUMN_LIMITS` | group 160–320，list 200–400，member 200–480 | 列宽范围 |
| `MIN_H` / `COMPACT_MIN_H` | 380 / 420 | 普通 / 简洁最小高度 |
| 默认窗口 | 普通宽 `min(max(1170, minW), vp.w - 32)`、高 `min(760, vp.h - 32)`；简洁宽 `min(440, vp.w - 32)`、高 `min(820, vp.h - 48)` | 右下角 24px 边距 |
| 窄窗阈值 | `HEADER_COMPACT_WIDTH = 420`，`STATUS_COMPACT_WIDTH = 520` | 标题栏降级 / 连接状态简化 |

- `getMinSize({ compact, showMember, hasGrouping, groupWidth, listWidth, memberWidth })`：
  `w = (compact ? 0 : (hasGrouping ? groupWidth : 0) + listWidth) + CHAT_MIN_W + (showMember ? memberWidth : 0)`，`h = compact ? COMPACT_MIN_H : MIN_H`。
- `clampRect(rect, options, viewport)`：宽高夹在 `[min(min.w, vp.w - 8), vp.w - 8]` 与高度同理，位置夹在视口内；统一四舍五入。
- `getActiveRect/setActiveRect`：普通模式用 `prefs.rect`，简洁模式用 `prefs.compactRect`，两套尺寸分别记忆。最大化不覆盖 `rect`，还原时恢复。
- 学员栏切换、侧边栏切换、列宽变化、类型切换后：若当前窗口小于新布局最小尺寸，自动扩展并收敛到视口（`fitWindowToMinSize()`）；否则保持。
- 视口 `resize` 时重新 `clampRect`。
- 简洁模式学员栏为临时状态 `compactMemberVisible`（默认 `false`，不写偏好）；退出简洁模式时把当前可见状态回写到 `prefs.showMember`。

## 3. 拖拽、八向缩放、双击

- 顶栏 `pointerdown` 拖拽：仅主键、非页面态、非最大化、非按钮/菜单（`e.target.closest('button')` 排除）；拖动中 `document.body.style.userSelect = 'none'`；`pointermove` 实时 `clampRect`；结束时 `pointerup/pointercancel` 解绑并 emit `rect-change`（宿主写偏好）。
- 标题栏双击：非按钮、非页面态 → emit `toggle-maximize`。
- 八向缩放手柄（n/s/e/w/ne/nw/se/sw）：窗口态与最大化互斥（最大化不渲染）；同样用 pointer 事件，最小尺寸保底时保持对侧边缘不动，限制在视口内；`se` 手柄带 12×12 斜线图标与 tooltip「拖动调整大小」。
- 所有 drag/resize 监听在 `pointerup` / `pointercancel` 时清理，组件销毁时兜底清理。

## 4. 标题栏规范（40px）

- 高度 40px（`flex: 0 0 40px`），页面形态隐藏；顶栏只承担窗口级标识与操作，**不放会话名**（会话名在聊天区顶部标题栏）。
- 左侧：logo（26×26，圆角 8，主题蓝渐变 `#66b1ff → #409EFF`，纯装饰不带点击）→ 类型标签 → 新消息提示。
  - 类型标签：12px、主题蓝字 + 浅蓝底（`--chat-accent` / `--chat-accent-soft`）、圆角 6px、`padding: 2px 6px`；多类型权限时是可点击按钮（带 8px 下拉箭头，hover `#dcebff`、展开 `#d4e8ff`，局部色值不入令牌），单类型为静态 `span`。简洁模式同样显示，窄窗（<420）隐藏。
  - 新消息提示：红点 6px + 「新消息」文字；`headerCompact` 时只留红点。点击跳转最新会话。
- 中间偏右：连接状态组件（`variant="dot"`）；简洁模式或窗口宽度 <520 时只显示圆点，不显示文字。
- 右侧操作区两组，中间 1px 竖线分隔：
  - 内容组：侧边栏开关（目录图标）、学员栏/资料栏开关（双人图标）。文案随聊天类型变化（财客服右栏是用户资料而非学员栏，如「隐藏用户资料」）。
  - 窗口组：最小化（横线）、最大化/还原（对角箭头）、在页面中打开（方框 + 外跳箭头）。
- 图标按钮统一 32×32 热区、内嵌 16×16 线性 SVG（`stroke-width 1.8`，`aria-hidden="true"`）、圆角 8px；hover 中性浅底（`--chat-bg-hover`），激活/展开浅蓝底 + 主题蓝图标（`--chat-accent-soft` / `--chat-accent`），不要圆形高亮。
- 窄窗降级（`headerCompact`，窗口 <420 且非页面/最大化）：隐藏类型标签；最大化/在页面中打开收进「更多」三点菜单；新消息仅红点；窗口跨阈值时关闭已打开菜单。
- 类型菜单与「更多」菜单：窗口内自定义 `absolute` 菜单（`min-width: 136px`，更多菜单右对齐），不用 `el-dropdown`/`el-popover`（避开 fixed 层叠上下文与拖拽冲突）；同一时刻只开一个（`openMenu: '' | 'type' | 'more'`）。
- 菜单交互：点击外部（document `pointerdown`）关闭；`Esc` 关闭并回焦触发器；`Tab` 关闭；打开后聚焦当前项/首项；`ArrowUp/ArrowDown` 循环移动焦点；`Enter/Space` 激活（原生 button）。
- 每个操作按钮用 `el-tooltip`（`effect="dark"`、`popper-class="chat-tooltip"`、`:open-delay="150"`、`:append-to-body="true"`、`placement="bottom"`）；移除原生 `title` 避免双提示。注意 `el-tooltip` 包裹层的 flex 布局（`/deep/ .el-tooltip { display: inline-flex }`）。

## 5. 聊天区顶部会话标题栏（44px）

- 位于每个 `ChatWorkspace` 的 `.centerBox` 顶部：`--chat-bg-panel` 底、底边 `1px solid var(--chat-border)`、左右 16px、标题 15px/600 单行省略（原生 `title` 显示全名）。
- 下方 `.chat-session-body`（`height: calc(100% - 44px)`）包裹聊天组件，保持子组件内部百分比高度生效。
- 名称来源：宿主 `session-name` prop 优先；切换会话时工作区 `localSessionName` 立即更新，无选中会话时为空。`ifChat` 空态时整个 `IMBox` 不渲染，标题栏自然隐藏。
- 第 2 段「搜索聊天记录」图标（有权限且已选会话时显示）也放在该标题栏右侧（见 `05`）。

## 6. 四列分栏与列宽拖动

- 列顺序：分组列（可按类型无）→ 会话列表列 → 聊天区（`flex: 1 1 0; min-width: 0`）→ 学员栏。
- `leftBox` 宽度 = `(hasGrouping ? (unfold ? groupWidth : 50) : 0) + listWidth`；`rightBox` = `memberWidth`；用内联 px + `flex: 0 0 auto`，不再写死百分比或 320px。分组折叠 50px。
- 每条列边界一个分割线（约 8px 热区、`cursor: col-resize`、hover 主题浅底）：分组/列表之间（分组折叠或无分组时隐藏）、列表/聊天之间、聊天/学员栏之间。
- 拖动逻辑在工作区内：`mousedown` 记录列与起始宽度 → `mousemove` 用 `clampColumnWidth` 实时算 → `mouseup` 解绑并 emit `col-widths-change({ group, list, member })`；拖动中禁用文本选中。左侧列向右、右侧学员栏向左为变宽。
- `clampColumnWidth(kind, raw, ctx)`：先按 `COLUMN_LIMITS` 限制；再用 `chatMax = containerWidth - CHAT_MIN_W - otherTotal` 保底聊天区（`otherTotal` 按可见列计算：分组折叠按 50px、简洁模式左栏按 0）；若聊天区已小于 360，则上限取当前列宽（只允许拖小不允许拖大）。
- 宿主收到 `col-widths-change` 后写偏好并 `fitWindowToMinSize()`。
- 收窄列适配：分组列 `.unfold` 和会话列表列容器改纵向 flex，滚动区 `flex: 1 1 auto; min-height: 0` 取代 `calc(100% - 80px)` 固定高度；底部按钮区 `flex: 0 0 auto`、按钮等宽 `flex: 1 1 100px`、允许换行，保证 160px 分组列下「新建分组/分组操作日志」不被裁切，会话列表「添加班级」按钮不溢出。

## 7. 空态覆盖层、toast

- 悬浮窗内空态覆盖层由宿主 `empty` 驱动（工作区 `empty-change`），页面形态由工作区 `.noData` 展示；两处都用 `ChatEmptyState`（`size="large" icon="chat"`），文案区分模块。
- 轻提示 toast：固定底部居中、`z-index 2200`、主题蓝底白字、2000ms 自动隐藏（`ChatFloatHost` 内）。
- 空态覆盖层层级低于标题栏/菜单，高于工作区内容。

## 8. 顶栏固定入口按钮（`ChatFloatTrigger.vue`）

- 位置：`header.vue` 中用户搜索框之后、消息通知之前，处于正常文档流（不用 `position: fixed`）；不可拖拽、不记忆位置。**废弃旧的悬浮球及其拖拽/位置记忆**。
- 外观：28×28 圆角 8px 主题蓝渐变（`linear-gradient(135deg, #66b1ff 0%, #409EFF 100%)`）、白色聊天气泡 SVG 16px、轻阴影；hover 轻微上浮 + 亮度提升；`is-active`（悬浮窗打开）外圈高亮；`:focus-visible` 主题蓝 outline。
- 未读角标：仅最小化形态显示未读总数（红底 `#f04844`、白字、`min-width 16px; height 16px; border-radius 8px; font-size 11px`、`>99` 显示 `99+`），窗口打开或待机时隐藏。
- 通信：`mounted` 监听总线 `chat-float:state` 并发送 `chat-float:request-state` 获取初始状态；`handleClick` 发送 `chat-float:toggle`；`beforeDestroy` 注销监听。按钮只保存 `visible / active / unread` 三个展示字段。
- 提示：`el-tooltip content="聊天"`，`popper-class="chat-tooltip"`，`append-to-body`；`aria-label="聊天"`。
- 权限：宿主 `visible = permissions.length > 0`，无聊天权限时不渲染入口。

## 9. 无障碍与动效

- 所有图标按钮补 `aria-label`；开关类补 `aria-pressed`；菜单按钮补 `aria-haspopup="menu"` + `aria-expanded`；装饰 SVG 加 `aria-hidden="true"`。
- 聊天作用域内 `:focus-visible` 统一 `outline: 2px solid var(--chat-accent); outline-offset: 2px`。
- `@media (prefers-reduced-motion: reduce)` 下关闭/缩短聊天作用域内动画与过渡（保留状态变化）。
- 连接状态、新消息、拖拽热区等视觉变化在页面形态与悬浮窗保持一致。
