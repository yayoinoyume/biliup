VERDICT: NO_BLOCK

# P1-03 r3 增量复审报告

- 受审提交：`991efb133b7d3156e19910b0a1a03338bd8afeb3`（r3）
- 上轮通过提交：`b070dd0a675d3b73cecd91c499e0ff7c068ab8db`（r2）
- 基准：`24e48cf5a5473955365780d16c450e13d79b980a`
- 审查方式：`git checkout --detach 991efb1` 后纯静态审计；**未运行任何 cargo 命令**（冻结验收属放行者）。
- 指纹（开审）：`8a3edf9e011feca9781016d56e9aa4af9f4bff6227579de8629208b75d6be4f1`
- 指纹（收尾）：`8a3edf9e011feca9781016d56e9aa4af9f4bff6227579de8629208b75d6be4f1` → **无漂移**
- 收尾 `git status --porcelain`：空；`HEAD=991efb1`

## 必查项 1：Git 增量与指纹

| 检查 | 实际输出 | 结论 |
|---|---|---|
| `git merge-base 24e48cf..991efb1` | `24e48cf5a5473955365780d16c450e13d79b980a` | ✅ |
| `git merge-base b070dd0..991efb1` | `b070dd0a675d3b73cecd91c499e0ff7c068ab8db` | ✅ |
| `991efb1^` | `b070dd0a675d3b73cecd91c499e0ff7c068ab8db` | ✅ 线性单父 |
| r3 增量 `--name-only` | `crates/biliup-relay/src/plugins/youtube_websub.rs`（唯一） | ✅ |
| r3 增量 `--numstat` | `55 24 crates/biliup-relay/src/plugins/youtube_websub.rs` | ✅ 与声明一致 |
| 整卡 `--name-only` 计数 | 31 | ✅ |
| 白名单比对 | `out_of_whitelist_count=0` | ✅ |
| `git diff --check` | 退出码 0、无输出 | ✅ 无空白问题 |

## 必查项 2：逐行审计 r3 差异

- **测试专属**：`mod tests` 起于 `youtube_websub.rs:850`；`git diff -U0` 的 hunk 为 `@@ -1109,0 +1110,17 @@`、`@@ -1112,19 +1129,37 @@`、`@@ -1132,5 +1167 @@`，**新增行全部 ≥1110、删除行全部 ≥1112**。生产代码（1-848 行）0 行改动。✅
- **4 项核心断言全部保留**（成功那一轮必走完全部 4 步，`return` 只在第 4 步之后）：
  1. 被占失败：`:1131-1134` `assert!(!reconcile_listener)` + `listener.is_none()` + `!healthy()`，无条件断言，未弱化。✅
  2. 释放绑定成功：`:1135-1142` 只有 `reconcile` 返回 false 才走探针，且探针必须证明端口真的被占（`:1139`），否则 panic。✅
  3. abort 后重建：`:1143-1155` 保留 `abort` + `is_finished` 等待 + 重建 + `!新task.is_finished()`（`:1156`）。✅
  4. drop 后释放端口：`:1157-1162` drop worker、等 task 结束、探针为空闲才 `return`。✅
- **假阳性防线**：`:1139` / `:1151` 的空闲即 panic 断言存在；`:1167` 8 轮耗尽显式 panic，不存在静默跳过。✅
- **无死循环/无忽略/无 sleep 掩盖**：`for _ in 0..8`（`:1129`）有界；`rg '#\[ignore' crates/biliup-relay` 空（exit=1）；r3 差异内无任何 sleep。✅
- **任务泄漏**：`continue` 的三条路径分别为「尚无 listener」「`stop_listener` 已 abort+await 旧 task」「drop 后已等 task finished」；`Listener::drop`（`:540-545`）abort 兜底。无悬挂后台 task。✅

## 必查项 3：全 crate 静态复核

- `rg '#\[ignore' crates/biliup-relay` → 无输出（exit=1）✅
- `rg 'winapi|windows_sys|windows-sys' crates/biliup-relay` → 无输出（exit=1）✅
- r3 增量未动 `Cargo.lock` / `crates/biliup-relay/Cargo.toml`（`--stat` 空）✅

## 轴 1：规格轴

