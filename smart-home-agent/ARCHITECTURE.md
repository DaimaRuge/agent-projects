# SmartHome Agent - 架构设计文档

**版本**: v1.0  
**更新时间**: 2026-03-05

---

## 1. 架构概览

### 1.1 设计原则

1. **本地优先 (Local-First)**
   - 核心逻辑在本地运行
   - 敏感数据不离开本地网络
   - 云服务仅用于增强功能

2. **模块化 (Modular)**
   - 每个功能独立模块
   - 插件化设备支持
   - 易于扩展和维护

3. **可观测性 (Observability)**
   - 完善的日志系统
   - 性能监控
   - 错误追踪

4. **渐进式 (Progressive)**
   - 从简单功能开始
   - 逐步增加复杂度
   - 保持向后兼容

### 1.2 技术栈选型

| 层级 | 技术选型 | 理由 |
|-----|---------|------|
| **Agent框架** | LangChain + LangGraph | 业界标准，生态丰富，支持复杂工作流 |
| **语言** | TypeScript/Node.js | 类型安全，异步支持好，生态完善 |
| **LLM** | OpenAI GPT-4 / Claude 3.5 | 理解能力强，支持Function Calling |
| **设备集成** | Home Assistant | 支持最多设备，社区活跃 |
| **消息队列** | Redis + BullMQ | 轻量级，支持任务调度 |
| **数据库** | SQLite (开发) / PostgreSQL (生产) | 本地优先，易于迁移 |
| **缓存** | Redis | 快速访问设备状态 |
| **前端** | React + Next.js | 现代化，SEO友好 |
| **移动端** | React Native / Flutter | 跨平台，开发效率高 |
| **部署** | Docker + Kubernetes | 容器化，易于扩展 |

---

## 2. 系统架构

### 2.1 宏观架构图

```
┌────────────────────────────────────────────────────────────────┐
│                         客户端层                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │  Web App │  │ iOS App  │  │Android App│  │  CLI     │      │
│  │ (Next.js)│  │  (RN)    │  │  (RN)    │  │ (Node)   │      │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │
└────────────────────────────────────────────────────────────────┘
                              ↓ HTTPS/WSS
┌────────────────────────────────────────────────────────────────┐
│                        API 网关层                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Nginx / Traefik (反向代理 + SSL终结)                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  API Gateway (Express/Fastify)                            │  │
│  │  - 认证授权 (JWT)                                          │  │
│  │  - 请求验证                                                │  │
│  │  - 限流熔断                                                │  │
│  │  - 日志记录                                                │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                      核心服务层                                  │
│                                                                  │
│  ┌──────────────────────┐      ┌──────────────────────┐       │
│  │  Agent Service       │      │  Device Service      │       │
│  │  ┌────────────────┐  │      │  ┌────────────────┐  │       │
│  │  │ LangChain Core │  │      │  │ Device Manager │  │       │
│  │  │  - NLU Parser  │  │      │  │  - Discovery   │  │       │
│  │  │  - Planner     │  │      │  │  - State Sync  │  │       │
│  │  │  - Executor    │  │      │  │  - Control API │  │       │
│  │  └────────────────┘  │      │  └────────────────┘  │       │
│  └──────────────────────┘      └──────────────────────┘       │
│                                                                  │
│  ┌──────────────────────┐      ┌──────────────────────┐       │
│  │  Scene Service       │      │  Automation Service  │       │
│  │  - 场景管理          │      │  - 规则引擎          │       │
│  │  - 场景执行          │      │  - 定时任务          │       │
│  └──────────────────────┘      └──────────────────────┘       │
│                                                                  │
│  ┌──────────────────────┐      ┌──────────────────────┐       │
│  │  Energy Service      │      │  User Service        │       │
│  │  - 能耗采集          │      │  - 用户管理          │       │
│  │  - 数据分析          │      │  - 权限控制          │       │
│  └──────────────────────┘      └──────────────────────┘       │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                      基础设施层                                  │
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │  Redis   │  │ PostgreSQL│  │  MongoDB │  │  MinIO   │      │
│  │ (缓存/队列)│ │ (关系数据)│  │ (日志/时序)│ │ (文件存储)│      │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                    │
│  │  LLM API │  │  Embedding│  │ Vector DB│                    │
│  │ (OpenAI) │  │  Service  │  │(Pinecone)│                    │
│  └──────────┘  └──────────┘  └──────────┘                    │
└────────────────────────────────────────────────────────────────┘
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                      设备集成层                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Home Assistant Bridge                        │  │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐            │  │
│  │  │ Zigbee │ │  WiFi  │ │  BT LE │ │ Matter │            │  │
│  │  │ Hub    │ │ Device │ │ Device │ │ Device │            │  │
│  │  └────────┘ └────────┘ └────────┘ └────────┘            │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

---

## 3. 核心模块设计

### 3.1 Agent Service (核心Agent服务)

#### 3.1.1 职责
- 接收用户自然语言输入
- 解析用户意图
- 规划执行步骤
- 调用相应工具
- 返回执行结果

#### 3.1.2 架构设计

```typescript
// agent-service/core/SmartHomeAgent.ts

