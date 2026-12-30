# 六大双轴方向规范（A–F：视觉风格 × 叙事逻辑）

本文件定义 ComputeDown R06–R10 偏好实验及展厅（`index.html`）预览沙盒共用的 **6 套双轴原型（A–F）**。

> **双轴独立与混搭说明**：
> - **视觉轴（Visual 1–6 / A–F）**：决定色板、字体、网格、圆角/阴影语法、SVG 画风与交互控件皮肤。
> - **叙事轴（Logic 1–6 / A–F）**：决定阅读顺序、开头钩子、段落推进结构、比喻呈现方式与文案语气。
> - 两条轴**完全解耦、支持自由混搭**！例如陈掂可以选「**视觉 C + 逻辑 D**」（暗色精密仪器外观 + 零英文纯绘本分镜剧本），也可以选「**视觉 B + 逻辑 F**」（瑞士极简展馆网格 + 朋友聊天问答流）。

所有配色均已通过程序逐对计算 **WCAG AA 对比度核验**（全部正文、弱化字、强调色、强调浅底与按钮标签均 `≥ 4.97:1`）。零外部 CDN，全部使用优雅的本地中英文字体栈。

---

## A. 科学刊物长文风 × 悬疑破案叙事流

- **气质定位**：像《纽约时报》互动特稿或 *The Pudding* 科学长文，克制、耐读、有叙事张力。
- **CSS Tokens**：
  ```css
  :root {
    --bg: #FAF7F2;
    --surface: #FFFFFF;
    --ink: #171513;
    --muted: #5C554C;
    --accent: #9E2A2B;
    --accent-soft: #F6E8E8;
    --secondary: #2B5962;
    --border: #DCD4C8;
  }
  ```
- **实测 WCAG 对比度**：`ink/bg 17.04` · `muted/bg 6.87` · `accent/bg 6.97` · `accent/soft 6.25` · `secondary/bg 7.26` · 白字主按钮 `#FFF / #9E2A2B = 7.45`。
- **字体搭配**：
  - Display：`"Sitka Display", "Georgia", "Noto Serif SC", "Source Han Serif SC", "Songti SC", serif`（`weight: 600; letter-spacing: 0.01em; line-height: 1.32`）
  - Body：`"Segoe UI Variable Text", "Segoe UI", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI", sans-serif`
  - Mono：`"Cascadia Mono", "SFMono-Regular", ui-monospace, Consolas, monospace`（开启 `tabular-nums`）
- **布局与边框/阴影语法**：居中窄阅读栏（`660px`），穿插宽幅视觉舞台（`1040px`）与右侧旁注；**0 阴影**，`0–2px` 锐利圆角，顶部/底部 `1px` 细线分割与刊物式引言线。
- **叙事蓝图**：`悬疑案发现场 → 逐步排查线索 → 图解揭晓真相 → 结案与证据`。
- **R05 迷你样张蓝图**：
  - *案发线索*：「一份巴西电网数据表没报错，却把每一列数字都读歪了一格。」
  - *关键破绽*：「翻开排书规则，管理员居然只盯着小数点后第 1 个字：看见“1”比“9”小，就把新出的 **32.15** 塞到了旧版 **32.9** 前面。」
  - *结案验证*：「改成整串数字比大小后，448 项考题全部过关，电网表格恢复对齐。」
- **招牌互动机制与 SVG 画风**：**Scrollytelling 分步高亮长文** — 随滚动或点击章节步骤（`案发 → 抓现行 → 改规矩 → 结案`），联动高亮右侧/上方固定的线条风编辑插图 SVG。

---

## B. 极简美术馆策展风 × 三步极简结论流

- **气质定位**：瑞士国际主义美术馆导览页，冷峻留白、巨幅字号对比、极强秩序感。
- **CSS Tokens**：
  ```css
  :root {
    --bg: #FFFFFF;
    --surface: #F7F7F5;
    --ink: #0D0D0D;
    --muted: #525252;
    --accent: #0047FF;
    --accent-soft: #EBF0FF;
    --secondary: #111111;
    --border: #D9D9D4;
  }
  ```
