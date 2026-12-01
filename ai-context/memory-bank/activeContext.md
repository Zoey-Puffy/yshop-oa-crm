# 当前开发状态

AI 知识库已建立，12 份文档已就绪。本地开发环境已准备完毕。数据库和 Redis 已初始化完成。

## 当前模块

- 知识库位于 `ai-context/` 目录
- 入口文件：`ai-context/README.md`

## 已完成

### 第一阶段：AI 知识库创建（已完成 ✅）
1. AI 知识库 12 份文档全部创建完成
2. 接口清单章节顺序已修复
3. README 路径错误已修正

### 第二阶段：本地开发环境准备（已完成 ✅）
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

### 环境变量配置
- `JAVA_HOME = C:\\Program Files\\Java\\jdk-17` ✅
- Maven bin 目录已追加到用户 PATH ✅

### 第三阶段：数据库与 Redis 初始化（已完成 ✅ 2026-11-15）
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

### 第四阶段：后端构建与启动（已完成 ✅ 2026-12-01）

- ✅ Java 17.0.12；Maven 3.9.11，Maven 使用 JDK 17.0.12
- ✅ Maven 有效 compiler source 为 17；41 个 reactor 项目 validate 成功
- ✅ `mvn clean install package "-Dmaven.test.skip=true"`：`BUILD SUCCESS`
- ✅ 生成 `yshop-server/target/yshop-server.jar`（191,927,624 字节）
- ✅ 启动时使用 `local` Profile，Spring Boot 正常启动并监听 HTTP 48081
- ✅ MySQL `SELECT 1` 返回 1；Redis `PING` 返回 `PONG`
- ✅ Swagger UI `http://localhost:48081/swagger-ui` 打开成功，HTTP 200
- ✅ 学习者反馈 `yshop.file-path` 指向 `D:/workspace/yshop-data/file/`，对应目录已创建

## 正在进行

- 后端当前在学习者启动的前台终端运行；停止服务需在该终端按 Ctrl+C。
- 前端启动和前后端登录流程尚未执行。

## 下一步

下一步可按 startup-plan.md 启动前端：在 `yshop-crm-vue/` 下执行 `pnpm dev`，再验证前后端登录流程。

## 注意事项

- 知识库不包含任何密钥、密码、Token，仅记录配置位置
- `application-local.yaml` 中 `yshop.file-path` 已按学习者反馈改为 Windows 路径；具体本机修改是否已保存通过运行结果间接验证
- Dockerfile 使用 JRE 21，本地开发为 JDK 17，需留意差异
- 打开新终端窗口后，`mvn` 命令自动可用（已持久化到用户 PATH）

## 更新频率

每次任务结束
尽量控制在一页以内