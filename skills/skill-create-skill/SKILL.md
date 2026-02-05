---
name: skill-create-skill
description: 引导用户创建企业级项目开发技能，基于领域(Web2/Web3)、开发方向、技术栈组合生成综合项目规范文档。通过深度研究优质开源项目，输出严格的企业级开发规范。
license: MIT
compatibility: opencode
metadata:
  category: meta-skill
  purpose: enterprise-skill-generation
  target: development-teams
  quality: production-grade
---

# 企业级技能创建器

一个元技能，引导开发者创建**企业级**项目特定的技能，生成基于**领域 + 开发方向 + 技术栈组合**的综合项目规范文档。基于优质开源项目深度研究，输出严格的企业级开发规范、流程和架构指南。

## 何时使用此技能

在以下情况下使用此技能：
- 创建新的**企业级**项目开发规范
- 建立团队级代码标准和架构指南
- 为新团队成员建立**生产环境**开发指南
- 建立**可扩展的**开发工作流和 CI/CD 流程
- 创建符合**企业标准**的 AI 辅助开发规范

## 核心原则

### 🎯 项目级规范导向
**不是**为每个技术生成独立文档，而是生成**完整技术栈组合**的项目级规范：
- ❌ 错误：`03-state-management-zustand.md`（仅 Zustand）


### 🏢 企业级标准
所有生成的文档必须达到企业级标准：
- **可维护性**：代码必须易于长期维护
- **可扩展性**：架构必须支持业务增长
- **安全性**：遵循 OWASP 等安全标准
- **性能**：考虑高并发、大数据量场景
- **可测试性**：全面的测试覆盖策略
- **可观测性**：日志、监控、告警体系

### 🔍 深度研究要求
**AI 必须**进行深度研究，禁止瞎写：
1. **检索优质开源项目**：GitHub stars > 1000 的企业级项目，必须与用户的领域+开发方向+技术栈高度匹配
2. **分析真实案例**：研究成功项目的架构决策、开发流程、最佳实践
3. **交叉验证**：多个权威来源确认最佳实践
4. **结合开发方向**：根据具体业务场景（博客/DApp/交易所等）调整建议

## 使用说明

### 阶段 1：选择领域

请用户选择开发者类型：

| 领域 | 描述 | 特点 |
|------|------|------|
| **Web2** | 传统互联网开发 | 中心化架构、传统数据库、REST/GraphQL |
| **Web3** | 区块链/去中心化应用开发 | 智能合约、钱包交互、链上数据、去中心化存储 |

### 阶段 2：选择开发方向

根据用户选择的领域，动态提供开发方向选项（支持多选 + 自定义）：

#### Web2 开发方向预设

| 方向 | 描述 | 典型场景 |
|------|------|----------|
| **博客网站** | 内容发布平台 | 文章管理、SEO、评论系统、内容审核 |
| **电商平台** | 在线商城/B2B平台 | 商品管理、支付集成、库存管理、订单流 |
| **SaaS平台** | 软件即服务 | 多租户、权限体系、数据隔离、订阅管理 |
| **社交应用** | 社区/论坛/即时通讯 | 实时性、消息队列、用户关系、内容推荐 |
| **内容管理系统** | CMS/企业门户 | 内容建模、工作流、版本控制、权限管理 |
| **数据可视化** | Dashboard/BI工具 | 大数据处理、图表性能、实时数据更新 |
| **工具类应用** | 编辑器/转换器/计算器 | 用户体验、离线支持、本地存储 |
| **企业官网** | 品牌展示/营销页面 | SEO、性能优化、国际化、A/B测试 |
| **自定义** | 其他方向 | 用户描述具体需求 |

#### Web3 开发方向预设

| 方向 | 描述 | 典型场景 |
|------|------|----------|
| **DApp** | 去中心化应用 | 智能合约交互、钱包集成、链上数据读取 |
| **DeFi协议** | 去中心化金融 | 流动性池、借贷协议、Yield Farming、DEX |
| **NFT市场** | NFT交易平台 | 铸造、交易、拍卖、版税、元数据管理 |
| **交易所** | 数字货币交易平台 | 订单簿、撮合引擎、钱包管理、KYC/AML |
| **DAO工具** | 去中心化自治组织 | 治理投票、提案管理、资金库管理、多签 |
| **GameFi** | 区块链游戏 | 游戏资产上链、Play-to-Earn、NFT道具 |
| **SocialFi** | 社交金融 | 去中心化社交、内容代币化、创作者经济 |
| **基础设施** | 链上工具/服务 | 索引服务、跨链桥、预言机、数据分析 |
| **自定义** | 其他方向 | 用户描述具体需求 |

