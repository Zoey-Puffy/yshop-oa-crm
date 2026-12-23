# YShop OA / CRM 项目规则

本规则适用于整个仓库。若某个子模块另有适用的 `AGENTS.md`，处理该模块时一并遵循其细化规则。

## 项目概览

本仓库面向企业 OA 和 CRM，已有知识库重点覆盖线索、客户、商机、合同、审批、回款和本地启动。`yshop-crm/` 是 Java 17、Spring Boot 3、MyBatis-Plus 的 Maven 多模块后端，使用 MySQL 和 Redis。`yshop-crm/yshop-server/` 聚合启动，`yshop-crm/yshop-module-crm/` 承载 CRM 业务，框架、系统、基础设施和支付等由各自模块提供。`yshop-crm-vue/` 是 Vue 3、TypeScript、Vite、Element Plus 管理端。

## 协作与开发

- 默认采用教学协作。先解释任务和相关知识点，定向查看资料，给出一个有明确验收结果的步骤。等待学习者操作并反馈，检查并解释结果，经确认后再推进下一步。
- 学习者明确要求执行时，在已授权范围内完成工作。未经明确授权，不得修改配置、安装或卸载软件、启停或重启服务、写入或删除数据库数据、自动修复错误或代做学习操作。验收标准本身不构成执行或部署授权。纯分析任务保持业务代码只读。
- 先理解任务并按需加载上下文，再定位实际代码、分析实现和调用关系、执行获授权的操作、验证结果并判断是否沉淀。沿用现有架构、命名、编码方式和依赖，未经确认勿引入新技术方案或改动无关模块。
- 涉及 Java、XML、Maven POM 时，遵循 Controller → Service → Mapper 分层，沿用 MyBatis-Plus，未经确认勿迁移到 JPA。新增业务逻辑须考虑参数校验和异常处理，并优先补充 JUnit 测试。接口变更须核对前端调用方和现有契约。
- 编译、启动和调试按 `ai-context/development/startup-guide.md` 定向查阅，测试按 `ai-context/testing/existing-tests.md` 选择受影响模块的验证。避免把有自动修复的检查命令当成只读操作。汇报实际变更、实现、验证结果及知识库更新判断。
- 搜索限定到相关目录和文件。默认跳过 `.clineignore` 所列的依赖、构建产物、IDE 状态、日志、缓存、临时文件和大型导出物。跳过含凭据的文件或片段，禁止读取、复制或记录密钥、令牌和密码。

## 按任务加载上下文

`ai-context/` 是 Cline 与 Codex 共用的知识库，`ai-context/README.md` 是文档索引，`ai-context/01-project-overview.md` 是项目概览，`ai-context/memory-bank/` 是长期上下文。复杂任务先看索引，再按下表定向查阅。简单任务可直接查看适用规则和相关实现。Codex 通过本文件获取指引，表中资料须按需主动读取。不得为恢复上下文而全量读取长期记忆或重扫仓库。

| 任务 | 建议读取顺序 |
| --- | --- |
| 项目整体理解、结构分析或核心入口定位 | `ai-context/01-project-overview.md` → `ai-context/02-project-structure.md`；已知目标模块时直接从结构文档定位。 |
| 模块与调用链、架构分析或重构 | `ai-context/02-project-structure.md` → `ai-context/03-architecture.md` → 对应的 `ai-context/backend/module-list.md` 或 `ai-context/frontend/module-list.md`。重构时追加 `ai-context/memory-bank/decisions.md`，核对实际依赖、调用方和影响范围。 |
| 新功能开发 | 相关模块清单 → `ai-context/03-architecture.md` 的相关约束 → 按需查 `ai-context/backend/core-business-flow.md`、`ai-context/backend/database-tables.md` 或前后端接口映射。 |
| Bug 定位和修复 | 按结构和模块定位入口 → 按问题查 `ai-context/backend/api-inventory.md`、`ai-context/frontend/page-api-mapping.md` 或相关专题的已知问题和验证记录 → 定向核对实际调用链。 |
| 性能优化 | `ai-context/03-architecture.md` → `ai-context/backend/database-tables.md` 或 `ai-context/frontend/page-api-mapping.md` → 受影响代码和实际性能证据。 |
| 代码审查 | 先看变更和本文件，再查涉及的架构、前后端契约及 `ai-context/testing/existing-tests.md`，按风险扩大范围。 |
| 项目应用启动、配置或联调 | `ai-context/memory-bank/progress.md` → `ai-context/memory-bank/activeContext.md` → `ai-context/development/startup-guide.md`。核对既有验证时查启动验证报告和相关会话日志，遇到环境差异时再查技术上下文或历史审计。 |
| Codex/Cline 规则迁移或 CLI 配置审查 | `ai-context/README.md` 的开发规范、决策与会话记录 → 按需读取迁移报告、首次会话验收或 CLI 配置审查。验收分别记录启动指令可见性、CLI 原生规则发现与注入、受信任项目的配置加载结果。 |
| 历史任务恢复 | `ai-context/memory-bank/progress.md` → `ai-context/memory-bank/activeContext.md` → 按需读取 `ai-context/memory-bank/decisions.md` 及相关专题或会话记录。先确认正式阶段、已完成事项和待验证内容。 |
| 长期上下文更新 | 先读 `ai-context/README.md` 的维护说明，再查看本次受影响的专题和记忆条目及其证据。 |