- **实测 WCAG 对比度**：`ink/bg 19.44` · `muted/surface 7.28` · `accent/bg 6.28` · `accent/soft 5.51` · `secondary/bg 18.88` · 白字主按钮 `#FFF / #0047FF = 6.28`。
- **字体搭配**：
  - Display：`"Segoe UI Variable Display", "Bahnschrift", "Helvetica Neue", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI", sans-serif`（`weight: 700; letter-spacing: 0.01em; line-height: 1.18`，禁止汉字负字距与合成 `800` 粗体）
  - Body：`"Segoe UI Variable Text", "Segoe UI", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI", sans-serif`
  - Mono / 编号：`"Cascadia Mono", "SFMono-Regular", ui-monospace, Consolas, monospace`
- **布局与边框/阴影语法**：严格 **12 列瑞士网格**，显式 `1px` 水平基准线与编号标签（`FIG. 01`、`EXHIBIT 02`、`001 / 005`）；**0 阴影、0 胶囊、严格 `0px` 直角**，大段垂直留白（`96–120px`）。
- **叙事蓝图**：严格三拍极简 — `01 / 坏在哪 → 02 / 怎么修 → 03 / 证据`，零废话，15 秒扫完重点。
- **R05 迷你样张蓝图**：
  - `01 / 坏在哪`：「把 **32.15** 当成字典词，误排在 **32.9** 前面，旧模板覆盖新数据。」
  - `02 / 怎么修`：「拆出前面字头，剩下部分按真正数字排大小。」
  - `03 / 证据`：「**448 / 448** 自动考题通过；新改动处 **100%** 被测到。」
- **招牌互动机制与 SVG 画风**：**双栏展品对比滑窗 / 索引帘幕** — 点击展品索引行即时切换干净的瑞士蓝图式 SVG 前后对比画幅（`FIG. 01 错序` ↔ `FIG. 02 正序`），带锐利尺寸标注线。

---

## C. 精密仪器暗色实验室风 × 动手先玩再懂流

- **气质定位**：航空遥测屏或现代开发者仪器面板，高对比、冷静克制、科技精密感（禁止廉价霓虹光晕堆砌）。
- **CSS Tokens**：
  ```css
  :root {
    --bg: #0C1117;
    --surface: #151B23;
    --ink: #E6EDF3;
    --muted: #8B949E;
    --accent: #3FB950;
    --accent-soft: #12261A;
    --secondary: #58A6FF;
    --border: #2B3440;
  }
  ```
- **实测 WCAG 对比度**：`ink/bg 16.04` · `muted/surface 5.63` · `accent/bg 7.46` · `accent/soft 6.27` · `secondary/bg 7.50` · **深字主按钮 `#0C1117 / #3FB950 = 7.46`**（切勿使用白字，白字仅 `2.54`）。
- **字体搭配**：
  - Display & Body：`-apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Noto Sans SC", "Microsoft YaHei", sans-serif`
  - Mono / 遥测：`"JetBrains Mono", "Cascadia Mono", ui-monospace, SFMono-Regular, Consolas, monospace`（开启 `tabular-nums`）
- **布局与边框/阴影语法**：齐平模块化遥测网格 + `1px` 深灰石板分割线，`6px` 克制圆角，微弱顶部内高光（`inset 0 1px 0 rgba(255,255,255,0.04)`），SVG 波形背衬极淡点阵网格。
- **叙事蓝图**：`顶屏互动触发器（先亲手按出翻车 → 再切修复看绿灯）→ 2 句话揭秘原理 → 证据条与折叠附录`。
- **R05 迷你样张蓝图**：
  - *顶部实时拨动*：选一组书号 `[ 32.15 vs 32.9 ]` · 切换 `[ 旧算法 ] / [ 新算法 ]`
  - *即时读数*：旧算法判定 `32.15 < 32.9`（**错位警报**）→ 新算法判定 `32.15 > 32.9`（**已对齐**）
  - *两句原理*：「刚刚你亲眼看到的反转，是因为旧规矩逐字查字典，新规矩先拆出数字再比大小。」
- **招牌互动机制与 SVG 画风**：**实时波形 / 探针模拟器** — 滑块与拨动开关置顶首屏，实时重绘暗色示波器风 SVG 轨迹与等宽通过/警报状态条。

---

## D. 温暖科普绘本分镜风 × 纯生活比喻剧场流

- **气质定位**：纸本大众科普绘本分镜册，柔和亲切、靠手绘感矢量线条插画撑场，彻底告别廉价 OS Emoji。
- **CSS Tokens**：
  ```css
  :root {
    --bg: #FFF9F0;
    --surface: #FFFFFF;
    --ink: #2B241D;
    --muted: #68594B;
    --accent: #B53D24;
    --accent-soft: #FDEEE8;
    --secondary: #2F6F65;
    --border: #E5D7C4;
  }
  ```
