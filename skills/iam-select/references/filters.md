# 容易改变选型结论的条件

下列是 2026-12-22 项目调研快照，未做产品实测。功能和限额以目标版本、地区及套餐为准。只核对影响本次建议的部分。

## 身份源与同步

- **数清方向**。上游身份源让人登录，本地目录存人，下游应用接收令牌或账号。分别数登录提供方、独立同步任务、下游应用和管理席位。一个人接两种登录方式未必需要两个同步任务。支持 SAML 登录不能推出支持任意方向的 SAML，也不能推断能同步账号。
- **数清入口**。PC 扫码、办公软件内 H5 静默登录、独立 App、个人微信和企业微信分别验收。网页登录成功不能证明工作台免登。通用 OAuth 配置遇到特殊请求头、多次换票或非标准用户接口需验证适配。区分自建应用与多企业第三方应用。
- **数清账号**。首次登录建号、预建全员、读取部门、向下游开通、双向更新是不同任务。先选权威员工 ID 和身份绑定依据，测试重名、缺邮箱、跨法人、转岗和返聘。不能仅凭相同邮箱自动合并。同步任务删人需区分真实离职和上游临时少返回数据。
- **检查网络**。自部署、数据不出境、完全离线、只允许白名单出网是四种条件。完全隔离且无任何中继又要求实时从公网平台取身份时，先指出冲突。内网网站仍可能允许服务端访问授权接口。分别确认客户端、服务端、回调、授权校验和短信邮件链路。
- **验收停权**。从权威源标记离职开始计时，测同步延迟、阻止新登录、已登录网页、业务本地会话、旧访问令牌、刷新令牌、下游账号。真实停止访问时间由最后失效的路径决定。用户要求 N 分钟时，逐条验证到第 N 分钟是否全部拒绝，不能仅凭同步周期承诺达标。

## 五款自托管平台的常见分界

以下是初筛线索。别因产品出现在本表就把它当作已部署产品。主仓库开源不代表所有子目录、企业模块和插件都免费。

| 产品及快照版本 | 重点核实的限制 | 实施代价 |
|---|---|---|
| [Casdoor 4.38.0](https://github.com/casdoor/casdoor/tree/v4.38.0) | [自托管套餐](https://www.casdoor.com/pricing/self-hosted)列明免费 1 个用户同步器，多同步器、向下游 SCIM 推送等另收费。[钉钉、企微、飞书登录](https://casdoor.ai/blog/dingtalk-wecom-lark-login/)与[同步器](https://casdoor.ai/docs/syncer/overview/)分别核实，注意[企微 API 权限](https://casdoor.ai/docs/syncer/WeCom/) | Go，配置优先，改核心要维护分支。核对 ee 边界、数据库和多副本任务。若明确要求免费原生双源同步，不能把外加自研同步服务算作满足 |
| [Logto 1.47.0](https://github.com/logto-io/logto/tree/v1.47.0) | [自托管套餐](https://logto.io/pricing/self-hosted)的免费额度为 3 个下游 SAML 应用，去品牌、控制台协作者、IdP 发起 SSO 等需核对付费版。此上限不能用于推断上游企业 IdP 数。[钉钉 Web](https://docs.logto.io/integrations/dingtalk-web)、[企微](https://docs.logto.io/integrations/wecom)与[飞书](https://github.com/logto-io/logto/tree/v1.47.0/packages/connectors/connector-feishu-web)是登录线索 | Node / TypeScript、PostgreSQL，核实连接器打包、UI 定制方式和离线许可 |
| [authentik 2026.11.1](https://github.com/goauthentik/authentik/tree/version/2026.11.1) | [普通 OAuth Source](https://docs.goauthentik.io/users-sources/sources/protocols/oauth/) 与[企业版](https://docs.goauthentik.io/enterprise/enterprise-features/)专用 Source stage、计划离职及部分出站同步不同。代理前置只解决入口时仍需核实业务账号 | 流程、Python 表达式、Blueprints。计入 Server、Worker、PostgreSQL 和 Outpost，验证后端直连限制 |
| [ZITADEL 4.22.1](https://github.com/zitadel/zitadel/tree/v4.22.1) | [上游 LDAP](https://zitadel.com/docs/guides/integrate/identity-providers/ldap)与全量同步分开。组织、项目委托、审计和外部动作逐项验证。不要套用云版额度，[主仓库 AGPL 有目录例外](https://github.com/zitadel/zitadel/blob/v4.22.1/LICENSING.md) | Go、PostgreSQL、独立登录前端和外部动作。核实主密钥恢复、路由和投影延迟 |
| [Keycloak 26.8.4](https://github.com/keycloak/keycloak/tree/26.8.4) | [社区版](https://www.keycloak.org/docs/latest/server_admin/)可评估 OIDC/SAML、LDAP/AD、身份代理和流程。国内办公源要区分内置、第三方 SPI 和外部代理。商业支持另算 | Java、[SPI](https://www.keycloak.org/docs/latest/server_development/index.html)、主题、集群与数据库。升级验证扩展。仅在已用时盘点 Realm、客户端、角色和账号映射 |

## 成本与交付

- 不用镜像启动下限、单进程内存、宿主机建议和生产集群配置互相排名。比较同一硬件、相同密码策略和负载下整套系统的空闲/峰值内存、CPU、登录 P95、同步时延和恢复时间。官方口径可查 [Keycloak](https://www.keycloak.org/high-availability/concepts-memory-and-cpu-sizing)、[authentik](https://docs.goauthentik.io/install-config/install/docker-compose/)、[ZITADEL](https://zitadel.com/docs/self-hosting/manage/production)、[Logto](https://docs.logto.io/logto-oss/get-started-with-oss)、[Casdoor](https://casdoor.ai/docs/basic/try-with-docker/)。
- 有明确预算时分别计算授权、MAU 或席位、企业连接、消息、基础设施、定制、值班和迁移成本。复用已有订阅时看新增成本。无报价时列变量，不能填零。只允许免费、只允许开源、允许商业自托管含义不同。
- 已有系统要替换时，优先验证业务账号映射、跨租户隔离、MFA 重绑、旧会话及回切。B2B 可测同一人在甲公司是管理员而在乙公司只读，切换后乙公司写请求必须被拒绝。
