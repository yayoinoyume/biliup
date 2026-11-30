**VERDICT: PASS**

```jsonl
{"task_id":"P3-01","round":"r1","verdict":"PASS","sha":"6a2953ac5e2d477f43252515e1b656236e265926","head":"6a2953ac5e2d477f43252515e1b656236e265926","base":"2a23793f3ea6d7121e8c6f007addc471f810fa3f","prev_sha":"98c1eeaf37f6e1a4f37928eb841aeda362ad0e68","tree":"027554a1699acff73309e93547087a95e16d2de7","diff_sha256":"f0fb969f4e673b4254cffcff5fb14a9f073f1f977bb7b418c2faf45d729dade1","inc_diff_sha256":"b1c83913531b5327d52eecabf15bfd70bf635198dfdfa6158a32edc3839ec19f","frozen_cmd_sha256":"7e7df368d1e43d360823394f0610a55558070421f014d28a4259470e4c2ac8ff","command":"npx eslint --max-warnings=0 \"app/lib/relay*.ts\" \"app/ui/relay\" \"app/(app)/relay\" && npx eslint \"app/(app)/layout.tsx\" && npx tsc --noEmit && npm run build && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html","exit_code":0,"duration_sec":25,"expected_matched":true,"route_diff_missing":0,"out_html_count":6,"hygiene_delta":{"keys":0,"tmp_bilistream":0,"processes":0,"git_status":"clean"},"disk_cleaned":true,"unverified_boundaries":["冻结门禁在纯净检出直接跑 exit=2（tsc 缺 .gitignore 生成物），须先 npm ci + npm run prebuild + npx next typegen 才可执行，门禁顺序脆弱","未跑 cargo 侧任何检查（本任务只冻结前端门禁）","63 路由只核路径集合与两条常量逐字节相等，未逐条核 HTTP 方法与后端一致","未做运行时/浏览器/真实接口联调、a11y、视觉回归核验","layout.tsx 保留 1 条 @next/next/no-location-assign-relative-destination warning（该步未加 --max-warnings=0）","npm ci 有 4 个 install scripts 被 allowScripts 拦截（@parcel/watcher、esbuild、lfa-ponyfill、unrs-resolver），本次未受影响，其他场景未核"],"at":"2026-11-25T06:30:30Z"}
```

结论：`6a2953ac5e2d477f43252515e1b656236e265926` 在 WSL2 隔离 detached worktree 内按原样冻结命令执行，exit=0，lint/tsc/build 与 6 个静态页全部达标，63 条受保护路由差集 0/0，判 PASS；唯一需编排者处理的是“门禁在纯净检出不能直接通过”这一顺序缺陷（见未核边界第 1 条）。

---

## 验收报告（P3-01 r1，归档目标 `docs/work/P3-01/release-r1.md`）

### 1. 环境
| 项 | 值 |
|---|---|
| 机器 | WSL2，Ubuntu 26.04 LTS，`LAPTOP-PP66IJ89`，内核 6.18.58.1-microsoft-standard-WSL2 |
| 路径 | `/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>`（本会话隔离 worktree，分支先重命名为 `release/p3-01-r1`，随后 `checkout --detach`） |
| 版本 | node v26.13.1 / npm 12.2.2 / next 16.3.5 / react 19.3.0 / typescript 6.0.3 / eslint 9.39.5 |
| 磁盘 | 验前 `1007G 79G 877G 9%`；清理后 `1007G 79G 877G 9%`，worktree 29M |

