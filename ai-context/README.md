# YShop CRM 项目知识库导航

> 本文件用于导航和定位知识，不替代各专题文档。项目事实以源码、配置和有依据的实际验证记录为准；推断、待验证事项及学习者反馈应明确标注。

## 项目简介

YShop CRM 由 Java/Spring Boot 多模块后端和 Vue 3/Vite 管理端组成。CRM 后端位于 `yshop-crm/yshop-module-crm/`，前端位于 `yshop-crm-vue/`，本知识库重点覆盖 CRM 业务和本地启动流程。整体技术栈、模块关系及架构细节见下方概览文档。

## 当前启动状态

- Phase 1「AI 知识库」已完成。Phase 2「本地开发环境搭建与运行验证」待整体验收。
- Phase 2-1 至 Phase 2-3 已完成，2026-12-01 留有后端构建、启动及 Swagger 访问的验证记录。
- Phase 2-4「启动并验证 YShop CRM Vue 前端」按学习者确认标为已完成。锁文件已同步，冻结安装、Vite 启动和登录联调仍缺实测记录。阶段详情以[正式阶段与开发进度](memory-bank/progress.md)为准。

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

### 开发参考资料与历史验证

| 文档 | 用途 |
|------|------|
| [development/startup-guide.md](development/startup-guide.md) | 本地后端与前端的启动参考教程 |
| [development/startup-verification.md](development/startup-verification.md) | 2026-11-15 数据库与 Redis、2026-12-01 后端构建与启动的历史实测证据 |
| [development/startup-plan.md](development/startup-plan.md) | 已废弃的 2026-11-12 启动方案，保留历史教程及其独立编号 |
| [development/startup-audit.md](development/startup-audit.md) | 2026-11-12 的静态启动审计，配置分析与建议供历史参考 |

### 测试与验证

| 文档 | 用途 |
|------|------|
| [testing/existing-tests.md](testing/existing-tests.md) | 后端现有测试、测试基类和规范，以及前端检查方式；编写测试前阅读 |

### 业务现状与需求评审

| 文档 | 用途 |
|------|------|
| [requirements/00-项目业务现状分析.md](requirements/00-项目业务现状分析.md) | Phase 3-1 对 CRM 主线、前后端契约、权限和测试的核查，含客户成员迁移与在线回款的现行源码依据 |
| [requirements/01-候选需求与优先级.md](requirements/01-候选需求与优先级.md) | Phase 3-2 的六项候选、源码依据、相对比较及学习者确认的三项独立实践 |
| [requirements/02-需求确认清单.md](requirements/02-需求确认清单.md) | Phase 3-3 已确认的三项需求编号、冻结范围、现状依据与业务规则 |
| [requirements/03-需求质量审查报告.md](requirements/03-需求质量审查报告.md) | Phase 3-8 初审问题、授权修订方案与备选、1.1 版追溯矩阵及技术设计准入复审 |
| [REQ-001 中文需求文档](requirements/REQ-001/需求文档-CN.md) · [测试数据](requirements/REQ-001/测试数据.md) | Phase 3-4 商机逾期跟进清单的业务规则、页面与权限、验收条件和可重复构造的测试数据 |
| [REQ-002 中文需求文档](requirements/REQ-002/需求文档-CN.md) · [测试数据](requirements/REQ-002/测试数据.md) | Phase 3-5 本人合同 Excel 导出的筛选、授权、行列口径、容量边界、验收条件和测试数据 |
| [REQ-003 中文需求文档](requirements/REQ-003/需求文档-CN.md) · [测试数据](requirements/REQ-003/测试数据.md) | Phase 3-6 本人线索转新客户的表单、授权、历史兼容、转换一致性、验收条件和测试数据 |
| [REQ-001 日文機能仕様書](requirements/REQ-001/機能仕様書-JP.md) | Phase 3-7 商机逾期跟进清单的日文规格、验收条件和完整测试数据 |
| [REQ-002 日文機能仕様書](requirements/REQ-002/機能仕様書-JP.md) | Phase 3-7 本人合同 Excel 导出的日文规格、验收条件和完整测试数据 |
| [REQ-003 日文機能仕様書](requirements/REQ-003/機能仕様書-JP.md) | Phase 3-7 本人线索转新客户的日文规格、验收条件和完整测试数据 |