### 阶段 3：描述产品内容

**必须询问用户**以下问题：

1. **核心功能**：产品的主要功能是什么？解决什么问题？
2. **目标用户**：面向什么用户群体？（B2B/B2C/开发者等）
3. **用户规模预期**：预计用户数？并发量？数据量？
4. **特殊需求**：
   - 是否有特殊合规要求？（GDPR、等保、金融监管等）
   - 是否需要国际化/多语言？
   - 是否有特殊性能要求？（实时性、高并发等）
   - 是否有特殊安全要求？（金融级安全、隐私保护等）

### 阶段 4：AI 动态推荐技术栈组合

基于用户的**领域 + 开发方向 + 产品内容**，AI 动态推荐 5-8 种完整的技术栈组合方案。

#### 技术栈组合示例（供 AI 参考）

**Web2 示例 - 电商平台：**

```
方案 1: Next.js 全栈电商方案
- 前端: Next.js 15+ (App Router) + TypeScript + Tailwind CSS + shadcn/ui
- 状态管理: Zustand + TanStack Query
- 后端: Next.js API Routes + tRPC
- 数据库: PostgreSQL + Prisma ORM
- 缓存: Redis
- 搜索: Elasticsearch/Algolia
- 支付: Stripe/PayPal 集成
- 文件存储: AWS S3 / Cloudflare R2
- 部署: Vercel + Docker
- 监控: Vercel Analytics + Sentry

方案 2: 微服务电商方案
- 前端: React 19 + Vite + Zustand + React Query
- BFF: Node.js + Express/Fastify + GraphQL
- 微服务: Go/Java + gRPC + Kubernetes
- 数据库: PostgreSQL (主) + MongoDB (日志) + Redis (缓存)
- 消息队列: Apache Kafka/RabbitMQ
- 支付服务: 独立微服务
- 库存服务: 独立微服务
- 搜索: Elasticsearch
- 部署: AWS/GCP + Kubernetes + Terraform
```

**Web3 示例 - 以太坊 DApp：**

```
方案 1: 现代 EVM 全栈方案
- 前端: Next.js 15+ + TypeScript + Tailwind CSS
- Web3 库: wagmi 2.x + viem + RainbowKit
- 合约开发: Hardhat + Solidity + TypeChain
- 测试: Hardhat Network + Chai
- 索引: The Graph 子图
- 存储: IPFS (NFT 元数据) + Arweave (永久存储)
- 认证: SIWE (Sign-In with Ethereum)
- 部署: Vercel (前端) + IPFS (静态)
- 监控: Tenderly + Alchemy/Infura

方案 2: Foundry 专业方案
- 前端: Next.js 15+ + TypeScript + Tailwind
- Web3 库: wagmi + viem + ConnectKit
- 合约开发: Foundry (Solidity) + Forge
- 测试: Foundry Test (Solidity) + 模糊测试
- 索引: The Graph / Goldsky
- 存储: IPFS + Pinata / NFT.Storage
- 安全: Slither + Mythril 静态分析
- CI/CD: GitHub Actions + Foundry 测试
- 部署: IPFS (前端) + 多签钱包管理合约
```

**Web3 示例 - Solana DApp：**

```
方案 1: Solana 全栈方案
- 前端: Next.js 15+ + TypeScript + Tailwind CSS
- Web3 库: @solana/web3.js + @solana/wallet-adapter
- 合约开发: Anchor Framework (Rust)
- 测试: Anchor Test + Mocha
- 索引: Helius / QuickNode
- 存储: Arweave / Shadow Drive
- 钱包: Phantom / Solflare / Backpack
- 部署: Vercel (前端) + Solana Devnet/Testnet/Mainnet
- 监控: Helius Webhooks + SolanaFM
```

**用户选择方式：**
- 从 AI 推荐的 5-8 个方案中选择 1 个
- 或基于推荐方案进行修改
- 或完全自定义技术栈组合

### 阶段 5：企业级最佳实践深度研究（关键阶段）

**⚠️ 警告：此阶段必须严格执行，禁止敷衍了事**

#### 5.1 研究目标

