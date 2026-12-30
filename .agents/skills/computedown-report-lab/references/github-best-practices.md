# 站在巨人肩膀上：12 个已核验开源项目与零 CDN 最佳实践

本文档汇总 ComputeDown 从 **12 个真实开源 GitHub 仓库**（已逐一读过源码文件）吸收的离线零 CDN 工艺配方，供 R06–R10 报告及展厅（`index.html`）直接复用。

---

## 一、已核验开源仓库清单（12 个）

### 方向 A：互动叙事、编辑排版与可探索讲解（6 个）

| 仓库 | 地址 | Stars | 协议 | 已读源码文件 |
|---|---|---:|---|---|
| `edwardtufte/tufte-css` | https://github.com/edwardtufte/tufte-css | 6,623 | MIT | `tufte.css`, `index.html` (`gh-pages`) |
| `distillpub/template` | https://github.com/distillpub/template | 1,017 | Apache-2.0 | `src/styles/styles-layout.css`, `src/styles/d-article.css`, `src/styles/styles-base.css`, `src/styles/styles-print.css`, `src/components/d-footnote.js` |
| `russellsamora/scrollama` | https://github.com/russellsamora/scrollama | 6,021 | MIT | `src/entry.js`, `docs/sticky-side/index.html`, `docs/mobile-pattern/index.html` |
| `the-pudding/svelte-starter` | https://github.com/the-pudding/svelte-starter | 481 | MIT | `src/components/helpers/Scrolly.svelte`, `src/components/demo/Demo.Scrolly.svelte`, `src/actions/inView.js`, `src/styles/app.css`, `src/styles/font.css` |
| `ncase/trust` | https://github.com/ncase/trust | 6,383 | CC0-1.0 | `notes/notes.md`, `words.html`, `js/slides/0_Slides_Intro.js`, `js/slides/1_Slides_OneOff.js`, `index.html`, `README.md` |
| `ulrischa/vanilla-scroll-sky` | https://github.com/ulrischa/vanilla-scroll-sky | 15 | MIT | `vanilla-scroll-sky.css` |

> 另交叉核对了 `the-pudding/blog_scrollytelling-sticky`（39★，MIT）的 `scrolly-side.styl` / `scrolly-overlay.styl` 粘性分栏比例。

### 方向 B：AI Agent 设计与单文件可视化 Skill（6 个）

| 仓库 | 地址 | Stars | 协议 | 已读源码文件 |
|---|---|---:|---|---|
| `anthropics/skills` | https://github.com/anthropics/skills | 213,375 | Apache-2.0（`frontend-design` 子目录） | `skills/frontend-design/SKILL.md`, `skills/frontend-design/LICENSE.txt`, `skills/web-artifacts-builder/SKILL.md`, `skills/canvas-design/SKILL.md` |
| `nextlevelbuilder/ui-ux-pro-max-skill` | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | 175,455 | MIT | `.claude/skills/ui-ux-pro-max/SKILL.md`, `.claude/skills/ui-ux-pro-max/references/pro-rules.md`, `.claude/skills/design-system/scripts/html-token-validator.py` |
| `pbakaus/impeccable` | https://github.com/pbakaus/impeccable | 132,554 | Apache-2.0 | `.agent/skills/impeccable/SKILL.md`, `.agent/skills/impeccable/reference/craft-floor.md`, `.agent/skills/impeccable/reference/critique-rubric.md`, `.agent/skills/impeccable/reference/audit.md` |
| `vercel-labs/agent-skills` | https://github.com/vercel-labs/agent-skills | 36,502 | 未标注根 SPDX 协议 | `skills/web-design-guidelines/SKILL.md`, `skills/web-design-guidelines/references/command.md`, `skills/writing-guidelines/SKILL.md` |
| `zarazhangrui/frontend-slides` | https://github.com/zarazhangrui/frontend-slides | 35,270 | MIT | `SKILL.md`, `animation-patterns.md` |
| `nicobailon/visual-explainer` | https://github.com/nicobailon/visual-explainer | 11,977 | MIT | `plugins/visual-explainer/SKILL.md`, `plugins/visual-explainer/references/style-guide.md`, `plugins/visual-explainer/references/diagrams.md`, `plugins/visual-explainer/references/motion.md`, `plugins/visual-explainer/templates/page.html` |

---

## 二、跳过 / 适配的外部 CDN 清单（零 CDN 护栏）

