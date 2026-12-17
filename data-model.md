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

### 账号绑定与密码（v4.4 / v4.8）

- 手机号与 User 一一绑定（服务端保存，不通过 User schema 暴露）；注销后解绑，可重新注册。
- 登录凭据：`password_hash`（服务端 Argon2id 哈希，不落明文；mock 用轻量哈希）；密码规则 8–64 字符。
- 旧的无密码账号（`password_hash` 为空）登录返回 `401 invalid_credentials`；可通过 `POST /auth/password/reset` 设新密码。

### Media（v4.3）

- `{ id, url, mime, size }`；图片存储，`GET /media/{id}` 公开读取。

### User

- v4.2 注销：`DELETE /me` 后昵称变为「已注销用户」、头像色置灰、`nicknameChangedAt` 清空；作品软删除，评论保留。

| 字段                                          | 说明                                  |
| --------------------------------------------- | ------------------------------------- |
| `id` / `nickname` / `initial` / `avatarColor` | 身份与头像（颜色 + 首字，不做照片墙） |
| `communityId`                                 | 所属社区（MVP 单社区）                |
| `lastActiveAt`                                | 最近活跃时间，用于成员排序            |
| `commentCount` / `repliesReceived`            | 辅助信息（不参与第一印象排序）        |
| `nicknameChangedAt`                           | 最近改名时间；30 天限改一次           |

### 问答（v4.7）

- `Work.kind` 新增 `question`（提问）与 `answer`（回答），与文章/视频同级共用作品链路（草稿/发布/下架/删除/评论/点赞/收藏/举报）；
- `questionId`：仅 `kind=answer` 有值，指向问题作品 id；其他类型为 null；
- `POST /works`：`question` 不接受 `durationSeconds`；`answer` 必须提供指向存在且未删除问题的 `questionId`；非回答类型不接受 `questionId`；
- `GET /works/{id}/answers`：问题的已发布回答列表（WorkSummary，按发布时间倒序，keyset 分页）；非问题或不存在返回 404；
- 删除问题（作者删除或审核删除）时，其下回答一并软删除。

### Community（v5.0–v5.2）

- `Community`: id/name/description/avatarColor/rules/status/memberCount/workCount/createdAt/joined/myRole/latestAnnouncement；
- `CommunityRole`: owner | admin | moderator | member；`CommunityStatus`: active | archived；
- `CommunityMembership`: 社区 ↔ 用户 + 角色 + joinedAt；`MyCommunity`: community + role + joinedAt；
- `CommunityMember`: user + badgeCount + lastActiveAt + role + joinedAt；
- `Announcement`: id/communityId/authorId/title/body/pinned/createdAt/updatedAt；
- `CommunityPin`: communityId/workId/kind(pin|feature)/pinnedAt；
- `CommunitySanction`: communityId/userId/banned/mutedUntil/reason/createdAt；
- `CommunityStats`: memberCount/workCount/totalViews/totalUniqueViews/totalSaves/totalLikes/commentCount/newMembers7d/newWorks7d；
- `Report.communityId`：举报归属社区；`Report.target: ReportTarget | null`（v5.3：type/workId/workTitle/authorId/body/excerpt）。
- `CommunityRecommendation`（v5.4）：community + score + recentMembers7d + recentWorks7d。
- `CommunityMemberRanking`（v5.4）：rank + member + score + workCount + likesReceived + commentCount。
- `CommunityWorkRanking`（v5.4）：rank + work(WorkSummary) + score + commentCount。

### WorkSummary（列表摘要，v2.0）

列表接口（社区代表作 / 推荐 / 我的作品）返回 `WorkSummary`：不含 `body`，用 `excerpt`（60 字）与内联 `stats`。需要正文时请求 `GET /works/{id}`。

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

- v3.0 增加 `likes` / `liked` / `editedAt`；评论点赞独立计数，不产徽章。
- 举报：`POST /comments/{id}/reports`；同一用户对同一评论只能有一条 pending。

- 两级楼中楼：`parentId` 为一级评论 id；一级评论为 null。
- `replyToUserId` / `replyToNickname`：回复某条回复时展示「回复 @昵称」。
- 删除一级评论级联删除其回复；只能删除自己的评论；200 字上限。

### Reaction / Connection

- 三档反馈：`feel` / `want` / `pass`。
- 双向 `feel|want` 成立即 `Connection`；MVP 不展示连接列表（v13）。

### Permission（v4.6）

- `reports:read` / `reports:resolve` / `roles:manage`；由角色映射，随 `Session.permissions` 返回。

### Report（v3/v4）

- `targetType: comment | work`；`status: pending | resolved | dismissed`。
- 处理决定：`dismiss` / `delete_comment`（级联删除回复）/ `delete_work`（软删除）。

### 用户角色（v4.0）

- `User.role: member | moderator | operator`；审核接口使用用户 Bearer + 角色，不占用 `X-Moderator-Token`。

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
