# 视觉 Tokens、字体栈与响应式细则

本文件固化陈掂在 R06–R10 确认的 **标准展馆·略增留白（B 白底标准 + F2 杂志衬线配黑体）** 参数，写新报告时直接复制使用。

## 1. `:root` 设计变量（默认锁定「略增留白」）

```css
:root {
  color-scheme: light;
  --bg: #FFFFFF;
  --surface: #F7F7F5;
  --surface-tint: #F0F0EC;
  --ink: #0D0D0D;
  --muted: #525252;
  --accent: #0047FF;
  --accent-soft: #EBF0FF;
  --danger: #0047FF;       /* 默认单色钴蓝克制，不搞红绿交通灯对撞 */
  --danger-soft: #EBF0FF;
  --ok: #1D6145;
  --ok-soft: #E6F2EC;
  --border: #D9D9D4;
  --rule-strong: #0D0D0D;
  --on-accent: #FFFFFF;

  /* F2：杂志衬线配黑体（Windows 零锯齿本地栈，拉丁在前） */
  --font-display: "Sitka Display", "Georgia", "Noto Serif SC", "Source Han Serif SC", serif;
  --font-body: "Segoe UI Variable Text", "Segoe UI", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI", sans-serif;
  --font-mono: "Cascadia Mono", "SFMono-Regular", ui-monospace, Consolas, monospace;

  --display-weight: 600;
  --display-tracking: 0.015em;

  /* R10 拍板：略增留白默认值 */
  --body-size: 17.5px;
  --body-lh: 1.92;
  --measure: 40em;
  --stage-max: 1120px;
  --pad-x: clamp(20px, 4vw, 48px);
  --section-y: clamp(66px, 8.8vw, 112px);
  --ease: 180ms ease;
}
```

> 可选切换变体：仅在用户明确需要对比时提供顶栏切换，默认必须落在上述参数。若启用双色警示变体，可将 `--danger` 设为 `#9E2A2B`、`--danger-soft` 设为 `#F6E8E8`。

## 2. 对比度校验（WCAG AA）

| 组合 | 前景色 | 背景色 | 用途 | 达标标准 |
|---|---|---|---|---|
| 主正文 | `#0D0D0D` | `#FFFFFF` / `#F7F7F5` | 正文、标题 | 远超 `4.5:1` |
| 弱化说明 | `#525252` | `#FFFFFF` / `#F7F7F5` | 旁注、图注、时间标签 | ≥ `7.0:1` |
| 主强调字 | `#0047FF` | `#FFFFFF` / `#EBF0FF` | 链接、序号、选中态 | ≥ `4.5:1` |
| 强调按钮字 | `#FFFFFF` | `#0047FF` | 激活按钮、高亮选区 | ≥ `5.8:1` |
| 安全状态字 | `#1D6145` | `#E6F2EC` | 修复后结果标签 | ≥ `6.3:1` |

## 3. 几何与边框纪律

- 全部容器、按钮、图框、状态条统一使用 **`0px` 直角**。
- 每个功能区最多 **1 层**带边框容器；内部子模块改用 `1px` 细分割线（`--border` / `--rule-strong`）、底色微差或留白分隔。
- 禁止使用大面积投影或圆角药丸胶囊（`999px`）。

## 4. 字体与数字规则

- 中文展示标题：`font-weight: 600` + 微正字距 `0.015em`（严禁负字距与合成 `800` 粗体）。
- 全部小字正文、问答、导航、按钮与分页标签使用 `--font-body` 无衬线黑体，严禁在 `14px` 左右小字上铺满衬线。
- 序号、指标、日期、测试比例一律加 `.mono` / `.num`，启用 `font-variant-numeric: tabular-nums`。
- 禁止 `SimSun` 回退（不要将 macOS 专属楷/宋体放栈首而漏写 `Noto Serif SC` / `Noto Sans SC`）与老旧 `Courier New`。

## 5. 内联 SVG 视觉语法

- 为每张关键 SVG 设置 `viewBox`、`role="img"` 与清晰 `aria-label`（纯装饰印章标记 `aria-hidden="true"`）。
- 线条权重克制（`1.5px`–`1.8px`），复用 `--ink`、`--accent`、`--danger`、`--ok` 语义变量。
- SVG 内文字保持简洁中文标签，避免塞进长段落。
- **正式阅读顶栏**：沉淀后的正式报告移除实验期 `.mode-bar` 5 档对比切换条，仅保留左侧品牌编号与 ≤ 5 个锚点导航链接；并将 `--body-size: 17.5px`、`--body-lh: 1.92`、`--section-y: clamp(66px, 8.8vw, 112px)` 直接写入 `:root`。
- **性能对比柱状刻度（来自 R04 实战）**：若缺陷涉及耗时退化，在 `同屏对照` 中直接用真实基准毫秒数绘制横向对比条；切到 `修复后` 单独视图时自动缩放刻度上限（例如从 `1,500 ms` 缩放到 `2.5 ms`），避免修复后柱条短到看不见线性增长规律。

## 6. 移动端（`390px`）、动效与打印

- **移动端导航**：窄屏绝不允许 `display: none` 删光导航；改用可横向滚动的紧凑导航条（`overflow-x: auto; scrollbar-width: none`）。
- **弹性布局防溢出**：`body` 加 `overflow-x: clip`，弹性/网格子项加 `min-width: 0`，大标题加 `text-wrap: balance`，锚点加 `scroll-margin-top: 76px`，按钮加 `touch-action: manipulation`。
- **动效节制**：只过渡具体属性（如 `background-color`, `color`, `border-color`），时长 `180ms ease`；严禁 `transition: all`。
- **减动效**：在 `@media (prefers-reduced-motion: reduce)` 中仅关闭装饰性位移或平滑滚动，不得粗暴全局 `0.01ms` 抹除瞬时状态反馈。
- **缩放函数**：负数写作 `calc(-1 * clamp(...))`，禁止 `-clamp(...)`。
- **原生表面统一**：设置 `color-scheme: light`、`::selection`、`caret-color`、`text-underline-offset`。
- **打印分页**：`@media print` 隐藏顶栏与交互按钮，为 `.section`、`.panel-fig`、互动舞台设置 `break-inside: avoid`。
