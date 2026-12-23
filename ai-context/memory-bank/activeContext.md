# 当前开发状态

AI 知识库已建立，本地开发环境已准备，数据库、Redis 和后端已有运行证据。以下为已记录的阶段快照，正式阶段划分、完成状态及实际进度以[项目进度](progress.md)为准。

## 当前模块

- 知识库位于 `ai-context/` 目录
- 入口文件：`ai-context/README.md`

## 阶段快照

### Phase 1：AI 知识库（已完成）
1. AI 知识库 12 份文档全部创建完成
2. 接口清单章节顺序已修复
3. README 路径错误已修正

### Phase 2：本地开发环境搭建与运行验证（待整体验收）

#### Phase 2-1：本地开发环境准备（已完成 ✅）

下表为环境准备时的记录。前端项目后来固定使用 `pnpm@8.15.9`。

| 软件 | 版本 | 状态 |
|------|------|------|
| JDK | 17.0.12 | ✅ 已存在 |
| Maven | 3.9.11 | ✅ 通过 IntelliJ IDEA 内置 Maven 配置到 PATH |
| MySQL | 8.0.45 | ✅ 已存在，服务运行中 |
| Node.js | 24.16.0 | ✅ 已存在 |
| npm | 11.13.0 | ✅ 已存在 |
| pnpm | 12.18.0 | ✅ 已存在 |
| Docker Desktop | 29.9.3 | ✅ 已存在，Engine 运行中 |
| IntelliJ IDEA | 2026.1 | ✅ 已存在 |

环境变量配置：
- `JAVA_HOME = C:\\Program Files\\Java\\jdk-17` ✅
- Maven bin 目录已追加到用户 PATH ✅

#### Phase 2-2：数据库与 Redis 初始化（已完成 ✅ 2026-11-15）
| 项目 | 状态 |
|------|------|
| MySQL 连接验证 | ✅ 8.0.45，root@localhost 可连接 |
| 数据库 `yshop-crm-open-source` | ✅ 已存在，90 张表 |
| 全量 SQL 导入 | ✅ 表结构与示例数据已就绪 |
| 增量索引脚本执行 | ✅ 7 张 CRM 表共 13 个索引已添加 |
| application-local.yaml 配置 | ✅ 本地 MySQL 凭据已配置（值不记录） |
| Redis Docker 容器 | ✅ `yshop-redis` 运行中，redis:6-alpine，端口 6379 |
| Redis 连接验证 | ✅ PING → PONG |
| Spring Boot 配置一致性 | ✅ MySQL 和 Redis 配置均与环境一致 |

#### Phase 2-3：后端构建与启动（已完成 ✅ 2026-12-01）

- ✅ Java 17.0.12；Maven 3.9.11，Maven 使用 JDK 17.0.12
- ✅ Maven 有效 compiler source 为 17；41 个 reactor 项目 validate 成功
- ✅ `mvn clean install package "-Dmaven.test.skip=true"`：`BUILD SUCCESS`
- ✅ 生成 `yshop-server/target/yshop-server.jar`（191,927,624 字节）
- ✅ 启动时使用 `local` Profile，Spring Boot 正常启动并监听 HTTP 48081
- ✅ MySQL `SELECT 1` 返回 1；Redis `PING` 返回 `PONG`
- ✅ Swagger UI `http://localhost:48081/swagger-ui` 打开成功，HTTP 200
- ✅ 学习者反馈 `yshop.file-path` 指向 `D:/workspace/yshop-data/file/`，对应目录已创建

具体结果见 [2026-12-01 启动验证报告](../development/startup-verification.md)。

#### Phase 2-4：启动并验证 YShop CRM Vue 前端（已完成）

学习者明确确认阶段完成。2026-12-11 核对锁文件仍为 `6.0` 格式，已补齐 `vue3-print-nb@0.1.4`，并核对了默认的本地后端直连配置。实测覆盖及证据见[项目进度](progress.md)。

### Phase 3-1 项目业务现状分析（已完成）

已交付[业务现状分析](../requirements/00-项目业务现状分析.md)。本阶段以当前仓库的 CRM 证据为主，记录了主流程、前后端对应、权限及测试边界，含有明确证据的缺口和待确认事项。正式阶段状态见[项目进度](progress.md)。

### Phase 3-2 候选业务需求提出与筛选（已完成）

