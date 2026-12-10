# YShop CRM 项目知识库导航

> 本文件用于导航和定位知识，不替代各专题文档。项目事实以源码、配置和有依据的实际验证记录为准；推断、待验证事项及学习者反馈应明确标注。

## 项目简介

YShop CRM 由 Java/Spring Boot 多模块后端和 Vue 3/Vite 管理端组成。CRM 后端位于 `yshop-crm/yshop-module-crm/`，前端位于 `yshop-crm-vue/`，本知识库重点覆盖 CRM 业务和本地启动流程。整体技术栈、模块关系及架构细节见下方概览文档。

## 当前启动状态

- Task 0～Task 4：按当前任务约定已完成；后端构建、启动及 Swagger 访问有 2026-12-01 验证记录。
- Task 5 已同步前端锁文件，依赖安装待验证。
- 前端启动及前后端登录联调尚未验证。历史启动计划曾使用不同的 Task 编号，详见 [启动方案](development/startup-plan.md)；历史记录保留其原始编号。

## 文档索引

### 项目概览与架构

| 文档 | 用途 |
|------|------|
| [01-project-overview.md](01-project-overview.md) | 项目基本信息、技术栈、业务范围及待确认事项；了解项目时优先阅读 |
| [02-project-structure.md](02-project-structure.md) | 仓库目录、后端模块、前端入口与源码定位路径 |
| [03-architecture.md](03-architecture.md) | 前后端架构、认证鉴权、多租户、数据访问、异步任务及配置关系 |

### 后端开发知识

| 文档 | 用途 |
|------|------|
| [backend/module-list.md](backend/module-list.md) | Maven 模块和 CRM 业务包索引；新增或定位后端业务时阅读 |
| [backend/api-inventory.md](backend/api-inventory.md) | CRM Controller 接口、权限及前后端接口差异；静态映射，修改接口时需对照源码复核 |
| [backend/database-tables.md](backend/database-tables.md) | CRM 数据表、实体、逻辑关联及字段注意事项；修改持久化逻辑时阅读 |
| [backend/core-business-flow.md](backend/core-business-flow.md) | 线索、客户、商机、合同、审批、回款、发票及任务流程；修改业务规则时阅读 |

### 前端开发知识

| 文档 | 用途 |
|------|------|
| [frontend/module-list.md](frontend/module-list.md) | 前端结构、路由生成、菜单与权限、CRM 页面状态 |
| [frontend/page-api-mapping.md](frontend/page-api-mapping.md) | 页面、API 方法与后端接口映射；静态映射结论，修改页面或调用时需对照源码复核 |

### 环境配置、启动与验证

| 文档 | 用途 |
|------|------|
| [development/startup-guide.md](development/startup-guide.md) | 本地后端与前端操作指导；后端历史实测与前端未实测状态分开标明 |
| [development/startup-verification.md](development/startup-verification.md) | 2026-11-15 数据库/Redis及 2026-12-01 后端构建启动的历史验证依据；不是当前环境复验 |
| [development/startup-plan.md](development/startup-plan.md) | 2026-11-12 制定的历史环境方案；安装状态、任务编号及步骤不代表当前状态 |
| [development/startup-audit.md](development/startup-audit.md) | 基于源码与配置的静态启动审计；其中指南问题清单对应旧版本，不能视作当前运行验证 |

### 测试与验证

| 文档 | 用途 |
|------|------|
| [testing/existing-tests.md](testing/existing-tests.md) | 后端现有测试、测试基类和规范，以及前端检查方式；编写测试前阅读 |

### 开发规范、决策与会话记录

| 文档 | 用途 |
|------|------|
| [../AGENTS.md](../AGENTS.md) | Codex 仓库级规则、按任务加载上下文及维护约定 |
| [../.clinerules/00-global.md](../.clinerules/00-global.md) | 全局开发、教学协作、权限及知识库维护规则 |
| [../.clinerules/01-backend.md](../.clinerules/01-backend.md) | Java、XML、Maven 后端开发规则 |
| [../.clinerules/02-session-logging.md](../.clinerules/02-session-logging.md) | Cline 与 Codex 共用的会话记录内容、每日编号、冲突处理及创建后验证规则 |
| [Codex 规则与上下文迁移](session-logs/2026-12-09-Codex规则与上下文迁移.md) | 规则映射、共享知识库复用及迁移时的静态验证 |
| [Codex 规则迁移后首次会话验收](session-logs/2026-12-09-Codex规则迁移后首次会话验收.md) | 启动指令可见性、按需读取及 Task 5 恢复结果 |
| [Codex 项目配置只读兼容性审查](session-logs/2026-12-09-Codex项目配置只读兼容性审查.md) | 0.172.0 配置兼容性、项目层过滤和主目录故障实测 |
| [Codex 迁移收尾与复验](session-logs/2026-12-09-Codex迁移收尾与复验.md) | 获准调整、严格配置加载及原生规则发现的复验证据 |
| [Codex 迁移正常用户环境最终验收](session-logs/2026-12-09-Codex迁移正常用户环境最终验收.md) | 正常 Windows 会话的配置加载、模型回复和权限验收 |
| [Codex 迁移知识库遗留整理](session-logs/2026-12-10-Codex迁移知识库遗留整理.md) | 启动任务编号、历史证据口径和业绩接口条目的定向整理 |
| [Codex会话日志编号规则同步](session-logs/2026-12-10-01-Codex会话日志编号规则同步.md) | Codex 项目规则同步和按新编号首次归档的验证记录 |
| [前端环境与启动记录查询](session-logs/2026-12-10-02-前端环境与启动记录查询.md) | 前端工具链、前后端端口及历史启动问题的文档核对 |
| [前端 pnpm 锁文件兼容性分析](session-logs/2026-12-10-03-前端pnpm锁文件兼容性分析.md) | 前端冻结安装报错、pnpm 版本和锁文件格式核对 |
| [前后端连接方式核对](session-logs/2026-12-11-01-前后端连接方式核对.md) | 本地直连方式、启动脚本对应的后端地址及监听状态 |
| [memory-bank/decisions.md](memory-bank/decisions.md) | 经确认的长期开发、环境与协作决策及其依据；AI 建议或未确认选择不作为正式决定 |