- **实测 WCAG 对比度**：`ink/bg 14.61` · `muted/bg 6.43` · `accent/bg 5.48` · `accent/soft 5.08` · `secondary/bg 5.60` · 白字主按钮 `#FFF / #B53D24 = 5.74`。
- **字体搭配**：
  - Display：`"Sitka Heading", "Noto Serif SC", "STKaiti", "Kaiti SC", serif`（Windows 下无 `STKaiti` 时由 `Noto Serif SC` 兜底，避免回退锯齿 `SimSun`）
  - Body：`"Segoe UI Variable Text", "Segoe UI", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI", sans-serif`
  - Mono：`"Cascadia Mono", "SFMono-Regular", ui-monospace, Consolas, monospace`
- **布局与边框/阴影语法**：`2×2` 或横向分镜格子，CSS 径向微点呈现淡暖纸质感；`1.5px solid #2B241D` 墨线描边画框，`8–12px` 柔和圆角，硬边纸雕偏移阴影（`3px 3px 0 #E5D7C4`，不用模糊投影）。
- **叙事蓝图**：主正文 **0 个英文代码词**，用 4 格手绘感 SVG 分镜演完整个故事，再翻面看「圆满结局」，家长小孩都能看懂。
- **R05 迷你样张蓝图**：
  - *第 1 格*：「小图想找最新的电力说明书，抱来一本编号“**32.15**”的新书。」
  - *第 2 格*：「老管理员戴上老花镜逐字翻字典，看见 **1 比 9 小**，摇摇头说：“这是老书！”」
  - *第 3 格*：「他误把旧册子递了过去，整张发电表格瞬间错了一整列。」
  - *第 4 格（翻面新结局）*：「换上新尺子按整个数字排，**32.15** 稳稳站到 **32.9** 后面，表格严丝合缝！」
- **招牌互动机制与 SVG 画风**：**可翻页 SVG 分镜剧场** — 4–6 格定制墨线手绘风内联 SVG 漫画分镜，一键切换 `「翻车剧本 ↔ 圆满剧本」`，角色动作与对白同步反转。

---

## E. 不对称 Bento 发布会摘要风 × 金字塔总分速览流

- **气质定位**：精炼一页纸发布会简报，信息密度高、重心突出、一眼抓住「关我什么事」。
- **CSS Tokens**：
  ```css
  :root {
    --bg: #F2F4F8;
    --surface: #FFFFFF;
    --ink: #111318;
    --muted: #52586A;
    --accent: #4338CA;
    --accent-soft: #ECEBFE;
    --secondary: #0F766E;
    --border: #DDE2EC;
  }
  ```
- **实测 WCAG 对比度**：`ink/bg 16.87` · `muted/bg 6.44` · `accent/bg 7.18` · `accent/soft 6.73` · `secondary/bg 4.97`（`secondary/surface 5.47`）· 白字主按钮 `#FFF / #4338CA = 7.90`。
- **字体搭配**：
  - Display：`"Segoe UI", "SF Pro Display", "PingFang SC", "Noto Sans SC", "Microsoft YaHei", sans-serif`（粗体紧字距 `-0.03em` 大数字）
  - Body：`-apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif`
  - Mono：`ui-monospace, SFMono-Regular, Consolas, monospace`
- **布局与边框/阴影语法**：真正的**不对称 Bento 网格**（跨两列主视觉磁贴、竖向高磁贴、深色/靛蓝锚点块对比浅色数据块，**严禁排成 4 个等宽方格**）；单层卡片 `16px` 圆角、`1px` 细边、极轻投影（`0 1px 2px rgba(17,19,24,0.04)`），磁贴内禁止再套边框盒。
- **叙事蓝图**：金字塔总分结构 — `头牌磁贴给一句话总结论 → 右侧按重要性排 3 个收益磁贴 → 点击任意磁贴展开细节与实验`。
- **R05 迷你样张蓝图**：
  - *头牌结论（占 2 列）*：「**一句话**：帮巴西电网工具治好了“把 32.15 当成比 32.9 旧”的错位乌龙。」
  - *核心影响*：「**不再悄悄算错账** — 以前不报错却错读一整列。」
  - *顺手护栏*：「**带字母也认得** — 新旧书号混放也不打架。」
  - *可信凭证*：「**448 项考题全过** — 改动的每一步都有人验证。」
