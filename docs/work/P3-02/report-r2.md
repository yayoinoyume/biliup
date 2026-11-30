r2 修复已完成：在 `task/phase3/P3-02` 上追加了独立修复提交，已正常快进推送，工作树干净。未自判 PASS，等待审查者复核。

## 1. 提交指纹

| 项 | 值 |
| --- | --- |
| 新 HEAD | `3c180f154a8b0133eaac45d0f6bfab3bfcd976b2` |
| HEAD^1 | `0667984f9d6469da4799feb9c85581f95ba6b2aa`（符合要求） |
| HEAD^{tree} | `513b39f51d33b2ebd687b46479bf54695a7ecb8f` |
| 总 diff 指纹（`6a2953a..HEAD`） | `20ad4d1dc1795e154872172bf9e2c1a613ba3646dcbfa1e2da74352324d5e990` |
| r2 增量指纹（`0667984..HEAD`） | `cdbc567eb295d52c70200c82c2813f81230a193a896133a418e774b530cffd34` |
| Author / Committer | `YAYOI27 <111715843+yayoinoyume@users.noreply.github.com>`，两者一致 |
| 推送 | `0667984..3c180f1 HEAD -> task/phase3/P3-02`（无 force、无 amend/rebase） |

## 2. 逐条修复对照

### P1-1 轮询竞态

`app/(app)/relay/setup/Wizard.tsx`

- `:122-123` 新增 `aliveRef`、`pollSeqRef`。
- `:128-141` effect mount 置 `alive=true`；cleanup 置 `alive=false`、`pollSeqRef += 1` 并清 timer。
- `:160-167` 新增 `stopPolling()`：递增 seq、清 timer、`setPolling(false)`。
- `:169-194` `startPolling(authCode, seq)`：定时器回调首行、`relaySetupPollLogin` 的 `then` 首行、`catch` 首行均检查 `!aliveRef.current || seq !== pollSeqRef.current`；`waiting` 递归携带同一 seq；终态统一走 `stopPolling()`。
- `:196-218` `requestQrCode()`：请求前递增 seq 并清旧 timer；`relaySetupQrCode()` await 后检查 alive/seq；`catch` 同样检查；`finally` 仅在 alive 且 seq 未变时 `setLoadingQr(false)`。

覆盖了「卸载时 timer 为 null」「请求飞行中卸载」「重新获取二维码使旧链失效」三种尾流路径。

### P2

| 条目 | 位置 | 改动 |
| --- | --- | --- |
| 1. monoHint 类不存在 | `components/FaceAuthModal.tsx:6,61` | 引入共享 `relay.module.scss`，改用 `styles.monoHint` |
| 2. storage_error 误报 | `setup/Wizard.tsx:408-421` | 顶部新增 danger Banner；`needs_setup=false` 的“已完成”warning 增加 `!storage_error` 条件 |
| 3. 封禁倒计时归零收敛 | `components/StatusCards.tsx:98,102-108` | `refreshedLockRef` 按 `lock_till` 幂等触发一次 `onRefresh()`，guard 防重入/死循环 |
| 4. 保存失败刷新基线 | `components/PriorityCard.tsx:100` | `catch` 中执行 `void config.mutate()`，409 后可立即用新基线重试 |
| 5. 已结束直播切台 | `components/StreamList.tsx:216` | 渲染条件补 `item.status !== 'past'` |
| 6. 依赖加载中误标 | `components/NetworkPanel.tsx:51-52` | 未加载时灰色 `Tag` 显示「依赖检查中」 |
| 7. 登录状态误报 | `setup/Wizard.tsx:433-448` | `login.error` 时 Tag 显示「登录状态未知」、复用 `RelayError` 并提供重试；不再渲染误导性的登录 Banner |

指向 `/relay/settings` 的入口文案未动。

## 3. 冻结验收

命令逐字节核对（本轮实测）：

```text
310
78cbe4e3650dfb74ef15e6f020a5aa8555fe6e0874859f7c77bc550e7ff98b7d
```

外层 `timeout 300` 执行：**exit=0，耗时 25 秒**。

```text
✓ Compiled successfully in 3.8s
Finished TypeScript in 6.6s
✓ Generating static pages (38/38) in 1586ms
```

6 个 HTML 均存在且非空：

```text
out/relay.html 37541
out/relay/setup.html 38363
out/relay/manage.html 37540
out/relay/settings.html 37544
out/relay/analytics.html 37545
out/relay/logs.html 37536
```

单独运行 `npx tsc --noEmit` 与 `npx eslint --max-warnings=0 "app/lib/relay*.ts" "app/ui/relay" "app/(app)/relay"` 均为 exit=0、零输出（零 error / 零 warning）。

其他核对：

```text
git status --porcelain                         0 行
git diff --check 6a2953a..HEAD                 exit=0
git diff --name-only 6a2953a..HEAD             12 个文件，全部在 P3-02 白名单
```

`ls-remote`：

```text
2a23793f...  refs/heads/feat/relay-integration   未动
98370ec7...  refs/heads/master                   未动
6a2953ac...  refs/heads/task/phase3/P3-01        未动
3c180f15...  refs/heads/task/phase3/P3-02        本任务 HEAD
```

## 4. 未验证项

1. 未在真实运行的后端/浏览器中复现网络时序，轮询竞态修复目前是静态逻辑检查 + 构建/类型/规则验证。
2. 未逐一目检 7 条 P2 在浅色/深色与窄屏下的实际视觉表现。
3. 未跑 Rust 侧测试（白名单外）。
4. r2 是否放行由审查者判定；本次仅提交证据。
