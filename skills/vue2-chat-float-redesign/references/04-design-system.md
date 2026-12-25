# 阶段 4：聊天 UI 设计令牌与弹层规范

## 1. `chat-ui.scss` 设计令牌

新建 `views/<chatModule>/styles/chat-ui.scss`，在 `main.js` 全局引入，但令牌**只在聊天作用域根上声明**：

```scss
.privateGroupChat,      // 聊天工作区根
.cxt-cf-window,         // 悬浮窗根
.chat-float-host {      // 宿主根
  --chat-bg-page: #f5f6f8;
  --chat-bg-panel: #ffffff;
  --chat-bg-subtle: #f7f8fa;
  --chat-bg-sidebar: #f0f2f5;
  --chat-bg-hover: #f3f4f6;
  --chat-bg-active: #eef0f3;
  --chat-text-primary: #1f2329;
  --chat-text-secondary: #646a73;
  --chat-text-tertiary: #8f959e;
  --chat-border: rgba(31, 35, 41, 0.08);
  --chat-border-strong: rgba(31, 35, 41, 0.14);
  --chat-accent: #409EFF;
  --chat-accent-soft: #ecf5ff;
  --chat-danger: #f54a45;
  --chat-success: #34c759;
  --chat-warning: #f5a623;
  --chat-name-default: #666;
  --chat-tag-brand: #2883E0;
  --chat-tag-teacher: #4c94f1;
  --chat-tag-staff: #f78126;
  --chat-tag-sno: #f39c19;
  --chat-radius-sm: 6px;
  --chat-radius-md: 10px;
  --chat-radius-lg: 14px;
  --chat-radius-dialog: 12px;
  --chat-shadow-sm: 0 2px 8px rgba(31, 35, 41, 0.06);
  --chat-shadow-md: 0 8px 24px -6px rgba(31, 35, 41, 0.16);
  --chat-shadow-window: ...;
  --chat-ease: cubic-bezier(0.22, 1, 0.36, 1);
  --chat-transition: 0.18s cubic-bezier(0.22, 1, 0.36, 1);
}
```

视觉体系：中性灰白极简 + `#409EFF` 主题强调。选中态避免「蓝字 + 浅蓝底」低对比组合，统一用「主文字色 + 浅蓝底 + 左侧 3px 主题蓝指示条」或「主文字色加粗 + 浅底」。

## 2. 作用域隔离规则

- 新样式只写在组件 scoped 内，或写在 `chat-ui.scss` 且选择器以聊天根类（`.privateGroupChat` / `.cxt-cf-window` / `.chat-float-host`）或公共 `el-*` 类（`.chat-dialog` 等）开头。
- **不改**全局 `style.scss`、`element.scss`（全局 Element 主题被其他页面依赖）。
- 被多个页面复用的公共组件（如 `MsgDetail.vue`、`quote-msg.vue`、`relayMessage.vue`）：默认行为不变，通过新 prop（如 `showSender`、`imageList`）由聊天页开启，或只在聊天根类作用域内覆盖。
- 需要覆盖历史内联样式时，`!important` 必须限定在聊天作用域选择器内（如 `.privateGroupChat .chat .MsgDetail .text_box a`），不要写全局覆盖。
- 挂在 `body` 的弹层脱离聊天根（`append-to-body`、popover、tooltip、messagebox）：不继承 `--chat-*`，必须：
  - 变量使用 `var(--chat-xxx, 回退值)`；或
  - 在弹层根类上重新声明该弹层用到的令牌（如 `.chat-toolbar-popover.el-popover { --chat-...: ... }`）。

## 3. Element UI 弹层统一类

| 弹层 | 公共类 | 挂载方式 | 要点 |
|---|---|---|---|
| `el-dialog` | `custom-class="chat-dialog"` | 必须 `append-to-body` | 12px 圆角 + 阴影；标题 16px/600 主文字色；关闭按钮 32px 圆形热区；去掉全局 `.el-dialog__body` 底部分割线；内部 button/input/textarea 6px 圆角；样式全部用 `var(--chat-*, fallback)` |
| `el-drawer` | `custom-class="chat-drawer"` | `append-to-body` | 左侧 12px 圆角；白底 + 阴影；头部/折叠项/按钮统一 |
| `MessageBox` | `customClass: 'chat-message-box'` | 默认挂 body | 12px 圆角、标题/内容/按钮区统一；确认类弹窗用它 |
| `v-loading` | `custom-class` / 作用域覆盖 `.el-loading-mask` | — | 聊天工作区内浅色遮罩（`rgba(255,255,255,.78)`）+ 主题蓝 spinner，替代全局黑色 0.6 遮罩；整区加载改用骨架屏 |
| `el-popover`（工具栏） | `popper-class="chat-toolbar-popover chat-toolbar-popover--<类型>"` | 默认挂 body | 在 `.chat-toolbar-popover.el-popover` 上重新声明所用令牌；圆角 `--chat-radius-lg`、阴影、箭头配色；清理旧 scoped 弹窗样式避免冲突 |
| `el-tooltip`（聊天提示） | `popper-class="chat-tooltip"` | `append-to-body` | 统一深色：背景 `#1f2329`、白字 12px/1.5、`padding 6px 10px`、圆角 6px、`max-width: min(320px, calc(100vw - 24px))`、箭头同色；`effect="dark"`、`open-delay 150` |
| 右键菜单 `e-vue-contextmenu` | `#contextmenuStyle`（在聊天根下） | 组件内 | 统一白底、`--chat-radius-md`、`--chat-shadow-md`、hover 浅灰、危险项 `--chat-danger`、二级菜单同款；各组件旧 `#contextmenuStyle` 删除 |

