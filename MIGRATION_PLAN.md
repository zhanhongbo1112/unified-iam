# Unified-IAM 重构迁移计划

> 将 unified-iam 后端迁移到 unified-web-ui/libs/backend/apps/iam 下 (Gradle 构建)
> 将 unified-iam 前端迁移到 unified-web-ui/apps/iam-admin-console 和 iam-account-portal

---

## 1. 迁移目标

### 1.1 构建方式
- **构建工具**: Maven → **Gradle** (Kotlin DSL)
- 统一使用 unified-web-ui 的 Gradle 构建系统

### 1.2 目录结构映射

| 原位置 (unified-iam) | 新位置 (unified-web-ui) | 说明 |
|----------------------|------------------------|------|
| `unified-iam/services/` | `libs/backend/apps/iam/services/` | 核心业务服务 |
| `unified-iam/server-spi/` | `libs/backend/apps/iam/server-spi/` | Server Provider Interfaces |
| `unified-iam/server-spi-private/` | `libs/backend/apps/iam/server-spi-private/` | 私有 SPI |
| `unified-iam/core/` | `libs/backend/apps/iam/core/` | 核心 API |
| `unified-iam/common/` | `libs/backend/apps/iam/common/` | 通用模块 |
| `unified-iam/model/` | `libs/backend/apps/iam/model/` | 数据模型 |
| `unified-iam/rest/` | `libs/backend/apps/iam/rest/` | REST API |
| `unified-iam/quarkus/` | `libs/backend/apps/iam/quarkus/` | Quarkus 服务器 |
| `unified-iam/js/apps/admin-ui/` | `apps/iam-admin-console/` | 管理控制台 (React) |
| `unified-iam/js/apps/account-ui/` | `apps/iam-account-portal/` | 用户门户 (React) |
| `unified-iam/js/libs/keycloak-admin-client/` | `libs/iam-shared/admin-client/` | Admin Client SDK |
| `unified-iam/js/libs/ui-shared/` | `libs/iam-shared/ui-shared/` | 共享 UI 组件 |

---

## 2. 总体架构

### 2.1 迁移后的目录结构

```
unified-web-ui/
├── apps/
│   ├── openclaw/                    # OpenClaw 主应用 (已有)
│   ├── iam-admin-console/           # IAM 管理控制台 (迁移)
│   │   ├── src/
│   │   ├── project.json
│   │   └── package.json
│   └── iam-account-portal/          # IAM 用户门户 (迁移)
│       ├── src/
│       ├── project.json
│       └── package.json
│
├── libs/
│   ├── backend/
│   │   └── apps/
│   │       └── iam/                 # IAM 后端 (迁移)
│   │           ├── services/       # 业务逻辑
│   │           ├── spi/            # Server SPI
│   │           ├── spi-private/    # 私有 SPI
│   │           ├── core/           # 核心 API
│   │           ├── common/         # 通用模块
│   │           ├── model/           # 数据模型
│   │           ├── rest/            # REST API
│   │           ├── quarkus/        # Quarkus 服务器
│   │           └── pom.xml
│   │
│   ├── iam-shared/                  # IAM 共享库 (迁移)
│   │   ├── admin-client/            # Admin Client SDK
│   │   ├── ui-shared/              # 共享 UI 组件
│   │   └── package.json
│   │
│   ├── core/                        # (已有)
│   └── layout/                      # (已有)
│
├── nx.json
├── package.json
└── tsconfig.base.json
```

### 2.3 技术栈

| 类别 | 技术 |
|------|------|
| **后端框架** | Quarkus (保持不变) |
| **后端构建** | **Gradle (Kotlin DSL)** ← 原 Maven |
| **前端框架** | **Angular + Angular Material + TailwindCSS** ← 原 React |
| **状态管理** | **Angular Signal + BehaviourSubject** ← 原 React Context |
| **UI 组件** | **Angular Material** ← 原 PatternFly |
| **前端构建** | **NX** (已有) |
| **包管理** | pnpm |

---

## 3. 迁移阶段

### Phase 1: 基础设施准备

| 任务 | 说明 |
|------|------|
| **1.1** | 创建 `libs/backend/apps/iam/` 目录结构 |
| **1.2** | 创建 `libs/iam-shared/` 目录结构 |
| **1.3** | 创建 `apps/iam-admin-console/` 应用 |
| **1.4** | 创建 `apps/iam-account-portal/` 应用 |
| **1.5** | 配置 NX 项目 (project.json) |
| **1.6** | 配置 Gradle 构建 |

