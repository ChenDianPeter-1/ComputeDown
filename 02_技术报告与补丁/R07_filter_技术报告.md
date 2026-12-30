# ComputeDown 第七轮技术报告（Round 7）

> **High Compute, Low Stars, Real Impact.**

- **日期**：2026-12-30
- **选定目标**：[`mcabreradev/filter`](https://github.com/mcabreradev/filter)（12★，MIT，个人仓库 `User` / `mcabreradev`，TypeScript，零运行时依赖的 SQL/MongoDB 风格数组筛选库 `@mcabreradev/filter`）
- **目标问题**：[Issue #101 — *`[BUG] Published build emits directory and extensionless ESM imports, failing to load in Node.js`*](https://github.com/mcabreradev/filter/issues/101)（`OPEN`，0 竞争 PR）
  - 现象：在 `package.json` 声明 `"type": "module"` 的前提下，任意 Node.js ESM `import` 或 CJS `require` 导入 `@mcabreradev/filter` 及其子路径都会立即抛出 `ERR_UNSUPPORTED_DIR_IMPORT` / `ERR_MODULE_NOT_FOUND`。
- **外部贡献友好度**：已预先校验 `pull_request_creation_policy: "all"`、个人 `User` 仓库（零组织级 OAuth 限制）、0 竞争 PR（既有 open PR #79/#97/#100 均不涉及构建期 ESM 路径重写）；已配 CI（`testing.yml`、`size-check.yml`、`pr-title-lint.yml`）。
- **本地分支与提交**：`fix/esm-build-specifiers`（基于 `main` 提交 `12b5f4f`），提交 `cf1cea34ecb75bd3b7ff1469e7cdf4ca606699dd`（`cf1cea3`，提交信息 `fix(build): resolve relative ESM import specifiers in build output` / `Fixes #101.`）
- **状态**：**已提交（待维护者审核）**（[PR #102](https://github.com/mcabreradev/filter/pull/102)）
- **本地产出**：补丁 [`R07_filter_issue101.patch`](./R07_filter_issue101.patch)（15,036 bytes，UTF-8 无 BOM，LF 换行）· 小白指南 [`R07_filter_小白指南.html`](../03_小白可读报告/R07_filter_小白指南.html)

---

## 一、问题背景与根因分析

### 1.1 修复前构建产物与复现结果（基于 `12b5f4f`）

`package.json` 声明了 `"type": "module"` 并配置了 18 个 `exports` 子路径入口（全部指向 `./build/**/index.js` 与 `./build/**/index.d.ts`）。然而 `tsconfig.json` 使用 `"module": "ES2022"` 与 `"moduleResolution": "bundler"`，导致 `tsc` 直接原样保留源码中的目录导入与无后缀相对路径。

以 `src/core/filter/filter.ts` 为例，只有 `../../errors/filter-errors.js` 写了后缀，其余 8 处相对导入全部省略了 `.js` 或 `/index.js`：

```ts
import type { Expression, FilterOptions } from '../../types';
import { createPredicateFn } from '../../predicate';
import { validateExpression } from '../../validation';
import { mergeConfig } from '../../config';
import { FilterCache } from '../../utils';
import { memoization } from '../../utils/memoization';
import { filterDebug } from '../../debug';
import { getPerformanceMonitor } from '../../utils/performance-monitor';
import { TypeMismatchError } from '../../errors/filter-errors.js';
import { normalizeOrderBy, sortByFields } from '../../utils/sort';
```

在未打补丁的 `build/` 上实跑审计与 Node v24.18.0 复现：
- 全量产物共 **395** 条相对路径引用，其中 **208 条**缺失 `.js` 或 `/index.js`（`.js` 107 条，`.d.ts` 101 条，含 `types/operators/operators.types.d.ts` 中的 8 处 `import('...')` 类型引用）。
- `node --input-type=module -e "import { filter } from './build/index.js';"` 立即抛出 `ERR_UNSUPPORTED_DIR_IMPORT`（`.../build/predicate` imported from `.../build/core/filter/filter.js`）。
- `node -e "require('./build/index.js')"` 同样抛出 `ERR_UNSUPPORTED_DIR_IMPORT`。

### 1.2 为什么不直接修改上百个 `src/` 文件与 `tsconfig.json`

1. 直接切换 `tsconfig.json` 的 `moduleResolution` 为 `nodenext` 并批量改写约 100 个源文件，容易影响 React/Vue/Angular/SolidJS/Preact/VitePress 的类型解析兼容性，也会与上游既有 open PR（#79/#97/#100）制造大面积合并冲突。
2. 构建流程 `package.json` 已经具备 `build: "tsc && tsx scripts/optimize-build.ts"` 后处理环节，在此阶段用仓库自带的 `typescript` 编译器 API 做精确 AST 路径补全，零新增依赖、零源码侵入、同时修复 `.js` 与 `.d.ts` 产物。

---

## 二、修复方案与设计细节

### 2.1 新增 `scripts/resolve-esm-specifiers.ts`

- 复用现有开发依赖 `typescript` 的 `ts.createSourceFile` AST 解析（严格 TS、无 `any`、显式返回类型）。
- 导出三个纯函数/入口：
  - `resolveRelativeSpecifier(specifier, filePath, isDeclarationFile)`：仅处理相对路径（`.`、`..`、`./...`、`../...`），绝不触碰裸包名（如 `react`、`@angular/core`）。
  - `rewriteFileSpecifiers(filePath)`：收集 5 类 AST 模块引用节点——静态 `import ... from`、`export ... from`、动态 `import('...')`、`import('...').Type` 类型导入、`ts.ExternalModuleReference`。
  - `rewriteBuildEsmSpecifiers(buildDir)`：递归遍历 `build/` 下全部 `.js` 与 `.d.ts` 文件并返回统计（`filesScanned` / `filesModified` / `specifiersRewritten`）。
- **解析规则**：
  - 已显式携带 `.js` / `.mjs` / `.cjs` / `.json` / `.node` 后缀时校验磁盘目标存在性后原样保留（`.d.ts` 文件同时接受同名 `.d.ts` / `.d.mts` / `.d.cts`）。
  - 省略后缀时优先匹配 `<target>.js`（`.d.ts` 同时接受 `<target>.d.ts`），其次匹配 `<target>/index.js`（`.d.ts` 同时接受 `<target>/index.d.ts`），并剥离多余末尾斜杠后统一使用 POSIX `/` 分隔符。
  - 无法在磁盘解析的相对路径立即抛出含文件路径与引用字符串的明确 `Error`，防止坏产物悄悄发布。
- 按**起始偏移量降序**做精确原地文本替换，保留原始单/双引号风格，绝不误伤注释或普通字符串字面量。

### 2.2 更新 `scripts/optimize-build.ts`

- 在 `removeTestFiles(buildDir)` 与 `removeSourceMaps(buildDir)` 之后调用 `rewriteBuildEsmSpecifiers(buildDir)`，输出重写总数与修改文件数。
- 顺带修复原 `formatBytes(saved)` 在产物略微增大（因补齐 `.js` / `/index.js` 后缀增加 `1.23 KB`）时传入负数导致打印 `Saved: NaN undefined (-0.68%)` 的问题，改为区分正负差值并清晰输出 `Size delta: +1.23 KB (+0.68%)`。

### 2.3 新增测试 `__test__/build-esm-resolution.test.ts`（5 个用例）

使用临时目录（`os.tmpdir()`，`afterEach` 清理）构造夹具，不依赖预先存在的 `build/`，确保在 CI `testing.yml` 的「先 `pnpm run test`，再 `pnpm run build`」顺序下同样完整执行：
1. 覆盖无后缀文件导入、目录导入（`.`、`..`、`./sub`）、`export *` / 命名重导出 / `export * as ns`、动态 `import()`、原始引号保留、裸包名与注释/字符串字面量不受影响。
2. 覆盖 `.d.ts` 纯类型模块引用（仅存在 `.types.d.ts`）与 `import('...').Type` 节点。
3. 覆盖裸包名、已显式 `.js` 路径及末尾斜杠目录（`./dir/`）。
4. 覆盖无法解析相对路径时抛出明确异常。
5. 通过真实 `node --input-type=module` 子进程加载重写后的夹具并断言执行结果。

### 2.4 变更规模与补丁校验

- **Diff 统计**：**`3 files changed, 391 insertions(+), 3 deletions(-)`**

  | 文件 | 改动 |
  |---|---:|
  | `scripts/resolve-esm-specifiers.ts` | 新增 201 行 |
  | `__test__/build-esm-resolution.test.ts` | 新增 176 行 |
  | `scripts/optimize-build.ts` | +14 / -3 行 |

- **补丁一致性**：`R07_filter_issue101.patch` 与 `git diff main HEAD` **逐字节一致**（`15036` bytes，`byte_equal=true`，`hasBom=false`，`hasCr=false`）；`git apply --reverse --check` 退出码 `0`。

---

## 三、验证结果

环境：Windows 11，Node.js `v24.18.0`，`pnpm 10.33.2`（`pnpm install --frozen-lockfile --ignore-scripts`）。

| 检查项 | 命令 | 结果 |
|---|---|---|
| 类型检查 | `pnpm run typecheck` | 退出码 **`0`** |
| 脚本严格类型检查 | `tsc --noEmit --strict ... scripts/resolve-esm-specifiers.ts scripts/optimize-build.ts` | 退出码 **`0`** |
| 新测试 ESLint | `pnpm exec eslint __test__/build-esm-resolution.test.ts` | 退出码 **`0`**（0 错误 / 0 警告） |
| 全库 ESLint（参考） | `pnpm run lint` | 退出码 `1`，2 处**既有**无关错误：`src/integrations/react/react.utils.ts:5,15` 缺失返回类型（1 处既有 warning 在 `use-debounced-filter.test.ts:14`），本补丁未改动相关文件 |
| 全量测试（无 `build/`，对齐 CI 顺序） | `pnpm run test` | 退出码 **`0`**，**`37 passed | 1 skipped (38)`**，**`970 passed | 14 skipped (984)`**（含新增 5/5；`package-exports.test.ts` 因尚无 `build/` 自动跳过） |
| 构建 + AST 路径补全 | `pnpm exec tsc && pnpm exec tsx scripts/optimize-build.ts` | **`208 specifiers rewritten across 99/242 files`**；产物 `180.92 KB → 182.15 KB`（`+1.23 KB / +0.68%`） |
| 产物相对路径全量审计 | Node 脚本扫描 `build/**/*.{js,d.ts}` | 总计 `395` 条相对引用，**剩余未补全 `0` 条** |
| 导出契约测试（构建后） | `pnpm exec vitest run __test__/package-exports.test.ts` | 退出码 **`0`**，**`8/8 passed`** |
| 类型声明测试 | `pnpm run test:types`（`tsd`） | 退出码 **`0`** |
| 包体积预算 | `pnpm run size`（`size-limit`） | 退出码 **`0`**，**15/15 全部通过**（`Full Library` 12.5 kB / 15 kB；`Lazy evaluation` 5.99 kB / 6 kB） |
| 真实 Node.js 双模式加载 | 逐个 `import()` + `require()` 全部 13 个非框架子路径 | **13/13 全部通过**；Issue #101 示例代码 `{ age: { $gte: 18 } }` 双模式均输出 `[{"name":"Alice","age":30},{"name":"Bob","age":25}]`（`{ age: { $gte: 26 } }` 输出 `[{"name":"Alice","age":30}]`） |
| 严格 `NodeNext` 消费方编译 | 临时工程 `module/moduleResolution: "NodeNext"`、`skipLibCheck: false` | 退出码 **`0`** |

### 3.1 客观环境备注

1. `package.json` 的 `prebuild` 使用 POSIX `rm -rf build`，在 Windows 默认 Shell 下改用 Node `fs.rmSync('build', { recursive: true, force: true })` 清理后执行 `tsc && tsx scripts/optimize-build.ts`。未顺手改动 `package.json`，避免偏离 Issue #101 范围。
2. 5 个框架集成子路径（`react`、`vue`、`angular`、`solidjs`、`preact`）已在产物静态扫描中确认 0 条未补全相对路径，且全部通过 `size-limit`（esbuild 打包），但未在独立无 bundler 的 Node 进程中实跑框架运行时 peer 依赖加载。
3. 上游既有 `src/integrations/react/react.utils.ts` 存在 2 处 ESLint 错误，属于修复前仓库状态，不在本 PR 修改范围内。

---

## 四、PR 提交记录

- **PR 链接**：[PR #102](https://github.com/mcabreradev/filter/pull/102)
- **目标仓库**：`mcabreradev/filter`
- **基准分支**：`main`（`12b5f4f`）
- **来源分支**：`ChenDianPeter-1:fix/esm-build-specifiers`（`cf1cea3`）
- **PR 标题**：`fix(build): resolve relative ESM import specifiers for Node.js`（符合 `pr-title-lint.yml` Conventional Commits 校验）
- **状态**：已提交，待维护者审核。