### 开发规范、决策与会话记录

| 文档 | 用途 |
|------|------|
| [../AGENTS.md](../AGENTS.md) | Codex 仓库级规则、按任务加载上下文及维护约定 |
| [../.clinerules/00-global.md](../.clinerules/00-global.md) | 全局开发、教学协作、权限及知识库维护规则 |
| [../.clinerules/01-backend.md](../.clinerules/01-backend.md) | Java、XML、Maven 后端开发规则 |
| [../.clinerules/02-session-logging.md](../.clinerules/02-session-logging.md) | Cline 与 Codex 共用的会话记录内容、每日编号、冲突处理及创建后验证规则 |
| [Codex 规则与上下文迁移](session-logs/2026-12-09-Codex规则与上下文迁移.md) | 规则映射、共享知识库复用及迁移时的静态验证 |
| [Codex 规则迁移后首次会话验收](session-logs/2026-12-09-Codex规则迁移后首次会话验收.md) | 启动指令可见性、按需读取及 Phase 2-4 历史任务恢复验收 |
| [Codex 项目配置只读兼容性审查](session-logs/2026-12-09-Codex项目配置只读兼容性审查.md) | 0.172.0 配置兼容性、项目层过滤和主目录故障实测 |
| [Codex 迁移收尾与复验](session-logs/2026-12-09-Codex迁移收尾与复验.md) | 获准调整、严格配置加载及原生规则发现的复验证据 |
| [Codex 迁移正常用户环境最终验收](session-logs/2026-12-09-Codex迁移正常用户环境最终验收.md) | 正常 Windows 会话的配置加载、模型回复和权限验收 |
| [Codex 迁移知识库遗留整理](session-logs/2026-12-10-Codex迁移知识库遗留整理.md) | 启动任务编号、历史证据口径和业绩接口条目的定向整理 |
| [Codex会话日志编号规则同步](session-logs/2026-12-10-01-Codex会话日志编号规则同步.md) | Codex 项目规则同步和按新编号首次归档的验证记录 |
| [前端环境与启动记录查询](session-logs/2026-12-10-02-前端环境与启动记录查询.md) | 前端工具链、前后端端口及历史启动问题的文档核对 |
| [前端 pnpm 锁文件兼容性分析](session-logs/2026-12-10-03-前端pnpm锁文件兼容性分析.md) | 前端冻结安装报错、pnpm 版本和锁文件格式核对 |
| [前后端连接方式核对](session-logs/2026-12-11-01-前后端连接方式核对.md) | 本地直连方式、启动脚本对应的后端地址及监听状态 |
| [任务编号统一与进度文档整理](session-logs/2026-12-23-01-任务编号统一与进度文档整理.md) | 正式阶段调整、前端证据整理和文档一致性验证 |
| [memory-bank/decisions.md](memory-bank/decisions.md) | 经确认的长期开发、环境与协作决策及其依据；AI 建议或未确认选择不作为正式决定 |

### 当前任务进度与长期上下文

| 文档 | 用途 |
|------|------|
| [memory-bank/activeContext.md](memory-bank/activeContext.md) | 当前阶段快照、环境和待补验收记录 |
| [memory-bank/progress.md](memory-bank/progress.md) | 正式任务编号、阶段划分和实际执行进度的唯一权威来源 |
| [memory-bank/techContext.md](memory-bank/techContext.md) | 已记录的工具版本、环境和技术上下文；环境状态应注意验证日期 |
| [session-logs/2026-12-01-后端启动指导.md](session-logs/2026-12-01-后端启动指导.md) | Phase 2-3 的后端启动指导与验证记录，原始历史编号见日志 |
| [session-logs/2026-12-07-知识库规则审计.md](session-logs/2026-12-07-知识库规则审计.md) | 本次知识库与规则审计记录 |
| [session-logs/2026-12-07-专题文档质量整理.md](session-logs/2026-12-07-专题文档质量整理.md) | 本次专题文档审计、整理范围和验证记录 |
| [session-logs/2026-12-07-memory-bank决策记录初始化.md](session-logs/2026-12-07-memory-bank决策记录初始化.md) | 本次决策候选审查、确认过程和文件初始化记录 |

## 按任务选择阅读顺序

