---
name: vue2-chat-float-redesign
description: 把 Vue2 + Element UI 后台管理系统的独立聊天页改造为常驻悬浮聊天窗，并统一聊天模块的设计令牌、弹窗层级、消息/会话/输入区等 UI 与交互。当用户提到「聊天浮窗」「悬浮聊天窗」「聊天 UI 统一」「聊天模块改造」「聊天页接入悬浮窗」「聊天体验优化」或要求按 cxt-cloud.manager 的聊天方案改造其他项目时使用。
---

# Vue2 聊天悬浮窗与聊天 UI 统一改造

## 适用前提

- Vue2 + Element UI 2.x 的后台管理系统。
- 项目已有至少一个独立路由的聊天页（左侧会话/分组、中间消息与输入、右侧详情栏），依赖 WebSocket 长连接与 HTTP 接口。
- 目标效果：聊天在任意后台页面常驻——顶栏固定入口按钮 + 悬浮窗（拖拽、八向缩放、最大化、最小化、简洁模式）；进入聊天路由时切为页面形态；页面形态、悬浮窗、最大化、简洁模式共用同一个工作区实例和同一条连接。

不适用：Vue3/React、从零新建聊天功能、需要改动后端协议的需求。

## 改造不变量（MUST）

1. **唯一实例**：在 Home 挂常驻宿主 `ChatFloatHost`，由宿主懒加载当前类型的工作区；页面形态、悬浮窗、最大化、简洁模式、最小化都只改变宿主状态与 CSS，绝不渲染两份工作区或建立两条 IM 连接。
2. **路由页占位壳**：原聊天路由页只保留隐藏占位壳，聊天主体抽为 `ChatWorkspace.vue`（原业务子组件不改）；路由 `path/name/meta` 不变，菜单、标签栏、权限判定照旧。
3. **单一数据源**：宿主统一维护形态、当前聊天类型、权限、未读数、新消息提示、偏好、连接状态；入口按钮只展示状态并转发点击。
4. **不动业务逻辑与接口**：只做只读汇总方法、事件转发、宿主联动与样式；接口、消息收发、权限条件、数据流不改。旧脚本式 keep-alive hack / DOM 搬运禁止引入。
5. **样式作用域隔离**：设计令牌只在聊天工作区根、悬浮窗根上声明；`append-to-body` 挂到 body 的弹层不继承变量，必须写 `var(--chat-*, 回退值)` 或在弹层根重新声明；**禁止改全局 `style.scss` / `element.scss`**。
6. **聊天弹窗必须挂 body**：聊天工作区内的 `el-dialog` 一律 `append-to-body` 并加公共类 `chat-dialog`（悬浮窗是 `position: fixed; z-index: 1900` 的层叠上下文，不挂 body 时遮罩会盖住弹窗）。
7. **事件驱动优先**：宿主与工作区用 props/events 通信，顶栏入口与宿主用项目已有事件总线（如 `window.eventBus`）；不新增轮询或 DOM 观察。
8. **先勘察后动手，增量可回滚**：业务接口、权限、连接实现不同时先向用户确认适配方案；按阶段实施，每阶段可单独验证与回退。

## 执行流程

第一步必须读 `references/01-discovery-and-adaptation.md` 并输出勘察表；确认后再逐阶段推进。每阶段的验收项见 `references/06-verification.md`。下表的「先读」列编号对应 `references/` 下的同名文件。

| 阶段 | 内容 | 先读 | 阶段验收 |
|---|---|---|---|
| 0 勘察 | 梳理路由、聊天模块、入口、权限、连接、接口、弹窗、样式体系，标记待适配项 | `01` | 勘察表完整，无未确认假设 |
| 1 抽离工作区 | 原页面改占位壳，抽 `ChatWorkspace.vue`，保留原业务组件 | `02` §1–2 | 进入聊天路由与改造前行为一致 |
| 2 宿主与浮窗 | `floatPrefs`、宿主状态机、`ChatFloatWindow`、`ChatFloatTrigger`、Home/Header 接入 | `02` §3–9，`03` §1–2、§8 | 四态切换、路由联动、权限、刷新恢复、单连接 |
| 3 浮窗交互 | 拖拽/八向缩放/最大化/简洁模式/四列分栏/列宽拖动/标题栏/窄窗降级/无障碍 | `03` | 位置尺寸与列宽记忆、键盘可达、窄窗不挤压 |
| 4 设计令牌 | `chat-ui.scss` 令牌、作用域、Element UI 弹层类、弹窗层级与遮罩关闭 | `04` | 悬浮窗与页面形态下弹窗可见可操作，其他页面样式无变化 |
| 5 功能与 UI | 会话/分组/消息/输入区/附件/记录搜索/文件预览/H5 分享/连接状态/多类型接入 | `05` | 按模块清单验收 |
| 6 回归 | 形态 × 聊天类型回归矩阵、单测、lint | `06` | 全部通过 |

只改悬浮窗外观时，完成阶段 0–4 即可；完整改造再继续阶段 5。涉及第二种聊天模块（如群发管理）时，按 `02` §10 接入，复用同一宿主。

## 关键速查

- **宿主形态**：`mode = idle | page | floating | minimized`；`maximized`、`compact` 为独立布尔；`floating` 内含普通窗口、最大化、简洁模式。
- **入口事件总线**：宿主广播 `chat-float:state`（`{ visible, active, unread }`）；按钮发送 `chat-float:request-state`、`chat-float:toggle`；菜单权限刷新后通知 `chat-float:permissions-updated`。
- **工作区契约**：props `columnWidths / compact / showMember / sessionName`（可选 `isBan`）；events `new-message / connection-change / conversation-manage / session-change / unread-change / empty-change / col-widths-change`（可选 `mass-view-change`）；暴露方法 `getUnreadTotal()`、`openSession(session)`。
- **持久化键**：`localStorage['cxt_chat_float_prefs_v1']`（rect、compactRect、lastType、compact、showMember、groupWidth、listWidth、memberWidth）；`sessionStorage['cxt_chat_float_session_v1']`（mode、activeType、maximized，用于刷新恢复）。
- **几何常量**：`CHAT_MIN_W 360`；`GROUP_COL_W 250`（160–320）、`LIST_COL_W 240`（200–400）、`MEMBER_COL_W 320`（200–480）；`MIN_H 380`、`COMPACT_MIN_H 420`；标题栏窄窗阈值 420，连接状态简化阈值 520。
- **层级**：悬浮窗/宿主 `z-index 1900`，toast `2200`；页面形态 `is-page` 重置为 `position: static; z-index: auto`；弹窗靠 `append-to-body` 交给 Element PopupManager（2000+）。
- **参考实现**：`references/reference-implementation.md` 列出 cxt-cloud.manager / `cxt_admin_3.0` 中对应文件与设计文档位置，可按需查阅，但目标项目中要按自身接口与命名适配。

## 执行输出要求

1. 先输出「勘察表 + 业务适配清单 + 分阶段计划」；有多种适配思路时列备选并注明推荐项，等待确认后再改代码。
2. 严格按阶段落地，每阶段说明改动范围与验证结果；不要一次性铺开大量文件。
3. 目标项目缺少前提能力（无权限方法、无事件总线、非 Element UI 2.x、无独立聊天路由）时，先说明差异与替代方案，再决定是否继续。
4. 遵循目标项目自身的代码风格与接口规范；本 skill 中的路径、类名、方法名是参考实现的约定，需映射到目标项目。