ComputeDown 报告与展厅坚持 **100% 离线单文件零 CDN**，以下依赖明确跳过或替换为原生方案：

| 来源仓库 | 源代码中出现的外部依赖 | ComputeDown 处理方案 |
|---|---|---|
| `edwardtufte/tufte-css` | 自托管 `et-book` `.eot/.woff/.ttf/.svg` 字体文件 | 跳过字体二进制，改用本地衬线栈（`"Songti SC", "STSong", Georgia, serif`）+ `tabular-nums` |
| `distillpub/template` | Web Component 打包、KaTeX、BibTeX 转换 | 跳过框架与 KaTeX，只保留命名轨道 Grid 与打印 CSS |
| `russellsamora/scrollama` | 示例页引入 `d3@5.9.1` 外链 CDN 与 Scrollama npm 包 | 跳过 D3 与 npm 包，改用下方 ~22 行原生 `IntersectionObserver` |
| `the-pudding/svelte-starter` | `font.css` 外链 `Atlas Grotesk` / `Tiempos Text` + SvelteKit 构建 | 跳过远程字体与 SvelteKit，保留纯原生 JS 与 `--1s` 动画令牌思路 |
| `ncase/trust` | PixiJS、TweenJS、Howler、精灵图 PNG 与 MP3 音频 | 跳过画布与音频资源，用定制内联 `<svg>` 继承其“先玩后懂 + 改名去黑话”机制 |
| `nicobailon/visual-explainer` / `frontend-slides` | Google Fonts / Fontshare `<link>`、`three.js` / `Chart.js` CDN | 跳过全部外链字体与图表库，使用纯 CSS/SVG 实现图示与微交互 |
| `ui-ux-pro-max-skill` / `vercel-labs/agent-skills` / `impeccable` | `pexels`/`unsplash` 图片白名单、运行时 `WebFetch` 规则、CLI 启动器 | 跳过全部运行时联网抓取，规则全部钉死在本地 `references/` 目录 |
| `anthropics/skills` (`web-artifacts-builder`) | React + Vite + Parcel + shadcn 重型工具链 | 跳过构建链，坚持双击即开的零依赖单文件 HTML |

---

## 三、可直接复制的零 CDN 配方

### 1. 纯 CSS Tufte 旁注 + 移动端点击展开（零 JS）
*来源：`edwardtufte/tufte-css`（`tufte.css`, `index.html`）*  
用右栏旁注替代打断中文语气的灰色 `<code>` 芯片；手机端轻点角标序号即可展开（纯 `<input type="checkbox">`）。

```html
<label for="sn-1" class="margin-toggle sidenote-number"></label>
<input type="checkbox" id="sn-1" class="margin-toggle" />
<span class="sidenote">术语小注：这里其实就像给表格补回“对齐尺”。</span>
```
```css
body { counter-reset: sidenote-counter; }
.sidenote, .marginnote {
  float: right; clear: right; margin-right: -60%; width: 50%;
  margin-top: .3rem; font-size: .88rem; line-height: 1.45;
}
.sidenote-number { counter-increment: sidenote-counter; }
.sidenote-number::after { content: counter(sidenote-counter); font-size: .75em; position: relative; top: -.45em; }
.sidenote::before { content: counter(sidenote-counter) " "; font-size: .75em; position: relative; top: -.3em; }
input.margin-toggle, label.margin-toggle:not(.sidenote-number) { display: none; }
@media (max-width: 760px) {
  label.margin-toggle:not(.sidenote-number) { display: inline; cursor: pointer; }
  .sidenote, .marginnote { display: none; }
  .margin-toggle:checked + .sidenote,
  .margin-toggle:checked + .marginnote {
    display: block; float: left; clear: both; width: 95%; margin: .75rem 2.5%;
  }
}
```

### 2. Distill 命名轨道宽幅破格布局
*来源：`distillpub/template`（`src/styles/styles-layout.css`, `src/styles/d-article.css`）*  
正文稳稳保持窄栏舒适行宽（`text`），SVG 图解和互动实验无需多余包装 div 就能自然撑开到 `middle` / `page` / `screen`。