### 当前任务进度与长期上下文

| 文档 | 用途 |
|------|------|
| [memory-bank/activeContext.md](memory-bank/activeContext.md) | 当前阶段、已完成事项和下一步工作；快速了解当前状态 |
| [memory-bank/progress.md](memory-bank/progress.md) | 阶段性进度和已完成任务记录 |
| [memory-bank/techContext.md](memory-bank/techContext.md) | 已记录的工具版本、环境和技术上下文；环境状态应注意验证日期 |
| [session-logs/2026-12-01-后端启动指导.md](session-logs/2026-12-01-后端启动指导.md) | 2026-12-01 后端 Task 4 的启动指导与验证记录，日志编号与现行编号一致 |
| [session-logs/2026-12-07-知识库规则审计.md](session-logs/2026-12-07-知识库规则审计.md) | 本次知识库与规则审计记录 |
| [session-logs/2026-12-07-专题文档质量整理.md](session-logs/2026-12-07-专题文档质量整理.md) | 本次专题文档审计、整理范围和验证记录 |
| [session-logs/2026-12-07-memory-bank决策记录初始化.md](session-logs/2026-12-07-memory-bank决策记录初始化.md) | 本次决策候选审查、确认过程和文件初始化记录 |

## 按任务选择阅读顺序

| 任务类型 | 建议优先阅读 |
|----------|--------------|
| 初次了解项目或架构 | 本 README、`01-project-overview.md`、`02-project-structure.md`、`03-architecture.md` |
| 修改后端接口或业务 | `backend/module-list.md`、`backend/api-inventory.md`，再按需阅读 `backend/core-business-flow.md` 与 `backend/database-tables.md` |
| 修改前端页面或 API 调用 | `frontend/module-list.md`、`frontend/page-api-mapping.md`，必要时对照 `backend/api-inventory.md` |
| 启动或验证项目 | `memory-bank/activeContext.md`、`development/startup-guide.md`、`development/startup-verification.md`；方案或环境静态问题另查 `startup-plan.md`、`startup-audit.md` |
| 编写后端测试 | `testing/existing-tests.md`，并查看相关模块实现 |
| 理解开发过程、当前决策 | `memory-bank/progress.md`、`memory-bank/decisions.md`、相关 Session Log |

## 文档职责与维护

- README：负责导航、索引、适用场景和重要状态，不复制专题文档中的详细技术内容。
- `startup-guide.md`：负责如何操作；`startup-verification.md`：负责实际命令、证据、验证者与验证状态；`startup-audit.md` 和 `startup-plan.md` 分别记录静态审计与方案，不应当作已执行证据。
- memory-bank：维护当前状态、阶段进度、技术上下文和重要决策；Session Log 记录每次会话实际过程及结果。
- 在知识库文件新增、删除、移动、重命名或内容变化后，定向检查并同步本 README 的路径、用途和状态；若项目进度变化，同步更新相关 memory-bank 文档。
- 每次会话结束时生成 Session Log，并判断是否需更新相关知识文档；无需每次全量扫描。
- 后端/前端启动验证、前后端联调或整体启动流程等重要阶段结束时进行完整审计；平时建议每完成 5～10 个任务或每月轻量复查一次，采用先到者即可。
- 所有结论应标明证据与状态。源码/配置推断、学习者反馈和实际运行验证不可混为一谈；未验证事项保持待验证。

## 重要状态说明

- 2026-12-01 的后端构建、Spring Boot 启动及 Swagger HTTP 200 有验证记录；详细依据见启动验证报告。该记录不代表本次重新验证。
- Task 5 已完成前端锁文件同步，依赖安装、前端启动及登录联调待验证。
- `memory-bank/decisions.md` 已记录经确认的项目协作约定和本机开发环境决策；具体日期未能确认的条目明确标注，不推定日期。
- 启动指南记录的操作命令供后续执行参考；执行前应检查本机当前环境和敏感配置，不将文档中的历史反馈当作当前机器状态。
