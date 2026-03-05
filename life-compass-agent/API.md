# LifeCompass Agent - API文档

**版本**: v1.0  
**Base URL**: `http://localhost:3003/api`

---

## 📋 目录

- [认证](#认证)
- [黄历查询](#黄历查询)
- [天气查询](#天气查询)
- [节气查询](#节气查询)
- [日程管理](#日程管理)
- [提醒管理](#提醒管理)
- [习惯追踪](#习惯追踪)

---

## 认证

与其他Agent相同，使用JWT认证。

---

## 黄历查询

### 今日黄历

```http
GET /lunar/today
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "solar_date": "2026-03-05",
    "lunar_date": "二月初七",
    "year": "丙午年",
    "month": "庚卯月",
    "day": "戊子日",
    "zodiac": "马",
    "star": "箕宿",
    
    "yi": ["嫁娶", "订盟", "祭祀", "出行"],
    "ji": ["开市", "安葬", "动土"],
    
    "good_hours": ["巳时", "未时"],
    "sha": "东",
    
    "gods": {
      "good": ["天德", "月德", "三合"],
      "bad": ["月破", "大耗"]
    },
    
    "weather_fortune": "宜出行",
    "marriage_fortune": "宜嫁娶"
  }
}
```

### 特定日期黄历

```http
GET /lunar/:date
Authorization: Bearer <token>
Query: date=2026-03-05
```

### 黄历知识

```http
GET /lunar/knowledge/:keyword
Authorization: Bearer <token>
Query: keyword=立春
```

**响应**:
```json
{
  "success": true,
  "data": {
    "keyword": "立春",
    "title": "立春 (Lichun)",
    "content": "立春是二十四节气中的第一个节气...",
    "date": "2026-02-04",
    "phenology": ["东风解冻", "蛰虫始振", "鱼上冰"],
    "customs": ["打春牛", "咬春", "迎春"],
    "health_tips": [
      "早睡早起，保持心情愉悦",
      "多吃蔬菜水果，减少油腻",
      "适当户外活动"
    ]
  }
}
```

---

## 天气查询

### 今日天气

```http
GET /weather/today
Authorization: Bearer <token>
Query: city=上海
```

**响应**:
```json
{
  "success": true,
  "data": {
    "city": "上海",
    "date": "2026-03-05",
    "condition": "多云转晴",
    "temp_min": 18,
    "temp_max": 22,
    "humidity": 65,
    "wind_speed": 3,
    "wind_direction": "东南风",
    "visibility": 10,
    "pressure": 1013,
    "uv_index": 5,
    
    "life_indices": {
      "wear": {
        "level": "舒适",
        "description": "建议穿薄外套"
      },
      "sport": {
        "level": "适宜",
        "description": "温度适宜，适合户外运动"
      },
      "wash_car": {
        "level": "适宜",
        "description": "空气良好，适合洗车"
      },
      "umbrella": {
        "level": "不需要",
        "description": "降水概率低"
      }
    },
    
    "air_quality": {
      "aqi": 75,
      "level": "良",
      "pm25": 35,
      "pm10": 50
    }
  }
}
```

### 7天预报

```http
GET /weather/forecast
Authorization: Bearer <token>
Query: city=上海&days=7
```

**响应**:
```json
{
  "success": true,
  "data": {
    "city": "上海",
    "forecast": [
      {
        "date": "2026-03-05",
        "condition": "多云转晴",
        "temp_min": 18,
        "temp_max": 22,
        "rain_probability": 0
      },
      {
        "date": "2026-03-06",
        "condition": "晴",
        "temp_min": 17,
        "temp_max": 23,
        "rain_probability": 0
      }
    ]
  }
}
```

### 实时天气

```http
GET /weather/realtime
Authorization: Bearer <token>
Query: city=上海
```

---

## 节气查询

### 节气列表

```http
GET /solar-terms
Authorization: Bearer <token>
Query: year=2026
```

**响应**:
```json
{
  "success": true,
  "data": {
    "year": 2026,
    "terms": [
      {
        "name": "立春",
        "date": "2026-02-04",
        "time": "06:46:18",
        "phenology": ["东风解冻", "蛰虫始振", "鱼上冰"]
      },
      {
        "name": "雨水",
        "date": "2026-02-19",
        "time": "02:33:21"
      }
    ]
  }
}
```

### 下个节气

```http
GET /solar-terms/next
Authorization: Bearer <token>
```

---

## 日程管理

### 创建日程

```http
POST /calendar/events
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "产品会议",
  "start": "2026-03-05T14:00:00",
  "end": "2026-03-05T15:00:00",
  "description": "会议室A",
  "category": "工作",
  "reminder": {
    "enabled": true,
    "minutes_before": 15
  },
  "repeat": {
    "frequency": "weekly",
    "until": "2026-04-30"
  }
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "id": "event_001",
    "title": "产品会议",
    "start": "2026-03-05T14:00:00Z",
    "end": "2026-03-05T15:00:00Z",
    "description": "会议室A",
    "category": "工作",
    "reminder": {
      "enabled": true,
      "minutes_before": 15
    },
    "repeat": {
      "frequency": "weekly",
      "until": "2026-04-30"
    },
    "created_at": "2026-03-05T10:00:00Z"
  }
}
```

### 查询日程

```http
GET /calendar/events
Authorization: Bearer <token>
Query: start=2026-03-05&end=2026-03-06
```

**响应**:
```json
{
  "success": true,
  "data": {
    "events": [
      {
        "id": "event_001",
        "title": "产品会议",
        "start": "2026-03-05T14:00:00Z",
        "end": "2026-03-05T15:00:00Z",
        "category": "工作",
        "all_day": false
      }
    ],
    "total": 1
  }
}
```

### 更新日程

```http
PATCH /calendar/events/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "产品会议（改期）",
  "start": "2026-03-05T16:00:00Z"
}
```

### 删除日程

```http
DELETE /calendar/events/:id
Authorization: Bearer <token>
```

---

## 提醒管理

### 创建提醒

```http
POST /reminders
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "吃药",
  "time": "21:00",
  "repeat": "daily",
  "enabled": true
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "id": "reminder_001",
    "title": "吃药",
    "time": "21:00:00",
    "repeat": "daily",
    "enabled": true,
    "next_trigger": "2026-03-05T21:00:00Z",
    "created_at": "2026-03-05T10:00:00Z"
  }
}
```

### 获取提醒列表

```http
GET /reminders
Authorization: Bearer <token>
Query: enabled=true
```

### 更新提醒

```http
PATCH /reminders/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "enabled": false
}
```

### 删除提醒

```http
DELETE /reminders/:id
Authorization: Bearer <token>
```

---

## 习惯追踪

### 创建习惯

```http
POST /habits
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "早起打卡",
  "target_time": "07:30",
  "frequency": "daily",
  "goal": 30
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "id": "habit_001",
    "name": "早起打卡",
    "target_time": "07:30:00",
    "frequency": "daily",
    "goal": 30,
    "streak": 0,
    "total_completed": 0,
    "created_at": "2026-03-05T10:00:00Z"
  }
}
```

### 打卡

```http
POST /habits/:id/check-in
Authorization: Bearer <token>
Content-Type: application/json

{
  "date": "2026-03-05",
  "completed": true,
  "actual_time": "07:28:00"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "habit_id": "habit_001",
    "date": "2026-03-05",
    "completed": true,
    "actual_time": "07:28:00",
    "streak": 5,
    "message": "太棒了！连续打卡5天！"
  }
}
```

### 获取习惯统计

```http
GET /habits/:id/stats
Authorization: Bearer <token>
Query: period=month
```

**响应**:
```json
{
  "success": true,
  "data": {
    "habit_id": "habit_001",
    "name": "早起打卡",
    "period": "month",
    "stats": {
      "total_days": 30,
      "completed_days": 25,
      "completion_rate": 83.3,
      "current_streak": 5,
      "longest_streak": 12,
      "average_time": "07:32:00"
    },
    "calendar": [
      { "date": "2026-03-01", "completed": true },
      { "date": "2026-03-02", "completed": true },
      { "date": "2026-03-03", "completed": false }
    ]
  }
}
```

### 获取所有习惯

```http
GET /habits
Authorization: Bearer <token>
```

---

## 专注计时器

### 开始专注

```http
POST /focus/start
Authorization: Bearer <token>
Content-Type: application/json

{
  "duration": 25,
  "task": "写代码",
  "category": "工作"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "session_id": "focus_001",
    "task": "写代码",
    "duration": 25,
    "started_at": "2026-03-05T10:00:00Z",
    "ends_at": "2026-03-05T10:25:00Z",
    "status": "running"
  }
}
```

### 暂停/恢复

```http
POST /focus/:sessionId/pause
Authorization: Bearer <token>
```

### 完成

```http
POST /focus/:sessionId/complete
Authorization: Bearer <token>
```

### 获取统计

```http
GET /focus/stats
Authorization: Bearer <token>
Query: period=week
```

---

## WebSocket事件

### 连接

```javascript
const ws = new WebSocket('ws://localhost:3003/ws');
```

### 提醒触发

```json
{
  "event": "reminder_triggered",
  "data": {
    "id": "reminder_001",
    "title": "吃药",
    "time": "21:00:00"
  }
}
```

### 习惯提醒

```json
{
  "event": "habit_reminder",
  "data": {
    "habit_id": "habit_001",
    "name": "早起打卡",
    "target_time": "07:30:00"
  }
}
```

### 专注完成

```json
{
  "event": "focus_completed",
  "data": {
    "session_id": "focus_001",
    "task": "写代码",
    "duration": 25
  }
}
```

---

## SDK示例

### JavaScript/TypeScript

```typescript
import { LifeCompassClient } from '@lifecompass/agent-sdk';

const client = new LifeCompassClient({
  baseURL: 'http://localhost:3003/api',
  token: '<your-jwt-token>'
});

// 获取今日黄历
const lunar = await client.lunar.getToday();

// 获取天气
const weather = await client.weather.getToday('上海');

// 创建日程
const event = await client.calendar.createEvent({
  title: '会议',
  start: '2026-03-05T14:00:00Z',
  end: '2026-03-05T15:00:00Z'
});

// 习惯打卡
await client.habits.checkIn('habit_001', {
  completed: true,
  actualTime: '07:28:00'
});

// 监听提醒
client.on('reminder_triggered', (reminder) => {
  console.log('提醒:', reminder.title);
});
```

---

**文档版本**: v1.0  
**最后更新**: 2026-03-05
