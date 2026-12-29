# ComputeDown 第四轮技术报告（Round 4）

> **High Compute, Low Stars, Real Impact.**

- **日期**：2026-12-29
- **选定目标**：[`melexis/warnings-plugin`](https://github.com/melexis/warnings-plugin)（8★，Apache-2.0，组织仓库 `melexis`，Python / PyPI `mlx.warnings`，创建于 2017-03-20，最近推送 2026-12-29）
- **目标问题**：[Issue #162 — *Fix Coverity Regex*](https://github.com/melexis/warnings-plugin/issues/162)（`bug`、`enhancement`，0 评论，无竞争 PR；追踪 `security/code-scanning/1`、`oneline` 输出格式文档要求及单元测试）
- **外部贡献友好度**：`CONTRIBUTING.md` 明确欢迎所有外部贡献者；近期已合并外部 PR `#192`、`#191`、`#189`。仓库仅有一个 2024-08-06 的陈旧草稿 PR `#144`（`Draft: Add gcc warnings checker`），无竞争修改。
- **本地分支与提交**：`fix/coverity-regex-redos`（基于 `571d43a`），提交 `63ad1c680a5f54747a4bfaeeac7f06c7816918da`（`63ad1c6`）
- **状态**：已提交正式 PR：[`melexis/warnings-plugin` PR #193](https://github.com/melexis/warnings-plugin/pull/193)（Fork 分支 [`ChenDianPeter-1/warnings-plugin:fix/coverity-regex-redos`](https://github.com/ChenDianPeter-1/warnings-plugin/tree/fix/coverity-regex-redos)）。
- **本地产出**：补丁 [`R04_warnings-plugin_issue162.patch`](./R04_warnings-plugin_issue162.patch)（9,281 bytes，UTF-8，LF 换行）· 小白指南 [`R04_warnings-plugin_小白指南.html`](../03_小白可读报告/R04_warnings-plugin_小白指南.html)

---

## 一、问题背景与根因分析

### 1.1 修复前正则（`src/mlx/warnings/regex_checker.py:28`）

```python
COVERITY_WARNING_REGEX = r"(?P<path>[\w\.\\/\- ]+)(:(?P<line>\d+)(:(?P<column>\d+))?)?: ?CID (?P<cid>\d+) \(#(?P<curr>\d+) of (?P<max>\d+)\): (?P<checker>.+): (?P<classification>[\w ]+),.+"
```

> 注：CodeQL 告警 `security/code-scanning/1` 详情不可公开读取，因此修复基于实测的正则表达式复杂度分析与全量边界用例验证。

### 1.2 为什么会出现 O(n²) ReDoS 回溯

1. **未锚定行首 + 可重叠字符集**：`(?P<path>[\w\.\\/\- ]+)` 没有 `^` 锚点，且允许空格、字母、数字与路径符号重复匹配；当长文本中缺少 `: ?CID ` 时，正则引擎会在**每个起始下标**重新扫描剩余全部字符，形成典型 O(n²) 多项式回溯。
2. **贪婪 `checker` 与宽泛 `classification`**：`(?P<checker>.+)` 会一路吞到行尾再往回退；`(?P<classification>[\w ]+)` 在末尾缺少逗号时会触发长距离回退。
3. **重复 `: ` 退化**：在输入包含大量 `: ` 且结尾不匹配时，旧正则同样出现二次方耗时增长。

### 1.3 同步发现并修复的解析细节缺陷

1. **Windows 盘符被截断**：旧 `path` 不处理 `:`，导致遇到 `C:\dir\file.c` 时在无锚点情况下直接丢掉 `C:`。
2. **真实路径符号缺失与首尾空格误吞**：旧 `path` 缺少 `+`、`(`、`)`（如 `Program Files (x86)`、`c++`），同时允许首尾空格进入路径名。
3. **描述中含 `: foo, bar` 会覆盖 `classification`**：旧贪婪 `(?P<checker>.+)` 会越过真正的分类分隔符，吞掉后面的 `: foo, bar`，导致分类识别错误并漏报缺陷。
4. **CRLF 换行尾部吞入 `\r`**：`.` 之后未显式排除 `\r\n`。
5. **摘要汇总行误匹配**：未锚定行首时，`cov_out.txt` 中形如 `Coverity: unclassified   | some/path/boot.c:...` 的汇总行会被误匹配，并在 `path` 开头带上多余空格（旧正则产生 11 条误匹配）。

---

## 二、修复方案与正则逐段拆解

### 2.1 修复后正则（兼容 Python `>= 3.10`）

仓库 `pyproject.toml` 声明 `requires-python = ">= 3.10"`，因此不使用 Python 3.11+ 才引入的原子组 `(?>...)` 或占有量词 `*+` / `++`，而是通过**锚定 + 字符集不相交**保证严格 O(n) 线性时间：

```python
# Anchor to line start to prevent polynomial (O(n^2)) backtracking on non-matching lines.
COVERITY_WARNING_REGEX = (
    r"(?m)^[ \t]*"
    r"(?P<path>(?:[A-Za-z]:[\\/])?[\w.\\/\-+()](?:[\w.\\/\-+() ]*[\w.\\/\-+()])?)"
    r"(?::(?P<line>\d+)(?::(?P<column>\d+))?)?"
    r": ?CID (?P<cid>\d+) \(#(?P<curr>\d+) of (?P<max>\d+)\)"
    r": (?P<checker>[^\r\n]+?)"
    r": (?P<classification>[\w ]+),[^\r\n]+"
)
```

| 片段 | 作用与线性时间依据 |
|---|---|
| `(?m)^[ \t]*` | 多行模式下锚定行首并允许前导空格/制表符；与路径首字符集合不相交，引擎不会在行内每个位置反复重试。 |
| `(?P<path>(?:[A-Za-z]:[\\/])?[\w.\\/\-+()](?:[\w.\\/\-+() ]*[\w.\\/\-+()])?)` | 支持可选 Windows 盘符（`C:\` / `C:/`）、UNC 路径与含空格/`+`/`()` 路径；**禁止首尾空格**、**排除冒号**（除盘符），无嵌套量词。 |
| `(?::(?P<line>\d+)(?::(?P<column>\d+))?)?` | 可选 `:line` 与 `:line:column`（数字与冒号严格分层）。 |
| `: ?CID (?P<cid>\d+) \(#(?P<curr>\d+) of (?P<max>\d+)\)` | 匹配冒号及可选空格后的 Coverity CID 与编号，固定字面量分隔。 |
| `: (?P<checker>[^\r\n]+?)` | 非贪婪匹配检查器名且不跨行，避免吞入描述里的 `: foo, bar`，同时仍允许检查器名内部包含 `: `（如 `MISRA C-2012 Directive 4.10: Precautions shall be taken`）。 |
| `: (?P<classification>[\w ]+),[^\r\n]+` | `[\w ]` 不包含 `:`，因此每个 `: ` 位置上的分类扫描彼此**两两不相交**，总工作量严格 O(n)；`[^\r\n]+` 避免吞入 `\r`。 |

### 2.2 变更规模与文件清单

- **Diff 统计**：**`3 files changed, 171 insertions(+), 1 deletion(-)`**
  - `src/mlx/warnings/regex_checker.py`（`+9 / -1`）：重写 `COVERITY_WARNING_REGEX` 并补充注释说明。
  - `README.rst`（`+5`）：在 `cov-run-desktop --text-output-style=oneline` 示例下方新增 `.. note::` 提示（`docs/readme.rst` 会原样引用该文件），明确 Coverity 检查器要求使用 `oneline` 输出格式（满足 Issue #162 文档需求）。
  - `tests/test_coverity.py`（`+157`）：新增 6 个测试方法（含 11 个子测试），覆盖 Windows/Unix/UNC/空格/括号/C++ 路径变体、检查器与描述含冒号、CRLF 换行、非匹配行（含 `cov_out.txt` 样式摘要行）、未识别分类告警日志，以及 `n=20,000` 的 8 类对抗输入线性时间回归测试（单条阈值 `< 0.25s`）。
- **补丁一致性**：`R04_warnings-plugin_issue162.patch`（9,281 bytes，LF-only，`has_cr=False`）与 `git diff --no-color master..HEAD` **逐字节完全一致**（`bytes_equal: True`）。

### 2.3 非阻塞边界说明（来自独立复核 `#20`）

1. 非贪婪 `checker` 在极罕见假想输入（检查器名称本身含有 `: Word, ` 且后面还有真正的 `: Classification, ...`，如 `Rule 1: Foo, Bar: Unclassified, ...`）下会提前停止；这是为了正确处理真实描述中常见的 `: foo, bar` 所做的合理权衡。
2. 若路径包含 `@` 或 `[`/`]`，新正则会干净返回 `None`，而不会像旧正则那样返回截断损坏的尾部匹配。

---

## 三、ReDoS 基准对比测试（Python 3.14.3，`coverity_pattern.search`）

### 3.1 BEFORE vs AFTER 耗时对比（修复者 `#19` 实测）

| 测试输入 | n=1,000（旧 → 新） | n=3,000（旧 → 新） | n=6,000（旧 → 新） | n=20,000（新） |
|---|---:|---:|---:|---:|
| `path_chars_no_cid`（`'a'*n`） | `38.291 → 0.109 ms` | `411.850 → 0.324 ms` | `1434.597 → 0.641 ms` | `2.116 ms` |
| `after_cid_long_classification_no_comma` | `32.628 → 0.073 ms` | `338.162 → 0.222 ms` | `1326.975 → 0.426 ms` | `1.727 ms` |
| `checker_colons+tail` | `8.995 → 0.120 ms` | `80.578 → 0.295 ms` | `305.094 → 0.591 ms` | `1.989 ms` |
| `path_with_colons_no_cid` | `0.239 → 0.016 ms` | `0.694 → 0.040 ms` | `1.216 → 0.083 ms` | `0.255 ms` |
| `after_cid_repeated_colons` | `0.444 → 0.070 ms` | `1.164 → 0.187 ms` | `2.259 → 0.372 ms` | `1.240 ms` |
| `win_drive_long_no_cid` | `— → 0.150 ms` | `— → 0.448 ms` | `— → 0.898 ms` | `2.914 ms` |
| `leading_spaces_only` | `— → 0.153 ms` | `— → 0.457 ms` | `— → 0.915 ms` | `2.980 ms` |

### 3.2 独立对抗审计（复核者 `#20` 实测，21 类对抗输入）

复核者独立构造了 **21 类对抗输入**（重复 `: CID 1 (#1 of 1): `、含空格/冒号/数字的长路径、重复 `: ` 的 checker/classification、尾随不匹配后缀、前导/尾随空格、多行失败等），覆盖 `n=1,000..50,000` 并对 4 类场景压测至 `n=200,000`，**未发现任何多项式或指数级回溯**：

- **旧正则在 `n=6,000` 下的最慢输入**：
  - `cid_with_spaces_then_no_match`: `1879.338 ms`
  - `long_path_spaces_no_cid`: `1427.151 ms`
  - `path_alternating_a_space_fail`: `1381.047 ms`
  - `path_chars_only`: `1321.190 ms`
  - `classification_long_no_comma`: `1273.226 ms`
  - `repeated_colon_space_trailing_suffix`: `343.350 ms`
  - `repeated_cid_block`: `26.594 ms`
- **新正则在 `n=50,000` 下的最慢输入（全部 21 类）**：最高仅 **`7.136 ms`**（`long_win_path_spaces`：`0.145 → 0.447 → 0.815 → 2.800 → 7.136 ms`）。
- **新正则 `n=100,000 → 200,000` 线性缩放实测**：
  - `cid_with_spaces_then_no_match`: `9.94 → 20.45 ms`（**2.06×**）
  - `repeated_colon_space_in_checker`: `5.83 → 12.03 ms`（**2.06×**）
  - `path_chars_only`: `10.44 → 19.93 ms`（**1.91×**）
  - `path_prefix_repeated_cid`: `1.30 → 3.92 ms`（**3.03×**，毫秒级底噪）

---

## 四、夹具等价性与完整测试/规范检查结果

### 4.1 全部 `tests/test_in/` 夹具等价性（旧 vs 新）

| 夹具文件 | 旧正则匹配数 | 新正则匹配数 | 结论 |
|---|---:|---:|---|
| `coverity_full.txt` | 11 | 11 | **完全一致（equal=True）** |
| `coverity_single_defect.txt` | 2 | 2 | **完全一致（equal=True）** |
| `mixed_warnings.txt` | 2 | 2 | **完全一致（equal=True）** |
| `cov_out.txt` | 11（误匹配，带前导空格） | 0 | **修复正确** |
| 其余所有夹具 | 0 | 0 | 完全一致 |

### 4.2 独立测试与代码规范检查（独立虚拟环境 `warnings-plugin-venv`，Python 3.14.3）

| 检查项 | 命令 | 结果 |
|---|---|---|
| 代码规范 | `flake8 src tests` | 退出码 **`0`**（0 issues） |
| Coverity 定向单测 | `pytest -vv tests/test_coverity.py -k "not code_quality"` | 退出码 **`0`**，**`11 passed, 3 deselected, 11 subtests passed in 0.29s`**（修复者实测 `0.28s`） |
| 修复前全库基线 | `pytest tests/` | `146 passed, 16 failed` |
| 修复后全库复跑 | `pytest -q --tb=no tests/` | **`152 passed, 11 subtests passed, 16 failed in 1.27s`**（0 warnings；+6 新测试方法、+11 子测试全部通过） |

> **16 项全库失败项核查**：全部为与本次改动无关的既有 Windows 平台差异——`coverity_cq.json` 等 9 处 CodeQuality/Polyspace JSON 对比中仅为 `Path` 反斜杠与正斜杠差异（含对应 fingerprint hash，例如 `some/path/boot.c` vs `some\path\boot.c`），6 处 POSIX 命令（`cat`/`false`）触发 `WinError 2`，以及 1 处 POSIX `abspath` 差异。

独立审核（看板 `#20`）结论：**APPROVED — 0 blocking issues**。

---

## 五、PR 已提交

- **PR 链接**：[`melexis/warnings-plugin` PR #193](https://github.com/melexis/warnings-plugin/pull/193)
- **Fork 分支**：[`ChenDianPeter-1/warnings-plugin:fix/coverity-regex-redos`](https://github.com/ChenDianPeter-1/warnings-plugin/tree/fix/coverity-regex-redos)

**建议分支名**：`fix/coverity-regex-redos`（基于 `master` `571d43a`）

**标题**：
```text
fix: prevent quadratic backtracking in Coverity regex and document oneline output
```

**正文**：
```markdown
Fixes #162.

### Summary
Rewrites `COVERITY_WARNING_REGEX` to eliminate O(n²) ReDoS backtracking on non-matching lines while keeping full Python 3.10+ compatibility, fixes several edge-case parsing defects (Windows drive letters, spaces/symbols in paths, colons in descriptions, CRLF endings, summary-line false positives), documents the required `--text-output-style=oneline` option in `README.rst`, and expands `tests/test_coverity.py`.

### Changes
- **`src/mlx/warnings/regex_checker.py`**
  - Anchor the pattern with `(?m)^[ \t]*` so the engine does not retry at every character offset.
  - Support optional Windows drive prefixes (`[A-Za-z]:[\\/]`), disallow leading/trailing spaces and colons inside `path`, and allow `+`, `(`, `)`.
  - Use non-greedy `(?P<checker>[^\r\n]+?)` so colons in trailing descriptions do not overwrite `classification` (while still permitting `: ` inside checker names).
  - Use `[^\r\n]+` so CRLF lines do not capture a trailing `\r`.
  - Because `:` is excluded from `[\w ]`, classification scans at each `: ` position are pairwise disjoint (strictly O(n) without needing Python 3.11+ atomic groups).
- **`README.rst`**
  - Add a `.. note::` below `cov-run-desktop --text-output-style=oneline` clarifying that `oneline` output is required for the Coverity checker (also included by `docs/readme.rst`).
- **`tests/test_coverity.py`**
  - Add 6 test methods (11 subtests) covering Windows/Unix/UNC paths, optional line/column, colons in checker and description, CRLF endings, non-matching summary lines, unrecognized classification logging, and an `n=20,000` linear-time regression test across 8 adversarial inputs.

### Benchmarks (Python 3.14.3, `coverity_pattern.search`)
- Worst old regex at `n=6,000`: **1,879.338 ms** (`cid_with_spaces_then_no_match`), **1,434.597 ms** (`path_chars_no_cid`), **1,326.975 ms** (`after_cid_long_classification_no_comma`).
- New regex across 21 adversarial inputs at `n=50,000`: max **7.136 ms**.
- Scaling `n=100,000 → 200,000`: `9.94 → 20.45 ms` (2.06×), `10.44 → 19.93 ms` (1.91×), `5.83 → 12.03 ms` (2.06×).

### Verification
- `tests/test_in/` fixture equivalence: `coverity_full.txt` (11), `coverity_single_defect.txt` (2), `mixed_warnings.txt` (2) identical; `cov_out.txt` fixed from 11 false matches to 0.
- `flake8 src tests`: exit 0 (0 issues).
- `pytest -vv tests/test_coverity.py -k "not code_quality"`: **11 passed, 3 deselected, 11 subtests passed**.
- Full `pytest tests/`: **152 passed, 11 subtests passed, 16 failed** (same 16 pre-existing Windows-only path separator / POSIX command failures as baseline `146 passed, 16 failed`).

### Non-blocking Note
With non-greedy `checker`, a hypothetical checker name containing `: Word, ` before the actual classification would stop early; this trades that rare case to fix real descriptions containing `: foo, bar`.
```