基于用户的：
- **领域**：{web2/web3}
- **开发方向**：{blog/dapp/defi-exchange/etc}
- **产品内容**：{product-description}
- **技术栈组合**：{tech-stack-combination}

生成**企业级综合项目规范**，而非单个技术的独立文档。

#### 5.2 深度研究方向

AI 必须全面研究以下方面，确保项目规范的企业级质量：

##### 方向 1：项目架构与组织结构
- 项目目录结构如何组织？
- 模块边界如何划分？
- 代码分层策略（MVC/分层架构/领域驱动）
- 关注点分离实现方式
- 可测试性设计

##### 方向 2：技术栈集成模式
- 各技术之间如何集成？
- 数据流如何在技术栈中流动？
- 状态管理策略（服务端/客户端/链上）
- API 设计规范（REST/GraphQL/tRPC）
- 错误处理策略

##### 方向 3：开发流程与规范
- 代码规范（命名、格式、注释）
- Git 工作流（分支策略、提交规范）
- 代码审查流程
- 文档规范
- 开发环境配置

##### 方向 4：测试策略
- 测试金字塔实现
- 单元测试规范
- 集成测试策略
- E2E 测试覆盖
- 合约测试（Web3）
- Mock 策略

##### 方向 5：安全规范
- 输入验证与 sanitization
- 认证与授权实现
- 敏感数据处理
- 常见漏洞防护（XSS/CSRF/SQL注入/重入攻击）
- 安全审计流程（Web3）
- 依赖安全检查

##### 方向 6：性能优化
- 加载性能优化
- 运行时性能优化
- 数据库/链上查询优化
- 缓存策略
- 代码分割与懒加载
- Gas 优化（Web3）

##### 方向 7：部署与运维
- CI/CD 流程设计
- 部署策略（蓝绿/金丝雀/滚动）
- 环境管理
- 监控与告警
- 日志管理
- 备份与恢复
- 扩展策略

##### 方向 8：领域特定最佳实践
- 该开发方向的特定模式（如 SaaS 多租户、DeFi 流动性池）
- 行业标准与合规要求
- 用户体验模式
- 业务逻辑实现模式

#### 5.3 研究流程（必须按顺序执行）

**步骤 1：优质开源项目深度研究（最重要）**

**AI 必须**搜索并分析与用户领域+方向+技术栈高度匹配的 GitHub 优质项目：

```
搜索策略：
1. 使用 grep_app_searchGitHub 搜索：
   - "{开发方向} {主要技术} github stars:>1000"
   - "{开发方向} {技术栈} production-ready open source"
   - "{开发方向} {主要技术} enterprise architecture example"
   - "{开发方向} {主要技术} best practices"
   
2. 筛选条件：
   - Stars > 1000（证明项目质量）
   - 最近 6 个月有更新（证明项目活跃）
   - 技术栈与用户选择高度匹配
   - 产品类型与开发方向匹配
   
3. 深度分析项目（至少 2-3 个）：
   - 项目整体架构和目录结构
   - 技术栈如何集成和协作
   - 关键架构决策和模式
   - 开发流程和 CI/CD 配置
   - 测试策略和覆盖率
   - 安全实践
   - 性能优化方案
   - 部署和运维方案
   
4. 记录发现：
   - 项目名称、GitHub 链接、Stars 数
   - 使用的完整技术栈
   - 关键架构决策和最佳实践
   - 可借鉴的具体实现
   - 适用场景和限制
```

**步骤 2：官方文档深度研究**

使用 Context7 检索所有技术的官方最佳实践：

```
对于技术栈中的每个技术：
1. context7_resolve-library-id 查找文档
2. context7_query-docs 检索：
   - 官方推荐的项目结构
   - 性能优化指南
   - 安全最佳实践
   - 生产环境配置
   - 与其他技术的集成方式
   - 常见陷阱和反模式
```

**步骤 3：企业级标准与最佳实践研究**

搜索以下权威来源：

```
网络搜索关键词：
- "{开发方向} enterprise best practices 2024 2025"
- "{主要技术} production architecture patterns"
- "{技术栈} scalability patterns"
- "OWASP {主要技术} security guidelines"
- "Google engineering practices {开发方向}"
- "ThoughtWorks technology radar {主要技术}"
- "{开发方向} architecture patterns"
```

**步骤 4：开发方向特定模式研究**

根据开发方向搜索特定模式：

