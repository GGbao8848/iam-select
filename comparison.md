# Keycloak、authentik、ZITADEL、Logto、Casdoor 自部署横向对比

[项目首页](README.md) · [通用评分表](evaluation.md) · [迁移预案](migration.md)  
核对日期 2026-12-22。适用于已有 Keycloak、希望优先使用免费自部署版的团队。下文将厂商公开限制、源码中可见的实现、工程判断和待实测项目分开。没有访问现网，也没有实际部署或压测。

## 1. 选型结论

**如果需求只是增加钉钉、企业微信、飞书登录，先保留现有 Keycloak。** 先拿一个测试应用验证第三方插件或独立身份代理。若企业还要求部门同步、人员离职自动停权、减少自研连接器，再用 Casdoor 做对照。面向客户的新应用可加测 Logto。

| 实际需求 | 先验证 | 改变选择的条件 |
|---|---|---|
| 已有大量 Keycloak 客户端、Realm 角色或自定义 SPI | Keycloak 加适配层 | 插件升级经常中断、维护成本超过更换平台的三年差额 |
| 企微或钉钉是唯一主通讯录，另有多个登录入口 | Casdoor | 免费版只有 1 个用户同步器。可以有多个登录入口，仍须确认同步与登录能关联同一人 |
| 钉钉和企微两套通讯录都要长期同步 | 现有 Keycloak 加统一目录或同步服务 | Casdoor 内置多个同步器要付费。若已有 HR 主数据，可只同步 HR，将两个平台仅用作登录入口 |
| 员工使用 AD、NAS、内网工具、无 OIDC 的旧 Web | authentik 与 Keycloak 对照 | 代理接入是否减少改造量，后端能否限制为仅允许代理访问 |
| B2B 客户自管成员、跨公司授权、企业自带 IdP | ZITADEL 与 Keycloak 对照 | 若国内办公平台直连是硬条件，额外适配成本需先估算 |
| 新建 Web / 移动应用，前端团队主导，国内社交登录较多 | Logto 与 Casdoor 对照 | 若必须免费去品牌、多个管理协作者、由 IdP 发起 SSO 或接入第 4 个 SAML 应用，先排查 Logto 版本限制 |

**版本口径**。用 GitHub Release 标签核对连接器文件，版本不代表现网版本。功能和授权页会独立更新，采购或上线前须以目标镜像的无许可证实测为准。

