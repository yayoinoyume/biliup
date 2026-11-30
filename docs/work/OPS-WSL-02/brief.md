# 任务书：OPS-WSL-02

- 主项目根绝对路径（仅作台账与任务追踪参考，本任务不改动任何代码仓库）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
- 目标执行机器：`LAPTOP-PP66IJ89-WSL2`（machineId: `<SESSION_ID>`）
- 任务号：`OPS-WSL-02`
- 角色：运维执行者
- 允许操作范围：仅限在 `LAPTOP-PP66IJ89-WSL2` 卸载此前 `apt` 安装的 6 个旧版 Rust 包，并以官方 `rustup` 在当前用户目录（`~/.rustup`、`~/.cargo`）安装最新稳定版 Rust（`--no-modify-path`）
- 产物落点：你直接在本会话最终回复中输出完整结构化运维报告（编排者收到后归档至 `docs/work/OPS-WSL-02/ops.md`）
- 用户已批准范围：用户已于 2026-11-23 明确批准在 `LAPTOP-PP66IJ89-WSL2` 上执行以下两条完整命令：
  1. `sudo apt-get purge -y rustc cargo rustc-1.93 cargo-1.93 libstd-rust-1.93 libstd-rust-1.93-dev`
  2. `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain stable --no-modify-path`

## 1. 目标
将 `LAPTOP-PP66IJ89-WSL2` 上的 Rust 工具链从 Ubuntu `apt` 旧版 `1.93.1` 干净替换为官方 `rustup` 稳定版（要求 `rustc >= 1.95`），同时完好保留 `OPS-WSL-01` 安装的 `cmake`、`pkg-config`、`libsqlite3-dev` 以及既有的 `rg`、`g++`，确保：
1. 先精准卸载 6 个 `apt` Rust 包且 0 连带误删其他包；
2. `rustup` 仅写入 `~/.rustup` 与 `~/.cargo`，不改动 `~/.bashrc`、`~/.profile`、`~/.zshrc` 或任何 `/etc` 系统配置；
3. 零散落临时文件，提供精确一键卸载回滚命令，且冻结验收命令全链路退出码 0。

## 2. 证据
- `OPS-WSL-01` 在 `LAPTOP-PP66IJ89-WSL2`（Ubuntu 26.04 LTS）通过 `apt` 安装了 18 个包，其中包括 6 个 Rust 相关包：`rustc`、`cargo`、`rustc-1.93`、`cargo-1.93`、`libstd-rust-1.93`、`libstd-rust-1.93-dev`（`1.93.1`），以及 `cmake`、`pkg-config`、`libsqlite3-dev` 等。
- `P0-01` 建造者在未改动基线 `98370ec7` 上实测 `cargo check --locked --workspace --all-targets` 退出码 `101`：17 个依赖（`hua0512/rust-srec@dcdb80ee` 系列 16 个 + `sysinfo@0.39.6`）硬要求 `rustc >= 1.95`；强行加 `--ignore-rust-version` 试编报 `sysinfo` 使用 1.93 中未稳定的 `cfg_select!`（16 个 E0658），物理上无法在 1.93.1 编译。
- Ubuntu 26.04 官方 `apt` 仓库最高版本仅为 `1.93.1ubuntu1`，因此用户已批准改用官方 `rustup` 安装最新稳定版 Rust。

## 3. 做什么
1. **变更前验证与基线快照**：
   - 执行 `timeout 30 bash -lc 'sudo -k && sudo -n true && sudo -n id'` 验证真免密提权（若失败立即停手报 `BLOCKED`，严禁绕过）。
   - 记录变更前 `df -h /`，以及 `~/.bashrc`、`~/.profile`、`~/.zshrc`、`~/.bash_profile`（凡存在的文件）的 `sha256sum`，用于变更后证明零配置修改。
   - 检查 `~/.cargo`、`~/.rustup` 当前状态（是否已存在）。
2. **精准卸载 apt 旧版 Rust（先 `-s` 试运行核对）**：
   - 先运行 `timeout 60 apt-get purge -s rustc cargo rustc-1.93 cargo-1.93 libstd-rust-1.93 libstd-rust-1.93-dev`，逐行核对将移除的包列表：
     - **必须**仅移除上述 6 个包，不得连带移除 `cmake`、`pkg-config`、`libsqlite3-dev`、`g++`、`libauplugin1`、`libauparse0t64` 或任何其他包；若试运行出现任何额外待删包，立即停手并原样报 `BLOCKED`。
   - 核对无误后执行：
     `DEBIAN_FRONTEND=noninteractive timeout 300 sudo apt-get purge -y rustc cargo rustc-1.93 cargo-1.93 libstd-rust-1.93 libstd-rust-1.93-dev`
   - 验证 `test ! -e /usr/bin/rustc && test ! -e /usr/bin/cargo`。
