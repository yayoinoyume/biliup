只读普查已经完成，没有删除或修改任何文件。

---

# OPS-WSL-DISK-01 只读普查报告

## 结论先行（三句话）

1. **“300GB”并不存在 WSL 内部**：WSL 根文件系统实际只用了 **59G**（共 1007G，占用率 7%）。330G 是 Windows 磁盘上的一个虚拟磁盘文件 `D:\WSL\Ubuntu-26.04\ext4.vhdx`，它只会增大、不会缩小。
2. **任务书的核心假设不成立**：29 个已归档会话的 worktree 早已不存在。`worktrees/` 下只剩 **1 个** worktree，而且它正是必须保护的 P2-01 保留会话。**A 级可释放空间 = 0 GB**。
3. 真正能回收空间的动作只有一个：**在 Windows 侧压缩 vhdx**，预期可回收约 **255–265 GB**。代价是必须先执行 `wsl --shutdown`，这会终止本机全部 Lody 会话。

---

## 1. 磁盘现状

| 项 | 实测 | 说明 |
|---|---|---|
| WSL `/dev/sde` | 1007G 容量 / **59G 已用** / 898G 可用 / 7% | 真实数据量 |
| `/dev/sde` inode | 808,841 / 67,108,864（2%） | 无 inode 风险 |
| **`D:\WSL\Ubuntu-26.04\ext4.vhdx`** | **354,430,222,336 B = 330 GiB** | ← 问题根源 |
| D 盘 | 956G / 705G 已用 / 252G 可用 / 74% | 330G 是最大的单一文件 |
| C 盘 | 953G / 278G / 30% | 正常 |
| 内存 / 负载 | 46G 总量，5.1G 已用；load 0.26 / 32 核 | 健康 |
| 内核 / 发行版 | 6.18.58.1-microsoft-standard-WSL2 / Ubuntu 26.04 LTS / WSL 3.0.5.0 | — |

**膨胀量 ≈ 330 − 59 = 271 GiB**，是历史编译产物删除后、vhdx 未回收的块。

### 一级目录 Top（`/home/<user>` 合计 56G）

```
28G  .lody          ← 主目标
8.0G projects
3.6G .codex
2.9G .local
2.0G .arduino15
1.7G .npm           1.7G .nvm
1.5G miniforge3     1.2G .cache
600M .rustup        565M .cargo       173M /tmp (tmpfs, 不占盘)
```

---

## 2. `~/.lody` 拆解（28G）

| 目录 | 大小 |
|---|---|
| `repos/` | **23G** |
| └ `github---yayoinoyume---biliup` | **22G**（占全部 repos 的 96%） |
| `agent-binaries/` | 2.0G（pi 387M / claude-code 682M / codex 949M） |
| `dsh/` | 1.1G |
| `npm-cache/` | 960M（其中 `_npx` 935M） |
| `loro-repo/` | 950M |
| `chats/` | 283M（55 个会话；单个 `4090db2e…` 独占 201M） |
| `runtimes/` 39M、`logs/` 6.1M | — |

### biliup 仓库 22G 构成

| 项 | 大小 | 备注 |
|---|---|---|
| `bare.git/` | **22M** | 14,572 个对象，pack 17.54 MiB，1 个 pack；`count-objects` 显示 0 garbage |
| `worktrees/` | **22G** | **只有 1 个目录** |
| `.work/` `.cache/` `docs/` | < 100K | 运行记录 + P2-01 报告 |

### 唯一的 worktree：`<SESSION_ID>`（22G）

| 路径 | 大小 | 类别 |
|---|---|---|
| `target/` | **21G** | 构建产物 |
| └ `target/debug/build/` | **14G** | build script 产物（含 6 个 1GB+ 的 biliup-cli 输出） |
| └ `target/debug/incremental/` | **7.4G** | 纯增量缓存 |
| `node_modules/` | 869M | 前端依赖 |
| `.next/` | 172M | Next.js 构建 |
| `out/` | 18M | 产物 |
| 全部源码（crates/app/tauri-app/public/resources/docs/scripts/schemas/npm/licenses/.github） | **约 25M** | — |

---

## 3. 任务书假设被证伪 + 保护项核验

**29 个已归档会话的 worktree：一个都不存在。** 实测 `biliup/worktrees/` 下仅有 1 个子目录。Lody 在归档会话时会移除其 worktree。

**保留会话 `7ac1e419` 核验（全部 PASS）**：