import { ChatOpenAI } from "@langchain/openai";
import { AgentExecutor, createOpenAIFunctionsAgent } from "langchain/agents";
import { pull } from "langchain/hub";
import type { ChatPromptTemplate } from "@langchain/core/prompts";

export class SmartHomeAgent {
  private llm: ChatOpenAI;
  private tools: Tool[];
  private agent: AgentExecutor;
  private memory: BufferMemory;

  constructor(config: AgentConfig) {
    // 初始化LLM
    this.llm = new ChatOpenAI({
      modelName: config.model || "gpt-4",
      temperature: 0.1, // 低温度保证稳定性
    });

    // 初始化工具集
    this.tools = [
      new DeviceControlTool(),
      new SceneManagementTool(),
      new EnergyMonitorTool(),
      new AutomationRuleTool(),
      new DeviceQueryTool(),
    ];

    // 初始化记忆
    this.memory = new BufferMemory({
      returnMessages: true,
      memoryKey: "chat_history",
    });

    // 初始化Agent
    this.initializeAgent();
  }

  private async initializeAgent() {
    const prompt = await pull<ChatPromptTemplate>(
      "hwchase17/openai-functions-agent"
    );
    
    // 添加系统提示
    const systemPrompt = `你是一个智能家居控制助手。
    
你的能力：
1. 控制智能家居设备（灯光、空调、电视、窗帘等）
2. 管理场景（回家、离家、睡眠、观影等）
3. 设置自动化规则
4. 查询设备状态和能耗

原则：
- 确认敏感操作（如关闭所有设备）
- 提供清晰的执行结果反馈
- 理解模糊指令（"太亮了"→降低亮度）
- 支持多轮对话`;

    const agent = await createOpenAIFunctionsAgent({
      llm: this.llm,
      tools: this.tools,
      prompt: prompt,
    });

    this.agent = AgentExecutor.fromAgentAndTools({
      agent,
      tools: this.tools,
      memory: this.memory,
      verbose: true,
    });
  }

  async chat(userInput: string): Promise<AgentResponse> {
    const startTime = Date.now();
    
    try {
      const result = await this.agent.invoke({
        input: userInput,
      });

      return {
        success: true,
        message: result.output,
        executionTime: Date.now() - startTime,
        actions: this.extractActions(result),
      };
    } catch (error) {
      return {
        success: false,
        message: "抱歉，执行过程中出现错误",
        error: error.message,
      };
    }
  }

  private extractActions(result: any): Action[] {
    // 从agent执行结果中提取执行的动作
    return result.intermediateSteps?.map((step: any) => ({
      tool: step.action.tool,
      input: step.action.toolInput,
      output: step.observation,
    })) || [];
  }
}
```

#### 3.1.3 工具定义 (Tools)

```typescript
// agent-service/tools/DeviceControlTool.ts