学习者已确认选择 REQ-01 商机逾期跟进清单、REQ-02 按筛选条件导出我的合同、REQ-03 将本人线索转为新客户。 [候选需求与优先级](../requirements/01-候选需求与优先级.md) · [正式阶段进度](progress.md)

### Phase 3-3 需求评审与范围冻结（已完成）

学习者已确认 REQ-001、REQ-002、REQ-003 的七项业务规则，三项首版范围已冻结。实际角色授权、历史数据样本、导出容量和业务运行结果待验证。 [需求确认清单](../requirements/02-需求确认清单.md) · [正式阶段进度](progress.md)

### Phase 3-4 REQ-001 中文需求文档（已完成）

已交付商机逾期跟进清单的中文 PRD 和测试数据，文档已进行静态自检。功能实现、实际角色与租户运行验证、测试样本初始化及业务验收待开展。 [中文需求文档](../requirements/REQ-001/需求文档-CN.md) · [测试数据](../requirements/REQ-001/测试数据.md) · [正式阶段进度](progress.md)

### Phase 3-5 REQ-002 中文需求文档（已完成）

已交付「按筛选条件导出我的合同」的中文 PRD 和测试数据。管理员按角色分配导出权限，内置超级管理员沿用既有授权规则，所有账号的导出都限本人负责的合同。文档已静态核对，实际授权、租户隔离、5,000 条容量与下载待运行验收。 [中文需求文档](../requirements/REQ-002/需求文档-CN.md) · [测试数据](../requirements/REQ-002/测试数据.md) · [正式阶段进度](progress.md)

### Phase 3-6 REQ-003 中文需求文档（已完成）

已交付「将本人线索转为新客户」的中文 PRD 和测试数据。文档基于已确认的 L1–L3，覆盖本人授权、客户资料核对、客户及默认联系人创建、原线索追溯和单次转换一致性。文档已静态核对，样本初始化、实际权限、历史数据、并发及回退仍待运行验收。 [中文需求文档](../requirements/REQ-003/需求文档-CN.md) · [测试数据](../requirements/REQ-003/测试数据.md) · [正式阶段进度](progress.md)

### Phase 3-7 生成日文機能仕様書（已完成）

已交付 REQ-001、REQ-002 和 REQ-003 的日文功能规格及完整测试数据，已静态核对中日文业务内容和编号映射。REQ-002 的 H01 合同编号和文件预期值已按学习者确认统一为 `00077`。REQ-003 的转换权限、表单规则、历史数据与重复转换约束按 L1–L3 及中文资料对照。样本初始化、功能实现及运行验收待开展。 [REQ-001 日文機能仕様書](../requirements/REQ-001/機能仕様書-JP.md) · [REQ-002 日文機能仕様書](../requirements/REQ-002/機能仕様書-JP.md) · [REQ-003 日文機能仕様書](../requirements/REQ-003/機能仕様書-JP.md) · [正式阶段进度](progress.md)

### Phase 3-8 需求质量审查与开发准备验收（已完成）

学习者授权选定审查问题的常规处理方案。三项需求的中日文规格及测试数据已修订到 1.1，复审均达到技术设计准入。按各需求独立准备后续设计，样本初始化、运行验收和实现待安排。 [审查报告与修订决定](../requirements/03-需求质量审查报告.md#7-授权修订决定与复审) · [正式阶段进度](progress.md)

## 待补验收记录

冻结安装和项目 `node_modules/` 生成、Vite 启动、页面访问及登录联调仍缺少实测记录，Phase 2 整体验收待补。操作方法可查阅[启动参考指南](../development/startup-guide.md)。

## 注意事项

- 知识库不包含任何密钥、密码、Token，仅记录配置位置
- 2026-12-01，学习者反馈已将 `yshop.file-path` 设置为 Windows 路径并创建目录。实际配置值和目录未独立核查。
- Dockerfile 使用 JRE 21，本地开发为 JDK 17，需留意差异
- 打开新终端窗口后，`mvn` 命令自动可用（已持久化到用户 PATH）

## 知识库维护

- 每次任务结束时，按本次涉及内容更新相关知识文档、项目进度和 Session Log；无需每次全量扫描。
- 修改知识库文件后同步检查 README 索引与描述。
- 启动验证、联调等重要阶段完成后进行完整审计；平时每 5～10 个任务或每月轻量复查。
