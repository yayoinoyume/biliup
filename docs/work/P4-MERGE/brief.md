# P4-MERGE 运维变更单：将已放行的 P4-01 快进合入 feat/relay-integration

## 1. 变更概述与用户批准记录
- **任务号**：`P4-MERGE`
- **操作类型**：纯 Git 快进合并（`--ff-only`）并常规推送（不改任何业务代码、不产生新 commit、不部署重启服务）
- **用户批准记录**：
  - 批准时间：`2026-11-25T13:59:04Z`
  - 用户指令：用户针对编排者提供的合并方案明确回复「按照你推荐的来」，批准推荐方案 A：仅将已通过独立审查（`NO_BLOCK`）与独立放行（`PASS`，裁决已归档 `docs/work/P4-01/verdict.jsonl`）的 `task/phase4/P4-01` 快进合入个人仓库 `yayoinoyume/biliup` 的 `feat/relay-integration`；保留 `master` 不动，不触碰上游仓库。

## 2. 精确目标与双锚点（变更前必须逐项核验，任一项不符立即中止）
- **目标仓库**：`yayoinoyume/biliup`（仅操作 `origin`，严禁触碰上游仓库）
- **变更前期望远端锚点**：
  - `refs/heads/master` = `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`（受保护，**严禁改动**）
  - `refs/heads/feat/relay-integration` = `bc285ad5efcc4663160871277dec4c523d7f6698`（变更前基线 / 精确回滚点）
  - `refs/heads/task/phase4/P4-01` = `3feace0996f5a3b633aef435e86bfeec0147d1f9`（已放行 PASS 目标提交）
- **目标提交结构锚点**：
  - `git rev-parse 3feace0996f5a3b633aef435e86bfeec0147d1f9^1` == `bc285ad5efcc4663160871277dec4c523d7f6698`
  - `git rev-parse 3feace0996f5a3b633aef435e86bfeec0147d1f9^{tree}` == `5eb21f81395f6d0fabd9cdca2a29094c7be29521`

## 3. 备份方案与回滚方案
- **备份方案（动手前必执行并确认存在）**：
  1. 执行变更前，先用 `git ls-remote origin refs/heads/master refs/heads/feat/relay-integration refs/heads/task/phase4/P4-01` 留存变更前三分支精确 SHA 快照；
  2. 在当前工作树本地创建只读备份分支（或备份 ref）：`git branch backup/pre-p4-merge bc285ad5efcc4663160871277dec4c523d7f6698`（仅本地留证，**不推送到远端**），并用 `git rev-parse --verify backup/pre-p4-merge` 确认存在；
  3. 同时因只执行非强制快进推送且不删分支，旧基线 `bc285ad5efcc4663160871277dec4c523d7f6698` 永久保留在 `feat/relay-integration` 历史链 `HEAD^1` 中。
- **回滚方案（仅在故障或后续用户明确批准回滚时使用，本次严禁自行执行 force push）**：
  1. 无破坏性回滚（推荐）：在 `feat/relay-integration` 上执行 `git revert --no-edit 3feace0996f5a3b633aef435e86bfeec0147d1f9` 并常规推送；
  2. 锚点回退（需用户另行明确批准 force-with-lease）：`git push --force-with-lease=refs/heads/feat/relay-integration:3feace0996f5a3b633aef435e86bfeec0147d1f9 origin bc285ad5efcc4663160871277dec4c523d7f6698:refs/heads/feat/relay-integration`。

## 4. 精确执行步骤（全部网络/git 命令必须加 timeout）
1. **环境与远端校验**：
   - 检查 `git remote -v` 确认 `origin` 指向 `yayoinoyume/biliup`；检查 `git status --porcelain` 为空。
   - 执行 `timeout 30 git fetch origin master feat/relay-integration task/phase4/P4-01` 与 `timeout 30 git ls-remote origin refs/heads/master refs/heads/feat/relay-integration refs/heads/task/phase4/P4-01`，逐字比对上述全部锚点（含 `^1` 与 `^{tree}`）。任一项不一致立即中止汇报。
2. **创建并确认本地备份点**：
   - `git branch -f backup/pre-p4-merge bc285ad5efcc4663160871277dec4c523d7f6698`（若不存在直接 `git branch backup/pre-p4-merge ...`），核验 `git rev-parse --verify backup/pre-p4-merge` 输出 `bc285ad5efcc4663160871277dec4c523d7f6698`。
3. **纯快进合并（严禁产生 merge commit）**：
   - `git checkout -B feat/relay-integration origin/feat/relay-integration`（确保起点为 `bc285ad5efcc4663160871277dec4c523d7f6698`）
   - `git merge --ff-only 3feace0996f5a3b633aef435e86bfeec0147d1f9`
   - 核验 `git rev-parse HEAD` == `3feace0996f5a3b633aef435e86bfeec0147d1f9` 且 `git rev-parse HEAD^{tree}` == `5eb21f81395f6d0fabd9cdca2a29094c7be29521` 且 `git status --porcelain` 为空。
4. **常规非强制推送**：
   - `timeout 30 git push origin feat/relay-integration`（**严禁使用 `--force` / `--force-with-lease`，严禁推送其它分支或标签**）。
5. **变更后远端验证**：
   - 执行 `timeout 30 git ls-remote origin refs/heads/master refs/heads/feat/relay-integration refs/heads/task/phase4/P4-01`，确认：
     - `refs/heads/master` == `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`（未变动）
     - `refs/heads/feat/relay-integration` == `3feace0996f5a3b633aef435e86bfeec0147d1f9`（已快进）
     - `refs/heads/task/phase4/P4-01` == `3feace0996f5a3b633aef435e86bfeec0147d1f9`（未删未动）

## 5. 硬红线与汇报要求
- **严禁**修改任何代码/配置/文档文件、产生新提交、触碰 `master`、删除任何分支、推送标签、使用 `--force`、触碰上游仓库。
- 本任务为纯 Git 分支快进，不涉及服务启动或重启，**无需**注册 `lody_automation` 健康监控。
- **不直接写主项目根工作树**；请把完整的运维执行报告（结论、每步命令与关键输出、变更前后远端三分支 SHA 对照表、备份点与回滚点）直接返回在最终回复中，由编排者统一归档至 `docs/work/P4-MERGE/ops.md`。
