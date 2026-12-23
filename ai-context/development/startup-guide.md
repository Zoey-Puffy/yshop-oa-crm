# 项目启动指南

> **文档定位：历史参考教程。** 本指南用于查阅启动方法，步骤和顺序可按本机情况选用。正式阶段及实际执行进度以[项目进度](../memory-bank/progress.md)为准，已验证结果以有日期的报告和会话日志为依据。

> 依据：`README.md`、`yshop-crm/pom.xml`、`yshop-crm/yshop-server/src/main/resources/application*.yaml`、`yshop-crm-vue/package.json`、`yshop-crm-vue/.env*`、`yshop-crm/script/` 下的部署文件。
> 配置中的账号、密码、密钥均**不在本文档中记录**，启动前请在本地自行核对配置。

## 1. 环境要求

| 依赖 | 要求版本 | 实际安装版本 | 来源 |
|------|----------|--------------|------|
| JDK | **17**（父 POM `java.version`） | **17.0.12** ✅ | `yshop-crm/pom.xml` |
| Maven | 3.8+ | **3.9.11** ✅（IntelliJ 内置） | `README.md` |
| MySQL | 8 | **8.0.45** ✅ | `README.md`、`docker-compose.yml`（`mysql:8`） |
| Redis | 6+ | **6.2.24** ✅（Docker 容器 `yshop-redis`） | `README.md`、`docker-compose.yml`（`redis:6-alpine`） |
| Node.js | 16+（`engines.node >= 16.0.0`） | **24.16.0** ✅ | `yshop-crm-vue/package.json` |
| pnpm | `engines.pnpm >= 8.6.0`，前端当前在 `packageManager` 固定 `8.15.9` | 固定版本前核得 **12.18.0**，其冻结安装不兼容 `6.0` 格式锁文件 | `yshop-crm-vue/package.json`、`yshop-crm-vue/pnpm-lock.yaml` |
| Docker Desktop | — | **29.9.3** ✅（用于运行 Redis） | — |
| IDE | 后端 IntelliJ IDEA；前端 VS Code | **IntelliJ IDEA 2026.1** ✅ | `README.md` |

> **Maven 说明**：Maven CLI 通过 IntelliJ IDEA 内置 Maven（`C:\Program Files\JetBrains\IntelliJ IDEA 2026.1\plugins\maven\lib\maven3\bin`）添加到系统 PATH，使用 `mvn` 命令即可调用。单独打开新终端后需确保 PATH 已刷新。

> **环境变量配置**
> - `JAVA_HOME = C:\Program Files\Java\jdk-17`（已配置 ✅）
> - Maven 路径已追加到用户 PATH（持久化），新终端自动生效

> ⚠ **版本差异**：`yshop-crm/yshop-server/Dockerfile` 基础镜像为 `eclipse-temurin:21-jre`（JRE 21），与开发环境要求的 JDK 17 不一致。Docker 部署与本地开发的 JDK 版本需要统一确认（**待验证**）。

## 2. 后端启动

### 2.1 初始化数据库（已验证 ✅ 2026-11-15）

1. 创建数据库 `yshop-crm-open-source`
2. 导入 `yshop-crm/sql/yshop-crm-open-source.sql`（约 11.8 MB，包含表结构与示例数据）
3. 执行增量索引脚本 `yshop-crm/sql/migration/20261008_p0_crm_business_indexes.sql`

> **历史验证状态（2026-11-15）**：数据库 `yshop-crm-open-source` 当时有 90 张表（含 16 张 CRM 业务表），增量索引已全部执行。当前状态未在本次重新核验。详见 [启动验证报告](startup-verification.md)：
> - 字符集: `utf8mb4` ✅
> - 排序规则: `utf8mb4_general_ci`（服务器默认 `utf8mb4_0900_ai_ci`）
> - 引擎: InnoDB + Dynamic 行格式
> - SQL mode: `ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,...`
> - `system_users` 表包含示例用户数据
> - `system_menu` 表包含菜单数据

> 注：`application-dev.yaml` 指向的库名为 `yshop_crm`，与本地 `yshop-crm-open-source` 不同，请按所用 profile 创建对应库。

### 2.2 修改配置（已确认）

配置文件位于 `yshop-crm/yshop-server/src/main/resources/`：

