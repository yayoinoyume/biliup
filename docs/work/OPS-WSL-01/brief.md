# 任务书：OPS-WSL-01（在 LAPTOP-PP66IJ89-WSL2 干净安装 Rust 编译环境）

- 编排主项目根绝对路径（Omarchy）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`（**注意：你在远端机器 `LAPTOP-PP66IJ89-WSL2` 运行，无法直接读写 Omarchy 路径，请将完整运维报告直接输出在最终回复中，由编排者落盘到 `docs/work/OPS-WSL-01/ops.md`**）
- 任务号：`OPS-WSL-01`
- 执行机器：`LAPTOP-PP66IJ89-WSL2`（`<SESSION_ID>`）
- 角色：`运维执行者`
- 用户已批准：用户已在本机配置好免密 `sudo`，并明确批准安装 `biliup` 编译所需工具链与系统构建依赖，要求“不要破坏系统，同时也不要四处乱放文件制造难以追踪清理的垃圾”。
- 冻结验收命令（SHA256: `7a960570e4a7b95754b17540ea213304e3937bb2195e0ea2d1976cb573d31c45`）：
  ```bash
  sudo -k && sudo -n true && rustc --version && cargo --version && cmake --version && pkg-config --modversion sqlite3 && test -f /usr/include/sqlite3.h && rg --version && g++ --version
  ```

## 1. 目标
在 `LAPTOP-PP66IJ89-WSL2`（Ubuntu 26.04 LTS）上，仅通过系统官方 `apt-get` 包管理器安装 `biliup` Rust workspace 编译与测试所需的最小依赖（`rustc`、`cargo`、`cmake`、`pkg-config`、`libsqlite3-dev`，以及缺失时的 `ripgrep`、`g++`），确保：
1. 全部新增软件 100% 由 `dpkg/apt` 统一管理追踪，提供精确新增包清单与一键卸载回滚命令；
2. 零散落临时文件、零系统配置修改、不执行任何 `curl | sh` 脚本；
3. 冻结验收命令全部退出码 0，为下一棒 `P0-01` 建造者就绪编译环境。

## 2. 证据
- 上轮 `P0-01` 建造者在 `LAPTOP-PP66IJ89-WSL2` 实测：系统为 Ubuntu 26.04 LTS（32 核 / 48GB / 923GB 可用），`rustc`/`cargo`/`rustup`/`cmake`/`pkg-config` 与 `/usr/include/sqlite3.h` 均缺失；`cc`/`gcc`/`make`/`perl` 存在；`apt-cache policy rustc cargo` 显示官方源已有 `1.93.1ubuntu1`（完整支持 Rust edition 2024 / resolver 3，且 `biliup` 仓库无 `rust-toolchain.toml`）。
- 用户反馈：已在 `LAPTOP-PP66IJ89-WSL2` 配置好免密 `sudo`（验证前必须先跑 `sudo -k` 清空凭证缓存再测 `sudo -n true` 避免假通过）。

## 3. 做什么
1. **免密验证与安装前基线快照**：
   - 执行 `timeout 30 bash -lc 'sudo -k && sudo -n true && sudo -n id'` 确认真正免密提权（若失败则立即停手并报 blocked，不得尝试任何绕过）。
   - 记录安装前磁盘空间 `df -h /`，以及检查 `rustc cargo cmake pkg-config rg g++ cc make perl` 与 `/usr/include/sqlite3.h` 现状。
   - 在内存变量中抓取安装前已安装包列表（`dpkg-query -W -f='${Package}\t${Version}\n' | sort`），**不要在磁盘上遗留快照文件**（若使用临时文件必须放在 `mktemp -d` 中并在结束前删除且验证已删除）。
2. **最小化 apt 安装（仅装缺失项）**：
   - 按实际缺失情况确定待装清单：核心必需 `rustc cargo cmake pkg-config libsqlite3-dev`；若 `rg` 不存在则追加 `ripgrep`；若 `g++` 不存在则追加 `g++`。
   - 使用 `DEBIAN_FRONTEND=noninteractive timeout 300 sudo apt-get update` 和 `DEBIAN_FRONTEND=noninteractive timeout 600 sudo apt-get install -y --no-install-recommends <待装包列表>` 完成安装。
   - 严禁运行 `apt-get upgrade` / `dist-upgrade` / `full-upgrade` / `autoremove`。
3. **清理包缓存与零垃圾核查**：
   - 执行 `timeout 60 sudo apt-get clean` 清理 `/var/cache/apt/archives` 缓存包。
   - 用 `mktemp -d` 建一个临时目录做极简 `rustc` 单文件编译运行冒烟（验证编译器和链接器端到端可用），完成后**立刻 `rm -rf "$TMPDIR"`** 并验证 `test ! -e "$TMPDIR"`。
   - 核查 `$HOME` 下未生成多余散落脚本/tarball/临时目录。
4. **对比包差异、执行冻结验收并输出完整报告**：
   - 对比安装前后 `dpkg-query`，整理出**精确新增包清单**（区分手动指定包与自动拉入依赖包及版本），并给出准确的一键卸载命令（`sudo apt-get purge --auto-remove <手动指定包列表>`）。
   - 原样运行冻结验收命令（SHA256: `7a960570e4a7b95754b17540ea213304e3937bb2195e0ea2d1976cb573d31c45`）并保留完整原始输出与退出码。
   - 在最终回复中完整提供：
     1. 执行结果（`SUCCESS` 或 `BLOCKED`）；
     2. 精确新增包清单与一键清理卸载命令；
     3. 安装前后 `df -h /` 对比与零垃圾自检结果；
     4. 冻结验收命令完整原始输出与退出码。

## 4. 不许碰
- 严禁修改、删除或覆盖任何系统已有配置文件（`/etc/sudoers*`、`/etc/apt/*`、`/etc/fstab`、`~/.bashrc`、`~/.profile` 等）；
- 严禁执行 `apt-get upgrade` / `dist-upgrade` / `full-upgrade` / `autoremove`；
- 严禁执行 `curl | sh`、严禁安装 `rustup`、Docker 镜像、snap、flatpak 或任何非 `apt` 托管软件；
- 严禁触碰任何代码仓库目录、`~/.lody` 内其他会话文件、`.env*` 或任何凭据文件；
- 严禁向任何目录遗留临时文件、脚本或构建垃圾。

## 5. 约束
- 所有命令必须带 `timeout`（如 `timeout 300` / `timeout 600`）；
- 严禁删改任何非本次创建的目录或文件；
- 如遇 `apt` 锁冲突、依赖冲突或 `sudo -n` 失败，立即停止并原样报告，绝不强行绕过或破坏系统状态。

## 6. 验收标准
1. 在 `LAPTOP-PP66IJ89-WSL2` 上原样运行冻结验收命令（SHA256: `7a960570e4a7b95754b17540ea213304e3937bb2195e0ea2d1976cb573d31c45`）：
   ```bash
   sudo -k && sudo -n true && rustc --version && cargo --version && cmake --version && pkg-config --modversion sqlite3 && test -f /usr/include/sqlite3.h && rg --version && g++ --version
   ```
   所有子命令退出码均为 0；`rustc` 与 `cargo` 版本 ≥ 1.85；`pkg-config --modversion sqlite3` 返回有效版本号；`/usr/include/sqlite3.h` 存在。
2. 最小 `rustc` 编译冒烟通过且临时目录已彻底删除（`test ! -e "$TMPDIR"` 退出码 0）。
3. 报告包含精确新增 apt 包清单、磁盘前后对比、一键卸载命令与零垃圾核查证据。
