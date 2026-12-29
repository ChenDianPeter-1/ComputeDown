# ComputeDown 第二轮行动报告（Round 2）

> **High Compute, Low Stars, Real Impact.**

- **日期**：2026-12-29
- **选定目标**：[`crnolan/behapy`](https://github.com/crnolan/behapy)（5★，创建于 2022-04-14，GPL-3.0，独立维护者 Christopher Nolan）
- **目标问题**：
  - [Issue #24 — `find_events`: a new event twice on a tie, bins without labels raises, a reference that is a list or not text fails](https://github.com/crnolan/behapy/issues/24)
  - [Issue #25 — `find_events`: a tuple for source or reject raises TypeError](https://github.com/crnolan/behapy/issues/25)
- **状态**：已提交正式 PR：[`crnolan/behapy` PR #52](https://github.com/crnolan/behapy/pull/52)（Fork 分支 [`ChenDianPeter-1/behapy:fix-find-events-24-25`](https://github.com/ChenDianPeter-1/behapy/tree/fix-find-events-24-25)）；本地补丁已导出至 [`R02_behapy_issues24-25.patch`](./R02_behapy_issues24-25.patch)。

---

## 一、候选项目筛选与排除记录

| 仓库 | Stars | 许可证 | 评估结论 |
|---|---:|---|---|
| `crnolan/behapy` | 5 | GPL-3.0 | **选定**。2022 年创建、长期独立维护的行为神经科学 Python 工具包，2026-12-19 刚发布 0.9.1。Issue #24 与 #25 均为 `find_events` 中明确可复现的真实缺陷，无任何进行中的 PR，且可在本地 Python 3.14 环境完整安装并跑通原生 `pytest`。 |
| `smontanaro/csvprogs` | 0 | MIT | **跳过**。Issue #3 已有作者 `iboy-lf` 当日提交的 open PR #4。 |
| `WarrenWeckesser/mpsci` | 9 | BSD-2-Clause | **跳过**。Issue #14 已有 open PR #15。 |
| `wmo-im/pywmdr` | 0 | 未声明标准 SPDX | **跳过**。Issue #23 已有 open PR #27。 |
| `clarin-eric/DOGlib` | 2 | GPL-3.0 | **跳过**。Issue #60 已有 open PR #61。 |
| `Uninett/argus_ticket_rt` | 0 | GPL-3.0 | **跳过**。PR #37 说明 #35 和 #36 已在 1.4.1 修复。 |
| `learningequality/le-utils` | 7 | MIT | **跳过**。Issue #277 顶部明确标注 “This issue is not open for contribution”。 |
| `AstarVienna/skycalc_ipy` / `speXtra` / `UBC-MOAD/Reshapr` | 1–6 | GPL-3.0 / MIT / Apache-2.0 | **跳过**。均启用了 GitHub OAuth App 组织访问限制，且部分已有活跃 PR。 |

---

## 二、问题根因分析（4 个真实缺陷）

均位于 `src/behapy/events.py` 的 `find_events` 及其内部辅助函数 `_find_events`、`_find_events_by_recording`、`_find_events_columns`：

1. **Issue #25 — 传元组（`tuple`）等可迭代对象崩溃（`TypeError`）**
   - `_find_events` 只把 `str` 包成 `list`，然后直接执行 `reject = reject + source`。
   - 当一方是 `list`（含默认值 `[]`）而另一方是 `tuple` 时，Python 直接抛出 `TypeError: can only concatenate list (not "tuple") to list` 或反向报错。
2. **Issue #24.1 — 两个同时发生的源事件导致重复输出**
   - 如 `[(1, "pel"), (1, "suc"), (2, "mag")]`：两条源事件到参考事件 `mag` 的延迟完全相同，过滤 `min` 时两者都被保留，导致输出中出现两条 `(2.0, "REW")`，破坏了索引唯一性（后续 join 会翻倍行数）。
3. **Issue #24.2 — `bins` 三个连环缺陷**
   - 默认标签写成 `list(str(range(len(bins) - 1)))`，得到的是字符串 `"range(0, 2)"` 拆出的单字符列表，触发 `ValueError: Bin labels must be one fewer than the number of bin edges`。
   - 整数 `bins=2` 调用 `len(bins)`，直接触发 `TypeError: object of type 'int' has no len()`。
   - 超出所有区间的延迟未被丢弃，`pd.cut` 生成 `NaN` 作为 `event_id` 混入结果表。
   - （附加防御：空匹配配合整数 `bins` 会触发 `pd.cut` 报错，也一并跳过。）
4. **Issue #24.3 — 列表 `reference` 或数字型 `event_id` 报错**
   - `add_inverse_as` 使用 `events["event_id"] == reference`，传入列表时抛出 `ValueError: ('Lengths must match to compare', ...)`。
   - 只判断 `isinstance(reference, str)`，导致浮点/整数 `event_id` 传入单个值时直接给 `isin()` 传标量，触发 `TypeError`。

---

## 三、修复方案（最小侵入，仅 2 个文件）

1. **`src/behapy/events.py`**（+59 / -23 行）：
   - 引入 `_as_event_list(value)`（基于 `collections.abc.Iterable`），在 `_find_events`、`_find_events_by_recording`、`_find_events_columns` 中统一将 `reference` / `source` / `reject` 规范化为 `list`（保留 `str`/`bytes`/标量打包为单元素列表，支持 `tuple`/`set`/生成器）。
   - 将 `_find_events` 中的 `.query(f"event_id.isin(...)")` 替换为 `.loc[_events["event_id"].isin(...)]`，与 `_find_events_by_recording` 保持一致并避免非字符串 repr 问题。
   - 在过滤 `source` 后按 `onset`（多录音路径按 `["_rec", "onset"]`）去重，确保每个参考事件只生成一条新事件。
   - 修复 `bins`：支持整数 `bins`、`IntervalIndex` 与可迭代边界列表；默认标签在数值型 `event_id` 下生成整数 `[0, 1, ...]`，否则生成字符串 `["0", "1", ...]`（避免排序混型报错）；空匹配不调用 `pd.cut`；丢弃超出区间的 `NaN` 行后再做拼接与 `add_inverse_as`。
   - `add_inverse_as` 改为 `events["event_id"].isin(reference)`，并对同 `onset` 的多参考类型去重。
2. **`tests/test_events.py`**（+105 行）：
   - 在 `TestFindEvents` 中新增 4 个回归测试方法（均通过 `self._find` 将 `FutureWarning` 转为错误），同时覆盖单录音与多录音路径。

---

## 四、验证结果（原生 Python 3.14.3 / pandas 3.1.2）

在独立虚拟环境 `work\behapy-venv`（`Python 3.14.3`, `pandas 3.1.2`, `numpy 2.6.0`, `scipy 1.18.1`, `pytest 9.2.0`）中实跑：

1. **基线复现（修复前）**：
   - `pytest tests/test_events.py`：`54 passed`
   - `repro_behapy.py`：10/10 条复现全部命中 Issue #24/#25 报告的异常与错误输出。
2. **修复后回归**：
   - `repro_behapy.py`：10/10 条全部正常返回预期结果，零异常、索引唯一、无 `NaN`。
   - `pytest tests/test_events.py`：**`58 passed in 6.88s`（0 warnings）**。
   - 全量非 GUI 测试套件（忽略需可选依赖 `PySide6`/`panel`/`bokeh`/`pytest-qt` 的 4 个 GUI/dashboard 测试文件）：
     - **`962 passed, 25 skipped, 1211 subtests passed`**（耗时 13m22s）
     - 其余 2 个失败均与本次改动无关（已知环境差异）：
       1. `test_console.py::test_the_desktop_without_its_packages (package='pyqtgraph')`：因 venv 未安装 `PySide6`，检测顺序先报 `PySide6` 缺失。
       2. `test_tdt.py::test_a_label_from_the_file_name_is_not_the_name_of_an_events_file`：Windows 临时目录 8.3 短路径 `<USER~1>` 与完整用户名 `<username>` 不一致。
     - 5 条 `Pandas4Warning` 均来自未改动的 `src/behapy/importers/plan.py:628`，`events.py` 零警告。

---

## 五、PR 已提交

- **PR 链接**：[`crnolan/behapy` PR #52](https://github.com/crnolan/behapy/pull/52)
- **Fork 分支**：[`ChenDianPeter-1/behapy:fix-find-events-24-25`](https://github.com/ChenDianPeter-1/behapy/tree/fix-find-events-24-25)
- **目标仓库**：`crnolan/behapy`（分支 `main` ← `ChenDianPeter-1:fix-find-events-24-25`）

**标题**：
```
Fix find_events iterables, tied sources, bins, and reference handling (#24, #25)
```

**正文**：
```markdown
Fixes #24, fixes #25.

### Summary
Fixes the four `find_events` defects reported in #24 and #25 across both single-recording (`_find_events`) and multi-recording (`_find_events_by_recording`) paths, without changing any valid existing result.

### Changes
- **`src/behapy/events.py`**
  - Add `_as_event_list()` (using `collections.abc.Iterable`) and normalize `reference`, `source`, and `reject` once up front in `_find_events_columns`, `_find_events`, and `_find_events_by_recording`. This fixes mixed `list`/`tuple` concatenation (#25), generator reuse, and bare non-string event IDs (#24.3).
  - Replace `.query(f"event_id.isin(...)")` in `_find_events` with `.loc[_events["event_id"].isin(...)]` to match `_find_events_by_recording` and handle arbitrary event ID values cleanly.
  - Deduplicate tied source matches per reference onset (and per `["_rec", "onset"]` for multi-recording inputs) after filtering by `source` so tied source events emit one new event (#24.1).
  - Fix `bins` handling (#24.2): support integer bins, `IntervalIndex`, and iterable edge lists; generate integer default labels for numeric `event_id` and string labels otherwise (avoiding mixed `int`/`str` sorting errors); skip `pd.cut` on empty matches; and drop out-of-bin `NaN` rows before concatenating and computing `add_inverse_as`.
  - Use `events["event_id"].isin(reference)` in `add_inverse_as` (#24.3) and deduplicate inverse rows sharing an onset.
- **`tests/test_events.py`**
  - Add regression tests in `TestFindEvents` (enforcing zero `FutureWarning`s via `self._find`) covering tuple/set/generator inputs, tied source events, default/integer/out-of-bin `bins`, list `reference` with `add_inverse_as`, and bare numeric event IDs across single- and multi-recording inputs.

### Verification
Run on Windows with Python 3.14.3, pandas 3.1.2, numpy 2.6.0, pytest 9.2.0:
- Before patch: reproduced all reported exceptions/bad outputs from #24 and #25.
- `pytest tests/test_events.py`: **58 passed in 6.88s** (0 warnings).
- Full non-GUI suite (`--ignore` on `test_desktop.py`, `test_desktop_import.py`, `test_dashboard.py`, `test_workbench.py`): **962 passed, 25 skipped, 1211 subtests passed**. Two unrelated failures are environment-specific:
  - `test_console.py::CommandTests::test_the_desktop_without_its_packages (package='pyqtgraph')`: `PySide6` is not installed in the test venv so the import check stops at `PySide6` first.
  - `test_tdt.py::GenerateMappingTests::test_a_label_from_the_file_name_is_not_the_name_of_an_events_file`: Windows 8.3 short-path mismatch (`<USER~1>` vs `<username>`) from `tempfile.TemporaryDirectory()`.
- All 5 warnings emitted were pre-existing `Pandas4Warning`s in `src/behapy/importers/plan.py:628`.
```
