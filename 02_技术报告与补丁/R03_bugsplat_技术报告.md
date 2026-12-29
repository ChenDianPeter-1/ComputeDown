# ComputeDown 第三轮技术报告（Round 3）

> **High Compute, Low Stars, Real Impact.**

- **日期**：2026-12-29
- **选定目标**：[`BugSplat-Git/bugsplat-js-api-client`](https://github.com/BugSplat-Git/bugsplat-js-api-client)（9★，MIT，TypeScript，npm 包 `@bugsplat/js-api-client` v16.1.0，创建于 2021-05-25）
- **目标问题**：[Issue #179 — *A 429 with an empty body surfaces as SyntaxError across most client methods*](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/179)（`bug`，维护者 `@bobbyg603` 报告的客户线上故障，0 评论，无竞争 PR）
- **本地分支与提交**：`fix/empty-429-syntax-error`（基于 `af4127b chore(release): 16.1.0 [skip ci]`），提交 `85afe20ab522498aed285dc90c5fee8dec5593f7`（`85afe20`）
- **状态**：已 fork 至 [`ChenDianPeter-1/bugsplat-js-api-client`](https://github.com/ChenDianPeter-1/bugsplat-js-api-client) 并推送分支 [`fix/empty-429-syntax-error`](https://github.com/ChenDianPeter-1/bugsplat-js-api-client/tree/fix/empty-429-syntax-error)。由于 `BugSplat-Git` 组织启用了 GitHub OAuth App 访问限制，命令行 `gh pr create` 被拦截（未绕过），请在浏览器点击下方一键对比链接提交 PR。
- **本地产出**：补丁 [`R03_bugsplat_issue179.patch`](./R03_bugsplat_issue179.patch)（55,495 bytes，1,191 行，LF 换行）· 小白指南 [`R03_bugsplat_小白指南.html`](../03_小白可读报告/R03_bugsplat_小白指南.html)

---

## 一、候选项目筛选与排除记录

本轮并行完成了 JS/TS（看板 `#4`）与 Python（看板 `#6`）两路只读初筛：

### 1.1 入围与储备候选

| 方向 | 仓库 / Issue | Stars / 协议 | 结论 | 关键依据 |
|---|---|---|---|---|
| **JS/TS #1** | [`BugSplat-Git/bugsplat-js-api-client`](https://github.com/BugSplat-Git/bugsplat-js-api-client) #179 | 9★ / MIT | **本轮选定** | 客户线上遇到的真实 429 缺陷；仅开放 PR #183（GPU 摘要新功能）与 #175（dependabot）；无组织 OAuth 限制；原生 Windows Node 24 可跑完整 build/lint/unit tests；额外发现 `BugSplatApiClient.fetch()` 丢失 `headers` 的同类缺陷。 |
| **Python #1** | [`melexis/warnings-plugin`](https://github.com/melexis/warnings-plugin) #162 | 8★ / Apache-2.0 | **储备为 R04 强候选** | 明确欢迎外部 PR（近期已合并 #189/#191/#192）；`COVERITY_WARNING_REGEX` 实测存在 O(n²) ReDoS 回溯（`n=1000→6000` 耗时 `39.79 ms → 1364.95 ms`，放大约 34.3×）；仅依赖 `junitparser` 与 `ruamel.yaml`，原生 Python 3.14 可测。 |
| JS/TS #2 | [`utrad-ical/circus`](https://github.com/utrad-ical/circus) #412 & #418 | 6★ / MIT | 备选 | `createDicomTagReader.ts` 缺少 `case 'SQ'` 且未对 `LO/SH` 应用 `encConverter`；0 个开放 PR，但 `packageManager` 钉死 `pnpm@12.18.0` 且 `engines.node` 要求 `^24.19.0`。 |
| Python #2 | [`chriskelly/LifeFinances`](https://github.com/chriskelly/LifeFinances) #239 | 10★ / AGPL-3.0 | 备选 | 名义收入按面值计税及混算比例缺陷；但近期 PR 均为作者自提，且 #239 尚未敲定修复边界。 |

### 1.2 本轮跳过候选（详见台账，后续勿重复）

- **JS/TS（`#4`）**：`xpack/logger-ts` #36（已在 `1617e0e` 修复）、`srebughini/JASALI` #18（已有 PR #25）、`JarvusInnovations/gitsheets` #389（已有 PR #435）/#390（极小版本输出）、`EISSeuropa/EISSeuropa.github.io` #2573（静态站死链）、`StevenAleong/FirefoxRandomBookmark` #3（标注暂无法修复）、`jonbaldie/queue`（Deno）、`linagora/cozy-client`（59 个 PR 高竞争）、`IMGIITRoorkee/chakra-frontend` / `dpla/black-womens-suffrage` / `AllenCell/vole-app` / `yegor256/colorizejs` / `thevalleyy-NetWork/thevalleyy-Bot` / `Material-MADS/mads-app` / `enscribejs/enscribe`（高竞争、非目标技术栈或轻应用）。
- **Python（`#6`）**：`etive-io/asimov` #321（`htcondor` 无 Windows wheel）、`arras-energy/converters` #41（锁定 Python 3.12）、`neurobooth/neurobooth-os` #863/#864（锁定 Python 3.8）、`NNPDF/pineko` #264 / `Nkzono99/emout` #113/#114 / `repo-helper/dist-meta` #51（已有竞争 PR）、`bird-house/birdy` #277（需上游 `owslib` 修）、`echostack-org/echoregions` #141 / `NorwegianVeterinaryInstitute/DemultiplexRawSequenceData` #236/#240 / `AWeber-Imbi/imbi` #1649/#1577 / `azzeddinetiba/ROM_AM` #44/#45/#54 / `NNPDF/banana` #33 / `sdss/lvmdrp` #124 / `jamal919/pycaz` #2 / `georgedouzas/scikit-complexity` #171/#172 / `dmezzogori/simulatte` #132 / `astropy/pytest-filter-subpackage` #9 / `Crunch-io/crunch-cube` #157 / `biothings/pending.api` #93 / `klaasnicolaas/python-gridnet` #1447 / `uibcdf/pyunitwizard` #154（已修、重依赖、无复现、平台专属或低信号）。

---

## 二、问题根因与额外发现

1. **核心缺陷（Issue #179）**：
   - 上游在 PR #178 中仅为 `OAuthClientCredentialsClient.login()` 添加了 `readLoginResponse` 与 `parseRetryAfter`，用于先行拦截 HTTP 429 并兜底非 JSON 响应体。
   - 其余大多数客户端方法（含 PR #180 新增的 `symbol-details-api-client.ts`）仍直接调用 `response.json()`，或在 `isErrorResponse` 分支内无保护解析 JSON。当网关或限流器返回**空 body 的 429**、**HTML 502 错误页**或**空 200/204** 时，真实 HTTP 状态码与 `Retry-After` 头被吞掉，向外抛出毫无上下文的 `SyntaxError: Unexpected end of JSON input`。
2. **额外发现（`BugSplatApiClient.fetch()` 丢失响应头）**：
   - `src/common/client/bugsplat-api-client/bugsplat-api-client.ts` 的 `fetch()` 返回对象缺少 `headers: response.headers`（与 `OAuthClientCredentialsClient.fetch()` 不一致），导致使用 Cookie 鉴权的客户端即使拿到 429 响应，也无法读取 `Retry-After` 秒数。

---

## 三、修复方案与 Diff 摘要

- **提交信息**：`fix: handle empty 429 and non-JSON responses with shared readJson helper`（符合 `.github/workflows/pr-title.yml` Conventional Commits 规范，对应 patch 升级）
- **变更规模**：**`31 files changed, 540 insertions(+), 85 deletions(-)`**
- **补丁一致性**：`R03_bugsplat_issue179.patch` 与 `git diff main..HEAD` 及 `git show --format= HEAD`（LF 规范化）完全一致。

### 关键改动

1. **新增共享辅助模块**（并经 `src/common/client/index.ts` → `src/common/index.ts` → `src/index.ts` 导出）：
   - `src/common/client/read-json.ts`（+48 行）：导出 `readJson<T>(response, options?)`、`ReadJsonOptions`、`parseRetryAfter(headers)`。
   - 在调用 `response.json()` 前优先判断 `response.status === 429`，抛出 `BugSplatRateLimitError`（附 `status: 429` 与解析自 `Retry-After` 的正数秒数 `retryAfterSeconds`）。
   - 捕获 JSON 解析异常后，在确认 `typeof response.text === 'function'` 且 `.catch(() => '')` 防护流已关闭的前提下，读取并截断最多 200 字符的响应片段（空体则为 `'the response body was empty'`），抛出带 HTTP 状态码的 `BugSplatApiError`。
2. **传输层修复**：
   - `src/common/client/bugsplat-api-client/bugsplat-api-client.ts`（+1 行）：补齐 `headers: response.headers`。
   - `src/common/client/oauth-client-credentials-api-client/oauth-client-credentials-api-client.ts`（+6 / -39 行）：复用 `readJson(response, { context: 'Could not authenticate', subject: 'the authorize endpoint' })`，移除重复的 `readLoginResponse` 与 `parseRetryAfter`，完整保留 PR #178 的报错文案与 `isAuthenticationError === undefined` 行为。
   - `src/common/data/table-data/table-data-client/table-data-client.ts`（+2 / -1 行）：将 200 响应体解析路由到 `readJson`（采用相对导入避免 barrel 循环依赖）。
3. **全面迁移所有客户端方法**：
   - `crash-api-client.ts`（4 处：`getCrashByGroupId`、`getCrashById`、`reprocessCrashes`、`postStatus`）
   - `events-api-client.ts`（`getEvents`）
   - `users-api-client.ts`（`getUsers`，同时补齐与其余 5 个方法一致的 `response.status !== 200` 状态检查）
   - `dashboard-api-client.ts`、`crashes-api-client.ts`、`key-crash-api-client.ts`、`summary-api-client.ts`、`symbol-details-api-client.ts`（PR #180 新增）
   - `versions-api-client.ts`（`getVersions`、`deleteVersions`、`deleteSymbols`、`getPresignedUrl`）
   - `symbols-api-client.ts`（`getPresignedUrl`、`postUploadComplete`）
   - `crash-post-client.ts`（`getCrashUploadUrl`）
4. **静态审计结果**（非 spec / 非 e2e 的 `src/`）：
   - 剩余 `.json(` 调用仅 3 处：`read-json.ts:28` 以及两处 `fetch()` 封装（`bugsplat-api-client.ts:61`、`oauth-client-credentials-api-client.ts:99`）。
   - 剩余 `.text(` 调用仅 3 处：上述两处 `fetch()` 封装及已做安全防护的 `read-json.ts:31`。
   - 剩余 `JSON.parse` 仅 1 处：`common/parse.ts:7`（`safeParseJson`，原有 try/catch）。
   - 全部 5 处 `isErrorResponse` 调用点均已路由至 `readJson(response)`。
5. **单元测试（+36 条新用例）**：
   - 新增 `src/common/client/read-json.spec.ts`（+176 行），并在 `spec/fakes/common/response.ts`（+23 行）添加使用真实 `Headers` 的 `createUnparseableResponseBody`。
   - 在 `bugsplat-api-client.spec.ts`、`table-data-client.spec.ts` 及全部受影响的 11 个客户端 spec 中补齐空 429、`Retry-After`、HTML 502、空 200/204 与响应头保留用例。

### 设计取舍与非阻塞说明

- **`Error` vs `BugSplatApiError`**：严格遵循 Issue #179 对 `fix:` patch 版本的兼容建议——所有 429 抛 `BugSplatRateLimitError`，所有非 JSON 响应体抛 `BugSplatApiError`；既有非 429 的**合法 JSON** 错误分支仍保留裸 `Error`，避免对现有按普通 `Error` 匹配的调用方造成破坏性变更。
- **未改动项（留作维护者后续可选优化）**：4 处既有 `BugSplatRateLimitError` 抛出点（`post/crash-post-client.ts:61`、`post/user-feedback.ts:90`、`symbols/symbols-api-client/symbols-api-client.ts:110`、`versions/versions-api-client/versions-api-client.ts:210`）保持最小改动未动，尚未传入 `parseRetryAfter(response.headers)`；`oauth-client-credentials-api-client.spec.ts:185` 保留既有本地测试辅助函数。

---

## 四、独立验证结果（Windows PowerShell 5.1 / Node v24.18.0）

> 注：上游 `scripts.test` 使用 POSIX 风格 `NODE_OPTIONS=...`，在 Windows PowerShell 中需先设置 `$env:NODE_OPTIONS='--no-experimental-strip-types'` 再执行 Jasmine。

| 检查项 | 命令 / 场景 | 结果 |
|---|---|---|
| 构建 | `npm run build`（`build:cjs` + `build:esm`，`strict: true`, `declaration: true`） | 退出码 `0`（各替换 56 处路径 / 48 个文件） |
| 代码规范 | `npm run lint`（`eslint .`） | 退出码 `0` |
| 单元测试（修复前基线） | Jasmine 全套单测 | **275 specs, 0 failures** |
| 单元测试（修复后独立复跑） | `$env:NODE_OPTIONS='--no-experimental-strip-types'; npx ts-node -r tsconfig-paths/register node_modules/jasmine/bin/jasmine --config=spec/support/jasmine.spec.json` | 退出码 `0`，**311 specs, 0 failures**（`0.207s`，seed `03856`，+36 用例） |
| 真实 `Response` 冒烟测试 | 加载编译产物 `dist/cjs/index.js` + 原生 Node `Response`（`clone().json()` / `clone().text()`） | 全部符合预期：空 `429` + `Retry-After: 30` → `BugSplatRateLimitError`（`status: 429`, `retryAfterSeconds: 30`, 无二次读取流）；HTML `502` → `BugSplatApiError`（保留状态与片段）；空 `200`（`application/json`）与空 `204` → `BugSplatApiError`（`'the response body was empty'`）；合法 `200` JSON → 正常返回解析对象 |

独立审核（看板 `#11`）结论：**APPROVED — 0 blocking issues**。

---

## 五、PR 草案与一键提交链接

- **已推送的 Fork 分支**：[`ChenDianPeter-1/bugsplat-js-api-client:fix/empty-429-syntax-error`](https://github.com/ChenDianPeter-1/bugsplat-js-api-client/tree/fix/empty-429-syntax-error)
- **一键创建 PR 网页链接**：[在 GitHub 打开 Compare / Create PR 页面](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/main...ChenDianPeter-1:bugsplat-js-api-client:fix/empty-429-syntax-error?expand=1)
- **拦截说明**：命令行 `gh pr create` 返回 `OAuth App access restrictions`，原因是 `BugSplat-Git` 组织限制了第三方 OAuth App 写入。如需查看或申请授权，可访问 [GitHub OAuth 设置页面](https://github.com/settings/connections/applications/Ov23liFbuFlLyZd0AkZf)；最直接的方式是在已登录 GitHub 的浏览器中打开上方链接并点击 **Create pull request**。

**标题**（匹配 `pr-title.yml` Conventional Commits）：
```text
fix: handle empty 429 and non-JSON responses with shared readJson helper
```

**正文**：
```markdown
Fixes #179.

### Summary
Hoists PR #178's `readLoginResponse` / `parseRetryAfter` logic into a shared `readJson<T>` helper exported from `@common` (and the package root), updates all remaining API client methods to parse responses through it, and preserves `response.headers` in `BugSplatApiClient.fetch()` so `Retry-After` works on cookie-auth clients too.

### Changes
- **`src/common/client/read-json.ts` & `src/common/client/index.ts`**
  - Add and export `readJson<T>(response, options?)`, `ReadJsonOptions`, and `parseRetryAfter(headers)`.
  - Reject `status === 429` before parsing with `BugSplatRateLimitError` (`status: 429`, numeric `retryAfterSeconds` from `Retry-After` when present).
  - Catch JSON parse errors and reject with `BugSplatApiError` preserving `status` and a 200-character trimmed snippet (or `'the response body was empty'`), guarding `typeof response.text === 'function'` and `.catch(() => '')`.
- **`src/common/client/bugsplat-api-client/bugsplat-api-client.ts`**
  - Include `headers: response.headers` in `fetch()` return value to match `OAuthClientCredentialsClient.fetch()`.
- **`src/common/client/oauth-client-credentials-api-client/oauth-client-credentials-api-client.ts`**
  - Delegate login parsing to `readJson(response, { context: 'Could not authenticate', subject: 'the authorize endpoint' })`, removing duplicated helpers while preserving exact PR #178 error messages.
- **Client methods (`src/`)**
  - Route `table-data-client.ts`, `crash-api-client.ts`, `events-api-client.ts`, `users-api-client.ts`, `dashboard-api-client.ts`, `crashes-api-client.ts`, `key-crash-api-client.ts`, `summary-api-client.ts`, `symbol-details-api-client.ts` (added in #180), `versions-api-client.ts`, `symbols-api-client.ts`, and `crash-post-client.ts` through `readJson`.
  - Add missing `response.status !== 200` guard in `UsersApiClient.getUsers` to match the other methods in `UsersApiClient`.
  - Deliberately keep bare `Error` on existing valid-JSON non-429 error branches to keep this a backward-compatible `fix:` patch release.
- **Tests**
  - Add `src/common/client/read-json.spec.ts`, `createUnparseableResponseBody` in `spec/fakes/common/response.ts`, and focused specs for empty 429, `Retry-After` header preservation, HTML 502, and empty 200/204 across the affected clients (+36 specs).

### Follow-up Note
Four pre-existing `BugSplatRateLimitError` throws (`post/crash-post-client.ts:61`, `post/user-feedback.ts:90`, `symbols/symbols-api-client/symbols-api-client.ts:110`, `versions/versions-api-client/versions-api-client.ts:210`) were left untouched to keep the diff minimal; they do not yet pass `parseRetryAfter(response.headers)`.

### Verification
Run on Windows with Node v24.18.0:
- `npm run build` (`build:cjs` + `build:esm`): passed (exit 0)
- `npm run lint`: passed (exit 0)
- Jasmine unit suite (`NODE_OPTIONS='--no-experimental-strip-types'`): **311 specs, 0 failures** (baseline: 275 specs, 0 failures)
- Live smoke test against compiled `dist/cjs/index.js` with native `Response` objects verified empty 429 + `Retry-After: 30`, HTML 502, empty 200 (`application/json`), empty 204, and valid 200 JSON.
```
