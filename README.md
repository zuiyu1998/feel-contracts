# Contracts（前后端共享契约子仓库）

> **状态：已完成** ｜ 最后更新：2026-12-12
> 前后端、AI 生成与多人协作共用的**唯一接口事实来源**。当前契约版本：**v5.5.0**（社区维度迭代 4–6：归档/处分列表/举报摘要/社区内搜索、发现页与排行、排行时间窗口）

## 1. 这是什么

`docs/contracts` 是前后端共享的契约子仓库（当前以目录形式放在主仓库；后端仓库出现后可转为 git submodule / 独立包）：

- `openapi.yaml`：机器可读的接口契约（38 个路径 / 44 个操作、20 个 schema）；
- `data-model.md`：共享实体、语义与不变量；
- `endpoints.md`：端点 ↔ mock ↔ hook ↔ 页面映射、错误码、关键语义；
- `CHANGELOG.md`：契约版本与变更记录。

前端（mock / hooks / 页面）、后端（接口 / 定时任务 / 迁移）与 AI 生成都只依赖这里，不各自维护接口说明。

## 2. 使用方式

| 角色 | 用法                                                                                |
| ---- | ----------------------------------------------------------------------------------- |
| 前端 | 按 `openapi.yaml` 写 `src/mock/services.ts` 与 `src/api/*` hooks；字段与错误码对齐  |
| 后端 | 按 `openapi.yaml` 生成路由与模型；用契约测试对比 mock 响应                          |
| AI   | 先读本目录三个文件，再读页面设计与工程约定（见 [../ai/README.md](../ai/README.md)） |
| 评审 | 契约变更 PR 必须包含 `CHANGELOG.md` 条目与 mock 同步                                |

## 3. 版本与兼容

1. 版本号 `v1.x`：新增可选字段 / 端点 = minor；删除或改变语义 = major（`v2`）。
2. 冻结窗口：契约合并后 24 小时内不改字段，只允许新增可选字段。
3. 破坏性变更：新增端点或 v2 前缀，提供迁移说明；不得静默改字段。
4. 旧前端兼容：后端至少保留一个 minor 版本的双读/双写期。
5. 每次变更在 `CHANGELOG.md` 记录「版本 / 日期 / 变更 / 影响」。

## 4. 变更流程

```
改 openapi.yaml + data-model / endpoints
   ↓
同一 PR 更新 src/mock/services.ts（含类型）
   ↓
前端 hooks/页面、后端实现分别生成
   ↓
契约测试（同一请求对比 mock 与后端）
   ↓
更新 CHANGELOG 与文档状态
```

- 只改契约不改 mock：视为未完成；
- 只改 mock 不改契约：视为违规；
- 前端不得直接依赖 mock 实现（必须经 `src/api/*`）。

## 5. 转为独立仓库 / submodule

后端仓库建立后：

```sh
# 方案 A：独立仓库 + submodule
git submodule add <contracts-repo-url> docs/contracts
# 方案 B：发布为 npm 包（@feel/contracts），前后端共享类型
```

转为 submodule 后，`docs:check` 不再遍历子仓库内部文件；届时在本页登记其版本与提交号。

## 6. 设计文档映射

契约不是产品文档的副本：这里只放**接口实现必须一致**的规则；产品理由留在设计文档。

| 设计文档                                                | 同步到契约的内容                                                  | 不同步                                  |
| ------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------- |
| [design/user-system.md](../design/user-system.md)       | 认证与会话、权限矩阵、资料约束（昵称 30 天）、不变量              | 身份模型叙事、生命周期指标、合规政策    |
| [design/badge-system.md](../design/badge-system.md)     | 规则维度 / 阈值 / 影响力、T+1、去重、快照不可变、不可隐藏         | 多创建者模型、审核流程、反滥用策略      |
| [design/article-system.md](../design/article-system.md) | 作品类型、发布状态、统计口径、评论规则、证据引用                  | 草稿编辑器、系列 / 合集、审核与 AI 标注 |
| [design/mvp-scope.md](../design/mvp-scope.md)           | 列表上限（推荐 20 / 动态 30）、开发接口仅演示                     | 里程碑、排期、验收指标                  |
| [design/open-questions.md](../design/open-questions.md) | 影响 API 的决策（D-01 / D-29 / D-32 / D-33 / D-35 / D-36 / D-37） | 未定假设、决策机制                      |
| [design/screens/](../design/screens/)                   | 仅行为约束（登录拦截、200 字、两级楼中楼、删除级联）              | 布局、文案、视觉                        |

细则见 [business-rules.md](business-rules.md) 与 [authorization.md](authorization.md)。

## 7. 目录

```
docs/contracts/
├── README.md          本文件：定位、版本、流程、设计映射
├── openapi.yaml       OpenAPI 3.1 契约
├── data-model.md      实体与不变量
├── endpoints.md       端点映射、错误码、关键语义
├── business-rules.md  业务规则（UV / 评论 / 徽章 / 动态 / 列表）
├── authorization.md   权限矩阵与鉴权错误
└── CHANGELOG.md       版本记录
```