| 文件 | 说明 |
|------|------|
| `application.yaml` | 公共配置；`spring.profiles.active: local`（默认激活 local） |
| `application-local.yaml` | 本地：端口 `48081`，MySQL 地址 `127.0.0.1:3306`，Redis `127.0.0.1:6379` database `0`，Quartz `auto-startup: true` |
| `application-dev.yaml` | 开发/测试：端口 `48081`，MySQL 库 `yshop_crm`，Redis database `2`，Quartz `auto-startup: false` |

需要按本机环境修改的项（只列键名，不记录值）：
- `spring.datasource.dynamic.datasource.master.url` / `username` / `password`
- `spring.data.redis.host` / `port` / `password` / `database`
- `wx.mp.*`、`wx.miniapp.*`（微信配置，本地开发可使用自己的测试号）
- `justauth.type.*`（钉钉、企业微信、小程序、公众号的 OAuth 配置）
- `yshop.pay.order-notify-url`、`refund-notify-url`（支付回调地址，需公网可访问，本地通常使用内网穿透）
- `yshop.file-path`（文件与二维码保存目录；Windows 本机已设为 `D:/workspace/yshop-data/file/`，目录由学习者创建）
- `yshop.tencent-lbs-key`（地图服务密钥，属于第三方密钥）

> **历史验证记录**：2026-12-01 后端启动验收时，本机 MySQL 凭据可连接目标数据库；具体凭据不记录在知识库中。该记录不代表当前复验。
> 同次后端启动验收中，Redis 的 host=127.0.0.1、port=6379、database=0、无密码通过 `PING` 验证；启动前仍应核对当前运行环境。

> ⚠ 以上配置文件中已存在数据库、微信、钉钉、企业微信、地图等密钥。**不要把真实密钥提交到版本库**，建议通过本地未跟踪的配置或环境变量覆盖。

### 2.3 编译（2026-12-01 实测成功）

在工程根目录 `yshop-crm/` 执行：

```powershell
mvn clean install package "-Dmaven.test.skip=true"
```

`clean` 清除旧构建产物，`install` 按 Maven reactor 顺序构建并安装模块到本地仓库，`package` 打包；`-Dmaven.test.skip=true` 跳过测试执行及测试编译。成功时应得到 `yshop-server/target/yshop-server.jar`。

后端构建实测：Maven 3.9.11、Maven Java 17.0.12；`mvn -pl yshop-server -am validate` 识别 41 个 reactor 项目并成功；上述构建反馈 `BUILD SUCCESS`。产物存在，大小 191,927,624 字节（约 183 MiB）。验证日期为 2026-12-01，不代表当前环境复验。

### 2.4 启动后端（2026-12-01 实测成功）

入口类：`co.yixiang.yshop.server.YshopServerApplication`（`yshop-crm/yshop-server/src/main/java/co/yixiang/yshop/server/`）。

- IDEA：运行 `YshopServerApplication`，并确认 Active profiles 为 `local` 或 `dev`。
- PowerShell 命令行：
  ```powershell
  Set-Location 'D:\workspace\yshop-oa-crm\yshop-crm\yshop-server\target'
  java -jar .\yshop-server.jar --spring.profiles.active=local
  ```
  jar 路径为 `yshop-crm/yshop-server/target/yshop-server.jar`。历史记录确认后端使用 `local` Profile 启动成功，Tomcat 监听 HTTP 48081（2026-12-01）；保持前台窗口以查看日志。
- 启动后可检查 Swagger UI `/swagger-ui` 和 OpenAPI JSON `/v3/api-docs`。Druid、Actuator、Spring Boot Admin 等端点是否可用取决于实际 profile 配置。

### 2.5 Docker 部署（文件已确认，未实际执行）

`yshop-crm/script/docker/docker-compose.yml` 包含以下服务：

| 服务 | 镜像 / 构建 | 说明 |
|------|-------------|------|
| `mysql` | `mysql:8`，容器名 `yshop-mysql` | 数据库，数据卷 `mysql` |
| `redis` | `redis:6-alpine`，容器名 `yshop-redis` | 缓存，数据卷 `redis` |
| `server` | 由 `yshop-crm/yshop-server/Dockerfile` 构建，镜像 `yshop-server` | 后端，依赖 mysql、redis |
| `admin` | 前端构建（构建参数 `NODE_ENV`），镜像 `yshop-admin` | 前端，依赖 server |

