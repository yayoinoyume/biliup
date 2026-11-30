# ACC-06 只读调查：前端账号管理与转播账号选择

- 任务号：ACC-06（调查）
- 基准：feat/relay-integration @ 4529a28b37bc569e12300c02a702cbd8ac67c630
- 只读：不改代码；结论带 文件:行号；未知标 UNKNOWN。

## 必须回答

### A. 现有账号 UI
1. app/(app)/relay/settings 的 BiliAccountPanel.tsx：当前交互、调用哪些 API、保存哪些字段。
2. 投稿模板/上传管理的账号显示与选择（app/(app)/upload-manager、UserList/QRcode 等）；/v1/users 返回结构、权限、account:<id> 语义。
3. 是否已有独立“账号管理”页面/入口；侧栏如何挂载；能否复用现有用户管理页。

### B. 转播设置表单
4. app/(app)/relay/settings 的 config-expected.ts：账号相关键是否已包含 account_id/account_mid；保存时 expected/secret_revision 的构造。
5. 后端 ACC-05 的 GET/POST /v1/relay/config 实际字段（account_id 顶层、account_mid 只读、null 清空）；前端表单如何映射。
6. 表单组件约束：FormDialog/FormSheet、PermissionGate、MaskedSecretInput、relay.module.scss；静态导出/查询串限制。

### C. 账号列表与刷新
7. 前端如何拿账号列表：/v1/users 还是需要新 API；返回是否含 mid/昵称/路径；权限要求。
8. 账号新增/删除后，转播设置页如何刷新缓存（SWR mutate/事件）；relay SSE 是否有账号事件。

### D. 测试与门禁
9. 前端构建/类型/lint 命令；新增页面/组件的测试惯例（是否有组件测试）。
10. 需要改的文件范围预估（页面、组件、lib、样式），以及是否要动后端 API。

## 输出
A-D 分节，每条 文件:行号 + 一句话；结尾风险清单（≤10）。不提方案、不写任务拆分、不改文件。