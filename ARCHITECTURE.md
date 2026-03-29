# Unified-IAM 系统架构文档

> 基于 Keycloak 项目 (v999.0.0-SNAPSHOT)

---

## 1. 项目概述

Unified-IAM 是一个基于 **Keycloak** 的开源身份和访问管理 (IAM) 解决方案，提供：

- 🔐 **用户认证** — OAuth 2.0, OpenID Connect, SAML 2.0
- 👥 **用户 federation** — LDAP, Active Directory, 自定义 provider
- 🔑 **凭证管理** — 密码、WebAuthn、FIDO、TOTP
- 📋 **授权管理** — 基于角色的访问控制 (RBAC)、基于属性的访问控制 (ABAC)
- 🌐 **用户管理** — 用户注册、自助服务、账户管理
- 📧 **邮件模板** — 灵活的主题定制

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Client Applications                            │
│  (Web Apps, Mobile Apps, APIs, Services)                               │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Load Balancer / Proxy                           │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Keycloak Server (Quarkus)                            │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │  REST API (Admin + User-facing)                                 │  │
│  │  - /admin/realms/{realm}/...                                   │  │
│  │  - /realms/{realm}/...                                         │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                    │                                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │   Authentication │  │   Authorization  │  │     User         │    │
│  │     Flows       │  │     Services     │  │    Management    │    │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘    │
│                                    │                                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │   Protocols     │  │   Providers      │  │     Themes      │    │
│  │  OIDC, SAML    │  │  LDAP, OAuth     │  │  Login, Admin   │    │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Data Layer                                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                   │
│  │  Database   │  │  Infinispan │  │    LDAP     │                   │
│  │ (PostgreSQL,│  │  (Cache)    │  │  Directory  │                   │
│  │  MySQL...)  │  │              │  │             │                   │
│  └─────────────┘  └─────────────┘  └─────────────┘                   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 模块结构

### 3.1 核心模块 (Core)

| 模块 | 路径 | 说明 |
|------|------|------|
| **common** | `common/` | 通用工具类、JSON 处理、版本信息 |
| **core** | `core/` | 核心 API、KeycloakPrincipal、JWT 处理 |
| **crypto** | `crypto/` | 加密抽象层，支持多种加密实现 |
| **server-spi** | `server-spi/` | Server Provider Interface (公开) |
| **server-spi-private** | `server-spi-private/` | Server Provider Interface (私有) |

### 3.2 服务模块 (Services)

| 模块 | 路径 | 说明 |
|------|------|------|
| **services** | `services/` | 核心业务逻辑实现 |
| **rest** | `rest/` | REST API 层 |
| **rest/admin-ui-ext** | `rest/admin-ui-ext/` | Admin UI 扩展 API |
| **rest/admin-v2** | `rest/admin-v2/` | Admin API v2 |

### 3.3 协议模块 (Protocols)

| 模块 | 路径 | 说明 |
|------|------|------|
| **saml-core** | `saml-core/` | SAML 2.0 核心实现 |
| **saml-core-api** | `saml-core-api/` | SAML 2.0 API |
| **oidc** | `services/src/main/java/org/keycloak/protocol/` | OIDC 协议实现 |

### 3.4 存储模块 (Model)

| 模块 | 路径 | 说明 |
|------|------|------|
| **model/jpa** | `model/jpa/` | JPA 持久化 (数据库) |
| **model/infinispan** | `model/infinispan/` | Infinispan 缓存 |
| **model/storage** | `model/storage/` | 存储抽象层 |

### 3.5 用户 Federation

| 模块 | 路径 | 说明 |
|------|------|------|
| **federation/ldap** | `federation/ldap/` | LDAP/Active Directory 集成 |
| **federation/kerberos** | `federation/kerberos/` | Kerberos 认证 |
| **federation/sssd** | `federation/sssd/` | System Security Services Daemon |
| **federation/ipatuura** | `federation/ipatuura/` | Ipatuura Federation |

### 3.6 授权模块 (Authorization)

| 模块 | 路径 | 说明 |
|------|------|------|
| **authz** | `authz/` | 授权服务 |
| **authz/policy** | `authz/policy/` | 策略提供器 (RBAC, ABAC, Time-based 等) |