### 2. 锚点（验前 / 验后 / 清理后 三次一致）
```
HEAD        6a2953ac5e2d477f43252515e1b656236e265926   ✓
HEAD^1      98c1eeaf37f6e1a4f37928eb841aeda362ad0e68   ✓
HEAD^1^1    2a23793f3ea6d7121e8c6f007addc471f810fa3f   ✓
HEAD^{tree} 027554a1699acff73309e93547087a95e16d2de7   ✓
全量 diff sha256  f0fb969f4e673b4254cffcff5fb14a9f073f1f977bb7b418c2faf45d729dade1  ✓
增量 diff sha256  b1c83913531b5327d52eecabf15bfd70bf635198dfdfa6158a32edc3839ec19f  ✓
文件数 15（1 M + 14 A），无 package*.json / Cargo.* / crates/ / tauri-app/ / next.config.* / tsconfig.json / eslint.config.* / .gitignore 改动（stat=0 行）✓
署名 Author=Committer=111715843+yayoinoyume@users.noreply.github.com  ✓
git diff --check exit=0；git status --porcelain 空  ✓
ls-remote 四分支：master=98370ec7… / feat/relay-integration=2a23793f… / P3-00=eec6c71f… / P3-01=6a2953ac…  ✓
```
15 个文件：`app/(app)/layout.tsx`(M) + `app/(app)/relay/{page,setup,manage,settings,analytics,logs}/page.tsx`、`app/lib/{relay,relay-events,relay-format}.ts`、`app/ui/relay/{AreaCatalogPicker,MaskedSecretInput,PermissionGate,RelayError}.tsx`、`app/ui/relay/relay.module.scss`(A)。

### 3. 冻结命令校验
`printf "%s" "$CMD" | wc -c` → **347**；`sha256sum` → **7e7df368d1e43d360823394f0610a55558070421f014d28a4259470e4c2ac8ff**，与任务书一致。

### 4. 执行与偏差（必须记录）
- **纯净检出首次执行 → exit=2，失败在第 3 步 `tsc --noEmit`**：`TS2307 Cannot find module '*.module.scss'`、`TS2882 './bg-global.css'` 等全项目级报错。根因：`.gitignore:42:/*.ts` 忽略 `next-env.d.ts`（Next 生成物），且 `tsconfig.json` 的 `include` 依赖它。
- 仅生成 `next-env.d.ts` 后再跑 → exit=2，剩 3 条 `TS2307 … builtin-modules`：根因 `.gitignore:64:/app/lib/editor/core/timeline/builtin-modules.ts` 由 `npm run prepare:editor`（即 `prebuild` 钩子）生成。
- 因此按“环境准备”补做两件**只生成 .gitignore 产物、零 tracked 文件改动**的预处理后，原样执行冻结命令：
```bash
timeout 300 npm ci                     # exit 0，609 包，11.75s
timeout 240 npm run prebuild           # exit 0，1s（prepare:editor + prepare:jassub）
timeout 180 npx next typegen           # exit 0，1s（生成 next-env.d.ts + .next/types）
```
- 预处理后 `git status --porcelain` 仅 `?? .work/`（我的临时日志目录，收尾已删），代码路径干净。

### 5. 冻结命令执行结果（两次，均 exit=0）
```
CMD 原样：npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay" && npx eslint "app/(app)/layout.tsx" && npx tsc --noEmit && npm run build && test -f out/relay.html && test -f out/relay/setup.html && test -f out/relay/manage.html && test -f out/relay/settings.html && test -f out/relay/analytics.html && test -f out/relay/logs.html

第 1 次（预热态）：FROZEN_EXIT=0，DURATION_SEC=30
第 2 次（冷态：先 rm -rf out .next，再 npx next typegen）：COLD_FROZEN_EXIT=0，COLD_DURATION_SEC=25
```
逐步结果：
1. `eslint --max-warnings=0`（relay 全量）：无任何输出 → 0 error / 0 warning ✓
2. `eslint app/(app)/layout.tsx`：`451:7 warning @next/next/no-location-assign-relative-destination`，`✖ 1 problem (0 errors, 1 warning)`，该步未加 `--max-warnings=0` → 0 error ✓
3. `tsc --noEmit`：无输出 → 0 error ✓
4. `npm run build`（Next.js 16.3.5 Turbopack）：`✓ Compiled successfully in 5.4s`、`Finished TypeScript in 10.0s`、`✓ Generating static pages (38/38) in 438ms`；路由表含 `○ /relay`、`○ /relay/setup|manage|settings|analytics|logs` ✓
5–9. 6 个 `test -f` 全部通过 ✓