import { Tool } from "@langchain/core/tools";
import { DeviceManager } from "../services/DeviceManager";

export class DeviceControlTool extends Tool {
  name = "device_control";
  description = `控制智能家居设备。
  
输入格式（JSON）:
{
  "action": "turn_on|turn_off|set_brightness|set_temperature",
  "device_name": "客厅灯",
  "params": {
    "brightness": 50,  // 可选
    "temperature": 26  // 可选
  }
}

示例:
- 打开客厅灯: {"action": "turn_on", "device_name": "客厅灯"}
- 设置客厅空调26度: {"action": "set_temperature", "device_name": "客厅空调", "params": {"temperature": 26}}
`;

  constructor(private deviceManager: DeviceManager) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);
      const device = await this.deviceManager.findDevice(params.device_name);
      
      if (!device) {
        return `未找到设备: ${params.device_name}`;
      }

      const result = await this.deviceManager.executeAction(
        device.id,
        params.action,
        params.params || {}
      );

      return `成功${this.getActionText(params.action)} ${device.name}`;
    } catch (error) {
      return `执行失败: ${error.message}`;
    }
  }

  private getActionText(action: string): string {
    const actionMap = {
      turn_on: "打开",
      turn_off: "关闭",
      set_brightness: "设置亮度",
      set_temperature: "设置温度",
    };
    return actionMap[action] || action;
  }
}
```

```typescript
// agent-service/tools/SceneManagementTool.ts

export class SceneManagementTool extends Tool {
  name = "scene_management";
  description = `管理智能家居场景。

动作类型:
- execute: 执行场景
- create: 创建场景
- list: 列出所有场景

输入格式:
{
  "action": "execute|create|list",
  "scene_name": "回家模式",  // execute时必填
  "devices": [...]           // create时必填
}
`;

  constructor(private sceneService: SceneService) {
    super();
  }

  async _call(input: string): Promise<string> {
    const params = JSON.parse(input);

    switch (params.action) {
      case "execute":
        return await this.executeScene(params.scene_name);
      case "create":
        return await this.createScene(params);
      case "list":
        return await this.listScenes();
      default:
        return "未知操作";
    }
  }

  private async executeScene(sceneName: string): Promise<string> {
    const scene = await this.sceneService.getScene(sceneName);
    if (!scene) {
      return `场景 "${sceneName}" 不存在`;
    }

    await this.sceneService.executeScene(scene.id);
    return `已执行场景: ${sceneName}`;
  }
}
```

---

### 3.2 Device Service (设备管理服务)

#### 3.2.1 职责
- 设备自动发现
- 设备状态同步
- 设备控制执行
- 设备健康监控

#### 3.2.2 核心实现

```typescript
// device-service/DeviceManager.ts

import { HomeAssistantClient } from "../integrations/homeassistant";

export class DeviceManager {
  private haClient: HomeAssistantClient;
  private deviceCache: Map<string, Device>;
  private stateSubscriptions: Map<string, Set<Subscriber>>;

  constructor(config: DeviceManagerConfig) {
    this.haClient = new HomeAssistantClient(config.homeAssistant);
    this.deviceCache = new Map();
    this.stateSubscriptions = new Map();
    this.initialize();
  }

  private async initialize() {
    // 初始化设备发现
    await this.discoverDevices();
    
    // 订阅设备状态变化
    this.haClient.subscribeToStateChanges(this.handleStateChange.bind(this));
    
    // 定期同步设备列表
    setInterval(() => this.discoverDevices(), 60000); // 每分钟
  }

  async discoverDevices(): Promise<Device[]> {
    const entities = await this.haClient.getAllEntities();
    
    const devices = entities
      .filter(entity => this.isControllableDevice(entity))
      .map(entity => this.mapEntityToDevice(entity));

    // 更新缓存
    devices.forEach(device => {
      this.deviceCache.set(device.id, device);
    });

    return devices;
  }

