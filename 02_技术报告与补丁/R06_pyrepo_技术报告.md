# ComputeDown 第六轮技术报告（Round 6）

> **High Compute, Low Stars, Real Impact.**

- **日期**：2026-12-29
- **选定目标**：[`jwodder/pyrepo`](https://github.com/jwodder/pyrepo)（7★，MIT，个人仓库 `User` / `jwodder`，Python，个人 Python 项目脚手架与维护命令行工具）
- **目标问题**：[Issue #48 — *`add-typing` does not update `tox.ini` if the project does not already have tests*](https://github.com/jwodder/pyrepo/issues/48)（`OPEN`，创建于 2024-05-01，0 竞争 PR）
  - 原文：*Even in the absence of tests, enabling typing means that `lint` and `typing` testenvs should be added to `tox.ini`.*
- **外部贡献友好度**：维护者活跃（近期已合入 PR #98–#102，含同区域 PR #99）；仓库当前 0 个 open PR；个人 `User` 仓库，零组织级 OAuth 限制。
- **本地分支与提交**：`fix/add-typing-tox-without-tests`（基于 `master` 提交 `cc7e0da`），提交 `e5a4ec0373f9d12dcdd9937530faff1eb7e5cc36`（`e5a4ec0`，提交信息 `add-typing: Create/update tox.ini even without tests` / `Fixes #48.`）
- **状态**：**已验证并推至 Fork，且已于 Issue #48 礼貌留言分享**（上游开启 `pull_request_creation_policy: collaborators_only`，仅限协作者直接提 PR，尊重边界未强提）。
  - Fork 分支：[`ChenDianPeter-1/pyrepo:fix/add-typing-tox-without-tests`](https://github.com/ChenDianPeter-1/pyrepo/tree/fix/add-typing-tox-without-tests)
  - 变更对比：[`jwodder/pyrepo` Compare](https://github.com/jwodder/pyrepo/compare/master...ChenDianPeter-1:pyrepo:fix/add-typing-tox-without-tests)
  - Issue #48 留言：[#issuecomment-8206538068](https://github.com/jwodder/pyrepo/issues/48#issuecomment-8206538068)
- **本地产出**：补丁 [`R06_pyrepo_issue48.patch`](./R06_pyrepo_issue48.patch)（18,070 bytes，UTF-8 无 BOM，LF 换行）· 小白指南 [`R06_pyrepo_小白指南.html`](../03_小白可读报告/R06_pyrepo_小白指南.html)

---

## 一、问题背景与根因分析

### 1.1 修复前实现（`src/pyrepo/project.py`，`Project.add_typing()` 节选，基于 `cc7e0da`）

```python
        if self.details.has_tests:
            log.info("Updating tox.ini ...")
            toxfile = ConfigUpdater()
            toxfile.read(str(self.directory / "tox.ini"), encoding="utf-8")
            try:
                envlist = toxfile["tox"]["envlist"].value
            except KeyError:
                raise RuntimeError("Could not find [tox]envlist in tox.ini")
            else:
                assert envlist is not None
                toxfile["tox"]["envlist"].value = add_typing_env(envlist)
            testenv_typing = ConfigUpdater()
            testenv_typing.read_string(
                templater.get_template_block(
                    "tox.ini.j2",
                    "testenv_typing",
                    variables={"has_tests": self.details.has_tests},
                )
            )
            toxfile["pytest"].add_before.section(
                testenv_typing["testenv:typing"].detach()
            ).space()
            toxfile.update_file()
```

### 1.2 根因：整段 `tox.ini` 更新被 `has_tests` 一刀切跳过，且隐含“有测试”的结构假设

1. **门控条件错误**：`add_typing()` 已经创建 `py.typed`、写入 `pyproject.toml` 的 `Typing :: Typed` 分类与 `[tool.mypy]` 配置，但对 `tox.ini` 的全部处理都包在 `if self.details.has_tests:` 中。对**没有测试**的项目，`tox.ini` 完全不被触碰：`[tox]envlist` 不会加入 `typing`，也不会新增 `[testenv:typing]`，类型检查从此不会被 `tox` 例行执行。
2. **`tox.ini` 缺失时无兜底**：无测试的旧项目可能根本没有 `tox.ini`；而 `pyrepo init --typing --no-tests` 对同类项目会通过 `tox.ini.j2` 生成含 `lint` 与 `typing` 的 `tox.ini`，`add-typing` 与 `init` 行为不一致。现有 CLI 测试夹具 `test/data/add_typing/{flat,nonflat}/after/` 甚至把“不生成 `tox.ini`”固化成了期望结果。
3. **即使去掉门控也会崩溃**：旧代码以 `toxfile["pytest"]` 作为 `[testenv:typing]` 的插入锚点，而无测试项目的 `tox.ini` 没有 `[pytest]` 节，会抛 `KeyError`；旧式无测试 `tox.ini` 还可能只有 `[flake8]` / `[isort]`（没有 `[tox]` 节），或有 `[tox]` 但缺少 `envlist`。
4. **`lint` 环境未保证**：Issue 要求无测试项目同时具备 `lint` 与 `typing` 两个 testenv，而旧 `add_typing_env()` 只负责插入 `typing`，不会补齐 `lint`，也不去重。
5. **模板块不足**：`tox.ini.j2` 本身已支持 `has_tests=False` 渲染 `lint` + `typing`，但只暴露了 `testenv_typing` 一个 Jinja block，无法单独取出 `[tox]` 与 `[testenv:lint]` 片段做增量合并；渲染 `testenv_typing` 时也只传了 `has_tests`。

---

## 二、修复方案与设计细节

### 2.1 模板（`src/pyrepo/templates/tox.ini.j2`）

- 将 `[tox]` 与 `[testenv:lint]` 分别包进 `{% block tox %}` 与 `{% block testenv_lint %}`，与既有 `{% block testenv_typing %}` 并列。
- 仅新增 block 标记，**完整渲染结果零空白变化**（`pyrepo init` 全部 55 个 CLI 用例保持通过）。

### 2.2 `Project.add_typing()`（`src/pyrepo/project.py`）

- **`tox.ini` 不存在**：设置 `has_typing=True` 后通过 `get_template_writer().write("tox.ini")` 直接生成，与 `pyrepo init --typing --no-tests` 结果完全一致。
- **`tox.ini` 已存在**（无论是否有测试）：
  - `[tox]` 存在且有 `envlist`：调用 `add_typing_env(envlist, ensure_lint=not has_tests)`，保证含 `typing`（无测试时同时保证含 `lint`），并去重。
  - `[tox]` 存在但缺 `envlist`：**有测试时保持原行为**，抛出 `RuntimeError("Could not find [tox]envlist in tox.ini")`；无测试时在 `[tox]` 首个选项前插入 `envlist = lint,typing`（空节则直接写入）。
  - `[tox]` 不存在：有测试时同样保持抛错；无测试时渲染 `tox` 模板块（`has_typing=True, has_tests=False`），插入到文件第一个节之前（空文件则直接追加）。
  - 无测试且缺 `[testenv:lint]`：渲染 `testenv_lint` 模板块后插入到 `[tox]` 之后（若 `[tox]` 是新补的，则放在原第一个节之前）。
  - 缺 `[testenv:typing]`：按 `[pytest]` → `[flake8]` → `[testenv:lint]` 之后 → `[tox]` 之后的优先级选择插入位置；已存在则不重复添加。
  - 渲染 `testenv_lint` / `testenv_typing` 时显式传入 `is_flat_module`、`import_name`、`has_tests`。
- **新增 `_add_section_after(anchor, section)`**：根据锚点节末尾是否已有空行决定 `.section().space()` 或 `.space().section()`，保证节之间恰好一个空行（兼容 `\r\n`）。
- **扩展 `add_typing_env(envlist, ensure_lint=False)`**：去除空白与空项；`ensure_lint=True` 时缺 `lint` 则插到首位、`typing` 紧随 `lint` 之后；`typing` 已存在时不重复插入；`ensure_lint=False` 时保持原有“紧跟首位 `lint`”的插入语义。
- 导入由 `from configupdater import ConfigUpdater` 扩展为 `from configupdater import ConfigUpdater, Section`（用于类型标注）。

### 2.3 测试

- 更新 `test/data/add_typing/flat/after/tox.ini` 与 `test/data/add_typing/nonflat/after/tox.ini`（新文件，各 39 行）：既有无测试 CLI 用例现在期望生成 `tox.ini`。
- `test/test_project.py` 新增 **19 个回归测试**：
  - `test_add_typing_env`（8 组参数）：有/无 `lint`、已含 `typing`、`docs` 单项、`docs,lint`、空串。
  - `test_add_typing_tox_cases`（10 组场景）：`no-tests-no-tox`、`no-tests-modern-tox`、`no-tests-flat-existing-tox`、`no-tests-legacy-flake8-only`、`no-tests-tox-without-envlist`、`no-tests-docs-envlist-only`、`no-tests-already-has-typing-section`、`no-tests-empty-tox`、`no-tests-empty-tox-section`、`has-tests-without-pytest`。
  - `test_add_typing_has_tests_missing_envlist`（1 个）：确认有测试项目缺 `[tox]envlist` 时仍抛 `RuntimeError`。

### 2.4 变更规模与补丁校验

- **Diff 统计**：**`5 files changed, 595 insertions(+), 22 deletions(-)`**

  | 文件 | 改动 |
  |---|---:|
  | `src/pyrepo/project.py` | 128 |
  | `src/pyrepo/templates/tox.ini.j2` | 4 |
  | `test/data/add_typing/flat/after/tox.ini` | 39 |
  | `test/data/add_typing/nonflat/after/tox.ini` | 39 |
  | `test/test_project.py` | 407 |

- **补丁一致性**：`R06_pyrepo_issue48.patch` 与 `git diff master HEAD` **逐字节一致**（`18070` bytes，`byte_equal=True`，无 BOM，无 CR）；`git apply --reverse --check` 退出码 `0`。
- **工作区清洁度**：修复与独立复核后 `git status --short` 均为空。

---

## 三、验证结果（修复者 + 独立复核）

环境：`01_工作区/pyrepo-venv`，Python 3.11.18；因 Windows 下仓库路径含非 ASCII 字符导致 `.pth` 编码问题，统一使用 `PYTHONUTF8=1` 与 `PYTHONPATH=src` 运行。独立复核结论：**APPROVED — 0 blocking issues（`P0` / `P1`）**。

| 检查项 | 命令 | 结果 |
|---|---|---|
| 代码规范 | `flake8 src test` | 退出码 **`0`** |
| 类型检查（Linux 口径） | `mypy --platform linux src test` | 退出码 **`0`**，`Success: no issues found in 38 source files` |
| 类型检查（Windows 主机口径，参考） | `mypy src test` | 退出码 `1`，`Found 3 errors in 2 files (checked 38 source files)`，均为既有 POSIX 专属 API：`release.py:144` `os.ttyname`、`test_util.py:120,127` `time.tzset` |
| 目标模块测试 | `pytest test/test_project.py` | 退出码 **`0`**，**`22 passed`** |
| 目标模块 + CLI 测试（独立复核） | `pytest test/test_project.py test/test_cli_add_typing.py` | 退出码 **`0`**，**`26 passed`**（其中 `test_cli_add_typing.py` **4/4**） |
| 全量测试 | `pytest test` | **`1 failed, 224 passed, 33 errors`**（基线 `1 failed, 205 passed, 33 errors`） |

> **全量测试基线对比**：修复前 `1 failed, 205 passed, 33 errors` → 修复后 `1 failed, 224 passed, 33 errors`。新增的 19 个测试全部通过，`test_cli_init.py` 55/55、`test_cli_add_typing.py` 4/4；失败与错误数量修复前后完全一致。

### 3.1 既有 Windows 平台差异（与本补丁无关，未改动）

1. **`1 failed`**：`test_cli_unflatten[already-nonflat]` —— 测试数据中的符号链接在 `core.symlinks=false` 的 Windows 检出下变成普通文本文件，导致目录树比对失败。
2. **`33 errors`**：`test_bump_version[*]` —— 测试夹具调用 `time.tzset()`，该函数在 Windows 上不存在，用例在 setup 阶段报错。
3. 上述问题在 Linux（维护者 CI 环境）上不存在；本补丁未触及相关代码与数据。

---

## 四、上游提交通道与 PR 草稿

- **上游策略核查**：`gh api repos/jwodder/pyrepo` 返回 **`pull_request_creation_policy: "collaborators_only"`**（维护者主动限制仅协作者可创建 Pull Request）。本轮遵循“不绕过访问控制”原则未强行创建 PR。
- **已公开 Fork 分支**：[`ChenDianPeter-1/pyrepo/tree/fix/add-typing-tox-without-tests`](https://github.com/ChenDianPeter-1/pyrepo/tree/fix/add-typing-tox-without-tests)
- **Diff 对比链接**：[`master...ChenDianPeter-1:pyrepo:fix/add-typing-tox-without-tests`](https://github.com/jwodder/pyrepo/compare/master...ChenDianPeter-1:pyrepo:fix/add-typing-tox-without-tests)
- **已发送的礼貌留言**：[Issue #48 comment #8206538068](https://github.com/jwodder/pyrepo/issues/48#issuecomment-8206538068)（简短说明验证结果并附上 Fork 对比链接，供维护者自愿参考或忽略）。
- **目标仓库**：`jwodder/pyrepo`
- **基准分支**：`master`（`cc7e0da`）
- **建议分支名**：`fix/add-typing-tox-without-tests`（提交 `e5a4ec0`）
- **PR 标题**：

```text
add-typing: Create/update tox.ini even without tests
```

- **PR 正文**：

```markdown
Fixes #48.

### Summary
`Project.add_typing()` only touched `tox.ini` when the project had tests, so running `pyrepo add-typing` on a project without tests never added the `lint` and `typing` testenvs. The old code path also assumed a `[pytest]` section as the insertion anchor for `[testenv:typing]`, which does not exist in test-less projects.

This PR makes `add-typing` create or update `tox.ini` regardless of whether the project has tests:

- If `tox.ini` does not exist, it is generated from `tox.ini.j2` with `has_typing=True`, matching the output of `pyrepo init --typing --no-tests`.
- If `tox.ini` exists, `[tox]envlist` is updated to include `typing` (and, for projects without tests, `lint`), without duplicating entries. For projects without tests, a missing `[tox]` section or `envlist` is added.
- `[testenv:lint]` (projects without tests) and `[testenv:typing]` are added only if absent. `[testenv:typing]` is inserted before `[pytest]` if present, otherwise before `[flake8]`, otherwise after `[testenv:lint]` / `[tox]`, keeping one blank line between sections.
- Behavior for projects with tests is unchanged, including raising `RuntimeError("Could not find [tox]envlist in tox.ini")` when `[tox]envlist` is missing.

### Changes
- `src/pyrepo/templates/tox.ini.j2`: wrap `[tox]` and `[testenv:lint]` in `{% block tox %}` / `{% block testenv_lint %}` (rendered output is unchanged).
- `src/pyrepo/project.py`: update `add_typing()` as described above; extend `add_typing_env()` with an `ensure_lint` flag and de-duplication; add a small `_add_section_after()` helper for consistent spacing.
- `test/data/add_typing/{flat,nonflat}/after/tox.ini`: the existing test-less `add-typing` CLI cases now expect a generated `tox.ini`.
- `test/test_project.py`: 19 new tests (`test_add_typing_env`, `test_add_typing_tox_cases`, `test_add_typing_has_tests_missing_envlist`) covering missing/empty `tox.ini`, legacy flake8-only files, `[tox]` without `envlist`, `envlist = docs`, existing `[testenv:typing]`, and a has-tests project without `[pytest]`.

### Testing (Python 3.11)
- `flake8 src test`: clean
- `mypy --platform linux src test`: `Success: no issues found in 38 source files`
- `pytest test/test_project.py test/test_cli_add_typing.py`: 26 passed
- Full `pytest test`: 224 passed (205 before this change). The remaining 1 failure and 33 errors are pre-existing on Windows and identical before and after this change (a symlink in the test data checked out as a plain file with `core.symlinks=false`, and `time.tzset()` being unavailable on Windows).
```
