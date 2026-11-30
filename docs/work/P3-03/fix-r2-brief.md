# P3-03 修复任务书（r2：清零 r1 审查唯一 P1 及高价值 P2）

独立只读审查者（`P3-03-reviewer-r1`）对 `588a752c66c36026225e6c7204d8c8f98a5172db` 给出 `VERDICT: BLOCK`（**P0=0，仅 P1=1**）。请在**当前 `task/phase3/P3-03` 分支**上直接追加一个干净的修复提交（**严禁** `--force`、**严禁** `rebase/amend` 改写已推送历史，确保新提交 `HEAD^1 == 588a752c66c36026225e6c7204d8c8f98a5172db`），全部改动继续严格限制在 `app/(app)/relay/manage/**` 原 10 文件白名单内（零改动共享底座、依赖或其他页卡文件）。

## 1. 必须修复（P1-1）
1. **[P1-1] HLS 时移缓存草稿跨平台不重置，保存会把上一平台配置误写到新平台**
   - 位置：`app/(app)/relay/manage/CropPanel.tsx:132` 与 `HlsCacheEditor.tsx:27-34`。
   - 最小修法：在 `CropPanel.tsx:132` 给 `<HlsCacheEditor key={platform} platform={platform} />` 加上 `key={platform}`（并确保 `HlsCacheEditor` 切换平台时草稿状态完全重置为新平台的服务端值，绝不残留上一平台未保存草稿）。

## 2. 顺手一起修复的高价值 P2（零越界，每项极简）
1. **空名判空拦截（`ChannelsPanel.tsx` / `AreasPanel.tsx`）**：提交前对 `name.trim()` 显式判空，拦截纯空格名称（避免空名直接落盘后端）。
2. **Viewer 不渲染抓帧按钮（`CropModal.tsx:290-303`）**：对无 `relay.control` 权限的用户改为不渲染「抓取当前画面」按钮（`canCapture ? <Button ... /> : null`），而非渲染 disabled 按钮；本地静帧选择在无 `canEdit` 时明确仅对可编辑者渲染或标为只读预览。
3. **YouTube 名称推断修正（`YoutubeResolver.tsx:13-23`）**：粘贴 `@handle/videos`、`@handle/streams` 等路径时去掉末段 `videos/featured/streams/shorts/about` 取前段 handle；遇到 `/channel/UC...` 不把 UC ID 回填为名称。
4. **本地静帧校验（`CropModal.tsx:137-151`）**：在 `FileReader` 前校验 `file.type.startsWith("image/")` 且文件大小 ≤ 10 MiB，超限或非图片给出清晰 Banner 错误提示。
5. **加载态禁假值与防误提交（`HlsCacheEditor.tsx` / `CropPanel.tsx` / `CropModal.tsx`）**：SWR 尚未加载完成（`isLoading` / `!data`）时不要用假默认值冒充已加载，且禁用保存按钮直到真实数据返回；`HlsCacheEditor` 延迟输入遇到小数/空值/超出 `1..60` 给出明确校验提示而非静默取整或吞掉；`CropModal` 修改开关或坐标时重置 `saved=false`。
6. **细节顺手修正**：`AreasPanel.tsx` 的 `AreaCatalogPicker` 仅在名称为空时回填名称且手动改 ID 时同步清空 `picked`；`CropModal.tsx` 的 `onPointerCancel` 不复用 `endDrag` 落点；`ChannelsPanel.tsx` 编辑频道时保留原 `channel.platforms` 中未知平台键避免静默丢弃。

## 3. 自检、提交与汇报要求
1. 重跑**同一条 310 字节冻结验收命令**（SHA256 `78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d`，外层 `timeout 300`），必须 **exit=0**，零 error、零 warning、6 个 HTML 非空。
2. 核验 `git status --porcelain` 空、`git diff --check 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` exit=0、`git diff --name-only 6a2953ac5e2d477f43252515e1b656236e265926..HEAD` 100% 仍在原 10 文件白名单内、`git log -1 --format=fuller` Author/Committer 邮箱为 `111715843+yayoinoyume@users.noreply.github.com`。
3. 正常推送（无 `--force`）：`timeout 90 git push origin HEAD:refs/heads/task/phase3/P3-03`。
4. 回报必含：新 `HEAD`、`HEAD^1`（须为 `588a752c66c36026225e6c7204d8c8f98a5172db`）、`HEAD^{tree}`、`git -c diff.algorithm=myers diff 6a2953ac5e2d477f43252515e1b656236e265926..HEAD | sha256sum`（总 diff 指纹）与 `git -c diff.algorithm=myers diff 588a752c66c36026225e6c7204d8c8f98a5172db..HEAD | sha256sum`（r2 增量指纹）、逐条修复对照（文件:行号）、冻结验收命令实测输出与耗时、`ls-remote` 核对。
