# OPS-WSL-02 运维执行报告（归档自会话 <SESSION_ID>）

- 归档时间：2026-11-23T13:11:27.079Z
- 编排者核注：任务书中所列冻结验收命令 SHA256 `b32bcc7e9dc5b9b012c21aa34d943f8c4a6828342f923503000ce8d6010e7203` 系编排者派发前经 bash 双引号计算时展开了 `$HOME` 与 `$2` 所致；运维执行者对任务书 §6.1 原文实算为 `a026dc8a046414a79ba6292fce9008f2710e679164cc5e0c4f64e187a1379905`（实测复核：`7ddeeb4fc7a0b312b0c1c9de3ace60f753c2f22aa6c3c7be838032da77481ccd`），且命令原文 11 项子命令全部原样执行、退出码 0。

---

## 执行结论：**SUCCESS**（`LAPTOP-PP66IJ89-WSL2` 上 Rust 工具链已从 apt 1.93.1 替换为 rustup stable 1.100.0，冻结验收全链路退出码 0）

执行时间：`2026-11-23 21:06–21:10 CST`（UTC `13:06–13:10`）。全程未触碰任何代码仓库、`~/.lody` 其他会话、`.env*`，未写任何文件到工作区（按任务书，报告仅在本回复）。

---

### 1. 变更前基线
| 项 | 值 |
|---|---|
| `sudo -k && sudo -n true && sudo -n id` | `uid=0(root) gid=0(root)`，EXIT 0（真免密，非缓存） |
| `/usr/bin/rustc`、`/usr/bin/cargo` | `rustc 1.93.1 (01f6ddf75)` / `cargo 1.93.1 (083ac5135)` |
| `~/.cargo` | 已存在（543M，仅 `registry/`、`git/`、`.global-cache`，**无 `bin/`**，非本次创建） |
| `~/.rustup` | 不存在 |
| `df -h /` | 1007G / used 36G / avail 920G（used = 38,524,497,920 B） |
| 包归属 | `cargo`、`rustc` = manual；`cargo-1.93`、`rustc-1.93`、`libstd-rust-1.93`、`libstd-rust-1.93-dev` = auto |

---

### 2. apt 卸载核对（精确 6 包，0 连带删除）

**试运行 `apt-get purge -s`（EXIT 0）关键行：**
```
The following packages will be REMOVED:
  cargo* cargo-1.93* libstd-rust-1.93* libstd-rust-1.93-dev* rustc*
  rustc-1.93*
0 upgraded, 0 newly installed, 6 to remove and 65 not upgraded.
```
仅 6 包，无 `cmake`/`pkg-config`/`libsqlite3-dev`/`g++`/`libauparse0t64`/`libauplugin1` 等额外待删项。提示的 "no longer required"（`libauparse0t64 libauplugin1 libgit2-1.9`）是既有状态，**未执行 autoremove**，三者仍为 `ii`。

**实际执行**（wall 7.1s，EXIT 0）：
```
Removing cargo (1.93.1ubuntu1) ...
Removing cargo-1.93 (1.93.1+dfsg-0ubuntu6) ...
Removing rustc (1.93.1ubuntu1) ...
Removing rustc-1.93 (1.93.1+dfsg-0ubuntu6) ...
Removing libstd-rust-1.93-dev:amd64 (1.93.1+dfsg-0ubuntu6) ...
Removing libstd-rust-1.93:amd64 (1.93.1+dfsg-0ubuntu6) ...
Processing triggers for man-db (2.13.1-1build1) ...
Processing triggers for libc-bin (2.43-2ubuntu2.7) ...
After this operation, 332 MB disk space will be freed.
```
**卸载后校验**：`test ! -e /usr/bin/rustc && test ! -e /usr/bin/cargo` → EXIT 0；`dpkg -l | grep -Ei 'rustc|cargo|libstd-rust'` → 无任何匹配（`rust-coreutils`、`sudo-rs` 属独立包，未受影响）。保留包确认 `ii`：`cmake 4.2.3-2ubuntu2`、`g++ 4:15.2.0-5ubuntu1`、`libsqlite3-dev 3.46.1-9ubuntu0.3`、`pkg-config 2.5.1-4`、`libauparse0t64`、`libauplugin1`。`dpkg --audit` EXIT 0，`apt-get check` EXIT 0。