3. **按用户批准命令安装官方 rustup 稳定版**：
   - 执行：
     `timeout 600 bash -lc "curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain stable --no-modify-path"`
   - 若下载失败、超时或校验异常，立即停手并原样报 `BLOCKED`（不擅自更换未批准下载源或安装其他组件）。
4. **冒烟测试、零污染与零垃圾自检**：
   - 在 `mktemp -d` 中创建最小 `hello.rs`，用 `PATH="$HOME/.cargo/bin:$PATH" rustc -O hello.rs -o hello && ./hello` 验证端到端编译运行，随即执行 `rm -rf "$TMPDIR"` 并验证 `test ! -e "$TMPDIR"`。
   - 再次计算 `~/.bashrc`、`~/.profile`、`~/.zshrc`、`~/.bash_profile`（存在项）的 `sha256sum`，与变更前逐一比对确认完全一致。
   - 检查 `du -sh ~/.rustup ~/.cargo`、变更后 `df -h /` 与磁盘净变化，核查 `$HOME` 无其他散落文件、`/tmp` 无本次遗留目录或文件、`/etc` 无手动配置修改。
   - 提供精确一键完全卸载命令（如 `~/.cargo/bin/rustup self uninstall -y` 及确认清理 `~/.cargo`/`~/.rustup`）。
5. **执行冻结验收命令并输出完整报告**：
   - 先校验所运行命令的 SHA256 与本任务书一致（`b32bcc7e9dc5b9b012c21aa34d943f8c4a6828342f923503000ce8d6010e7203`），再原样运行冻结验收命令并保留完整原始输出与退出码。
   - 最终回复必须包含：
     1. 执行结论（`SUCCESS` 或 `BLOCKED`）；
     2. `apt-get purge -s` 与实际卸载核对（精确 6 包，0 连带删除）；
     3. `rustup` 工具链版本、`~/.rustup` + `~/.cargo` 空间占用、前后 `df -h /` 对比与一键卸载命令；
     4. shell 配置文件前后 `sha256sum` 对比表与零垃圾自检证据；
     5. 冻结验收命令完整原始输出与退出码。

## 4. 不许碰
- 严禁修改、覆盖或追加任何 shell 启动脚本或系统配置（`~/.bashrc`、`~/.profile`、`~/.zshrc`、`~/.bash_profile`、`/etc/sudoers*`、`/etc/apt/*`、`/etc/profile*` 等）；
- 严禁运行 `apt-get autoremove`、`apt-get upgrade`、`dist-upgrade` 或 `full-upgrade`；
- 严禁卸载或改动 `cmake`、`pkg-config`、`libsqlite3-dev`、`g++`、`ripgrep`；
- 严禁安装任务书批准清单之外的任何软件包、组件或额外工具链；
- 严禁触碰任何代码仓库目录、`~/.lody` 内其他会话文件、`.env*` 或凭据文件；
- 严禁遗留临时文件、脚本或构建垃圾。

## 5. 约束
- 所有命令必须带明确 `timeout`（如 `timeout 30` / `timeout 300` / `timeout 600`）；
- 严禁删改任何非本次创建的临时目录或无关文件；
- 如遇网络错误、`apt` 锁冲突、意外连带删除或 `sudo -n` 失败，立即停止并原样汇报 `BLOCKED`，不擅自绕过。

## 6. 验收标准
1. 在 `LAPTOP-PP66IJ89-WSL2` 上原样运行冻结验收命令（SHA256: `b32bcc7e9dc5b9b012c21aa34d943f8c4a6828342f923503000ce8d6010e7203`）：
   ```bash
   test ! -e /usr/bin/rustc && test ! -e /usr/bin/cargo && PATH="$HOME/.cargo/bin:$PATH" rustc --version && PATH="$HOME/.cargo/bin:$PATH" cargo --version && PATH="$HOME/.cargo/bin:$PATH" rustup --version && PATH="$HOME/.cargo/bin:$PATH" rustc --version | awk '{split($2,v,"."); exit !(v[1]+0>1 || (v[1]+0==1 && v[2]+0>=95))}' && cmake --version && pkg-config --modversion sqlite3 && test -f /usr/include/sqlite3.h && rg --version && g++ --version
   ```
   所有子命令退出码均为 0（证明 `/usr/bin/rustc` 与 `/usr/bin/cargo` 已清除、`~/.cargo/bin/rustc` 版本 ≥ 1.95、`cargo` 与 `rustup` 可用、`cmake`/`sqlite3`/`/usr/include/sqlite3.h`/`rg`/`g++` 全部完好）。
2. 最小 `rustc` 编译运行冒烟通过且临时目录已彻底删除（`test ! -e "$TMPDIR"` 退出码 0）。
3. shell 配置文件前后 `sha256sum` 100% 一致，`$HOME` 仅新增 `~/.rustup` 和 `~/.cargo`，`/tmp` 无遗留文件，且报告提供精确一键卸载命令。
