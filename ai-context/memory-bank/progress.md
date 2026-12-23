# 项目正式阶段与开发进度

本文件是正式任务编号、阶段划分和实际执行进度的唯一权威来源。参考教程提供操作说明，验证报告和会话日志提供有日期的证据。阶段状态与具体验证结果分别记录，维护约定见[项目规则](../../AGENTS.md#正式阶段管理)。

## Phase 1：AI 知识库（已完成）
- AI 知识库 12 份文档已创建（位于 ai-context/）
- 接口清单章节顺序已修正（§10 移到了 §11 之前）
- README 路径错误已修复
- 所有检查已通过
- 知识库为静态文档，无需测试
- 文档路径验证通过

## Phase 2：本地开发环境搭建与运行验证（待整体验收）

Phase 2-1 至 Phase 2-4 的阶段状态均为已完成，其中 Phase 2-4 由学习者明确确认。数据库、Redis 和后端已有运行证据。整体验收仍缺前端冻结安装、Vite 启动及前后端登录联调的实测记录，现有记录无法确认这些操作的最终结果。

### Phase 2-1：本地开发环境准备（已完成 ✅）
- ✅ JDK 17.0.12 — 已存在，符合源码要求
- ✅ Maven 3.9.11 — 通过 IntelliJ IDEA 内置 Maven 添加到 PATH
- ✅ Node.js 24.16.0 — 已存在
- ✅ npm 11.13.0 — 已存在
- ✅ pnpm 12.18.0 — 已存在
- ✅ Docker Desktop 29.9.3 — 已存在
- ✅ MySQL 8.0.45 — 已存在
- ✅ Git — 已存在
- ✅ IntelliJ IDEA 2026.1 — 已存在

#### 环境变量配置结果
- `JAVA_HOME = C:\Program Files\Java\jdk-17` ✅（已存在）
- Maven PATH 追加：`C:\Program Files\JetBrains\IntelliJ IDEA 2026.1\plugins\maven\lib\maven3\bin` ✅（新增）

#### 工具链验证
- `mvn -version` 验证通过（输出 Maven 3.9.11 / JDK 17.0.12）
- `java -version` 验证通过（17.0.12）
- `node -v` 验证通过（24.16.0）
- `pnpm -v` 验证通过（12.18.0）
- `docker --version` 验证通过（29.9.3）
- `mysql --version` 验证通过（8.0.45）

### Phase 2-2：数据库与 Redis 初始化（已完成 ✅ 2026-11-15）
- ✅ MySQL 8.0.45 连接验证 — root@localhost 可连接，实际密码已确认
- ✅ 数据库 `yshop-crm-open-source` 已存在，90 张表（含 16 张 CRM 业务表）
- ✅ 全量 SQL 已导入 — 表结构与示例数据就绪
- ✅ 增量索引已执行 — 7 张 CRM 表共 13 个组合索引
- ✅ `application-local.yaml` 本地 MySQL 凭据已配置；具体值不记录在知识库中
- ✅ Redis 6.2.24 已通过 Docker 启动（容器 `yshop-redis`）
- ✅ Redis 连接验证 — PING → PONG，端口 6379，无密码
- ✅ Spring Boot 配置一致性确认 — MySQL 和 Redis 连接参数与环境一致

#### 实际验证
- **数据库验证**：
  - ✅ `mysql -u root -p` 连接成功（实际密码已确认）
  - ✅ `SHOW DATABASES` — `yshop-crm-open-source` 存在
  - ✅ `SHOW TABLES` — 90 张表（16 张 CRM 表）
  - ✅ 增量索引已全部应用到 7 张核心表
- **Redis 验证**：
  - ✅ `docker run redis:6-alpine` — 容器 `yshop-redis` 运行中
  - ✅ `redis-cli PING` → PONG
  - ✅ `redis-cli CONFIG GET requirepass` → 空（无密码）
  - ✅ `redis-cli SELECT 0` → OK
- **配置验证**：
  - ✅ `application-local.yaml` 本地 MySQL 凭据已配置（不记录具体值）
  - ✅ `application-local.yaml` Redis 配置与环境一致（host=127.0.0.1:6379, db=0）

验证依据见 [2026-11-15 启动验证报告](../development/startup-verification.md)。

### Phase 2-3：后端构建与启动（已完成 ✅ 2026-12-01）
- ✅ Java 17.0.12；Maven 3.9.11，Maven 使用 Java 17.0.12
- ✅ `mvn help:evaluate -Dexpression=maven.compiler.source` 输出 `17`
- ✅ `mvn -pl yshop-server -am validate`：41 个 reactor 项目成功
- ✅ `mvn clean install package "-Dmaven.test.skip=true"`：`BUILD SUCCESS`
- ✅ 生成 `yshop-server/target/yshop-server.jar`；191,927,624 字节
- ✅ MySQL `SELECT 1 AS db_connection` 返回 1；Redis `PING` 返回 `PONG`
- ✅ 使用 `java -jar .\yshop-server.jar --spring.profiles.active=local` 启动成功
- ✅ Tomcat 监听 HTTP 48081；Swagger UI `/swagger-ui` HTTP 状态码 200
- ✅ 学习者反馈 Windows 文件目录为 `D:/workspace/yshop-data/file/` 且目录已创建
- ⚠️ 构建跳过测试；前端登录流程和其它业务接口尚未验证

验证依据见 [2026-12-01 启动验证报告](../development/startup-verification.md)及[后端启动指导日志](../session-logs/2026-12-01-后端启动指导.md)。

### Phase 2-4：启动并验证 YShop CRM Vue 前端（已完成）

- **阶段目标**：准备前端依赖，启动 Vite 开发服务器，验证页面访问及前后端登录联调。
- **阶段状态**：按学习者明确指定登记为已完成。实际验证范围见下文。
- **环境与启动入口**：核对了 `yshop-crm-vue/` 的工具链要求和 `pnpm dev` 启动脚本，确认 Vite 配置端口为 `80`，后端 `local` 配置端口为 `48081`。端口配置来自文件核对。
- **安装问题与处理**：2026-12-10，AI 实测原 pnpm 为 `12.18.0`。学习者反馈 `ERR_PNPM_BROKEN_LOCKFILE`，该版本期望 `9.x` 格式，仓库锁文件为 `6.0`。学习者在 `package.json` 固定 `pnpm@8.15.9` 后，冻结安装通过格式检查并报 `ERR_PNPM_OUTDATED_LOCKFILE`。AI 比对依赖声明，确认锁文件缺少合同打印依赖 `vue3-print-nb`。
- **锁文件同步实测**：2026-12-11，学习者执行 `pnpm install --lockfile-only --no-frozen-lockfile` 成功。AI 核对锁文件仍为 `6.0` 格式，新增 `vue3-print-nb` 的直接依赖声明和 `0.1.4` 解析条目。检查时项目尚无 `node_modules/`，下载的包可进入 pnpm 共享存储。
- **连接方式与端口检查**：静态核对确认 `pnpm dev` 下浏览器直连 `http://localhost:48081/admin-api`，Vite 代理处于注释状态。`pnpm dev-server` 使用外部后端。2026-12-11 执行 `netstat -ano` 检查时，`48081` 无 TCP 监听。
- **缺少实测记录**：冻结安装成功和 `node_modules/` 生成、Vite 启动和浏览器打开页面、实际 API 请求与跨域响应、验证码及登录后的菜单均待核实。

关联会话日志：

- [2026-12-10 前端环境与启动记录查询](../session-logs/2026-12-10-02-前端环境与启动记录查询.md)
- [2026-12-10 前端 pnpm 锁文件兼容性分析](../session-logs/2026-12-10-03-前端pnpm锁文件兼容性分析.md)（含 2026-12-11 锁文件同步复查）
- [2026-12-11 前后端连接方式核对](../session-logs/2026-12-11-01-前后端连接方式核对.md)

## Phase 3-1 项目业务现状分析（已完成）

- 2026-12-23，按学习者指定的阶段和范围完成[业务现状分析](../requirements/00-项目业务现状分析.md)。定向核查了 CRM 主线的页面、接口、Service、菜单与表结构、权限及现有测试，记录了实现、缺口与待确认事项。
- 本阶段的完成依据为报告与静态核查。实际角色权限、支付和审批执行、定时任务及端到端业务仍待运行验证。Phase 2 整体验收状态见上文。

## Phase 3-2 候选业务需求提出与筛选（已完成）

- 2026-12-23，按学习者指定的阶段和范围完成[候选需求与优先级](../requirements/01-候选需求与优先级.md)。基于 Phase 3-1 报告及定向源码核查提出六项候选，比较后推荐商机逾期跟进、本人合同导出和本人线索转新客户三项独立实践。
- 2026-12-23，学习者确认选择 REQ-01 商机逾期跟进清单、REQ-02 按筛选条件导出我的合同、REQ-03 将本人线索转为新客户。
- 完成依据为候选文档、静态证据核对和学习者的选题确认。实际角色权限、业务频率和运行结果待核实。

## Phase 3-3 需求评审与范围冻结（已完成）

- 2026-12-23，按学习者指定范围完成[需求确认清单](../requirements/02-需求确认清单.md)，登记 REQ-001 商机逾期跟进清单、REQ-002 按筛选条件导出我的合同、REQ-003 将本人线索转为新客户。
- 2026-12-23，学习者回复「全部同意」，确认 B1、C1–C3、L1–L3 七项业务规则。三项需求均标记为已确认，首版范围已冻结。
- 完成依据为需求确认清单、现有页面和源码的静态核查及学习者确认。实际角色授权、历史数据样本、导出容量和业务运行结果待验证。

## Phase 3-4 REQ-001 中文需求文档（已完成）

- 2026-12-23，按学习者指定范围完成 REQ-001 商机逾期跟进清单首版[中文需求文档](../requirements/REQ-001/需求文档-CN.md)和[测试数据](../requirements/REQ-001/测试数据.md)。依据 Phase 3-3 已确认的 B1 和现有商机链路，细化页面行为、查询与权限、验收及数据准备。
- 完成依据为两份文档、定向源码核对及文档自检。本阶段是业务需求分析，功能实现、实际权限、异常历史数据及前后端运行验收待验证。

## Phase 3-5 REQ-002 中文需求文档（已完成）

- 2026-12-23，按学习者指定范围完成「按筛选条件导出我的合同」的[中文需求文档](../requirements/REQ-002/需求文档-CN.md)和[测试数据](../requirements/REQ-002/测试数据.md)。基于 C1–C3 和现有合同列表，细化七项筛选、本人范围、五列 Excel 和 5,000 条上限的验收规则。
- 学习者确认内置超级管理员沿用现有功能授权规则，导出范围仍限本人负责的合同。
- 完成依据为两份文档、定向源码核对及静态自检。功能实现、实际角色分配、历史数据和租户样本、容量及下载表现待运行验收。

## Phase 3-6 REQ-003 中文需求文档（已完成）

- 2026-12-23，按学习者指定范围完成「将本人线索转为新客户」的[中文需求文档](../requirements/REQ-003/需求文档-CN.md)和[测试数据](../requirements/REQ-003/测试数据.md)。将 L1–L3 细化为表单、授权、可追溯结果、失败回退及历史兼容要求，共 7 项功能需求和 25 条验收条件。
- 完成依据为两份文档、定向源码核对和静态自检。实际角色和租户、历史样本、并发与失败回退、前后端联调及业务验收仍待运行验证。

## Phase 3-7 生成日文機能仕様書（部分完成）

- 2026-12-23，已完成 [REQ-001 日文機能仕様書](../requirements/REQ-001/機能仕様書-JP.md)。以确认规则 B1、中文需求和测试数据为依据，逐项核对了 6 项功能、20 条验收条件、7 个测试场景、14 组操作数据及其样本和映射。
- 2026-12-23，继续完成 [REQ-002 日文機能仕様書](../requirements/REQ-002/機能仕様書-JP.md)。以 C1–C3、内置超级管理员授权补充确认、中文需求和测试数据为依据，核对了 7 项功能、20 条验收条件、5 类测试范围及 8 个异常变体。学习者确认 H01 样本与 Excel 预期编号均为 `00077`，已同步更正[中文测试数据](../requirements/REQ-002/测试数据.md)。
- REQ-003 的日文规格待编制。系统实现、样本初始化及运行验收仍待进行。

## 其他后续待验证事项

- 支付回调、定时任务执行效果及其它运行期业务行为尚未验证。
- 部分带 `2`、`3` 后缀的前端页面是否仍有使用场景，静态菜单检查见[前端模块清单](../frontend/module-list.md)，运行期入口未验证。

更新频率：阶段性更新

知识库维护：任务结束时更新相关文档和 README 索引；重要阶段结束后完整审计，日常不要求全量扫描。