```css
.editorial-grid {
  display: grid;
  grid-template-columns: [screen-start] 16px [page-start middle-start text-start] minmax(0, 1fr) [text-end middle-end page-end] 16px [screen-end];
  column-gap: 16px;
}
@media (min-width: 1000px) {
  .editorial-grid {
    grid-template-columns:
      [screen-start] 1fr [page-start] 56px [middle-start] 56px
      [text-start] repeat(8, 56px) [text-end gutter-start] 56px [middle-end] 56px [page-end gutter-end] 1fr [screen-end];
    column-gap: 24px;
  }
}
.editorial-grid > * { grid-column: text; }
.l-body-outset { grid-column: middle; }
.l-page { grid-column: page; }
.l-screen { grid-column: screen; }
.l-gutter { grid-column: gutter; font-size: .8rem; }
```
> **工程提醒**：如果容器内有 `position: sticky`，使用 `overflow-x: clip`（切勿用 `overflow: hidden`），避免粘性定位静默失效（来自 `distillpub/template` 与 `scrollama/src/entry.js`）。

### 3. 原生 `IntersectionObserver` 分步联动（约 22 行，零依赖）
*来源：`the-pudding/svelte-starter`（`Scrolly.svelte`）+ `russellsamora/scrollama`（`src/entry.js`）*

```js
function bindScrolly(stepSel, onChange) {
  const steps = [...document.querySelectorAll(stepSel)];
  const ratios = steps.map(() => 0);
  const threshold = Array.from({ length: 21 }, (_, i) => i / 20);
  let active = -1;
  const io = new IntersectionObserver((entries) => {
    for (const e of entries) ratios[steps.indexOf(e.target)] = e.intersectionRatio;
    let best = 0, max = 0;
    ratios.forEach((r, i) => { if (r > max) { max = r; best = i; } });
    if (max > 0 && best !== active) { active = best; onChange(best, steps[best]); }
  }, { rootMargin: "-15% 0px -25% 0px", threshold });
  steps.forEach((el) => io.observe(el));
  return () => io.disconnect();
}
```
如需零 JS 渐进增强，可配合 `ulrischa/vanilla-scroll-sky` 的 `animation-timeline: view()` 并附 `@supports not (animation-timeline: view())` 与 `prefers-reduced-motion` 兜底。

### 4. 可探索讲解：先玩后懂 & 诚实改名法
*来源：`ncase/trust`（`js/slides/1_Slides_OneOff.js`, `words.html`, `notes/notes.md`）*
1. **用反直觉谜题开场**：不先下定义，先丢出反直觉对比画面。
2. **先做二选一，再揭晓原理**：互动区先让读者亲手按 `旧规矩` / `新规矩` 看到后果，再解锁 2 句解释。
3. **把吓人术语改成日常词**：正如 Nicky Case 不用 *Tit For Tat* 而叫 **Copycat**，把正式出处与学术名收进可折叠附录。

### 5. `data-ref` 图文联动高亮 + 共享 `context-stroke` 箭头
*来源：`nicobailon/visual-explainer`（`references/diagrams.md`, `references/motion.md`）*
- **共享箭头标记**：一枚 `<marker>` 自动继承连线颜色：
  ```html
  <svg aria-hidden="true" width="0" height="0" style="position:absolute">
    <defs>
      <marker id="ve-ah" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M0 1 L8 5 L0 9 Z" fill="context-stroke" />
      </marker>
    </defs>
  </svg>
  ```
- **`data-ref` 联动高亮**：正文关键词（加 `tabindex="0"`）与 SVG 节点/连线共享相同的 `data-ref` 属性，悬停或键盘聚焦任意一端时双方同步高亮。
- **SVG 变换防偏移**：给 `<g>` 包裹层设置 `transform-box: fill-box; transform-origin: center;`；每条箭头的标注用动词，画“机制”而非“名称”。
- **领域母题上限**：每篇报告只保留 **2–3 处**微妙的领域特征（如低对比度网格纹理、账册线或音轨刻度），多则删减。

### 6. 微排版、极简表格与 PDF 打印分页
*来源：`edwardtufte/tufte-css`（`tufte.css`）+ `distillpub/template`（`styles-base.css`, `styles-print.css`）*

