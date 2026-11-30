VERDICT: NO_BLOCK

## 一、双锚点与合规核验（审前 / 审后两次一致）

| 项 | 实测 |
|---|---|
| HEAD | `3feace0996f5a3b633aef435e86bfeec0147d1f9` |
| HEAD^1 | `bc285ad5efcc4663160871277dec4c523d7f6698` |
| tree | `5eb21f81395f6d0fabd9cdca2a29094c7be29521` |
| myers diff sha256 | `899b5d2bf6e48cfb83036bde876aaaa56493ff38198ed16007698b32b7173f93` |
| `diff --check` | exit=0 |
| `git status --porcelain` | 空（审前、审后都是空，工作区无残留） |

- 白名单：`git diff --name-only` 共 16 个，与任务书 16 项**逐字集合相等**（missing=[] extra=[]）。
- 禁令文件：`Cargo.toml/Cargo.lock/package*.json/docs/config.toml/docs/{themes,sass,static}/docs/content/docs/{help,contributing}/tauri-app/.github` 命中 0。
- 署名：Author=Committer=`111715843+yayoinoyume@users.noreply.github.com`，单提交直连基线。
- 远端：`master=98370ec7…`、`feat/relay-integration=bc285ad5…`、`task/phase4/P4-01=3feace09…` 全部一致。

## 二、规格轴

**专项 1（412）—— 12 条 GET 逐条落到代码**

| 端点 | 412 出口 | 证据 |
|---|---|---|
| `/config` | `config_read_response` | `webui/api/config.rs:25` |
| `/channels` | `read_document` NotFound→412 | `stream_control.rs:538` |
| `/areas` | 同上 | `stream_control.rs:544` |
| `/banned-keywords` | 同上 | `stream_control.rs:555` |
| `/niconico{session}` | `config_read_response` | `status.rs:593` |
| `/history/status` | 专用分支 | `history.rs:780` |
| `/history/{summary,sessions,events,stats}` | `handle_admitted` 专用分支 | `history.rs:610` |
| `/crop/{platform}` | `config_read_response` | `crop.rs:376` |
| `/ffmpeg-cache/{platform}` | 同上 | `crop.rs:447` |

- 路由名核实：`relay.rs:131/135` 就是 `/v1/relay/niconico{session}`，与测试串一致（不是 `/…/status`）。
- **无第 13 条漏网**：其余 GET（`/version` `/logs` `/deps/status` `/network-status` `/events` `/storage` `/player-filter` `/manage/*` `/youtube/keys` `/holodex/*` `/setup-*`）逐个读过，要么返回 200 信封（`success:false` 自带），要么失败路径本来就是 `Json`，无 500 出口。
- 判别精度：`config.rs:993` 只认专有 `NotConfiguredError` 或 `io::ErrorKind::NotFound`；`PermissionDenied`/`InvalidData`（`storage/mod.rs:103` 的 `invalid()`）/`Other`/`serde_json::Error` 全部排除（`config.rs:1430-1440` 单测逐类断言）。文案 `"尚未配置，请完成设置向导"` 保留（`mod.rs:55`）。
- `/status`：`status.rs:374-383` 未配置→200 + `success:false` +「配置文件不存在，请完成首次设置」；已配置与缓存命中分支零改动。全仓已无 `"No such file"` 字符串匹配残留。
- 日志：`config_read_response` 走 `safe_diagnostic`，且 tracing 层本身先 `redact` 再输出（`logging.rs:168-172, 213-218`）；history 的 500 分支只回静态文案（`history.rs:120-126`），不外带错误详情。

**专项 2（前端）**：`relay.ts:31` / `relay-format.ts:100` 两行，风格与相邻项一致；412 信封里 `message` 优先于状态码兜底，未见任何 `code==='not_configured'` 分支被写坏。settings 页 `fallbackTab = data ? 'base' : 'storage'`（`settings/page.tsx:68`），未配置落「存储与备份」并显示「前往首次配置向导」；`AreaCatalogPicker` 官方目录失败后回退 `/areas`，两路都失败才抛错（`AreaCatalogPicker.tsx:47-58`）；两页外层都是 `PermissionGate perm="relay.config"`（`setup/page.tsx:22`、`settings/page.tsx:192`）。

**专项 3（Dockerfile）**
- `set -eux` + `case` + `$( )` + 单引号赋值，无 `pipefail`/`[[ ]]`/数组/`local`。本机 `/bin/sh→bash`，故只做了 `-n` 语法检查（sh/bash 均 rc=0）+ 逐行 POSIX 审读。
- 用 `dpkg --print-architecture` 而非 `ARG TARGETARCH`，**完全绕开多阶段 ARG 作用域坑**；该 `RUN` 在 `FROM python:3.13-slim-trixie AS biliup`（Dockerfile:30）阶段内，`curl`(:59)、`ca-certificates`(:38)、`python3`/`sha256sum`/`install` 均已在位。
- 我独立复核了 SHA（**不是引用任务书**）：拉官方 `.sha256sum` 两架构一致；再把两个 zip 拉进内存校验：zip sha ✓、成员名恰为 `['deno']` ✓、解出的 `deno` 二进制 sha= `368bca08…`/`b484f780…` ✓。
- 未知架构 `exit 0` 优雅跳过；`rm -rf /tmp/deno` 只删自建临时目录；`pip3`/`ENTRYPOINT`/`CMD`/FFmpeg 层零改动（diff 只有一处新增块）。

