# LifeCompass Agent - 架构设计文档

**版本**: v1.0  
**更新时间**: 2026-03-05

---

## 1. 架构概览

### 1.1 设计原则

1. **简洁高效**: 提供最核心的生活服务
2. **主动服务**: 主动提醒重要事项
3. **数据整合**: 统一管理多个数据源
4. **轻量级**: 保持界面简洁，功能聚焦

### 1.2 技术栈选型

| 层级 | 技术选型 | 理由 |
|-----|---------|------|
| **Agent框架** | LangChain + OpenAI Swarm | 轻量级，适合多agent协作 |
| **语言** | TypeScript/Node.js | 类型安全 |
| **LLM** | GPT-4o / Claude 3.5 | 意图理解能力强 |
| **数据库** | PostgreSQL + SQLite | 轻量级优先 |
| **缓存** | Redis | 热点数据缓存 |
| **前端** | Next.js + Tailwind CSS | 快速开发 |
| **调度** | node-cron / BullMQ | 定时任务 |

---

## 2. 系统架构

### 2.1 宏观架构

```
┌─────────────────────────────────────────────────────┐
│                     用户界面层                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │  Web App │  │ iOS App  │  │Android App│          │
│  │ (Next.js)│  │  (RN)    │  │  (RN)    │          │
│  └──────────┘  └──────────┘  └──────────┘          │
└─────────────────────────────────────────────────────┘
                       ↓ HTTPS
┌─────────────────────────────────────────────────────┐
│                      API网关                         │
│  认证 | 限流 | 路由 | 日志 | 监控                  │
└─────────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│                  LifeCompass Agent                   │
│  ┌──────────────────────────────────────────────┐  │
│  │         LangChain Orchestrator                │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  │  │
│  │  │  NLU     │→ │ Planner  │→ │Executor  │  │  │
│  │  │ Parser   │  │ Module   │  │ Module   │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
│  Tools (LangChain Tools)                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │CalendarTool│ │WeatherTool│ │LunarTool │           │
│  └──────────┘ └──────────┘ └──────────┘           │
└─────────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│                   服务层                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │Calendar  │ │Weather   │ │Lunar     │           │
│  │Service   │ │Service   │ │Service   │           │
│  └──────────┘ └──────────┘ └──────────┘           │
│                                                      │
│  ┌──────────┐ ┌──────────┐                          │
│  │Reminder  │ │Habit     │                          │
│  │Service   │ │Service   │                          │
│  └──────────┘ └──────────┘                          │
└─────────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│                   数据层                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │PostgreSQL│ │ Redis    │ │数据库     │           │
│  │(日历/习惯)│ │ (缓存)   │ │(黄历知识) │           │
│  └──────────┘ └──────────┘ └──────────┘           │
└─────────────────────────────────────────────────────┘
```

---

## 3. 核心模块设计

### 3.1 Agent Service

```typescript
// life-compass-agent/src/core/LifeCompassAgent.ts

import { ChatAnthropic } from "@langchain/anthropic";
import { Tool } from "@langchain/core/tools";
import { createOpenAIFunctionsAgent, AgentExecutor } from "langchain/agents";
import { pull } from "langchain/hub";

export class LifeCompassAgent {
  private llm: ChatAnthropic;
  private tools: Tool[];
  private agent: AgentExecutor;
  private memory: BufferMemory;

  constructor(config: AgentConfig) {
    // 初始化LLM
    this.llm = new ChatAnthropic({
      apiKey: config.anthropicApiKey,
      model: "claude-3-5-sonnet-20241022",
      temperature: 0.1,
    });

    // 初始化工具
    this.tools = [
      new CalendarTool(),
      new WeatherTool(),
      new LunarTool(),
      new ReminderTool(),
    ];

    // 初始化Agent
    this.initializeAgent();
  }

  private async initializeAgent() {
    const prompt = await pull<ChatPromptTemplate>(
      "hwchase17/openai-functions-agent"
    );

    const systemPrompt = `你是一个全能的生活助手 LifeCompass。

你的职责：
1. 查询黄历、节气、日历
2. 查询天气信息
3. 管理日程和提醒
4. 追踪个人习惯

技能：
- 精通中国传统文化知识
- 了解天气预报
- 擅长时间管理和提醒