## 长期上下文维护

- 稳定背景和设计模式分别查 `ai-context/01-project-overview.md`、`ai-context/03-architecture.md`。在 `ai-context/memory-bank/activeContext.md` 维护当前状态和下一步，在 `ai-context/memory-bank/progress.md` 维护里程碑及待办，在 `ai-context/memory-bank/techContext.md` 维护技术环境和验证日期，在 `ai-context/memory-bank/decisions.md` 维护已确认的长期决策。已知问题和可复用解法写入对应专题，单次过程留在会话记录。
- 会话收尾时定向检查知识库和项目进度。只有出现可复用发现、重要架构或决策变动、问题解法、验证证据或进度变化时，才更新对应长期文档。保留有效历史并避免重复。区分 AI 实际验证、学习者亲自实测或反馈、源码或配置推断、待验证及未完成事项。以现行源码、相关配置和带日期的验证证据核对冲突。正式决策须经学习者确认，决策替代时保留原条目并记录理由。
- 新增、删除、移动或重命名知识文档，或改变索引中的用途和状态时，定向检查并同步 `ai-context/README.md`。完成后端或前端启动验证、前后端联调、整体启动流程等重要阶段时做完整审计。日常可每完成 5～10 个任务或每月轻量复查，先到者为准。

### 正式阶段管理

- `ai-context/memory-bank/progress.md` 是正式任务编号、阶段划分和实际执行进度的唯一权威来源。正式阶段统一使用 `Phase`，可包含 `Phase 2-1`、`Phase 2-2` 等子阶段。
- `ai-context/development/` 中的教程使用独立的「教程」编号。教程步骤和顺序仅供参考，不能作为正式阶段安排或已完成工作的依据。`ai-context/session-logs/` 保留历史会话原文，可在顶部补充所属阶段用于导航。
- 完成记录须注明实际执行或验证依据。学习者指定的阶段状态与验证结果分别记录，证据缺口保留为待验证。
- 新增正式开发任务、调整阶段体系或扩大开发范围须经学习者授权。调整阶段编号时同步检查长期上下文、文档索引及相关引用。

### 会话记录

- 每次完成会话，在 `ai-context/session-logs/` 写一份记录，分析或配置会话也做简要记录。按 `.clinerules/02-session-logging.md` 写明目标、过程与决策、文件变更、技术知识、实际验证、未解决事项和完成状态。只记录有据可查的内容，使用中文和仓库相对路径。遇到用户限定只读或禁止写日志时，说明未归档原因。
- 新日志统一按 `.clinerules/02-session-logging.md` 第 3 节命名为 `YYYY-MM-DD-xx-简短任务描述.md`。日期取创建时的本地实际日期，任务描述使用简短中文。`xx` 必须是至少两位的当日顺序编号，小于 `10` 补 `0`，超过 `99` 继续使用 `100`、`101` 等。
- 每次创建前只读扫描日志目录，仅提取当天符合编号格式的文件编号，按数值计算最大编号。当天无编号日志时从 `01` 开始，否则取当日最大编号加 `1`。每天独立计算，跳过历史编号空缺，无编号历史日志不参与计算。目录无法读取或编号无法可靠确定时，说明原因并暂停创建。
- 写入前重新扫描，检查完整文件名及当日编号是否已被占用，任务描述不同也不能共用编号。发生冲突时重新扫描并按当日最大编号加 `1`，使用仅在目标不存在时创建的方式写入。不得覆盖、删除或擅自重命名既有日志。同一会话只归档一次，更新该会话的日志时保留原文件名和编号。
- 创建后验证文件实际位于日志目录、文件名格式及本地日期和编号正确、当日无重复编号，并确认本次创建未覆盖既有日志。最终汇报实际创建文件的完整仓库相对路径、验证结果和未验证事项。

## 本地开发、调试与部署场景区分

在涉及项目启动、代码修改、功能开发、问题排查及测试验证的任务中，应首先明确当前任务属于本地开发调试、构建验收还是部署运行场景。

- Java 后端日常本地开发与调试，优先采用 IntelliJ IDEA 的 Run/Debug 方式启动项目。
- 前端日常本地开发，优先采用项目对应的开发服务器及热更新机制。
- 后端业务代码分析和问题排查，应优先结合断点调试、调用链分析、日志分析和 JUnit 测试。
- 不应将 Maven 完整打包及 java -jar 运行作为 Java 后端日常开发的默认启动方式。
- Maven 打包、java -jar、Docker 等方式主要用于构建验收、部署运行及特定验证场景。
- 在 CLI 无法直接操作图形界面时，应提供明确的 IDE 操作指导，由学习者执行并反馈结果，而不是仅因 CLI 操作便利而替换为不符合当前开发目标的工作方式。
- 涉及热更新、自动重启或其他开发辅助工具时，应首先检查项目已有配置，不得未经授权擅自引入依赖或修改项目配置。
- 应明确区分项目能够成功运行、本地开发环境已经建立以及业务功能已经通过测试三种不同的完成状态。