### 3.7 认证模块 (Authentication)

| 模块 | 路径 | 说明 |
|------|------|------|
| **authentication** | `services/src/main/java/org/keycloak/authentication/` | 认证流程 |
| **credential** | `services/src/main/java/org/keycloak/credential/` | 凭证管理 |

### 3.8 主题模块 (Themes)

| 模块 | 路径 | 说明 |
|------|------|------|
| **themes** | `themes/` | UI 主题 |
| **login** | `themes/src/main/resources/theme/base/login/` | 登录页面主题 |
| **admin** | `themes/src/main/resources/theme/base/admin/` | 管理后台主题 |
| **account** | `themes/src/main/resources/theme/base/account/` | 用户账户主题 |

### 3.9 Quarkus 模块 (现代服务器)

| 模块 | 路径 | 说明 |
|------|------|------|
| **quarkus/runtime** | `quarkus/runtime/` | 运行时代码 |
| **quarkus/deployment** | `quarkus/deployment/` | 构建时扩展 |
| **quarkus/server** | `quarkus/server/` | Quarkus 应用入口 |
| **quarkus/dist** | `quarkus/dist/` | 打包分发 |

### 3.10 前端模块 (JavaScript)

| 模块 | 路径 | 说明 |
|------|------|------|
| **admin-ui** | `js/apps/admin-ui/` | Admin UI (React) |
| **account-ui** | `js/apps/account-ui/` | 用户账户 UI (React) |
| **keycloak-admin-client** | `js/libs/keycloak-admin-client/` | Admin Client SDK |
| **ui-shared** | `js/libs/ui-shared/` | UI 共享组件 |

### 3.11 其他模块

| 模块 | 路径 | 说明 |
|------|------|------|
| **scim** | `scim/` | SCIM 2.0 用户管理协议 |
| **adapters** | `adapters/` | 客户端适配器 (SAML, OIDC) |
| **operator** | `operator/` | Kubernetes Operator |
| **test-framework** | `test-framework/` | 测试框架 |
| **testsuite** | `testsuite/` | 测试套件 |

---

## 4. 核心 API

### 4.1 Admin API

```
/admin/realms/{realm}/clients          # 客户端管理
/admin/realms/{realm}/users           # 用户管理
/admin/realms/{realm}/roles           # 角色管理
/admin/realms/{realm}/groups          # 组管理
/admin/realms/{realm}/client-scopes   # 客户端作用域
/admin/realms/{realm}/identity-providers  # 身份提供者
/admin/realms/{realm}/authentication   # 认证流程
/admin/realms/{realm}/authorization    # 授权服务
```

### 4.2 User API

```
/realms/{realm}/protocol/openid-connect/auth          # 授权端点
/realms/{realm}/protocol/openid-connect/token         # Token 端点
/realms/{realm}/protocol/openid-connect/userinfo      # 用户信息
/realms/{realm}/protocol/openid-connect/logout        # 登出
/realms/{realm}/protocol/saml/sso                     # SAML SSO
```

---

## 5. 数据模型

### 5.1 核心实体

```
Realm (领域)
├── Client (客户端)
│   ├── ClientScope (客户端作用域)
│   └── ClientInitialAccessModel (初始访问)
├── User (用户)
│   ├── Group (组)
│   ├── Role (角色)
│   ├── Credential (凭证)
│   └── FederatedIdentity (联邦身份)
├── IdentityProvider (身份提供者)
├── AuthenticationFlow (认证流程)
└── AuthorizationResource (授权资源)
```

### 5.2 Server Provider Interfaces

| 接口 | 说明 |
|------|------|
| `UserProvider` | 用户存储抽象 |
| `ClientProvider` | 客户端存储抽象 |
| `RoleProvider` | 角色存储抽象 |
| `GroupProvider` | 组存储抽象 |
| `RealmProvider` | Realm 存储抽象 |
| `AuthenticationFlow` | 认证流程抽象 |
| `ProtocolMapper` | 协议映射抽象 |

---

## 6. 认证流程

### 6.1 标准 OIDC 流程

```
1. 用户访问应用
2. 应用重定向到 Keycloak (/auth)
3. Keycloak 显示登录页面
4. 用户提交凭证
5. Keycloak 验证凭证
6. Keycloak 返回 Authorization Code
7. 应用使用 Code 换取 Token
8. 应用使用 Token 访问资源
```

