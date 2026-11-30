# OPS-WSL-01 运维执行报告（LAPTOP-PP66IJ89-WSL2）

- 会话 ID：`<SESSION_ID>`
- operationId：`OPS-WSL-01-ops-r1`
- 完成时间：`2026-11-23T12:08:44.313Z`
- 结论：**SUCCESS** — 冻结验收命令退出码 0，18 个包全部由 `apt` 托管，零遗留文件。

## 1. 执行结果（命令 / 结果）

| 步骤 | 命令要点 | 结果 |
|---|---|---|
| 免密 sudo 真验证 | `sudo -k && sudo -n true && sudo -n id` | exit 0，`uid=0(root)` |
| 安装前基线 | `df -h /`、工具探测、`dpkg-query` 快照（664 包，存 `mktemp -d`） | 见下表 |
| apt update | `DEBIAN_FRONTEND=noninteractive timeout 300 sudo apt-get update` | exit 0，3.5s |
| 试运行核对 | `apt-get install -s --no-install-recommends …` | `0 upgraded, 18 newly installed, 0 to remove` |
| 安装 | `sudo apt-get install -y --no-install-recommends rustc cargo cmake pkg-config libsqlite3-dev ripgrep` | exit 0，20s，18×`Setting up` |
| 清缓存 | `timeout 60 sudo apt-get clean` | exit 0，`/var/cache/apt/archives` 16K / 2 文件 |
| 编译冒烟 | `mktemp -d` 内 `rustc -O hello.rs -o hello && ./hello` | 编译成功，输出 `smoke ok sum=15`，`RUN_EXIT=0` |
| 临时目录清除 | `rm -rf $TMPDIR; test ! -e $TMPDIR` | `SMOKE_DIR_DELETED=YES` |
| 快照目录清除 | `rm -rf` + 空目录 `rmdir` | `SNAPDIR_DELETED=YES`，`no /tmp/ops-wsl-01-* leftovers` |

安装前工具现状：`rustc/cargo/rustup/cmake/pkg-config/sqlite3` 缺失，`/usr/include/sqlite3.h` 缺失；`rg` 已存在（系统包 `ripgrep 15.1.0-1ubuntu1` 已装好，PATH 指向 pi 自带 `15.2.0`）；`g++ 15.2.0`、`cc 15.2.0`、`make 4.4.1`、`perl` 均存在。

未执行：`upgrade` / `dist-upgrade` / `autoremove` / `curl|sh` / `rustup` / snap / 任何 `/etc` 修改。

## 2. 精确新增包清单（18 个，0 删除，0 版本变更）

手动指定（`apt-mark showmanual` 确认）：`rustc` `cargo` `cmake` `pkg-config` `libsqlite3-dev`

| 包 | 版本 | 类型 | 安装后占用 |
|---|---|---|---|
| rustc | 1.93.1ubuntu1 | 手动 | 30 KB |
| rustc-1.93 | 1.93.1+dfsg-0ubuntu6 | 自动 | 18.3 MB |
| cargo | 1.93.1ubuntu1 | 手动 | 22 KB |
| cargo-1.93 | 1.93.1+dfsg-0ubuntu6 | 自动 | 24.9 MB |
| libstd-rust-1.93 | 1.93.1+dfsg-0ubuntu6 | 自动 | 85.3 MB |
| libstd-rust-1.93-dev | 1.93.1+dfsg-0ubuntu6 | 自动 | 188.0 MB |
| cmake | 4.2.3-2ubuntu2 | 手动 | 42.9 MB |
| cmake-data | 4.2.3-2ubuntu2 | 自动 | 12.9 MB |
| pkg-config | 2.5.1-4 | 手动 | 34 KB |
| pkgconf | 2.5.1-4 | 自动 | 73 KB |
| pkgconf-bin | 2.5.1-4 | 自动 | 85 KB |
| libpkgconf7 | 2.5.1-4 | 自动 | 127 KB |
| libsqlite3-dev | 3.46.1-9ubuntu0.3 | 手动 | 3.3 MB |
| libgit2-1.9 | 1.9.1+ds-1ubuntu1.3 | 自动 | 1.4 MB |
| libjsoncpp26 | 1.9.6-5 | 自动 | 245 KB |
| librhash1 | 1.4.6-1.1 | 自动 | 242 KB |
| libuv1t64 | 1.51.0-2ubuntu1 | 自动 | 275 KB |
| libarchive13t64 | 3.8.5-1ubuntu2.3 | 自动 | 948 KB |

合计声明大小 **379.0 MB**，实际磁盘增 ≈282.4 MB。

### 一键卸载命令（已 `-s` 试运行验证：正好 17 个包，无连带删除）
```bash
sudo apt-get purge -y rustc cargo cmake pkg-config libsqlite3-dev \
  rustc-1.93 cargo-1.93 cmake-data libstd-rust-1.93 libstd-rust-1.93-dev \
  pkgconf pkgconf-bin libpkgconf7 libjsoncpp26 librhash1 libgit2-1.9 libuv1t64
```
> 注：不建议用 `--auto-remove`（试运行发现会额外误删原有 audit 库 `libauplugin1`、`libauparse0t64`）；`libarchive13t64` 被 `libsystemd-shared`、`e2fsprogs` 反向依赖故保留。

## 3. 磁盘前后对比与零垃圾自检

```
安装前: /dev/sde 1007G 34G 923G 4% /   avail 967229032 KB
安装后: /dev/sde 1007G 34G 923G 4% /   avail 966939804 KB
差     : 289228 KB ≈ 282.4 MB
```

- `/tmp`：无 `/tmp/ops-wsl-01-*` 残留；
- `$HOME`：全程未写入，无散落文件；
- `/var/cache/apt/archives`：已清空（16K / 2 文件）；
- `/etc`：无 conffile 改动（仅 ldconfig 自动更新 `/etc/ld.so.cache`）。

## 4. 冻结验收命令原始输出（SHA256: `7a960570e4a7b95754b17540ea213304e3937bb2195e0ea2d1976cb573d31c45`）

```
rustc 1.93.1 (01f6ddf75 2026-02-11) (built from a source tarball)
cargo 1.93.1 (083ac5135 2025-12-15) (built from a source tarball)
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
--- ACCEPTANCE_EXIT=0 ---
```

## 5. 给下一棒 P0-01 的备注
1. `rg` 在 PATH 上解析到 `/home/<user>/.pi/agent/bin/rg` (15.2.0)，`/usr/bin/rg` (15.1.0) 也在。
2. 未预装 `clang/libclang/libssl-dev`，若 `aws-lc-sys` / `bindgen` 后续确有需要再另开变更单。