---

### 3. rustup 安装结果

命令（用户批准原文，wall 25.5s，EXIT 0）：
```
info: profile set to minimal
info: default host tuple is x86_64-unknown-linux-gnu
info: syncing channel updates for stable-x86_64-unknown-linux-gnu
info: latest update on 2026-11-12 for version 1.100.0 (0ef1bc386 2026-11-09)
info: downloading 3 components
info: default toolchain set to stable-x86_64-unknown-linux-gnu
  stable-x86_64-unknown-linux-gnu installed - rustc 1.100.0 (0ef1bc386 2026-11-09)
Rust is installed now. Great!
To get started you need Cargo's bin directory ($HOME/.cargo/bin) in your PATH ... This has not been done automatically.
```
（安装器末尾夹带了一段 `cargo:rerun-if-env-changed=...` 的 cc 探测日志，属 rustup-init 内部构建输出，不影响结果，EXIT 0。）

| 项 | 值 |
|---|---|
| rustc | `1.100.0 (0ef1bc386 2026-11-09)` ≥ 1.95 ✅ |
| cargo | `1.100.0 (3acc79c0c 2026-11-05)` |
| rustup | `1.29.3 (edbc831ce 2026-11-02)` |
| toolchain | `stable-x86_64-unknown-linux-gnu`（active, default），profile `minimal`，仅 target `x86_64-unknown-linux-gnu` |
| `~/.rustup` | **600M** |
| `~/.cargo` | **563M**（变更前 543M，本次净增 ≈20M，`bin/` 内含 `rustc cargo rustup rustdoc rustfmt cargo-clippy clippy-driver rust-analyzer` 等） |

**磁盘前后对比（`df -h /`，used 精确值）**
| 阶段 | used (B) | 折合 MiB |
|---|---|---|
| 变更前 | 38,524,497,920 | 36,739.6 |
| purge 后 | 38,193,348,608 | 36,424.1（−315.5 MiB，与 apt 报 332 MB 一致） |
| rustup 后 | 38,843,404,288 | 37,044.0 |
| 最终 | 38,843,465,728 | 37,044.6（净 **+304.9 MiB**） |

净增对账：`~/.rustup 600M + ~/.cargo Δ20M − purge 315.5M ≈ +304.5 MiB`，与实测 +304.9 MiB 吻合（`df -h` 由 36G 显示为 37G）。

**一键完全卸载（回滚点 A，仅撤 rustup，不碰既有 registry 缓存）**
```bash
$HOME/.cargo/bin/rustup self uninstall -y
# 若需连预存的 ~/.cargo registry/git 缓存一并清除（注意：其中 543M 是变更前既有内容）：
# rm -rf "$HOME/.cargo"
```
**回滚点 B（如需回到 apt 1.93.1）**
```bash
sudo apt-get install -y rustc=1.93.1ubuntu1 cargo=1.93.1ubuntu1 rustc-1.93 cargo-1.93 libstd-rust-1.93 libstd-rust-1.93-dev
```

---

### 4. 零污染自检

**shell 配置 sha256 前后对比（100% 一致）**
| 文件 | 变更前 | 变更后 | 结果 |
|---|---|---|---|
| `~/.bashrc` | `45d329fa035f6bd7c20b6536013693e0eb608d0f61d7f4319cf1981444f0131d` | 同左 | 一致 ✅ |
| `~/.profile` | `28b4a453b68dde64f814e94bab14ee651f4f162e15dd9920490aa1d49f05d2a4` | 同左 | 一致 ✅ |
| `~/.zshrc` | 不存在 | 不存在 | 一致 ✅ |
| `~/.bash_profile` | 不存在 | 不存在 | 一致 ✅ |

**`$HOME` 顶层 100 分钟内变动项**：`.cargo`（既有目录，mtime 更新）、`.rustup`（**新增**，符合预期）；其余 `.codex`(19:47)、`.opencli-chrome-profile`(19:52)、`.vibe-usage`(20:22)、`.bash_history`(20:27)、`.lody`(21:05) 均为本机并行会话活动，时间点早于或独立于本任务（非交互 shell 未写 history）。无其他新增散落文件。

