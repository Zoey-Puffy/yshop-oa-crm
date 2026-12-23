# 启动验证报告

> **文档定位：历史参考资料（实测验证报告）。** 本报告保留所列日期和范围内的操作与验证证据。正式阶段及实际开发进度以[项目进度](../memory-bank/progress.md)为准。
>
> 原数据库与 Redis 验证日期：2026-11-15；后端构建及运行验证日期：2026-12-01
> 验证范围：MySQL 数据库、Redis 缓存、Maven 构建、Spring Boot 启动、HTTP 接口文档
> 验证方式：学习者实际操作并反馈命令输出；jar 文件由 AI 只读检查存在性与大小

---

## 1. MySQL 验证

### 1.1 版本与服务

| 项目 | 实际值 | 预期值 | 状态 |
|------|--------|--------|------|
| MySQL 版本 | 8.0.45 Community Server | 8.0.x | ✅ |
| MySQL 服务 | MySQL80 - Running | Running | ✅ |
| 连接地址 | 127.0.0.1:3306 | 127.0.0.1:3306 | ✅ |
| 凭据 | 已在本机配置（不记录具体值） | 本地客户端连接成功 | ✅ |

### 1.2 数据库配置

| 项目 | 实际值 | 预期值 | 状态 |
|------|--------|--------|------|
| 字符集（服务器） | utf8mb4 | utf8mb4 | ✅ |
| 排序规则（服务器） | utf8mb4_0900_ai_ci | utf8mb4_unicode_ci | ⚠️ 差异可接受 |
| 排序规则（表级） | utf8mb4_general_ci | utf8mb4_unicode_ci | ⚠️ 差异可接受 |
| 时区 | SYSTEM（中国标准时间） | Asia/Shanghai | ✅ |
| SQL mode | ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,... | 默认 | ✅ |

### 1.3 数据库 `yshop-crm-open-source`

| 项目 | 实际值 | 预期值 | 状态 |
|------|--------|--------|------|
| 数据库名称 | yshop-crm-open-source | yshop-crm-open-source | ✅ |
| 数据库存在 | 是 | 是 | ✅ |
| 总表数量 | 90 | — | ✅ |
| CRM 表数量 | 16（yshop_crm_*） | 16 | ✅ |
| 引擎 | InnoDB + Dynamic 行格式 | InnoDB | ✅ |
| 增量索引 | 已全部执行（7 张表共 13 个索引） | 已执行 | ✅ |

### 1.4 核心表与数据

| 表名 | 数据行数 | 状态 |
|------|----------|------|
| system_users | 包含示例数据（admin 等） | ✅ |
| system_menu | 包含菜单数据 | ✅ |
| yshop_crm_customer | 已创建 | ✅ |
| 其余 yshop_crm_* 表 | 14 张已创建 | ✅ |

### 1.5 配置一致性

| 配置项 | application-local.yaml | 实际环境 | 状态 |
|--------|----------------------|----------|------|
| URL | jdbc:mysql://127.0.0.1:3306/yshop-crm-open-source | 127.0.0.1:3306 | ✅ |
| Username | root | root | ✅ |
| Password | 已配置（不记录具体值） | `SELECT 1` 返回 1 | ✅ |
| serverTimezone | Asia/Shanghai | SYSTEM（中国标准时间） | ✅ |

## 2. Redis 验证

### 2.1 运行状态

| 项目 | 实际值 | 预期值 | 状态 |
|------|--------|--------|------|
| 运行方式 | Docker 容器 `yshop-redis` | Docker | ✅ |
| 镜像版本 | redis:6-alpine → 6.2.24 | redis:6-alpine | ✅ |
| 端口映射 | 0.0.0.0:6379->6379/tcp | 6379 | ✅ |
| PING | PONG | PONG | ✅ |
| requirepass | 空（无密码） | 无密码 | ✅ |
| SELECT 0 | OK | OK | ✅ |
| uptime | 正常运行中 | — | ✅ |