### Phase 2: 后端模块迁移

#### 2.1 核心基础模块

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.1.1** | `common/` | `libs/backend/apps/iam/common/` |
| **2.1.2** | `core/` | `libs/backend/apps/iam/core/` |
| **2.1.3** | `crypto/` | `libs/backend/apps/iam/crypto/` |

#### 2.2 SPI 模块

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.2.1** | `server-spi/` | `libs/backend/apps/iam/server-spi/` |
| **2.2.2** | `server-spi-private/` | `libs/backend/apps/iam/server-spi-private/` |

#### 2.3 服务模块

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.3.1** | `services/` | `libs/backend/apps/iam/services/` |
| **2.3.2** | `rest/admin-ui-ext/` | `libs/backend/apps/iam/rest/admin-ui-ext/` |
| **2.3.3** | `rest/admin-v2/` | `libs/backend/apps/iam/rest/admin-v2/` |

#### 2.4 Gradle 构建配置

> 后端使用已有的 Gradle 构建系统 (libs/backend 已有)，只需添加子模块

| 任务 | 说明 |
|------|------|
| **2.4.1** | 在 `libs/backend/apps/iam/` 下创建子模块目录 |
| **2.4.2** | 为每个子模块创建 `build.gradle.kts` |
| **2.4.3** | 迁移 `pom.xml` 依赖到 Gradle |
| **2.4.4** | 更新 `libs/backend/settings.gradle.kts` 包含新模块 |

#### 2.5 数据模型模块

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.4.1** | `model/jpa/` | `libs/backend/apps/iam/model/jpa/` |
| **2.4.2** | `model/infinispan/` | `libs/backend/apps/iam/model/infinispan/` |
| **2.4.3** | `model/storage/` | `libs/backend/apps/iam/model/storage/` |

#### 2.6 协议和认证模块

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.5.1** | `saml-core/` | `libs/backend/apps/iam/protocols/saml/` |
| **2.5.2** | `saml-core-api/` | `libs/backend/apps/iam/protocols/saml-api/` |
| **2.5.3** | `services/protocols/oidc/` | `libs/backend/apps/iam/protocols/oidc/` |

#### 2.7 Federation 模块

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.6.1** | `federation/ldap/` | `libs/backend/apps/iam/federation/ldap/` |
| **2.6.2** | `federation/kerberos/` | `libs/backend/apps/iam/federation/kerberos/` |
| **2.6.3** | `federation/sssd/` | `libs/backend/apps/iam/federation/sssd/` |

#### 2.8 授权模块

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.7.1** | `authz/` | `libs/backend/apps/iam/authz/` |
| **2.7.2** | `authz/policy/` | `libs/backend/apps/iam/authz/policy/` |

#### 2.9 Quarkus 服务器

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.8.1** | `quarkus/runtime/` | `libs/backend/apps/iam/quarkus/runtime/` |
| **2.8.2** | `quarkus/deployment/` | `libs/backend/apps/iam/quarkus/deployment/` |
| **2.8.3** | `quarkus/server/` | `libs/backend/apps/iam/quarkus/server/` |
| **2.8.4** | `quarkus/dist/` | `libs/backend/apps/iam/quarkus/dist/` |

#### 2.10 其他后端模块

| 任务 | 原位置 | 新位置 |
|------|--------|--------|
| **2.9.1** | `scim/` | `libs/backend/apps/iam/scim/` |
| **2.9.2** | `adapters/` | `libs/backend/apps/iam/adapters/` |
| **2.9.3** | `operator/` | `libs/backend/apps/iam/operator/` |
| **2.9.4** | `themes/` | `libs/backend/apps/iam/themes/` |

### Phase 3: 前端模块迁移 (React → Angular)

> 前端从 **React** 迁移到 **Angular + Angular Material + TailwindCSS**
> 状态管理使用 **Angular Signal + BehaviourSubject**

#### 3.1 Admin Console (管理控制台)

| 任务 | 原位置 | 新位置 | 说明 |
|------|--------|--------|------|
| **3.1.1** | `js/apps/admin-ui/` | `apps/iam-admin-console/` | React → Angular |
| **3.1.2** | `js/apps/create-keycloak-theme/` | `apps/iam-admin-console/theme/` | 主题模板 |

#### 3.2 Account Portal (用户门户)