| 检查 | 结果 |
|---|---|
| 会话状态 | `archived=false`，`executionState=idle`，`live.working=false`，machine `online`，observation `fresh`（07:23:14Z） |
| 分支 / HEAD | `task/phase2/P2-01` / `e3d9ff2` ✅ 与任务书一致（`e3d9ff21954a78be1ded9f9e15c86a559a1e61a6`） |
| 未提交改动 | `git status --porcelain` **0 项** |
| stash | 空 |
| `.git` 文件 | `gitdir: ../../bare.git/worktrees/<SESSION_ID>`（224K） |
| `git worktree list` | 裸仓无法在父目录执行（`fatal: not a git repository`），已改在 worktree 内执行成功 |
| 忽略规则 | `target`(.gitignore:48) / `/node_modules`(:34) / `out`(:46) / `.next`(:45) 全部匹配 |
| 运行中进程 | **无** cargo / rustc 进程（`pgrep` 唯一命中是本次普查自身的 `git check-ignore`，误匹配） |

**结论：删除任何 target/node_modules 都不会影响 git 对象库，也不会产生脏工作区；但它会摧毁 r3 返工所需的编译缓存。**

补充：`bare.git` 里 13 个 `review/*` 与 `session/*` 分支全部指向同一 commit `98370ec`（= master），是 Lody 建 branch 后未提交就归档留下的空 ref，占用 0 字节，无需处理。

---

## 4. 分级清理方案

### A 级（极安全、立即可清）→ **0 GB**

范围内的 A 级清理项不存在。剩下能算 A 级的只有 `.lody/npm-cache/_logs`（708K）和 tmpfs 的 `/tmp`（173M，重启自清），都不值得动手。

> 如果按任务书原计划去清“29 个已归档 worktree”，会发现无目录可清——这不是遗漏，是事实。

### B 级（可选，回收 WSL 内部空间；**回收不到 D 盘**）

| # | 对象 | 释放 | 代价 | 执行时机 |
|---|---|---|---|---|
| B1 | `<WT>/target/debug/incremental` | 7.4G | 下次编译失去增量缓存，`build/` 仍可用 | P2-01 r3 结束**后** |
| B2 | `<WT>/target`（整个） | 21G | 全量重编 20–40 分钟 | 验收 PASS 且合入后 |
| B3 | `<WT>/node_modules .next out` | 1.06G | 需重新 `npm ci` + build | 同上 |
| B4 | `.lody/chats/<SESSION_ID>` | 201M | 丢失该会话历史 | 用户确认该会话可弃 |
| B5 | `.codex/packages/` 旧版本（0.166.0 等） | ~2.5G | 需重新下载 | 用户确认 |
| B6 | `.local/share/claude/versions/2.1.329` 等旧版 | ~0.8G | 同上 | 用户确认 |
| B7 | `projects/rungic-munch-build-kit` | 4.9G | **非本流水线**，须用户单独裁决 | — |
| B8 | `.lody/npm-cache/_npx` | 935M | 下次 npx 重下载 | 安全 |
| B9 | `.lody/agent-binaries` 旧版本 | 最多 2.0G | Lody fallback，**不维护**（按 agent 规则跳过） | 不建议 |

B1–B3 的精确命令（`WT` 为上面那个 worktree 绝对路径，需在确认会话 idle 后执行）：

```bash
WT=/home/<user>/.lody/repos/github---yayoinoyume---biliup/worktrees/<SESSION_ID>
# 保护校验：必须干净且分支正确，两条都通过才执行后面的 rm
git -C "$WT" status --porcelain | wc -l        # 必须输出 0
git -C "$WT" rev-parse --abbrev-ref HEAD       # 必须输出 task/phase2/P2-01
pgrep -f 'cargo|rustc' || echo "no build running"

rm -rf "$WT"/target/debug/incremental          # B1
rm -rf "$WT"/target                            # B2
rm -rf "$WT"/node_modules "$WT"/.next "$WT"/out # B3
```

### C 级（绝对禁止触碰）

- `bare.git/` 整个目录（含 `worktrees/7ac1e419…/` 元数据）——**删了会话分支和提交全丢**
- `<WT>` 内全部源码：`crates/ app/ tauri-app/ public/ resources/ docs/ scripts/ schemas/ npm/ licenses/ .github/` 及根文件
- `<WT>/.git`（指向 bare.git 的唯一链接）
- `~/.rustup`、`~/.cargo/bin`（565M + 600M，工具链本体）
- `~/.ssh`、`~/.config`、`~/.nowledge-mem`、`~/.lody/*.json` / `*.sqlite3` / `locks/`
- 所有其他 `projects/*` 目录、`miniforge3`、`.nvm`
- 任何正在运行的 Lody 会话目录

---

## 5. 真正解决问题：vhdx 压缩（C 级风险操作，需用户确认）

根因确认：`/etc/wsl.conf` **没有** `[experimental] sparseVhd=true`，因此 vhdx 不是稀疏文件，删除文件不会缩小它。`/` 已挂载 `discard`，`lsblk -D` 显示 DISC-MAX 4G，说明 discard 通道正常，缺的只是 Windows 侧回收。

