# ACC-06 审查任务书

- 审查对象：09e6061d21b67741b783f9ab4060c2ea35eece95
- BASE：4529a28b37bc569e12300c02a702cbd8ac67c630
- tree：c7cf43fb3f3d05f9f9a85d2d9f09db03d2a6aa1b
- 白名单（4 文件）：app/lib/relay.ts、app/(app)/relay/settings/BiliAccountPanel.tsx、app/(app)/relay/settings/config-expected.ts、app/(app)/relay/settings/page.tsx。
- 目标：只读审查；输出 BLOCK/NO_BLOCK。不判 PASS、不改代码、不跑最终验收。

## 重点

1. relay.ts 类型：account_id/account_mid 只在响应，account_id 只在请求；GET 不丢字段；null 可表达。
2. config-expected.ts：account_id 键、旧值取值（null 也保留）；保存时 expected 只带改了/需要的键；null 清空是否按后端规则跳过冲突。
3. BiliAccountPanel：
   - 下拉值必须是 configuration.id 数字，不能是 account:<id> 字符串；
   - 保存只发 account_id，不发 account_mid；
   - 清空发 null；
   - 无 template.edit 禁用/提示；无 relay.config 仍由整页 gate；
   - 保存错误展示后端原文；
   - 回退提示条件（account_mid 空或 id 不在列表）是否正确，是否误报；
   - 保存后 onSaved/mutate 是否刷新配置。
4. page.tsx：data/onSaved/onReload/key 的传递是否造成重复渲染/状态丢失。
5. 白名单 4 文件；无依赖变更；build/tsc/eslint 真实；6 个 relay HTML。
6. 风险：未做真实浏览器+后端联调；行号复用前端无法比对；Semi Select 替代 Form.Select；account_mid 只读；/v1/users 无 mid/昵称。判断 P0/P1/P2。

## 输出

VERDICT + P0/P1/P2 + 文件:行号 + 最小修法；明确白名单、依赖、构建/tsc/eslint 是否一致。