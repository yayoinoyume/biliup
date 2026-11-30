# TEST-01 运维任务书：<TEST_HOST> 构建并启动 biliup relay 测试实例

- 任务号：TEST-01
- 目标机器：<TEST_HOST>（Lody machineId `<SESSION_ID>`，SSH 用户 user）
- 目标仓库：`yayoinoyume/biliup`，分支 `feat/relay-integration`，提交 `3feace0996f5a3b633aef435e86bfeec0147d1f9`
- 归档目录（编排者本机，非目标机）：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/TEST-01/`
- 用户已批准：使用 <TEST_HOST> 机器与登录态做真实测试；仅限本任务范围。

## 1. 目标

在 <TEST_HOST> 上用一个**完全独立**的目录构建该分支，并启动一个**独立端口、独立数据目录**的测试实例，供用户浏览器完成首次配置向导。不得影响 <TEST_HOST> 上正在运行的生产 biliup。

## 2. 证据（已查实）

- 生产 biliup：pid 9771，cwd `/home/<user>/projects/tyra-bili/biliup-work`，监听 `127.0.0.1:19159` 与 `0.0.0.0:19160`。
- 工具：Rust 1.99.1（`/home/<user>/.cargo/bin`，PATH 未加载）、node v26.13.1、npm 11.20.0、git 2.47.3、ffmpeg 已装；**无** docker / deno / streamlink。
- 资源：8 核、15G 内存、根分区约 22G 可用。
- 网络：GitHub 可达；远端 `feat/relay-integration` = `3feace0996f5a3b633aef435e86bfeec0147d1f9`。
- <TEST_HOST> 的 Tailscale 地址：`<TEST_HOST_IP>`。

## 3. 做什么（按顺序）

1. **预检**：确认根分区可用空间 ≥ 18G、`git ls-remote` 能拿到上述 SHA、`~/.cargo/bin/cargo` 可执行。任一不满足立即停止并汇报。
2. **取代码**：`mkdir -p ~/biliup-relay-test`，`git clone --depth 1 --branch feat/relay-integration https://github.com/yayoinoyume/biliup.git ~/biliup-relay-test/src`，核对 `git rev-parse HEAD` 精确等于上述 SHA。
3. **构建前端**：`export PATH="$HOME/.cargo/bin:$PATH"`；在 src 下 `timeout 600 npm ci`、`timeout 600 npm run build`，确认 `out/relay.html` 等 6 个文件存在且非空。
4. **构建后端**：`timeout 3600 cargo build --release -p biliup-cli --bin biliup`。记录耗时、磁盘前后、最终二进制 sha256。
5. **准备独立运行目录**：`mkdir -p ~/biliup-relay-test/run ~/biliup-relay-test/keys`；密钥文件固定为 `/home/<user>/biliup-relay-test/keys/relay.key`（必须在 data 目录之外）。
6. **启动**：
   ```bash
   cd ~/biliup-relay-test/run
   BILISTREAM_KEY_FILE=/home/<user>/biliup-relay-test/keys/relay.key \
     nohup ~/biliup-relay-test/src/target/release/biliup server \
       --bind <TEST_HOST_IP> --port 19259 --relay-listen off --auth \
       > ~/biliup-relay-test/run/server.log 2>&1 &
   ```
   若 `--bind <TEST_HOST_IP>` 失败，退回 `--bind 127.0.0.1`，并在报告中写明需要 SSH 隧道。
7. **自测**：
   - `ss -ltnp | grep 19259` 确认监听地址；
   - `curl -s -o /dev/null -w '%{http_code}' http://<监听地址>:19259/relay`（期望 200）；
   - `curl -s http://<监听地址>:19259/v1/relay/setup-status`（记录 JSON，期望未配置态语义）；
   - 抽查 3 条未配置只读接口（如 `/v1/relay/config`、`/v1/relay/channels`、`/v1/relay/areas`），记录 HTTP 状态码（期望 412）；
   - `ss -ltnp | grep 19159` 确认生产实例仍在；
   - 从 <TEST_HOST> 本机 curl `http://<TEST_HOST_IP>:19259/relay`，确认 Tailscale 地址可访问。
8. **保持实例运行**，不要停、不要设开机自启。

## 4. 不许碰

- 生产进程 pid 9771、端口 19159/19160、`/home/<user>/projects/tyra-bili/**` 下任何文件。
- `/home/<user>/projects/bilistream/**` 及其 `data/`。
- `/home/<user>/.config/bilistream/**`。
- 任何 cookies / 凭据文件：不读内容、不复制、不打印、不修改。
- 不安装系统包、不改防火墙、不改系统配置、不动用户现有服务。
- 不删除 `~/biliup-relay-test/` 之外的任何文件。

## 5. 约束

- 所有命令必须加 `timeout`；构建失败保留完整日志并停止，最多重试 1 次（仅限网络类失败）。
- 可用空间低于 3G 立即停止。
- 禁止 `curl ... | bash`；禁止 force push；禁止改分支。
- 只允许在 `~/biliup-relay-test/` 内写入。
- 报告中所有结论附原始命令与输出，不写“应该可以”。

## 6. 验收标准

1. `~/biliup-relay-test/src` 的 HEAD 精确等于 `3feace0996f5a3b633aef435e86bfeec0147d1f9`。
2. 二进制 `~/biliup-relay-test/src/target/release/biliup` 存在且可执行，给出 sha256。
3. 19259 端口有监听；`GET /relay` = 200；未配置只读接口返回 412（至少 3 条有原始状态码）。
4. 生产 19159 端口仍在监听，pid 9771 未变化。
5. 报告含：构建耗时、磁盘前后、启动命令、PID、监听地址、server.log 尾部 30 行、二进制 sha256。
