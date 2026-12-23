# IAM 部署方式与运行环境

用于自建、私有化和混合架构初筛。2026-12-22 按官方文档整理，未做安装实测。原生指在目标系统直接运行发行包、二进制或语言运行时，允许安装依赖。容器列以 Linux 容器为主。待证表示没有确认该路径，不能直接认定不支持或已获生产支持。

| 产品 | Windows Server 原生 | Linux 原生 | 容器方式 | 需要额外核对 |
|---|---|---|---|---|
| Keycloak | 有 [Windows 服务指南](https://www.keycloak.org/server/windows-service)，使用 kc.bat 和 Apache Commons Daemon | [发行包和 JDK](https://www.keycloak.org/getting-started/getting-started-zip)，用 kc.sh 管理 | [官方镜像](https://www.keycloak.org/server/containers)，可构建含 SPI 的优化镜像 | 目标版 JDK、服务账号、生产数据库、主题和插件构建。开发模式不能作为生产验收 |
| Casdoor | [Windows 预编译包](https://casdoor.ai/docs/basic/server-installation/)，另验服务托管 | 同页提供 Linux 二进制，也可源码构建 | [Docker 与 Compose](https://casdoor.ai/docs/basic/try-with-docker/) | 核对目标架构、前端资源、配置路径、持久化和服务自动恢复。能运行 exe 不等于自带 Windows 服务 |
| authentik | 原生待证 | 无容器整套安装待证 | [Linux Docker Compose](https://docs.goauthentik.io/install-config/install/docker-compose/) 或 [Kubernetes](https://docs.goauthentik.io/install-config/install/kubernetes/) | 计入 Server、Worker、PostgreSQL、按需 Outpost，确认容器管理权限与离线镜像 |
| ZITADEL | 原生待证 | [Linux 指南](https://zitadel.com/docs/self-hosting/deploy/linux)提示 v4 使用 Docker，不据此承诺 v4 全栈原生可用 | [Docker Compose](https://zitadel.com/docs/self-hosting/deploy/compose) | 核实 API、Login、初始化任务、PostgreSQL、主密钥和反代路由。仅有 API 二进制不足以证明整套可用 |
| Logto | 原生 Windows 生产路径待证 | [CLI 和 Node.js](https://docs.logto.io/logto-oss/get-started-with-oss) 可作为非容器验证路径，核实具体发行版 | [官方 Docker 镜像](https://docs.logto.io/logto-oss/deployment-and-configuration)，体验 Compose 不直接用于生产 | 核实 Node 版本、PostgreSQL 初始化、管理端口和连接器打包 |

主数据库兼容性按[数据库支持与复用矩阵](database.md)独立判断。

## 判断次序

1. 先确认限制作用在哪一层。员工电脑用 Windows、目录是 AD、宿主机是 Windows Server、必须运行 Windows 容器是四件事。问清是否允许 Linux 虚拟机、容器运行时、外置数据库。允许虚拟机但禁止容器时，虚拟机内仍要原生安装。仅托管时只核对本地代理、目录同步组件等落地要求。
2. 分清交付物和运行时。预构建镜像、安装包、源码自编译、自建镜像的维护责任不同。禁用源码构建时先查该版本是否提供匹配的发行包。禁止 Docker Engine 不必然禁止 Kubernetes 或 Podman，不能擅自替换，需确认政策及兼容性。
3. 逐项核对 Windows Server 版本或 Linux 发行版、amd64/arm64、运行时和数据库版本、镜像平台及离线依赖。Docker Desktop、WSL2 或 Linux VM 上启动过，不算原生 Windows Server 支持。能用 Docker 不自动代表提供 Helm Chart、Operator、Windows 容器或生产 SLA。
4. 先筛强制条件，再比运维成本。只允许 Windows 原生时优先查 Keycloak 和 Casdoor。允许 Linux 且团队熟悉容器时可优先试官方镜像。已有集群再比较 Kubernetes 的升级和高可用收益。环境未知时给条件式建议，不默认必须上集群。

## 交付和验收

每个入围项给出“目标系统与架构 → 交付物 → 运行与托管方式 → 数据库及外部组件 → 待证项”。明确官方文档、社区实践或自行推断。要求厂商正式支持时另核对版本支持矩阵。

在同规格空机按允许的方式部署固定版本，验证重启无需人工登录即可恢复、真实应用可登录、备份能在新机器恢复，再演练一次升级回退。离线场景从首次安装开始断网，包含镜像、依赖、授权校验和数据库迁移。禁用容器时，全程不依赖容器守护进程。
