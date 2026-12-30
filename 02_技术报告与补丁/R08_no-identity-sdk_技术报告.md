# ComputeDown 第八轮技术报告（Round 8）

> **High Compute, Low Stars, Real Impact.**

- **日期**：2026-12-30
- **选定目标**：[`linhoangce/no-identity-sdk`](https://github.com/linhoangce/no-identity-sdk)（7★，Apache-2.0，个人仓库 `User` / `linhoangce`，TypeScript，让 AI 智能体在不接触用户身份证/护照号的前提下完成机票酒店预订的隐私 SDK）
- **目标问题**：[Issue #17 — *Give each service configuration error its own message*](https://github.com/linhoangce/no-identity-sdk/issues/17)（`OPEN`，`good first issue`，0 竞争 PR）
  - 现象：`createBookingService` 对约 10 种不同的配置错误全部抛出同一句 `invalid service configuration`，接入方无法判断到底是哪个参数配错了。
- **外部贡献友好度**：已预先校验 `pull_request_creation_policy: "all"`、个人 `User` 仓库（零组织级 OAuth 限制）、0 open PR；CI 覆盖 `ubuntu`/`windows`/`macos` 与 Node 22/24/26。
- **本地分支与提交**：`fix/specific-service-config-errors`（基于 `main` 提交 `51bdd89`），提交 `38bb739d4b059eff2250a181eb6a100a1f26d217`（`38bb739`，提交信息 `Give each createBookingService configuration error its own message` / `Fixes #17.`）
- **状态**：**已提交（待维护者审核）**（[PR #42](https://github.com/linhoangce/no-identity-sdk/pull/42)）
- **本地产出**：补丁 [`R08_no-identity-sdk_issue17.patch`](./R08_no-identity-sdk_issue17.patch)（7,615 bytes，UTF-8 无 BOM，LF 换行）· 小白指南 [`R08_no-identity-sdk_小白指南.html`](../03_小白可读报告/R08_no-identity-sdk_小白指南.html)

---

## 一、问题背景与根因分析

### 1.1 修复前实现（`packages/booking-provider/src/index.ts:70-77`，基于 `51bdd89`）

```ts
if ((c.presentation === undefined) === (c.readerAuthSigner === undefined) || (c.presentation !== undefined && (!Array.isArray(c.presentation) || c.presentation.length === 0 || new Set(c.presentation.map(a => a.protocol)).size !== c.presentation.length))) throw new Error("invalid service configuration");
const presentation = c.presentation ? [...c.presentation] : [createAnnexCAdapter({ readerAuthSigner: c.readerAuthSigner! })];
if (c.environment !== "test" && presentation.some(adapter => adapter.testOnly)) throw new Error("invalid service configuration");
const origin = new URL(c.origin);
const localTestOrigin = c.environment === "test" && origin.protocol === "http:" && origin.hostname === "localhost";
if (origin.origin !== c.origin || c.serviceId !== c.origin || (origin.protocol !== "https:" && !localTestOrigin) || !c.serviceName.length || c.serviceName.length > 120 || ![c.shareTtlSeconds, c.continuationTtlSeconds].every(n => Number.isSafeInteger(n) && n > 0)) throw new Error("invalid service configuration");
```

3 条高度压缩的复合条件把 **10 种截然不同的配置错误**全部折叠成同一句 `"invalid service configuration"`，既不指明出错字段名，也不说明合法约束。

### 1.2 兼容性约束

全库检索确认共有 4 处既有测试匹配前缀（`packages/booking-provider/test/adapters.test.ts:81,95` 与 `packages/booking-provider/test/openid4vp.test.ts:238,239`），均使用 `.toThrow("invalid service configuration")`。因此新消息全部保留 `"invalid service configuration: "` 前缀，且完全不改变任何接受/拒绝语义。

---

## 二、修复方案：10 项配置校验错误消息拆分

在 `packages/booking-provider/src/index.ts` 的 `createBookingService` 中，逐条拆分为独立校验并指明具体字段与要求：

| # | 触发条件 | 新错误消息 |
|---|---|---|
| 1 | `presentation` 与 `readerAuthSigner` 同时缺失或同时传入 | `invalid service configuration: set exactly one of presentation or readerAuthSigner` |
| 2 | `presentation` 非数组或为空数组 | `invalid service configuration: presentation must be a non-empty array` |
| 3 | `presentation` 中存在重复 `protocol` | `invalid service configuration: presentation protocols must be unique` |
| 4 | 非 `"test"` 环境传入含 `testOnly` 的适配器 | `invalid service configuration: a testOnly presentation adapter needs environment "test"` |
| 5 | `origin` 协议非 `https:`（且非测试环境 `http://localhost`） | `invalid service configuration: origin must be an https:// origin (or http://localhost in environment "test")` |
| 6 | `origin` 含路径、尾斜杠、查询串或片段（`origin.origin !== c.origin`） | `invalid service configuration: origin must be an https:// origin with no path` |
| 7 | `serviceId !== origin` | `invalid service configuration: serviceId must equal origin` |
| 8 | `serviceName` 为空或超过 120 字符 | `invalid service configuration: serviceName must be between 1 and 120 characters` |
| 9 | `shareTtlSeconds` 非正安全整数 | `invalid service configuration: shareTtlSeconds must be a positive safe integer` |
| 10 | `continuationTtlSeconds` 非正安全整数 | `invalid service configuration: continuationTtlSeconds must be a positive safe integer` |

### 2.1 新增测试

在 `packages/booking-provider/test/adapters.test.ts` 新增 `names the failing setting in each service configuration error`，覆盖全部 **10 条消息 / 21 组非法配置组合**（包括缺失/双传、空数组与非数组、重复协议、非测试环境 `testOnly`、非 `https` / `127.0.0.1`、带路径与尾斜杠、`serviceId !== origin`、空名称与 121 字符、TTL 为 `0` / 负数 / 小数 / `NaN` / `Infinity`）。

### 2.2 变更规模与补丁校验

- **Diff 统计**：**`2 files changed, 61 insertions(+), 3 deletions(-)`**
  - `packages/booking-provider/src/index.ts`：+30 / -3 行
  - `packages/booking-provider/test/adapters.test.ts`：+31 行
- **补丁一致性**：`R08_no-identity-sdk_issue17.patch` 与 `git diff main HEAD` **逐字节一致**（`7615` bytes，`byte_equal=true`，`hasBom=false`，`hasCr=false`）；`git apply --reverse --check` 退出码 `0`。

---

## 三、验证结果（对齐 `.github/workflows/ci.yml` 全套 6 步）

环境：Windows 11，Node.js `v24.18.0`，`pnpm`（`pnpm install --frozen-lockfile`，312 包）。

| 检查项 | 命令 | 结果 |
|---|---|---|
| 构建 | `pnpm build` | 退出码 **`0`**（7 个工作区项目全部构建通过） |
| 类型检查 | `pnpm typecheck` | 退出码 **`0`**（含 `examples/demo`） |
| 全量测试 | `pnpm test` | 退出码 **`0`**，**`14 test files / 305 tests passed`**（`protocol` 2、`mdoc-verifier` 36、`agent` 42、`mdoc-request` 79、`booking-provider` **146**） |
| 示例脚本 | `pnpm example` | 退出码 **`0`**（`Synthetic booking completed (B43776A72A); no identity values reached the agent.`） |
| 打包消费测试 | `pnpm test:packages` | 退出码 **`0`**（5 个 `.tgz` 打包安装跑通双预订，`no identity values reached the agent.`） |
| 端到端演示 | `pnpm demo:e2e` | 退出码 **`0`**（命令行与 Web 演示双端完成真实 HTTP 预订，无身份字段泄漏至智能体） |

---

## 四、PR 提交记录

- **PR 链接**：[PR #42](https://github.com/linhoangce/no-identity-sdk/pull/42)
- **目标仓库**：`linhoangce/no-identity-sdk`
- **基准分支**：`main`（`51bdd89`）
- **来源分支**：`ChenDianPeter-1:fix/specific-service-config-errors`（`38bb739`）
- **PR 标题**：`Give each service configuration error its own message`
- **状态**：已提交，待维护者审核。
