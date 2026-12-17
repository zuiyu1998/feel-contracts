# 契约变更记录

> **状态：已完成** ｜ 最后更新：2026-12-12
> `docs/contracts` 的版本与变更历史。状态规则见 [../README.md](../README.md#文档状态)。

## 版本规则

- `v1.x`：新增可选字段 / 端点（minor）；语义修正（patch）；
- `v2`：删除字段、改变语义、破坏兼容（major，需迁移说明）。

## 变更记录

### v1.0.0 · 2026-12-12

**首次定稿**，覆盖当前 MVP 的全部前后端接口：

- 认证：`GET /session`、`POST /auth/login`、`POST /auth/logout`、`PATCH /me`；
- 社区：成员、代表作、推荐（热度 = 去重阅读 + 收藏 × 5）；
- 作品：详情（图文 / 视频）、UV、收藏、点赞、评论（两级楼中楼）；
- 用户：第一印象（前 20 + 三档反馈 + 连接判定）；
- 徽章：详情、我的徽章、T+1 派发演示接口；
- 动态：已连接 / 互动过的人的作品与徽章事件；
- 开发接口：模拟阅读、推进一天、重置、切换账号。

**兼容说明**：以 mock 为参考实现；后端实现需通过「同一请求对比 mock 响应」的契约测试。破坏性变更从 v2 开始记录。

### v1.1.0 · 2026-12-12

**契约修订**（实现驱动，只补声明，不改现有语义）：

- 公开读接口补 `security: []`（G-01）：`/community/*`、`/works/{id}`、`/works/{id}/views`、`/works/{id}/comments`（GET）、`/users/{id}`、`/badges/{grantId}`；
- 写接口补声明：`PATCH /me`、`GET /me*`、`POST /auth/logout`、`DELETE /comments/{id}` 的 401，收藏 / 点赞 / 阅读 / 评论 / 反馈的 404（G-02）；
- `/dev/*` 补 `security: []` 与 400/404，`simulate-reads` 的 `count` 增加 `maximum: 100000`；
- `Session` 增加可选 `token` 字段（G-14）。

**未纳入 v1.1**（留待 v2，见设计文档 §12）：`Work.body` 在列表里返回全文（G-05，建议拆 WorkSummary）、`CommunityArticle` 未被任何端点引用（G-04）、分页（G-08）、UV 与 T+1 的时区（G-12）。

### v1.2.0 · 2026-12-12

**新增作品发布链路**：

- `POST /works` 新建草稿（标题 1–100 字、正文 ≤20000 字、视频需 `durationSeconds`）；
- `PATCH /works/{id}` 编辑自己的草稿（已发布返回 `409 work_locked`）；
- `POST /works/{id}/publish` 发布（重复发布返回 `409 already_published`）。

**安全与限流**：

- `/dev/*` 改为需要登录（移除 v1.1 的 `security: []`，补 401）；
- 所有操作补 `429 TooManyRequests` 声明与 `TooManyRequests` 响应组件。

### v1.3.0 · 2026-12-12

**列表与草稿**：

- `GET /me/works` 增加可选 `status`（published 默认 / draft / all），解决草稿创建后无法再列出的缺口；
- `GET /community/works`、`GET /me/works`、`GET /works/{id}/comments`、`GET /activity` 增加可选 `limit`（1–50）与 `cursor`（不透明游标）做 keyset 分页，不传时保持原有行为；
- 上述接口补 `400`（非法 limit/cursor/status）声明；顺带清理 v1.1 引入的重复 400 声明。

**语义补充**：

- `POST /works/{id}/views` 注明 UV 按服务端 `UV_DAY_TZ`（默认 UTC）归日。

**未纳入 v1.3**：`WorkSummary`（列表不再返回 `body`）属破坏性变更，留给 v2；`GET /community/works/recommended` 保持固定前 20，不分页。

### v2.0.0 · 2026-12-13

**破坏性变更（需要前端同步）**：

- 新增 `WorkSummary`：列表用作品摘要，不含 `body`，新增 `excerpt`（正文前 60 字）与 `stats`；
- `GET /community/works`、`GET /community/works/recommended`、`GET /me/works` 的响应元素从 `Work` 改为 `WorkSummary`；作品详情 `GET /works/{id}` 仍返回完整 `Work`；
- 删除未被任何端点引用的 `CommunityArticle`（G-04）。

**迁移**：列表卡片改用 `excerpt` 展示摘要、直接读 `stats`（无需再单独请求详情）；需要正文时请求 `GET /works/{id}`。

### v3.0.0 · 2026-12-13

**评论**：

- `Comment` 增加 `likes` / `liked` / `editedAt`；
- `PUT /comments/{id}/like` 幂等点赞切换；
- `PATCH /comments/{id}` 作者编辑（1–200 字，写入 `editedAt`）；
- `POST /comments/{id}/reports` 举报评论（同一用户同一评论只能有一条 pending 举报，409）。

**作品**：

- `POST /works/{id}/unpublish` 下架（published → draft，`publishedAt` 置空，409 `not_published`）；
- `DELETE /works/{id}` 软删除，之后任何读取都 404；徽章证据仍可解析标题。

**举报审核**：

- 新增 `Report` schema 与运营接口 `GET /moderation/reports`、`POST /moderation/reports/{id}/resolve`；
- 鉴权使用 `X-Moderator-Token`（apiKey，`MODERATOR_TOKEN` 配置），不占用用户 Bearer token；
- 处理结果：`dismiss`（忽略）或 `delete_comment`（删除被举报评论，级联回复）。

### v4.0.0 · 2026-12-14

**用户角色**：

- `User` 增加 `role`：`member`（默认）/ `moderator`（可审核举报）/ `operator`（可改角色）；
- 审核接口改为用户 Bearer + 角色权限（`moderator` 或 `operator`），移除 `X-Moderator-Token`；
- 新增 `PATCH /moderation/users/{id}/role`（仅 operator，不能改自己的角色）；
- 运营账号通过 `OPERATOR_PHONES` 环境变量在登录时提升为 `operator`。

**作品举报**：

- `POST /works/{id}/reports` 举报作品；`Report.targetType` 增加 `work`；
- 处理决定增加 `delete_work`（软删除作品）；决定必须与举报对象匹配。

### v4.1.0 · 2026-12-15

**token 刷新（向后兼容，minor）**：

- 新增 `POST /auth/refresh`：用当前 Bearer token 换一个新 token；
- 轮换语义：旧 token 立即失效（并发刷新只有一个成功），有效期从刷新时刻重新计算；
- 过期 / 失效 / 缺失 token 返回 `401 unauthorized`；响应为 `Session`（含新 `token`）。

### v4.2.0 · 2026-12-15

**用户注销**：

- 新增 `DELETE /me`：注销当前账号，返回 `204`；
- 服务端语义：匿名化资料（昵称/首字/头像色）、删除手机号绑定与全部会话 token、软删除该用户的作品；评论保留但显示为「已注销用户」；
- 手机号绑定删除后可重新注册为新账号；徽章证据作品仍保留标题。

### v4.3.0 · 2026-12-15

**文章上传（向后兼容，minor）**：

- `POST /media` 上传图片（png/jpeg/webp/gif，≤ `MEDIA_MAX_BYTES`），返回 `Media`（id/url/mime/size）；
- `GET /media/{id}` 公开读取图片，可长期缓存；
- `POST /works/import` 上传 Markdown / 纯文本生成草稿（首行标题 + 正文，UTF-8，≤256KB）；
- `Work.coverUrl` 允许本服务 `/media/{id}` 地址（不再只接受 http(s) 外链）；
- 新增 `413 PayloadTooLarge` / `415 UnsupportedMediaType` 响应组件。

### v4.4.0 · 2026-12-15

**注册新用户**：

- 新增 `POST /auth/register`：手机号（11 位）+ 昵称（2–20 字）注册，成功后自动登录并返回 `Session`（含 token）；
- 手机号全局唯一（已注册返回 `409 phone_exists`），昵称沿用唯一约束（`409 nickname_taken`）；
- `POST /auth/login` 对未注册手机号返回 `404 account_not_found`；
- 注销（`DELETE /me`）会解除手机号绑定，之后可用同一手机号重新注册。

### v4.5.0 · 2026-12-15

**文章导入支持封面（向后兼容，minor）**：

- `POST /works/import` 增加可选 multipart 字段 `cover`（封面图片，校验规则同 `POST /media`）与 `coverColor`（封面底色，默认 `#E5E7EB`）；
- 传入 `cover` 时草稿的 `coverUrl` 直接指向保存后的 `/media/{id}`；
- 其余语义不变（首行标题、正文 ≤20000 字、UTF-8、文件 ≤256KB）。

### v4.6.0 · 2026-12-15

**基于角色的权限管理（向后兼容，minor）**：

- 权限模型 `Permission`：`reports:read`、`reports:resolve`、`roles:manage`；
- 角色 → 权限：`member` 无管理权限；`moderator` = reports:read + reports:resolve；`operator` 额外拥有 roles:manage；
- `Session` 增加 `permissions`（当前会话权限数组，游客为空数组）；
- 新增 `GET /moderation/users`（`roles:manage`）：用户列表，支持 `role` 筛选与 keyset 分页；
- 审核接口 403 语义：缺少对应权限时返回 `403 forbidden`。

### v4.7.0 · 2026-12-16

**问答与文章平级（向后兼容，minor）**：

- `Work.kind` 增加 `question`（提问）与 `answer`（回答）；两者与文章/视频同属作品，共用草稿、发布、下架、删除、评论、点赞、收藏、举报链路；
- 作品与摘要增加 `questionId`（仅 `kind=answer` 有值，指向问题作品 id）；
- `POST /works` 支持 `kind=question`（不接受 `durationSeconds`）与 `kind=answer`（必须提供 `questionId`，且必须指向存在且未删除的问题作品；非回答类型不接受 `questionId`）；
- 新增 `GET /works/{id}/answers`：问题的已发布回答列表（WorkSummary，按发布时间倒序，keyset 分页）；id 非问题作品或不存在时返回 404；
- 删除问题（`DELETE /works/{id}` 或审核删除）时，其下回答一并软删除。

### v4.7.1 · 2026-12-16

**契约修正**：

- `GET /works/{id}/answers` 是公开读接口（游客可读），补 `security: []`；
- 此前漏标导致契约测试按需要鉴权校验，带无效 token 访问已存在问题时会误报 ST401。

### v4.8.0 · 2026-12-16

**密码注册与密码登录（破坏性变更）**：

- `POST /auth/register` 请求体增加必填 `password`（8–64 个字符）；密码以 Argon2id 哈希存储，不落明文；不符合规则返回 `400 invalid_password`；
- `POST /auth/login` 请求体改为 `{ phone, password }`（移除验证码 mock 语义）；密码错误返回 `401 invalid_credentials`，未注册手机号仍返回 `404 account_not_found`；
- 旧的无密码账号（`password_hash` 为空）登录返回 `401 invalid_credentials`；
- 种子演示账号（手机号 `13800000001`–`13800000004`）统一使用演示密码 `feel-demo-123456`。

### v4.8.1 · 2026-12-16

**契约修正**：

- `PATCH /me` 请求体 `avatarColor` 声明为 8 色枚举（此前只写 `type: string`，与服务端白名单校验不一致）；
- 新增仓库根目录 `schemathesis.toml`：契约测试关闭自动注册/登录（保持未鉴权 fuzz 语义）。

### v4.9.0 · 2026-12-16

**修改密码 / 重置密码（向后兼容，minor）**：

- 新增 `PATCH /me/password`：已登录用户校验当前密码后修改密码，成功后撤销除当前 token 外的其他会话；当前密码错误 `400 invalid_current_password`，新密码不合规 `400 invalid_password`；
- 新增 `POST /auth/password/reset`：未登录通过手机号 + 验证码 + 新密码重置密码，成功后撤销该账号全部会话；验证码错误 `400 invalid_code`，未注册 `404 account_not_found`；
- 验证码在开发/演示环境使用固定 mock 值（`SMS_MOCK_CODE`，默认 `123456`），生产需替换为真实短信服务；
- 新密码规则与注册一致：8–64 个字符，以 Argon2id 哈希存储。

### v4.9.1 · 2026-12-16

**契约修正**：

- `POST /auth/password/reset` 验证码错误从 `400 invalid_code` 调整为 `401 invalid_code`（验证码属于凭证校验失败；避免 schema-valid 请求返回 400 的契约测试误报），响应声明补 `401`。

### v5.0.0 · 2026-12-16

**社区维度（破坏性）**：

- 新增 `Community`（id/name/description/avatarColor/rules/status/memberCount/workCount/createdAt/joined/myRole）、`CommunityRole`（owner/admin/moderator/member）、`CommunityStatus`（active/archived）、`CommunityMembership`、`MyCommunity`；`CommunityMember` 增加 `role` / `joinedAt`；
- 新增 `GET /communities/{id}`、`GET /communities/{id}/members?role=&q=&limit=&cursor=`、`POST /communities/{id}/join`、`DELETE /communities/{id}/join`、`PATCH /communities/{id}/members/{userId}/role`、`GET /me/communities`、`GET /communities/{id}/works?kind=&limit=&cursor=`、`GET /communities/{id}/works/recommended?limit=`；
- `POST /works` 与 `POST /works/import` 增加可选 `communityId`（默认用户主社区，必须是成员）；回答必须与问题同社区；新增 `403 not_community_member`、`404`（社区不存在）；
- 旧 `/community/members`、`/community/works`、`/community/works/recommended` 标记 `deprecated: true`：v5.0 起为兼容别名，等价于主社区（游客为默认社区 `c1`）的对应 `/communities/{id}/*` 列表；
- 加入/退出：`owner` 不能退出（`409 owner_cannot_leave`）；退出主社区会切换到其他已加入社区，若无其他社区返回 `409 home_community_locked`；
- 角色管理：owner/admin 可设置 member/moderator/admin（admin 仅可管理 member/moderator），平台 operator 可管理任意社区；不能设置 owner、不能改自己；
- 作品列表/推荐按社区隔离；`GET /communities/{id}/works` 支持 `kind` 筛选；
- 数据：`communities` 增加 description/avatar_color/rules/status/updated_at；新增 `community_members` 表（回填现有用户）。

### v5.1.0 · 2026-12-16

**社区维度迭代 2（向后兼容，minor）**：

- 新增 `GET /communities`（社区列表，名称搜索 + keyset 分页）、`POST /communities`（创建，创建者为 owner，每用户上限 `MAX_COMMUNITIES_PER_USER`）、`PATCH /communities/{id}`（编辑资料，owner/admin/operator）；名称唯一冲突 `409 community_name_taken`，超限 `409 community_limit_reached`；
- 新增公告：`GET/POST /communities/{id}/announcements`、`PATCH/DELETE /communities/{id}/announcements/{announcementId}`；`Community` 增加 `latestAnnouncement`（null 或最新公告）；
- 新增置顶/精选：`POST /communities/{id}/pins`（`kind: pin|feature`，置顶每社区最多 3 篇，超限 `409 pin_limit_reached`）、`DELETE /communities/{id}/pins/{workId}?kind=pin|feature`；`GET /communities/{id}/works` 增加 `?feed=latest|pinned|featured`；
- 举报按社区：`Report` 增加 `communityId`；`GET /moderation/reports` 增加 `?communityId=` 筛选，平台 moderator/operator 可见全部，社区 owner/admin/moderator 仅可见并处理其管理的社区；
- 新增 schema：`Announcement`、`CommunityPin`。

### v5.2.0 · 2026-12-16

**社区维度迭代 3（向后兼容，minor）**：

- 成员管理：`DELETE /communities/{id}/members/{userId}`（移除成员，owner/admin/operator）、`PUT /communities/{id}/owner`（转让 owner，原 owner 降为 admin）；主社区被移除/封禁且无其他已加入社区时 `409 home_community_locked`；
- 处分：`POST/DELETE /communities/{id}/members/{userId}/mute`（禁言 1–2592000 秒）、`POST /communities/{id}/bans`、`DELETE /communities/{id}/bans/{userId}`（封禁/解封）；被禁言/封禁用户在该社区发帖、导入、评论返回 `403 community_muted` / `403 community_banned`，被封禁用户 `POST /join` 返回 `403 community_banned`；新增 schema `CommunitySanction`；
- 统计：`GET /communities/{id}/stats`（公开）返回 `CommunityStats`：成员数、已发布作品数、汇总阅读/去重阅读/收藏/点赞、评论数、7 日新增成员/作品；
- 动态：`GET /activity` 增加可选 `?communityId=`，按社区过滤作品发布与徽章派发事件；
- 新增错误码：`community_banned`(403)、`community_muted`(403)。

### v5.3.0 · 2026-12-16

**社区维度迭代 4（向后兼容，minor）**：

- 社区归档：`POST /communities/{id}/archive`、`POST /communities/{id}/unarchive`（owner/admin 或平台 operator，返回 `Community`）；归档后社区只读：`POST /join`、发帖/导入、评论、发布草稿返回 `403 community_archived`；社区列表仅展示 active，详情/列表/统计仍可读；
- 处分列表：`GET /communities/{id}/bans?limit=&cursor=`（owner/admin/moderator 或平台 operator），返回 `CommunitySanction[]`（创建时间倒序，keyset 分页）；
- 举报目标摘要：`Report` 增加必填 `target`（`ReportTarget | null`）：作品举报含 `workId/workTitle/authorId/excerpt`；评论举报含 `workId/workTitle/authorId/body`；
- 社区内搜索：`GET /communities/{id}/works` 增加 `?q=`（≤50 字符，在社区作品标题/正文中不区分大小写搜索，可与 kind/feed/limit/cursor 组合）；
- `POST /communities/{id}/join`、`POST /works/{id}/comments`、`POST /works/{id}/publish` 响应补充 403；新增错误码 `community_archived`(403)；新增 schema `ReportTarget`。

### v5.4.0 · 2026-12-16

**社区排行与发现页（向后兼容，minor）**：

- 新增 `GET /discover/communities?limit=`（公开）：活跃社区推荐发现页，按热度分排序（`成员数×2 + 已发布作品数×3 + 7 日新增成员×5 + 7 日新增作品×4`），默认 10 条、最多 50；
- 新增 `GET /communities/{id}/leaderboard/members?limit=`（公开）：成员贡献排行，`score = 已发布作品数×10 + 作品获赞数 + 社区作品下评论数`，同分按作品数、用户 id；默认 20、最多 50；
- 新增 `GET /communities/{id}/leaderboard/works?limit=`（公开）：作品热度排行，`score = 去重阅读 + 收藏×5 + 点赞×2 + 评论×3`，同分按发布时间倒序、作品 id；默认 20、最多 50；
- 新增 schema：`CommunityRecommendation`、`CommunityMemberRanking`、`CommunityWorkRanking`。

### v5.5.0 · 2026-12-16

**排行榜时间窗口（向后兼容，minor）**：

- `GET /communities/{id}/leaderboard/members` 与 `GET /communities/{id}/leaderboard/works` 增加可选 `?window=all|7d|30d`（默认 `all`；非法值 400）；
- 成员榜窗口：仅统计窗口内发布的作品（`workCount` 与这些作品当前累计获赞 `likesReceived`）以及窗口内发表的本社区作品评论（`commentCount`）；
- 作品榜窗口：仅包含窗口内发布的作品；`commentCount` 仍为作品当前全部评论数，`score` 仍按当前累计统计（去重阅读/收藏/点赞/评论）计算；
- 排序、`rank` 与响应 schema 不变；窗口按服务端当前 UTC 时间向前 N 天计算。

### v5.6.0 · 2026-12-17

**社区自定义等级徽章（D&D 风格 1–20 级，向后兼容，minor）**：

- 新增 `GET /communities/{id}/badge-levels`（公开）：返回 1–20 级徽章名称、是否自定义；默认名称为 `社区名称 + lv + 等级`（如 `Feel 社区lv1`）；
- 新增 `PUT /communities/{id}/badge-levels/{level}`（owner/admin 或平台 operator）：设置该级自定义名称（1–30 字，去首尾空白，禁止控制字符）；`DELETE /communities/{id}/badge-levels/{level}` 重置为默认名称（幂等，返回 `custom=false`）；
- 新增 `PUT /communities/{id}/members/{userId}/badge`（owner/admin/moderator 或平台 operator，目标须为当前社区成员）：授予或调整成员的社区等级徽章（1–20 级，每社区每人一枚，重新授予会替换并刷新 `awardedAt`）；`DELETE /communities/{id}/members/{userId}/badge` 撤销徽章；成员退出/被移除/被封禁/注销时自动清理其社区徽章；
- 新增 `GET /me/community-badges`：我获得的社区徽章列表（含社区名、等级、名称、授予时间，按授予时间倒序）；
- `CommunityMember` 增加必填 `communityBadge`（`CommunityBadge | null`）：成员列表、角色调整、成员移除/转让等响应返回成员当前社区徽章；成员贡献排行榜嵌套成员同样返回；
- 新增 schema：`CommunityBadge`、`CommunityBadgeLevel`、`MyCommunityBadge`。

### v5.7.0 · 2026-12-17

**社区贡献经验、自动升级与自动发徽章（向后兼容，minor）**：

- 成员在社区内通过贡献自动累积经验：发帖 `+20`（发布时一次性）、获赞 `+5`（作品作者获得；每个点赞者对该作品仅一次；排除自赞；点赞者与作者均须为当前社区成员）、评论 `+5`（评论作者获得，每条一次，作者须为当前社区成员）、每日活跃 `+10`（社区成员当日首次发帖/评论/点赞，UTC 自然日一次）；经验为单调累计（取消点赞/下架/删除不扣减），流水按事件幂等去重；
- 等级阈值采用 D&D 5e 1–20 级累计经验表：0/300/900/2700/6500/14000/23000/34000/48000/64000/85000/100000/120000/140000/165000/195000/225000/265000/305000/355000；
- 自动发徽章：首次获得经验或升级后，若成员尚无徽章或新等级高于当前徽章等级，自动发放/更新为当前等级的社区徽章（名称按社区等级配置实时计算）；手动授予更高等级保留不被降级；撤销后下次经验事件会按当前等级重新自动发放；
- 成员退出/被移除/被封禁/账号注销时清理其该社区经验、经验流水与徽章；
- `GET /communities/{id}/members/{userId}/xp`（公开；目标须为当前社区成员，否则 404）：返回 `CommunityMemberXp`——`communityId, userId, xp, level, nextLevelXp（满级为 null）, updatedAt（无经验记录为 null）`；`CommunityMemberRanking` 增加 `xp`、`level`；新增 schema `CommunityMemberXp`。

### 待办

- [ ] 后端骨架生成后，补充每个端点的真实错误示例；
- [ ] 引入契约测试（mock vs HTTP）并接入 CI；
- [ ] 从 OpenAPI 生成共享 TS 类型，替换手写类型。