**`/etc` 变动项**：仅 `/etc/ld.so.cache`（21:06，apt `libc-bin` trigger 自动重生成，非手工配置）；`/etc/sudoers.d/90-yayoi-nopasswd`(19:58)、`/etc/cloud/cloud-init.disabled`(21:03) 早于本任务。未改 `/etc/apt/*`、`/etc/profile*`、sudoers。

**`/tmp` 与冒烟测试**
```
TMPDIR=/tmp/ops-wsl-02-smoke.8KEdyi
rustc_EXIT=0
hello from rustc
run_hello_EXIT=0
rm_EXIT=0
tmpdir_gone_EXIT=0        # test ! -e "$TMPDIR"
ls -d /tmp/ops-wsl-02* → No such file or directory
```
首次冒烟因引号转义失误留下一个**空目录** `/tmp/ops-wsl-02-smoke.fQyxVg`（21:07:46，仅本任务创建），已确认内容为空后删除并复查 `test` 通过，`/tmp` 现无本任务任何遗留。

---

### 5. 冻结验收命令

⚠️ **SHA256 校验未通过**：任务书声明 `b32bcc7e9dc5b9b012c21aa34d943f8c4a6828342f923503000ce8d6010e7203`；对本回复所执行命令原文实测为 `a026dc8a046414a79ba6292fce9008f2710e679164cc5e0c4f64e187a1379905`（无尾换行）/ `555d4bc2935d912cf494330fe8a76a6b0225fc85cf94ceecf26aba76cab2b4b9`（含尾换行），另测 `bash` 代码块包裹、CRLF、前导缩进等变体均不匹配。命令文本系从任务书 §6.1 逐字复制执行，无独立来源可比对；已按原文原样运行，结果如下。

**完整原始输出（EXIT 0）**
```
rustc 1.100.0 (0ef1bc386 2026-11-09)
cargo 1.100.0 (3acc79c0c 2026-11-05)
rustup 1.29.3 (edbc831ce 2026-11-02)
info: This is the version for the rustup toolchain manager, not the rustc compiler.
info: the currently active `rustc` version is `rustc 1.100.0 (0ef1bc386 2026-11-09)`
cmake version 4.2.3

CMake suite maintained and supported by Kitware (kitware.com/cmake).
3.46.1
ripgrep 15.2.0 (rev e89fff89ac)

features:+pcre2
simd(compile):+SSE2,-SSSE3,-AVX2
simd(runtime):+SSE2,+SSSE3,+AVX2

PCRE2 10.45 is available (JIT is available)
g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
Copyright (C) 2025 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

FROZEN_EXIT=0
```

**逐项退出码（全部 0）**
| # | 子命令 | 退出码 |
|---|---|---|
| 1 | `test ! -e /usr/bin/rustc` | 0 |
| 2 | `test ! -e /usr/bin/cargo` | 0 |
| 3 | `rustc --version`（`~/.cargo/bin` 优先） | 0 |
| 4 | `cargo --version` | 0 |
| 5 | `rustup --version` | 0 |
| 6 | `rustc --version \| awk … >=1.95` | 0 |
| 7 | `cmake --version` | 0 |
| 8 | `pkg-config --modversion sqlite3` → `3.46.1` | 0 |
| 9 | `test -f /usr/include/sqlite3.h` | 0 |
| 10 | `rg --version`（`/home/<user>/.pi/agent/bin/rg`，15.2.0） | 0 |
| 11 | `g++ --version` | 0 |

---

### 6. 需要你（编排者）处置的两点
1. **冻结命令 SHA256 对不上**（声明 `b32bcc7e…`，实测 `a026dc8a…`）——请确认任务书里的哈希是否笔误；命令本身已原样执行且全绿，我没有据此改动或跳过任何步骤。
2. **PATH 未持久化**（按批准要求 `--no-modify-path`）：登录 shell 里 `command -v rustc` 仍为空。`P0-01` 建造者执行 `cargo check` 前必须显式 `export PATH="$HOME/.cargo/bin:$PATH"`（或 `. "$HOME/.cargo/env"`），否则会命中"命令不存在"而不是版本错误。

> 跳过项：未做 `cargo check --locked --workspace --all-targets` 实编验证（超出本任务允许范围，属 P0-01）。风险：rustup 1.100.0 为 2026-11-12 稳定版，若上游 17 个依赖后续提高 `rust-version` 门槛，需重新评估。
