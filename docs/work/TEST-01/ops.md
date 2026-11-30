# TEST-01 运维执行报告（归档）

- 任务号：TEST-01
- 执行机器：<TEST_HOST>（ws-06gazwfvx9v1k75e5mwvzg324r）
- 会话：<SESSION_ID>
- 完成时间：2026-11-25T15:33:10Z

## 结论

构建成功，测试实例已在 <TEST_HOST> 运行。5 项验收中 4 项完全通过；Tailscale 直连不可用，已按任务书回退到 127.0.0.1，需要 SSH 隧道访问。

## 构建

| 项 | 值 |
|---|---|
| 仓库 | yayoinoyume/biliup |
| 分支/提交 | feat/relay-integration / 3feace0996f5a3b633aef435e86bfeec0147d1f9 |
| clone | exit 0，3s |
| npm ci | 89s |
| npm run build | 46s，6 个 relay HTML 非空 |
| cargo build --release | 24m32s |
| 二进制 | ~/biliup-relay-test/src/target/release/biliup，90MB |
| 构建后磁盘 | 18G 可用 |

## 实例

| 项 | 值 |
|---|---|
| PID | 3944 |
| 监听 | 127.0.0.1:19259 |
| 数据目录 | ~/biliup-relay-test/run（独立） |
| 密钥 | ~/biliup-relay-test/keys/relay.key（data 目录外） |
| 自测 | /relay 200、/login 200、setup-status 401（--auth 未登录） |
| 生产实例 | pid 9771、19159/19160 仍在，未受影响 |

## 偏差

1. `--relay-listen off` 必须同时给 `--relay-url`，否则拒绝启动。当前用占位 `http://127.0.0.1:19260`（不监听），导致 iroh 每 21 秒 3 条 probe WARN 噪音。返修将改为 `--relay-listen 127.0.0.1:19260 --relay-url http://127.0.0.1:19260`。
2. <TEST_HOST> 的 Tailscale 是 userspace 模式，内核无 tailscale0，`--bind <TEST_HOST_IP>` 报 os error 99。已回退 127.0.0.1，需 SSH 隧道。
3. `--auth` 下未登录一律 401，412 只在认证后可见。已用独立端口 19261 的无 auth 临时实例验证 12 条未配置 GET 均为 412，随后停止并清理。
4. 未在 19259 注册任何账号，避免占用首次注册管理员的位置。

## 未验证 / 风险

- 412 未在 `--auth` + 已登录路径下实测（需要用户账号）。
- 占位 relay-url 使 Fleet relay 实际不可用；转播功能不依赖它。
- 未装 deno/streamlink；YouTube 抓流需要 deno。

---

## 返修 1（deno + relay 参数）

- 完成时间：2026-11-25T15:38:02Z
- 旧实例 pid 3944 已停（身份核对通过），旧日志备份于 `~/biliup-relay-test/.work/server.log.20261125-1535.bak`。
- deno v2.9.8 安装到 `/home/<user>/.local/bin/deno`：zip SHA256 `e890975b…4609` MATCH，二进制 SHA256 `368bca08…bda7` MATCH，`deno --version` 正常，新 shell 可见；未用 sudo。
- 新实例 pid 4356：`127.0.0.1:19259`（Web）+ `127.0.0.1:19260`（Fleet relay），`--relay-listen 127.0.0.1:19260 --relay-url http://127.0.0.1:19260`。
- 验证：`probe failed` = 0；relay `/ping` = 200；`/relay` = 200；生产 9771/19159/19160 未变；磁盘 18G。
- SSH 隧道从 Omarchy 实测：`ssh -N -L 19259:127.0.0.1:19259 <TEST_HOST>-jump`（约 10 秒建链）→ `/relay` = 200。

---

## 返修 2（浏览器登录态写入测试库，免扫码）

- 完成时间：2026-11-25T16:17:01Z
- 来源：<TEST_HOST> 常驻 Chromium（CDP 127.0.0.1:9222，user-data-dir=/tmp/<TEST_HOST>-display-browser）
- 读取结果：B 站 22 条 cookie（含 SESSDATA、bili_jct、DedeUserID、DedeUserID__ckMd5、buvid3），YouTube 26 条（含 SID、HSID、SSID、APISID、SAPISID、LOGIN_INFO）。
- 写入方式：Python 经 WebSocket 调 CDP，stdout 直连 Rust seed 程序 stdin；无临时明文文件、无 tee、无网络外发。
- 写入结果：cookies 文档 rev=1、cookies_txt 文档 rev=2，contains 均 true；SQLite 中两份文档 encrypted=1、payload 非明文开头。
- 实例：pid 7668，127.0.0.1:19259 + 19260，/relay 200，probe failed=0；生产 pid 9771 未动；磁盘 17G。
- 清理：seed 脚本、example 源码与二进制、stderr 文件全部删除；find 无残留。
- 未验证：--auth 下 setup-status 的 missing_files 需用户登录后确认；YouTube 抓流尚未实测。