```
如果方向是 SaaS：
- "multi-tenant architecture {主要技术}"
- "SaaS permission system best practices"
- "SaaS subscription management patterns"

如果方向是电商：
- "e-commerce checkout flow patterns"
- "payment integration security best practices"
- "inventory management system architecture"

如果方向是 DeFi：
- "DeFi protocol security best practices"
- "smart contract upgrade patterns"
- "liquidity pool implementation"

如果方向是 NFT 市场：
- "NFT marketplace architecture"
- "ERC721/ERC1155 best practices"
- "IPFS metadata management"
```

#### 5.4 研究输出要求

**必须生成以下研究摘要**：

```markdown
## 研究摘要

### 参考的开源项目
1. **{项目名称}** ({stars} stars)
   - 链接：{github-url}
   - 技术栈：{完整技术栈}
   - 借鉴点：
     - {架构决策}
     - {开发流程}
     - {最佳实践}
   - 适用场景：{为什么适合本项目}

2. **{项目名称}** ...

### 官方文档关键发现
- {技术}: {关键最佳实践}
- {技术}: {关键最佳实践}

### 企业级标准
- {标准来源}: {推荐做法}

### 开发方向特定模式
- {模式名称}: {描述}

### 技术栈集成要点
- {技术A} + {技术B}: {集成方式}
```

### 阶段 6：企业级技能生成

**关键原则：基于深度研究生成项目级规范**

#### 6.1 文件结构

```
.opencode/skills/{skill-name}/
├── SKILL.md                              # 主技能文件（精简版）
└── references/                           # 企业级综合项目规范
    ├── 01-project-structure.md           # 项目结构与组织
    ├── 02-coding-standards.md            # 编码规范
    ├── 03-architecture-patterns.md       # 架构模式 ⭐关键
    ├── 04-data-flow.md                   # 数据流设计 ⭐关键
    ├── 05-security-guidelines.md         # 安全规范
    ├── 06-testing-strategy.md            # 测试策略
    ├── 07-performance-optimization.md    # 性能优化
    ├── 08-development-workflow.md        # 开发工作流
    ├── 09-deployment-operations.md       # 部署与运维
    └── 10-resources.md                   # 参考资源
```

**注意**：文件结构可参考上述模板，但可根据具体项目需求调整。目标是生成能严格约束 AI 按规范开发的文档。

#### 6.2 文档约束要求

每个文档必须包含：

**必须遵守的规则**：
- 明确的 "MUST" 规则（必须遵守）
- 具体的代码示例和实现方式
- 清晰的决策依据（为什么这样做）

**禁止事项**：
- 明确的 "MUST NOT" 规则（禁止的做法）
- 反模式示例和危害说明
- 替代方案建议

**决策检查点**：
- 需要询问用户的场景
- 关键决策的权衡分析
- 风险评估

#### 6.3 SKILL.md 模板

```markdown
---
name: {skill-name}
description: {开发方向} 的 {技术栈} 企业级开发规范，基于 {参考项目数} 个优质开源项目研究
category: {web2/web3}
direction: {开发方向}
tech-stack: {comma-separated list}
references: {reference-count}
quality: enterprise-grade
license: MIT
compatibility: opencode
generated-by: skill-create-skill
generated-at: {timestamp}
---

# {Skill Title}

## 项目概述

- **领域**：{web2/web3}
- **开发方向**：{开发方向}
- **技术栈**：{技术栈}
- **参考项目**：{reference-projects}

## 何时使用此技能

在以下情况下使用此技能：
- 开发 {开发方向} 类型的企业级应用
- 使用 {技术栈} 技术栈
- 需要遵循生产环境最佳实践

## 关键架构决策

### 1. 技术栈选择
- **前端**：{frontend} - {选择理由}
- **后端/合约**：{backend/contract} - {选择理由}
- **数据层**：{data-layer} - {选择理由}

### 2. 架构模式
- {architecture-pattern} - {理由}

### 3. 项目结构
- {structure-approach} - {理由}

## 企业级标准

### 代码质量
- TypeScript 严格模式（如适用）
- ESLint + Prettier 配置
- 提交信息规范 (Conventional Commits)

### 测试要求
- 单元测试覆盖率 > 80%
- 集成测试覆盖关键路径
- E2E 测试覆盖核心用户流程

### 安全要求
- 输入验证
- {web2: XSS/CSRF 防护 / web3: 重入攻击防护}
- 依赖安全检查

## 关键规则 - 必须询问用户

**在面对以下任何情况时，停止并询问用户：**

### 1. 架构变更
- 改变技术栈组合
- 修改架构模式
- 引入新的技术

### 2. 性能优化
- 缓存策略变更
- 代码分割方案
- {web2: 数据库查询优化 / web3: Gas 优化}

### 3. 安全相关
- 认证/授权实现
- 敏感数据处理
- 第三方服务集成
- {web3: 合约升级/权限变更}

### 4. 部署相关
- 环境配置变更
- CI/CD 流程修改
- {web2: 数据库迁移 / web3: 合约部署}

**不要基于假设继续。始终先与用户确认。**

## 参考资料

查看 `references/` 目录获取详细最佳实践：

### 项目结构
- `01-project-structure.md` - 项目组织规范

### 编码规范
- `02-coding-standards.md` - 企业级代码规范

### 架构设计 ⭐
- `03-architecture-patterns.md` - 架构模式和决策
- `04-data-flow.md` - 数据流设计指南

### 工程实践
- `05-security-guidelines.md` - 安全规范
- `06-testing-strategy.md` - 测试策略
- `07-performance-optimization.md` - 性能优化
- `08-development-workflow.md` - 开发工作流
- `09-deployment-operations.md` - 部署与运维

### 参考资源
- `10-resources.md` - 参考的开源项目和学习资源
```