### 2.2 配置一致性

| 配置项 | application-local.yaml | 实际环境 | 状态 |
|--------|----------------------|----------|------|
| host | 127.0.0.1 | 127.0.0.1 | ✅ |
| port | 6379 | 6379 | ✅ |
| database | 0 | 0 | ✅ |
| password | 未配置（注释掉） | 无密码 | ✅ |

## 3. 已验证的数据库连接参数汇总

| 参数 | 值 | 来源 |
|------|-----|------|
| MySQL 主机 | 127.0.0.1 | `mysql -h` 验证 |
| MySQL 端口 | 3306 | 默认，`netstat` 确认 |
| MySQL 用户 | root | `SELECT USER()` 验证 |
| MySQL 数据库 | yshop-crm-open-source | `SHOW DATABASES` 验证 |
| MySQL charset | utf8mb4 | `SHOW VARIABLES` 验证 |
| Redis 主机 | 127.0.0.1 | `docker inspect` 验证 |
| Redis 端口 | 6379 | `docker ps` 验证 |
| Redis 无密码 | 确认 | `CONFIG GET requirepass` 验证 |

> 上述参数依据 2026-11-15 的实际操作记录；不是本次重新验证。

## 4. 后端构建与启动验证（2026-12-01）

### 4.1 工具链与构建

| 项目 | 实际结果 | 状态 |
|------|----------|------|
| Java CLI | 17.0.12 | ✅ |
| Maven CLI | 3.9.11；Maven 使用 Java 17.0.12 | ✅ |
| Maven 有效 `maven.compiler.source` | `17` | ✅ |
| Reactor 检查 | `mvn -pl yshop-server -am validate`，41 个项目，`BUILD SUCCESS` | ✅ |
| 完整构建 | `mvn clean install package "-Dmaven.test.skip=true"`，学习者反馈 `BUILD SUCCESS` | ✅ |
| 可执行 jar | `yshop-crm/yshop-server/target/yshop-server.jar`，191,927,624 字节 | ✅ 存在性由 AI 只读检查 |

### 4.2 运行与 HTTP

启动目录：`D:\workspace\yshop-oa-crm\yshop-crm\yshop-server\target`

```powershell
java -jar .\yshop-server.jar --spring.profiles.active=local
```

| 项目 | 实际结果 | 状态 |
|------|----------|------|
| Spring Profile | `local`（显式命令行参数） | ✅ |
| Tomcat | HTTP 端口 `48081` | ✅ 启动日志确认 |
| Spring Boot | `YshopServerApplication` 启动成功，约 31.8 秒 | ✅ 启动日志确认 |
| Redis Stream / Quartz | 监听器已注册，Quartz Scheduler 已启动 | ✅ 启动日志确认 |
| Swagger UI | `http://localhost:48081/swagger-ui`，页面打开且 HTTP 状态码 200 | ✅ |
| MySQL 连通 | MySQL CLI 执行 `SELECT 1 AS db_connection` 返回 1 | ✅ |
| Redis 连通 | `docker exec yshop-redis redis-cli PING` 返回 `PONG` | ✅ |
| 文件存储目录 | 学习者反馈设置为 `D:/workspace/yshop-data/file/` 并已创建；报告未独立检查 | 学习者反馈 |

以上结果由学习者执行并反馈，jar 文件信息为 AI 只读检查结果。数据库凭据、API 密钥不记录于本报告。

## 5. 尚未覆盖的运行期场景

- 当前启动已通过数据库 `SELECT 1`、Redis `PING`、Spring Boot 启动日志及 Swagger UI HTTP 200 验证。
- Druid、Redisson 的独立连接池/客户端诊断信息未单独检查；应用成功启动及 HTTP 可访问并不能替代专项诊断。
- Quartz Scheduler 启动成功，但具体业务定时任务效果未验证。
- 多数据源主从切换、支付回调、前端登录和其它业务接口未验证。
- 构建命令显式跳过测试；本次未运行测试。