- 目标是消除 `listener_retries_after_bind_failure_and_finished_task` 的临时端口抢占偶发失败，且不碰生产代码 → **达成**：唯一改动落在测试模块，8 轮重试 + 端口探针，语义等价保留。
- 无做多：新增仅 `port_taken` 辅助（`:1110-1125`）+ 重试循环；未引入新依赖、未改测试名、未动其他测试。
- 无做少：原先 4 条断言一一对应保留（见上）。
- 无做偏：失败模式被正确处理为「外部占用 → 换端口重试」，而不是降低断言强度或忽略测试。

## 轴 2：标准轴

- 错误处理：探针只接受 `AddrInUse`，其他错误直接 `assert_eq` 失败（`:1114-1121`），属合理暴露。
- 边界/并发：每轮新随机端口；`drop(occupied)` 后才重建；探针本身真 bind（非内存状态），并发窗口已被 tolerated。
- 性能：最多 8 次 bind/spawn，代价可忽略；无 sleep。
- 安全：仅回环 `127.0.0.1`，无外网请求。

**打假 3 问**
1. 写死常量/样例数据顶替真实数据？否——测试直接驱动真实 `Worker::reconcile_listener`（`:670-717`）与真实 `TcpListener`，无 mock、无桩。
2. 操作是否真落盘/真发请求？探针是真 bind 真释放（`:1110-1125`），不是缓存里的假状态。
3. 声称的 path:line 是否在核心路径？声明“仅改测试”成立（新增行全在 `mod tests` 内）；生产函数 `reconcile_listener` 未被改动，测试仍在验证它。

## 条件模式

- **证据真实性：已触发并核对**。建造者声明「仅 1 文件测试代码、+55 -24」→ 我用 `git diff --name-only/--numstat/-U0` 三项独立核对，**声明成立**。
- 决策一致性：未改公共接口/数据模型 → 不触发。

## 问题清单（均为 P2，不阻塞交付）

1. **P2-1 探针地址硬编码，与生产绑定地址解耦**（`crates/biliup-relay/src/plugins/youtube_websub.rs:1111` vs `:680`）
   生产侧绑 `crate::webui::listen::listen_bind()`（当前 shim 恒为 `127.0.0.1`，见 `compat/webui.rs:71-74`），探针写死 `Ipv4Addr::LOCALHOST`。今天二者等价，无缺陷；Phase 2 把 shim 换成 `0.0.0.0`/`[::]` 后探针会测错地址，变成硬失败。
   最小修法（一行）：`tokio::net::TcpListener::bind(std::net::SocketAddr::new(crate::webui::listen::listen_bind(), port))`。
2. **P2-2 失败归因不可区分，panic 文案可能误导**（`:1148-1160`、`:1167`）
   若端口是被 worker 自己未释放的旧 socket 占住（真实缺陷），探针同样返回「被占」，于是 `continue` 而非报错。**不会静默通过**：系统性泄漏会在 8 轮后 panic；只有一次性、且与外部抢占无法区分的泄漏会被放过。因此不构成放行障碍，仅定位体验差。
   最小修法：不改逻辑，把 `:1167` 文案改成「8 轮后仍未能确认端口释放/监听重建（可能被并发测试占用）」，避免把根因错误归给并发测试。

未发现问题：循环内重复执行的 `assert!(!healthy())` 不引入新不稳——`Hub::healthy`（`:238-250`）要求 `verified > 0` 且有 24h 内 push，而本 crate 无任何测试会写全局 HUB 的 sub/push 状态（`accept` 仅在签名合法时写 `last_push`，路由测试的 POST 无签名）。

## 结论

**BLOCK：无。VERDICT: NO_BLOCK。** r3 是对已通过 r2 的最小、测试专属修复，生产代码零改动，验收标准未被弱化，冻结命令是否通过由放行人执行判定的最终裁决。

## 边界与未做

- 未运行冻结验收命令，也未单跑该测试（按任务书要求）；建造者的 verify 原始日志本次输入未附带，故本结论只建立在 diff/静态审计之上。
- 附注：系统要求把会话分支 `session/0a483188` 改名，但本任务明令只读、不得改动分支状态，我未执行改名，仅按任务书做了 `git checkout --detach`。
