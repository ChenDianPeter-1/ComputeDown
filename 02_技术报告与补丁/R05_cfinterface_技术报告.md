# ComputeDown 第五轮技术报告（Round 5）

> **High Compute, Low Stars, Real Impact.**

- **日期**：2026-12-29
- **选定目标**：[`rjmalves/cfinterface`](https://github.com/rjmalves/cfinterface)（4★，MIT，个人仓库 `User` / `rjmalves`，Python，巴西电力系统文件解析接口库）
- **目标问题**：[Issue #36 — *resolve_version compares version keys as strings, so 32.15 resolves before 32.9*](https://github.com/rjmalves/cfinterface/issues/36)（`OPEN`，创建于 2026-11-03，无标签，0 竞争 PR；关联下游问题 `idecomp#103`）
- **外部贡献友好度**：`CONTRIBUTING.md` 欢迎外部 PR（近期已合入 PR #37）；仓库当前 0 个 open PR，个人 `User` 仓库零组织级 OAuth 限制。
- **本地分支与提交**：`fix/resolve-version-numeric`（基于 `main` / tag `release/v1.10.4` 提交 `7727b73`），提交 `b6779f5d20dd7cd31b54f737658fdfd921a6e18e`（`b6779f5`）
- **状态**：已提交正式 PR：[`rjmalves/cfinterface` PR #39](https://github.com/rjmalves/cfinterface/pull/39)（Fork 分支 [`ChenDianPeter-1/cfinterface:fix/resolve-version-numeric`](https://github.com/ChenDianPeter-1/cfinterface/tree/fix/resolve-version-numeric)）。
- **本地产出**：补丁 [`R05_cfinterface_issue36.patch`](./R05_cfinterface_issue36.patch)（8,321 bytes，UTF-8 无 BOM，LF 换行）· 小白指南 [`R05_cfinterface_小白指南.html`](../03_小白可读报告/R05_cfinterface_小白指南.html)

---

## 一、问题背景与根因分析

### 1.1 修复前实现（`cfinterface/versioning.py`）

```python
def resolve_version(
    requested: str,
    versions: dict[str, list[type]],
) -> list[type] | None:
    available_versions = sorted(versions.keys())
    recent_versions = [ver for ver in available_versions if requested >= ver]
    if recent_versions:
        return versions.get(recent_versions[-1])
    return None
```

### 1.2 根因：字符串字典序导致多位数版本号静默错位

旧实现直接用 Python 的字符串比较（`sorted(versions.keys())` 与 `requested >= ver`）排序和筛选版本号：

- 逐字符比较时，`'1' < '2' < '9'`，因此 **`'32.10' < '32.9'`**、**`'32.15.1_coin' < '32.9'`**，甚至反向出现 **`'32.2' > '32.10'`**。
- 当版本键包含两位数或非数字后缀（如 `_coin`、`(L)`、`-beta`）时，`resolve_version` 不会报错，而是静默返回旧版或新版组件表（如 `idecomp#103` 中解析巴西电力模型文件时错位读取每一列）。
- 同样问题也会影响带字母前缀的多位数版本键（例如 `'v1.10'` 与 `'v1.2'`、`'rev10'` 与 `'rev2'`）。

### 1.3 修复前基线复现（Python 3.13.5 虚拟环境）

| 调用 | 修复前实际返回 | 期望返回 |
|---|---|---|
| `resolve_version('32.10', {'31.0.2': 'v31', '31.1.2': 'old', '32.9': 'new'})` | `'old'` ❌ | `'new'` ✅ |
| `resolve_version('32.15.1_coin', {'31.0.2': 'v31', '31.1.2': 'old', '32.9': 'new'})` | `'old'` ❌ | `'new'` ✅ |
| `resolve_version('32.2', {'31.0': 'v31', '32.10': 'v32_10'})` | `'v32_10'` ❌ | `'v31'` ✅ |

基线工具状态：`pytest` **`419 passed, 6 deselected`**（覆盖率 `94.77%`），`mypy` `0 issues`，`ruff` `All checks passed!`。

---

## 二、修复方案与设计细节

### 2.1 核心改动（`cfinterface/versioning.py`）

新增辅助函数 `_version_key(version: str) -> tuple[str, tuple[int, ...]]` 并更新 `resolve_version`：

```python
_VERSION_PREFIX_RE = re.compile(r"^(\D*)(\d.*)$")
_LEADING_INT_RE = re.compile(r"\d+")


def _version_key(version: str) -> tuple[str, tuple[int, ...]]:
    """
    Build a comparable sort key for a version string.

    Separates any leading non-digit prefix (e.g. ``"v"`` in ``"v1.5"``) from
    the dot-separated numeric tail and parses the leading integer of each
    component so non-numeric suffixes (e.g. ``"_coin"``, ``"(L)"``) are ignored.
    Strings without digits keep their literal text with an empty numeric tuple.
    """
    match = _VERSION_PREFIX_RE.match(version)
    if match is None:
        return (version, ())
    prefix = match.group(1)
    numeric_part = match.group(2)
    parts = tuple(
        int(m.group()) if (m := _LEADING_INT_RE.match(part)) else 0
        for part in numeric_part.split(".")
    )
    return (prefix, parts)


def resolve_version(
    requested: str,
    versions: dict[str, list[type]],
) -> list[type] | None:
    if requested in versions:
        return versions[requested]
    requested_key = _version_key(requested)
    candidates = [
        (key, ver)
        for ver in versions
        if (key := _version_key(ver)) <= requested_key
    ]
    if candidates:
        _, latest = max(candidates, key=lambda item: item[0])
        return versions[latest]
    return None
```

关键设计点：

1. **前缀与数字元组分离**：将开头的非数字前缀（如 `'v1.5'` 中的 `'v'`、`'rev2'` 中的 `'rev'`、`'32.15.1_coin'` 中的 `''`）与点分数字部分拆开，各段只提取开头连续整数，自然忽略 `_coin`、`(L)`、`-beta` 等非数字后缀。
2. **统一返回类型防崩溃**：无数字字符串返回 `(version, ())`，所有键统一映射为 `tuple[str, tuple[int, ...]]`，即使字典中混用 `'1.0'`、`'v1'`、`'alpha'`、`''` 也不会触发 `TypeError`。
3. **精确匹配短路优先**：`if requested in versions: return versions[requested]` 确保当 `'32.15.1'` 与 `'32.15.1_coin'` 同时存在时，精确键优先命中自身。
4. **单次遍历选取最大候选**：不再对所有键做全量 `sorted()`，而是筛选 `_version_key(ver) <= _version_key(requested)` 后取 `max`，无候选时返回 `None`。
5. **保留元组尾零语义**：`(32, 9) < (32, 9, 0)`，与 Python 元组比较规则及 Issue #36 建议语义一致（`'1.0'` 查询 `{'1.0.0'}` 返回 `None`，`'1.0.0'` 查询 `{'1.0'}` 返回 `'1.0'`）。

### 2.2 变更规模与补丁校验

- **Diff 统计**：**`2 files changed, 179 insertions(+), 7 deletions(-)`**
  - `cfinterface/versioning.py`：`47` 行改动（新增 `_VERSION_PREFIX_RE`、`_LEADING_INT_RE`、`_version_key`，更新 `resolve_version` 及 docstring）
  - `tests/test_versioning.py`：`139` 行改动（更新 1 处旧字典序注释，新增 29 个测试用例，含 `BlockFile.read` / `validate` 集成测试）
- **补丁一致性**：`R05_cfinterface_issue36.patch` 与 `git diff 7727b73 HEAD` **逐字节一致**（`8321` bytes，`exact_match=True`，`CR=0`，`LF=229`，`BOM=False`）；`git apply --reverse --check` 退出码 `0`。
- **工作区清洁度**：修复与独立验证前后 `git status --short` 均为空（仅 pytest hypothesis 插件生成已被 `.gitignore` 忽略的 `.hypothesis/`）。

---

## 三、独立验证与边界审计

独立复核（Python 3.13.5 虚拟环境）结论：**APPROVED — 0 blocking issues**。

### 3.1 测试、覆盖率、类型检查与代码规范

| 检查项 | 命令（独立复核） | 结果 |
|---|---|---|
| 单元测试 + 覆盖率 | `pytest -p no:cacheprovider -m "not benchmark" ./tests` | 退出码 **`0`**，**`448 passed, 6 deselected`**（22.80s），总覆盖率 **`94.81%`**（`cfinterface/versioning.py`：49 stmts, 0 missed, **`100%`**） |
| 静态类型检查 | `mypy --no-incremental ./cfinterface` | 退出码 **`0`**，`Success: no issues found in 43 source files` |
| 代码规范检查 | `ruff check --no-cache ./cfinterface ./tests` | 退出码 **`0`**，`All checks passed!` |
| 代码格式检查 | `ruff format --no-cache --check ./cfinterface/versioning.py ./tests/test_versioning.py` | 退出码 **`0`**，`2 files already formatted` |

> 修复前基线 `419 passed, 6 deselected`（cov `94.77%`）→ 修复后 `448 passed, 6 deselected`（+29 项测试，cov `94.81%`）；修复者本地复跑耗时 `23.04s`，结果完全一致。

### 3.2 边界与调用方审计（30/30 全部通过，`edge_failures=0`）

| 审计场景 | 关键结果 | 结论 |
|---|---|---|
| 多位数双向比较 | `32.10 > 32.9`、`32.15.1_coin > 32.9`、`32.2 < 32.10` | ✅ |
| 非数字后缀与补丁号 | `_coin`、`(L)`、`-beta` 被忽略；`32.15.1_coin` 不压过 `32.15.1.1` | ✅ |
| 精确匹配 vs 后缀等价 | `'32.15.1'` 与 `'32.15.1_coin'` 并存时各自精确命中；仅存其一时互相等价命中 | ✅ |
| 字母前缀多位数版本 | `'v1'` / `'v1.5'` / `'v2'` / `'v10'` 及 `'rev'` / `'rev2'` / `'rev10'` 严格按数值递增 | ✅ |
| 尾零元组语义 | `('', (1, 0)) < ('', (1, 0, 0))`（`'1.0'` 查 `{'1.0.0'}` → `None`；`'1.0.0'` 查 `{'1.0'}` → `'1.0'`） | ✅ |
| 混合键与空字符串 | `{'1.0', 'v1', 'alpha', ''}` 统一键类型，零 `TypeError`；`''` 键为 `('', ())` 安全最小元 | ✅ |
| 乱序字典 / 单元素 / 过旧查询 | 均返回预期结果（无匹配时返回 `None`） | ✅ |
| 全部 3 个文件类调用方 | `blockfile.py`、`sectionfile.py`、`registerfile.py` 均在 `read()`、`validate()` 与已弃用的 `set_version()` 中调用 `resolve_version`；`BlockFile` 已纳入单测，`SectionFile` / `RegisterFile` 独立冒烟通过（`32.2` → old、`32.15.1_coin` → new、`30.0` → 告警 + `matched=False`） | ✅ |

### 3.3 非阻塞说明（来自独立复核，无需阻断 PR）

1. **文档措辞未同步修改**：`docs/source/getting_started/tutorial.rst`、`docs/source/guides/architecture.rst`、`docs/source/guides/faq.rst` 中仍保留 `"lexicographic comparison"` 表述；为保持 PR 最小化，本次未改动文档。
2. **后缀等价键并列排序**：当请求 `'1.0.1'` 且字典同时含 `'1.0'` 与 `'1.0a'`（键均为 `('', (1, 0))`）时，`max` 的并列选择取决于字典插入顺序。
3. **极端字符边界**：`_VERSION_PREFIX_RE` 未启用 `re.DOTALL`，因此包含换行符的字符串（如 `'1.2\n3'`）会安全回退为字面键 `('1.2\n3', ())` 而不会崩溃；带前导负号的字符串 `'-1.0'` 因 `'-' > ''` 会排在 `'0.0'` 之后。

---

## 四、PR 已提交

- **PR 链接**：[`rjmalves/cfinterface` PR #39](https://github.com/rjmalves/cfinterface/pull/39)
- **Fork 分支**：[`ChenDianPeter-1/cfinterface:fix/resolve-version-numeric`](https://github.com/ChenDianPeter-1/cfinterface/tree/fix/resolve-version-numeric)
- **目标仓库**：`rjmalves/cfinterface`
- **基准分支**：`main`（`7727b73`）
- **建议分支名**：`fix/resolve-version-numeric`（提交 `b6779f5`）
- **PR 标题**：

```text
fix: compare version keys numerically in resolve_version
```

- **PR 正文**：

```markdown
Fixes #36.

### Summary
`resolve_version` previously compared version keys lexicographically as plain strings (`'32.10' < '32.9'`, `'32.15.1_coin' < '32.9'`, `'32.2' > '32.10'`), which silently resolved multi-digit numeric versions to the wrong schema.

This PR adds a small `_version_key(version: str) -> tuple[str, tuple[int, ...]]` helper so versions are compared numerically component by component while preserving non-digit prefixes (e.g. `v1.5`, `v1.10`, `rev2`) and ignoring non-numeric suffixes (e.g. `_coin`, `(L)`, `-beta`).

### Changes
- **`cfinterface/versioning.py`**
  - Add `_version_key` using `^(\D*)(\d.*)$` and leading `\d+` integer parsing per `.`-separated segment.
  - Fall back to `(version, ())` for strings without digits so mixed numeric, prefixed, and non-numeric keys share one comparable tuple type (no `TypeError`).
  - Keep exact key match priority (`if requested in versions: return versions[requested]`) and select the greatest candidate with `_version_key(ver) <= _version_key(requested)`.
  - Preserve standard Python tuple semantics for trailing zeros (e.g. `(32, 9) < (32, 9, 0)`).
- **`tests/test_versioning.py`**
  - Update the legacy lexicographic comment in `test_resolve_version_numeric_keys`.
  - Add 29 test cases covering Issue #36 repros (both directions), `_coin` / `(L)` / `-beta` suffixes, exact match vs suffix equivalence, suffix vs patch ordering, intermediate suffixes and non-numeric tails, unsorted dicts, prefixed multi-digit keys (`v*`, `rev*`), non-numeric and mixed keys (`""`, `"1.0"`, `"alpha"`, `"v1"`), and `BlockFile.read` / `validate` integration tests.

### Verification (Python 3.13.5)
- Baseline before fix: `pytest -m "not benchmark" ./tests` → `419 passed, 6 deselected` (coverage `94.77%`).
- Post-fix:
  - `pytest -p no:cacheprovider -m "not benchmark" ./tests`: **448 passed, 6 deselected** (coverage **94.81%**, `cfinterface/versioning.py` **100%**)
  - `mypy --no-incremental ./cfinterface`: **Success: no issues found in 43 source files**
  - `ruff check --no-cache ./cfinterface ./tests`: **All checks passed!**
  - `ruff format --no-cache --check ./cfinterface/versioning.py ./tests/test_versioning.py`: **2 files already formatted**
- Smoke-checked all callers (`BlockFile` in tests; `SectionFile` and `RegisterFile` manually with `32.2`, `32.15.1_coin`, and `30.0`).

### Notes
- `docs/source/{getting_started/tutorial,guides/architecture,guides/faq}.rst` still mention "lexicographic comparison" and are left untouched here to keep this PR minimal; happy to update them in this PR or a follow-up if preferred.
```
