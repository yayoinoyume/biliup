# ACC-02 审查报告（r1）

## VERDICT: NO_BLOCK

审查对象 `task/acc/ACC-02` @ `8f944a7`，BASE `3feace0`。本轮无 P0/P1，P2 十条（不阻塞）。

### 0. 绑定与指纹
- 起点 `git diff 3feace0..8f944a7 | sha256sum` = `67d082b3b46b4cef8aa41b3e43ed39c58f59d071c8fc70aa30c451f179e1f740`（23333 字节），与任务书一致。
- 收尾再算一次：同值 `67d082b3…f740`。**无漂移，审查有效。**
- `HEAD`=`8f944a7…`，`HEAD^{tree}`=`e11e86b10c80f0b8b698a2e249f3a5b9f3be0345`，与任务书一致。
- 远端：`origin/task/acc/ACC-02=8f944a7`、`origin/feat/relay-integration=3feace0`、`origin/master=98370ec`，与任务书一致。
- `git diff --check` 退出 0、无输出；`git status --porcelain` 空（工作树干净）；作者/提交者 `111715843+yayoinoyume@users.noreply.github.com`。

### 1. 白名单 / 锁文件 / 冻结命令（明确回答）
- **白名单：全过。** `git diff --name-status` 恰为 9 个文件，与清单逐条一致；未改 `docs/`，未动白名单外文件。
- **锁文件：只新增一个包，无第三方新包、无版本漂移。** `Cargo.lock` 全文仅 1 个 hunk（新增 `biliup-accounts` 块）。`ring`=1、`native-tls`=0、`openssl-sys`=0、`openssl`=0（本次我跑的 `grep -c`）。新增块引用的 `getrandom 0.3.4`、`thiserror 2.0.18` 在 BASE 锁中已存在，故非新包。
- **`cargo metadata --locked --offline --no-deps` 退出 0**（我跑的，静态校验清单/成员，非验收）；输出的 workspace 成员含 `biliup-accounts`。完整依赖解析的离线校验因本机缓存缺 `android_system_properties` 失败（环境缺缓存，与本 diff 无关，如实记录）。
- **冻结命令：我没有跑，也不该跑。** 建造者自述 exit=0 属自述，本会话未见原始命令日志，按规则**不计为证据**；正文 SHA256 `f0c74e73…`（160 字节）因材料未附命令正文，**无法复算**。我能做的旁证：`#[test]` 计数 6、`#[ignore]` 计数 0，与“6 个测试全绿、0 ignored”自洽。

---

## 轴一：规格轴（是否照任务书做）

逐条核对，全部满足，证据到行：

| 验收点 | 结论 | 证据 |
|---|---|---|
| `BUPACC1` + 12B nonce + AES-256-GCM | 符合 | `crypto.rs:8,9,23`；`seal` 用 `random::<NONCE_LEN>` 每次新 nonce `crypto.rs:61` |
| AAD 固定 `biliup-accounts/v1` | 符合 | `crypto.rs:13`，且在 `seal:66`、`open:90` 两处都传入 |
| tag 覆盖校验 | 符合 | `seal_in_place_append_tag:64` / `open_in_place:88`，ring 内部校验 16B tag |
| 密钥 32B / 64 hex / 0600 / 父目录 fsync | 符合 | `store.rs:121,143,146`（32B+64hex）；`write_new_private:179`（0600）；`sync_parent:187` |
| `BILIUP_ACCOUNT_KEY_FILE` 覆盖 + 默认 `data/accounts.key` | 符合 | `store.rs:105-113`（显式参数 > env > 默认），`crypto.rs:6` |
| 原子写：tmp+fsync+rename、失败清理、密文 0600、无明文 | 符合 | `store.rs:197,204,210,212,218-220`；明文只在内存（`:45-48`），测试断言密文不含 token `tests/store.rs:55-57` |
| 错误路径统一、不 panic、不泄露明文 | 符合 | 错钥/篡改/截断/错 magic/空文件全落 `Damaged`（`crypto.rs:79,84,92`），测试 `tests/store.rs:71-95`；错误文案不含明文 |
| 只扫顶层 `*.json`、不递归 | 符合 | `store.rs:62` 单层 `read_dir`，未用 walkdir |
| 解析 `token_info.mid` 数字 | 符合 | `store.rs:79` `as_u64()`（字符串/负数/浮点自动跳过） |
| 已有密文跳过不覆盖 | 符合 | `store.rs:83-85`；测试 `tests/migrate.rs:79-102` 断言密文内容不变 |
| 成功移动不删除到 `accounts-migration-<epoch>/` | 符合 | `store.rs:90-98`，全程只有 `rename`，无 `remove_file` |
| 无 mid / 坏 JSON 留原位不阻塞 | 符合 | `store.rs:76-81`；测试 `tests/migrate.rs:45-71` 断言两文件仍在原位 |
| 二次运行幂等、备份目录不增长 | 符合 | 备份目录惰性创建（`store.rs:87-96`）；测试 `tests/migrate.rs:73-77` 断言仍只有 1 个目录 |
| 路径穿越 / 符号链接 / 目标已存在 | 基本符合 | `name` 只取 `entry.file_name()`（`store.rs:68`），dest 由 `u64` mid 拼（`store.rs:41`），无穿越；`file_type()?.is_file()` 不跟随符号链接，符号链接 json 被跳过（`:65`） |

