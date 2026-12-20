# Open Lottery 公开开奖记录

本仓库由 **Open Lottery** 抽奖工具在每次开奖完成后自动归档公开、脱敏的抽奖记录。

- 每场抽奖独立存放在 `records/<draw_id>/` 目录，历史记录不会被覆盖。
- 开奖前可写入名单承诺 `commitment.json`；开奖后写入 `participants.json`、`result.json`、`manifest.json`，并更新 `records/index.json`。
- 公开记录仅包含合格参与者 ID/昵称（及可选票数）、规则摘要、事前承诺、随机种子与 SHA-256 哈希等核验所需信息。
- Token、Cookie、本地黑名单等私人信息只保存在使用者本机，不会上传到本仓库。

## 公开核验

工具生成的核验直链形如：

```text
?verify=SunnymilkPower/lottery-records@main/<draw_id>
```

本仓库只保存公开开奖记录；核验说明以 Open Lottery 工具内置文档为准。