# IAM 市场地图

[返回首页](README.md) · [进入评分](evaluation.md)

范围包括通用身份提供方（IdP）、员工身份、客户身份（CIAM）和相邻工具。收录依据是产品定位与 Keycloak 场景的相关性及公开资料可查性。没有统一可比的装机量数据，清单不保证覆盖所有地区或垂直行业。下表的验证项是待测问题，不能据此认定某版本已支持某功能。

## 1. 优先验证的自部署平台

| 项目与部署资料 | 适合优先研究的场景 | 部署和版本注意事项 | 第一项验证 |
|---|---|---|---|
| [Keycloak](https://www.keycloak.org/documentation) | 现有系统基线，企业联合登录和应用认证 | [Apache-2.0](https://github.com/keycloak/keycloak)，盘点数据库、缓存、扩展和主题 | 在隔离环境重建当前版本，测恢复时间 |
| [authentik](https://docs.goauthentik.io/install-config/install/docker-compose/) | 员工 SSO、代理保护旧应用、可配置认证流程 | PostgreSQL、服务进程与按需部署的 Outpost，核对[企业版边界](https://goauthentik.io/) | 验证代理后端不可绕过，目录停权后检查既有会话 |
| [ZITADEL](https://zitadel.com/docs/self-hosting/deploy/overview) | 多组织 B2B、委托管理、API 自动化 | PostgreSQL，主仓库 [AGPL-3.0，部分目录例外](https://github.com/zitadel/zitadel)，二次开发前审查许可 | 将两个 Realm 的客户映射为不同组织，验证管理员权限边界 |
| [Logto OSS](https://docs.logto.io/logto-oss/get-started-with-oss) | 面向客户的应用、开发者接入、品牌登录 | PostgreSQL，示例 Compose 仅作体验；[主仓库 MPL-2.0](https://github.com/logto-io/logto)，核对自托管付费项 | 用目标自部署版本试组织权限、企业 SSO 和自定义域名 |
| [Casdoor](https://casdoor.org/docs/basic/server-installation/) | 中文应用生态、第三方登录、Casbin 策略 | 核对目标数据库和配置持久化；[Apache-2.0，ee 目录另行许可](https://github.com/casdoor/casdoor) | 试实际使用的身份源、同名账号绑定及角色映射 |
| [FusionAuth](https://fusionauth.io/pricing) | 可接受商业版本的客户身份系统 | 对照自托管套餐，区分免费使用和源码许可 | 核对 MFA、企业连接、支持和断网授权条件 |
| [WSO2 Identity Server](https://github.com/wso2/product-is) | 企业集成、复杂认证流程 | 分开核对源码构建、发行包更新和支持渠道 | 复现一条定制认证流，再升级一次 |
| [Janssen](https://github.com/JanssenProject/jans) / [Gluu](https://gluu.org/) | OAuth/OIDC 专项要求较多的团队 | 明确所需模块及社区项目和商业发行版差异 | 验证目标客户端、密钥轮换和模块联动升级 |
| [Red Hat build of Keycloak](https://docs.redhat.com/en/documentation/red_hat_build_of_keycloak/) | 延续 Keycloak 架构，评估商业支持 | 核对受支持的版本、运行环境与自研 SPI 范围 | 验证现有插件能否继续用，核对支持周期 |

## 2. 适合特定场景的自部署项目

| 项目 | 适用边界 |
|---|---|
| [Ory Kratos](https://github.com/ory/kratos) + [Hydra](https://github.com/ory/hydra) | Kratos 管身份和登录，Hydra 提供 OAuth/OIDC 服务。需预算登录界面、同意流程与服务集成工作 |
| [SuperTokens](https://github.com/supertokens/supertokens-core) | 应用内认证和会话，先确认已有异构应用能否统一接入 |
| [Apereo CAS](https://www.apereo.org/programs/cas) | 已有 CAS 协议应用的学校或企业，先核对存量客户端 |
| [Authelia](https://www.authelia.com/) | 以反向代理保护 Web 应用为主，验证用户自助和管理需求 |
| [Dex](https://github.com/dexidp/dex) | 将已有上游身份源接到 OIDC 客户端，需另行明确用户目录与生命周期管理 |
| [FreeIPA](https://www.freeipa.org/) | Linux 主机、目录、Kerberos，可作为上游身份源 |
| [midPoint](https://docs.evolveum.com/midpoint/introduction/) | 账号同步、审批和治理，适合补齐跨系统账号生命周期 |
| [OpenFGA](https://openfga.dev/) | 资源关系授权，例如文档共享，业务 API 仍负责执行检查 |
| [JumpServer](https://www.jumpserver.org/) | 特权运维访问与审计，可与统一登录结合 |

## 3. 国内企业方案与托管服务备查

下列按研究用途分组。部分产品另有私有化或混合交付方式，未核实本地完整运行条件前不计入自部署评分。

| 类别 | 产品官方入口 | 重点区别 |
|---|---|---|
| 国内身份平台 | [Authing](https://www.authing.cn/)、[竹云](https://www.bamboocloud.com/)、[九州云腾](https://www.idsmanager.com/)、[阿里云 IDaaS](https://www.aliyun.com/product/idaas)、[腾讯云 OneID](https://cloud.tencent.com/product/idsec) | 核对钉钉、企微、飞书的登录与通讯录同步是否分别支持，以及控制台和数据落地位置 |
| 员工与企业身份 | [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)、[Okta](https://www.okta.com/)、[Ping Identity](https://www.pingidentity.com/en.html)、[OneLogin](https://www.onelogin.com/product/pricing)、[JumpCloud](https://jumpcloud.com/)、[IBM Verify](https://www.ibm.com/products/verify)、[Google Cloud Identity](https://cloud.google.com/identity)、[Cisco Duo](https://duo.com/) | 对照企业目录、设备条件、MFA、应用连接器与账号回收 |
| 客户身份与应用登录 | [Auth0](https://auth0.com/pricing)、[Entra External ID](https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview)、[Amazon Cognito](https://aws.amazon.com/cognito/)、[Google Identity Platform](https://cloud.google.com/identity-platform)、[Firebase Authentication](https://firebase.google.com/products/auth)、[Supabase Auth](https://supabase.com/auth) | 对照注册找回、月活用户计费、机器身份、数据导出 |
| 开发者与 B2B 登录 | [Clerk](https://clerk.com/)、[WorkOS](https://workos.com/)、[Stytch](https://stytch.com/)、[Descope](https://www.descope.com/) | 对照组织管理、企业连接、SDK 依赖与自定义界面 |
| 云账号与资源访问 | [AWS IAM Identity Center](https://aws.amazon.com/iam/identity-center/)、[阿里云 RAM](https://www.aliyun.com/product/ram)、[腾讯云 CAM](https://cloud.tencent.com/product/cam)、[华为云 IAM](https://www.huaweicloud.com/product/iam.html) | 主要面向云账号或云资源权限，单独评估与现有 IdP 的联合登录 |
| 治理、特权与授权 | [SailPoint](https://www.sailpoint.com/)、[Saviynt](https://www.saviynt.com/)、[BeyondTrust](https://www.beyondtrust.com/)、[Permit.io](https://www.permit.io/) | 分别按身份治理、特权访问或细粒度授权需求选用 |

## 4. 维护方式

每次进入实测前固定发行版本、镜像摘要、许可文件和部署文档版本。产品主页用于发现候选，不能替代版本特性表。记录社区版、企业版、云版的差异，尤其关注审计保留、组织数、SCIM、HA、企业 SSO 和离线许可。
