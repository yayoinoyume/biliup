# ACC-06 建造者任务书：转播设置页选账号

- 任务号：ACC-06
- 基准：feat/relay-integration @ 4529a28b37bc569e12300c02a702cbd8ac67c630
- 分支：task/acc/ACC-06
- 执行机：Omarchy（前端代码在本机写；不跑 Rust）
- 依据：docs/work/ACC-06/inv-brief.md

## 1. 目标

在转播设置页的「B 站账号」面板加一个「转播账号」下拉：从宿主账号中心选择账号，保存到 relay 配置的 account_id；清空则回退 relay 自己的 cookies.json。后端 ACC-05 已完成，本任务只改前端。

## 2. 证据

- 后端 GET/POST /v1/relay/config 已返回/接受 account_id，account_mid 只读；config_form_values 已含 account_id。
- app/lib/relay.ts:373-528 的 RelayConfig/RelayView 没有 account_id/account_mid，字段被丢弃。
- app/(app)/relay/settings/config-expected.ts 没有 account_id。
- BiliAccountPanel.tsx 只有扫码/登录状态，不保存配置。
- /v1/users 返回 {id,name,value,platform}，无 mid/昵称；account:<id> 语义；权限 template.edit。
- 权限：转播设置页 relay.config；账号列表 template.edit；POST/DELETE 账号 account.manage。
- 静态导出 + ESLint 禁止直接 Semi Modal/SideSheet，用 @/app/ui/shell。

## 3. 做什么

1. app/lib/relay.ts：给 RelayConfig/RelayView 加 account_id?: number | null；RelayView 加 account_mid?: number | null（只读）。GET 保留字段，POST 只在表单提交时带 account_id。
2. app/(app)/relay/settings/config-expected.ts：把 account_id 加入可保存键/expected 构造，确保不会 400。
3. BiliAccountPanel.tsx：
   - 用现有 useBiliUsers（app/lib/use-streamers.ts）拿账号列表；不要新增 API。
   - 加「转播账号」Form.Select：选项用账号 id（configuration.id），显示 /v1/users 的 name 或「账号 #id」；不要用 account:<id> 字符串。
   - 当前值来自 config.account_id；保存走 relayUpdateConfig，expected 只带 account_id 的旧值（null/数字）；清空按钮保存 null。
   - 保存后 mutate 配置与状态；失败显示后端中文错误，不吞。
   - 无 template.edit 时禁用/隐藏下拉并提示；无 relay.config 时整页已有 gate。
   - 说明文案：不选 = 用转播底座自己的 cookies.json；选了 = 用账号中心对应账号。
   - 显示 account_mid 不一致/回退时，页面至少提示“当前选中的账号已不可用，正在回退”；如果后端只 warn，前端可用 GET 返回的 account_id/account_mid 与列表比对做提示。
4. 可选最小改动：在 B 站账号面板加一个「管理账号」链接到 /upload-manager（那里已有 UserList 抽屉），不新增页面。
5. 不新增依赖、不改后端、不改 Rust、不改 /v1/users。

## 4. 白名单

app/lib/relay.ts
app/(app)/relay/settings/BiliAccountPanel.tsx
app/(app)/relay/settings/config-expected.ts
app/(app)/relay/settings/page.tsx
（如需最小的设置页布局/文案改动；不得新增路由目录）

严禁改 app/(app)/upload-manager/**、app/ui/UserList.tsx、app/lib/use-streamers.ts、crates/**、docs/**；不跑 Rust；不碰 master。

## 5. 约束

- 零新增依赖；静态导出；零 any/@ts-ignore；颜色用主题变量；弹窗用 @/app/ui/shell。
- 先 npm ci（本 worktree 可能无 node_modules），再跑冻结命令。
- 冻结命令（无尾换行，SHA 在派发时给出）：
npm ci && npm run build && npx tsc --noEmit && npx eslint --max-warnings=0 "app/lib/relay.ts" "app/(app)/relay/settings"
- 提交署名 noreply；git status 为空；不碰 master。

## 6. 验收

1. 冻结命令 exit=0；6 个 relay HTML 仍生成；tsc/eslint 0 error。
2. 保存 account_id 后刷新，GET 能读回；清空保存 null 后回退文案正确。
3. 改动文件全在白名单；无新增依赖。
4. 报告含 HEAD/BASE/tree/diff、完整输出、退出码、逐条说明与未做项。