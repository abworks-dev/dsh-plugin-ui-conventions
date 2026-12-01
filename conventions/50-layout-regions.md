# 50 · 共享入口区的布局与编排（草案）

**状态：草案 v0.1（2026-11-30）。**

本章不规定某个管理器的界面，只规定**区域怎么划分、哪些条目能动、动了以后怎么持久化、怎么和别的插件共存**。任何实现只要满足本章，就可以称为「布局约定兼容」。

> 前置阅读：[§00 基本原则](00-principles.md)、[§20 侧栏底部入口](20-sidebar-footer.md)、[§25 卡片型占用者](25-card-occupants.md)、[§30 面板与浮层](30-panels.md)。

---

## 50.1 这一章解决什么

§00–§40 解决的是**单个入口长什么样**：高度、圆角、容量、卡片降级、焦点环。

本章解决的是**多个入口在同一个区域里谁在前、谁可见、谁被收起**：

- 插件 A 的入口在插件 B 前面还是后面；
- 用户不想看的入口能不能藏起来，之后能不能一键找回；
- 换一台机器、换一个工作区，布局能不能带走；
- 两个布局管理器同时安装时，谁说话算数。

这不是主题问题。主题改颜色、字体和材质；布局改**顺序、可见性、分组和预设**。两者可以叠加，但不能互相冒充。

---

## 50.2 术语

| 术语 | 定义 |
|---|---|
| **区域（region）** | 用户感知到的一块可编排空间，有稳定 ID，例如 `sidebar.footer`。一个区域可以由一个或多个宿主槽位组成。 |
| **槽位（slot）** | 宿主提供的注册单元，例如 `sidebar.footer.action`。槽位是插件注册的地方，不一定是用户看到的整块区域。 |
| **条目（entry）** | 区域里一个可独立识别的渲染元素，通常对应一个插件注册项，也可能是一个宿主固定项。 |
| **稳定键（stable key）** | 跨渲染、跨版本、跨语言都不变的条目 ID。见 50.5。 |
| **布局文档（layout document）** | 描述某区域顺序、隐藏、分组和选项的版本化 JSON。见 50.8。 |
| **固定锚点（anchor）** | 不能被隐藏或移出原位的宿主条目，例如设置、账号、当前视图。 |