## 轴二：标准轴（项目规范 + 缺陷）

### 打假 3 问
1. **有没有用写死常量/样例数据顶替真实数据？** 没有。库内无 fixture；测试全用 `TempDir` + 现场合成 JSON（`tests/migrate.rs:20-45`、`tests/store.rs:20-27`），不触碰真实凭据或用户目录。
2. **有没有真落盘，还是内存假状态？** 真落盘。`save` → `write_atomic` 走真实 `write_all`+`sync_all`+`rename`（`store.rs:212-222`）；测试读回文件字节、断言 magic 前缀与明文缺失（`tests/store.rs:34-40`）。
3. **声称“已实现/已测试”的条目是否在核心路径上？** 是。AAD、父目录 fsync、0600、不删除明文均在真实调用链（`seal/open`、`write_new_private`/`write_atomic`、`migrate_plaintext`）上，非死代码。

### 规范一致性
`Cargo.toml` 写法（`edition="2024"`、`license="MIT OR Apache-2.0"`、直接版本号依赖）与同目录 `crates/biliup-relay/Cargo.toml` 完全同构，属既有惯例，不算偏离。库代码无 `unwrap/expect/panic`，错误统一经 `AccountError::into_io` 映射，错误处理无吞异常。

---

## 问题清单

### P0
无。

### P1
无。（我没有任何 P0/P1 级证据，故不作 BLOCK。）

### P2（不阻塞，建议顺手修）

**P2-1 迁移遇读取失败/超大文件会整体中断，偏离“不阻塞其他文件”**
`crates/biliup-accounts/src/store.rs:75` `let bytes = read_limited(&path)?;` —— 坏 JSON 走 `continue`（`:76`），但**读取失败或 >8MiB**（`read_limited:238`）会 `?` 直接让整轮迁移返回 Err，`sources.sort()` 之后按名排序，排在前面的大文件会让其后所有账号一个都迁不走。
最小修法：与 `:76` 保持一致 —— `let Ok(bytes) = read_limited(&path) else { continue };`。

**P2-2 先写密文后 rename，rename 失败会留下“明文永驻 + 下次静默跳过”**
`store.rs:86`（save）→ `:98`（rename）。若 backup_root 与 data 不同挂载点（`rename` 返回 EXDEV）或备份目录只读，则密文已写、明文仍在原地；下次运行在 `:83-85` 因 `dest.try_exists()` 命中直接 `continue`，**明文永久残留且无任何提示**。
最小修法：在 `:83` 分支上，若明文仍存在则补一次“移入备份目录”（或返回明确错误），不要静默跳过。

**P2-3 密钥文件缺失时静默生成新密钥，旧凭据被误诊为“数据已损坏”**
`store.rs:116-126`：`!path.try_exists()` → 直接 `random::<32>` 造新钥，即使 `accounts/` 下已有密文。此后 `load` 只会报 `Damaged`（`crypto.rs:92`），用户看到“密钥不匹配或加密数据已损坏”，真实原因是密钥丢了。`tests/store.rs:58-68` 已把这个行为固化为期望。
最小修法：`!key_exists` 且 `accounts/` 内存在 `*.json.enc` 时返回 `InvalidKey`（文案改成“密钥文件缺失”），并同步改该测试断言。

**P2-4 `rename` 覆盖已存在目标在 Windows 上会失败（token 刷新路径）**
`store.rs:218` `fs::rename(&tmp, dest)`：Windows 语义是目标存在即报错，意味着**同一 mid 的第二次保存（token 刷新，本库核心用途）在 Windows 上必然失败**。本任务不含 Windows，故记 P2；Windows 一旦进入目标范围应立即升为 P1。
最小修法：`#[cfg(windows)]` 先 `fs::remove_file(dest)` 再 rename（或在文档里明确“Windows 暂不支持更新”）。

