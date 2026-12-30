---
name: chendian-report
description: >-
  Generate polished single-file offline plain-language HTML technical and bugfix
  reports tailored to Chen Dian's confirmed R06–R10 aesthetic and narrative
  preferences (标准展馆·略增留白: B white gallery baseline + F2 editorial serif/sans
  pairing + 17.5px/1.92 airy spacing + direct real-purpose intro + 4-panel SVG
  storyboard + default split-view interactive lab + single collapsed appendix).
  Use whenever writing a new ComputeDown reader report or any plain-language
  single-file HTML engineering report for Chen Dian.
---

# 陈掂专属永久报告规范（`chendian-report`）

本 Skill 沉淀自 ComputeDown **R06–R10 五轮双轴审美实验**，固化陈掂已亲手验证并拍板的视觉皮相、排版尺度、叙事骨架、互动机制与个人雷区。

## 已锁定默认规格（标准展馆·略增留白）

- **视觉皮相**：B 极简美术馆策展风（白底 `#FFFFFF` / 浅灰面 `#F7F7F5` + 单色钴蓝 `#0047FF` + `0px` 直角 + `1px` 建筑细线）。
- **字体搭配**：**F2 杂志衬线配黑体** — 展示标题 `"Sitka Display", "Georgia", "Noto Serif SC", "Source Han Serif SC", serif`（`font-weight: 600`、`letter-spacing: 0.015em`）；正文 `"Segoe UI Variable Text", "Segoe UI", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI", sans-serif`；等宽数字 `"Cascadia Mono", "SFMono-Regular", ui-monospace, Consolas, monospace`（`tabular-nums`）。
- **排版密度（R10 最终拍板「略增留白」）**：`--body-size: 17.5px`、`--body-lh: 1.92`、`--section-y: clamp(66px, 8.8vw, 112px)`、`--measure: 40em`。
- **叙事骨架（固定 6 段 + 单一折叠附录）**：
  1. **Hero 首屏**：直白说明目标仓库真实名称、用途与解决的现实问题 + 修复前/后对照句 + 右侧精简事实栏。
  2. **`01` 真实用途与问答**：3 问 3 答 + 桌面右栏纯 CSS Tufte 旁注（移动端轻点角标展开）。
  3. **`02` 四格内联 SVG 分镜**：用 **1 个生活比喻**讲清 Bug 机制，附 `翻看修复前 ↔ 翻看修复后` 切换按钮。
  4. **`03` 原生互动实验台**：左侧 `≤ 4` 个场景按钮，右侧默认开启 **`同屏对照`**（`修复前 | 修复后 | 同屏对照` 三态切换）+ 具体模拟输入条 + 实时 SVG 图解 + 切换微高亮反馈。
  5. **`04` 大白话体检单**：翻译真实测试数字的防风险意义 + 诚实说明平台/环境客观限制。
  6. **`05` 下一步 + 印章 SVG**：交代当前 PR 状态与谁来接手。
  7. **唯一默认折叠附录**（`<details>`）：`「给工程师看的附录」`，集中收纳仓库标识、根因定位、命令原话、补丁校验与关联文件相对路径。

## 按需参考文档

1. [视觉 Tokens、字体栈与响应式细则](./references/visual-tokens.md) — 可直接复用的 `:root` 变量、WCAG AA 实测对比度、SVG 线条色板、移动端导航与打印分页。
2. [叙事骨架、互动反馈与禁用雷区](./references/narrative-and-interaction.md) — 直述真实用途铁律、单一比喻边界、流畅联动要求、黑话翻译口径及 R06–R10 完整禁区清单。
3. [交付前自动化 QA 门禁](./references/qa-gate.md) — 单文件离线脚本语法、DOM 引用、零 CDN、零裸表情、主干道零 `<code>` 与零隐私泄漏核验脚本清单。

## 标准制作流程

1. **先锁定事实**：核对目标仓库真实用途、Issue/PR 链接、修复前/后复现结果、精确测试数据及环境局限，不夸大不隐瞒。
2. **选定唯一比喻**：写清项目真实用途后，仅挑选 **1 个日常比喻** 贯穿四格分镜、互动实验台与判词；严禁用比喻隐藏项目真实身份。
3. **落盘单文件离线 HTML**：直接套用 [visual-tokens.md](./references/visual-tokens.md) 的 `:root` 变量（默认就是「略增留白」尺度），零外部 CDN、零 Google Fonts、零外链图片与追踪脚本。
4. **验证互动联动**：确认点击左侧任意场景按钮时，无论处于 `修复前`、`修复后` 还是默认 `同屏对照`，输入条、SVG 图解与结果框均立见同步变化。
5. **运行 QA 门禁**：按 [qa-gate.md](./references/qa-gate.md) 跑完语法、DOM、零外链、零裸表情、主干道零代码标签、相对链接与隐私扫描，全部清零后再交付。

## R06–R10 核心禁用清单（摘要）

- 禁止复用旧版奶油色圆角卡片汤模板，禁止超过 1 层嵌套边框。
- 禁止用比喻替代或遮蔽项目真实用途介绍。
- 禁止主干道出现未解释的英文黑话、`<code>` 药丸碎片、函数名、报错栈或内部 AI 过程用语。
- 禁止裸 OS 表情符号（统一使用定制内联 `<svg>` 或简洁文字徽章）。
- 禁止 `SimSun` 回退、`Courier New`、汉字负字距、合成 `800` 粗体。
- 禁止默认大面积砖红/亮绿交通灯对撞（默认坚持单色钴蓝克制，双色仅作为可选变体）。
- 禁止 `transition: all`、`-clamp()`、外部 CDN 与粗暴一刀切的 `0.01ms` 减动效规则。
- 禁止写入任何本机用户名、绝对盘符路径、隐藏配置目录、云盘路径或本地文件协议头。