| [Keycloak 26.8.4](https://github.com/keycloak/keycloak/tree/26.8.4) | [authentik 2026.11.1](https://github.com/goauthentik/authentik/tree/version/2026.11.1) | [ZITADEL 4.22.1](https://github.com/zitadel/zitadel/tree/v4.22.1) | [Logto 1.47.0](https://github.com/logto-io/logto/tree/v1.47.0) | [Casdoor 4.38.0](https://github.com/casdoor/casdoor/tree/v4.38.0) |
|---|---|---|---|---|
| Java / Quarkus | Python / Django，Go Outpost | Go，独立登录前端 | Node.js / TypeScript | Go，Web 前端 |
| 现有系统基线 | 内部应用和代理 | 多组织委托管理 | 产品内身份体验 | 国内身份源与目录接入 |

## 2. 免费版能用到哪里

以下只比较官方自托管版本。用户数、应用数、连接器数、同步器数和管理员席位分别核算。未查到明确上限的项目不推断为无限制。

| 项目 | 免费版可优先使用 | 明确限制与成本 | 影响 |
|---|---|---|---|
| [Keycloak](https://www.keycloak.org/docs/latest/server_admin/) | OIDC、SAML、LDAP/AD 联邦、身份代理、组织、角色与组、可配置认证流、OTP、WebAuthn、管理与用户事件 | 上游社区发行版未见按用户或应用解锁核心功能的分档。Red Hat 支持和第三方扩展另算 | 免费能力完整，团队承担补丁、兼容性、审计外送、国内连接器及支持成本 |
| [authentik](https://docs.goauthentik.io/enterprise/enterprise-features/) | 常规 OAuth/OIDC、SAML、LDAP、代理、流程、策略、属性映射和 MFA | 企业版列有流程内专用 Source stage、计划离职、访问申请、Entra / Google Workspace 出站同步、SCIM 的 OAuth 认证、WS-Fed 等 | 普通外部登录可先测免费 Source。切勿将专用流程阶段、出站同步与普通登录混为一项 |
| [ZITADEL](https://help.zitadel.com/choosing-the-right-zitadel-offering-a-guide-to-our-plans-and-models) | 自托管核心身份管理、组织、项目授权、OIDC、SAML、外部 IdP、MFA | 官方说明社区版没有官方支持且部分企业能力有差异，未找到完整逐项自托管限额表。商业许可和支持另计 | 若依赖特定审计期限、外部动作、委托管理边界或离线支持，逐项验证。不要套用云版月活额度 |
| [Logto](https://logto.io/pricing/self-hosted) | 不限用户和应用总数，自助 MFA、自有 SMTP、社交连接器。下游 SAML 应用有单独额度 | OSS 最多 **3 个 SAML 应用**。控制台协作者邀请、强制控制台成员 MFA 策略、上传整套登录 UI、去品牌、IdP 发起 SSO 属付费项。LTS 渠道属于企业版 | 3 个指使用 Logto 进行 SAML 认证的业务应用。勿推断为只能接 3 个外部登录源。付费功能断联 30 天后暂停，隔离网需注意 |
| [Casdoor](https://www.casdoor.com/pricing/self-hosted) | OIDC、OAuth、SAML、CAS、LDAP、RADIUS、SCIM 基础能力、MFA、Passkey、组织与 RBAC、多种 IdP、**1 个用户同步器** | 多同步器、向应用推送 SCIM、内置 ABAC、推送 MFA、签名密钥轮换及到期提醒等列在 Commercial。防篡改审计、职责分离、委派管理、硬件安全模块等列在 Enterprise | 先建两个登录源，再分别尝试建第二个同步器和向下游推送账号。不要用登录按钮数量估算免费能力 |

### 源码授权及维护边界

| 产品 | 授权依据 | 二次开发前应检查 |
|---|---|---|
| Keycloak | [Apache-2.0](https://github.com/keycloak/keycloak/blob/26.8.4/LICENSE.txt) | 另查主题、SDK、第三方 SPI 的授权与维护者 |
| authentik | [核心 MIT，分目录授权](https://github.com/goauthentik/authentik/blob/main/LICENSE) | enterprise 目录单独授权，镜像中带有代码不代表已获免费使用权 |
| ZITADEL | [AGPL-3.0 和目录例外](https://github.com/zitadel/zitadel/blob/v4.22.1/LICENSING.md) | 若改动服务端并通过网络提供服务，先审查对应源码提供义务、目录例外及商业许可选项 |
| Logto | [主仓库 MPL-2.0](https://github.com/logto-io/logto/tree/v1.47.0) | 对外分发修改版时单独核对受覆盖文件、连接器及商业模块 |
| Casdoor | [核心 Apache-2.0，ee 另行授权](https://github.com/casdoor/casdoor/tree/v4.38.0) | 查看 ee 和 web/src/ee 边界。Casbin 支持某种授权模型不代表 Casdoor 免费控制台已开放该能力 |

## 3. 钉钉、企业微信、飞书及其他登录源

**登录**只确认当前用户是谁。**首次登录建号（JIT）**只处理来过的人。**通讯录同步**需要独立读取员工和部门。**离职回收**还要禁用账号、终止会话、处理有效令牌并回收下游账号。四项应分别验收。

| 来源与方式 | Keycloak | authentik | ZITADEL | Logto | Casdoor |
|---|---|---|---|---|---|
| 钉钉网页授权 | 社区 SPI 或代理 | 通用 OAuth 试配，必要时代理 | 通用 OAuth 试配，必要时代理 | [官方桌面 Web 连接器](https://docs.logto.io/integrations/dingtalk-web) | [内置登录提供方](https://github.com/casdoor/casdoor/blob/v4.38.0/idp/dingtalk.go) |
| 钉钉工作台 H5 免登 | 定制或代理 | 定制或代理 | 定制或代理 | Web 连接器不能证明端内免登 | 现有网页登录不能证明工作台免登 |
| 企业微信 PC 扫码 | 社区 SPI 或代理 | 优先代理 | 优先代理 | [有外部浏览器分支](https://github.com/logto-io/logto/blob/v1.47.0/packages/connectors/connector-wecom/src/index.ts)，实测二维码 | 内置 Normal，可测扫码或桌面快捷登录 |
| 企业微信内置浏览器 | 社区 SPI 或代理 | 优先代理 | 优先代理 | 根据 wxwork 判断授权入口，需验证是否有确认提示 | [Internal + Silent](https://casdoor.ai/docs/provider/oauth/weCom/) 可测静默授权，第三方应用另配 |
| 飞书 / Lark | 插件或代理 | 通用 OAuth 试配 | 通用 OAuth 试配 | [飞书 Web 连接器](https://github.com/logto-io/logto/tree/v1.47.0/packages/connectors/connector-feishu-web) | [Lark 提供方](https://github.com/casdoor/casdoor/blob/v4.38.0/idp/lark.go)，区分国内和国际端点 |
| 三个平台的通讯录 | 另接目录或同步任务 | 另接 LDAP / 同步任务 | 另接目录或管理 API | 另接管理 API 或同步服务 | [三类同步器均有](https://casdoor.ai/docs/syncer/overview/)，免费仅 1 个 |
| 个人微信、公众号 | 单独适配 | 单独适配 | 单独适配 | 选对应微信连接器，按端核验 | 网站扫码和公众号网页授权分开配置 |
| Entra ID、Google、GitHub、企业自有 IdP | 预置或 OIDC / SAML 代理 | OAuth / SAML Source | OIDC、OAuth、SAML 身份代理 | 社交连接器或企业 SSO，按发起方向核对版本 | 预置提供方或标准协议 |
| AD / LDAP | 用户联邦、组映射、可测 Kerberos | LDAP Source 导入、同步，可用 Outpost 对外提供 LDAP | [LDAP 作为上游 IdP](https://zitadel.com/docs/guides/integrate/identity-providers/ldap)，另验全量同步 | 优先经 AD FS、Entra 或 Keycloak 转 OIDC / SAML，未确认原生目录联邦 | LDAP / AD 同步和对外 LDAP 服务分开测试，留意同步器配额 |

“代理”指单独的身份服务接收平台授权，再向主 IAM 提供标准 OIDC 或 SAML。对前三个平台，所查发行标签未找到三家国内办公平台对应的专用连接器文件，不代表不存在社区项目或其他配置路径。通用 OAuth 需逐项验证令牌请求、用户资料接口、请求头及用户标识映射。

- **Keycloak** 可参考[社区中国服务扩展](https://github.com/wenerme/keycloak-services-cn)和[官方扩展目录](https://www.keycloak.org/extensions)。仅作调研线索，先核对版本、近期维护、构建来源和依赖，再决定是否装进 IAM 进程。
- **authentik / ZITADEL** 参阅 [OAuth Source](https://docs.goauthentik.io/users-sources/sources/protocols/oauth/) 与[身份代理](https://zitadel.com/docs/concepts/features/identity-brokering)。遇到需先取企业令牌、再用授权码换员工资料的流程，先做最小验证。
- **Logto** 参考[企微配置](https://docs.logto.io/integrations/wecom)和[连接器管理](https://docs.logto.io/logto-oss/using-cli/manage-connectors)。确认目标镜像已安装连接器、升级后依然存在。首次建号时实测邮箱和手机号缺失的行为。
- **Casdoor** 的[官方登录对照](https://casdoor.ai/blog/dingtalk-wecom-lark-login/)区分扫码、静默授权及标识字段。[企微同步文档](https://casdoor.ai/docs/syncer/WeCom/)提示较新的自建应用可能无权调用旧部门和用户列表接口。[钉钉同步](https://casdoor.ai/docs/syncer/DingTalk/)也要单独授予通讯录范围。先测权限和实际返回字段，再排同步工期。


## 4. 资源占用与容量规划

下表是官方公开的不同口径，**不能据此做内存从低到高的排名**。尤其不能用 Casdoor 的镜像运行下限与 Logto 的整机建议相除。尚无这五款在同一环境的实测 RSS、CPU、吞吐量或延迟。

| 产品 | 官方参考值 | 包含范围与容易低估的部分 |
|---|---|---|
| [Keycloak 容量指南](https://www.keycloak.org/high-availability/concepts-memory-and-cpu-sizing) | 每 Pod 基础内存约 1,250 MB，包含 Realm 数据和 1 万个缓存会话。官方测试中每 15 次密码登录/秒约需 1 vCPU，每 120 次刷新/秒约需 1 vCPU | 与密码散列、硬件及会话模型有关。另计数据库、故障余量、JVM 非堆内存和自定义 SPI。扫码登录不可直接套密码登录公式 |
| [authentik Compose](https://docs.goauthentik.io/install-config/install/docker-compose/) | 宿主机至少 2 核、2 GB RAM | Compose 安装门槛。分别采集 Server、Worker、PostgreSQL 及额外 Outpost，观察目录全量同步时的峰值 |
| [ZITADEL 生产参考](https://zitadel.com/docs/self-hosting/manage/production) | 服务自身约 512 MB，可低于 1 核运行。官方最小高可用示例为 3 节点，每节点 4 核、16 GB，去掉部分辅助服务约 8 GB/节点 | 两组数字覆盖范围不同。单独测 Login、数据库、事件积累、投影更新和密码计算突发 |
| [Logto OSS](https://docs.logto.io/logto-oss/get-started-with-oss) | 本地托管最低建议 2 vCPU、8 GiB 内存、256 GiB 磁盘 | 整机建议，不能推断 Node 进程常驻 8 GiB 或初始数据库占 256 GiB。官方体验 Compose 不建议直接生产使用 |
| [Casdoor Docker](https://casdoor.ai/docs/basic/try-with-docker/) | 预构建镜像运行至少 100 MB RAM，自行构建至少 2 GB | 是启动与构建门槛。生产还要测数据库、并发认证、同步任务、审计记录和峰值，不宜按 100 MB 设置生产上限 |

### 可复现实测方案

建议先测现网同版本 Keycloak，再逐一替换测试环境中的 IAM。以下规模是建议的试验起点，不是业务需求或厂商最低配置。

1. 统一节点类型和 CPU 架构，每次只运行一套。应用侧先给 4 vCPU、8 GiB，同规格独立 PostgreSQL，统一 TLS、反向代理和日志策略。记录每项的实际配额，数据库和适配服务占用也计入总成本。
2. 使用 1 万个合成用户、100 个组、10 个应用。预热 10 分钟，空闲 15 分钟。分别测密码登录、OIDC 上游回调、令牌刷新、机器令牌。每档 5、10、20 请求/秒，持续 10 分钟，重复 3 次。记录密码算法和参数，禁止为跑分降低认证强度。
3. 外部登录使用同一个模拟 IdP 做负载测试，真实钉钉和企微仅用测试企业低频验证端到端。分别计量 IAM 处理时间和人工扫码耗时。
4. 同时触发目录同步和登录，记录任务积压、接口 P95 / P99、失败率、总 CPU 核数、容器工作集、进程 RSS、数据库 IOPS 与连接峰值。统计单次升级停机、重启到可登录时间、备份恢复耗时。
5. 以满足同一延迟和错误率目标的最小稳定配置作比较。单节点通过后再做双副本故障测试。需要代理或同步服务的方案必须把这些服务也纳入故障范围。

| 待填实测 | 空闲 / 峰值工作集 MiB | CPU 峰值核数 | 密码登录 P95 ms | 刷新 P95 ms | 失败率 | 数据库日增量 | 恢复分钟 |
|---|---|---|---|---|---|---|---|
| Keycloak | — | — | — | — | — | — | — |
| authentik | — | — | — | — | — | — | — |
| ZITADEL | — | — | — | — | — | — | — |
| Logto | — | — | — | — | — | — | — |
| Casdoor | — | — | — | — | — | — | — |

### 平台和安装方式初筛

参见[五款产品的 Windows、Linux、原生安装与容器支持矩阵](skills/iam-select/references/deployment.md)。只允许 Windows Server 原生安装时先验证 Keycloak 和 Casdoor。Linux 禁容器时也可验证 Logto 的 Node.js 路径。允许 Linux 容器时五款都有容器部署资料，仍需核对目标镜像架构、数据库及生产支持范围。

### 主数据库能否复用

[数据库兼容与实例复用矩阵](skills/iam-select/references/database.md)列出五款产品的主库要求。只允许 SQL Server 或 MySQL 时先验证 Keycloak、Casdoor。authentik、ZITADEL 4、Logto 需有可用 PostgreSQL，已有合规实例时可评估独立建库。

## 5. 部署和长期运维难度

难度为工程判断，假设团队已能维护 Keycloak、Docker、反向代理和 PostgreSQL。低表示基础服务即可完成试用，中表示需要管理多个进程、初始化任务或插件，中高表示还涉及跨服务状态、路由或复杂升级验证。高可用均需单独设计数据库容灾。

| 产品 | 试用 / 生产难度 | 典型组成 | 日常运维和升级时优先检查 |
|---|---|---|---|
| [Keycloak](https://www.keycloak.org/high-availability/introduction) | 低 / 中，重度 SPI 时中高 | Keycloak、关系库、入口代理，多副本涉及缓存和集群发现 | 固定镜像并预构建插件，检查主机名、代理头、集群成员、数据库迁移。滚动更新前确认版本组合兼容，不能用旧镜像直接回退已升级的库 |
| [authentik](https://docs.goauthentik.io/install-config/install/docker-compose/) | 低 / 中 | Server、Worker、PostgreSQL，按应用增加 Outpost | 监控后台任务、同步延迟和 Outpost 版本。检查自动管理容器所需的 Docker socket 权限。备份密钥、数据库及媒体文件，用目标版本 Compose 核对依赖 |
| [ZITADEL](https://zitadel.com/docs/self-hosting/deploy/overview) | 中 / 中高 | API、Login、PostgreSQL、初始化与 Setup 任务、入口代理 | 保管主密钥，验证外部域名、登录路由、HTTP/2 与 gRPC 转发。监控事件投影延迟和数据库增长。恢复后核查组织、登录前端和机器身份 |
| [Logto](https://docs.logto.io/logto-oss/deployment-and-configuration) | 低 / 中 | Node 服务、管理控制台入口、PostgreSQL、连接器 | 分开保护登录和控制台入口。升级验证数据库变更、连接器依赖、回调地址、对象存储和邮件。多副本使用同一发行物 |
| [Casdoor](https://casdoor.ai/docs/basic/server-installation/) | 低 / 中 | 预构建服务、配置文件、关系库，按需增加存储或共享状态组件 | 更换初始管理凭据和测试证书。核对外部 URL、持久化文件、数据库变更。多副本验证扫码状态、登录会话、定时同步是否重复执行 |

**现实中最费时间的通常是恢复验证和版本追踪。** 每次升级保存镜像摘要、配置差异、插件清单和回退点。恢复演练需从空环境还原数据库、密钥、证书、主题与外部连接器。验收应走完登录、登出、令牌续期、目录同步及审计检索，不能止于健康检查。

## 6. 二次开发和升级代价

| 产品 | 无需修改核心的路径 | 较深定制 | 成本判断与边界 |
|---|---|---|---|
| [Keycloak 开发指南](https://www.keycloak.org/docs/latest/server_development/index.html) | Flow、Mapper、主题、Admin REST、身份代理 | Java SPI 开发 Authenticator、Identity Provider、User Storage、事件监听，FreeMarker 主题 | 适合已有 Java 团队和复杂用户库。进程内扩展能深度参与认证，升级要重编译和回归，尤其避免依赖内部私有接口 |
| [authentik Blueprints](https://docs.goauthentik.io/customize/blueprints) | Flow、Stage、Policy、属性映射、Blueprints、API | Python 表达式处理映射与策略，深度协议适配可放在独立服务 | 配置企业登录流程成本较低。复杂表达式要纳入代码评审和自动化测试，确认所选 Stage 免费可用 |
| [ZITADEL Actions V2](https://zitadel.com/docs/concepts/features/actions_v2) | 组织、项目、授权、管理 API、外部动作 | 外部 HTTP 服务、定制登录前端，必要时改 Go 核心 | 外部服务便于独立发布。验证扩展触发时机、免费版开放范围、超时和失败策略。改核心另查 AGPL |
| [Logto 自定义连接器](https://docs.logto.io/logto-oss/develop-your-connector) | SDK、管理 API、Webhooks、内置体验配置 | TypeScript 编写社交、短信、邮件连接器，随镜像打包 | 前端和 Node 团队较易上手。接身份源与替换整套登录 UI 是两项不同能力，后者的官方上传方式需付费 |
| [Casdoor 源码](https://github.com/casdoor/casdoor/tree/v4.38.0) | Provider、Syncer、SDK、API、Webhook、内置角色策略 | 参考 [Go 身份源](https://github.com/casdoor/casdoor/tree/v4.38.0/idp)和[同步实现](https://github.com/casdoor/casdoor/tree/v4.38.0/object)，修改前端或服务端 | 现成国内源可减少开发。新增非标准协议前先确认是否需维护分支，检查 EE 边界，升级时复测登录、用户匹配与同步 |

**建议用同一项开发任务估时**。为已有应用增加企微登录，将员工号、部门和应用角色映射为令牌声明。缺失员工号时进入人工绑定，禁止自动赋权。记录实现人天、修改核心文件数、外部服务数、测试覆盖、版本升级后修复人天。对团队而言，这些数据比单看开发语言更有价值。

## 7. 真实业务验收清单

| 场景 | 测试动作 | 合格依据 |
|---|---|---|
| 一人多入口 | 员工先用本地账号登录，再从钉钉和企微进入，同步任务次日重跑 | 始终对应同一个业务用户 ID，订单、审批和角色不重复。用已认证绑定或权威员工标识，不能仅以相同邮箱合并 |
| 多企业与外包 | 同一手机号分别作为甲公司员工及乙公司访客，切换企业 | 按平台、企业、应用及其标识作用域关联身份。甲的管理员权限不能带到乙，访客有到期时间 |
| 首次登录与字段缺失 | 不授权手机号、邮箱或部门，测试新加入员工和未入库访客 | 允许的用户可补资料，未知用户默认无权，失败可追踪。不得用占位邮箱自动合并 |
| 跨端体验 | PC 扫码、钉钉工作台、企微内置浏览器、手机系统浏览器、移动 App 分别进入同一深层链接 | 回到原业务页，不循环跳转。扫码过期、用户取消、切换账号和应用内返回均能恢复 |
| 转岗、兼岗与部门改名 | 调岗、撤销兼职、部门重命名、删除再重建，模拟同步中断 | 权限跟随稳定部门 ID 而非名称。撤销旧角色，失败重试不重复建号，空响应不能触发全员删除 |
| 离职与返聘 | 员工在多个设备在线时停权，分别测试业务本地会话、旧 JWT、刷新令牌、离线令牌与下游账号 | 记录各自最后可用时间。满足业务约定的回收时限，返聘不自动恢复历史高权 |
| 上游故障与内网 | 阻断办公平台出口、模拟限流及密钥到期，再重启 IAM | 其他登录方式不受牵连。仅允许受控应急管理员走独立强认证路径并审计。完全隔离网络需另设本地身份源 |
| 运维与审计 | 两名管理员分别操作应用、密钥、账号绑定与授权 | 能追溯谁在何时做了什么，权限可分离，无共享管理员密码。日志不含令牌或明文密钥 |
| 传统应用与自动任务 | 验证 SAML NameID、签名证书切换、代理保护的旧 Web、定时任务机器令牌 | 应用正确识别原用户，旧系统不能绕过认证入口，服务账号轮换后任务照常运行 |
| 配置和隐性费用 | 核对回调域名、可信 IP、证书、消息签名、邮件投递、平台应用可见范围、跨境访问和离线镜像 | 列出每个系统负责人、网络依赖、续期日期和月度费用。自部署 IAM 仍可能依赖外部服务 |

## 8. 推荐的第一轮验证顺序

1. **保留 Keycloak 基线**。盘点最难迁移的客户端和真实版本。新建隔离测试 Realm，加一个真实业务的测试副本，保留原业务用户 ID、角色声明和回调契约。
2. **比较两条低改造路径**。一条用 Keycloak 插件或独立代理接企微、钉钉。另一条用 Casdoor 做上游，通过 OIDC 接到 Keycloak。两条都测试首次绑定、离职、上游断网、升级和退出。双平台方案要另算两套会话、监控及值班成本。
3. **验证免费边界**。在未装商业授权的干净环境，给 Casdoor 配主通讯录，再尝试增加第二个同步器。若使用 [Keycloak Syncer](https://casdoor.ai/docs/syncer/Keycloak/)，仅用隔离测试库副本，核实迁移期间是否占用唯一名额。Logto 测第 4 个 SAML 应用和第二名控制台管理员。authentik 测普通 Source 和指定流程阶段区别。ZITADEL 测跨组织委托、外部动作和离线启动。
4. **按场景增补候选**。旧系统代理优先试 authentik，多组织客户优先试 ZITADEL，新产品社交登录优先试 Logto。没有对应需求时可暂缓全量部署。
5. **决定是否替换**。只有硬条件通过、回切演练成功、三年收益足以覆盖迁移与新增运维成本，才进入替换阶段。对比时保留“只新增一个连接器，继续使用 Keycloak”这一项。

记录结果时使用[评分表](evaluation.md)，执行切换前复核[迁移预案](migration.md)。
