# ACC-06 放行任务书

- 目标提交：09e6061d21b67741b783f9ab4060c2ea35eece95
- BASE：4529a28b37bc569e12300c02a702cbd8ac67c630
- tree：c7cf43fb3f3d05f9f9a85d2d9f09db03d2a6aa1b
- diff SHA256：91593c86315fa07efacb090386ecda9611472af78ebdb9ea1e213e107967a499（审查者复算）
- 审查：NO_BLOCK（P0=0/P1=0/P2=5，仅供参考）
- 职责：干净 detached HEAD 原样跑冻结命令，输出 PASS/FAIL/INCONCLUSIVE；不改代码、不修 P2。

## 环境

Omarchy；node v26 / npm 11；新 worktree 无 node_modules，先 npm ci（需网络）。
git fetch origin && git checkout --detach 09e6061d21b67741b783f9ab4060c2ea35eece95。

## 冻结命令（120 字节，SHA256=f97fa5719bad5e298a2aea20ed95fdfcbc85b9739cea4f92c0cbbb419cee14ab）

npm ci && npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay.ts" "app/(app)/relay/settings"

原样执行；外层 timeout 900。

## 锚点

1. HEAD=09e6061…；tree=c7cf43f…；diff(4529a28..HEAD)=91593c86…。
2. 改动恰好 4 文件：app/lib/relay.ts、app/(app)/relay/settings/BiliAccountPanel.tsx、app/(app)/relay/settings/config-expected.ts、app/(app)/relay/settings/page.tsx。
3. 无 package.json/package-lock.json 变更；工作树空；git diff --check exit 0；署名 noreply。
4. 远端 origin/task/acc/ACC-06=09e6061、origin/feat/relay-integration=4529a28、origin/master=98370ec。
5. 结果：build 38 静态页、6 个 relay HTML（relay/analytics/logs/manage/settings/setup）；tsc 0；eslint 0。

## 判定

PASS 仅当冻结命令 exit=0、6 个 HTML 存在、tsc/eslint 无输出、锚点全一致。
输出 verdict JSONL：
{"task_id":"ACC-06","round":"r1","verdict":"PASS","sha":"09e6061…","base":"4529a28…","tree":"c7cf43f…","diff_sha256":"91593c86…","fe_cmd_sha256":"f97fa571…","exit":0,"pages":38,"at":"<ISO>"}
报告含环境、完整原始输出、退出码、耗时、锚点表。