# ETC 猛鬼宿舍修改版 · 自建排行榜

- 榜单文件：`leaderboard/current.json`，APK 内排行榜“仓库榜”直接读取该文件。
- 每日北京时间 00:00（UTC 16:00）由 GitHub Actions 自动清空 `entries` 并更新 `date`，所有玩家今日等级、今日积分从 0 重新累计。
- APK 不内置任何 GitHub Token。玩家在排行榜点击“提交我的今日成绩到仓库榜”会打开本仓库的 Issue 提交页并复制好 JSON；玩家使用自己的 GitHub 账号点 Create/Submit 后，`ETC leaderboard submit` 工作流会自动校验、按账号去重、按今日积分排序写入 `current.json`，然后自动评论并关闭 Issue。
- 可伪造风险提示：这是社区自建娱乐榜，成绩由客户端上报，仓库只做格式/日期/范围校验，不能防止玩家修改本地数据；请勿当作官方竞技数据。