### 阶段 7：验证

在完成之前，验证：

- [ ] YAML 前置元数据有效
- [ ] `name` 与目录名称匹配
- [ ] `name` 遵循命名约定：`^[a-z0-9]+(-[a-z0-9]+)*$`
- [ ] `description` 为 1-1024 个字符
- [ ] 包含 `category` (web2/web3) 元数据
- [ ] 包含 `direction` (开发方向) 元数据
- [ ] `references/` 目录存在所有必需文件
- [ ] `03-architecture-patterns.md` 包含架构决策和模式
- [ ] `04-data-flow.md` 包含数据流设计
- [ ] 至少引用了 2-3 个优质开源项目
- [ ] "必须遵守的规则"部分全面
- [ ] "禁止事项"部分全面
- [ ] "必须询问用户"部分全面

### 阶段 8：用户确认

呈现生成的技能结构：

```
✅ 企业级技能已创建：{skill-name}

📁 位置：.opencode/skills/{skill-name}/
🌐 领域：{web2/web3}
🎯 开发方向：{开发方向}
🔧 技术栈：{技术栈}
📚 参考项目：{reference-projects}

📄 文件：
   - SKILL.md（精简版 - 快速参考）
   - references/01-project-structure.md
   - references/02-coding-standards.md
   - references/03-architecture-patterns.md ⭐ 核心
   - references/04-data-flow.md ⭐ 核心
   - references/05-security-guidelines.md
   - references/06-testing-strategy.md
   - references/07-performance-optimization.md
   - references/08-development-workflow.md
   - references/09-deployment-operations.md
   - references/10-resources.md

⚠️  重要提示：
   - 此技能基于 {reference-count} 个优质开源项目深度研究
   - 专为 {开发方向} 类型的企业级应用设计
   - 技术栈组合的综合最佳实践
   - 严格执行"必须询问用户"规则

🚀 使用方法：skill("{skill-name}")
```

## 参考文件模板

### 01-project-structure.md

```markdown
# 项目结构指南

## 技术栈组合
- 领域：{web2/web3}
- 开发方向：{开发方向}
- 核心技术栈：{技术栈}

## 目录组织（基于 {参考项目名称}）

```
{推荐结构}
```

## 设计原则

### 1. 关注点分离
...

### 2. 模块边界
...

### 3. 可测试性
...

## 文件命名约定

- {约定 1}
- {约定 2}

## 必须遵守的规则

- ✅ **MUST**: {规则}
- ✅ **MUST**: {规则}

## 禁止事项

- ❌ **MUST NOT**: {反模式}
- ❌ **MUST NOT**: {反模式}

## 参考实现
- [{项目名称}]({github-url}) - {key-insight}
```

### 02-coding-standards.md