  async findDevice(query: string): Promise<Device | null> {
    // 1. 精确匹配
    let device = Array.from(this.deviceCache.values())
      .find(d => d.name === query);
    
    if (device) return device;

    // 2. 模糊匹配
    const fuse = new Fuse(Array.from(this.deviceCache.values()), {
      keys: ['name', 'location', 'type'],
      threshold: 0.3,
    });

    const results = fuse.search(query);
    return results[0]?.item || null;
  }

  async executeAction(
    deviceId: string,
    action: string,
    params: Record<string, any>
  ): Promise<ActionResult> {
    const device = this.deviceCache.get(deviceId);
    if (!device) {
      throw new Error(`设备 ${deviceId} 不存在`);
    }

    // 验证动作是否支持
    if (!this.isActionSupported(device, action)) {
      throw new Error(`设备 ${device.name} 不支持 ${action} 操作`);
    }

    // 执行动作
    const result = await this.haClient.callService(
      this.getServiceDomain(device),
      action,
      {
        entity_id: device.entityId,
        ...params,
      }
    );

    // 记录操作日志
    await this.logAction(device, action, params, result);

    return result;
  }

  private handleStateChange(event: StateChangeEvent) {
    const device = this.deviceCache.get(event.entityId);
    if (!device) return;

    // 更新设备状态
    device.state = event.newState;

    // 通知订阅者
    const subscribers = this.stateSubscriptions.get(device.id);
    if (subscribers) {
      subscribers.forEach(callback => callback(device));
    }
  }

  subscribeToDeviceState(deviceId: string, callback: Subscriber): () => void {
    if (!this.stateSubscriptions.has(deviceId)) {
      this.stateSubscriptions.set(deviceId, new Set());
    }
    
    this.stateSubscriptions.get(deviceId)!.add(callback);

    // 返回取消订阅函数
    return () => {
      this.stateSubscriptions.get(deviceId)?.delete(callback);
    };
  }
}
```

---

### 3.3 Automation Service (自动化服务)

#### 3.3.1 规则引擎

```typescript
// automation-service/RuleEngine.ts

export class AutomationRuleEngine {
  private rules: Map<string, AutomationRule>;
  private scheduler: Scheduler;
  private sensorMonitor: SensorMonitor;

  constructor() {
    this.rules = new Map();
    this.scheduler = new BullMQScheduler();
    this.sensorMonitor = new SensorMonitor();
    this.initialize();
  }

  private initialize() {
    // 加载所有启用的规则
    this.loadActiveRules();

    // 启动定时任务调度
    this.scheduler.start();

    // 启动传感器监听
    this.sensorMonitor.on('data', this.handleSensorData.bind(this));
  }

  async addRule(rule: AutomationRule): Promise<void> {
    this.rules.set(rule.id, rule);

    if (rule.enabled) {
      await this.activateRule(rule);
    }
  }

  private async activateRule(rule: AutomationRule) {
    for (const condition of rule.conditions) {
      switch (condition.type) {
        case 'time':
          this.scheduleTimeTrigger(rule, condition);
          break;
        case 'sensor':
          this.sensorMonitor.subscribe(condition.sensorId);
          break;
        case 'location':
          this.setupLocationTrigger(rule, condition);
          break;
      }
    }
  }

  private scheduleTimeTrigger(rule: AutomationRule, condition: Condition) {
    // 支持 cron 表达式
    this.scheduler.schedule(rule.id, condition.value, async () => {
      await this.executeRule(rule);
    });
  }

  private async handleSensorData(data: SensorData) {
    for (const [ruleId, rule] of this.rules) {
      if (!rule.enabled) continue;

      const shouldTrigger = rule.conditions
        .filter(c => c.type === 'sensor')
        .every(condition => this.evaluateCondition(condition, data));

      if (shouldTrigger) {
        await this.executeRule(rule);
      }
    }
  }

