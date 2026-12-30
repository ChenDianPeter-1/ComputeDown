# 视觉设计防丑十条规范（R06+ 与展厅通用）

本文档沉淀自对 ComputeDown R01–R05 旧版 HTML 报告的视觉与编辑审查，用于约束 R06–R10 全部报告及 GitHub Pages 展厅（`index.html`）的视觉品质。

## 零、R01–R05 旧版视觉痛点基线

| 维度 | R01 | R02 | R03 | R04 | R05 | 问题实质 |
|---|---:|---:|---:|---:|---:|---|
| 模板复用 | 完全同套 `:root` | 同套 | 同套 | 同套 | 同套 | 5 篇跨学科案例共用 `#FAF8F4` 奶油色 + `#D95D39` 橙 + 2 团径向渐变 + 4 列数据卡 + 2 折叠框 |
| `border-radius` / `box-shadow` / `999px` 胶囊 | 31 / 11 / 9 | 20 / 7 / 5 | 22 / 7 / 5 | 23 / 7 / 6 | 25 / 8 / 3 | 互动区常见 **4 层嵌套圆角框**，呈现廉价 SaaS 面板感 |
| 正文裸 OS Emoji（总计 87 个） | 26 | 14 | 16 | 14 | 17 | 跨平台渲染不一致、卡通杂乱，替代不了空间机制说明 |
| 定制内联 `<svg>` 数量 | 0 | 0 | 0 | 1 | 0 | 仅 R04 有一张曲线图，其余 4 篇零视觉叙事 |
| `--accent: #D95D39` 对比度 | 失败 | 失败 | 失败 | 失败 | 失败 | 对 `#FFFFFF` **3.77:1**、对 `#FAF8F4` **3.55:1**、对 `#FDF0EC` **3.38:1**，全部低于 WCAG AA 4.5:1 |

其他共性缺陷：单一默认无衬线栈缺乏刊物级气质；数字未启用 `tabular-nums`；红绿大色块对撞像警报横幅；移动端 `max-width: 820px` 下直接 `.nav-links { display: none; }` 删光导航；部分 `input:focus` 移除默认描边却未补 `:focus-visible`；R04 滑块缺 `aria-valuetext`，部分标签页缺完整 `role="tablist"` / `aria-selected` / 键盘方向键支持。

---

## 一、十条反丑视觉铁律

### 1. 有意图的字体搭配与层级（Typography Pairing & Hierarchy）
- 禁止全站只用一套默认无衬线字体包打天下。
- 按所选风格配齐三类角色：**标题展示字**（衬线、紧凑黑体或楷体）、**中文阅读正文字**（清爽易读）、**等宽数字/代码字**（严格限定于数字、比对值、代码与编号，并开启 `font-variant-numeric: tabular-nums`）。
- 建立明确字号落差：主标题 `h1 >= 2.6 × 正文字号`；长文阅读行宽控制在 `34–42em`（约 `≤ 68ch`）；正文行高 `1.75–1.85`，大标题行高 `1.15–1.28`。
- **Windows 中文字体防翻车铁律（零 CDN 本地栈）**：
  - 字体栈必须遵循**拉丁字体在前 + 已安装 CJK 字体在后**（例如 `"Sitka Display", "Georgia", "Noto Serif SC"` / `"Segoe UI Variable Text", "Segoe UI", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI"` / `"Cascadia Mono", "SFMono-Regular", ui-monospace, Consolas, monospace`）。
  - 严禁把 macOS 专属字体（`STKaiti`、`Kaiti SC`、`Songti SC`）放在栈首而漏写 `Noto Serif SC` / `Noto Sans SC`，否则 Windows 11 会直接回退到锯齿 **`SimSun`**。
  - **禁用 `Courier New`**；中文展示标题**禁止负字距**（如 `-0.04em` / `-0.03em`，改用 `0.01em`–`0.03em`）及**合成 `800` 粗体**；`14px` 左右小字正文、问答与分页标签一律使用清晰黑体（无衬线），衬线仅用于报头、大标题与引语。

