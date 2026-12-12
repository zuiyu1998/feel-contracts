# 数据模型（共享）

> **状态：已完成** ｜ 最后更新：2026-12-12
> 前后端与 AI 生成共用的实体定义。字段以 [openapi.yaml](openapi.yaml) 为准；本页解释语义与不变量。

## 1. 实体关系

```
User 1 ── N Work（作者）
Work 1 ── 1 ArticleStats（阅读/收藏/点赞）
Work 1 ── N Comment（两级楼中楼）
User 1 ── N Grant（徽章）── 1 BadgeRule ── 1 Work（证据）
User N ── N User（Reaction → Connection）
User 1 ── N ActivityEvent（作品发布 / 徽章派发）
```

## 2. 实体说明

### User

| 字段                                          | 说明                                  |
| --------------------------------------------- | ------------------------------------- |
| `id` / `nickname` / `initial` / `avatarColor` | 身份与头像（颜色 + 首字，不做照片墙） |
| `communityId`                                 | 所属社区（MVP 单社区）                |
| `lastActiveAt`                                | 最近活跃时间，用于成员排序            |
| `commentCount` / `repliesReceived`            | 辅助信息（不参与第一印象排序）        |
| `nicknameChangedAt`                           | 最近改名时间；30 天限改一次           |

### Work（作品）

- `kind`：`article`（图文）/ `video`（视频，封面占位）。
- `coverUrl` 可为空，前端回退 `coverColor`。
- `status`：`draft` / `published`；只有已发布作品参与推荐、统计与徽章。
- `durationSeconds`：视频时长；图文为 null。

### ArticleStats

`views`（总阅读）、`uniqueViews`（去重）、`savedBy`（收藏）、`likes`（点赞）。
**点赞与收藏不产徽章**；徽章只看 `uniqueViews` / `savedBy`（见徽章规则）。

### BadgeRule / Grant / Badge

- `BadgeRule`：`dimension`（views / saves）、`threshold`、`influence`（运营设定 0–100）。
- `Grant`：某用户因某作品达标而获得的徽章；`snapshot` 保存派发时的统计，不可篡改。
- `Badge`：前端展示用（grant + rule 名称与影响力）。
- **徽章不可隐藏、不可挑选**；T+1 聚合后派发（v14）。

### Comment

- 两级楼中楼：`parentId` 为一级评论 id；一级评论为 null。
- `replyToUserId` / `replyToNickname`：回复某条回复时展示「回复 @昵称」。
- 删除一级评论级联删除其回复；只能删除自己的评论；200 字上限。

### Reaction / Connection

- 三档反馈：`feel` / `want` / `pass`。
- 双向 `feel|want` 成立即 `Connection`；MVP 不展示连接列表（v13）。

### ActivityEvent

- `kind`：`article`（作品发布）/ `badge`（徽章派发）。
- 作品事件带封面、摘要、类型与阅读/收藏/点赞；徽章事件带规则描述与证据作品标题。
- 只包含「已连接或互动过的人」，最近 30 条。

## 3. 不变量（前后端都必须遵守）

1. 徽章只由**已发布作品**的统计产生；评论、点赞、收藏本身不产徽章。
2. 第一印象 = 按影响力降序的前 20 枚徽章；不可隐藏、不可挑选。
3. 阅读 UV 同账号同天只计一次。
4. 评论回复只挂一级评论下（深度 ≤ 2）。
5. 删除一级评论时，其回复一并删除。
6. 昵称全局唯一，30 天内只能修改一次。
7. 游客可读；写操作（反馈、收藏、点赞、评论、改名）需登录。
