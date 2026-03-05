# Agent 项目集群

基于业界主流框架的三个智能Agent项目

## 📋 项目概览

本项目集群包含三个独立的智能Agent系统，均基于业界主流框架开发：

### 1. 🏠 SmartHome Agent - 智能家居设备控制
- **定位**: 统一智能家居控制中心
- **核心能力**: 设备发现、场景编排、自动化控制、能耗管理
- **技术栈**: LangChain + LangGraph + Home Assistant

### 2. 🍳 ChefMaster Agent - 智能菜谱助手
- **定位**: 全能厨房助手与营养规划师
- **核心能力**: 菜谱查询、营养分析、菜谱生成、烹饪指导
- **技术栈**: Claude Agent SDK + Vector DB + Recipe APIs

### 3. 🌅 LifeCompass Agent - 个人生活助理
- **定位**: 日常生活查询与提醒中心
- **核心能力**: 黄历查询、天气预报、节气提醒、日程管理、习惯追踪
- **技术栈**: LangChain + OpenAI Swarm + Multi-Agent

## 🎯 开发原则

### 框架选择原则
1. **主流性**: 使用LangChain、Claude SDK、OpenAI Agents SDK等业界认可框架
2. **可扩展**: 模块化设计，易于添加新功能
3. **生产就绪**: 考虑部署、监控、日志、错误处理
4. **类型安全**: TypeScript/Python类型提示，减少运行时错误

### 架构设计原则
1. **单一职责**: 每个Agent专注于特定领域
2. **工具化**: 能力封装为可复用的Tools
3. **可测试**: 每个组件可独立测试
4. **可观测**: 完善的日志和监控

## 📁 项目结构

```
agent-projects/
├── README.md                    # 本文档
├── docs/                        # 共享文档
│   ├── architecture/            # 架构设计
│   ├── design-patterns/         # 设计模式
│   └── deployment/              # 部署指南
├── smart-home-agent/           # 智能家居Agent
│   ├── PRD.md                  # 产品需求文档
│   ├── ARCHITECTURE.md         # 架构设计
│   ├── TECH_STACK.md           # 技术选型
│   └── src/                    # 源代码
├── chef-master-agent/          # 菜谱Agent
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── TECH_STACK.md
│   └── src/
└── life-compass-agent/         # 生活助理Agent
    ├── PRD.md
    ├── ARCHITECTURE.md
    ├── TECH_STACK.md
    └── src/
```

## 🚀 开发路线图

### Phase 1: 基础架构 (Week 1-2)
- [ ] 搭建项目脚手架
- [ ] 配置开发环境
- [ ] 实现基础Agent框架
- [ ] 集成核心工具

### Phase 2: 核心功能 (Week 3-4)
- [ ] 实现各Agent核心能力
- [ ] 开发UI界面
- [ ] 集成测试

### Phase 3: 优化与部署 (Week 5-6)
- [ ] 性能优化
- [ ] 生产部署
- [ ] 文档完善

## 📚 参考资源

### 主流框架
- [LangChain](https://github.com/langchain-ai/langchain) - Agent工程平台
- [LangGraph](https://github.com/langchain-ai/langgraph) - Agent工作流编排
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk) - Anthropic官方SDK
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - OpenAI官方框架
- [LlamaIndex](https://github.com/run-llama/LlamaIndexTS) - TypeScript数据框架

### 技能市场
- [ClawHub](https://clawhub.com) - Agent技能市场

### 开源参考
- [Home Assistant](https://github.com/home-assistant/core) - 智能家居平台
- [Recipe-Search-API](https://github.com) - 菜谱搜索API
- [Chinese-Calendar](https://github.com) - 中国农历库

## 👥 团队协作

- **产品负责人**: 杜群
- **开发**: Claude AI + 人工协作
- **开始时间**: 2026-03-05

## 📝 更新日志

- 2026-03-05: 项目启动，创建基础文档结构