### 弹窗层级（核心坑）

- 悬浮窗 `position: fixed; z-index: 1900` 形成独立层叠上下文；未 `append-to-body` 的 `el-dialog` 留在 1900 内，而遮罩 `.v-modal` 挂 body 由 PopupManager 分配 2000+，导致**遮罩盖住弹窗**。
- 方案：给聊天工作区内**所有** `el-dialog` 加 `append-to-body`（含已设置 `custom-class` 的合并为 `"xxx chat-dialog"`），让弹窗与遮罩同处 body 根上下文，由 Element 自动排序。不降低悬浮窗 `z-index`，不改全局 `.v-modal`。
- 页面形态 `is-page` 重置 `position: static; z-index: auto`，不受影响；但加 `append-to-body` + `chat-dialog` 在页面形态同样适用。

### 弹窗关闭行为

- 常规聊天弹窗（转发、禁言、设置/新建分组、日志、学分、转接、搜索、群发确认等）移除 `:close-on-click-modal="false"`，恢复 Element 默认「点击遮罩关闭」；不要改 `:close-on-press-escape`。
- 例外：必须点按钮确认且关闭会遗漏动作的提示弹窗（参考：财客服「结束提示」「转接提示」，无关闭按钮、需点击「我知道了」调已读接口）保持禁用遮罩关闭。
- 批量改动前先列清单，避免误改例外或改动共用组件在站内其他页面的行为（需在验收中说明）。

## 4. 工具提示（tooltip）统一

- 聊天功能内所有功能性 `title` 提示改为 `el-tooltip`（`effect="dark"`、`popper-class="chat-tooltip"`、`:open-delay="150"`、`:append-to-body="true"`）；`placement`：标题栏/列表操作 `bottom`，输入区工具栏 `top`。
- 可交互触发元素同时补 `aria-label`；纯文本溢出提示加 `:tabindex="-1"` 避免新增 Tab 停靠点。
- `el-tooltip` 会给触发元素加 `.el-tooltip` 类：检查并收窄组件里已有的 `/deep/ .el-tooltip` 布局规则（如强制 `width: 225px`），否则图标/文本会被拉宽。
- `el-popover` 的触发图标把 `el-tooltip` 放进 `slot="reference"` 包裹原触发元素。
- 例外：弹窗/抽屉/折叠项/空态文案以及富文本 `.ql-tooltip` 不处理；分组名等高频长列表可保留原生 `title`（按目标项目性能取舍）。

## 5. 空态组件

- 新增 `ChatEmptyState.vue`：props `title`（必填）、`description`（可选）、`icon`（`chat | search | inbox`）、`size`（`large | small`）。
  - `large`：96px 圆形浅底 + 44px 图标，主文案 15px/600 主色，副文案 13px 次级色；用于整页空态与悬浮窗覆盖层。
  - `small`：28px 无底图标，主文案 13px 次级色，副文案 12px 三级色；用于列表、学员栏、用户资料、搜索无结果、快捷回复。
- 所有颜色用 `var(--chat-*, 回退值)`；组件 `scoped`，不写全局覆盖。
- 各空态容器本身 `display: flex; align-items: center; justify-content: center`；列表容器（`el-scrollbar__view` 等）设 `min-height: 100%; display: flex; flex-direction: column` 且空态项 `flex: 1 1 auto`，实现区域内水平垂直居中。
- 不改变空态出现条件与业务判定；「加载中...」「没有更多了」保留。

## 6. 加载态与滚动

- 整区加载（消息区、会话列表）用骨架屏替代 `v-loading` 黑遮罩：浅灰圆角条/头像占位 + 微光动画（reduced-motion 关闭）；加载中禁用输入区交互并弱化显示。
- 其余局部 loading 在聊天作用域内覆盖 `.el-loading-mask` 为浅色遮罩 + 主题蓝 spinner。
- 切换会话后消息区稳定贴底：
  - 仅用户主动上滚时退出「贴底」；程序性高度变化（清空、渲染、骨架屏切换）不改贴底意图，切会话时重置为期望贴底。
  - 用 `ResizeObserver` 监听消息列表高度变化（不可用退回 `window.resize`），贴底时自动滚到底；在 `loading` 复位 + `$nextTick` 后执行一次贴底。
  - 滚到顶部加载历史前退出贴底，避免新消息把用户拉回底部。