  private evaluateCondition(condition: Condition, data: any): boolean {
    const value = data[condition.field];
    
    switch (condition.operator) {
      case 'gt': return value > condition.value;
      case 'lt': return value < condition.value;
      case 'eq': return value === condition.value;
      case 'gte': return value >= condition.value;
      case 'lte': return value <= condition.value;
      default: return false;
    }
  }

  private async executeRule(rule: AutomationRule) {
    logger.info(`Executing rule: ${rule.name}`);

    for (const action of rule.actions) {
      try {
        await this.deviceManager.executeAction(
          action.deviceId,
          action.action,
          action.params
        );

        if (action.delay) {
          await sleep(action.delay * 1000);
        }
      } catch (error) {
        logger.error(`Failed to execute action: ${error.message}`);
      }
    }

    rule.lastTriggered = new Date();
    await this.saveRuleState(rule);
  }
}
```

---

## 4. 数据流设计

### 4.1 用户指令处理流程

```
用户输入: "客厅太热了"
    ↓
[NLU Parser] 解析意图
    → Intent: 降低温度
    → Location: 客厅
    → Implicit: 打开空调
    ↓
[Planner] 生成执行计划
    1. 查询客厅温度 (可选)
    2. 查找客厅空调设备
    3. 确认操作 (可选)
    4. 执行控制命令
    ↓
[Executor] 执行计划
    Step 1: DeviceQueryTool
        → 客厅当前温度: 29°C
    Step 2: DeviceQueryTool
        → 找到设备: 客厅空调 (ID: ac_living_room)
    Step 3: (跳过确认，直接执行)
    Step 4: DeviceControlTool
        → 打开空调，设置26°C
    ↓
[Response Generator] 生成回复
    → "好的，已为您打开客厅空调并设置为26度，当前室温29度"
    ↓
返回给用户
```

### 4.2 场景执行流程

```
用户: "我回来了"
    ↓
[Intent Recognition] 识别为"回家场景"
    ↓
[Scene Service] 获取"回家模式"配置
    - 打开客厅灯 (亮度: 100%)
    - 打开客厅空调 (温度: 26°C)
    - 打开玄关灯 (延时: 0秒)
    - 播放欢迎音乐 (延时: 5秒)
    ↓
[Executor] 顺序执行
    1. 打开客厅灯 ✓
    2. 打开客厅空调 ✓
    3. 打开玄关灯 ✓
    4. 等待5秒
    5. 播放欢迎音乐 ✓
    ↓
[Result] 返回执行结果
    "欢迎回家！已为您打开客厅灯光和空调，正在播放欢迎音乐"
```

---

## 5. 部署架构

### 5.1 开发环境

```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  app:
    build: .
    volumes:
      - .:/app
      - /app/node_modules
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - HOME_ASSISTANT_URL=${HOME_ASSISTANT_URL}
      - HOME_ASSISTANT_TOKEN=${HOME_ASSISTANT_TOKEN}
    depends_on:
      - redis
      - postgres

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: smarthome
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
```

### 5.2 生产环境

```yaml
# kubernetes/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: smarthome-agent
spec:
  replicas: 3
  selector:
    matchLabels:
      app: smarthome-agent
  template:
    metadata:
      labels:
        app: smarthome-agent
    spec:
      containers:
      - name: agent
        image: smarthome-agent:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: production
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: api-keys
              key: openai
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
```

---

## 6. 监控与日志

### 6.1 监控指标

```typescript
// monitoring/metrics.ts

import { collectDefaultMetrics, Registry, Counter, Histogram } from 'prom-client';

const register = new Registry();

// 默认指标
collectDefaultMetrics({ register });