| 任务类型 | 建议优先阅读 |
|----------|--------------|
| 初次了解项目或架构 | 本 README、`01-project-overview.md`、`02-project-structure.md`、`03-architecture.md` |
| 分析当前 CRM 业务 | `requirements/00-项目业务现状分析.md`，再按对应证据查看业务专题和源码 |
| 查询 CRM 候选和选题结果 | `requirements/01-候选需求与优先级.md`，需要追溯现状时查 `requirements/00-项目业务现状分析.md` |
| 核对 CRM 需求边界与确认状态 | `requirements/02-需求确认清单.md` |
| 核对 CRM 需求开发准备结论及 1.1 版补充规则 | [Phase 3-8 审查与复审报告](requirements/03-需求质量审查报告.md) |
| 设计或验收 REQ-001 商机逾期跟进清单 | [中文需求文档](requirements/REQ-001/需求文档-CN.md) → [测试数据](requirements/REQ-001/测试数据.md) |
| 设计或验收 REQ-002 按筛选条件导出我的合同 | [中文需求文档](requirements/REQ-002/需求文档-CN.md) → [测试数据](requirements/REQ-002/测试数据.md) |
| 设计或验收 REQ-003 将本人线索转为新客户 | [中文需求文档](requirements/REQ-003/需求文档-CN.md) → [测试数据](requirements/REQ-003/测试数据.md) |
| 用日文评审或验收 REQ-001 商机逾期跟进清单 | [日文機能仕様書](requirements/REQ-001/機能仕様書-JP.md)，含测试数据和中日术语对应 |
| 用日文评审或验收 REQ-002 本人合同 Excel 导出 | [日文機能仕様書](requirements/REQ-002/機能仕様書-JP.md)，含测试数据和中日术语对应 |
| 用日文评审或验收 REQ-003 本人线索转新客户 | [日文機能仕様書](requirements/REQ-003/機能仕様書-JP.md)，含测试数据和中日术语对应 |
| 修改后端接口或业务 | `backend/module-list.md`、`backend/api-inventory.md`，再按需阅读 `backend/core-business-flow.md` 与 `backend/database-tables.md` |
| 修改前端页面或 API 调用 | `frontend/module-list.md`、`frontend/page-api-mapping.md`，必要时对照 `backend/api-inventory.md` |
| 启动或验证项目 | 先查 `memory-bank/progress.md` 和 `memory-bank/activeContext.md`，操作参考 `development/startup-guide.md`，实测证据查 `development/startup-verification.md` 和相关会话日志 |
| 编写后端测试 | `testing/existing-tests.md`，并查看相关模块实现 |
| 理解开发过程、当前决策 | `memory-bank/progress.md`、`memory-bank/decisions.md`、相关 Session Log |

## 文档职责与维护

- README：负责导航、索引、适用场景和重要状态，不复制专题文档中的详细技术内容。
- `development/` 保存参考资料。启动指南提供操作方法，启动验证报告保存历史实测证据，静态审计与旧方案供回顾。
- `memory-bank/progress.md` 管理正式阶段和实际进度，其他长期上下文提供状态摘要、技术背景与决策。`session-logs/` 保留历史会话过程、证据及原文，阶段管理约定见[项目规则](../AGENTS.md#正式阶段管理)。
- 在知识库文件新增、删除、移动、重命名或内容变化后，定向检查并同步本 README 的路径、用途和状态；若项目进度变化，同步更新相关 memory-bank 文档。
- 每次会话结束时生成 Session Log，并判断是否需更新相关知识文档；无需每次全量扫描。
- 后端/前端启动验证、前后端联调或整体启动流程等重要阶段结束时进行完整审计；平时建议每完成 5～10 个任务或每月轻量复查一次，采用先到者即可。
- 所有结论应标明证据与状态。源码/配置推断、学习者反馈和实际运行验证不可混为一谈；未验证事项保持待验证。

## 重要状态说明

- 2026-12-01 的后端构建、Spring Boot 启动及 Swagger HTTP 200 有验证记录；详细依据见启动验证报告。该记录不代表本次重新验证。
- `memory-bank/decisions.md` 已记录经确认的项目协作约定和本机开发环境决策；具体日期未能确认的条目明确标注，不推定日期。
- 启动指南记录的操作命令供后续执行参考；执行前应检查本机当前环境和敏感配置，不将文档中的历史反馈当作当前机器状态。