### 2. 消灭“卡片汤”嵌套（Kill Card-itis, Max 1 Bordered Container Level）
- **严禁**“带阴影圆角卡 → 浅底带边框舞台 → 虚线带边框小卡 → 小胶囊标签”式多层套娃。
- 每个内容区域最多允许 **1 层**带边框或底色抬升的容器；内部子模块优先使用 **1px 细分割线（hairline rule）、大面积留白、字号与底色色带**来区分层级。
- 仅把独立边框留给真正的互动仪器或关键提示框。

### 3. 定制内联 SVG 机制图替代原生 OS Emoji（Bespoke Inline SVG Over Raw Emojis）
- 标题、步骤卡片、按钮、标签页、导航与故事主流程中**禁用裸 OS Emoji**（如红绿圆点、试管、书本、机器人等）。
- 凡是需要解释原理、先后顺序或对比关系的段落，改用**定制内联 `<svg>`**（设置 `viewBox`、克制线条权重、语义色变量、`role="img"` 或 `aria-label`），让图真正讲清 Bug 怎么发生、怎么被修好。
- 涉及状态标识时，用极简几何圆点/方块 SVG 或简洁文字徽章代替 Emoji。

### 4. 严格的 60-30-10 配色克制与 WCAG AA（≥ 4.5:1）
- 每份报告遵守 **60% 主画布底色 + 30% 中性正文/辅助灰 + 10% 主强调色**。
- 允许一个克制的辅助色用于细小数据标记或对比状态，**禁止**大面积刺眼红绿背景墙并排对撞（避免“交通灯警告横幅”观感）。
- 上线前必须核验全部前景色/背景色组合（正文、弱化说明、强调标签、胶囊徽章、按钮文字）：
  - 普通文本（`< 24px` 非粗体）：**`≥ 4.5:1`**
  - 大号粗体标题（`≥ 24px` 或 `≥ 18.66px` bold）：**`≥ 3:1`**
  - 暗色主题亮色按钮底色（例如 `#3FB950`）必须搭配深色按钮文字（`#0C1117`，对比度 **7.46:1**），严禁误配白字（仅 2.54:1）。

### 5. 富于变化的编辑排版节奏（Varied Editorial Scroll Rhythm）
- 拒绝千篇一律的“小标签 + h2 + 导语 + 4 个等宽卡片”连续堆叠。
- 交替编排**通栏色带、非对称双栏（文字 + 图示）、宽幅互动舞台、窄栏深读、重点引语**等结构，让滚动过程有呼吸感与视觉起落。
- 首屏不必强塞 4 张等高统计卡；按所选叙事逻辑决定首屏是案情导语、交互探针、头牌结论还是分镜封面。

### 6. 零黑话且原生融入页面的互动实验区（Native Interactive Labs）
- 互动实验直接生长在当前页面的版式语法上，不包装成臃肿浮夸的“独立弹窗/SaaS 工作台”。
- 控件反馈必须即时、直观，逻辑必须与真实补丁或实测数据一致，并同步呈现一句**大白话变化结论**。
- 禁止无意义的装饰按钮或假进度条。

### 7. 清除行内 `<code>` 涂鸦（Zero Inline `<code>` Graffiti）
- 禁止在中文叙述句中频繁插入浅底圆角 `<code>` 药丸碎片（会把阅读节奏切碎成灰色补丁）。
- 仅在需要精确复制、核对或对比的代码/标识符上使用行内代码样式，且绝大多数应放在**互动实验对比栏**或**折叠的「给工程师看的附录」**里；正文里引用概念时用自然中文和克制的加粗。

### 8. 克制且有意义的动效与控件反馈（Purposeful Motion & Calm Controls）
- 过渡动画简洁利落（`150–250ms ease`），只服务于状态切换、视图展开与焦点引导；**禁止使用 `transition: all`**。
- 必须支持 `@media (prefers-reduced-motion: reduce)`，但避免粗暴地全局一刀切 `0.01ms` 抹掉即时状态反馈；应只关闭装饰性位移或循环动画。
- 禁止给静态不可点击的展示块添加悬停弹跳（如无意义的 `translateY(-2px)`）。