// 自定义指标
export const metrics = {
  // 请求计数
  requestCounter: new Counter({
    name: 'agent_requests_total',
    help: 'Total number of agent requests',
    labelNames: ['intent', 'success'],
    registers: [register],
  }),

  // 响应时间
  responseTimeHistogram: new Histogram({
    name: 'agent_response_time_seconds',
    help: 'Response time in seconds',
    labelNames: ['intent'],
    buckets: [0.1, 0.5, 1, 2, 5, 10],
    registers: [register],
  }),

  // 设备控制成功率
  deviceControlCounter: new Counter({
    name: 'device_control_total',
    help: 'Total device control operations',
    labelNames: ['device_type', 'action', 'success'],
    registers: [register],
  }),
};

export { register };
```

### 6.2 日志规范

```typescript
// logging/logger.ts

import winston from 'winston';

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'smarthome-agent' },
  transports: [
    // 错误日志
    new winston.transports.File({ 
      filename: 'logs/error.log', 
      level: 'error' 
    }),
    // 所有日志
    new winston.transports.File({ 
      filename: 'logs/combined.log' 
    }),
  ],
});

// 开发环境输出到控制台
if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.combine(
      winston.format.colorize(),
      winston.format.simple()
    ),
  }));
}

// 结构化日志示例
logger.info('Device control executed', {
  deviceId: 'ac_living_room',
  action: 'set_temperature',
  params: { temperature: 26 },
  userId: 'user_123',
  executionTime: 1234,
});
```

---

## 7. 安全设计

### 7.1 认证授权

```typescript
// auth/AuthService.ts

import jwt from 'jsonwebtoken';
import bcrypt from 'bcrypt';

export class AuthService {
  private readonly JWT_SECRET = process.env.JWT_SECRET!;
  private readonly JWT_EXPIRES_IN = '7d';

  async login(username: string, password: string): Promise<AuthResult> {
    // 1. 验证用户
    const user = await this.userRepository.findByUsername(username);
    if (!user) {
      throw new UnauthorizedError('用户名或密码错误');
    }

    // 2. 验证密码
    const isValid = await bcrypt.compare(password, user.passwordHash);
    if (!isValid) {
      throw new UnauthorizedError('用户名或密码错误');
    }

    // 3. 生成JWT
    const token = jwt.sign(
      { 
        userId: user.id, 
        role: user.role,
        permissions: user.permissions,
      },
      this.JWT_SECRET,
      { expiresIn: this.JWT_EXPIRES_IN }
    );

    return { token, user: this.sanitizeUser(user) };
  }

  validateToken(token: string): JwtPayload {
    try {
      return jwt.verify(token, this.JWT_SECRET) as JwtPayload;
    } catch (error) {
      throw new UnauthorizedError('无效的令牌');
    }
  }
}
```

### 7.2 权限控制

```typescript
// auth/PermissionGuard.ts

export class PermissionGuard {
  private static readonly DEVICE_ACTIONS = {
    control: 'device:control',
    view: 'device:view',
    configure: 'device:configure',
  };

  static canControlDevice(user: User, deviceId: string): boolean {
    // 管理员拥有所有权限
    if (user.role === 'admin') return true;

    // 检查设备权限
    const permission = user.devicePermissions.find(
      p => p.deviceId === deviceId
    );
    
    return permission?.actions.includes('control') ?? false;
  }

  static canCreateAutomation(user: User): boolean {
    return user.permissions.includes('automation:create');
  }
}
```

---

## 8. 性能优化

### 8.1 缓存策略

```typescript
// cache/CacheService.ts

export class CacheService {
  private redis: RedisClient;

  constructor() {
    this.redis = new Redis(process.env.REDIS_URL);
  }

  // 设备状态缓存 (TTL: 5秒)
  async getDeviceState(deviceId: string): Promise<DeviceState> {
    const cached = await this.redis.get(`device:state:${deviceId}`);
    if (cached) {
      return JSON.parse(cached);
    }

    const state = await this.deviceManager.getDeviceState(deviceId);
    await this.redis.setex(
      `device:state:${deviceId}`,
      5,
      JSON.stringify(state)
    );
    return state;
  }