原则：
- 回答简洁明了
- 主动提醒重要事项
- 提供实用的建议
- 保持友好热情`;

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
        message: "抱歉，无法完成您的请求，请稍后再试",
        error: error.message,
      };
    }
  }

  private extractActions(result: any): Action[] {
    return result.intermediateSteps?.map((step: any) => ({
      tool: step.action.tool,
      input: step.action.toolInput,
      output: step.observation,
    })) || [];
  }
}
```

### 3.2 黄历工具

```typescript
// life-compass-agent/src/tools/LunarTool.ts

import { Tool } from "@langchain/core/tools";
import { LunarService } from "../services/LunarService";

export class LunarTool extends Tool {
  name = "lunar_calendar";
  description = `查询黄历、节气信息。

输入格式（JSON）:
{
  "action": "today|specific_date|knowledge",
  "date": "2026-03-05",  // specific_date时必填
  "query": "立春"         // knowledge时必填
}

示例:
- 今日黄历: {"action": "today"}
- 查询立春: {"action": "knowledge", "query": "立春"}
- 特定日期: {"action": "specific_date", "date": "2026-03-05"}
`;

  constructor(private lunarService: LunarService) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);

      switch (params.action) {
        case "today":
          return await this.getTodayLunar();
        case "specific_date":
          return await this.getSpecificDateLunar(params.date);
        case "knowledge":
          return await this.getLunarKnowledge(params.query);
        default:
          return "请指定查询类型: today, specific_date, 或 knowledge";
      }
    } catch (error) {
      return `查询失败: ${error.message}`;
    }
  }

  private async getTodayLunar(): Promise<string> {
    const today = new Date();
    const lunarInfo = await this.lunarService.getLunarInfo(today);

    return `
📅 今日黄历 (${lunarInfo.solarDate})
农历: ${lunarInfo.lunarDate}
星座: ${lunarInfo.zodiac}
星位: ${lunarInfo.star}

✅ 宜: ${lunarInfo.yi.join('、')}
❌ 忌: ${lunarInfo.ji.join('、')}
⭐ 吉时: ${lunarInfo.goodHours.join('、')}
⚠️ 煞: ${lunarInfo.sha}

今日${lunarInfo.goodHours.length > 0 ? '适合办事哦！' : '普通一天，注意休息'}`;
  }
}
```

### 3.3 天气工具

```typescript
// life-compass-agent/src/tools/WeatherTool.ts

import { Tool } from "@langchain/core/tools";
import { WeatherService } from "../services/WeatherService";

export class WeatherTool extends Tool {
  name = "weather_query";
  description = `查询天气信息。

输入格式（JSON）:
{
  "action": "today|forecast|live",
  "city": "上海"
}

示例:
- 今日天气: {"action": "today", "city": "上海"}
- 7天预报: {"action": "forecast", "city": "上海"}
- 实时天气: {"action": "live", "city": "上海"}
`;

  constructor(private weatherService: WeatherService) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);

      switch (params.action) {
        case "today":
          return await this.getTodayWeather(params.city);
        case "forecast":
          return await this.getForecast(params.city);
        case "live":
          return await this.getLiveWeather(params.city);
        default:
          return "请指定查询类型: today, forecast, 或 live";
      }
    } catch (error) {
      return `查询失败: ${error.message}`;
    }
  }

  private async getTodayWeather(city: string): Promise<string> {
    const weather = await this.weatherService.getTodayWeather(city);

    return `
🌤️ ${city} 今日天气
${weather.condition} ${weather.temp_min}°C / ${weather.temp_max}°C
湿度: ${weather.humidity}%
风力: ${weather.wind_speed}级 ${weather.wind_direction}

📊 生活指数:
穿衣: ${weather.advice_wear}
运动: ${weather.advice_sport}
洗车: ${weather.advice_wash}
雨伞: ${weather.advice_umbrella}
`;
  }
}
```

### 3.4 日程工具

```typescript
// life-compass-agent/src/tools/CalendarTool.ts

import { Tool } from "@langchain/core/tools";
import { CalendarService } from "../services/CalendarService";

export class CalendarTool extends Tool {
  name = "calendar_query";
  description = `查询和管理日程。

输入格式（JSON）:
{
  "action": "add|query|list|delete",
  "title": "会议",
  "start": "2026-03-05T14:00",
  "end": "2026-03-05T15:00",
  "description": "产品会议",
  "category": "工作"
}