### 6.2 认证器类型

| 类型 | 说明 |
|------|------|
| **UsernamePassword** | 用户名/密码 |
| **OTP** | 一次性密码 (TOTP/HOTP) |
| **WebAuthn** | WebAuthn/FIDO2 |
| **Kerberos** | Kerberos 票据 |
| **External** | 外部身份验证 (SAML, OAuth) |
| **Conditional** | 条件分支 |

---

## 7. 文件结构

```
unified-iam/
├── pom.xml                     # Maven 父 POM
├── maven-settings.xml          # Maven 配置
│
├── common/                     # 通用模块
│   └── src/
│
├── core/                       # 核心模块
│   └── src/
│       └── main/java/org/keycloak/
│           ├── representations/ # 数据表示
│           ├── jose/          # JWT 处理
│           └── util/          # 工具类
│
├── server-spi/                 # Server SPI (公开)
│   └── src/main/java/org/keycloak/models/  # 模型接口
│
├── server-spi-private/         # Server SPI (私有)
│
├── services/                   # 核心服务
│   └── src/main/java/org/keycloak/
│       ├── authentication/    # 认证
│       ├── authorization/     # 授权
│       ├── broker/            # 联邦
│       ├── forms/             # 表单
│       ├── models/             # 模型实现
│       └── protocols/          # 协议实现
│
├── rest/                       # REST API
│   ├── admin-ui-ext/
│   └── admin-v2/
│
├── model/                      # 数据模型实现
│   ├── jpa/                   # JPA (数据库)
│   └── infinispan/            # 缓存
│
├── federation/                 # 用户联邦
│   ├── ldap/
│   ├── kerberos/
│   └── sssd/
│
├── authz/                      # 授权服务
│   └── policy/                # 策略提供器
│
├── themes/                     # UI 主题
│   └── src/main/resources/theme/
│       ├── base/              # 基础主题
│       ├── keycloak/          # 默认主题
│       └── keycloak.v2/       # V2 主题
│
├── quarkus/                    # Quarkus 服务器
│   ├── runtime/               # 运行时
│   ├── deployment/             # 构建扩展
│   ├── server/                 # 应用入口
│   └── dist/                  # 打包
│
├── js/                         # JavaScript/前端
│   ├── apps/
│   │   ├── admin-ui/          # 管理后台
│   │   └── account-ui/        # 用户账户
│   └── libs/
│       ├── keycloak-admin-client/  # Admin SDK
│       └── ui-shared/          # 共享 UI
│
├── operator/                   # Kubernetes Operator
│   └── src/
│
├── test-framework/             # 测试框架
├── tests/                      # 集成测试
├── testsuite/                  # 测试套件
├── scim/                       # SCIM 协议
├── adapters/                   # 客户端适配器
└── docs/                       # 文档
```

---

## 8. 启动方式

### 8.1 开发模式 (Quarkus Dev Mode)

```bash
cd unified-iam/quarkus
../mvnw -f server/pom.xml compile quarkus:dev -Dkc.config.built=true -Dquarkus.args="start-dev"
```

访问: **http://localhost:8080**

### 8.2 Docker 方式

```bash
docker run -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:latest start-dev
```

### 8.3 构建发行版

```bash
cd unified-iam/quarkus
../mvnw clean install -DskipTests -pl dist -am
```

产物位置: `quarkus/dist/target/`

---

## 9. 依赖技术栈

| 类别 | 技术 |
|------|------|
| **运行时** | Quarkus, Undertow |
| **数据库** | PostgreSQL, MySQL, MariaDB, Oracle, MSSQL |
| **缓存** | Infinispan |
| **安全** | OAuth 2.0, OpenID Connect, SAML 2.0 |
| **前端** | React, PatternFly |
| **构建** | Maven, pnpm, Wireit |
| **测试** | JUnit 5, Arquillian, TestContainers |

---

## 10. 相关文档

- [Building Guide](docs/building.md)
- [Running Tests](docs/tests.md)
- [Quarkus README](quarkus/README.md)
- [Contributing Guide](CONTRIBUTING.md)