  // 设备列表缓存 (TTL: 1分钟)
  async getDeviceList(): Promise<Device[]> {
    const cached = await this.redis.get('devices:list');
    if (cached) {
      return JSON.parse(cached);
    }

    const devices = await this.deviceManager.getAllDevices();
    await this.redis.setex('devices:list', 60, JSON.stringify(devices));
    return devices;
  }
}
```

### 8.2 并发控制

```typescript
// utils/ConcurrencyManager.ts

import PQueue from 'p-queue';

export class ConcurrencyManager {
  // 设备控制队列 (限制并发数)
  private deviceControlQueue = new PQueue({ concurrency: 5 });

  // LLM调用队列 (限制API调用频率)
  private llmQueue = new PQueue({ 
    concurrency: 3,
    interval: 1000, // 每秒最多3个请求
    intervalCap: 3,
  });

  async executeDeviceControl(task: () => Promise<any>) {
    return this.deviceControlQueue.add(task);
  }

  async executeLLMCall(task: () => Promise<any>) {
    return this.llmQueue.add(task);
  }
}
```

---

## 9. 扩展性设计

### 9.1 插件系统

```typescript
// plugins/PluginManager.ts

export interface DevicePlugin {
  name: string;
  version: string;
  supportedBrands: string[];
  
  initialize(config: PluginConfig): Promise<void>;
  discover(): Promise<DiscoveredDevice[]>;
  control(deviceId: string, action: string, params: any): Promise<any>;
}

export class PluginManager {
  private plugins: Map<string, DevicePlugin> = new Map();

  async loadPlugin(pluginPath: string): Promise<void> {
    const plugin = require(pluginPath);
    await plugin.initialize(this.config);
    this.plugins.set(plugin.name, plugin);
  }

  getPluginForDevice(device: Device): DevicePlugin | null {
    for (const plugin of this.plugins.values()) {
      if (plugin.supportedBrands.includes(device.brand)) {
        return plugin;
      }
    }
    return null;
  }
}
```

---

## 10. 测试策略

### 10.1 单元测试

```typescript
// tests/unit/SmartHomeAgent.test.ts

import { SmartHomeAgent } from '../../src/agent/SmartHomeAgent';
import { DeviceManager } from '../../src/services/DeviceManager';

describe('SmartHomeAgent', () => {
  let agent: SmartHomeAgent;
  let mockDeviceManager: jest.Mocked<DeviceManager>;

  beforeEach(() => {
    mockDeviceManager = createMockDeviceManager();
    agent = new SmartHomeAgent({
      deviceManager: mockDeviceManager,
    });
  });

  test('should control device with natural language', async () => {
    mockDeviceManager.findDevice.mockResolvedValue({
      id: 'light_1',
      name: '客厅灯',
      type: 'light',
    });

    const response = await agent.chat('打开客厅灯');

    expect(response.success).toBe(true);
    expect(mockDeviceManager.executeAction).toHaveBeenCalledWith(
      'light_1',
      'turn_on',
      {}
    );
  });

  test('should handle ambiguous requests', async () => {
    mockDeviceManager.findDevice.mockResolvedValue(null);

    const response = await agent.chat('把灯打开');

    expect(response.message).toContain('请问您要打开哪里的灯');
  });
});
```

### 10.2 集成测试

```typescript
// tests/integration/device-control.test.ts

describe('Device Control Flow', () => {
  test('should control device through full pipeline', async () => {
    const response = await request(app)
      .post('/api/chat')
      .set('Authorization', `Bearer ${testToken}`)
      .send({ message: '把客厅空调调到26度' });

    expect(response.status).toBe(200);
    expect(response.body.message).toContain('已为您设置客厅空调');
    
    // 验证设备状态
    const deviceState = await getDeviceState('ac_living_room');
    expect(deviceState.temperature).toBe(26);
  });
});
```

---

**文档版本**: v1.0  
**最后更新**: 2026-03-05