> ⚠ Dockerfile 暴露端口为 `48080`，而 `application-local.yaml` 中端口为 `48081`，映射关系需确认（**待验证**）。
> ⚠ `docker.env` 包含环境变量与敏感信息，**不要外传**。

部署脚本 `yshop-crm/script/shell/deploy.sh` 使用 `nohup java -server ... -jar` 启动，日志输出到 `nohup.out`，并通过 `--spring.profiles.active=$PROFILES_ACTIVE` 指定环境（**本次未执行该脚本**）。

## 3. 前端启动

本节提供安装依赖、启动 Vue 前端及登录联调的操作参考。已执行的工作和仍缺实测记录的项目见[项目进度](../memory-bank/progress.md)。

### 3.1 安装依赖（待验证）

先在 `yshop-crm-vue/` 目录执行 `pnpm --version`，确认项目选中的版本为 `8.15.9`。仓库锁文件的 `lockfileVersion` 为 `6.0`，是 pnpm 8 采用的格式。[pnpm 8 发布说明](https://github.com/pnpm/pnpm/releases/tag/v8.0.0)

2026-12-10，学习者在固定 pnpm 版本前反馈 `ERR_PNPM_BROKEN_LOCKFILE`，报错指出当前 pnpm 支持 `9.x` 格式。固定版本后，冻结安装推进到依赖声明校验并报 `ERR_PNPM_OUTDATED_LOCKFILE`。逐项核对后确认，`package.json` 声明了合同打印依赖 `vue3-print-nb: ^0.1.4`，现有锁文件缺少这一项。

如遇锁文件差异，先执行 `pnpm install --lockfile-only --no-frozen-lockfile` 同步锁文件，并核对 `git diff -- pnpm-lock.yaml`。学习者已执行该命令。2026-12-11 复核时，锁文件仍为 `6.0` 格式，新增了 `vue3-print-nb` 的声明和 `0.1.4` 解析条目。

`--lockfile-only` 同步锁文件，下载的包可进入 pnpm 的共享存储，项目下的 `node_modules` 待实际安装生成。[pnpm 安装参数](https://pnpm.io/cli/install#--lockfile-only)

锁文件同步后，在 `yshop-crm-vue/` 目录执行冻结安装，确认命令完成并生成 `yshop-crm-vue/node_modules/`。

```bash
pnpm install --frozen-lockfile
```

> `package.json` 中的 `i` 脚本即 `pnpm install`。

### 3.2 配置 API 地址（已确认）

环境变量文件：`yshop-crm-vue/.env`（全局）、`.env.local`、`.env.dev`、`.env.test`、`.env.stage`、`.env.prod`。

| 变量 | 说明 | 当前值 |
|------|------|--------|
| `VITE_BASE_URL` | 后端域名与端口 | `.env.local` 中为 `http://localhost:48081`；`.env.dev` 指向外部域名 |
| `VITE_API_URL` | API 前缀 | `/admin-api` |
| `VITE_PORT` | Vite 开发端口 | `.env` 中为 `80` |
| `VITE_APP_TENANT_ENABLE` | 是否启用多租户 | `.env` 中为 `false` |
| `VITE_APP_CAPTCHA_ENABLE` | 是否启用验证码 | `.env` 与 `.env.local` 中均为 `true` |

管理端通过浏览器直连后端。`src/config/axios/config.ts` 将 `VITE_BASE_URL` 与 `VITE_API_URL` 拼为 Axios 的 `baseURL`，`vite.config.ts` 的 `server.proxy` 处于注释状态。默认执行 `pnpm dev` 时，API 基地址为 `http://localhost:48081/admin-api`，与 Spring Boot `local` 配置的端口及管理接口前缀一致。后端在 `YshopWebAutoConfiguration` 中注册了 `CorsFilter`。

`pnpm dev-server` 执行 `vite --mode dev`，使用 `.env.dev` 中的外部后端地址。联调本机后端时使用 `pnpm dev`。这些地址以未通过启动环境覆盖 `VITE_BASE_URL` 或 `VITE_API_URL` 为前提。

### 3.3 启动（命令已由 package.json 确认，前端未实测）

在 `yshop-crm-vue/` 目录执行：

```powershell
pnpm dev
```

该命令基于项目现有 pnpm 工作流；`package.json` 中 `dev` 脚本为 `vite`。本项目的前端启动和登录流程尚无实际验证记录。

### 3.4 构建与检查命令（配置已确认，未表示已执行）

| 命令 | 说明 |
|------|------|
| `pnpm build:local` | 本地构建（`--max_old_space_size=8192`） |
| `pnpm build:dev` / `build:test` / `build:stage` / `build:prod` | 对应环境构建 |
| `pnpm preview` | 执行本地构建后运行 Vite preview |
| `pnpm ts:check` | `vue-tsc --noEmit` 类型检查 |
| `pnpm lint:eslint` | ESLint 检查脚本（含 `--fix`，执行会修改文件） |

### 3.5 前后端联通验证（尚未执行）

1. 确认后端在所选 profile 下启动，并核对 `.env.local` 的 `VITE_BASE_URL` 与 `VITE_API_URL`。
2. 启动前端后访问 `.env` 配置的 Vite 开发端口（当前记录为 80）。
3. 在浏览器开发者工具的 Network 面板查看 API 请求的 `Request URL`。本地登录请求应发往 `http://localhost:48081/admin-api/system/auth/login`。记录请求状态及页面结果，分别验证地址、跨域响应和登录流程。

> 后端 Swagger 在 2026-12-01 有 HTTP 200 验证记录；该历史结果不等同于本次或前端验证。

### 3.6 前端与后端配置说明

- 后端 Swagger：访问 `http://localhost:48081/swagger-ui`。2026-12-01 后端启动验收时实测 HTTP 200。
- 前端地址：当前配置记录的 Vite 端口为 80；实际启动后以 Vite 输出地址为准。
- 验证码：后端 `application-local.yaml` 记录为关闭，前端 `.env.local` 的 `VITE_APP_CAPTCHA_ENABLE` 记录为开启；其对登录流程的影响尚未实测。

## 4. 常见问题

| 现象 | 可能原因 | 排查方向 |
|------|----------|----------|
| 后端启动报数据源错误 | MySQL 地址、账号、库名与实际不一致 | 核对 `spring.datasource.dynamic.datasource.master` |
| Redis 连接失败 | Redis 地址、密码或数据库编号不匹配 | 核对当前 profile 下 `spring.data.redis.*` |
| 前端登录后无菜单 | 菜单数据未导入，或 `system_menu.component` 与页面路径不一致 | 对照菜单数据与 `src/views/` |
| 支付二维码无法生成 | `yshop.file-path` 目录不存在或无写入权限 | 检查本机目录和权限 |
| 定时任务未执行或影响数据 | Quartz 设置或任务规则 | 确认当前 profile 和任务配置后再运行 |
| 数据库对象缺失 | 初始化或迁移未按预期完成 | 参照方案和验证报告；执行写操作前先确认目标库及备份 |

## 5. 注意事项

1. 配置文件可能含有数据库、微信及第三方密钥；不要输出或提交真实值。
2. 前端 `package.json` 中仓库链接指向历史项目地址，仅作参考。
3. 本地开发使用 `.env.local`；不要未经核对将 `.env.dev` 指向外部环境。
4. Quartz 的 profile 配置可能启动自动任务，启动前确认其数据影响。
5. 测试说明见 [../testing/existing-tests.md](../testing/existing-tests.md)；其 CRM 测试统计不是本次重新核验结果。

## 6. Maven 构建补充说明

- 父 POM 使用 `flatten-maven-plugin` 管理 `revision`；`install` 会安装 reactor 模块。
- Maven 镜像及 Lombok、MapStruct 等注解处理器配置以当前父 POM 为准。

## 7. Docker 与环境问题提示

- Docker Compose、Dockerfile 与部署脚本仅做过静态检查，没有实际执行；端口和构建上下文问题参见 [startup-audit.md](startup-audit.md)，静态判断不是运行结果。
- Dockerfile 基础镜像为 JRE 21，而本地 Maven 编译目标为 Java 17；容器运行兼容性未实测。
- Windows 文件存储目录历史值由学习者反馈，启动前应核对当前配置和目录。

### 7.1 端口被占用

当前文档记录 `.env` 的 `VITE_PORT=80`，不是本次运行验证结果。若启动时端口冲突，先查明占用情况；调整本地端口前确认不会覆盖共享配置，并同步检查访问地址。