```css
sup, sub { vertical-align: baseline; position: relative; line-height: 0; top: -.4em; }
sub { top: .4em; }
a { color: inherit; text-underline-offset: .12em; text-decoration-thickness: .06em; }
code, pre > code { -webkit-text-size-adjust: 100%; }
table { border-collapse: collapse; border-bottom: 1px solid var(--border); }
table th { border-bottom: 1px solid var(--border); text-align: left; }
table td { border-bottom: 1px solid var(--border); font-variant-numeric: tabular-nums; }
table tr:last-child td { border-bottom: none; }
blockquote { border-left: 2px solid currentColor; padding-left: 1.25em; }

@media print {
  @page { size: auto; @bottom-right { content: counter(page) " / " counter(pages); } }
  p, code, figure, pre { break-inside: avoid; }
  h2, h3 { break-after: avoid; }
  header, nav, footer { display: none !important; }
}
```

### 7. 浏览器表面质感、暗色适配与排版细节
*来源：`pbakaus/impeccable`（`craft-floor.md`, `audit.md`）+ `vercel-labs/agent-skills`（`command.md`）+ `zarazhangrui/frontend-slides`（`SKILL.md`）*

```css
/* 用调色板变量统一浏览器原生表面 */
::selection { background: var(--accent-soft); color: var(--ink); }
input, textarea { caret-color: var(--accent); }
h1, h2 { text-wrap: balance; scroll-margin-top: 4rem; }
button, [role="tab"] { touch-action: manipulation; }

/* 暗色原型（如 C）必须声明，避免 Windows 下拉框变刺眼白底 */
.theme-dark { color-scheme: dark; }
.theme-dark select { background: var(--surface); color: var(--ink); border-color: var(--border); }
```
- 给仓库名、函数名等代码标识符加 `translate="no"`，防止浏览器自动翻译破坏准确性。
- 中文数字与单位之间保持不换行空格，使用规范省略号 `…` 与真负号 `−`。
- 尊重 `prefers-reduced-motion: reduce` 时**避免**粗暴地把全局所有动画一刀切写死为 `0.01ms`（`impeccable/audit.md` 提醒会抹掉即时状态反馈），应只关闭位移/循环装饰动画，保留清晰的瞬时状态切换。
- 用 `.active` 控制 `opacity` / `visibility` / `pointer-events` 切换分步面板时，比强切 `display: none/block` 更不容易破坏 `display: flex` 布局（`frontend-slides`）。

---

## 四、`0–4` 五维评分与 `P0–P3` 审计矩阵

*来源：`pbakaus/impeccable`（`reference/audit.md`）+ `vercel-labs/agent-skills`（`web-design-guidelines`）*

每次报告交付 QA 均按 `file:line` 简洁列出缺陷，并对 5 个维度打 `0–4` 分（`0` 不可用 / `2` 勉强 / `4` 标杆），缺陷标记严重度：
- **`P0`（阻断发布）**：JS 报错、外链 CDN 泄漏、隐私路径泄漏、严重对比度 `< 3:1` 或移动端核心功能不可用。
- **`P1`（必须修复）**：正文对比度 `< 4.5:1`、主干道出现未翻译黑话/流程元数据、破损链接、`transition: all` 或失效的键盘焦点。
- **`P2`（建议优化）**：卡片嵌套略深、缺少 `data-ref` 联动、标题未做 `text-wrap: balance` 或打印分页略生硬。
- **`P3`（锦上添花）**：微排版标点、动效节奏与装饰细节精修。

| 评分维度 | 检查重点 |
|---|---|
| **Accessibility（无障碍）** | WCAG AA `≥ 4.5:1`、`:focus-visible`、`role="tablist"`、`aria-label`、`.sr-only`、`prefers-reduced-motion` |
| **Performance（性能与离线）** | 零 CDN / 零外链资源、轻巧内联 SVG、无 `transition: all`、无冗余重排 |
| **Theming（主题与防庸俗）** | 全走 `:root` 变量（含 `::selection` / `color-scheme`）、无套娃卡片、无 AI 模板味 |
| **Responsive（响应式与打印）** | `390px` 无溢出且导航可用、弹性子项 `min-width: 0`、打印 PDF 分页干净 |
| **Implementation Integrity（实现完整性）** | `node --check` 零错、DOM ID 一致、动作文案首尾一致、零隐私路径泄漏 |

> 另可借鉴 `nextlevelbuilder/ui-ux-pro-max-skill` 的 `html-token-validator.py` 思路，用 Python 标准库检查硬编码颜色（正则 `(?<!&)#[0-9A-Fa-f]{3,8}\b` 避开 HTML 实体）、`transition: all`、外链 `http(s)://` 资源与无效负函数 `-clamp()`（应写作 `calc(-1 * clamp(...))`）。