**区域不是槽位。** `sidebar.top` 不是某个 `sidebar.header` 槽位，它由品牌、新会话、面板入口、工作区列表等多个槽位共同组成；`conversation.viewtabs` 也不是一个独立的 tabbar 槽位，而是 `conversation.view` 注册表在界面上的投影。**插件入口图标属于 `sidebar.footer` 的 `sidebar.footer.action`（头像/设置上方），不属于 `sidebar.top`。** 详见 [`dsh-omni-layout` 的区域地图](https://github.com/abworks-dev/dsh-omni-layout/blob/main/docs/design/region-map.md)。

---

## 50.3 区域清单

本章先固定以下五个区域。它们覆盖当前 DSH 桌面端最常见的共享入口；新增区域必须另开章节讨论，不能在实现里私自扩展。

| 区域 ID | 用户称呼 | 组成的宿主槽位 | 可编排的条目 | 固定锚点 |
|---|---|---|---|---|
| `sidebar.top` | 侧栏顶部（口语可叫 sidebar header） | `sidebar.brand.mark`、`sidebar.brand.name`、`sidebar.session.action`、`sidebar.workspaces`、`sidebar.panellist`、`sidebar.panellist.actions` | 面板入口条目（如「免费搜索」「更多」，位于新会话下方、工作区上方，无独立分组标题） | 品牌标记、品牌名、新会话行、工作区列表、面板入口的「更多」触发器 |
| `sidebar.footer` | 侧栏底部（sidebar footer） | `sidebar.footer.action`、`sidebar.settings` | 插件入口图标（`sidebar.footer.action`） | 设置/账号/头像座位 `sidebar.settings` |
| `rightbar` | 右侧栏（right sidebar） | `rightbar`、`rightbar.session`、`sidebar.right.pane.tab`、`sidebar.right.pane.tab.title` | 右侧栏已注册的 pane tab 及其标题动作 | 关闭/引导、当前 tab、右栏开关 |
| `conversation.header` | 会话头部（标题行与右上角） | `conversation.session.header.actions`、`.utilities`、`.corner` | 标题旁动作、右对齐工具 | `.corner` 只能有一个控件；右栏开关；当前会话身份 |
| `conversation.viewtabs` | 会话视图标签（tabbar） | `conversation.view`（注册表投影）、`conversation.session.header.views.actions` | 已注册的 View tab | `chat` 固定第一；当前激活的 View 不可隐藏 |

**预留区域（Phase 2，不在本章承诺内）**：`conversation.composer.bar`（输入框工具条）、`settings.nav`（设置导航）、`shell.leading`（窗口 chrome 左上角）、`shell.bottom`（三栏下方全宽条）。它们各自有独立的锚定和滚动规则，不能直接套用本章。

---

## 50.4 五条不变量

### I1 · 区域边界不可跨越

一个条目只能属于一个区域。**不允许**把 `sidebar.footer.action` 的条目拖到 `sidebar.top`，也不允许把 `conversation.view` 的 tab 拖进 `sidebar.panellist`。

跨区域搬家看起来很方便，但它会绕开宿主的注册关系：插件以为自己在 footer，实际渲染在顶部；插件的 `wide`、`count`、`order` 全部失真。跨区域的正确做法是**给上游提注册位置变更的 issue/PR**，不是运行时搬运。

> 唯一例外：`sidebar.panellist` 与 `sidebar.panellist.actions` 在同一个 `sidebar.top` 区域内，可以实现「面板入口 ↔ 更多菜单」的收纳，但这仍属于同一槽位族，必须由该区域的适配器统一处理。

### I2 · 不改造宿主容器

沿用 [§00 原则 1](00-principles.md#1-不改造宿主容器)：

- ❌ 改宿主容器的 `flex-wrap`、`flex-direction`、`gap`、`padding`、`align-items`
- ❌ 用 `:has()` / `[data-slot=…]` 反向选中宿主容器
- ❌ 把宿主节点 `appendChild` 到另一个父节点（re-parent）
- ❌ 修改宿主 React 管理的 `class`、`style` 属性
- ✅ 只在**同一父节点内**移动条目，或给条目加自己的 `data-dsh-layout-*` 标记

**为什么禁止 re-parent：** `dsh-sidebar-manager` 在 v0.11.0 曾把宿主节点包进 wrapper，结果触发 `NotFoundError` 白屏（issue #3）。宿主 React 的删除/更新操作找不到原父节点时，整个侧栏会崩，不是单个插件崩。

### I3 · 固定锚点不可动

以下条目永远不能被隐藏、移出原位或被其它条目挤走：

| 区域 | 固定锚点 | 原因 |
|---|---|---|
| `sidebar.top` | `sidebar.brand.mark`、`sidebar.brand.name`、`sidebar.session.action`、`sidebar.workspaces` | 身份、「新会话」与工作区列表是侧栏的入口语义 |
| `sidebar.footer` | `sidebar.settings` 及其中的设置/账号/头像 | 用户找不到设置会直接认为插件坏了 |
| `rightbar` | 关闭/引导、当前 tab、右栏开关 | 关不掉或不知道自己在哪，比不能排序更糟 |
| `conversation.header` | `.corner` 的唯一控件、右栏开关 | 宿主只给一个 corner 座位，替换会打架 |
| `conversation.viewtabs` | `chat` 第一、当前激活的 View | 藏掉当前视图会让中间区域空白 |

固定锚点可以被**样式**影响（主题、密度），但不能被布局管理器移动或隐藏。管理器最多在诊断里提示「该锚点占用了 N 像素」。

### I4 · 隐藏不等于卸载

「隐藏」只改变可见性，不改变注册关系：

- 条目仍然挂载，插件状态、WebSocket、计时器全部照常；
- 用 `data-dsh-layout-hidden` + CSS `display: none !important`，同时设置 `inert`，避免 Tab 键进入隐藏按钮；
- 不能用宿主 API 注销条目，不能卸载插件，不能把条目从 React 树里删掉；
- 管理器必须提供「已隐藏」列表，一键恢复；
- 被隐藏的条目如果变成当前激活项（例如用户从别处切换到了这个 View），必须自动显示，不能把用户困在空白页。

### I5 · 可逆与可诊断

- 每次应用布局前保存快照；撤销/重做至少 30 步；
- 导入前先 dry-run 出 diff，失败不改当前布局；
- 单个区域适配器失败时，只禁用该区域，其它区域继续工作；
- 卸载插件时必须移除所有 `data-dsh-layout-*` 标记并恢复原始顺序；
- 任何「无法排序/无法隐藏」都要能给出原因和上游提案入口，不能静默失败。

---

## 50.5 稳定键与声明属性

### 50.5.1 稳定键格式

推荐格式：

```text
<owner>/<plugin>#<entry>
```

示例：

```text
dsh-market/dsh-market#plugins
dsh-context/dsh-context#panel
dsh-better-sidebar/dsh-better-sidebar#files
```

同一个插件有多个实例时：

```text
<owner>/<plugin>#<entry>:<instance>
```

稳定键在当前区域内必须唯一。**不允许**用可见文案当唯一键：文案会本地化、会改、会重复（本机就同时出现过两个「上下文」tab，仅靠文案无法区分）。

### 50.5.2 声明属性

插件可以在自己的根元素上声明以下属性。它们对宿主完全惰性；没有布局管理器时不会产生任何效果。

| 属性 | 必填 | 值 | 作用 |
|---|---|---|---|
| `data-dsh-layout-key` | SHOULD | 稳定键 | 让管理器跨渲染识别同一条目 |
| `data-dsh-layout-region` | MAY | 区域 ID | 声明自己期望落在哪个区域；只用于诊断，不能强行跨区 |
| `data-dsh-layout-order` | MAY | 整数 | 默认顺序提示，见 50.6；用户布局优先 |
| `data-dsh-layout-label` | MAY | 本地化短标签 | 管理器列表里显示的名字；缺省用 `aria-label` / `title` |
| `data-dsh-layout-hideable` | MAY | `"true"` / `"false"` | 默认 `true`；固定锚点必须显式 `false` |
| `data-dsh-layout-group` | MAY | 字符串 | 默认分组，例如 `"data"`、`"device"` |
| `data-dsh-layout-managed-by` | 由管理器写 | 管理器名 | 标记该条目当前由哪个管理器接管，见 50.9 |

**降级顺序**（管理器必须实现）：

1. `data-dsh-layout-key`；
2. 宿主 slot 注册表里的 `entry id`（如果该版本暴露）；
3. 根元素的 `data-plugin-id` / `id` / `data-testid` / `name`（按顺序）；
4. DOM 签名：`tag + aria-label + 同标签序号`。

第 4 级只用于迁移旧布局，不能作为长期身份。管理器发现条目落到第 4 级时，应在诊断里提示插件作者补 `data-dsh-layout-key`。

### 50.5.3 示例

```html
<button
  data-dsh-layout-key="acme/dsh-weather#footer"
  data-dsh-layout-region="sidebar.footer"
  data-dsh-layout-order="40"
  data-dsh-layout-label="天气"
  data-dsh-layout-hideable="true"
  data-dsh-layout-group="device"
>
  …
</button>
```

---

## 50.6 默认 order 档位

`data-dsh-layout-order` 和宿主注册的 `order` 都只是**默认顺序**。用户在管理器里排过的顺序是绝对顺序，优先于任何默认值。

### 50.6.1 通用档位（除 footer 外的区域）

| 档位 | 用途 | 例子 |
|---|---|---|
| `0 – 9` | 固定锚点 | 品牌、新会话、设置、`chat` View |
| `10 – 29` | 主路径、每天都要用 | 插件市场、文件、会话搜索 |
| `30 – 49` | 次级功能 | 上下文洞察、代码评审 |
| `50 – 69` | 工具与辅助 | 导出、诊断、开发者工具 |
| `70 – 99` | 低频、实验、调试 | 内部测试入口 |

### 50.6.2 footer 例外

`sidebar.footer` 沿用 [§20.5](20-sidebar-footer.md#205-order-档位should)：

| 档位 | 用途 |
|---|---|
| `0 – 19` | 账号 / 身份 / 连接 |
| `20 – 39` | 会话 / 数据 / 内容 |
| `40 +` | 设备 / 端 / 外设 |

### 50.6.3 新条目插入规则

当插件升级后出现一个用户布局里没有的新条目：

1. 找到它所属的默认档位；
2. 插到同档位最后一个已存在条目之后；
3. 如果同档位没有条目，插到下一个档位之前；
4. 新条目默认**可见**，不能因为「用户以前隐藏过同组插件」就自动隐藏；
5. 在管理器里给它一个「新」标记，直到用户主动看过。

---

## 50.7 可隐藏性分级

| 级别 | 默认 | 说明 |
|---|---|---|
| `anchor` | 不可隐藏 | 见 50.4 I3；管理器必须拒绝并把原因写进诊断 |
| `conditional` | 条件可隐藏 | 当前激活的 View、正在被引用的面板；只有在切换到别的项之后才允许隐藏 |
| `optional` | 可隐藏 | 大多数插件入口 |
| `diagnostic` | 可隐藏 | 开发/诊断类入口；默认放在低频档 |

管理器必须能列出**所有**条目，包括已隐藏和因条件不可隐藏的条目。用户需要看到「为什么它不在这里」，而不是只看到空白。

---

## 50.8 布局文档

### 50.8.1 Schema

```json
{
  "schema": "dsh.layout/v1",
  "version": 1,
  "id": "profile-default",
  "name": "默认",
  "scope": "profile",
  "revision": 7,
  "updatedAt": "2026-11-30T10:00:00.000Z",
  "host": {
    "dsh": "0.2.3-alpha.2",
    "platform": "desktop"
  },
  "regions": {
    "sidebar.top": {
      "order": [
        "dsh-market/dsh-market#plugins",
        "dsh-market/dsh-market#market",
        "host/schedules#schedules",
        "dsh-context/dsh-context#panel",
        "forge-review/forge-review#review",
        "dsh-free-search/dsh-free-search#search"
      ],
      "hidden": [],
      "groups": [
        {
          "id": "default",
          "label": "扩展",
          "items": []
        }
      ],
      "options": {}
    },
    "sidebar.footer": {
      "order": [
        "ds-harness-remote/ds-harness-remote#workspace",
        "dsh-cost-meter/dsh-cost-meter#main",
        "dsh-chat-import/dsh-chat-import#footer",
        "dsh-mobile/dsh-mobile#footer"
      ],
      "hidden": [],
      "groups": [],
      "options": {
        "form": "auto"
      }
    },
    "rightbar": {
      "order": [
        "dsh-better-sidebar/dsh-better-sidebar#files",
        "dsh-better-sidebar/dsh-better-sidebar#changes"
      ],
      "hidden": [],
      "groups": [],
      "options": {
        "defaultTab": "files"
      }
    },
    "conversation.header": {
      "order": {
        "actions": ["host/session-panel#session-panel"],
        "utilities": [
          "dsh-better-sidebar/dsh-better-sidebar#bottom-toggle",
          "dsh-better-sidebar/dsh-better-sidebar#context-diagnostics"
        ]
      },
      "hidden": [],
      "groups": [],
      "options": {}
    },
    "conversation.viewtabs": {
      "order": [
        "host/chat#chat",
        "host/trajectory#trajectory",
        "dsh-context/dsh-context#context",
        "host/gallery#gallery",
        "bili-context/bili-context#bili-context",
        "dsh-context/dsh-context#fleet",
        "host/stats#stats"
      ],
      "hidden": [],
      "groups": [],
      "options": {}
    }
  },
  "orphans": []
}
```

### 50.8.2 规则

1. `schema` 必须是 `dsh.layout/v1`；`version` 是文档结构版本，不是插件版本。
2. `regions` 可以只出现部分区域；未出现的区域恢复默认顺序。
3. `order` 是**绝对顺序**；不在数组里的已知条目按 50.6.3 追加到末尾，并在导入预览里标出。
4. `hidden` 必须是 `order` 的子集；如果某个 key 只在 `hidden` 不在 `order`，导入时补到 `order` 末尾并警告。
5. `orphans` 保存当前宿主/插件里找不到的 key。不能因为插件暂时没加载就删掉用户数据；卸载确认后再清理。
6. `revision` 单调递增，用于多窗口冲突检测；写入前必须比较。
7. 导出文档不得包含 token、cookie、账号 ID 等隐私字段。
8. 导入必须先 dry-run：列出新增、缺失、移动、隐藏、冲突五类 diff；用户确认后才写入，并在写入前自动备份。

---

## 50.9 共存与接管

同一个区域同时被两个管理器接管，会出现两套拖拽手柄、两次 DOM 重排、互相覆盖顺序。本章要求：

1. **单写者**：一个区域在同一时刻只能有一个 `data-dsh-layout-managed-by` 的值。
2. **先检测后接管**：启动时扫描已知管理器标记（`data-dsh-layout-managed-by`、`data-uihub-*`、`data-snc-*` 等）。发现重叠时，默认进入 **observe-only**，只显示「该区域由 X 管理」，不写 DOM。
3. **用户显式转移**：用户可以在管理器设置里选择「由 dsh-omni-layout 接管此区域」；接管前先请对方释放标记，或至少确认当前会话没有拖拽进行中。
4. **不抢写**：没有显式转移时，任何布局管理器都不得写入已被别人标记的区域。
5. **可退出**：卸载或停用管理器时，移除自己的 `data-dsh-layout-managed-by`，恢复原顺序。恢复顺序来自本插件第一次接管时的快照，不来自另一个管理器的状态。

这条规则是为了避免 `dsh-sidebar-manager`、`dsh-sidebar-organizer`、`dsh-ui-hub` 等同时安装时的「拖一下弹三下」问题。接管不是合并，必须二选一。

---

## 50.10 上游提案的最低礼仪

布局管理器可以帮插件作者发现「这个条目不能排序/不能隐藏」的原因，也可以生成改进提案，但外联行为必须满足：

1. **本地生成，默认不联网**：先生成 `proposal.md`、`preview.html`、可选 `patch.diff`，用户在本地预览。
2. **逐次同意**：每次提交 issue/PR 前，展示目标仓库、标题、正文、标签、文件变更，并要求用户勾选「我确认以我的 GitHub 账号提交」。不能有一次性的「全部同意」。
3. **先查重**：用目标仓库的 issue 搜索查 `dsh-plugin-ui-conventions`、关键词和插件名；已有 open/closed 提案时不重复提交，改为补充评论或引用。
4. **尊重模板**：读取目标仓库的 `CONTRIBUTING.md`、`.github/ISSUE_TEMPLATE/*`、`CODE_OF_CONDUCT.md`；模板要求什么就填什么。
5. **一次一个插件**：不群发、不批量 @、不跨仓库复制同一段话。
6. **限频**：同一插件 30 天内最多 1 次；同一用户每天最多 3 次；维护者关闭或拒绝后不再重复。
7. **证据可复现**：附 DSH 版本、插件版本、槽位、当前 DOM 尺寸/顺序、最小复现步骤；不附本地截图中的隐私内容。
8. **PR 最小化**：一个 PR 只做一件事；跑目标仓库测试；遵守 DCO/签名要求；在 PR 描述里链接对应 issue。

> 这些规则适用于布局管理器，也适用于任何想批量做「社区 UI 改进」的 agent。**没有用户逐次同意，不得向第三方仓库写入。**

---

## 50.11 验收清单

实现本章的插件至少要通过：

- [ ] 五个区域都能列出条目，并区分固定锚点、可隐藏、条件可隐藏。
- [ ] `sidebar.top` 的排序/隐藏与 `dsh-sidebar-manager` v0.12.x 的行为兼容，能导入其 v3 state。
- [ ] `sidebar.footer` 的排序不改变 §20 的 42/36 几何和容量判定。
- [ ] `conversation.header` 的 actions/utilities 分道排序，`.corner` 不被移动。
- [ ] `conversation.viewtabs` 的 `chat` 固定第一，当前 View 不可隐藏，More 菜单顺序与 tabbar 一致。
- [ ] `rightbar` 的 tab 排序/隐藏不会关闭当前 tab，也不会改右栏宽度（宽度由宿主 API 控制）。
- [ ] 刷新、重启、换窗口后布局保持；多窗口写入有 revision 冲突提示。
- [ ] 导入非法 JSON 不改当前布局；导入合法但含未知 key 时保留在 `orphans`。
- [ ] 单个区域适配器抛错时，其它区域可用，且 UI 给出诊断。
- [ ] 卸载后所有 `data-dsh-layout-*` 清除，原始顺序恢复。
- [ ] 键盘：`Alt+↑/↓` 排序、`Space` 切换可见、`Esc` 退出、`Ctrl+Z` 撤销；焦点环可见。
- [ ] 无宿主容器 CSS 变更、无 re-parent、无条目卸载。
- [ ] 上游提案默认零网络；每次外联都有用户确认记录。

---

## 50.12 扩展布局区域（v0.2 范围）

以下七个**扩展布局区域（Extension Regions）**与 v1 的五个**基础布局区域（Base Regions）**同属**管理范围**：使用同一套编辑器、布局文档、撤销与导入导出；但兼容等级为 **Extension（适配器级）**，不默认获得 Base 的跨版本稳定承诺。晋升为 Base 的条件见 [`dsh-omni-layout` 设计稿 §5A.6](https://github.com/abworks-dev/dsh-omni-layout/blob/main/docs/design/dsh-omni-layout.md#5a6-基础布局区域与扩展布局区域不是永久等级)。实现前必须重新核对宿主槽位和「同一父节点内可逆重排」条件。

| 扩展布局区域 | 宿主槽位 | 优先级 | 可管理 | 固定/不纳入 |
| --- | --- | --- | --- | --- |
| `conversation.composer` | `conversation.composer.bar` → `conversation.input.left` / `right` / `dock` | P1 | 输入工具行控件、输入卡片下方环境条目的排序/显隐 | 编辑器、发送、附件、权限、Plan |
| `conversation.message-actions` | `conversation.chat.assistant-actions`、`conversation.chat.turnTail` | P1 | 单条消息动作、Turn 尾部动作的排序/显隐 | 复制、分支等宿主基础动作；赞/踩由 `message-feedback` 提供 |
| `conversation.session-panel`（「环境」卡片） | 无公开 slot；`conversation.session.header.utilities` 的 `session-panel` occupant 内部的「环境」分栏 | P1/P2 | 整卡显隐与在 utilities 内的相对位置；隐藏需二次确认并保留恢复入口；卡内事实行只读 | 项目行、检出行、本地变更行、连接行；卡内字段不拆开、不改名、不重排 |
| `settings` | `settings.section.icon`、`settings.action` | P2 | 设置导航图标、设置内容列头部动作的排序/显隐 | Close、设置内容主体 |
| `sidebar.workspaces` 行内动作 | `sidebar.workspaces.session.row.action`、`sidebar.session.row.trailing` | P2/P3 | 仅会话行 hover 按钮/行尾图标的排序/显隐；工作区列表本身固定在 `sidebar.top` | 会话标题、当前会话、工作区列表 |
| `shell.bottom` | `shell.bottom`（single） | P3 | 整条全局状态栏显示/隐藏 | 只有一个占位，多个插件需先有聚合者 |
| `conversation.hero.options` | `conversation.hero.options`（list） | P3 | New Session 行右侧选项的排序/显隐 | 新建工作树（当前宿主唯一项） |

**不建议纳入**：`shell.leading`（窗口 chrome 控件）、`shell.overlay`（帧级浮层）、`root` / `main`（宿主框架）、`contextMenu` 等瞬态浮层。

扩展的准入条件仍是三条：**有稳定键、能在同一父节点内可逆重排、有固定锚点兜底**。缺少任何一条，只能做只读展示或整条显隐，不做条目级布局管理。

### 50.12.1 环境卡片的受保护字段

`conversation.session-panel` 是宿主 `session-panel` 的「环境」分栏，不是独立插件。整卡可以显隐和调整在 `utilities` 中的相对位置，但卡内以下字段是**受保护字段**：

- **项目行**：当前会话所属项目/工作区（项目名，必要时带项目图标或路径）。P0 事实行，始终显示，不隐藏、不改名、不搬家。
- **检出行**：当前检出分支；分离 HEAD 时为「不在分支上」+ 缩写提交；检出类型按宿主枚举。P0 事实行，始终显示。
- **本地变更行**：仅在 `branch` 范围有文件变更时出现，显示变更文件数、新增/删除行数；点击打开右侧栏「本地变更」。P0 事实行，出现时始终显示，点击行为不变。
- **连接行**：面板流断开时在末尾出现，显示连接状态与重连入口（具体文案由宿主决定）。P0 事实行，出现时始终显示。
- **「环境」标题与折叠箭头**：卡片外壳，P1；允许整卡折叠/展开，不允许改名。

卡内顺序固定为 **项目 → 检出 → 本地变更 → 连接**；不得重排、改名、起别名、拆分、跨区搬运，也不得对单个字段使用 `display:none` / `inert`。受保护字段不是插件条目：不生成 stable key、不参与 order 档、不计入可编排条目数。整卡隐藏是唯一允许的批量操作，必须二次确认，并在 `session-panel` 恢复气泡或布局面板保留「恢复环境卡片」入口；重新显示时按固定顺序恢复。

### 50.12.2 基础布局区域与扩展布局区域的分级

- **基础布局区域（`tier: "base"`）**：有公开 list/keyed 槽位或稳定注册 API、同父可逆重排、稳定键、固定锚点齐全；承诺跨 DSH 小版本不降级。
- **扩展布局区域（`tier: "extension"`）**：通过适配器接入，管理能力与基础布局区域同级，但宿主升级时允许先降级为只读或整区显隐；满足 50.12 准入条件并连续两个 DSH 版本（桌面端 + Web）通过回归、至少两个真实第三方插件共存后，可晋升为基础布局区域。

扩展布局区域不是「次要功能」，而是**兼容等级较低的同一管理内容**。晋升细则见 [`dsh-omni-layout` 设计稿 §5A.6](https://github.com/abworks-dev/dsh-omni-layout/blob/main/docs/design/dsh-omni-layout.md#5a6-基础布局区域与扩展布局区域不是永久等级)。
