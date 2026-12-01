# DSH 插件 UI 约定

**Unofficial community conventions for DeepSeek Harness plugin UI.**

> ⚠️ **非官方**：本仓库由社区成员维护，不是 DeepSeek 官方规范，未经官方审核或推荐。引用时请保留这一说明。
>
> 状态：`sidebar.footer.action`（侧栏底部入口）与 §25 卡片型占用者已按形态 A 转正为正式规范；§50（共享入口区的布局与编排）为 2026-11-30 新增草案 v0.1；其余章节为 **草案（draft）**，可以讨论，但不要当成承诺。

## 为什么需要它

DSH 的侧栏、面板等区域由宿主提供容器，插件往同一个容器里塞自己的入口。一旦有两个以上插件占据同一区域，各自定义的几何会立刻变成视觉噪音：同一排出现 36 / 42 / 49 三种高度、8 / 12 / 50% 三种圆角、有的带字有的不带字。

这些问题的根因是同一个：**宿主容器只提供位置，不提供尺度**。于是每个插件都自己解一次，解法还互相冲突——有人给宿主行注入 `flex-wrap`，有人用 `:has()` 改宿主，有人把入口做成 49px 高。

本约定补充共享容器里的**入口尺寸、间距、容量判定和排列顺序**，让插件不必知道邻居是谁也能对齐；通用样式和组件行为沿用 DSH 官方规范。

## 适用边界

| 是 | 不是 |
|---|---|
| 约定插件在**宿主提供的共享容器**里该长什么样 | 不要求宿主改布局，也不代表官方路线 |
| 只覆盖**有实践验证**的部分，其余标 `草案` | 不是完整设计系统，不覆盖业务功能 |
| 可以被 issue / PR 永久引用的稳定文本 | 不是插件评审标准，不构成准入门槛 |

## 表述口径

本仓库文档以宿主组件（DSH 自带）的实际样式为依据，只客观陈述数值来源（文件、行号、token）；不使用「官方反推」「权威」「最准确」这类自我背书措辞。引用时请保留文首的「社区约定，非官方」说明。

## 使用顺序：官方规范为底，社区约定补充

1. **确认目标 DSH 版本**：以用户指定的版本或实际部署版本为准；支持多个版本时，核对受影响的版本。版本未知就标明，不默认用最新版代替。
2. **先查与改动相关的官方规则**：从 [§10](conventions/10-host-tokens.md) 查宿主样式和令牌，涉及菜单、面板或浮层再从 [§30](conventions/30-panels.md) 查共享组件与圆角。优先读目标版本的随附文档或对应版本的源码；链接指向的最新版只用于导航，不能证明旧版支持同一 API。
3. **再用社区约定**：按钮入口看 [§20](conventions/20-sidebar-footer.md)，卡片看 [§25](conventions/25-card-occupants.md)，展开内容再看 [§30](conventions/30-panels.md)。官方定组件、主题和通用交互，本仓补入口对齐、同槽共存和侧栏锚定；如有冲突，以目标宿主的官方契约为准。
4. **分开报告**：分别说明官方兼容性（版本、已核验的规则、未核验项）与社区检查（适用章节、审计结果、实测范围）。只跑本仓审计不能证明符合官方规范。

## 章节

| 章节 | 内容 | 状态 |
|---|---|---|
| [00 · 基本原则](conventions/00-principles.md) | 五条硬原则：不改造宿主容器、单一判定输入、全有或全无…… | v1.0 |
| [10 · 宿主 token 与尺度基准](conventions/10-host-tokens.md) | 侧栏间距 token、入口圆角基准、行高与图标尺寸（通用梯级见官方） | v1.0 |
| [15 · 图标画风与墨迹盒](conventions/15-icon-artwork.md) | 16×16 网格、1.0/1.3 用户单位描边、`currentColor`；图标态/文字态墨迹盒与品牌 logo 例外 | 草案 |
| [20 · 侧栏底部入口（footer.action）](conventions/20-sidebar-footer.md) | 两态几何、容量规则、order 档位、适配指南、反模式、窄屏/触屏图标态、纵向列与文案 | **v1.2 · 已实践** |
| [25 · 卡片型占用者](conventions/25-card-occupants.md) | 卡片型（信息卡/数据卡）与按钮型共存的三种形态与硬规则；25.6 纵向栈/窄栏降级 | **v1.3 · 形态 A 正式规范** |
| [30 · 入口卡片与浮层](conventions/30-panels.md) | 菜单卡 / 锚定卡 / 居中面板三形态、卡片皮肤与几何、反模式与组件来源 | 草案 v0.9 |
| [40 · 状态、焦点与可访问性](conventions/40-states-and-a11y.md) | 焦点环、hover/active、图标态的命名 | v1.0（部分） |
| [50 · 共享入口区的布局与编排](conventions/50-layout-regions.md) | 五个区域、稳定键、`dsh.layout/v1` 布局文档、共存与单写者、上游提案礼仪 | 草案 v0.1 |
| [90 · 参考实现](conventions/90-reference-implementations.md) | 已采纳插件的版本、代码位置、实测数字 | v1.0 |

