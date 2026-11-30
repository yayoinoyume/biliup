# ACC-07 构建任务书：WSL2 全量构建最新 feat

- 任务号：ACC-07（构建/预验收）
- 目标提交：09e6061d21b67741b783f9ab4060c2ea35eece95（feat/relay-integration）
- 执行机：LAPTOP-PP66IJ89-WSL2（必须在这台，不在 <TEST_HOST>、不在 Omarchy）
- 目的：产出最新 release 二进制，供随后在 <TEST_HOST> 起新实例做真实账号/转播验证。

## 环境
- export PATH="$HOME/.cargo/bin:$HOME/.nvm/versions/node/v26.13.1/bin:$PATH"
- rustc/cargo 1.100.0；node v26.13.1；磁盘 910G 可用。
- 新 worktree 无 node_modules/out/target，需全量构建。

## 步骤
1. git fetch origin；git checkout --detach 09e6061d21b67741b783f9ab4060c2ea35eece95；核对 HEAD/tree。
2. npm ci && npm run build（生成 out/，6 个 relay HTML 必须存在）。
3. cargo test --locked --workspace（timeout 1800）。若 tauri 等非核心 crate 因系统库失败，记录错误并改为：
   cargo test --locked -p biliup-accounts -p biliup -p biliup-relay -p biliup-cli --lib
   cargo test --locked -p biliup-cli --test relay_foundation
   cargo test --locked -p biliup-cli --test account_migration
   cargo test --locked -p biliup-cli --test account_provider
4. cargo build --locked --release -p biliup-cli --bin biliup（timeout 3600）。
5. 记录二进制路径/大小/sha256、biliup --version、构建耗时。
6. 复制到 ~/biliup-acc07/biliup（chmod 755），供后续拉取到 <TEST_HOST>。
7. 报告 HEAD/tree、npm build、测试计数与失败项（含 flake）、release 结果、二进制 sha256、磁盘。

## 约束
- 不提交、不推送、不建分支、不碰 master。
- 不碰 <TEST_HOST>、不碰生产、不读真实凭据。
- 所有命令加 timeout；失败保留完整错误，不猜。
- 既有 flake（sessions/relay412/workbench editor）记录并最多重跑一次，不改代码。

## 验收
1. npm build exit=0，6 个 relay HTML 存在。
2. 测试命令 exit=0，或仅既有 flake 失败且有两次原始日志。
3. release 二进制存在、可执行、--version 正常、sha256 记录。
4. 二进制复制到 ~/biliup-acc07/biliup。