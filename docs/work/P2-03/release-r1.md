# P2-03 独立放行报告（r1，归档自 session <SESSION_ID>）

**VERDICT: PASS** — 提交 `cda17eaf9103a9e4b2d9f87b8c1ff03b93126079`

- 基线 BASE：`275fd8a2a92904be6b44f98d99ce551702c6c0d3`
- 父提交 HEAD^1：`2a7acc5885ee08f042df69364d8ac61159f546fd`
- 全量 diff SHA256：`7cf547f1ffb05080294332a41a4b128051b8525d2aa9acad34e47d2e98a54079`（25 文件，全部在 `crates/biliup-relay/src/**` 白名单，`Cargo.toml`/`Cargo.lock`/`biliup-cli`/`app` 零改动，noreply 署名合规，`git diff --check` exit=0）
- 冻结命令 SHA256：`5e10d3bac31db65c49e8890d4fbc76cb41b5cd7bc3911e592d0a4c14d0558a79`
- 冻结命令结果：`exit=0`，耗时 244s（前置仅做 `--no-run` warmup 与 `npm ci && npm run build`，不改命令不改代码）
  - `biliup-relay`：709 passed / 0 failed / 0 ignored（+`phase1_lifecycle` 6 passed）
  - `biliup-cli`：`relay_foundation` 1、`serve_on_listener` 1、`--lib permissions` 12
  - `cargo check --locked --workspace --all-targets`：0 error
  - `libsqlite3-sys` == 1；`native-tls` / `openssl-sys` == 0
- 零警告：`touch crates/biliup-relay/src/lib.rs && cargo check --locked -p biliup-relay --all-targets` exit=0，0 error / 0 warning（14s）
- 默认并发 5 次全量复测：5/5 全绿（30s / 13s / 13s / 13s / 13s）
- 卫生与磁盘：`~/.config/bilistream/keys` 53→53（delta=0），`/tmp/bilistream-*` 2176→2176（delta=0），无残留进程/僵尸/孤儿；`cargo clean` 释放 33.4GiB（83G → 52G used）。
- 未核边界：真实联网转播/推流、10s 停机超时真实等待分支、非 Linux 目标编译、WSL2 侧无 ffmpeg/streamlink（Omarchy 审查者已实机确认 `ffmpeg -version`=0 / `ffmpeg --version`=8 / `yt-dlp --version`=0）、前端浏览器联调。
