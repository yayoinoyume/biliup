**状态：done**（新提交已落在 `task/phase1/P1-02`，干净树，冻结验收退出码 0）

## 交付元数据

| 项 | 值 |
|---|---|
| base SHA | `6e7276aa4e7ff955df39b862d7b456d43995a2aa` |
| 新 commit SHA | `24e48cf5a5473955365780d16c450e13d79b980a` |
| merge-base | `6e7276aa4e7ff955df39b862d7b456d43995a2aa`（等于 base） |
| `git status --porcelain` | 空 |
| `git diff --stat BASE..HEAD` | **29 files changed, 8927 insertions(+), 67 deletions(-)** |
| `biliup-relay` | **211 passed / 0 failed / 0 ignored** |
| 依赖红线 | `libsqlite3-sys` = 1；`native-tls` / `openssl-sys` = 0 |

本次修复提交只改动 6 个白名单内文件：`storage/mod.rs`、`storage/tests.rs`、`lib.rs`、`plugins/danmaku/warning.rs`、`compat/history.rs`、`crates/biliup-cli/tests/relay_foundation.rs`。

## 逐项对照

### P1-1（阻断）密钥路径校验在父目录不存在时跳过 —— 已修复
- 删除 `canonical_for_check`，新增 `normalize_for_check`：
  - `std::path::absolute` 后沿 `ancestors()` 找到**最近存在祖先**并 `canonicalize`（先解析已存在前缀的软链）；
  - 对剩余不存在尾部逐组件折叠：`. ` 忽略、`..` 弹出、普通组件追加；
  - `data_dir` 与 `key_file` 两侧都走同一函数，不再有“任一侧不存在就跳过”的分支。
- 新增 2 个单测，均 **pass**：
  - `a_symlinked_missing_subdirectory_cannot_hide_the_data_dir`：`outside/link/notyet/master.key`（`link -> data_dir`，`notyet` 不存在）被拒；
  - `a_parent_dir_component_cannot_be_folded_into_the_data_dir`：`nope/../data/master.key`（`nope` 不存在）折叠后落入 data_dir 被拒。
- 保留原有 `outside/link/master.key` 软链拒绝测试，继续通过。

### P2-1 `init` 切换路径失败会掏空旧句柄 —— 已修复
`Store::open(data, key)` **先成功打开新库**，随后才 `REGISTERED` 赋值并用 `GLOBAL.write().replace(...)` 替换旧 `Arc`；打开失败时旧 `GLOBAL` 原样保留。同路径复用分支不变，不会自锁。

### P2-2 未 `start` 的实例误清空全局存储 —— 已修复
`RelayService::shutdown()` 先记录 `inner.storage.take().is_some()`，只有本实例确实持有 storage 时才调用 `storage::shutdown()`；从未 `start` 的实例只把自身状态置为 `stopped`。

### P2-3 重复 `canonical_channel_id` —— 已修复
`plugins/danmaku/warning.rs` 删除本地实现，改为 `pub(crate) use crate::plugins::channel_id::canonical_channel_id;`，与 A 组同一份函数。

### P2-5 仅测试用的统计最小实现 —— 已修复
`compat/history.rs` 的 `pub mod schema` / `pub mod writer` 加 `#[cfg(test)]`，生产构建不再编译这两个最小实现，`Writer::new` 的 `expect` 只存在于测试路径。

### P2-7 `BILISTREAM_KEY_FILE` 未恢复、HOME 覆盖不全 —— 已修复
- 新增 `KeyFileEnv` Drop guard：测试结束恢复原值（无原值则 `remove_var`）。
- `home_key_files()` 改为覆盖 `XDG_CONFIG_HOME/bilistream/keys`（若设置）与 `$HOME/.config/bilistream/keys`，返回完整路径集合排序后比较。
- 测试内断言“运行前后 HOME/XDG 密钥集合不变”继续通过。

## 冻结验收（提交后的干净工作树，串行执行）

```bash
cargo test --locked -p biliup-relay && cargo test --locked -p biliup-cli --test relay_foundation && cargo test --locked -p biliup-cli --test serve_on_listener && cargo test --locked -p biliup-cli --lib permissions && cargo check --locked --workspace --all-targets && test "$(rg -c '^name = "libsqlite3-sys"$' Cargo.lock)" = "1" && ! rg -q '^name = "(native-tls|openssl-sys)"$' Cargo.lock
```

原始结果（`NO_COLOR=1`，`timeout 1800`）：

```
FROZEN_EXIT=0

running 211 tests
test result: ok. 211 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 10.07s
  （含新测试）
  test storage::tests::a_parent_dir_component_cannot_be_folded_into_the_data_dir ... ok
  test storage::tests::a_symlinked_missing_subdirectory_cannot_hide_the_data_dir ... ok

running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

running 1 test
test relay_health_is_ready_behind_optional_auth ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.32s

running 1 test
test serves_on_prebound_listener_until_host_shutdown ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.17s

running 12 tests
test result: ok. 12 passed; 0 failed; 0 ignored; 0 measured; 1240 filtered out; finished in 1.41s

cargo check --locked --workspace --all-targets:
warning: `biliup-cli` (lib) generated 7 warnings        （既有 unreachable_code，白名单外）
warning: `biliup-cli` (lib test) generated 7 warnings (7 duplicates)
warning: unused dependency `nom` ... crates/danmaku/Cargo.toml:26
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 39.52s

libsqlite3-sys = 1
native-tls/openssl-sys = 0
```

验收后 `git status --porcelain` 为空。

## 备注与风险

1. **未触碰 P2-6 白名单外文件**：`crates/biliup-cli/src/lib.rs`、`crates/biliup-cli/tests/serve_on_listener.rs` 均未改动。`serve_on_listener` 仍会通过 `serve_on` 的 `key_file: None` 在真实 HOME 写 1 个 key（测试自身行为，白名单禁止修）；`relay_foundation` 已按要求隔离并断言不新增。
2. 两个 `cargo test` 若**并行**跑不同测试二进制，`plugins::http` 的本地端口测试曾出现一次资源竞争失败；串行执行冻结命令稳定通过（本次 211/211）。
3. `compat/history` 的 `schema`/`writer` 现在只在测试构建存在，生产路径不会引用；Phase 2 统计迁入时应整体替换。
4. 未运行 Windows 编译与真实 B 站网络请求（任务红线）。
