# 端点与错误码（共享契约）

> **状态：已完成** ｜ 最后更新：2026-12-12
> 对应当前契约 **v5.2.0**；与 [openapi.yaml](openapi.yaml) 配套的端点映射与语义说明。状态规则见 [../README.md](../README.md#文档状态)。

## 1. 通用约定

| 项       | 约定                                                      |
| -------- | --------------------------------------------------------- |
| Base URL | `/api/v1`（mock 无网络层，函数即接口）                    |
| 认证     | `Authorization: Bearer <token>`；mock 用 `signedIn` 模拟  |
| 内容类型 | `application/json; charset=utf-8`                         |
| 时间     | ISO-8601 UTC，如 `2026-12-12T08:00:00.000Z`               |
| ID       | 字符串（`u1` / `a1` / `v1` / `c1` / `grant-*`）           |
| 错误     | `{ "code": "string", "message": "string" }`               |
| 列表     | 业务排序、有上限（推荐 20、动态 30、评论全量）；v1 不分页 |

## 2. 错误码

| code                                 | HTTP | 场景                     |
| ------------------------------------ | ---- | ------------------------ |
| `unauthorized`                       | 401  | 未登录执行写操作         |
| `invalid_phone`                      | 400  | 手机号格式错误           |
| `nickname_taken`                     | 409  | 昵称重复                 |
| `nickname_locked`                    | 409  | 昵称 30 天内已修改       |
| `not_found`                          | 404  | 作品 / 评论 / 徽章不存在 |
| `forbidden`                          | 403  | 删除他人评论             |
| `comment_empty` / `comment_too_long` | 400  | 评论校验失败             |
| `like_requires_login`                | 401  | 游客点赞                 |

## 3. 端点映射

| 方法 & 路径                        | mock service               | 前端 hook                | 页面          |
| ---------------------------------- | -------------------------- | ------------------------ | ------------- |
| `GET /session`                     | `fetchSession`             | `useSession`             | 全局          |
| `POST /auth/login`                 | `login`                    | `useLogin`               | Login         |
| `POST /auth/password/reset`        | `resetPassword`            | `useResetPassword`       | 重置密码      |
| `PATCH /me/password`               | `changePassword`           | `useChangePassword`      | 修改密码      |
| `POST /auth/logout`                | `logout`                   | `useLogout`              | MyProfile     |
| `PATCH /me`                        | `updateProfile`            | `useUpdateProfile`       | EditProfile   |
| `GET /me`                          | `fetchMyProfile`           | `useMyProfile`           | MyProfile     |
| `GET /me/works`                    | `fetchMyArticles`          | `useMyArticles`          | DevPanel      |
| `GET /me/badges`                   | `fetchMyBadges`            | `useMyBadges`            | DevPanel      |
| `POST /dev/switch-user`            | `switchUser`               | `useSwitchUser`          | DevPanel      |
| `GET /community/members`           | `fetchCommunityMembers`    | `useCommunityMembers`    | Community     |
| `GET /community/works`             | `fetchCommunityArticles`   | `useCommunityArticles`   | Community     |
| `GET /community/works/recommended` | `fetchRecommendedArticles` | `useRecommendedArticles` | Recommended   |
| `GET /works/{id}`                  | `fetchArticle`             | `useArticle`             | ArticleDetail |
| `POST /works/{id}/views`           | `recordArticleView`        | `useRecordArticleView`   | ArticleDetail |
| `PUT /works/{id}/save`             | `toggleArticleSave`        | `useToggleArticleSave`   | ArticleDetail |
| `PUT /works/{id}/like`             | `toggleArticleLike`        | `useToggleArticleLike`   | ArticleDetail |
| `GET /works/{id}/comments`         | `fetchArticleComments`     | `useArticleComments`     | ArticleDetail |
| `POST /works/{id}/comments`        | `addComment`               | `useAddComment`          | ArticleDetail |
| `DELETE /comments/{id}`            | `deleteComment`            | `useDeleteComment`       | ArticleDetail |
| `GET /users/{id}`                  | `fetchPersonDetail`        | `usePersonDetail`        | PersonDetail  |
| `POST /users/{id}/reactions`       | `sendFeedback`             | `useFeedback`            | PersonDetail  |
| `GET /badges/{grantId}`            | `fetchBadgeDetail`         | `useBadgeDetail`         | BadgeDetail   |
| `GET /activity`                    | `fetchActivityFeed`        | `useActivityFeed`        | Activity      |
| `POST /dev/simulate-reads`         | `simulateReads`            | `useSimulateReads`       | DevPanel      |
| `POST /dev/advance-day`            | `advanceDay`               | `useAdvanceDay`          | DevPanel      |
| `POST /dev/reset`                  | `resetMockData`            | `useResetMockData`       | Settings      |

> 字段定义见 [openapi.yaml](openapi.yaml) 与 [data-model.md](data-model.md)。

## 4. 关键语义

- **UV**：`POST /works/{id}/views` 同账号同天只计一次，返回 `{ counted }`。
- **点赞 / 收藏**：`PUT` 为幂等切换，返回最新状态；未登录 401。
- **评论**：两层楼中楼；`parentId` 指向一级评论，`replyToUserId` 生成「回复 @昵称」；删除一级评论级联删除回复。
- **T+1 派发**：`POST /dev/advance-day` 仅演示；真实后端由定时任务在 T+1 聚合后派发。
- **徽章不可隐藏**：没有隐藏/取消隐藏端点（v14 决策）。
- **游客**：可读；反馈、收藏、点赞、评论、改名需登录；重置密码走手机号 + 验证码（无需登录）。
- **密码（v4.8/v4.9）**：注册 / 登录必填 `password`（8–64 字符）；`POST /auth/login` 请求体为 `{ phone, password }`；修改密码 `PATCH /me/password`，重置密码 `POST /auth/password/reset`。

## 5. 变更流程

1. 修改 `openapi.yaml` 开 PR，并在 [CHANGELOG.md](CHANGELOG.md) 记录；
2. 同一 PR 更新 `src/mock/services.ts` 与 `src/api/*`；
3. 前端 / 后端按契约分别生成；
4. 契约测试通过后合并；
5. 更新本页端点表与 [data-model.md](data-model.md)。
