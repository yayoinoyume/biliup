# P3-03 独立只读复审任务书（r2：核验 r1 BLOCK 唯一 P1-1 + 6 组 P2 清零且零回归）

你是独立只读审查者（**严禁**修改任何仓库文件，**严禁**提交/推送，**严禁**安装依赖或跑重型构建；最终回复正文第一行必须是 `VERDICT: NO_BLOCK` 或 `VERDICT: BLOCK`，由编排者归档至 `docs/work/P3-03/review-r2.md`）。

## 0. 审前/审后双锚点与合规硬核验（myers 口径）
1. 进入仓库后执行 `git fetch origin task/phase3/P3-03 && git checkout --detach a79bb0c9db8cfa4b9462d044a489dd4d1124bece`；审前与审后各核验一次以下指纹，必须严格一致：
   - `HEAD == a79bb0c9db8cfa4b9462d044a489dd4d1124bece`
   - `HEAD^1 == 588a752c66c36026225e6c7204d8c8f98a5172db`；`HEAD~2 == 6a2953ac5e2d477f43252515e1b656236e265926`（共 2 提交，直连已放行 P3-01 底座，无 rebase/force）
   - `git rev-parse HEAD^{tree} == c4b3163a280b8ba1445db1f7fed990bf4fe75875`
   - 总 diff：`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..a79bb0c9db8cfa4b9462d044a489dd4d1124bece | sha256sum == 6828e3aa147e5e2e46072cef921262115b4fa5dd2fb9264c9bef5e3c1a719543`
   - r2 增量 diff：`git -c diff.algorithm=myers diff 588a752c66c36026225e6c7204d8c8f98a5172db..a79bb0c9db8cfa4b9462d044a489dd4d1124bece | sha256sum == 733d98cc984fbaac801c4aa6986e4d53747ec58e7d765bc22fbc7299a27473a4`
   - `git status --porcelain` 空；`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..a79bb0c9db8cfa4b9462d044a489dd4d1124bece` exit=0
2. 白名单与零越界核验：
   - `git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..a79bb0c9db8cfa4b9462d044a489dd4d1124bece` 仍仅包含原 10 个白名单文件（100% 位于 `app/(app)/relay/manage/**`）；
   - r2 增量文件（`app/(app)/relay/manage/AreasPanel.tsx,app/(app)/relay/manage/ChannelsPanel.tsx,app/(app)/relay/manage/CropModal.tsx,app/(app)/relay/manage/CropPanel.tsx,app/(app)/relay/manage/HlsCacheEditor.tsx,app/(app)/relay/manage/YoutubeResolver.tsx`）零改动任何共享底座、依赖或其他页卡文件。
3. Git 署名与远端分支核验：
   - r2 提交 Author 与 Committer 邮箱均为 `111715843+yayoinoyume@users.noreply.github.com`；
   - `git ls-remote --heads origin master feat/relay-integration task/phase3/P3-01 task/phase3/P3-03` 确认 `master=98370ec7cdfbc12003f945f3d529b3e173b1f9e2`、`feat/relay-integration=2a23793f3ea6d7121e8c6f007addc471f810fa3f`、`task/phase3/P3-01=6a2953ac5e2d477f43252515e1b656236e265926`、`task/phase3/P3-03=a79bb0c9db8cfa4b9462d044a489dd4d1124bece`。

## 1. r2 必核清单（逐行对照源码实证）
1. **[P1-1 清零验证] `CropPanel.tsx` + `HlsCacheEditor.tsx` HLS 跨平台草稿重置**：
   - 确认 `<HlsCacheEditor key={platform} platform={platform} />` 切换平台时组件整体重挂、`draft` 彻底清零，绝不会把上一平台的开关/延迟写到新平台；
   - 核查加载态（`loaded = data !== undefined`）：SWR 未加载完成前是否禁用保存/不冒充假默认值；输入小数、空值、0、>60 时是否给明确校验提示且拦截非法提交（严格校验整数 `1..=60`）。
2. **[6 组高价值 P2 清零与防回归核验]**：
   - **空名拦截（`ChannelsPanel.tsx` / `AreasPanel.tsx`）**：纯空格名称被 `trim()` 拦截并给表单错误，绝不发出空名 POST/PUT；
   - **Viewer 权限严格对齐（`CropModal.tsx`）**：无 `relay.control` 不渲染抓帧按钮；无 `canEdit` 不渲染本地静帧选择与保存按钮；
   - **YouTube 名称推断（`YoutubeResolver.tsx`）**：`@handle/videos`、`@handle/streams`、`/c/demo/videos`、`/channel/UC...`、`/watch?v=...` 各种路径准确提取或留空不回填 UC ID；
   - **本地静帧校验（`CropModal.tsx`）**：非 `image/*` 或 > 10 MiB 拦截并给 Banner 提示，不进 `FileReader`；修改开关/坐标时重置 `saved=false`；`onPointerCancel` 不复用 `endDrag` 误落选框；
   - **其余细节**：`AreasPanel.tsx` 选目录仅在名称为空时回填且改 ID 清 `picked`；`ChannelsPanel.tsx` 编辑保留原 `channel.platforms` 未知平台键不静默丢弃。
3. **[红线复核]**：全部 10 文件保持 `'use client'`、零 Semi `Modal/SideSheet` 直引、零裸 `fetch`、零 `any` / `@ts-ignore` / `eslint-disable`、零动态路由、零权限回归。

## 2. 裁决标准
- 若 P1-1 彻底清零、r2 增量未引入任何新的 P0/P1 回归、全部双锚点/白名单/红线通过 → 输出 `VERDICT: NO_BLOCK`；
- 否则输出 `VERDICT: BLOCK` 并给出精确 `文件:行号`、因果推演与最小修复方案。