示例:
- 添加日程: {"action": "add", "title": "开会", "start": "14:00", "category": "工作"}
- 查询日程: {"action": "query", "date": "2026-03-05"}
- 列出所有: {"action": "list"}
- 删除日程: {"action": "delete", "id": "schedule_123"}
`;

  constructor(private calendarService: CalendarService) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);

      switch (params.action) {
        case "add":
          return await this.addEvent(params);
        case "query":
          return await this.queryEvents(params.date);
        case "list":
          return await this.listAllEvents();
        case "delete":
          return await this.deleteEvent(params.id);
        default:
          return "请指定操作类型: add, query, list, 或 delete";
      }
    } catch (error) {
      return `操作失败: ${error.message}`;
    }
  }

  private async addEvent(params: any): Promise<string> {
    const event = await this.calendarService.createEvent(params);
    return `✅ 已添加日程: ${event.title}\n时间: ${event.start}\n${event.description ? `备注: ${event.description}` : ''}`;
  }
}
```

### 3.5 提醒工具

```typescript
// life-compass-agent/src/tools/ReminderTool.ts

import { Tool } from "@langchain/core/tools";
import { ReminderService } from "../services/ReminderService";

export class ReminderTool extends Tool {
  name = "reminder_manage";
  description = `管理提醒事项。

输入格式（JSON）:
{
  "action": "add|list|delete",
  "title": "吃药",
  "time": "2026-03-05T21:00",
  "repeat": "daily"  // 每日/每周/每月
}

示例:
- 添加提醒: {"action": "add", "title": "早起", "time": "07:30", "repeat": "daily"}
- 列出提醒: {"action": "list"}
- 删除提醒: {"action": "delete", "id": "reminder_123"}
`;

  constructor(private reminderService: ReminderService) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);

      switch (params.action) {
        case "add":
          return await this.addReminder(params);
        case "list":
          return await this.listReminders();
        case "delete":
          return await this.deleteReminder(params.id);
        default:
          return "请指定操作类型: add, list, 或 delete";
      }
    } catch (error) {
      return `操作失败: ${error.message}`;
    }
  }

  private async addReminder(params: any): Promise<string> {
    const reminder = await this.reminderService.create(params);
    return `✅ 已设置提醒: ${reminder.title}\n时间: ${reminder.time}\n重复: ${reminder.repeat || '一次性'}`;
  }
}
```

---

## 4. 服务层设计

### 4.1 LunarService (黄历服务)

```typescript
// life-compass-agent/src/services/LunarService.ts

import { Lunar } from 'lunar-javascript';

export class LunarService {
  // 获取今日黄历信息
  getLunarInfo(date: Date): LunarInfo {
    const lunar = Lunar.fromDate(date);

    return {
      solarDate: `${date.getFullYear()}年${date.getMonth() + 1}月${date.getDate()}日`,
      lunarDate: lunar.getMonth() + 1 + '月' + lunar.getDay() + '日',
      zodiac: lunar.getZodiac(),
      star: lunar.getLunarStar(),
      yi: lunar.getLunarYi(),
      ji: lunar.getLunarJi(),
      goodHours: lunar.getLunarGoodHours(),
      sha: lunar.getLunarSha(),
    };
  }

  // 获取节气信息
  getSolarTerms(year: number, month: number): SolarTerm[] {
    return [];
  }

  // 获取农历知识
  getKnowledge(keyword: string): Knowledge {
    return {
      title: keyword,
      content: '知识内容...',
      examples: [],
    };
  }
}
```

### 4.2 CalendarService (日历服务)

```typescript
// life-compass-agent/src/services/CalendarService.ts

export class CalendarService {
  // 创建日程
  async createEvent(event: CreateEventParams): Promise<CalendarEvent> {
    const eventId = generateId();
    const event: CalendarEvent = {
      id: eventId,
      title: event.title,
      start: new Date(event.start),
      end: event.end ? new Date(event.end) : new Date(event.start),
      description: event.description,
      category: event.category,
      createdAt: new Date(),
    };

    await this.db.insert(event);
    return event;
  }

  // 查询日程
  async queryEvents(date: string): Promise<CalendarEvent[]> {
    const targetDate = new Date(date);
    return await this.db.findByDate(targetDate);
  }

  // 列出所有日程
  async listAllEvents(): Promise<CalendarEvent[]> {
    return await this.db.findAll();
  }

  // 删除日程
  async deleteEvent(id: string): Promise<void> {
    await this.db.delete(id);
  }
}
```

### 4.3 ReminderService (提醒服务)

