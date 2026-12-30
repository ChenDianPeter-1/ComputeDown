# R11 技术报告：`modelpath-dev/Facematch` #94

## 一、选库硬门槛核验（R11+ 三道门全过）

| 门槛 | 核验结果 |
|---|---|
| 1. 近 14 天内有真人提交 | 通过 — `pushed_at: 2026-12-30`，`stage` 分支当日持续推进 |
| 2. 近 3 个月内合并过外部非作者 PR（且开放外部 PR / 无竞争 / 无组织限制） | 通过 — 个人 `User` 仓库、`pull_request_creation_policy: all`；仅 2026-12-29～30 就连续合并外部 PR `#88`、`#91`、`#92`、`#93`；Issue #94 无人认领、0 评论、0 竞争 PR |
| 3. Issue 属真实故障 / 安全 / 数据错位 | 通过 — 单条非对象项（如 `null` / `"invalid"`）直接导致 `JsonInputHandler.get_applicants()` 抛出 `AttributeError` 崩溃停工，漏掉全部申请人 |

## 二、目标与状态

| 项目 | 详情 |
|---|---|
| 上游仓库 | [`modelpath-dev/Facematch`](https://github.com/modelpath-dev/Facematch)（2★，MIT，个人 `User` 仓库） |
| 目标基线分支 | `stage`（CI 规定 Fork PR 必须以 `stage` 为 base，提交 `828a5e8f2d43371d3b06aefdc705ca05eb522283`） |
| 目标 Issue | [#94](https://github.com/modelpath-dev/Facematch/issues/94) — *Keep reading valid comparison rules after a null entry in the JSON manifest* |
| Fork 分支 / 原子提交 | `ChenDianPeter-1:fix/skip-non-object-comparison-matrix`（`b44a1b9c734c0c80243e3e2ff8e9e90059dc671c`） |
| 上游 PR | [PR #95](https://github.com/modelpath-dev/Facematch/pull/95)（`OPEN`，`--base stage`） |
| 补丁文件 | [`R11_Facematch_issue94.patch`](./R11_Facematch_issue94.patch)（`5,182` B，UTF-8 无 BOM，LF） |

## 三、问题复现与根因

在 `src/input_handlers/json_handler.py` 的 `JsonInputHandler.get_applicants()` 中，`applicants` 与 `documents` 数组都已通过 `if not isinstance(..., dict): continue` 跳过非对象占位项，但前面的 `comparison_matrix` 遍历遗漏了同等保护：

```python
        for matrix in self.data.get('comparison_matrix', []):
            role = matrix.get('role')
```

### 修复前复现（Python 3.14.3，零第三方依赖）

```text
REPRO None      -> AttributeError 'NoneType' object has no attribute 'get'
REPRO 'invalid' -> AttributeError 'str' object has no attribute 'get'
```

## 四、修复方案

改动极简：**2 个文件，+74 / -0 行**（未改动 `examples/manifest.json`）：

1. `src/input_handlers/json_handler.py`（+2）：在 `for matrix in self.data.get('comparison_matrix', []):` 内增加 `if not isinstance(matrix, dict): continue`；保留 `__init__` 对 `comparison_matrix` 本身必须为数组的 `JsonInputError` 校验。
2. `tests/test_json_handler.py`（+72）：
   - 在 `test_get_applicants_pairs_primary_and_comparison_docs` 中按 Issue #94 要求插入 `None` 和 `"invalid"`，验证 `Applicant` 与 `CoApplicant1` 均完整拿到预期证件照与自拍且仅发起 4 次下载请求；
   - 新增 `test_get_applicants_skips_non_object_comparison_matrix_entries`（覆盖 `None`、`123`、`"invalid"`、`[]` 位于有效规则前与之间）；
   - 新增 `test_non_list_comparison_matrix_still_raises_json_input_error`（验证非数组类型仍被严格拒绝）。

## 五、验证结果（全部 6 项上游 CI 检查）

本机环境：Windows 11，Python `3.14.3`（纯标准库，无需安装 `boto3`、`dotenv` 或 DeepFace）。

| 检查项 | 命令 | 结果 |
|---|---|---|
| 修复前复现 | 向 `comparison_matrix` 插入 `None` / `"invalid"` | 均抛 `AttributeError`（复现成功） |
| 字节码编译 | `python -m compileall -q main.py src tests` | 退出码 `0` |
| 专项单测（离线 `-S`） | `python -S -m unittest discover -s tests -p test_json_handler.py -v` | **`Ran 9 tests in 0.524s — OK`**（+2 新测试方法） |
| 全量测试（同盘符 `TMP`/`TEMP`） | `python -m unittest discover -s tests -q` | **`Ran 58 tests in 4.637s — OK`** |
| 示例脚本（离线 `-S`） | `python -S -m examples.folder_demo` | 退出码 `0` |
| CLI 帮助（离线 `-S`） | `python -S main.py --help` | 退出码 `0` |
| 示例清单校验 | `python -m json.tool examples/manifest.json` | 退出码 `0` |
| 补丁校验 | `R11_Facematch_issue94.patch` | `5,182` B，无 BOM，无 CR，`git apply --reverse --check` 退出码 `0` |

> **跨盘符环境差异说明**：Windows 默认 `%TEMP%` 位于系统盘而仓库位于另一盘符时，未改动的 `tests/test_cli_input_validation.py:60` 会因 `os.path.relpath` 跨盘符报错（`57/58` 其余全过）；将临时目录切到同盘符后 `58/58` 全部通过。

## 六、相关链接

- 目标 Issue：https://github.com/modelpath-dev/Facematch/issues/94
- 已提交 PR：https://github.com/modelpath-dev/Facematch/pull/95（base: `stage`）
- 小白可读报告：[`R11_Facematch_小白指南.html`](../03_小白可读报告/R11_Facematch_小白指南.html)
- 补丁文件：[`R11_Facematch_issue94.patch`](./R11_Facematch_issue94.patch)