**P2-5 测试文件无条件引用 unix 权限 API，Windows 上 `cargo test` 编不过**
`tests/store.rs:5`、`tests/key_env.rs:5` 顶层 `use std::os::unix::fs::PermissionsExt;`（库本体没问题，`store.rs` 内部都有 `#[cfg(unix)]`）。当前 `test.yml` 只在 ubuntu 跑 `cargo test --locked --workspace`，所以现在不会红。
最小修法：该 import 与 `mode()`/权限断言加 `#[cfg(unix)]`。

**P2-6 固定 tmp 名 + 未防符号链接**
`store.rs:197` tmp 固定为 `{name}.tmp`，`:199-200` 用 `create(true).truncate(true)`（无 `create_new`、无 `O_NOFOLLOW`）：同一 mid 并发写互踩；同用户预置符号链接可被跟随写坏其他文件。
最小修法：tmp 名加随机后缀（已有 `getrandom`），打开用 `create_new(true)`。

**P2-7 密钥只校验权限位，不校验属主**
`store.rs:136` 仅 `mode & 0o077 != 0`。换成另一个 uid 读取同一 0600 密钥文件不报错。
最小修法：unix 下额外比对 `MetadataExt::uid()` 与当前 euid。

**P2-8 `private_dir` 对调用方给的目录强制 chmod 0700，且拒绝符号链接目录**
`store.rs:150-171`（对 `data/accounts` 与密钥父目录即 `data/` 都调用）：若 `data/` 是指向其他盘的符号链接（部署常见）→ `open` 直接失败；若是与容器/其他进程共享的 0755 目录 → 被静默改成 0700。
最小修法：只对**新建**目录设 0700；已存在目录仅在过宽时收紧并需显式选项，或对 `data_dir` 不 chmod。

**P2-9 备份目录时间戳为 epoch 秒，同秒二次迁移复用同一目录**
`store.rs:91,244-249`：同秒内两轮迁移会写进同一 `accounts-migration-<sec>`，同名文件将被 `rename` 静默覆盖（窗口极窄）。同时任务书 E 提到的“不是 ISO”也在此。
最小修法：时间戳加毫秒/序号，或用 `create_new` 建目录并在已存在时递增后缀。

**P2-10 测试覆盖缺口 + 用例对环境变量敏感**
缺：子目录 `data/accounts/*.json` 不被迁移的断言；`token_info.mid` 为字符串（`"1001"`）时跳过的断言；`rename` 失败后重跑行为的断言；`migrate.rs`/`store.rs` 用 `open(..., None)` 却依赖**外部环境未设** `BILIUP_ACCOUNT_KEY_FILE`（开发者环境一旦设了，这几条用例会静默换密钥路径）。
最小修法：在 `TempDir` 内补 2-3 个断言级用例；`open(None)` 的用例先 `assert!(std::env::var_os(KEY_FILE_ENV).is_none())` 或改用显式 key 路径。

**P2-11 声明了未使用的依赖**
`crates/biliup-accounts/Cargo.toml:11` `serde = { workspace = true }`，源码只用 `serde_json`（`grep serde` 仅命中 `serde_json::*`）。
最小修法：删掉该行（`Cargo.lock` 那块无需变，`serde` 由 `serde_json` 传递引入）。

### 非问题 / 风格（不计级）
- `lib.rs:15` 文案“需要仅运行账号可读写（600）”读不通，建议“仅文件属主可读写（600）”。
- `lib.rs:29` `Self::Random => io::ErrorKind::Other` 可用 `io::Error::other`。
- AAD 未绑定 mid，理论上可把 A 账号密文换到 B 账号槽位仍解密成功——但任务书明确要求“AAD 固定为 `biliup-accounts/v1`”，属规格如此，记录不判。
- 本 crate 目前无任何消费者（`grep biliup-accounts --include=Cargo.toml` 仅 workspace 成员与自身），与 9 文件白名单一致，不算少做。

## 条件模式
- **决策一致性**：未触发。改动集中在新 crate 内部，不改公共接口/数据模型，无跨决策点冲突。
- **证据真实性**：未触发。结论不依赖外部来源或第三方数字；仅锁文件计数与白名单，已由我自己的命令复核。

---
跳过/未做：未跑 `cargo test`（放行者职责），未复算冻结命令 SHA（正文未随材料下发），Windows 未编译（静态判断）。风险：P2-4 若 Windows 进入目标范围应升 P1；P2-2/P2-3 会让明文或密钥丢失变成“静默状态”。