```typescript
// life-compass-agent/src/services/ReminderService.ts

import cron from 'node-cron';

export class ReminderService {
  private reminders: Map<string, Reminder> = new Map();
  private cronTasks: Map<string, cron.ScheduledTask> = new Map();

  // 创建提醒
  async create(params: CreateReminderParams): Reminder {
    const reminder: Reminder = {
      id: generateId(),
      title: params.title,
      time: new Date(params.time),
      repeat: params.repeat,
      enabled: true,
      createdAt: new Date(),
    };

    this.reminders.set(reminder.id, reminder);

    // 启动定时任务
    if (params.repeat) {
      await this.scheduleReminder(reminder);
    }

    return reminder;
  }

  // 列出提醒
  async list(): Reminder[] {
    return Array.from(this.reminders.values());
  }

  // 删除提醒
  async delete(id: string): Promise<void> {
    const reminder = this.reminders.get(id);
    if (reminder && reminder.repeat) {
      this.cronTasks.get(id)?.stop();
      this.cronTasks.delete(id);
    }
    this.reminders.delete(id);
  }

  // 调度提醒
  private async scheduleReminder(reminder: Reminder): Promise<void> {
    const cronExpression = this.repeatToCron(reminder.repeat);
    const task = cron.schedule(cronExpression, () => {
      this.sendNotification(reminder);
    });

    this.cronTasks.set(reminder.id, task);
  }

  // 发送通知
  private async sendNotification(reminder: Reminder): Promise<void> {
    // 1. 发送邮件
    // 2. 发送短信
    // 3. 推送通知
    // 4. 记录日志

    console.log(`🔔 提醒: ${reminder.title} (${reminder.time})`);
  }
}
```

---

## 5. 定时任务

### 5.1 BullMQ调度

```typescript
// life-compass-agent/jobs/scheduler.ts

import { Queue, Worker } from 'bullmq';
import Redis from 'ioredis';

const connection = new Redis();

// 提醒队列
const reminderQueue = new Queue('reminders', { connection });

// 创建提醒任务
export async function scheduleReminder(reminderId: string, time: Date, repeat: string) {
  await reminderQueue.add(
    'reminder',
    { reminderId, time, repeat },
    {
      repeat: {
        pattern: this.repeatToCron(repeat),
      },
      priority: 1,
    }
  );
}

// 处理提醒
const reminderWorker = new Worker(
  'reminders',
  async (job) => {
    const { reminderId } = job.data;
    const reminderService = new ReminderService();
    const reminder = await reminderService.getById(reminderId);
    
    if (reminder) {
      await reminderService.sendNotification(reminder);
    }
  },
  { connection }
);

// 主动提醒检查 (每小时检查一次)
export async function checkActiveReminders() {
  const now = new Date();
  const reminders = await reminderService.getActiveReminders(now);
  
  for (const reminder of reminders) {
    // 发送提醒
    await reminderService.sendNotification(reminder);
  }
}
```

---

## 6. 数据库设计

### 6.1 Schema

```sql
-- 日程表
CREATE TABLE calendar_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(255) NOT NULL,
  start TIMESTAMP NOT NULL,
  end TIMESTAMP,
  description TEXT,
  category VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 提醒表
CREATE TABLE reminders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(255) NOT NULL,
  time TIMESTAMP NOT NULL,
  repeat VARCHAR(50),
  enabled BOOLEAN DEFAULT true,
  sent_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 习惯表
CREATE TABLE habits (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  target_date DATE,
  completed BOOLEAN DEFAULT false,
  streak INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 7. 前端设计

### 7.1 Next.js项目结构

```
life-compass-agent/
├── src/
│   ├── app/
│   │   ├── (dashboard)/
│   │   │   ├── page.tsx
│   │   │   ├── calendar/page.tsx
│   │   │   ├── weather/page.tsx
│   │   │   └── habits/page.tsx
│   │   ├── api/
│   │   │   ├── calendar/route.ts
│   │   │   ├── reminders/route.ts
│   │   │   └── lunar/route.ts
│   │   └── layout.tsx
│   ├── components/
│   │   ├── ui/
│   │   ├── CalendarView.tsx
│   │   ├── WeatherCard.tsx
│   │   └── HabitTracker.tsx
│   └── services/
│       ├── calendar.ts
│       ├── reminders.ts
│       └── lunar.ts
└── package.json
```

---

## 8. 部署方案

### 8.1 Docker部署

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

---

**文档版本**: v1.0  
**最后更新**: 2026-03-05
