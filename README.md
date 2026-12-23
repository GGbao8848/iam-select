# IAM Select · 身份与访问管理选型助手

用一句话描述公司的登录、账号管理或权限需求，让 Codex 帮你缩小产品范围，找出**最值得先验证的一件事**。

[安装 Skill](#安装-skill) · [使用方法](#使用方法) · [选型案例](#选型案例) · [下载技能包](https://github.com/GGbao8848/iam-select/raw/refs/heads/main/dist/iam-select.zip)

> **试着问**  
> 我们有 800 名员工，要用企微和钉钉登录 ERP。员工资料只从企微同步，预算不含商业许可。该先试哪个？
>
> **一份有用的初筛结论**  
> 先验证 Casdoor 社区版。这里有两个登录入口，但只有一个通讯录同步任务。用同一员工从两个入口分别登录，再跑一次企微同步，检查 ERP 是否始终对应同一个业务账号。如果钉钉也要独立同步全员，就要重新核对[免费版同步器额度](https://www.casdoor.com/pricing/self-hosted)。

适用于新建、利旧、替换和采购比选。无需预先选定产品，也不默认公司已有 Keycloak。可比较自部署、商业授权和托管服务，也能判断是否只需要补充账号治理、代理或资源授权能力。

## 安装 Skill

需要支持 Skills 的 Codex。下面三种方式任选一种。技能由 Markdown 和界面配置组成，不需要部署 IAM 服务、安装 Python 或配置厂商密钥。

### 方式一 · 在 Codex 对话中安装

复制整行发送给 Codex。链接指向仓库里的技能子目录。

```text
$skill-installer 请从 https://github.com/GGbao8848/iam-select/tree/main/skills/iam-select 安装 iam-select
```

### 方式二 · 下载 ZIP 手动安装

1. 下载 [iam-select.zip](https://github.com/GGbao8848/iam-select/raw/refs/heads/main/dist/iam-select.zip)，解压后得到 `iam-select` 文件夹。
2. 将整个文件夹放到下表对应的目录。缺少目录时先创建。只希望某个项目使用时，选最后一行。
3. 确认文件结构如下。常见问题是多嵌套了一层同名文件夹，或只复制了 `SKILL.md`。

| 使用范围 | 解压后的入口文件 |
|---|---|
| Windows 当前用户 | `%USERPROFILE%\.agents\skills\iam-select\SKILL.md` |
| macOS / Linux 当前用户 | `~/.agents/skills/iam-select/SKILL.md` |
| 仅当前项目 | `<项目根目录>/.agents/skills/iam-select/SKILL.md` |

```text
iam-select/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── routes.md
    ├── database.md
    ├── deployment.md
    └── filters.md
```

### 方式三 · 从源码安装

适合想维护自己选型规则的团队。在空闲工作目录执行，需要 Git。以下命令用于首次安装，目标已存在时会停止。

**Windows PowerShell**

```powershell
git clone --depth 1 https://github.com/GGbao8848/iam-select.git
if ($LASTEXITCODE -ne 0) { throw "克隆失败" }
$dest = Join-Path $HOME ".agents/skills"
if (Test-Path (Join-Path $dest "iam-select")) { throw "技能已存在" }
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Recurse -LiteralPath "./iam-select/skills/iam-select" -Destination $dest
```

**macOS / Linux**

```bash
git clone --depth 1 https://github.com/GGbao8848/iam-select.git &&
  mkdir -p "$HOME/.agents/skills" &&
  test ! -e "$HOME/.agents/skills/iam-select" &&
  cp -R ./iam-select/skills/iam-select "$HOME/.agents/skills/"
```

### 验证与更新

在 Codex 新对话输入 `$iam-select`，选择 **IAM 应用选型**，发送下方示例。若未出现，检查文件层级，再重启 Codex。通过安装器安装的技能可能位于 `~/.codex/skills`，已能调用就无需重复安装。参见 [Codex Skills 官方说明](https://developers.openai.com/codex/skills/)。

更新前备份自己的改动，用新版技能目录替换原安装目录。复制安装后，单独执行 `git pull` 只会更新源码。卸载时移除对应安装位置的 `iam-select` 文件夹即可。

## 使用方法

直接描述业务，不必填表。明确写出“必须”和“最好”，能减少不必要的排除。不要粘贴员工名单、密钥或真实令牌。

```text
$iam-select 我们有 3 家工厂，员工用 AD，工厂有 8 个旧系统。
必须本地部署，最好不改旧系统。两人负责运维，先试哪套？
```

**同一家公司补充条件**时，直接追问即可。

```text
其中两个系统只支持表单登录，必须在系统内识别具体员工。这个条件会改变建议吗？
```

**切换公司**时，明确说“换家公司”。上一家的系统、预算和部署要求不会作为新案例的默认前提。

```text
$iam-select 换家公司。我们做海外 B2B SaaS，客户要自带 SSO，
同一用户可加入多个公司。允许托管，请只列两个方案和一项淘汰测试。
```

默认先给首选、关键取舍和一个可验证的通过标准。信息不足时会给条件式建议。也可以追加以下要求。

| 想得到的结果 | 在问题末尾加上 |
|---|---|
| 业务负责人快速决策 | 用三句话说明先试谁、为什么、什么条件下会换方案。 |
| 技术团队详细评审 | 按硬条件逐项比较，区分原生、付费、需自研和待核实，附官方依据。 |
| 做验证计划 | 给出测试步骤、通过标准和会推翻推荐的结果。 |
| 离线讨论 | 只用技能内资料，标明资料日期和无法确认的限制。 |

## 选型案例

以下为模拟场景，展示哪些条件会改变选择。产品、许可与能力应按目标版本复核，示例未做现场实测。将任一需求加在 `$iam-select` 后即可试用。

### 1. 制造业 · 离职十分钟内停权

> 企微是员工主目录，OA 用 SAML，ERP 有独立会话。离职后十分钟内两个系统都必须停止访问。

先验证 Casdoor 的企微同步和两个应用的会话失效能力。如果 ERP 不能撤销本地会话，优先查 ERP 的禁用接口或会话策略。验收时让员工保持登录，离职十分钟后分别尝试刷新 OA、访问 ERP 已打开的页面和调用旧令牌，三条路径都要拒绝。

### 2. 零售连锁 · 老应用不能改代码

> 门店有六个内网网页，只有两个懂 OIDC，其余不能改代码。希望统一登录。

若旧系统支持可信请求头，先试 authentik 的代理接入。只需在网页入口验证身份时也可比较 Authelia。若旧系统只认自己的表单账号，先确认能否传递员工身份。验证时用两名员工分别操作，检查业务日志能否区分本人，并确认不能绕过代理直连后端。

### 3. 咨询公司 · 已采购 Microsoft 365

> 公司只有一名兼职 IT，员工要用办公账号登录五款 SaaS，只接受托管服务。

先核对现有 Entra ID 和五款 SaaS 的订阅是否已包含所需 SSO 能力，再决定是否增购。关键应用确实无法接入时再比较 Okta。挑最难接的应用测试，原有员工应能进入原账号并保留历史数据。

### 4. B2B SaaS · 同一用户属于多家客户

> 客户能自己邀请成员、接入自己的 IdP。同一人在甲公司是管理员，在乙公司只读，必须自部署。

优先对比 ZITADEL 的组织与项目授权、Keycloak 的组织和角色映射。先确定客户是否必须拥有独立签发方。验收时切换到乙公司，直接调用写接口应被拒绝，甲公司的管理员也不能管理乙公司的成员。

### 5. 电商平台 · 四个旧应用卡在免费版额度

> 新商城偏好 TypeScript，另有四个后台都要作为下游 SAML 应用接入。必须免费自部署。

先查 [Logto 自托管套餐](https://logto.io/pricing/self-hosted)。若目标版本仍只允许三个下游 SAML 应用，优先验证 Keycloak。若其中两个后台能改为 OIDC，可重新考虑 Logto。先画清哪一方签发断言，避免把上游企业身份源计入下游额度。

### 6. 工程设计院 · 只缺文件共享权限

> 已有统一登录，工程师需要把单个项目文件夹临时共享给外部门，七天后自动失效。

先看文件系统现有的限时共享能力。需要跨应用统一授权且业务 API 可以改造时，再评估 OpenFGA 与业务侧到期回收机制。验收时检查相邻文件夹不可见，提前撤权后旧链接也无法下载。

### 7. 集团总部 · HR 入转离和权限审计

> 集团有 20 套系统，员工调岗经常保留原部门权限，每季度需要复核权限并留痕。

优先比较 midPoint 等身份治理工具与现有账号管理能力。先挑一个有接口和一个无接口的系统，模拟跨部门调岗，确认旧权限回收、新权限发放、人工任务和异常重试都有记录。只解决登录无法完成这项验收。

### 8. 隔离网络 · 需求互相冲突

> 生产网络完全隔离，没有任何外部通信或中继，又要求每次实时调用公网钉钉认证。

当前条件下没有满足全部要求的方案。先明确能否改用本地目录和本地 MFA，或由网络管理方批准受控的身份交换路径。若隔离要求不可变，验收应覆盖完全断网后的冷启动、登录和管理员恢复。

### 9. 机房只有 Windows Server，禁止容器

> 服务器只能使用 Windows Server，不能开 Linux 虚拟机，也不允许容器或源码编译。要接入三个 OIDC 应用，系统重启后必须自动恢复。

先验证 Keycloak 发行包配合 Windows 服务，再比较 Casdoor 的 Windows 二进制与服务托管方式。要求在无人登录的情况下重启服务器，三个应用均可重新认证。若限制仅针对员工电脑，服务器可运行 Linux 容器，则可重新纳入其他候选。

[查看 Windows、Linux、原生安装与容器支持矩阵](skills/iam-select/references/deployment.md)

### 10. 只能复用公司现有数据库

> 已有 SQL Server 2022 和 MySQL 8.4，DBA 允许新建独立库，但禁止增加数据库引擎。哪些 IAM 可以入围？

先核对 Keycloak 和 Casdoor 的目标版本。authentik、ZITADEL 4 和 Logto 的标准自部署路径需要 PostgreSQL，即使随 Compose 一起安装也会违反上述限制。如果公司已有可用 PostgreSQL 集群，可重新评估这三款。验收时用 DBA 批准的权限完成初始化、升级和单库恢复。

[查看 SQL Server、MySQL、PostgreSQL 支持与复用矩阵](skills/iam-select/references/database.md)

## 资料与维护

| 文件 | 用途 |
|---|---|
| [SKILL.md](skills/iam-select/SKILL.md) | 需求理解、候选筛选和答复规则 |
| [场景与候选](skills/iam-select/references/routes.md) · [关键条件](skills/iam-select/references/filters.md) | 扩展候选产品、更新版本限制和官方依据 |
| [市场地图](market.md) · [五款自部署 IAM 横评](comparison.md) | 调研更多产品，比较部署、资源、许可和二次开发 |
| [选型评分表](evaluation.md) · [Keycloak 迁移预案](migration.md) | 记录验证结果，评估已有 Keycloak 环境的迁移风险 |

独立安装只需要 `skills/iam-select/`。根目录的调研文档供深入评审使用。更新技能后请同步重打包 `dist/iam-select.zip`，保留顶层 `iam-select/` 文件夹。
