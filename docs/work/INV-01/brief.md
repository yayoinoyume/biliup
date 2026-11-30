# 任务书：INV-01（全面深入彻查 bilistream 仓库）

- 主项目根绝对路径：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>`
- 任务号：`INV-01`
- 目标仓库：`yayoinoyume/bilistream`（本地路径：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream`）
- 基准 SHA：`9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`
- 允许写入路径白名单（仅产物）：
  - `docs/work/INV-01/evidence.md`
- 产物落点：`/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-01/evidence.md`
- 冻结验收命令（SHA256: `97c00653a94d167b32dbced37cf57ee115f9be8cf5af0ae2d147e756c2ffc910`）：
  ```bash
  test -s "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-01/evidence.md" && rg -n "^## " "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-01/evidence.md"
  ```

## 1. 目标
全面深入彻查 `bilistream` 仓库的全部源码、前端 WebUI、Tauri 壳、配置、数据库与构建体系，产出一份带精确文件路径与行号的完整事实证据包，确保后续将 `bilistream` 全部功能整合进 `biliup` 时不遗漏任何一个功能、边界行为、外部依赖或安全风险。

## 2. 证据
- 仓库顶层结构包含：`Cargo.toml`（workspace 成员 `.` 与 `src-tauri`，version `0.8.0`，edition `2021`）、`src/`、`src-tauri/`、`webui/`、`docs/`、`tests/`、`assets/`、`install.sh`、`README.md`、`README.zh_CN.md`。
- `Cargo.toml` 已观测核心依赖：`tokio 1.36`、`reqwest 0.13`（`rustls-no-provider` + `ring`）、`axum 0.8`、`tower-http 0.7`、`tokio-tungstenite 0.30`、`rusqlite 0.40.1 (bundled)`、`ring 0.17.14`、`ksni` / `trayicon` / `winapi`。

## 3. 做什么
按以下 10 个维度逐一彻查代码，每条结论必须附 `文件路径:行号`（无法确认标 `UNKNOWN`）：
1. **全景功能清单（一个不漏）**：列出 `bilistream` 对外提供的全部业务功能（命令行参数/子命令、WebUI 全部页面与操作、首次设置向导、后台常驻任务、托盘功能、弹幕控制指令、自动开播/关播/改标题/改分区/封面/公告等）。
2. **源码模块与核心调用链**：梳理 `src/` 下全部模块及职责，画出启动入口到核心循环（监控→开播→拉流→转推→断流重连→关播）的真实代码调用链。
3. **上游平台支持与拉流机制**：逐一盘点支持的源平台（YouTube、Twitch、TwitCasting、其他？）、直播状态检测方式（API/HTML/yt-dlp/轮询间隔/防风控）、Cookie/登录态读取机制、外部工具依赖（`ffmpeg`、`yt-dlp`、`deno` 等调用参数、路径查找、退出处理与超时）。
4. **B站接口与直播间控制**：盘点全部调用的 B 站接口（扫码登录、Cookie 刷新、直播间信息查询、开播/关播、获取 RTMP 推流地址与推流码、分区列表/改分区、改标题/封面、人脸认证/风控错误码处理、WBI 签名等）。
5. **原生弹幕客户端与远程控制**：彻查 `tokio-tungstenite` 弹幕连接协议、认证/心跳/解压（zlib/brotli）、支持的弹幕命令（如远程切换频道/开关播/权限校验 UID 白名单等）。
6. **配置、数据库与凭据加密体系**：彻查 `config.json` / `cookies.json` / `bilistream.db` 的全部字段与表结构、迁移逻辑、加密密钥生成与存放路径（如 `~/.config/bilistream/keys/`、DPAPI/文件权限等）、以及已知的一次性迁移或兼容性逻辑。
7. **WebUI 后端 API 与前端架构**：列出全部 Axum 路由（路径、HTTP 方法、请求/响应关键结构、鉴权/CORS/限流/CSRF 防护）、SSE/WebSocket 推送、以及 `webui/` 前端技术栈、构建产物如何嵌入二进制、全部页面组件。
8. **Tauri 桌面端与系统托盘**：彻查 `src-tauri/` 与 `ksni`/`trayicon` 的职责边界、`tauri-build` feature 条件编译差异、与纯 CLI/WebUI 模式的耦合点。
9. **构建、测试与跨平台特性**：盘点 `Cargo.toml` features、`tests/` 已有测试清单与运行方式、平台条件编译（Linux/Windows/macOS）、`docs/` 中记录的已知限制或架构说明。
10. **整合关注点（纯事实）**：列出 `bilistream` 中依赖全局状态（如 `lazy_static`、进程级 `rustls` crypto provider、工作目录假设、硬编码路径/端口、进程信号处理）的所有代码位置。

## 4. 不许碰
- 严禁修改 `bilistream` 或 `biliup` 仓库中的任何文件。
- 严禁读取任何包含真实用户凭据的文件（如 `.env`、`cookies.json`、`~/.config/bilistream/keys/` 等本地私密文件），只读取仓库源码。
- 不提出整合设计方案或架构建议（只给客观事实证据）。

## 5. 约束
- 先核实当前仓库 HEAD 是否为 `9fcf7cf6ed7bb9134fbe2cac62e0efbeb3930287`；如工作副本不同，以 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/bilistream` 为准。
- 所有命令行操作必须设置超时（如 `timeout 30`）。
- 结论必须有精确 `相对路径:行号` 支撑；查不到的标 `UNKNOWN`，禁止猜测。
- 请将完整证据包以清晰 Markdown（使用 `## ` 二级标题对应上述 10 个维度）写入 `/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-01/evidence.md`；如果因角色权限无法写盘，请在最终回复中完整输出全部内容。

## 6. 验收标准
- 运行冻结验收命令 `test -s "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-01/evidence.md" && rg -n "^## " "/home/<user>/.lody/repos/project-biliup-stream-<SESSION_ID>/worktrees/<SESSION_ID>/docs/work/INV-01/evidence.md"` 退出码为 0，且输出包含全部 10 个维度的 `## ` 章节标题。
- 每个核心功能、API 路由、数据表、外部工具调用和全局状态均附具体文件路径与行号。
