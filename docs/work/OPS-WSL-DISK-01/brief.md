# OPS-WSL-DISK-01 任务书：LAPTOP-PP66IJ89-WSL2 300GB 磁盘占用纯只读普查与安全清理方案

## 1. 背景与硬纪律（绝对遵守）
- 用户反馈 `LAPTOP-PP66IJ89-WSL2` 机器上磁盘已消耗约 **300GB**，急需查明来源并制定**绝对安全、不破坏系统或工作环境**的清理方案及后续防爆盘机制。
- **本任务为 100% 纯只读普查与方案设计**：
  - **严禁删除、移动、修改、清理任何文件或目录**（严禁执行 `rm`、`cargo clean`、`git worktree remove`、`git gc` 等任何写/删操作）！
  - 只允许使用只读诊断命令（如 `df -h`、`du -sh`、`ls`、`find`、`git worktree list`、`git status`、`git branch` 等），且每条命令务必设置超时避免卡死。

## 2. 本流水线在 WSL2 上的会话归属清单（精确区分归档 vs 保留）
- **必须保护、绝不可动的核心保留项**：
  1. 当前仍在等待 r3 返工的 `P2-01` 建造者会话：`<SESSION_ID>`（分支 `task/phase2/P2-01`，最新提交 `e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`）
  2. git 共享主仓库/裸仓对象库（如 `~/.lody/repos/github---yayoinoyume---biliup` 的主仓库 `.git`、所有本地分支与对象）
  3. Rust 工具链与下载源缓存（`~/.rustup`、`~/.cargo/bin`；评估 `~/.cargo/registry` 与 `~/.cargo/git` 体积但不建议盲删，可列出体积供权衡）
  4. 其他非本流水线项目目录、用户个人文件、系统文件、凭据/配置（如 `~/.config`、`~/.ssh` 等）
- **本流水线已在 Lody 归档、无后续复用价值的 WSL2 历史子代理会话 ID（共 29 个）**：
  - `<SESSION_ID>`（P2-01 r2 并发停机只读审查）
  - `<SESSION_ID>`（P2-01 提交只读审查：并发停机安全与状态缓存）
  - `<SESSION_ID>`（biliup-relay@574db234 API/权限/接线接入点只读摸底）
  - `<SESSION_ID>`（P1-05 冻结验收独立放行：biliup-relay 收官卡）
  - `<SESSION_ID>`（P1-05 runtime.rs 迁入与 RelayService 停机只读复审）
  - `<SESSION_ID>`（P1-05 迁入 runtime.rs 并接通 RelayService 生命周期）
  - `<SESSION_ID>`（P1-05 静态审查：runtime.rs 迁入与 RelayService 生命周期接线）
  - `<SESSION_ID>`（P1-04 独立放行验收：FFmpeg与优先级引擎迁入核验）
  - `<SESSION_ID>`（审查 P1-04 FFmpeg 与优先级引擎迁入）
  - `<SESSION_ID>`（迁入 FFmpeg 推流与优先级引擎模块至 biliup-relay）
  - `<SESSION_ID>`（P1-03 放行验收：冻结命令与 websub 端口竞态稳定性复验）
  - `<SESSION_ID>`（r3 复审：youtube_websub 端口重试测试修复）
  - `<SESSION_ID>`（P1-03 迁入 bilistream C 组多平台直播源插件至 biliup-relay）
  - `<SESSION_ID>`（P1-03 biliup-relay 冻结命令独立放行验收）
  - `<SESSION_ID>`（r2 复审 P1-03：winapi 阻塞项与 storage 对称比较核查）
  - `<SESSION_ID>`（审查 P1-03 分支代码与安全合规）
  - `<SESSION_ID>`（P1-02 biliup-relay 验收：核对冻结指纹并串行跑 cargo 测试）
  - `<SESSION_ID>`（P1-02 r2 独立审查：复核 P1-1 软链修复与顺修项）
  - `<SESSION_ID>`（P1-02 迁入B站直播控制与弹幕命令体系并修复存储重启硬门槛）
  - `<SESSION_ID>`（P1-02 只读代码审查：B组弹幕直播迁入与存储重启硬门槛 diff 审查）
  - `<SESSION_ID>`（P1-01 放行验收：冻结测试复现与 PASS/FAIL 裁决）
  - `<SESSION_ID>`（审查 P1-01 加密存储与B站桥接改动）
  - `<SESSION_ID>`（迁移 bilistream 加密存储、配置、事件与 A 组插件至 biliup-relay 并新增 B 站账号桥接 P1-01）
  - `<SESSION_ID>`（INV-P1-B：biliup B站账号凭据结构与依赖/编译机只读取证）
  - `<SESSION_ID>`（P0-01 提交冻结 cargo 验收命令独立实测与白名单核查）
  - `<SESSION_ID>`（P0-01 relay 底座提交只读审查）
  - `<SESSION_ID>`（P0-01 搭建 biliup-relay 底座并拆解 TLS 与 SQLite 依赖雷）
  - `<SESSION_ID>`（卸载 apt 旧版 Rust 并安装 rustup 稳定版）
  - `<SESSION_ID>`（OPS-WSL-01：WSL2 apt 安装 Rust 编译环境）

## 3. 必查清单与交付内容（请在最终回复中给出完整报告）
1. **全局磁盘现状**：`df -h` 与 `/`、`/home/<user>`、`/tmp` 一级大目录 Top 10 占用。
2. **`~/.lody` 详细拆解**：
   - 逐一列出 `~/.lody/repos/` 下各仓库大小；
   - 重点拆解 `github---yayoinoyume---biliup/worktrees/` 下每个 worktree 的大小、其中 `target/` 与 `node_modules/` 与 `out/` 各占多少、以及它对应「上述已归档会话 / 保留会话 `<SESSION_ID>` / 非本流水线会话」中的哪一类、是否有未提交改动或独占分支；
   - 检查 `git worktree list` 与磁盘目录的对应关系，确认清理旧 worktree 或旧 `target/` 是否会影响共享 git 对象库和 `task/phase2/P2-01`（`e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`）。
3. **Rust / Node / 临时目录拆解**：`~/.cargo`、`~/.rustup`、`~/.npm`、`~/.cache`、`/tmp` 各自占用多少 GB。
4. **分级安全清理方案（给用户确认后才由运维执行者实施）**：
   - **A 级（极安全、立即可清）**：例如已归档旧会话 worktree 里的 `target/`、`node_modules/`、`out/` 或已确认无未提交改动的已归档 worktree，算清预计可释放多少 GB，给出**逐条精确命令**和**保护/校验条件**；
   - **B 级（可选清理，权衡编译耗时）**：例如保留会话的 `target/` 增量缓存或 `~/.npm` 缓存等；
   - **C 级（绝对禁止触碰）**：明确列出受保护路径。
5. **后续防爆盘工程机制建议**：
   - 结合本机目录与 Lody worktree 机制，给出最稳妥、不引发并发锁冲突、又不每次从零编译的防爆盘方案（例如：为建造者/放行者配置统一 `CARGO_TARGET_DIR` 还是任务结束前自动执行 `cargo clean` / 删除本 worktree `target/`、如何安全处理 `node_modules/` 复用或清理）。
