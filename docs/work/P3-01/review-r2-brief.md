# P3-01 独立只读审查任务书（r2：2 处 P1 路径修复 + 5 条 P2 清债复审）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-01/review-r2.md`）。

## 0. 审前/审后双锚点与合规硬核验（统一 myers 口径）
1. 进入仓库后执行 `git fetch origin && git checkout --detach 6a2953ac5e2d477f43252515e1b656236e265926`；审前与审后各核验一次以下全部指纹，必须严格一致：
   - `HEAD == 6a2953ac5e2d477f43252515e1b656236e265926`
   - `HEAD^1 == 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68`（r1 提交原样保留，线性推进，无 amend/rebase/force）
   - `HEAD^1^1 == 2a23793f3ea6d7121e8c6f007addc471f810fa3f`
   - `git rev-parse HEAD^{tree} == 027554a1699acff73309e93547087a95e16d2de7`
   - 全量 diff：`git -c diff.algorithm=myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..6a2953ac5e2d477f43252515e1b656236e265926 | sha256sum == f0fb969f4e673b4254cffcff5fb14a9f073f1f977bb7b418c2faf45d729dade1`
   - 增量 diff：`git -c diff.algorithm=myers diff 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68..6a2953ac5e2d477f43252515e1b656236e265926 | sha256sum == b1c83913531b5327d52eecabf15bfd70bf635198dfdfa6158a32edc3839ec19f`
   - `git status --porcelain` 空；`git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..6a2953ac5e2d477f43252515e1b656236e265926` exit=0
2. 白名单与零依赖核验：全量恰 15 文件（增量恰 2 文件：`app/lib/relay.ts`、`app/(app)/layout.tsx`），零改动 `package.json`/`package-lock.json`/`Cargo.*`/`crates/**`/`.gitignore`/`next.config.*`/`tsconfig.json`/`eslint.config.*`。
3. Git 署名：Author 与 Committer 均为 `111715843+yayoinoyume@users.noreply.github.com`。
4. 远端分支：`master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-00=eec6c71fd97639a8e9c5e31dd41300d30771a633`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`。

## 1. r2 复审重点清单（必给逐字节/文件:行号实证）
1. **P1-1 & P1-2 逐字节复核（最高优先级）**：
   - 使用 `od -c` 或等价字节检查，独立验证 `app/lib/relay.ts` 的 `RELAY_NICONICO_SESSION` 与 `RELAY_YOUTUBE_COOKIES` 常量是否与 `crates/biliup-cli/src/server/api/relay.rs:131,135,167` 及 `permissions.rs:485,505,543` 逐字节完全一致（真斜杠分段，零拼写差错）；
   - 独立跑一次只读脚本将 `relay.rs` 63 条受保护路由与 `relay.ts` + `relay-events.ts` 路径集合做全量差集比对，确认 **0 缺失、0 错拼**；同步检查 5 处注释是否已更新。
2. **5 条 P2 清债核查**：
   - `P2-1`：`GENERIC_HTTP_MESSAGE` 过滤是否让 409/500 等空 body 正确落到 `describeHttpStatus` 中文兜底，且不误伤后端有意义的自定义英文错误；
   - `P2-2`：`RelayTwStatus` 独立接口是否与 `state.rs:157-173` 对齐、确实移除 `topic`；
   - `P2-3`：`/health` 注释是否已修正为 `RelayView`；
   - `P2-6`：`app/(app)/layout.tsx` `/relay` 项 `activeOn: ["/relay/setup"]` 是否生效且不影响 `EXTRA_PAGE_PERMS` 对 `/relay/setup` 的 `relay.config` 权限守卫；
   - `P2-8`：全文件确认已无 `URLSearchParams.size`，改用 `search.toString()` 兼容旧 WebKitGTK。

## 2. 输出要求
- 首行必须精确输出 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，附双锚点核验表、P1/P2 逐条实证与给放行者的复核提示。
