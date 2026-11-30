# ACC-05-r2 放行报告

- 判定：PASS
- SHA：4529a28b37bc569e12300c02a702cbd8ac67c630
- BASE：0ea71d162a1e923b9d5f06eae08a0645154d7570
- tree：c848558768b5835cd45b3cb853e7eaf65f79df85
- diff SHA256：bf8e069b6011b4f75d78cfdbf1ca0f589287e28ef0bf0922124ff1db3a46fcaf
- 冻结命令 SHA256：8771618a7dec141adb75f3aa346688eb72adfdeb0acb2836830fc8d7df9097af
- 判定轮：run6，exit=0，792s；biliup-relay 760、biliup-cli --lib 1248/11 ignored、relay_foundation 5、account_migration 3、account_provider 2、workspace check 通过。
- 前序轮次：run0 缺字体、run2 磁盘 SIGBUS、run3 sessions flake、run4 relay412 flake、run5 workbench editor 时序失败；run6 完整命令零失败。
- 锚点：14 文件累计、r2 9 文件、锁文件 1 条边、工作树空、署名 noreply、远端三支一致。
- 放行者会话：<SESSION_ID>。
- 风险：PASS 仅覆盖冻结命令 7 段；真实扫码/迁移/外呼与前端运行时未覆盖；P2×8 未修。
