# ComputeDown 第九轮技术报告（Round 9）

> **High Compute, Low Stars, Real Impact.**

- **日期**：2026-12-30
- **选定目标**：[`scalingwolf/db-aimirror-mcp`](https://github.com/scalingwolf/db-aimirror-mcp)（5★，ISC，个人仓库 `User` / `scalingwolf`，JavaScript，面向 PostgreSQL / MySQL / MariaDB / SQLite 的 AI 数据库安全 MCP 服务：默认只读、敏感数据脱敏、实时 3D 可视化与上线前 SQL 迁移安全体检）
- **目标问题**：[Issue #244 — *`check_migration: look inside DO blocks`*](https://github.com/scalingwolf/db-aimirror-mcp/issues/244)（`OPEN`，`bug` + `good first issue`，0 评论，0 竞争 PR）
  - 现象：`DO $$ BEGIN DROP TABLE orders; END $$` 被 `check_migration` 判定为 `"none found"`（零风险），因为在拆分语句前就用正则把所有 `$tag$...$tag$` 文本整段替换成 `''` 了。
- **外部贡献友好度**：已预先校验 `pull_request_creation_policy: "all"`、个人 `User` 仓库（零组织级 OAuth 限制）、0 竞争 PR（唯一 open PR #311 仅针对 #230 `run_quality_rules`）；GitHub Actions CI 含真实 PostgreSQL 16 与 MySQL 8。
- **本地分支与提交**：`fix/check-migration-do-blocks`（基于 `main` 提交 `69af023`），提交 `2099894c1be8f8f44d59f11cb7da44695aef90b9`（`2099894`，提交信息 `fix: inspect PL/pgSQL DO blocks in check_migration` / `Fixes #244.`）
- **状态**：**已提交（待维护者审核）**（[PR #312](https://github.com/scalingwolf/db-aimirror-mcp/pull/312)）
- **本地产出**：补丁 [`R09_db-aimirror-mcp_issue244.patch`](./R09_db-aimirror-mcp_issue244.patch)（11,827 bytes，UTF-8 无 BOM，LF 换行）· 小白指南 [`R09_db-aimirror-mcp_小白指南.html`](../03_小白可读报告/R09_db-aimirror-mcp_小白指南.html)

---

## 一、问题背景与根因分析

修复前 `src/toolkit/operations.js` 通过 3 个正则完成剥离：

```js
const strip = (sql) => sql
  .replace(/--[^\n]*/g, ' ').replace(/\/\*[\s\S]*?\*\//g, ' ')
  .replace(/\$(\w*)\$[\s\S]*?\$\1\$/g, "''").replace(/'(?:[^']|'')*'/g, "''");
```

1. **匿名代码块被整段抹除**：`DO $$ BEGIN DROP TABLE orders; END $$` 的代码体使用美元符号定界符（`$$...$$`），`strip()` 不区分 `CREATE FUNCTION`（仅定义不执行）与 `DO`（立即执行），直接把它删成空字符串 `''`，`reviewMigration` 返回 `findings: []`。
2. **缺少单趟词法扫描**：注释、嵌套块注释 `/* /* */ */`、单引号字符串 `''` 转义、双引号标识符 `""` 与 `$tag$...$tag$` 若靠叠加正则处理，极易互相吞噬或误判分号。
3. **PL/pgSQL 前缀阻碍 `^` 锚定规则**：即使拆出 `DO` 体内的语句，诸如 `BEGIN DROP TABLE orders`、`IF x > 0 THEN DROP TABLE orders`、`FOR r IN ... LOOP ALTER TABLE ...`、`EXCEPTION WHEN others THEN TRUNCATE orders`、`<<lbl>> BEGIN CREATE INDEX ...` 前面仍带着控制流关键词，现有 `RULES` 的行首锚点无法命中。

---

## 二、修复方案与设计细节

在 `src/toolkit/operations.js` 中用零依赖单趟词法扫描器替换原 `strip()`（完全保持 `RULES`、`tableOf`、`lock_timeout` 与对外返回结构不变）：

1. **`scanQuoted` + `splitTopLevel`**：单趟扫描 `--` 行注释、支持嵌套深度的 `/* ... */` 块注释、单引号字面量（`''` 转义）、双引号标识符（`""` 转义）及 `$tag$...$tag$` 美元引串；替换注释为空格并仅在引号外按 `;` 拆分顶层语句，**保留字面量原文**供 `DO` 识别。
2. **`stripLiterals`**：对非 `DO` 的普通语句（含 `CREATE FUNCTION` / `CREATE PROCEDURE` / `SELECT $$...$$` / `INSERT ... VALUES ('...')`）把单引号和美元引串统一替换为 `''`（保留双引号标识符），杜绝误报。
3. **`parseDoBlock`**：识别 `DO [LANGUAGE <lang>] <body> [LANGUAGE <lang>]`，支持无标签 `$$...$$`、带标签 `$tag$...$tag$`、单引号 `'...'`（自动反转义 `''` → `'`）；未显式指定语言时按 PostgreSQL 默认值视为 `plpgsql`。
   - **PL/pgSQL**：递归调用 `collectStatements(body, true, depth + 1, ...)`（设置 `MAX_DO_DEPTH = 8` 防止病态嵌套爆栈）。由于内部普通语句仍走 `stripLiterals`，**写在 `DO` 块里的 `CREATE FUNCTION` 定义、注释和字符串字面量同样不会误报**。
   - **非 PL/pgSQL（如 `plpython3u`）**：无法静态扫描时产出 `level: 'warning'`，明确提示该 `DO` 块未被检查、需人工复核。
4. **`unwrapPlpgsql`**：对 `DO` 块内抽出的语句循环剥离前导 `<<label>>`、`DECLARE`、`BEGIN`、`IF/ELSIF/ELSEIF ... THEN`、`ELSE`、`EXCEPTION`、`WHEN ... THEN`、`CASE ... THEN`、`[WHILE|FOR|FOREACH ...] LOOP`，使全部 `RULES`、`tableOf(statements[f.statement - 1])` 与 `lock_timeout` 提醒都能精确生效。

### 变更规模与补丁校验

- **Diff 统计**：**`2 files changed, 291 insertions(+), 6 deletions(-)`**
  - `src/toolkit/operations.js`：+201 / -6 行
  - `test/migration.test.js`：新增 90 行（6 个用例）
- **补丁一致性**：`R09_db-aimirror-mcp_issue244.patch` 与 `git diff main HEAD` **逐字节一致**（`11827` bytes，`byte_equal=true`，`hasBom=false`，`hasCr=false`）；`git apply --reverse --check` 退出码 `0`。

---

## 三、验证结果

环境：Windows 11，Node.js `v24.18.0`，`npm ci`（124 包）。本机无 PostgreSQL / MySQL 实例，因此运行全部无数据库单元测试，完整数据库集成测试交由上游 GitHub Actions CI 执行。

| 检查项 | 结果 |
|---|---|
| `node --test test/migration.test.js`（新增 6 用例） | **6/6 passed**（覆盖 `DO $$`、带标签 `$mig$`、前后 `LANGUAGE plpgsql`、单引号转义、`DECLARE/IF/FOR LOOP/EXCEPTION/<<lbl>>`、`lock_timeout`、非 PL/pgSQL 警告、顶层与嵌套函数/注释/字面量零误报、混合迁移索引准确） |
| 全部 9 个无 DB 单测文件联合执行（`--test-concurrency=1`） | **30/32 passed**（`binary`、`body-errors`、`demo`、`env-example`、`mask`、`migration`、`version` 全绿） |
| `node --check test/toolkit.test.js` | 退出码 **`0`** |

### 3.1 客观环境限制（诚实记录）

1. 本机 2 项失败均为既有 Windows 环境问题，与本次补丁无关：
   - `test/settings.test.js:27`：原测试使用 `new URL(...).pathname` 拼接 Windows 路径导致重复盘符前缀并触发 `MODULE_NOT_FOUND`。
   - `test/sources.test.js`：14/14 业务断言全部通过，仅结尾清理临时 SQLite 文件 `damaged.db` 时在 Windows 上触发句柄 `EBUSY`。
2. `test/toolkit.test.js` 等需要 `TEST_DATABASE_URL` / `TEST_MYSQL_URL` 的集成测试需由上游 GitHub Actions（PostgreSQL 16 + MySQL 8）执行验证。

---

## 四、PR 提交记录

- **PR 链接**：[PR #312](https://github.com/scalingwolf/db-aimirror-mcp/pull/312)
- **目标仓库**：`scalingwolf/db-aimirror-mcp`
- **基准分支**：`main`（`69af023`）
- **来源分支**：`ChenDianPeter-1:fix/check-migration-do-blocks`（`2099894`）
- **PR 标题**：`fix: inspect PL/pgSQL DO blocks in check_migration`
- **状态**：已提交，待维护者审核（CI 状态见 PR 页面）。
