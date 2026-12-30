# R10 技术报告：`DiegoCraft26/blood-bindgen` #269

## 一、目标与状态

| 项目 | 详情 |
|---|---|
| 上游仓库 | [`DiegoCraft26/blood-bindgen`](https://github.com/DiegoCraft26/blood-bindgen)（2★，MIT，个人 `User` 仓库） |
| 外部 PR 策略 | `pull_request_creation_policy: all`（开放外部贡献） |
| 目标 Issue | [#269](https://github.com/DiegoCraft26/blood-bindgen/issues/269) — *Doxygen `@dontinclude`, `@skip`, `@skipline`, and `@until` metadata lines are copied as they are* |
| 上游基线 SHA | `fd6847b7dbe04587d7f5e2061b5ad31caccbe7f3` |
| Fork 分支 / 原子提交 | `ChenDianPeter-1:fix/drop-doxygen-snippet-controls`（`66154f575d5751bdb7fabaaec0bcedc087f2becb`） |
| 上游 PR | [PR #273](https://github.com/DiegoCraft26/blood-bindgen/pull/273)（`OPEN`） |
| 补丁文件 | [`R10_blood-bindgen_issue269.patch`](./R10_blood-bindgen_issue269.patch)（`2,172` B，UTF-8 无 BOM，LF） |

> 注：本机访问 `github.com:443` Git HTTPS 隧道偶发 `502` 连接重置，因此改由 `gh api` 拉取指定基线 SHA 的源码 tarball 做本地测试与补丁校验，再通过 Git Data API（blobs → tree → commit → ref）基于同一上游基线 `fd6847b7dbe04587d7f5e2061b5ad31caccbe7f3` 生成单次原子提交 `66154f575d5751bdb7fabaaec0bcedc087f2becb` 并开启 PR #273。

## 二、问题复现与根因

在 `src/blood_bindgen/comments.py` 的 `translated_prose()`（第 472–479 行）中，既有逻辑已经丢弃了 `#209` 列出的 Doxygen 片段元数据指令（`@include`、`@snippet`、`@test` 及其 `\` 写法），但遗漏了 4 条配套的片段控制指令：`@dontinclude`、`@skip`、`@skipline`、`@until`（以及对应的 `\` 写法）。

### 修复前复现

```text
'@dontinclude foo.c'  -> ['@dontinclude foo.c', 'Summary.']
'\\dontinclude foo.c' -> ['\\dontinclude foo.c', 'Summary.']
'@skip foo'           -> ['@skip foo', 'Summary.']
'\\skip foo'          -> ['\\skip foo', 'Summary.']
'@skipline bar'       -> ['@skipline bar', 'Summary.']
'\\skipline bar'      -> ['\\skipline bar', 'Summary.']
'@until baz'          -> ['@until baz', 'Summary.']
'\\until baz'         -> ['\\until baz', 'Summary.']
```

### 既有保护边界

1. `@code ... @endcode` 与 `@verbatim ... @endverbatim` 代码块由 `clean()` 先经 `blocks()` 切分，不进入 `translated()`，因此不会被误删。
2. Markdown 围栏代码块（`` ``` `` 与 `~~~`）由 `translated()` 先分离，不进入 `translated_prose()`，因此同样保持原样。

## 三、修复方案

改动共 **2 个文件，+33 / -1 行**（未改动 `CHANGELOG.md` 以保持补丁极简、减少并发 PR 合并冲突）：

1. `src/blood_bindgen/comments.py`（+2 / -1）：在 `translated_prose()` 的无用户文档价值指令正则中加入 `dontinclude|skip|skipline|until`，保留原有 `\b` 词边界，避免误删 `@skipping` 或正文里包含 `until` 的句子。
2. `tests/test_comments.py`（+31）：新增 2 组参数化测试（共 4 条用例）：
   - `test_doxygen_snippet_control_markers_dropped_but_kept_in_code`：覆盖 `@` 与 `\` 前缀下 4 条指令的丢弃、词边界保护（`@skipping kept`、`"Wait until ready."`）以及 `@code ... @endcode` 内原样保留。
   - `test_doxygen_snippet_control_markers_kept_in_markdown_fences`：覆盖 `` ``` `` 与 `~~~` 两种 Markdown 围栏内的原样保留。

## 四、验证结果

本机环境：Windows 11，Python `3.14.3`，`libclang` `18.1.1`，`pytest` `9.2.0`，`ruff` `0.17.8`。

| 检查项 | 命令 / 对象 | 结果 |
|---|---|---|
| 修复前复现 | 8 种 `@`/`\` 指令输入 | 全部原样残留（复现成功） |
| 修复后复现 | 8 种 `@`/`\` 指令输入 | `REPRO_ALL_8_OK`（全部返回 `['Summary.']`） |
| 基线单测 | `pytest tests/test_comments.py -q`（修复前） | `200 passed in 8.10s` |
| 修复后单测 | `pytest tests/test_comments.py -q`（修复后） | **`204 passed in 6.26s`**（+4 用例） |
| 代码规范 | `ruff check .` | `All checks passed!`（退出码 `0`） |
| 代码格式 | `ruff format --check .` | `47 files already formatted`（退出码 `0`） |
| 全量测试（客观局限） | `pytest -rs` | Windows 收集阶段报错 2 处（`tests/test_check.py` 与 `tests/test_link.py` 均因缺少 Blood / 系统 `clang` 抛出 `FileNotFoundError: [WinError 2]`）；完整测试待 Linux CI 跑完 |
| 补丁校验 | `R10_blood-bindgen_issue269.patch` | `2,172` B，无 BOM，无 CR，`git apply --reverse --check` 退出码 `0` |

## 五、相关链接

- 目标 Issue：https://github.com/DiegoCraft26/blood-bindgen/issues/269
- 已提交 PR：https://github.com/DiegoCraft26/blood-bindgen/pull/273
- 对应小白可读报告：[`R10_blood-bindgen_小白指南.html`](../03_小白可读报告/R10_blood-bindgen_小白指南.html)
- 对应补丁文件：[`R10_blood-bindgen_issue269.patch`](./R10_blood-bindgen_issue269.patch)