**专项 4（文档）**
- `live-relay.md` front matter 用 `tomllib` 实测通过；`weight=140`，教程段现有 80/100/110/115，不冲突；`@/docs/...` 链接与相邻教程同构；README 新链接 `…/docs/tutorials/live-relay/` 与 `base_url="/biliup"` 自洽。
- 事实核对全部通过：6 个页面目录存在；权限名对得上 `permissions.rs:120-127` 与 `use-me.ts:26-29`；`relay.view/control` 三角色矩阵与 `permissions.rs:450-560` 一致；数据路径 `data/relay/relay.db`（`storage/mod.rs:23` + `cli/lib.rs:203`）与 `data/relay/history.sqlite`（`history/mod.rs:282`）正确；备份 12 位/32MiB/仅空库（`StoragePanel.tsx:16,34`、`storage/mod.rs:544-548`）；导出文件名 `biliup.backup`（`storage.rs:162`）。
- CHANGELOG 只动 `## 未发布` 段（新增 44-46 行，`## 1.2.1` 之前），历史条目零改动。

## 三、标准轴 + 打假三问

- **拿写死常量顶替真实数据？** 只有 412 的固定文案，属契约本身；判别靠类型不靠字符串，符合要求。
- **只在内存改假状态？** 不适用；本轮只加错误分流，未加写路径。
- **声称“已实现/已测试”的 `path:line` 在核心路径上？** 是。12 条映射见上表，单测 `config.rs:1417-1440`、`mod.rs:112-146`，集成测 `relay_foundation.rs:673-763`（12 条断言 412 + 结构化 JSON，seed 后 8 条断言 200）。
- 隔离：新集成测试先 `tempfile` + `BILISTREAM_KEY_FILE`，`spawn_server` 把 cwd 切到 tempdir，结束断言 `home_key_files()` 未变；`SERIAL` 串行锁沿用既有写法，未见竞态新增点。

## 四、问题清单

**P0：无。P1：无。**

**P2（不阻塞，供后续打磨）**

1. `is_not_configured_error` 把**任意** `NotFound` 当未配置。`storage/paths.rs:103-108`「数据库密钥缺失」是真故障但 kind 也是 `NotFound`。当前**不可经 HTTP 触发**：存储只在 `Relay::start`（`cli/lib.rs:202`）初始化，失败则不登记路径，请求期 `global()` 返回 `Other("转播存储尚未初始化")` → 500。最小修法：注释写明「仅对读文档路径生效」，或判定时要求错误来自 `read_many/read_document`。**若将来改成请求期懒初始化，本条升级为 P1。**
2. `crop/{platform}` 未配置时非法 `platform` 得 412 而非 400。核实：基线里 `load_config` 本来就排在平台判断之前，且非法平台从来不是 400，是 200 + `success:false`「不支持的平台」（`crop.rs:379-386`）。**无回归**，任务书「先校验参数返回 400」的前提与代码不符。最小修法：任务书更正，或后续把平台白名单前移到 `load_config` 之前。
3. `history/clean`（POST）未配置仍是 500（`history.rs:666-669`），与 5 条 history GET 的 412 语义不一致。最小修法：后续统一，或在文档注明「只读归 412，写操作不在此列」。
4. 集成测试对 `history/{summary,sessions,events,stats}` seed 后只断言 `!= 412`（`relay_foundation.rs:735-746`），未断言 200；这 4 条若回 500 也不会被发现。最小修法：改成断言 200。
5. `live-relay.md:43`「页面据此提示去向导，而不是报错」：页面其实是通用错误分支 + 向导按钮（`settings/page.tsx:36-56`），并不识别 `not_configured`。最小修法：改为「页面提示未完成初始化并提供向导入口」。
6. `CHANGELOG.md:45`「转播只读接口…统一返回 412」措辞过宽：`/storage`、`/player-filter`、`/manage/*`、`/youtube/keys` 等未配置时仍是 200 + `success:false`。最小修法：限定为「读配置/配置文档的只读接口」。
7. 412 文案两处重复（`mod.rs:55` 与 `config.rs:1029`），且 `NotConfiguredError` 自带的 message 从不被 412 使用。最小修法：抽一个常量。
8. `config_read_response` 的真实故障仍回空 body 500（沿用基线），与项目其他 JSON 信封不一致。最小修法：回 `{"success":false,"message":"配置读取失败"}`。

## 五、触发的条件模式

- **证据真实性**：触发。关键结论依赖第三方资产（Deno 发布物）。已核对原始来源：官方 `.sha256sum` + 实际下载两个 zip 校验 zip/binary 双 SHA 与成员名，全部相符，未把任务书/建造者的引用当证据。
- **决策一致性**：触发（多处决策点：路由名、权限名、数据路径、备份约束、412 语义）。逐项对照既有实现，未发现偏离。

## 六、未核边界

- 未跑任何验收命令：`cargo test`、`npm ci/build`、`docker build`、`zola build` 一概未执行（属放行者职责）；12 条 412 的**运行时**结论来自代码路径推演 + 建造者日志，最终以放行者实测为准。
- 未在真实 `dash` 上执行该 `RUN`（本机 `/bin/sh` 指向 bash），仅做 POSIX 静态审读 + `sh -n`/`bash -n`；arm64 镜像整体未构建（只核了资产与成员名）。
- 站内链接未由 Zola 解析器验证；`docs/static/images/**` 截图约定未新增（见 P2-5 相邻的文档风格问题，未单列）。
- 前端未在浏览器实跑，仅静态追踪错误分支。
- 我未写任何产物到 worktree（本次会话把 `session/f9450b57` 改名 `review-p4-01-r1` 后即 `--detach` 到目标 SHA，收尾 `git status` 仍为空）。

**需要你（编排者/放行者）决定的三件事：**
1. 最终 verdict 由放行者跑验收后出；本轮只给到 NO_BLOCK。
2. P2-1（NotFound 过宽）是否现在改，还是记进后续打磨清单。
3. P2-2 任务书「crop 非法平台应回 400」的前提与现有代码不符，是否更正任务书。