- **招牌互动机制与 SVG 画风**：**可展开聚焦磁贴（Expandable Bento Lens）** — 点击任意数据/问题磁贴，在该象限内平滑展开交互比较控件与简洁矢量柱条，同时安静弱化相邻磁贴。

---

## F. 田野调查工程手账风 × 朋友聊天问答流（Q&A）

- **气质定位**：盖章存档的开源义诊田野调查报 / 工程手账，最具「ComputeDown 算力下乡」在地文献质感。
- **CSS Tokens**：
  ```css
  :root {
    --bg: #EFEADF;
    --surface: #F8F5EE;
    --ink: #1C1B18;
    --muted: #524E45;
    --accent: #1B4965;
    --accent-soft: #E3EBF0;
    --secondary: #8C3B2B;
    --border: #C4BBA8;
  }
  ```
- **实测 WCAG 对比度**：`ink/bg 14.36` · `muted/bg 6.91` · `accent/bg 8.00` · `accent/soft 7.96` · `secondary/bg 6.31` · 白字主按钮 `#FFF / #1B4965 = 9.60`。
- **字体搭配**：
  - Display（仅报头/印章大字/引语）：`"Sitka Display", "Georgia", "Noto Serif SC", "Source Han Serif SC", "Songti SC", serif`（`weight: 600; letter-spacing: 0.03em`）
  - Body（Q&A 小字与分页标签）：`"Segoe UI Variable Text", "Segoe UI", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI", sans-serif`
  - Mono / 印章元信息：`"Cascadia Mono", "SFMono-Regular", ui-monospace, Consolas, monospace`（开启 `tabular-nums`）
- **布局与边框/阴影语法**：报纸报头与 `2px` 双横线规则、期号/日期/坐标信息条、多栏 `1px` 竖线分隔；**0px 直角、0 阴影**，用 Crisp 内联 SVG 印章（如 `PR #193 已提交`、`待审核`）替代圆润光泽胶囊。
- **叙事蓝图**：按普通朋友会连问的 5 个问题自然推进 — `Q1 这东西干啥的？ → Q2 闹了啥笑话？ → Q3 为啥会这样？ → Q4 咋治好的？ → Q5 靠谱吗？`
- **R05 迷你样张蓝图**：
  - *Q：这次去修啥了？*「帮一个只有 4 颗星的电网读表小工具，治了个特别呆的排序毛病。」
  - *Q：有多离谱？*「书架明明有新版 **32.9**，你拿 **32.15** 来查，它竟觉得 **15 比 9 小**，翻出更老的旧书把整张表读歪了。」
  - *Q：咋修好的？*「教会它别再逐字查字典，先读懂“32”和“15”两个完整的数。」
  - *Q：靠谱吗？*「448 项老考题全过，还专门加了 29 道新考题，目前已盖章送交作者审核。」
- **招牌互动机制与 SVG 画风**：**可切换批注与 Diff 检视笺** — 模拟曲别针夹页的档案卡签（`问诊单 / 试一试 / 体检章`），带可开关的中文白话旁注与复古印章 SVG。

---

## 七、双轴速查矩阵

| 代号 | 视觉风格（皮相） | 叙事逻辑（骨架） | 主画布 / 强调色 | 圆角与阴影 | 招牌互动 |
|---|---|---|---|---|---|
| **A** | 科学刊物长文风 | 悬疑破案叙事流 | `#FAF7F2` / `#9E2A2B` | `0–2px` · 0 阴影 | 分步高亮 Scrollytelling |
| **B** | 极简美术馆策展风 | 三步极简结论流 | `#FFFFFF` / `#0047FF` | `0px` · 0 阴影 | 索引切换双栏蓝图 |
| **C** | 精密仪器暗色实验室风 | 动手先玩再懂流 | `#0C1117` / `#3FB950` | `6px` · 微内高光 | 首屏实时波形/探针 |
| **D** | 温暖科普绘本分镜风 | 纯生活比喻剧场流 | `#FFF9F0` / `#B53D24` | `8–12px` · 硬纸雕偏移 | 4 格 SVG 漫画翻面剧场 |
| **E** | 不对称 Bento 发布会摘要风 | 金字塔总分速览流 | `#F2F4F8` / `#4338CA` | `16px` · 极轻投影 | 点击展开聚焦磁贴 |
| **F** | 田野调查工程手账风 | 朋友聊天问答流（Q&A） | `#EFEADF` / `#1B4965` | `0px` · 双线印章 | 夹页问诊笺与旁注开关 |
