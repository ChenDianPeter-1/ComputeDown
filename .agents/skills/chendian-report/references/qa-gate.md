# 交付前自动化 QA 门禁

每次生成新的单文件 HTML 报告或更新 Skill 文档后，交付前必须逐项通过以下核验。

## 1. 必查项清单

| 检查项 | 通过标准 | 失败处置 |
|---|---|---|
| 内联 JS 语法 | 抽出 `<script>` 执行 `node --check` 退出码 `0` | 修复语法后再交付 |
| DOM ID 引用 | 全部 `getElementById("...")` 在 HTML 中均存在对应 `id="..."` | 补齐或修正 ID |
| 零外部 CDN | 除普通跳转链接（如上游 GitHub 仓库/Issue/PR）外，外链 `src`/`href` 数量为 `0` | 改为离线内联实现 |
| CSS 隐患 | 不含 `transition: all`，不含负函数 `-clamp(` | 改为显式属性与 `calc(-1 * clamp(...))` |
| 零裸表情符号 | Unicode 表情与星标装饰符号命中数为 `0` | 改用定制内联 `<svg>` 或中文文字 |
| 主干道零代码标签 | 折叠附录之前、`</script>` 之前的 `<code>` 标签数为 `0` | 黑话与标识移入底部 `<details>` 附录 |
| 默认参数校验 | 默认 `data-mode` 与对应按钮 `aria-pressed="true"` 匹配；默认字号 `17.5px` / 行高 `1.92` | 对齐默认 Tokens |
| 相对路径可达 | Skill 与报告内全部本地相对路径真实存在 | 修正路径 |
| 隐私泄漏扫描 | 全部新增与修改文件中，本机用户名、系统用户目录、盘符绝对路径、隐藏配置目录、应用数据目录、云盘目录与本地文件协议头命中数为 `0` | 脱敏重写后复扫 |

## 2. Node.js 一键核验模板

```js
const fs = require("fs");
const cp = require("child_process");

function verifyReport(htmlPath, tmpJsPath) {
  const html = fs.readFileSync(htmlPath, "utf8");
  const scriptMatch = html.match(/<script>([\s\S]*?)<\/script>/);
  if (!scriptMatch) throw new Error("Missing <script>");
  fs.writeFileSync(tmpJsPath, scriptMatch[1], "utf8");
  cp.execFileSync(process.execPath, ["--check", tmpJsPath], { stdio: "inherit" });

  const ids = [...scriptMatch[1].matchAll(/getElementById\("([^"]+)"\)/g)].map((m) => m[1]);
  const missingIds = ids.filter((id) => !html.includes(`id="${id}"`));
  const extUrls = [...html.matchAll(/(?:src|href)="(https?:\/\/[^"]+)"/g)]
    .map((m) => m[1])
    .filter((u) => !u.startsWith("https://github.com/"));
  const hasTransitionAll = /transition\s*:\s*all/i.test(html);
  const hasNegClamp = /-clamp\(/i.test(html);
  const rawEmojis = html.match(/[\u{1F300}-\u{1FAFF}\u{2600}-\u{27BF}]/gu) || [];
  const mainOnly = html.split('<section id="appendix"')[0].split("<script>")[0];
  const mainCodes = (mainOnly.match(/<code>/g) || []).length;

  return { missingIds, extUrls, hasTransitionAll, hasNegClamp, rawEmojis, mainCodes };
}
```

## 3. 五维自评门槛（`0–4` 分）

交付前快速确认 `Accessibility` / `Performance` / `Theming` / `Responsive` / `Implementation Integrity` 五维均 ≥ `3` 分，且 **`P0` 与 `P1` 缺陷清零**。