| 任务 | 原位置 | 新位置 | 说明 |
|------|--------|--------|------|
| **3.2.1** | `js/apps/account-ui/` | `apps/iam-account-portal/` | React → Angular |

#### 3.3 Shared Libraries (共享库)

| 任务 | 原位置 | 新位置 | 说明 |
|------|--------|--------|------|
| **3.3.1** | `js/libs/keycloak-admin-client/` | `libs/iam-shared/admin-client/` | TypeScript SDK |
| **3.3.2** | `js/libs/ui-shared/` | `libs/iam-shared/ui-shared/` | React → Angular |

#### 3.4 前端转换要点

| 转换项 | React | Angular |
|--------|-------|---------|
| 组件 | `function Component()` | `@Component()` + Signal |
| 状态 | `useState` / Context | Signal / BehaviourSubject |
| 路由 | `react-router` | `@angular/router` |
| 表单 | `react-hook-form` | Reactive Forms |
| HTTP | `axios` / `fetch` | `HttpClient` |
| 样式 | CSS Modules | TailwindCSS |
| UI 库 | PatternFly | Angular Material |

### Phase 4: 测试和集成

| 任务 | 说明 |
|------|------|
| **4.1** | 迁移单元测试 |
| **4.2** | 迁移集成测试 |
| **4.3** | 配置 CI/CD |
| **4.4** | 端到端测试 |

### Phase 5: 清理和优化

| 任务 | 说明 |
|------|------|
| **5.1** | 使用 **copy** 方式保留原 unified-iam 目录（不做删除） |
| **5.2** | 优化 Gradle 依赖配置 |
| **5.3** | 性能优化 |

---

## 4. 注意事项

### 4.1 依赖管理

- 保持 Quarkus 版本一致
- 统一使用 Gradle (替换 Maven)
- 保留原有的模块依赖关系

### 4.2 文件迁移原则

- **不动源码** — 迁移而非修改
- **保持结构** — 目录结构映射清晰
- **更新引用** — 修改 import 路径

### 4.3 构建配置

- 使用 NX 管理多应用架构
- 配置合理的项目依赖
- 保持构建兼容性

### 4.4 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 后端应用 | `iam-backend` | `libs/backend/apps/iam` |
| 管理控制台 | `iam-admin-console` | `apps/iam-admin-console` |
| 用户门户 | `iam-account-portal` | `apps/iam-account-portal` |
| 共享库 | `iam-shared` | `libs/iam-shared` |

---

## 5. 迁移命令参考

### 5.2 迁移命令参考

### 5.1 创建 NX 应用

```bash
# 创建前端应用 (Angular + NX)
cd unified-web-ui/apps
npx nx g @nx/angular:app iam-admin-console --directory=apps/iam-admin-console
npx nx g @nx/angular:app iam-account-portal --directory=apps/iam-account-portal

# 创建共享库 (Angular + NX)
npx nx g @nx/angular:library admin-client --directory=libs/iam-shared/admin-client
npx nx g @nx/angular:library ui-shared --directory=libs/iam-shared/ui-shared
```

### 5.2 迁移文件 (后端)

> 后端使用已有的 Gradle 构建系统，无需初始化

```bash
# 示例：迁移 services 模块到现有 Gradle 项目
cp -r unified-iam/services/* libs/backend/apps/iam/services/
# 调整 build.gradle.kts 中的模块配置
```

---

## 6. 风险和缓解

| 风险 | 缓解措施 |
|------|----------|
| 依赖冲突 | 逐步迁移，先验证基础模块 |
| 构建失败 | 保持原项目可运行，分批迁移 |
| 运行时错误 | 充分测试，尤其是 SPI |
| 代码量巨大 | 按模块分阶段迁移 |

---

## 7. 进度追踪

### 当前进度

| Phase | 状态 |
|-------|------|
| Phase 1: 基础设施 | ⬜ 待开始 |
| Phase 2: 后端模块 | ⬜ 待开始 |
| Phase 3: 前端模块 | ⬜ 待开始 |
| Phase 4: 测试集成 | ⬜ 待开始 |
| Phase 5: 清理优化 | ⬜ 待开始 |

---

## 8. 相关文档

- [Unified-IAM 架构文档](./ARCHITECTURE.md)
- [Unified-Web-UI 文档](../unified-web-ui/README.md)
- [NX 文档](https://nx.dev)
- [Quarkus 文档](https://quarkus.io)