### 6. 专项复核
**① 63 条受保护路由差集 + 两条斜杠常量**
只读脚本（`.work/routecheck.mjs`，已删）解析 `relay.rs` 的 `pub fn router()` 块（排除独立挂载的 `websub_router()`，即 `/v1/relay/websub/youtube` 由 `app.rs:91` 单独 merge，不属受保护集合）与 `app/lib/relay.ts` + `relay-events.ts` 的路径字面量/模板：
```
BE_PROTECTED_ROUTES=63   FE_PATHS=63
MISSING_IN_FRONTEND=0 []   MISSING_IN_BACKEND=0 []
ROUTE_DIFF_TOTAL=0
```
两条常量逐字节核对（`RELAY_NICONICO_SESSION` / `RELAY_YOUTUBE_COOKIES`，与后端同名路由字面量）：
```
NICO_FE_SHA    = b6a3459722adfdf33dd37d7311ed4a38c16dd0496d9971969d0c1c6745b04470
NICO_BE_SHA    = b6a3459722adfdf33dd37d7311ed4a38c16dd0496d9971969d0c1c6745b04470   EXACT=true
YOUTUBE_FE_SHA = 31eea8819e037226bff4b98fc185f7a3035762e8e74c3381b69f46e21e766663
YOUTUBE_BE_SHA = 31eea8819e037226bff4b98fc185f7a3035762e8e74c3381b69f46e21e766663   EXACT=true
```

**② 静态导出产物**
```
out/relay.html 35366 | out/relay/setup.html 35871 | out/relay/manage.html 35918
out/relay/settings.html 35922 | out/relay/analytics.html 35923 | out/relay/logs.html 35914   （均 > 0）
find out -type d -name "[[]*[]]" → 空（无 [id] 动态路由目录）
```

**③ 卫生**
```
~/.config/bilistream/keys 文件数：验前 55 → 验后 55 → 终态 55（delta 0）
/tmp/bilistream-* 数量：验前 2176 → 验后 2176 → 终态 2176（delta 0）
next-server / next build / next typegen 进程：0（现存 7 个 node 均为 lody/pi/ryugi 常驻，etime 远超本次执行）
git status --porcelain：空
```

### 7. 清理
`rm -rf node_modules(869M) .next(176M) out(18M) next-env.d.ts public/jassub public/editor-workers app/lib/editor/core/timeline/builtin-modules.ts resources/editor/export-runtime.js .work`；worktree 29M，`df -h .` → `1007G 79G 877G 9%`；清理后 HEAD 与三处 diff 哈希不变，`git status` 空。

### 8. 未核边界
1. 冻结门禁在纯净检出**不能**直接通过（需 `npm run prebuild` + `npx next typegen`）；建议编排者把预处理冻结进门禁，否则下一个验证者必得 exit=2。
2. 未跑 cargo/后端侧任何检查（任务书只冻结前端门禁）。
3. 63 路由只核路径集合与两条常量，未逐条核 HTTP 方法与后端一致。
4. 未做运行时/浏览器/真实接口联调、a11y、视觉回归；`out/` 只核存在与非空。
5. `layout.tsx` 保留 1 条 eslint warning，该步无 `--max-warnings=0`，故不阻塞，是否可接受未裁决。
6. `npm ci` 有 4 个 install scripts 被 allowScripts 拦截（@parcel/watcher、esbuild、lfa-ponyfill、unrs-resolver），本次 lint/tsc/build 未受影响，其他场景未核。
7. 本仓库为 `bare.git` + worktree 结构，无主工作树 `docs/work/` 路径，故**未**写 `verdict.jsonl` 文件，由编排者按本条会话回复归档。

跳过项：未做运行时功能验证与后端交叉验证；风险是“门禁顺序脆弱”会让后续复验直接判失败，需编排者决定是否补冻结预处理步骤。
