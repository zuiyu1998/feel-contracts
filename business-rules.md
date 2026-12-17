# 业务规则（接口规范性）

> **状态：已完成** ｜ 最后更新：2026-12-12
> 从设计文档提取的、**前后端实现必须一致**的规则。产品理由见 [../design/](../design/)，这里只保留可执行的约束。
> 状态规则见 [../README.md](../README.md#文档状态)。

## 1. 会话与权限

- 游客可读：社区、作品、评论、用户第一印象、动态、徽章。
- 写操作需登录：反馈、收藏、点赞、评论/回复、编辑资料、退出登录。
- 未登录写操作返回 `401 unauthorized`；前端弹登录提示并跳转 `Login`。
- 详细权限矩阵见 [authorization.md](authorization.md)。

## 1.1 注册与登录（v4.8 / v4.9）

- 注册（v4.8）：手机号（11 位，全局唯一）+ 昵称（2–20 字，全局唯一）+ **密码（8–64 字符）**；成功后自动登录并返回 token；密码仅存哈希（服务端 Argon2id），不符合规则返回 `400 invalid_password`。
- 手机号已注册返回 `409 phone_exists`，昵称重复返回 `409 nickname_taken`。
- 登录（v4.8）：`POST /auth/login { phone, password }`；未注册手机号返回 `404 account_not_found`；密码错误返回 `401 invalid_credentials`（旧的无密码账号同样返回 401）。
- 修改密码（v4.9）：`PATCH /me/password { currentPassword, newPassword }`；当前密码错误 `400 invalid_current_password`，新密码不合规 `400 invalid_password`；成功后保留当前会话、撤销其他会话。
- 重置密码（v4.9）：`POST /auth/password/reset { phone, code, newPassword }`；未注册 404；验证码错误 `401 invalid_code`；成功后撤销该账号全部会话；演示环境验证码固定 `123456`（`SMS_MOCK_CODE`）。
- 演示账号（种子）：密码统一为 `feel-demo-123456`（后端 13800000001–13800000004；mock 13800138000 起）。
- 注销（`DELETE /me`）解除手机号绑定，同一手机号可重新注册为新账号。

## 2. 资料（User）

- 昵称：2–20 字符、全局唯一、**30 天只能修改一次**（`nicknameChangedAt`）。
- 头像：8 个系统颜色 + 首字，不做上传（v1.1）；`PATCH /me` 的 `avatarColor` 取值为 8 色枚举（#F97316、#EF4444、#8B5CF6、#0EA5E9、#10B981、#F59E0B、#EC4899、#64748B）。
- 不提供简介、外链、照片墙。
- 昵称重复返回 `409 nickname_taken`；30 天内修改返回 `409 nickname_locked`。

## 3. 作品（Work）

- `kind`：`article`（图文）/ `video`（视频，MVP 仅封面占位）。
- `status = published` 的作品才进入列表、统计、推荐、徽章计算；草稿不可被他人读取。
- 封面：`coverUrl` 可为空，前端回退 `coverColor`。
- 图文正文为纯文本渲染；视频不接入播放器。
- **UV**：同一账号、同一天、同一作品只计一次（`POST /works/{id}/views`）。
- 收藏 / 点赞：幂等切换（`PUT`），返回最新状态；点赞与收藏**不产徽章**。
- 计数口径：`views`（总阅读）、`uniqueViews`（去重）、`savedBy`（收藏）、`likes`（点赞）。

## 3.1 发布链路（v1.2 / v3.0）

- 新建作品为草稿；标题 1–100 字、正文 ≤20000 字；视频必须带 `durationSeconds`。
- 只有草稿可编辑；已发布返回 `409 work_locked`。
- 发布：`publishedAt` 置为当前时间；重复发布 `409 already_published`。
- 下架：published → draft，`publishedAt` 清空；未发布返回 `409 not_published`。
- 删除：软删除，之后读取一律 `404`；徽章证据仍保留标题。

## 3.4 社区维度（v5.0–v5.2）

- 多社区：`Community` 包含资料、规则、`status`、`memberCount/workCount`、`joined/myRole/latestAnnouncement`；`CommunityRole` = owner/admin/moderator/member。
- 创建社区（v5.1）：创建者为 owner 并自动加入；名称 2–20 唯一；每用户创建上限 `MAX_COMMUNITIES_PER_USER`（mock 为 5）；超限 409。
- 加入/退出：加入幂等；owner 不能退出（409 owner_cannot_leave）；退出主社区时切换到其他已加入社区，无其他社区返回 409 home_community_locked。
- 角色管理：owner/admin/operator 可设置 member/moderator/admin；admin 仅可管理 member/moderator；不能设置 owner、不能改自己。
- 成员管理（v5.2）：owner/admin/operator 可移除成员（不能移除 owner/自己；主社区成员无其他社区 409）；owner/operator 可转让 owner（原 owner 降为 admin）；owner/admin/moderator 或 operator 可禁言（1–2592000 秒）与解除；owner/admin/operator 可封禁（移出社区并禁止再次加入）与解封。
- 参与限制：非成员/被禁言/被封禁用户在该社区发作品、导入、评论会被拒绝（403 not_community_member / community_muted / community_banned）；被封禁用户加入社区 403。
- 公告（v5.1）：owner/admin/operator 可发布/编辑/删除；`Community.latestAnnouncement` 返回最新一条。
- 置顶/精选（v5.1）：owner/admin/operator 可置顶或精选本社区已发布作品；置顶每社区最多 3 篇；`GET /communities/{id}/works?feed=latest|pinned|featured`。
- 举报按社区（v5.1）：`Report.communityId`；平台 moderator/operator 可见全部，社区 owner/admin/moderator 仅可见并处理其管理社区。
- 统计（v5.2）：`GET /communities/{id}/stats` 公开，返回成员/作品/汇总阅读/收藏/点赞/评论数与 7 日新增。
- 动态（v5.2）：`GET /activity?communityId=` 按社区过滤作品发布与徽章派发事件。
- 发布作品可传 `communityId`（默认用户主社区，必须是成员）；回答必须与问题同社区。

## 3.5 社区迭代 4–6（v5.3–v5.5）

- 归档（v5.3）：owner/admin/operator 可 `POST /communities/{id}/archive|unarchive`；归档后只读：禁止加入、发帖、导入、评论、发布草稿（403 `community_archived`）；发现/社区列表只展示 active，详情/统计仍可读。
- 处分列表（v5.3）：`GET /communities/{id}/bans` 返回 `CommunitySanction[]`，创建时间倒序；owner/admin/moderator/operator 可见。
- 举报目标摘要（v5.3）：`Report.target` 含 type/workId/workTitle/authorId/body/excerpt，列表直接展示被举报内容摘要。
- 社区内搜索（v5.3）：`GET /communities/{id}/works?q=` 在标题/正文中不区分大小写搜索（≤50 字），可与 kind/feed/limit/cursor 组合。
- 发现页（v5.4）：`GET /discover/communities` 活跃社区按 `成员×2 + 作品×3 + 7 日新增成员×5 + 7 日新增作品×4` 排序，返回 `CommunityRecommendation`（community/score/recentMembers7d/recentWorks7d），默认 10 条、最多 50。
- 排行（v5.4/v5.5）：成员榜 `score = 作品×10 + 获赞 + 评论`；作品榜 `score = 去重阅读 + 收藏×5 + 点赞×2 + 评论×3`；均支持 `window=all|7d|30d`（默认 all，非法 400），窗口按服务端 UTC 向前 N 天统计。

## 3.3 问答（v4.7）

- 提问（`kind=question`）与回答（`kind=answer`）都是作品：共用统计、收藏、点赞、评论、举报、审核与发布链路；
- 回答通过 `questionId` 归属到问题；创建回答时必须指向存在且未删除的问题；
- 问题详情页读取 `GET /works/{id}/answers` 获取已发布回答（WorkSummary，倒序分页）；
- 删除问题会级联软删除其下所有回答；回答单独删除不影响问题。

## 3.2 媒体上传与导入（v4.3）

- `POST /media`：png/jpeg/webp/gif，大小 ≤ `MEDIA_MAX_BYTES`，返回 `Media { id, url, mime, size }`；`GET /media/{id}` 公开读取。
- `POST /works/import`：Markdown / 纯文本（UTF-8，≤ 256KB）首行作为标题、其余作为正文，生成草稿；格式不对返回 415，过大返回 413。
- `Work.coverUrl` 允许本服务 `/media/{id}` 地址。

## 4. 评论（Comment）

- 两层楼中楼：一级评论 `parentId = null`；回复的 `parentId` 指向一级评论。
- 回复某条回复时记录 `replyToUserId`，展示「回复 @昵称」；深度不允许超过 2。
- 正文 1–200 字；空内容 `400 comment_empty`，超长 `400 comment_too_long`。
- 只能删除自己的评论（`403 forbidden`）；删除一级评论**级联删除**其回复。
- v3.0 支持评论点赞（独立计数）、作者编辑（写入 `editedAt`）、评论举报；v1.1 不做评论 UI 举报入口。
- 一级评论按时间倒序，回复按时间正序。

## 5. 徽章（Badge）

- 徽章只由**已发布作品的数据**产生；触发在 **T+1** 聚合后，不由发布动作触发。
- 规则维度：`views`（去重阅读）/ `saves`（收藏）；阈值为整数。
- 影响力由运营设定：0–100 的整数（MVP 为固定配置）。
- 同一用户 + 同一规则只派发一次（按 `ruleId + userId` 去重）。
- 派发时写入 `snapshot`（views / uniqueViews / savedBy），**不可篡改**。
- **徽章不可隐藏、不可挑选**；第一印象 = 按影响力降序的前 20 枚。
- 不提供隐藏 / 取消隐藏 / 重新排序接口。

## 5.1 权限模型（v4.6）

- `member` 无管理权限；`moderator` 拥有 `reports:read` / `reports:resolve`；`operator` 额外拥有 `roles:manage`。
- 举报列表/处理需要对应权限，角色修改仅 `operator`；权限随会话实时生效。
- 导入草稿（v4.5）可同时上传封面并以 `coverColor` 指定兜底色。

## 6. 反馈与连接（Reaction / Connection）

- 三档：`feel`（有感觉）/ `want`（想认识）/ `pass`（跳过）。
- 双向 `feel` 或 `want` 成立即 `Connection`；`pass` 不参与连接。
- 已连接状态在用户详情页展示；v1 不提供连接列表与私信。

## 6.1 账号注销（v4.2）

- `DELETE /me`：匿名化资料（昵称「已注销用户」、首字「已」、灰色头像），失效所有会话 token；
- 该用户的已发布作品全部软删除（外部读取 404）；评论保留并显示「已注销用户」；
- 手机号绑定删除后可重新注册；徽章证据仍保留作品标题。

## 7. 动态（Activity）

- 只包含「已连接 ∪ 我反馈过 ∪ 反馈过我」的人（不含自己）。
- 事件：作品发布（`publishedAt`）、徽章派发（`awardedAt`）。
- 按时间倒序，最多 30 条；不做分页。
- 作品事件含封面、摘要（60 字）、类型、阅读/收藏/点赞；徽章事件含规则描述与证据作品。

## 8. 列表与排序

| 列表       | 规则                                                                  |
| ---------- | --------------------------------------------------------------------- |
| 社区成员   | 按 `lastActiveAt` 降序，不含自己                                      |
| 社区代表作 | 已发布作品，按发布时间降序（页面展示最新 5 篇）                       |
| 推荐       | 热度 = `uniqueViews + savedBy × 5`，降序，同分按发布时间降序，最多 20 |
| 我的作品   | 当前用户已发布作品，按发布时间降序                                    |
| 我的徽章   | 影响力降序，最多 20                                                   |
| 评论       | 一级倒序 + 回复正序，全量（v1 不分页）                                |
| 动态       | 时间倒序，最多 30                                                     |

## 9. 举报与审核（v3/v4）

- 同一用户对同一目标只能有一条 `pending` 举报（409）。
- 审核仅 `moderator` / `operator`；处理结果 `dismiss` / `delete_comment` / `delete_work`，决定必须与对象匹配。
- 运营（operator）可修改他人角色，不能改自己；审核使用用户 Bearer + 角色。

## 10. 开发接口（仅演示）

- `simulate-reads`、`advance-day`、`reset`、`switch-user` 只在开发包/内测使用；v1.2 起需要登录。
- 正式包隐藏 DevPanel 入口（`__DEV__`）。

## 10. 决策映射

| 设计决策                   | 契约落点                        |
| -------------------------- | ------------------------------- |
| D-01 UV + 停留 ≥10s        | §3 UV、`POST /works/{id}/views` |
| D-18 已废止、D-33 不可隐藏 | §5、无隐藏端点                  |
| D-29 私信不进 MVP          | §6 连接但无会话接口             |
| D-32 不做人的发现流        | 无「推荐人」端点；推荐仅作品    |
| D-35 两层楼中楼            | §4 评论                         |
| D-36 视频封面占位          | §3 作品类型                     |
| D-37 点赞与真实封面        | §3 计数与封面                   |

> 规则若与设计文档冲突，以本文件 + [openapi.yaml](openapi.yaml) 为准，并回写设计文档。
