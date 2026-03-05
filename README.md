# 🤖 Agent Projects - 智能Agent项目集群

<div align="center">

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3%2B-blue)](https://www.typescriptlang.org/)
[![LangChain](https://img.shields.io/badge/LangChain-0.1%2B-green)](https://github.com/langchain-ai/langchain)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**基于业界主流框架的三个生产级智能Agent系统**

[English](./README_EN.md) | 简体中文

</div>

---

## 📖 目录

- [项目概览](#项目概览)
- [快速开始](#快速开始)
- [项目架构](#项目架构)
- [技术栈](#技术栈)
- [开发指南](#开发指南)
- [部署指南](#部署指南)
- [API文档](#api文档)
- [测试](#测试)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

---

## 📋 项目概览

本项目集群包含三个独立的智能Agent系统，均基于**LangChain**、**Claude SDK**、**OpenAI Agents SDK**等业界主流框架开发，遵循生产就绪标准。

### 🏠 1. SmartHome Agent - 智能家居设备控制

**定位**: 统一智能家居控制中心

**核心能力**:
- 🔌 **设备管理**: 自动发现、多协议支持（WiFi/Zigbee/BT/Matter）
- 🎬 **场景编排**: 预设场景、自定义场景、智能触发
- ⚡ **自动化规则**: 基于时间/传感器/位置的条件触发
- 📊 **能耗监控**: 实时统计、历史分析、节能建议
- 🗣️ **自然语言控制**: 语音/文本指令理解

**技术亮点**:
- 集成Home Assistant生态
- LangGraph工作流编排
- 边缘计算优先架构

**快速开始**:
```bash
cd smart-home-agent
npm install
npm run dev
```

**文档**: [PRD](./smart-home-agent/PRD.md) | [架构设计](./smart-home-agent/ARCHITECTURE.md) | [API文档](./smart-home-agent/API.md)

---

### 🍳 2. ChefMaster Agent - 智能菜谱助手

**定位**: 全能厨房助手与营养规划师

**核心能力**:
- 🔍 **智能搜索**: 向量搜索、多维度过滤
- 🤖 **AI生成**: 根据食材自动生成菜谱
- 🥗 **营养分析**: 卡路里计算、营养成分分析
- 🎙️ **烹饪指导**: 实时语音步骤指导
- 📝 **饮食记录**: 拍照识别、卡路里追踪

**技术亮点**:
- Pinecone向量数据库
- Claude 3.5 Sonnet增强理解
- 多模态输入（图片/语音/文本）

**快速开始**:
```bash
cd chef-master-agent
npm install
npm run dev
```

**文档**: [PRD](./chef-master-agent/PRD.md) | [架构设计](./chef-master-agent/ARCHITECTURE.md) | [API文档](./chef-master-agent/API.md)

---

### 🧭 3. LifeCompass Agent - 个人生活助理

**定位**: 日常生活查询与提醒中心

**核心能力**:
- 📅 **黄历查询**: 农历、宜忌、节气、神煞
- ☀️ **天气预报**: 实时天气、7天预报、生活指数
- 📆 **日程管理**: 日历、提醒、待办事项
- 🎯 **习惯养成**: 打卡追踪、统计报告
- ⏰ **智能提醒**: 主动提醒、重复提醒

**技术亮点**:
- Chinese Calendar农历库
- Open-Meteo免费天气API
- BullMQ任务调度

**快速开始**:
```bash
cd life-compass-agent
npm install
npm run dev
```

**文档**: [PRD](./life-compass-agent/PRD.md) | [架构设计](./life-compass-agent/ARCHITECTURE.md) | [API文档](./life-compass-agent/API.md)

---

## 🚀 快速开始

### 前置要求

- **Node.js**: >= 18.0.0
- **npm**: >= 9.0.0 或 **pnpm**: >= 8.0.0
- **Git**: >= 2.0.0
- **Docker**: >= 24.0.0 (可选，用于本地服务)

### 环境变量配置

创建 `.env` 文件：

```bash
# LLM API Keys
OPENAI_API_KEY=sk-xxx
ANTHROPIC_API_KEY=sk-ant-xxx

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/agent
REDIS_URL=redis://localhost:6379

# Vector DB (Pinecone)
PINECONE_API_KEY=xxx
PINECONE_ENVIRONMENT=us-east-1

# Home Assistant (SmartHome Agent)
HOME_ASSISTANT_URL=http://homeassistant.local:8123
HOME_ASSISTANT_TOKEN=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Security
JWT_SECRET=your-super-secret-key
ENCRYPTION_KEY=your-32-char-encryption-key
```

### 安装依赖

```bash
# 克隆仓库
git clone https://github.com/DaimaRuge/agent-projects.git
cd agent-projects

# 安装所有项目依赖
npm run install:all

# 或单独安装
cd smart-home-agent && npm install
cd ../chef-master-agent && npm install
cd ../life-compass-agent && npm install
```

### 启动开发服务器

```bash
# 启动所有服务
npm run dev:all

# 或单独启动
cd smart-home-agent && npm run dev    # http://localhost:3001
cd chef-master-agent && npm run dev   # http://localhost:3002
cd life-compass-agent && npm run dev  # http://localhost:3003
```

### 使用Docker Compose

```bash
# 启动所有服务
docker-compose up -d

# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down
```

---

## 🏗️ 项目架构

### 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                     客户端层                              │
│  Web App │ Mobile App │ Desktop App │ CLI │ Voice Assistant │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│                    API Gateway                           │
│  Nginx / Traefik (反向代理 + SSL + 限流)                │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│                   Agent 层                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ SmartHome    │  │ ChefMaster   │  │ LifeCompass  │ │
│  │   Agent      │  │   Agent      │  │   Agent      │ │
│  │  (LangChain) │  │ (Claude SDK) │  │  (Swarm)     │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│                    服务层                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  LLM服务     │  │  向量服务    │  │  消息队列    │ │
│  │  (OpenAI)    │  │  (Pinecone)  │  │  (BullMQ)    │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  数据库      │  │  缓存        │  │  文件存储    │ │
│  │ (PostgreSQL) │  │  (Redis)     │  │  (MinIO)     │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│                  外部集成层                              │
│  Home Assistant │ Weather APIs │ Recipe APIs │ etc.    │
└─────────────────────────────────────────────────────────┘
```

### 共享基础设施

| 组件 | 技术 | 用途 |
|-----|------|------|
| **API Gateway** | Kong / Nginx | 统一入口、认证、限流 |
| **Service Mesh** | Istio (可选) | 服务间通信、可观测性 |
| **Monitoring** | Prometheus + Grafana | 指标收集、可视化 |
| **Logging** | ELK Stack / Loki | 日志聚合、分析 |
| **Tracing** | Jaeger / Zipkin | 分布式追踪 |
| **Secrets** | HashiCorp Vault | 密钥管理 |

---

## 💻 技术栈

### 核心框架

| 框架 | 版本 | 用途 |
|-----|------|------|
| [LangChain](https://github.com/langchain-ai/langchain) | 0.1.0+ | Agent核心框架 |
| [LangGraph](https://github.com/langchain-ai/langgraph) | 0.0.20+ | 工作流编排 |
| [Claude SDK](https://github.com/anthropics/claude-agent-sdk) | latest | Anthropic官方SDK |
| [OpenAI Swarm](https://github.com/openai/swarm) | latest | 多agent协作 |

### 前端技术

| 技术 | 版本 | 用途 |
|-----|------|------|
| [Next.js](https://nextjs.org/) | 14.0+ | React框架 |
| [React](https://react.dev/) | 18.2+ | UI库 |
| [TypeScript](https://www.typescriptlang.org/) | 5.3+ | 类型系统 |
| [Tailwind CSS](https://tailwindcss.com/) | 3.3+ | 样式框架 |
| [Zustand](https://github.com/pmndrs/zustand) | 4.4+ | 状态管理 |

### 后端技术

| 技术 | 版本 | 用途 |
|-----|------|------|
| [Fastify](https://fastify.dev/) | 4.25+ | Web框架 |
| [Prisma](https://www.prisma.io/) | 5.7+ | ORM |
| [BullMQ](https://docs.bullmq.io/) | 5.0+ | 任务队列 |
| [Socket.io](https://socket.io/) | 4.6+ | 实时通信 |

### 数据存储

| 技术 | 版本 | 用途 |
|-----|------|------|
| [PostgreSQL](https://www.postgresql.org/) | 15+ | 关系数据库 |
| [Redis](https://redis.io/) | 7+ | 缓存、队列 |
| [Pinecone](https://www.pinecone.io/) | latest | 向量数据库 |
| [MinIO](https://min.io/) | latest | 对象存储 |

### DevOps

| 技术 | 用途 |
|-----|------|
| [Docker](https://www.docker.com/) | 容器化 |
| [Kubernetes](https://kubernetes.io/) | 容器编排 |
| [GitHub Actions](https://github.com/features/actions) | CI/CD |
| [Terraform](https://www.terraform.io/) | 基础设施即代码 |

---

## 📚 开发指南

### 代码规范

```bash
# 运行ESLint
npm run lint

# 格式化代码
npm run format

# 类型检查
npm run type-check
```

### Git提交规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: 添加新功能
fix: 修复bug
docs: 文档更新
style: 代码格式调整
refactor: 代码重构
test: 测试相关
chore: 构建/工具链相关
```

### 分支策略

```
main        # 生产分支
├── develop # 开发分支
│   ├── feature/smarthome-device-control
│   ├── feature/chefmaster-recipe-gen
│   └── feature/lifecompass-calendar
└── hotfix  # 紧急修复
```

---

## 🚢 部署指南

### Docker部署

```bash
# 构建镜像
docker build -t agent-projects:latest .

# 运行容器
docker run -d \
  -p 3000:3000 \
  -e DATABASE_URL=xxx \
  -e REDIS_URL=xxx \
  agent-projects:latest
```

### Kubernetes部署

```bash
# 应用配置
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secrets.yaml
kubectl apply -f k8s/deployments/
kubectl apply -f k8s/services/
kubectl apply -f k8s/ingress.yaml
```

### 云平台部署

支持一键部署到：
- [Vercel](https://vercel.com/) (推荐前端)
- [Railway](https://railway.app/) (推荐后端)
- [AWS](https://aws.amazon.com/)
- [Google Cloud](https://cloud.google.com/)
- [Azure](https://azure.microsoft.com/)

---

## 📖 API文档

### OpenAPI规范

每个Agent都有独立的OpenAPI文档：

- SmartHome Agent: http://localhost:3001/api/docs
- ChefMaster Agent: http://localhost:3002/api/docs
- LifeCompass Agent: http://localhost:3003/api/docs

### 认证

所有API使用JWT认证：

```bash
# 获取token
POST /api/auth/login
{
  "email": "user@example.com",
  "password": "password"
}

# 使用token
Authorization: Bearer <your-jwt-token>
```

### 速率限制

- 普通用户: 100 requests/minute
- 付费用户: 1000 requests/minute

---

## 🧪 测试

### 单元测试

```bash
npm run test
npm run test:coverage
```

### 集成测试

```bash
npm run test:integration
```

### E2E测试

```bash
npm run test:e2e
```

### 性能测试

```bash
npm run test:performance
```

---

## 🤝 贡献指南

我们欢迎所有形式的贡献！

### 如何贡献

1. Fork本仓库
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建Pull Request

### 代码审查

所有PR都需要至少一位维护者的审查。

### 问题反馈

- [GitHub Issues](https://github.com/DaimaRuge/agent-projects/issues)
- [Discord社区](https://discord.gg/clawd)

---

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

---

## 🙏 致谢

感谢以下开源项目：

- [LangChain](https://github.com/langchain-ai/langchain)
- [Home Assistant](https://github.com/home-assistant/core)
- [OpenAI](https://github.com/openai)
- [Anthropic](https://github.com/anthropics)

---

## 📞 联系方式

- **项目负责人**: 杜群
- **Email**: daimaruge@example.com
- **GitHub**: [@DaimaRuge](https://github.com/DaimaRuge)

---

<div align="center">

**如果这个项目对你有帮助，请给一个 ⭐️ Star！**

Made with ❤️ by DaimaRuge

</div>
