# ACC-05-r2 打回修复任务书

- 基准：0ea71d162a1e923b9d5f06eae08a0645154d7570（ACC-05 r1）
- 分支：task/acc/ACC-05-r2
- 审查：BLOCK，P0=0、P1=2、P2=4；报告见 docs/work/ACC-05/review-r1.md（本机归档，worktree 不可见）

## 必须修

1. P1-1 账号变化失效 relay 缓存：
   - relay 暴露 pub fn accounts_changed()：在 CONFIG_PUBLICATION_LOCK 下 CONFIG_REVISION.fetch_add + invalidate_config_cache（照 config.rs:1326-1334）。
   - biliup-cli 的 refresh_relay_accounts() 在 provider.reload 后调用它。
   - endpoints.rs 删除账号成功后调用 refresh_relay_accounts。
   - 补测试：换账号/删账号后 load_config 不再返回旧 credentials（可用 mock provider + config revision 断言）。
2. P1-2 行号复用：
   - BiliLive 增加 #[serde(default)] pub account_mid: Option<u64>；保存 account_id 时从 provider.resolve 的文档 token_info.mid 写入；account_id 清空时 account_mid 也清空。
   - load_credentials 解析选中账号后比对文档 mid 与 account_mid；不一致 warn（只记 id/mid，不含凭据）并回退 relay 的 cookies.json。
   - config_json_with_defaults 补 account_mid: null；config_form_values 是否接受 account_mid 由你决定，但前端只传 account_id，后端自动写 mid。
   - 补测试：同 id 不同 mid（模拟行号复用）必须回退并 warn。
3. P2-1 account_document 两条 None 分支（provider 缺失/账号不存在）各打一条 warn，只记 id。
4. P2-2 provider 测试锁：把测试用锁提到 credential_bridge（#[cfg(test)] test_lock()），RelayService::start 与 config 测试共用。
5. P2-3 删除 login_by_qrcode 里的空 refresh_relay_accounts()，或在保存后先登记再刷新（选最小改动）。
6. P2-4 补测试：update_config 真处理器写 account_id、刷新后 load_config 生效、删除后回退；报告给完整 verify 输出与新增测试计数。
7. 白名单仍为 14 文件（原 10 + 已批准 5，去重后 14）；不新增文件；不改 plugins/bilibili.rs 消费点。

## 约束

- 零新增第三方包；旧 config 可读；不打印凭据。
- 先 npm ci && npm run build；CARGO_TARGET_DIR=/data/biliup-acc04/target；根分区只有 2.5G。
- 冻结命令同 r1（325 字节，SHA256=8771618a7dec141adb75f3aa346688eb72adfdeb0acb2836830fc8d7df9097af）：
npm run build && cargo test --locked -p biliup-accounts -p biliup-relay -p biliup-cli --lib && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test account_migration && cargo test --locked -p biliup-cli --test account_provider && cargo check --locked --workspace --all-targets
- 提交署名 noreply；git status 为空；不碰 master。

## 验收

1. 冻结命令 exit=0；P1-1/P1-2 新测试全绿；既有 flake 记录。
2. 14 文件白名单；锁文件只新增必要依赖。
3. 报告含 HEAD/BASE/tree/diff、完整输出、退出码、逐条 P1/P2 对照。