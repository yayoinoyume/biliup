# P3-01 建造者返工任务书（r2：修复独立审查 BLOCK 的 2 条路径错误 + 顺清 5 条低成本 P2）

`P3-01` 在独立只读审查（`P3-01-reviewer-r1`）中触发了第 1 次 **`VERDICT: BLOCK`**（P0=0 / P1=2 / P2=8）。请在本会话原工作树（`task/phase3/P3-01`，起点严格保持 `HEAD == 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68`）直接**新增 1 个修复提交**，完成以下精准修复并重新自测推送。

## 0. Git 与范围硬约束
1. **基于 `HEAD == 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68` 新增线性提交**：**严禁** `git commit --amend`、**严禁** `rebase`、**严禁** `git push --force`。推送仅限 `timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-01`。
2. **禁止触碰其他分支**：`master`（`98370ec7cdfbc12003f945f3d529b3e173b1f9e2`）、`feat/relay-integration`（`2a23793f3ea6d7121e8c6f007addc471f810fa3f`）、`task/phase3/P3-00`（`eec6c71fd97639a8e9c5e31dd41300d30771a633`）均保持原样不动。
3. **白名单严格不变**（仅限原 15 个白名单文件，零改动 `package.json`/`package-lock.json`/`Cargo.toml`/`Cargo.lock`/`crates/**`/`.gitignore`——`.gitignore` 放行已安排至 P3-05 统一处理）。
4. **Git 署名规范**：Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`（提交后用 `git log -1 --format=fuller` 核验）。

## 1. 必修阻断项（P1-1 / P1-2）
1. **P1-1 (`app/lib/relay.ts:1051` 及注释 `:1414,1422`)**：
   - 你把后端路由写成了连字符形式（`niconico-session`），但请直接读取本仓库 `crates/biliup-cli/src/server/api/relay.rs:131,135` 与 `permissions.rs:485,505` 原文（可用 `od -c` 逐字节确认，避免任何视觉混淆），后端实际是**斜杠分段形式**！请改为与 `relay.rs:131,135` 逐字节完全一致的路径字面量，并同步更新对应注释。
2. **P1-2 (`app/lib/relay.ts:1053` 及注释 `:1499,1507,1520`)**：
   - 同类错误：你把后端路由写成了连字符形式（`youtube-cookies`），但请直接读取本仓库 `crates/biliup-cli/src/server/api/relay.rs:167` 与 `permissions.rs:543` 原文，后端实际是**斜杠分段形式**！请改为与 `relay.rs:167` 逐字节完全一致的路径字面量，并同步更新对应注释。
3. **强制自动化逐条核验**：改完后写一条临时只读脚本（不要入库）提取 `crates/biliup-cli/src/server/api/relay.rs` 中全部 63 条受保护路由（排除 `websub`）与 `app/lib/relay.ts` + `app/lib/relay-events.ts` 构造的全部路径做集合差比对，确保 **0 缺失、0 拼写差异**，并把比对输出贴进施工报告！

## 2. 顺手清掉 5 条低成本高价值 P2（全部在同一白名单内）
1. **P2-1 (`app/lib/relay.ts:100-102`)**：过滤掉 `api-streamer.ts` 对空 body 产生的泛化英文 `"HTTP 409"` / `"HTTP 500"`（例如 `const shared = /^HTTP \d{3}$/.test(msg) ? null : msg`），让 `describeHttpStatus` 的中文兜底文案真正生效！
2. **P2-2 (`app/lib/relay.ts:239`)**：`RelayTwStatus` 不要 `extends RelayYtStatus`，独立定义去掉后端 `state.rs:157-173` 中不存在的 `topic` 字段。
3. **P2-3 (`app/lib/relay.ts:1057`)**：修正 `/health` 注释，后端 `permissions.rs:456-486` 要求 `RelayView`（不是“无需权限”）。
4. **P2-6 (`app/(app)/layout.tsx`)**：在「直播转播」组的 `/relay` 项补充 `activeOn: ["/relay/setup"]`，确保进入首次向导页时侧栏高亮「转播总览」。
5. **P2-8 (`app/lib/relay.ts:1364,1453` 及全文件核查)**：将 `URLSearchParams.size` 替换为 `const qs = search.toString(); const suffix = qs ? ("?" + qs) : ""`（兼容旧 WebKitGTK / Tauri 环境，避免静默丢参）。

## 3. 更新后的 Phase 3 前端冻结验收命令（已据基线 84 既有 lint 错裁决更新）
- **冻结验收命令（347 字节，SHA256 `7e7df368d1e43d360823394f0610a55558070421f014d28a4259470e4c2ac8ff`）**：
```bash
npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && npx eslint "app/(app)/layout.tsx" && npx tsc --noEmit && npm run build && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html
```
- 必跑自测：
  1. 校验命令长度 347 字节与 SHA256 `7e7df368d1e43d360823394f0610a55558070421f014d28a4259470e4c2ac8ff`，外层 `timeout 300` 完整跑通（**exit=0**，确保全部新增 relay 文件 0 error / 0 warning、`layout.tsx` 0 error、`tsc --noEmit` 0 error、`npm run build` 导出全部 6 个 HTML）；
  2. 跑 63 条路由集合自动化差集比对（0 差异）；
  3. 核验 `git status --porcelain` 空、`git diff --check 2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD` exit=0、`git log -1 --format=fuller` noreply 署名合规；
  4. 推送 `timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-01`，并用 `git ls-remote` 核对四分支。

## 4. 汇报要求
最终回复直接输出 r2 施工报告（归档至 `docs/work/P3-01/report-r2.md`），必含：新 `HEAD`、`HEAD^1`（须为 `98c1eeaf37f6e1a4f37928eb841aeda362ad0e68`）、`HEAD^{tree}`、全量 `myers diff 2a23793f3ea6d7121e8c6f007addc471f810fa3f..HEAD` 与增量 `myers diff 98c1eeaf37f6e1a4f37928eb841aeda362ad0e68..HEAD` 的 sha256、文件清单、63 条路由集合自动化比对结果、冻结验收命令实测输出与耗时、P1-1/P1-2 与 5 条 P2 逐条文件:行号对照。
