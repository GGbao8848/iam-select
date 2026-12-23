# IAM 主数据库选型与实例复用

2026-12-23 按官方文档初筛，未实测。这里比较 IAM 自身持久化所用的主数据库。登录源、读取 ERP 库的同步器、审计外送都不能证明该库可作为 IAM 主库。

| 产品与官方出处 | SQL Server | MySQL | PostgreSQL | 复用时先查什么 |
|---|---|---|---|---|
| [Keycloak](https://www.keycloak.org/server/db) | 2019、2022 | 8.0、8.4 | 14–18 | 为查阅时上游文档列出的版本，目标发行版需再核。SQL Server 核实排序规则、事务隔离与中文字段，MySQL 核实 utf8mb4、连接寿命及超时 |
| [Casdoor](https://casdoor.ai/docs/basic/server-installation/) | 列为支持 | 默认选项 | 支持 | 安装页列出引擎，不能推断全部版本兼容。核实目标驱动、连接参数、建库权限和升级迁移 |
| [authentik](https://docs.goauthentik.io/core/architecture) | 未列为主库 | 未列为主库 | 需要 | 核对[外部数据库配置](https://docs.goauthentik.io/install-config/configuration)，确保 Server、Worker 都能访问，并合计连接上限 |
| [ZITADEL 4](https://zitadel.com/docs/self-hosting/manage/database) | 未列为主库 | 未列为主库 | 需要 | 可由 DBA 预建用户和库，仍要完成 schema 初始化。核对建 schema、迁移权限和连接池 |
| [Logto OSS](https://docs.logto.io/logto-oss/get-started-with-oss) | 未列为主库 | 未列为主库 | 需要 | 按目标版本核对 PostgreSQL 要求。官方初始化流程涉及 CREATEROLE，托管库或受限账号先确认 DBA 能否执行 |

## 如何判断复用

1. 问清硬条件。已有某引擎只是现状；偏好复用影响成本排序；禁止新增引擎才淘汰依赖其他引擎的路径。若只禁新增服务器，现有集群、托管数据库或同机新增服务是否允许需单独判断。Compose 随附 PostgreSQL 仍算引入新引擎。
2. 确认实际引擎、主版本、托管形态、可用容量和批准的权限。MySQL 协议兼容、MariaDB、Aurora 与原生 MySQL 分别核实。不要把 Windows 宿主机和 SQL Server 绑定。若版本超出支持表，标为待证；要求版本明确在官方列表时按不满足处理。
3. 复用通常指已有实例上给 IAM 新建独立数据库和专用账号。避免与 ERP 共用表、管理员账号或直接修改业务库。只能分配 schema 时核对命名空间、迁移脚本和备份恢复边界。只读权限不能承担 IAM 的写入需求。
4. 分开评估初始化、日常运行和升级权限。核实 TLS、网络、字符集、事务、各副本连接总量、维护窗口和故障影响。共享实例无法保证容量、隔离或恢复目标时，即使引擎兼容也应考虑独立实例。新增 PostgreSQL 要计入补丁、监控、备份、容灾和 DBA 值班。
5. 结论按候选写清“可复用现有实例并新建独立库 / 同引擎需另建实例 / 需引入 PostgreSQL / 版本或权限待证 / 硬条件冲突”，说明依据和前提。已有合规 PostgreSQL 时不默认另装一套。企业同时使用多种数据库时，分别评估可行组合。

## 最小验收

在与现网同版本、同权限策略的隔离实例中，由 DBA 预建独立库和账号。执行首次初始化、中文用户登录与更新、重启、版本升级和独立恢复。验证日常服务无需超出批准范围的权限，迁移未改动业务库，恢复无需回滚其他系统。尤其要确认共享实例在认证高峰和维护切换时仍满足双方服务目标。
