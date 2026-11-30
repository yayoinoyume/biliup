# ACC-06 建造者报告

- 分支：task/acc/ACC-06
- BASE：4529a28b37bc569e12300c02a702cbd8ac67c630
- HEAD：09e6061d21b67741b783f9ab4060c2ea35eece95
- tree：c7cf43fb3f3d05f9f9a85d2d9f09db03d2a6aa1b
- 改动：4 文件 +152/-4，全白名单

## 实现

- relay.ts：RelayConfigResponse 加 account_id/account_mid（只读）；RelayUpdateConfigRequest 加 account_id。
- config-expected.ts：加 account_id，expected 带旧值。
- BiliAccountPanel：useBiliUsers 下拉，值为 configuration.id；保存 account_id，清空 null；expected 只带 account_id；错误用 SaveErrorBanner；无 template.edit 禁用；回退提示（account_mid 空或 id 不在列表）；管理账号链接 /upload-manager。
- page.tsx：传 data/onSaved/onReload，key=secret_revision。

## 测试

冻结命令 exit=0，51.7s；npm build 38 页、6 个 relay HTML；tsc 0；eslint 0；无依赖变更。

## 未做

真实浏览器+后端联调；行号复用前端无法比对；用 Semi Select 而非 Form.Select（页面无 Form 上下文）；依据文件 docs/work/ACC-06 在 worktree 不可见。
