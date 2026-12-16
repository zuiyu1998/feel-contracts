# 权限与认证（接口规范）

> **状态：已完成** ｜ 最后更新：2026-12-12
> 接口级权限矩阵与错误语义。产品角色说明见 [../design/user-system.md](../design/user-system.md) §6。
> 状态规则见 [../README.md](../README.md#文档状态)。

## 1. 身份与凭据

| 主体                 | 说明                                                           |
| -------------------- | -------------------------------------------------------------- |
| guest（游客）        | 未登录；只读                                                   |
| member（成员）       | 已登录；可写（反馈、收藏、点赞、评论、资料）                   |
| moderator / operator | 社区管理员 / 运营（v4）：审核举报、处理决定；operator 可改角色 |
| operator             | 运营（后台，不在 App 内）：徽章规则与影响力、封禁              |

- 认证方式：手机号 + 验证码（mock 固定 `123456`）；v1.1 接短信。
- 会话：`GET /session` 返回 `{ signedIn, user }`；登出 `POST /auth/logout`。
- 正式环境使用 `Authorization: Bearer <token>`；token 由 `POST /auth/login` 返回。

## 1.1 权限模型（v4.6）

- 权限：`reports:read`、`reports:resolve`、`roles:manage`；
- `member`：无管理权限；`moderator`：`reports:read` + `reports:resolve`；`operator`：再加 `roles:manage`；
- `Session.permissions` 返回当前会话权限数组（游客为空）；缺权限返回 `403 forbidden`；
- `GET /moderation/users`（`roles:manage`）：用户列表，支持 `role` 筛选与分页。

## 2. 权限矩阵（v1）

| 操作                                     | guest  | member                                                          | 接口                                                     |
| ---------------------------------------- | ------ | --------------------------------------------------------------- | -------------------------------------------------------- |
| 浏览社区 / 作品 / 评论 / 第一印象 / 动态 | ✅     | ✅                                                              | 所有 GET                                                 |
| 浏览提问 / 回答列表                      | ✅     | ✅                                                              | `GET /works/{id}`、`GET /works/{id}/answers`（游客可读） |
| 提交三档反馈                             | ❌ 401 | ✅                                                              | `POST /users/{id}/reactions`                             |
| 收藏 / 点赞切换                          | ❌ 401 | ✅                                                              | `PUT /works/{id}/save`、`/like`                          |
| 发表评论 / 回复                          | ❌ 401 | ✅                                                              | `POST /works/{id}/comments`                              |
| 删除评论                                 | ❌ 401 | ✅ 仅自己的（403 他人）                                         | `DELETE /comments/{id}`                                  |
| 加入社区                                 | ❌ 401 | ✅（被封禁 403）                                                | `POST /communities/{id}/join`                            |
| 退出社区                                 | ❌ 401 | ✅（owner 409）                                                 | `DELETE /communities/{id}/join`                          |
| 创建/编辑社区                            | ❌ 401 | 创建 ✅；编辑 owner/admin/operator                              | `POST /communities`、`PATCH /communities/{id}`           |
| 成员角色                                 | ❌     | owner/admin/operator（admin 仅 member/moderator）               | `PATCH /communities/{id}/members/{userId}/role`          |
| 移除成员/封禁/解封/转让                  | ❌     | owner/admin/operator                                            | `DELETE /members/{userId}`、`/bans`、`PUT /owner`        |
| 禁言/解除禁言                            | ❌     | owner/admin/moderator/operator                                  | `POST/DELETE /members/{userId}/mute`                     |
| 公告/置顶/精选                           | ❌     | owner/admin/operator                                            | `/announcements`、`/pins`                                |
| 审核举报（社区范围）                     | ❌     | 平台 moderator/operator 全部；社区 owner/admin/moderator 本社区 | `GET /moderation/reports`                                |
| 编辑资料                                 | ❌ 401 | ✅                                                              | `PATCH /me`                                              |
| 重置密码                                 | ✅     | —                                                               | `POST /auth/password/reset`（手机号 + 验证码 + 新密码）  |
| 修改密码                                 | ❌ 401 | ✅（校验当前密码）                                              | `PATCH /me/password`                                     |
| 退出登录                                 | —      | ✅                                                              | `POST /auth/logout`                                      |
| 注销账号                                 | ❌ 401 | ✅ 仅自己                                                       | `DELETE /me`                                             |
| 开发接口                                 | ❌ 401 | ✅（v1.2 起需登录）                                             | `/dev/*`                                                 |
| 举报评论 / 作品                          | ❌ 401 | ✅（同一目标仅一条 pending）                                    | `/comments/{id}/reports`、`/works/{id}/reports`          |
| 审核举报                                 | ❌     | 仅 moderator / operator                                         | `/moderation/reports*`                                   |
| 修改角色                                 | ❌     | 仅 operator，不能改自己                                         | `/moderation/users/{id}/role`                            |

## 3. 错误语义

| 场景                    | 状态码 | code                                 |
| ----------------------- | ------ | ------------------------------------ |
| 未登录写操作            | 401    | `unauthorized`                       |
| 手机号格式错误          | 400    | `invalid_phone`                      |
| 昵称重复                | 409    | `nickname_taken`                     |
| 昵称 30 天内已改        | 409    | `nickname_locked`                    |
| 资源不存在              | 404    | `not_found`                          |
| 删除他人评论            | 403    | `forbidden`                          |
| 评论为空 / 超长         | 400    | `comment_empty` / `comment_too_long` |
| 用户未注册（登录/重置） | 404    | `account_not_found`                  |
| 密码错误                | 401    | `invalid_credentials`                |
| 密码不符合规则          | 400    | `invalid_password`                   |
| 当前密码错误            | 400    | `invalid_current_password`           |
| 重置验证码错误          | 401    | `invalid_code`                       |
| 游客点赞                | 401    | `like_requires_login`                |

## 4. 实现要求

1. 认证中间件：解析 token → 注入 `request.user`；缺失 token 且操作为写 → 401。
2. 资源级鉴权：评论删除、资料修改必须校验资源归属；不得只靠前端隐藏按钮。
3. 游客读接口不得返回他人隐私（收藏/点赞明细、未发布草稿）。
4. 管理角色（moderator / operator）使用用户 Bearer + `role` 鉴权；operator 由 `OPERATOR_PHONES` 在登录时提升。
5. 所有鉴权失败返回统一错误体 `{ code, message }`，前端据此提示登录或拒绝。