```markdown
# 企业级编码规范

## 技术栈特定规范

### {Main Framework}
...

### {State Management}
...

### {Data Layer}
...

## 命名约定

### 变量
- {convention}

### 函数
- {convention}

### 组件
- {convention}

### 文件
- {convention}

## 类型安全（如适用）

- {rule 1}
- {rule 2}

## 代码审查清单

- [ ] 类型安全
- [ ] 错误处理
- [ ] 性能考虑
- [ ] 安全考虑
- [ ] 测试覆盖

## 必须遵守的规则

- ✅ **MUST**: {规则}

## 禁止事项

- ❌ **MUST NOT**: {反模式}
```

### 03-architecture-patterns.md

```markdown
# 架构模式指南

## 技术栈概述
- 领域：{web2/web3}
- 开发方向：{开发方向}
- 核心技术栈：{完整技术栈}

## 架构决策记录 (ADR)

### ADR 1: 技术栈选择
**背景**：...
**决策**：...
**后果**：...

### ADR 2: 架构模式
**背景**：...
**决策**：...
**后果**：...

## 技术栈集成模式

### 模式 1: {Pattern Name}
**场景**：...
**实现**：
```typescript
// 展示技术栈如何协同工作
```
**参考**：{开源项目名称}

### 模式 2: {Pattern Name}
...

## 必须遵守的规则

- ✅ **MUST**: {架构规则}

## 禁止事项

- ❌ **MUST NOT**: {架构反模式}

## 参考实现
- [{项目名称}]({github-url}) - {architecture-insight}
```

### 04-data-flow.md

```markdown
# 数据流设计指南

## 数据分类

### 服务端状态（Web2）/ 链上状态（Web3）
- 定义：...
- 管理工具：...
- 缓存策略：...

### 客户端状态
- 定义：...
- 管理工具：...
- 使用场景：...

### URL 状态
- 定义：...
- 管理方案：...

## 数据流模式

### 模式 1: 数据获取
```typescript
// 展示数据获取的完整流程
```

### 模式 2: 状态同步
```typescript
// 展示状态同步机制
```

### 模式 3: 错误处理
...

## 缓存策略

### 服务端缓存（Web2）
...

### 客户端缓存
...

## 必须遵守的规则

- ✅ **MUST**: {数据流规则}

## 禁止事项

- ❌ **MUST NOT**: {数据流反模式}

## 参考实现
- [{项目名称}]({github-url}) - {data-flow-insight}
```

### 05-security-guidelines.md

```markdown
# 安全规范

## 认证与授权

### {Auth Solution}
...

## 输入验证

### 表单验证
...

### API 验证
...

## 常见安全威胁

### {Web2: XSS/CSRF/SQL注入 / Web3: 重入攻击/权限漏洞}
...

## 敏感数据处理

### 环境变量
...

### 密钥管理
...

## 必须遵守的规则

- ✅ **MUST**: {安全规则}

## 禁止事项

- ❌ **MUST NOT**: {安全反模式}

## 参考
- OWASP Security Guidelines
- {开源项目} 安全实践
```

### 06-testing-strategy.md

```markdown
# 测试策略

## 测试金字塔

### 单元测试（70%）
- 工具：{testing-framework}
- 覆盖目标：...
- 要求：...

### 集成测试（20%）
- 工具：...
- 覆盖目标：...

### E2E 测试（10%）
- 工具：...
- 覆盖目标：...

## 测试组织

```
{测试目录结构}
```

## Mock 策略

### API Mock
...

### 状态 Mock
...

## 必须遵守的规则

- ✅ **MUST**: {测试规则}

## 禁止事项

- ❌ **MUST NOT**: {测试反模式}

## 参考实现
- [{项目名称}]({github-url}) - {testing-insight}
```

### 07-performance-optimization.md

```markdown
# 性能优化指南

## 加载性能

### 代码分割
...

### 懒加载
...

### 预加载策略
...

## 运行时性能

### 渲染优化
...

### 状态更新优化
...

### 内存管理
...

## {Web2: 网络优化 / Web3: 链上优化}

### 请求优化
...

### 缓存策略
...

## 监控指标

### {Web2: Core Web Vitals / Web3: Gas 效率}
...

## 必须遵守的规则

- ✅ **MUST**: {性能规则}

## 禁止事项

- ❌ **MUST NOT**: {性能反模式}

## 参考
- {开源项目} 性能优化实践
```

### 08-development-workflow.md