### 步骤（需要 Windows 管理员 PowerShell）

```powershell
# 1. 先在 WSL 内执行（需要 root）：告诉 vhdx 哪些块已空闲
wsl -u root -e fstrim -av

# 2. 关闭所有 Lody 会话 → 关闭整个 WSL
wsl --shutdown

# 3. 方案 A（WSL 3.0 原生，推荐）
wsl --manage Ubuntu-26.04 --set-sparse true

#    方案 B（备选，无需 Hyper-V 模块）
diskpart
  select vdisk file="D:\WSL\Ubuntu-26.04\ext4.vhdx"
  attach vdisk readonly
  compact vdisk
  detach vdisk
exit

# 4. 根治：/etc/wsl.conf 追加后重启（后续删除即自动回收）
#    [experimental]
#    sparseVhd=true
```

预期结果：vhdx 从 330G 降至 **约 65–80G**，D 盘可回收 **250–265G**。

### 风险（必须由用户拍板）

| 风险 | 说明 |
|---|---|
| **无备份空间** | 备份 vhdx 需要 330G，D 盘仅剩 252G。**不能原样备份。** |
| 可行替代备份 | `wsl --export Ubuntu-26.04 D:\wsl-backup.tar`（压缩后估计 30–50G，D 盘放得下）。**这是唯一安全路径**，必须先做。 |
| 中断范围 | `wsl --shutdown` 会杀掉本机全部 Lody 会话，包括编排者与建造者。**必须在 P2-01 r3 返工完成后**才做。 |
| 耗时 | **未验证**。330G 的 compact 可能 20–60 分钟，取决于 D 盘类型。本次只读普查无法实测。 |
| `--set-sparse` 对存量大 vhdx 的实际效果 | **未验证**。WSL 3.0.5.0 语法支持已确认，但压缩率与耗时需实机验证。 |

---

## 6. 防爆盘机制建议

1. **开启 `sparseVhd=true`**（根治）。这是唯一能让“删文件 = 退空间”自动成立的机制。
2. **不要给多个 worktree 共享 `CARGO_TARGET_DIR`**。理由：biliup 是 workspace + tauri-app + Next.js 的多分支仓库，各阶段 `Cargo.lock` 不同，共享 target 会让指纹失效、触发大量重编，反而更慢；且 cargo 的 build 目录锁会让并发建造者/放行者互相阻塞（`Blocking waiting for file lock`）。**维持「每 worktree 独立 target」现状**。
3. **派发建造者时设 `CARGO_INCREMENTAL=0`**（零侵入环境变量，不改仓库）。可省掉 `incremental/` 的 7.4G，代价是改一次代码就多编一点。对“一轮验收只编 2–3 次”的场景划算。
4. **任务生命周期清理**：编排者在会话 PASS 并合入后，按 B1→B3 顺序清理该 worktree 的 `target/node_modules/.next/out`，然后 `fstrim -av`。**清理前必须过那三条保护校验**。
5. **归档即清理**：Lody 归档时会移除 worktree，已验证（29 个都没了）。所以归档不是问题，问题是**活跃期不清理**。
6. **单会话体积监控**：`chats/4090db2e…` 单会话 201M，是其余会话的 40 倍，建议编排者留意异常膨胀的会话。

---

## 7. 需要用户决定的事项

1. **是否执行 vhdx 压缩？** 若同意，先做 `wsl --export` 备份（需 30–50G，D 盘够），再 `wsl --shutdown` + `--set-sparse true`。**必须等 P2-01 r3 返工完成**。
2. **B7 `projects/rungic-munch-build-kit` 4.9G** 是否属于可弃？不在本流水线范围。
3. **B4 `chats/4090db2e…` 201M** 会话是否可弃？
4. **B5/B6 旧版 codex / claude 二进制** 是否清理？
5. `wsl.conf` 加 `sparseVhd=true` 属修改现存配置，需按流程备份后由用户确认执行。

---

**本次操作性质**：100% 只读。未执行任何 `rm` / `cargo clean` / `git worktree remove` / `git gc`，未修改任何文件。所有命令均带超时，最长单条 3.7s。

**未做**：未普查 D 盘其余 375G（超出范围）；vhdx 压缩耗时与压缩率未实测（只读任务无法验证）；未验证 `--set-sparse` 对存量 330G vhdx 的实际行为。

> ponytail: 跳过了 D 盘全盘普查和非本流水线的 projects 深挖；风险是 vhdx compact 无法完整备份，必须先走 `wsl --export` 且必须等 r3 返工结束，否则会杀掉正在跑的建造者会话。