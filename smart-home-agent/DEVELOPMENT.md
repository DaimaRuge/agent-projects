# SmartHome Agent - 开发指南

**版本**: v1.0  
**更新时间**: 2026-03-05

---

## 📋 目录

- [环境准备](#环境准备)
- [项目结构](#项目结构)
- [核心概念](#核心概念)
- [开发流程](#开发流程)
- [最佳实践](#最佳实践)
- [常见问题](#常见问题)

---

## 环境准备

### 必备工具

```bash
# Node.js >= 18.0.0
node --version

# npm >= 9.0.0 或 pnpm >= 8.0.0
npm --version

# Git
git --version

# Docker (可选)
docker --version
```

### 安装依赖

```bash
cd smart-home-agent

# 使用npm
npm install

# 或使用pnpm (推荐)
pnpm install
```

### 环境变量

创建 `.env.local` 文件：

```bash
# LLM API Keys
OPENAI_API_KEY=sk-xxx
ANTHROPIC_API_KEY=sk-ant-xxx

# Home Assistant
HOME_ASSISTANT_URL=http://homeassistant.local:8123
HOME_ASSISTANT_TOKEN=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/smarthome
REDIS_URL=redis://localhost:6379

# Security
JWT_SECRET=your-super-secret-key
ENCRYPTION_KEY=your-32-char-encryption-key

# Optional
LOG_LEVEL=debug
NODE_ENV=development
```

---

## 项目结构

```
smart-home-agent/
├── src/
│   ├── core/                    # 核心Agent代码
│   │   ├── SmartHomeAgent.ts    # Agent主类
│   │   ├── NLUProcessor.ts      # 自然语言处理
│   │   └── Planner.ts           # 任务规划器
│   │
│   ├── tools/                   # LangChain工具
│   │   ├── DeviceControlTool.ts # 设备控制工具
│   │   ├── SceneTool.ts         # 场景管理工具
│   │   ├── EnergyTool.ts        # 能耗监控工具
│   │   └── AutomationTool.ts    # 自动化规则工具
│   │
│   ├── services/                # 业务服务
│   │   ├── DeviceManager.ts     # 设备管理服务
│   │   ├── SceneService.ts      # 场景服务
│   │   ├── EnergyService.ts     # 能耗服务
│   │   └── AutomationService.ts # 自动化服务
│   │
│   ├── integrations/            # 外部集成
│   │   ├── homeassistant/       # Home Assistant集成
│   │   ├── zigbee/              # Zigbee设备支持
│   │   └── matter/              # Matter协议支持
│   │
│   ├── api/                     # API路由
│   │   ├── routes/
│   │   │   ├── devices.ts       # 设备API
│   │   │   ├── scenes.ts        # 场景API
│   │   │   └── automations.ts   # 自动化API
│   │   └── middleware/
│   │       ├── auth.ts          # 认证中间件
│   │       └── ratelimit.ts     # 限流中间件
│   │
│   ├── models/                  # 数据模型
│   │   ├── Device.ts
│   │   ├── Scene.ts
│   │   └── Automation.ts
│   │
│   ├── utils/                   # 工具函数
│   │   ├── logger.ts
│   │   ├── cache.ts
│   │   └── helpers.ts
│   │
│   └── config/                  # 配置文件
│       ├── database.ts
│       ├── redis.ts
│       └── llm.ts
│
├── tests/                       # 测试文件
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/                        # 文档
│   ├── API.md
│   └── ARCHITECTURE.md
│
├── docker/                      # Docker配置
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── package.json
├── tsconfig.json
├── .env.example
└── README.md
```

---

## 核心概念

### 1. Agent架构

SmartHome Agent基于LangChain构建，采用ReAct（Reasoning + Acting）模式：

```typescript
// src/core/SmartHomeAgent.ts

import { ChatOpenAI } from "@langchain/openai";
import { AgentExecutor, createOpenAIFunctionsAgent } from "langchain/agents";
import { BufferMemory } from "langchain/memory";

export class SmartHomeAgent {
  private llm: ChatOpenAI;
  private tools: Tool[];
  private memory: BufferMemory;
  private agent: AgentExecutor;

  constructor(config: AgentConfig) {
    this.llm = new ChatOpenAI({
      modelName: config.model || "gpt-4",
      temperature: 0.1,
    });

    this.tools = [
      new DeviceControlTool(),
      new SceneTool(),
      new EnergyTool(),
    ];

    this.memory = new BufferMemory({
      returnMessages: true,
      memoryKey: "chat_history",
    });

    this.initializeAgent();
  }

  async chat(input: string): Promise<AgentResponse> {
    const result = await this.agent.invoke({ input });
    return {
      success: true,
      message: result.output,
      actions: this.extractActions(result),
    };
  }
}
```

### 2. 工具（Tools）

每个工具封装一个特定能力：

```typescript
// src/tools/DeviceControlTool.ts

import { Tool } from "@langchain/core/tools";
import { z } from "zod";

export class DeviceControlTool extends Tool {
  name = "device_control";
  description = "控制智能家居设备";

  schema = z.object({
    action: z.enum(["turn_on", "turn_off", "set_brightness", "set_temperature"]),
    device_name: z.string(),
    params: z.record(z.any()).optional(),
  });

  async _call(input: z.infer<typeof this.schema>): Promise<string> {
    const device = await this.deviceManager.findDevice(input.device_name);
    
    if (!device) {
      return `未找到设备: ${input.device_name}`;
    }

    await this.deviceManager.executeAction(
      device.id,
      input.action,
      input.params || {}
    );

    return `成功执行: ${input.action} on ${device.name}`;
  }
}
```

### 3. 设备管理器

统一管理所有设备：

```typescript
// src/services/DeviceManager.ts

export class DeviceManager {
  private devices: Map<string, Device>;
  private haClient: HomeAssistantClient;

  async discoverDevices(): Promise<Device[]> {
    const entities = await this.haClient.getAllEntities();
    
    return entities
      .filter(entity => this.isControllable(entity))
      .map(entity => this.mapToDevice(entity));
  }

  async executeAction(
    deviceId: string,
    action: string,
    params: Record<string, any>
  ): Promise<ActionResult> {
    const device = this.devices.get(deviceId);
    
    if (!device) {
      throw new Error(`Device ${deviceId} not found`);
    }

    // 验证动作
    if (!this.isActionSupported(device, action)) {
      throw new Error(`Action ${action} not supported for ${device.name}`);
    }

    // 执行动作
    const result = await this.haClient.callService(
      this.getServiceDomain(device),
      action,
      { entity_id: device.entityId, ...params }
    );

    // 更新状态
    device.state = result.new_state;

    // 记录日志
    await this.logAction(device, action, params);

    return result;
  }

  subscribeToDeviceState(
    deviceId: string,
    callback: (state: DeviceState) => void
  ): () => void {
    return this.haClient.subscribeToStateChanges(
      deviceId,
      (event) => callback(event.new_state)
    );
  }
}
```

---

## 开发流程

### 1. 创建新工具

```typescript
// src/tools/CustomTool.ts

import { Tool } from "@langchain/core/tools";
import { z } from "zod";

export class CustomTool extends Tool {
  name = "custom_tool";
  description = "自定义工具描述";

  schema = z.object({
    param1: z.string(),
    param2: z.number().optional(),
  });

  async _call(input: z.infer<typeof this.schema>): Promise<string> {
    // 实现工具逻辑
    return "执行结果";
  }
}
```

### 2. 添加新设备类型

```typescript
// src/models/Device.ts

export enum DeviceType {
  LIGHT = 'light',
  AIR_CONDITIONER = 'ac',
  TELEVISION = 'tv',
  CURTAIN = 'curtain',
  CUSTOM = 'custom', // 新增类型
}

export interface Device {
  id: string;
  name: string;
  type: DeviceType;
  brand: string;
  model: string;
  capabilities: Capability[];
  state: DeviceState;
}
```

### 3. 集成新协议

```typescript
// src/integrations/custom/CustomProtocol.ts

export class CustomProtocolIntegration {
  async discover(): Promise<DiscoveredDevice[]> {
    // 发现设备
  }

  async control(deviceId: string, action: string, params: any): Promise<any> {
    // 控制设备
  }

  async getState(deviceId: string): Promise<DeviceState> {
    // 获取状态
  }
}
```

---

## 最佳实践

### 1. 错误处理

```typescript
try {
  const result = await agent.chat(input);
  return result;
} catch (error) {
  if (error instanceof DeviceOfflineError) {
    return {
      success: false,
      message: "设备离线，请检查网络连接",
    };
  }
  
  logger.error('Agent execution failed', { error, input });
  throw error;
}
```

### 2. 日志记录

```typescript
import { logger } from '@/utils/logger';

logger.info('Device controlled', {
  deviceId: 'device_001',
  action: 'turn_on',
  userId: 'user_123',
  executionTime: 234,
});
```

### 3. 缓存策略

```typescript
// 设备列表缓存
const devices = await cache.getOrSet(
  'devices:list',
  () => deviceManager.getAllDevices(),
  60 // 60秒TTL
);

// 设备状态缓存
const state = await cache.getOrSet(
  `device:state:${deviceId}`,
  () => deviceManager.getState(deviceId),
  5 // 5秒TTL
);
```

### 4. 并发控制

```typescript
import PQueue from 'p-queue';

const deviceQueue = new PQueue({ concurrency: 5 });

async function controlDevice(deviceId: string, action: string) {
  return deviceQueue.add(() => 
    deviceManager.executeAction(deviceId, action)
  );
}
```

---

## 常见问题

### Q1: 设备无法发现？

**解决方案**:
1. 检查Home Assistant是否运行
2. 确认设备在同一局域网
3. 检查API Token是否有效

```bash
# 测试Home Assistant连接
curl -H "Authorization: Bearer <token>" \
  http://homeassistant.local:8123/api/
```

### Q2: Agent响应慢？

**优化建议**:
1. 使用更快的LLM模型（如GPT-4o-mini）
2. 启用Redis缓存
3. 减少工具调用次数

### Q3: 如何添加新设备类型？

**步骤**:
1. 在 `DeviceType` 枚举中添加新类型
2. 创建对应的Capability接口
3. 在DeviceManager中添加支持逻辑
4. 更新UI组件

---

## 测试

### 单元测试

```bash
npm run test
```

### 集成测试

```bash
npm run test:integration
```

### 覆盖率报告

```bash
npm run test:coverage
```

---

## 部署

### Docker

```bash
docker build -t smarthome-agent .
docker run -p 3001:3001 smarthome-agent
```

### Kubernetes

```bash
kubectl apply -f k8s/
```

---

**文档版本**: v1.0  
**最后更新**: 2026-03-05