```markdown
# 开发工作流

## Git 工作流

### 分支策略
...

### 提交规范
...

## 代码审查

### PR 模板
...

### 审查清单
...

## CI/CD 流程

### 持续集成
...

### 持续部署
...

## 环境管理

### 环境配置
...

### 密钥管理
...

## 必须遵守的规则

- ✅ **MUST**: {工作流规则}

## 禁止事项

- ❌ **MUST NOT**: {工作流反模式}

## 参考
- {开源项目} 工作流实践
```

### 09-deployment-operations.md

```markdown
# 部署与运维

## 部署策略

### 平台：{deployment-platform}
...

## 监控与日志

### 应用监控
...

### 错误追踪
...

### 日志管理
...

## 备份与恢复

### {Web2: 数据库备份 / Web3: 合约状态备份}
...

### 灾难恢复
...

## 扩展策略

### 水平扩展
...

### 垂直扩展
...

## 必须遵守的规则

- ✅ **MUST**: {部署规则}

## 禁止事项

- ❌ **MUST NOT**: {部署反模式}

## 参考
- {开源项目} 运维实践
```

### 10-resources.md

```markdown
# 参考资源

## 研究的开源项目

### 1. {项目名称} ({stars} ⭐)
- **链接**：{github-url}
- **技术栈**：{stack}
- **借鉴点**：
  - {insight 1}
  - {insight 2}
- **适用场景**：{use-case}

### 2. {项目名称} ...

## 官方文档

- {技术}: {doc-url}
- {技术}: {doc-url}

## 企业级标准

- Google Engineering Practices
- ThoughtWorks Technology Radar
- OWASP Security Guidelines

## 学习资源

### 文章
- {article-title}: {url}

### 视频
- {video-title}: {url}

### 书籍
- {book-title}
```

## 示例工作流

### 用户请求
> "我想创建一个以太坊 NFT 市场的开发技能"

### 技能流程

1. **领域选择**：用户选择 "Web3"
2. **开发方向**：用户选择 "NFT市场"
3. **产品内容描述**：
   - 核心功能：NFT 铸造、交易、拍卖、版税
   - 目标用户：数字艺术家和收藏家
   - 规模预期：1000+ 用户，日活 100+
   - 特殊需求：支持 ERC721 和 ERC1155，需要版税功能
4. **AI 推荐技术栈组合**（5-8 个方案）：
   - 方案 1: Hardhat + Next.js + wagmi + The Graph
   - 方案 2: Foundry + Next.js + wagmi + Goldsky
   - 方案 3: Hardhat + React + ethers.js + 自建索引
   - ...
5. **用户选择**：方案 1
6. **深度研究**：
   - GitHub 搜索："NFT marketplace hardhat nextjs github stars:>1000"
   - 分析项目：Zora、Rarible、OpenSea 开源组件等
   - Context7 检索：Hardhat、wagmi、Next.js 官方文档
   - 搜索："NFT marketplace security best practices"
   - 搜索："ERC721 ERC1155 best practices"
7. **生成研究摘要**：
   - 参考项目：Zora Protocol (5k+ stars)、Rarible Protocol
   - 关键发现：版税实现模式、元数据存储方案、合约安全实践
8. **生成技能文件**：
   - SKILL.md（精简版）
   - references/01-project-structure.md
   - references/02-coding-standards.md
   - references/03-architecture-patterns.md（NFT 市场架构）
   - references/04-data-flow.md（链上数据流）
   - references/05-security-guidelines.md（合约安全）
   - references/06-testing-strategy.md（合约测试）
   - references/07-performance-optimization.md（Gas 优化）
   - references/08-development-workflow.md
   - references/09-deployment-operations.md（合约部署）
   - references/10-resources.md
9. **验证**：检查所有必需文件、引用至少 2 个开源项目
10. **确认**：向用户呈现完成的技能

## 注意事项

- **项目级规范导向**：生成的是完整技术栈组合的项目级规范，不是单个技术的独立文档
- **企业级标准**：所有建议必须符合生产环境要求
- **深度研究**：必须检索与领域+方向+技术栈高度匹配的优质开源项目，禁止瞎写
- **开发方向结合**：根据具体业务场景（博客/DApp/交易所等）调整架构建议
- **参考项目引用**：每个关键建议都应有开源项目支撑
- **解耦架构**：SKILL.md 精简，详细内容在 references/
- **严格执行**："必须遵守的规则"、"禁止事项"和"必须询问用户"规则
- **Web2/Web3 差异**：
  - Web2：关注数据库、API、服务器性能
  - Web3：关注智能合约、链上数据、Gas 优化、钱包集成
