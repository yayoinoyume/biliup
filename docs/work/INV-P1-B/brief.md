# 任务书：INV-P1-B（biliup 侧 B 站账号桥接与 Phase 1 依赖对齐取证）

- 主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
  - **注意**：你在远端机器 `LAPTOP-PP66IJ89-WSL2` 上执行，无法直接写 Omarchy 路径，请把完整证据包直接输出在你的最终回复中，由编排者归档至 `docs/work/INV-P1-B/evidence.md`。
- 任务号：`INV-P1-B`
- 目标仓库：`yayoinoyume/biliup`（必须先在隔离 worktree 执行 `git checkout --detach 271851c4cc81fd7ae85c3b9136a0bb3c21281417` 以检出已验收的 `P0-01` 提交）
- 允许路径（只读调查）：禁止修改仓库内任何受版本控制文件。

## 1. 目标
基于已通过验收的 `P0-01` 提交（`271851c4cc81fd7ae85c3b9136a0bb3c21281417`），查清 `biliup` 侧现有 B 站账号/凭据数据结构与读写方式、`Cargo.lock` 已有可复用依赖版本、`crates/biliup-relay` 现状以及 `LAPTOP-PP66IJ89-WSL2` 编译机上的外部工具与源仓库可达性，为 Phase 1 任务书提供零猜测事实依据。

## 2. 证据（已知起点）
- `P0-01` 已验收提交：`271851c4cc81fd7ae85c3b9136a0bb3c21281417`（基准 `master` `98370ec7cdfbc12003f945f3d529b3e173b1f9e2`），新增 `crates/biliup-relay` 并接入 `ServiceRegister` 与 `/v1/relay/health`。
- 方案决策（雷区 3）：B 站账号采用「桥接共存 + 一键选用」——允许复用 `biliup` 已有 B 站账号，或保留转播独立加密账号。

## 3. 做什么（只读取证，每条结论必带 `文件:行号`，严禁读取任何真实 cookie/凭据文件）
1. **`biliup` 现有 B 站账号与凭据源码结构**：
   - 查清 `crates/biliup` 与 `crates/biliup-cli` 中 B 站登录、Cookie/Token JSON 结构定义（`LoginInfo` / `CookieInfo` / `TokenInfo` 或对应结构体）、序列化字段名、刷新方法签名（如 `renew`）。
   - 查清 `biliup-cli` 数据库中（`configuration` / `uploadstreamers` 或其他表）如何登记多个 B 站账号（文件路径字段、UI 展示字段、查询服务方法），以及 `biliup` 默认把 cookie 文件存在哪类路径。
   - 列出如何从一个 `biliup` 账号提取出转播所需的 `SESSDATA`、`bili_jct`、`DedeUserID`、`DedeUserID__ckMd5`、`access_token` / `refresh_token` 的精确源码路径与结构映射。
2. **`P0-01` 现有 `biliup-relay` 与宿主接入现状**：
   - 读取 `crates/biliup-relay/Cargo.toml`、`crates/biliup-relay/src/lib.rs`、`crates/biliup-cli/src/server/infrastructure/service_register.rs`、`crates/biliup-cli/src/lib.rs` 相关段落，确认当前对外类型/签名，以及检查 `P0-01` 审查者提出的 P2-1~P2-9 中哪些位置与 Phase 1 改动重合。
3. **`Cargo.lock` 依赖版本精准对照表**（基于 `271851c4cc81fd7ae85c3b9136a0bb3c21281417`）：
   - 检索 `Cargo.lock` 与根 `Cargo.toml`，逐一核对下列 crate 在 `biliup` 中是否已存在及其精确版本/来源：`reqwest`、`reqwest-middleware`、`reqwest-retry`、`rustls`、`ring`、`tokio`、`tokio-tungstenite`、`futures-util`、`axum`、`tower`、`tower-http`、`serde`、`serde_json`、`serde_urlencoded`、`chrono`、`regex`、`md-5`、`sha1`、`sha2`、`hmac`、`base64`、`zeroize`、`getrandom`、`flate2`、`brotli`、`byteorder`、`percent-encoding`、`qrcode`、`textwrap`、`unicode-width`、`lazy_static`、`anyhow`、`async-trait`、`rusqlite`、`libsqlite3-sys`、`libc`、`zip`、`open`。
   - 特别检查 `biliup` 的 `reqwest` 与 `tokio-tungstenite` 当前启用的 features 是否会拉入 `native-tls` / `openssl-sys` 或引发 TLS provider 冲突。
4. **WSL2 构建机外部工具与 `bilistream` 源码可达性核查（只读，不安装、不修改）**：
   - 执行只读 `command -v` 与 `--version` 检查：`ffmpeg`、`ffprobe`、`yt-dlp`、`streamlink`、`deno`、`git`、`rustc`、`cargo`、`node`、`npm`（注意加 `export PATH="$HOME/.cargo/bin:$PATH"`）。
   - 检查本机 `/home/<user>/.lody/repos/` 下是否已有 `bilistream` 对象库/目录，或 `git ls-remote https://github.com/yayoinoyume/bilistream.git main` 是否可达（仅探测，不克隆、不留文件）。

## 4. 不许碰
- 严禁修改、新增、删除 `yayoinoyume/biliup` 仓库内任何文件。
- 严禁读取任何真实 cookie、token、`.env`、密钥文件或连接 `<TEST_HOST>` 等外部主机。
- 严禁安装任何软件或修改系统环境。

## 5. 约束
- 先执行 `git checkout --detach 271851c4cc81fd7ae85c3b9136a0bb3c21281417` 并核对 `git rev-parse HEAD`。
- 所有命令必须带 `timeout`；未知项标 `UNKNOWN`；结束确认 `git status --porcelain` 为空。

## 6. 验收标准（冻结）
运行以下命令退出码为 0：
```bash
test "$(git rev-parse HEAD)" = "271851c4cc81fd7ae85c3b9136a0bb3c21281417" && test -z "$(git status --porcelain)"
```
且最终回复完整包含第 3 节全部 4 大章节、全部源码结论带 `文件:行号`。
