# 从业务问题找候选

以下是检索起点，顺序不表示排名。按需求选择相关行，允许增加表外产品。明确是新建时不加迁移成本。已知现有产品时先看能否复用现有权益和身份源。只知道“我们有 AD”时，不假设已购买 Entra 许可或实现了应用单点登录。

| 用户真正要解决的事 | 适合比较的路径 | 最能改变选择的事实 |
|---|---|---|
| 员工登录办公软件、内网和老系统 | 标准 OIDC/SAML 与目录联邦看 [Keycloak](https://www.keycloak.org/documentation)、[authentik](https://docs.goauthentik.io/)；反代保护少量网页看 [Authelia](https://www.authelia.com/)。已有 CAS 客户端可看 [Apereo CAS](https://www.apereo.org/programs/cas) | 旧系统能接协议、信任代理请求头，还是只能填表单？拦住未登录访问是否足够，还是必须在应用内识别个人？ |
| 钉钉、企业微信、飞书登录或组织同步 | 有内置连接器的 [Casdoor](https://casdoor.ai/blog/dingtalk-wecom-lark-login/)、[Logto](https://docs.logto.io/integrations)，现有 IdP 可加适配。希望本地交付服务时也看 [Authing](https://www.authing.cn/)、[竹云](https://www.bamboocloud.com/)、[阿里云 IDaaS](https://www.aliyun.com/product/idaas) | 只需登录、工作台免登、一个权威通讯录，还是多个目录双向同步？按 filters.md 分别判断 |
| 办公 SaaS 为主，运维人手有限 | 已购微软体系先核 [Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)，Google 体系看 [Cloud Identity](https://cloud.google.com/identity)，异构应用可比较 [Okta](https://www.okta.com/) 或其他地区可用的 IDaaS | 已购席位及具体版本，存量应用连接器、数据驻留、访问地和本地目录代理要求 |
| B2B 产品让各客户自行管理成员、接客户自己的 IdP | [ZITADEL](https://zitadel.com/docs/)、[Keycloak](https://www.keycloak.org/docs/latest/server_admin/) 或 [Logto](https://docs.logto.io/)；可托管时看 [WorkOS](https://workos.com/) | 同一账号是否跨企业、独立签发方、客户自带 SSO、委托管理和 SCIM、按企业连接计费。组织分组能否满足所需隔离级别？ |
| C 端网站或 App 注册、找回、社交登录 | [Logto](https://docs.logto.io/)、[Casdoor](https://casdoor.ai/)、[FusionAuth](https://fusionauth.io/)；托管看 [Auth0](https://auth0.com/)、[Cognito](https://aws.amazon.com/cognito/) 或 [Clerk](https://clerk.com/) | 客户端类型、峰值注册、账号合并、域名和品牌、短信成本、月活增长与数据导出 |
| 自建登录体验或只需给现有上游加协议 | 需要掌控页面和交互，可看 [Ory Kratos](https://github.com/ory/kratos) 加 [Hydra](https://github.com/ory/hydra)；有目录、只需输出 OIDC 可看 [Dex](https://github.com/dexidp/dex) | 哪部分由团队维护？UI、同意、用户管理、升级是否有人负责？ |
| HR 入转离、权限申请审批、账号定期复核 | 在现有登录体系外评估身份治理工具 [midPoint](https://docs.evolveum.com/midpoint/introduction/)、[SailPoint](https://www.sailpoint.com/) 等 | 谁是权威源？各下游是否有开通和禁用接口，能否对账、重试和留痕？ |
| 文件、订单、项目的逐条共享或跨组织权限 | 关系授权看 [OpenFGA](https://openfga.dev/)；角色或属性策略可比较 [Casbin](https://casbin.org/) 等策略库 | 业务 API 由谁执行检查？撤销共享后旧链接和缓存是否仍放行？ |
| 运维人员 SSH/RDP 访问、凭据托管与会话审计 | [JumpServer](https://www.jumpserver.org/)、[BeyondTrust](https://www.beyondtrust.com/) 等特权访问产品，与登录平台组合 | 是否需要代填、轮换、录像、审批或命令审计？核对目标版本 |
| Linux 主机目录、云资源访问 | 主机目录与 Kerberos 看 [FreeIPA](https://www.freeipa.org/)；云账号授权先看对应云的 [AWS IAM Identity Center](https://aws.amazon.com/iam/identity-center/)、[RAM](https://www.aliyun.com/product/ram)、[CAM](https://cloud.tencent.com/product/cam) | 要控制云资源、主机还是业务应用？分别判断身份联合与资源授权 |

## 信息少时如何缩小范围

- “要统一登录”可先区分员工进 OA、消费者注册、客户企业接入 SaaS。若仍有歧义，给两条条件式建议，再问最难接入的一个应用具体支持什么。
- “新公司”仅表示上下文改变。新公司可能已有很多老系统。“新项目”也可能必须复用集团 IdP。确认影响选型的那一处即可。
- 多项诉求并存时，先找最小可行组合。例如身份源 → 登录平台 → OA/ERP，另由 HR → 同步服务 → 下游账号。注明谁持有账号、谁能终止已有访问。只缺其中一环时优先补该环。