### 设计文档：dsh-omni-layout

基于 §50 的参考实现已独立建仓：[dsh-omni-layout](https://github.com/abworks-dev/dsh-omni-layout)。设计稿说明「为什么做区域受限的布局引擎、五个区域怎么映射、运行时怎么和 React 共存、怎么给上游提 issue/PR」：

- [设计稿：多区域布局管理器](https://github.com/abworks-dev/dsh-omni-layout/blob/main/docs/design/dsh-omni-layout.md)
- [区域地图：截图 → 槽位](https://github.com/abworks-dev/dsh-omni-layout/blob/main/docs/design/region-map.md)
- [附录 A：调研与源码事实](https://github.com/abworks-dev/dsh-omni-layout/blob/main/docs/design/dsh-omni-layout-appendix.md)

## 已验证的采纳情况

| 插件 | 版本 | 落地提交 |
|---|---|---|
| [`dsh-chat-import`](https://github.com/Nwflower/dsh-chat-import) | 0.26.8 | `52da14e`（issue #120） |
| [`ds-harness-remote`](https://github.com/liguobao/ds-harness-remote) | 0.6.7 | `206c25e`（PR #498，issue #462） |
| [`dsh-mobile`](https://github.com/saya-ch/dsh-mobile) | 0.8.14 | `b794e32`（PR #452，issue #440） |
| [`dsh-cost-meter`](https://github.com/Han-1413141/dsh-cost-meter) | 1.9.86 | `PR #577`（issue #576）· 卡片型，§25 方案 A |

三个入口并排的效果（模拟宿主渲染：真实插件构建产物 + 宿主 CSS，非实机截图）：

![三个入口并排](docs/images/03-three-seats-268.png)

## 怎么引用

在 issue / PR 里直接引用章节链接，例如：

> 本插件遵循 [DSH 插件 UI 约定 §20 侧栏底部入口](https://github.com/abworks-dev/dsh-plugin-ui-conventions/blob/main/conventions/20-sidebar-footer.md)（社区约定，非官方）。

## 给插件作者 / AI 助手：迁移 skill

`skills/dsh-ui-conventions/` 是一个给 agent 用的迁移助手，装上后可以让 AI 直接读着你插件的代码改：

- [迁移 Skill](skills/dsh-ui-conventions/SKILL.md) —— 先核对目标版本的官方规则，再按社区约定分类、迁移和验收。
- `scripts/audit.mjs` —— 只读的社区规则扫描，只能发现部分源码问题：`node skills/dsh-ui-conventions/scripts/audit.mjs <插件仓库>`。
- `scripts/propose.mjs` —— 只读外联提案生成器：`node skills/dsh-ui-conventions/scripts/propose.mjs <插件仓库> --out out/<repo>`（产出 issue 草稿 + before/after 预览图，绝不自动开 issue）
- `references/footer-lane.ts` —— 可直接拷走的容量契约实现（MIT）

安装：把 `skills/dsh-ui-conventions/` 整个目录放到 DSH 的 skills 目录（`$DSH_HOME/skills/`）即可。

## 版本策略

- 语义化版本：`v1.x` 只做澄清与新增（不改已有数值）；改数值或改判定规则必须进 `v2.0`，并在 [CHANGELOG](CHANGELOG.md) 写明迁移方式。
- 约定数值如有真实反例（某个尺寸在真实宿主里不可行），请开 issue 附测量数据；本仓库只接受能复现的修正。

## 许可

[MIT](LICENSE)