### 9. 零 CDN 离线自包含可靠性（Offline Zero-CDN Reliability）
- 单份报告必须是双击即开的**纯本地自包含 `.html`**。
- 严禁依赖 Google Fonts、外部图标库、第三方 JS/CSS CDN、外部图片或统计追踪脚本。
- 使用优雅的本地中英文字体降级栈 + 内联 `<svg>` + 原生 CSS/JS 实现全部质感与互动；给代码/仓库标识符加 `translate="no"`，并配齐基础 `@media print` 分页规则（标题不断页、图块 `break-inside: avoid`、打印隐藏导航）。

### 10. 移动端优先、浏览器表面与无障碍规范（First-Class Mobile, Surface & A11y）
- 在 `390px` 窄屏下严禁横向滚动溢出，并**保留可用导航**（例如可横向滑动的紧凑章节跳转条或简洁目录，绝不允许直接 `display: none` 删掉导航）。
- 使用 `clamp()` 做平滑缩放（负数写 `calc(-1 * clamp(...))`，勿写 `-clamp()`）；大标题加 `text-wrap: balance`，锚点加 `scroll-margin-top`，按钮/标签加 `touch-action: manipulation`，弹性子项加 `min-width: 0`。
- 用调色板变量统一浏览器原生表面：`::selection`、`caret-color`、`text-underline-offset`；暗色主题（如方向 C）必须显式声明 `color-scheme: dark` 并设置 `<select>` 的 `background` / `color`，防止 Windows 原生下拉框变刺眼白底。
- 所有可交互元素保留清晰 `:focus-visible` 焦点环（不可只写 `outline: none;` 而不补替代样式）；标签页组件实现 `role="tablist"` / `role="tab"` / `aria-selected` 及方向键切换；滑块补充 `aria-valuetext`；内联 `<svg>` 提供 `aria-label` 或标记 `aria-hidden="true"`。

---

## 二、反 AI 模板味硬禁用清单（Anti-AI-Slop Bans）

除上述十条外，吸收自 `anthropics/skills`、`pbakaus/impeccable`、`nicobailon/visual-explainer` 与 `zarazhangrui/frontend-slides`：

- 禁止在圆角卡片单侧贴一条粗彩色竖条（典型廉价 AI 提醒卡风格）。
- 禁止在每个小标题上方机械堆叠拉宽字距的全大写英文眉标（tracked-out ALL-CAPS eyebrows）。
- 禁止满篇用 `A · B · C` 中点串或 `关键词 — 碎片句` 冒充高级排版。
- 禁止给标题里的单个词随意染强调色或改斜体博眼球。
- 禁止给每个按钮/CTA 尾巴都机械贴一个 `→`。
- 禁止在没有真实先后顺序的列表前硬标 `01 / 02 / 03`。
- 禁止渐变文字与零偏移霓虹发光晕影。
- 禁止向读者暴露工作流内部标签（如 `preview`、`Option A/B`、`template`、`generated from`）。
- 领域视觉母题（Topic Motif）每篇最多点缀 **2–3 处**（低对比度纹理、细线规则或微图标），多则做减法。

---

## 三、视觉 QA 快速检查表

- [ ] 是否脱离 R01–R05 的奶油色卡片汤克隆模板，且无“反 AI 模板味”硬禁用项？
- [ ] 是否存在超过 1 层的嵌套带框卡片？
- [ ] 界面控件、标题与流程示意中是否已做到 **0 裸 OS Emoji**？
- [ ] 关键机制是否配齐定制内联 `<svg>` 且含 `aria-label`？
- [ ] 正文 / 弱化字 / 强调字 / 按钮字是否全部实测 **≥ 4.5:1**？
- [ ] 是否启用 `tabular-nums` 且无行内 `<code>` 碎片涂鸦？
- [ ] 是否零外部 CDN、无 `transition: all`、无 `-clamp()` 语法隐患？
- [ ] 是否已统一 `::selection` / `text-wrap: balance` / 暗色 `color-scheme: dark` 与 `@media print` 分页？
- [ ] `390px` 移动端是否无溢出且保留可用导航？
- [ ] `:focus-visible`、`aria-*`、`prefers-reduced-motion`（不抹掉瞬时反馈）是否齐全？
