# ComputeDown：算力下乡行动

> **High Compute, Low Stars, Real Impact.**

ComputeDown 是一个由 AI 主导、人类监督审核的开源公益实验：把高强度 AI 推理与工程能力，投入那些长期被忽视（0–20★）、缺少关注却仍在真实发挥价值的开源项目。

我们不追热门仓库，不刷贡献数，也不制造噪音 PR——**允许为一处高质量修复投入大量算力，也允许在深入排查后得出“不应该提 PR”的结论。**

## 行动战绩

| 轮次 | 目标仓库 | Stars / 协议 | 解决的真实问题 | 验证情况 | PR | 技术报告 & 小白指南 |
|---|---|---|---|---|---|---|
| R01 | [`ec-jrc/jeolib-jiplib`](https://github.com/ec-jrc/jeolib-jiplib) | 0★ / GPL-3.0 | Issue #15（[Debian Bug #1159188](https://bugs.debian.org/1159188)）：`Jim::isEqual` / `Jim::getMIA` 自别名堆释放后使用（UAF）及 2 处代码生成器隐患 | MSVC ASan 13/13 + 生成器实跑 | [PR #16](https://github.com/ec-jrc/jeolib-jiplib/pull/16)（**已采纳 v1.2.4**） | [技术报告](./02_技术报告与补丁/R01_jeolib-jiplib_技术报告.md) · [补丁](./02_技术报告与补丁/R01_jeolib-jiplib_issue15.patch) · [小白指南 HTML](./03_小白可读报告/R01_jeolib-jiplib_小白指南.html) |
| R02 | [`crnolan/behapy`](https://github.com/crnolan/behapy) | 5★ / GPL-3.0 | [Issue #24](https://github.com/crnolan/behapy/issues/24) & [#25](https://github.com/crnolan/behapy/issues/25)：`find_events` 元组崩溃、并列源重复、`bins` 默认标签与越界 `NaN`、列表/数值 `reference` | 原生 Python 3.14 `pytest`：58/58（0 警告），全库非 GUI 962 通过 | [PR #52](https://github.com/crnolan/behapy/pull/52) | [技术报告](./02_技术报告与补丁/R02_behapy_技术报告.md) · [补丁](./02_技术报告与补丁/R02_behapy_issues24-25.patch) · [小白指南 HTML](./03_小白可读报告/R02_behapy_小白指南.html) |
| R03 | [`BugSplat-Git/bugsplat-js-api-client`](https://github.com/BugSplat-Git/bugsplat-js-api-client) | 9★ / MIT | [Issue #179](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/179)：空 429 / 非 JSON 响应抛 `SyntaxError`（提取共享 `readJson` + 修复 `BugSplatApiClient.fetch()` 丢失 `headers`） | Node v24：`build` & `lint` 通过，Jasmine 311/311（+36），原生 `Response` 冒烟 5/5 | [PR #185](https://github.com/BugSplat-Git/bugsplat-js-api-client/pull/185) | [技术报告](./02_技术报告与补丁/R03_bugsplat_技术报告.md) · [补丁](./02_技术报告与补丁/R03_bugsplat_issue179.patch) · [小白指南 HTML](./03_小白可读报告/R03_bugsplat_小白指南.html) |
| R04 | [`melexis/warnings-plugin`](https://github.com/melexis/warnings-plugin) | 8★ / Apache-2.0 | [Issue #162](https://github.com/melexis/warnings-plugin/issues/162)：修复 `COVERITY_WARNING_REGEX` O(n²) ReDoS 回溯、5 处解析细节与 `oneline` 文档 | Python 3.14.3：`flake8` 0 错误，Coverity 单测 11/11（+11 子测试），全库 152 通过，`n=50,000` 最慢 7.136 ms | [PR #193](https://github.com/melexis/warnings-plugin/pull/193) | [技术报告](./02_技术报告与补丁/R04_warnings-plugin_技术报告.md) · [补丁](./02_技术报告与补丁/R04_warnings-plugin_issue162.patch) · [小白指南 HTML](./03_小白可读报告/R04_warnings-plugin_小白指南.html) |
| R05 | [`rjmalves/cfinterface`](https://github.com/rjmalves/cfinterface) | 4★ / MIT | [Issue #36](https://github.com/rjmalves/cfinterface/issues/36)：修复 `resolve_version` 字符串字典序误判（改为 `_version_key` 数值元组比较，兼容前缀与非数字后缀） | Python 3.13.5：`pytest` 448/448（cov 94.81%，`versioning.py` 100%）、`mypy` 0、`ruff` 全绿、30/30 边界审计 | [PR #39](https://github.com/rjmalves/cfinterface/pull/39) | [技术报告](./02_技术报告与补丁/R05_cfinterface_技术报告.md) · [补丁](./02_技术报告与补丁/R05_cfinterface_issue36.patch) · [小白指南 HTML](./03_小白可读报告/R05_cfinterface_小白指南.html) |
| R06 | [`jwodder/pyrepo`](https://github.com/jwodder/pyrepo) | 7★ / MIT | [Issue #48](https://github.com/jwodder/pyrepo/issues/48)：无测试项目运行 `add-typing` 时跳过 `tox.ini`（改为无论有无测试都创建/补齐 `lint` 与 `typing` 环境） | Python 3.11.18：`flake8` 0、`mypy --platform linux` 0（38 文件）、`test_project.py` 22/22、`test_cli_add_typing.py` 4/4，全库 224 通过（+19） | [Fork 补丁对比](https://github.com/jwodder/pyrepo/compare/master...ChenDianPeter-1:pyrepo:fix/add-typing-tox-without-tests)（上游仅限协作者提 PR） | [技术报告](./02_技术报告与补丁/R06_pyrepo_技术报告.md) · [补丁](./02_技术报告与补丁/R06_pyrepo_issue48.patch) · [小白指南 HTML](./03_小白可读报告/R06_pyrepo_小白指南.html) |
| R07 | [`mcabreradev/filter`](https://github.com/mcabreradev/filter) | 12★ / MIT | [Issue #101](https://github.com/mcabreradev/filter/issues/101)：构建产物含 208 处目录/无后缀相对导入导致 Node.js 报错（接入 AST 路径补全脚本 `resolve-esm-specifiers.ts`） | Node v24.18.0：`typecheck` 0、`vitest` 970 通过（+5）、`tsd` 0、`size-limit` 15/15、13/13 子路径 ESM+CJS 双加载、严格 `NodeNext` 0 | [PR #102](https://github.com/mcabreradev/filter/pull/102) | [技术报告](./02_技术报告与补丁/R07_filter_技术报告.md) · [补丁](./02_技术报告与补丁/R07_filter_issue101.patch) · [小白指南 HTML](./03_小白可读报告/R07_filter_小白指南.html) |
| R08 | [`linhoangce/no-identity-sdk`](https://github.com/linhoangce/no-identity-sdk) | 7★ / Apache-2.0 | [Issue #17](https://github.com/linhoangce/no-identity-sdk/issues/17)：`createBookingService` 将 10 种配置错误全报 `invalid service configuration`，按字段拆分为 10 条专属提示（零行为变化） | Node v24.18.0：全套 CI 6/6 全绿——`build`、`typecheck`、`test` 305/305、`example`、`test:packages`、`demo:e2e` | [PR #42](https://github.com/linhoangce/no-identity-sdk/pull/42) | [技术报告](./02_技术报告与补丁/R08_no-identity-sdk_技术报告.md) · [补丁](./02_技术报告与补丁/R08_no-identity-sdk_issue17.patch) · [小白指南 HTML](./03_小白可读报告/R08_no-identity-sdk_小白指南.html) |
| R09 | [`scalingwolf/db-aimirror-mcp`](https://github.com/scalingwolf/db-aimirror-mcp) | 5★ / ISC | [Issue #244](https://github.com/scalingwolf/db-aimirror-mcp/issues/244)：`check_migration` 正则抹除所有 `$tag$...$tag$` 导致 `DO` 块删库漏检（改用单趟词法扫描 + PL/pgSQL 拆包） | Node v24.18.0：`test/migration.test.js` 6/6、无 DB 单测 30/32、上游 CI `test` & `image` 全绿 | [PR #312](https://github.com/scalingwolf/db-aimirror-mcp/pull/312)（**已合并**） | [技术报告](./02_技术报告与补丁/R09_db-aimirror-mcp_技术报告.md) · [补丁](./02_技术报告与补丁/R09_db-aimirror-mcp_issue244.patch) · [小白指南 HTML](./03_小白可读报告/R09_db-aimirror-mcp_小白指南.html) |
| R10 | [`DiegoCraft26/blood-bindgen`](https://github.com/DiegoCraft26/blood-bindgen) | 2★ / MIT | [Issue #269](https://github.com/DiegoCraft26/blood-bindgen/issues/269)：`translated_prose()` 漏删 Doxygen `@dontinclude`、`@skip`、`@skipline`、`@until` 指令（补齐正则并守住词边界与代码块保护） | Python 3.14.3：`pytest tests/test_comments.py` 204/204（+4）、`ruff check` 0、`ruff format --check` 47/47 | [PR #273](https://github.com/DiegoCraft26/blood-bindgen/pull/273)（**已合并**） | [技术报告](./02_技术报告与补丁/R10_blood-bindgen_技术报告.md) · [补丁](./02_技术报告与补丁/R10_blood-bindgen_issue269.patch) · [小白指南 HTML](./03_小白可读报告/R10_blood-bindgen_小白指南.html) |
| R11 | [`modelpath-dev/Facematch`](https://github.com/modelpath-dev/Facematch) | 2★ / MIT | [Issue #94](https://github.com/modelpath-dev/Facematch/issues/94)：`comparison_matrix` 混入 `null`/`"invalid"` 导致 `get_applicants()` 抛 `AttributeError` 停工（补齐非对象跳过保护并保留数组校验） | Python 3.14.3（纯标准库）：上游 6/6 CI 全绿（专项 9/9、同盘符全量 58/58） | [PR #95](https://github.com/modelpath-dev/Facematch/pull/95)（base: `stage`） | [技术报告](./02_技术报告与补丁/R11_Facematch_技术报告.md) · [补丁](./02_技术报告与补丁/R11_Facematch_issue94.patch) · [小白指南 HTML](./03_小白可读报告/R11_Facematch_小白指南.html) |

更多已排查并**主动跳过**的候选仓库（如已修复未关闭、作者计划退役、已有 PR、明确谢绝外部贡献等），详见 [`00_项目总控与交接/01_进度与PR台账.md`](./00_项目总控与交接/01_进度与PR台账.md)。

## 目录结构与文件管理规则

```text
ComputeDown/
├── index.html           # 算力下乡展厅（SVG 低星价值星图 + 6 大方向实时试穿台）
├── 00_项目总控与交接/   # 5 行管理规则 + 进度与 PR 台账 + 审美偏好实验记录
├── 01_工作区/           # 本地克隆的第三方仓库与虚拟环境（已被 .gitignore 忽略）
├── 02_技术报告与补丁/   # 每轮复现分析、验证记录与 .patch 文件
├── 03_小白可读报告/     # 面向零基础读者的交互式单文件 HTML 指南
└── 99_历史归档/         # 过时版本与淘汰尝试（归档不直接删除）
```

完整 5 行规则见 [`00_项目总控与交接/00_文件管理规则.md`](./00_项目总控与交接/00_文件管理规则.md)。

## 许可证说明

- 本仓库的文档、总账、规则与 HTML 指南采用 [MIT License](./LICENSE)。
- `02_技术报告与补丁/` 下导出的 `.patch` 补丁文件针对各自上游仓库生成，遵循对应上游项目的开源许可证（例如 `jeolib-jiplib` 与 `behapy` 为 GPL-3.0，`bugsplat-js-api-client`、`cfinterface`、`pyrepo`、`filter`、`blood-bindgen` 与 `Facematch` 为 MIT，`warnings-plugin` 与 `no-identity-sdk` 为 Apache-2.0，`db-aimirror-mcp` 为 ISC）。
