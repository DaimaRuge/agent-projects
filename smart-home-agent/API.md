# SmartHome Agent - API文档

**版本**: v1.0  
**Base URL**: `http://localhost:3001/api`

---

## 📋 目录

- [认证](#认证)
- [设备管理](#设备管理)
- [场景管理](#场景管理)
- [自动化规则](#自动化规则)
- [能耗监控](#能耗监控)
- [WebSocket事件](#websocket事件)

---

## 认证

### 登录

```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "name": "张三"
    }
  }
}
```

### 刷新Token

```http
POST /auth/refresh
Authorization: Bearer <token>
```

---

## 设备管理

### 获取所有设备

```http
GET /devices
Authorization: Bearer <token>
```

**查询参数**:
- `location` (可选): 按房间筛选
- `type` (可选): 按类型筛选 (light/ac/tv/curtain)
- `status` (可选): 按状态筛选 (online/offline)

**响应**:
```json
{
  "success": true,
  "data": {
    "devices": [
      {
        "id": "device_001",
        "name": "客厅灯",
        "type": "light",
        "location": "客厅",
        "brand": "Philips",
        "model": "Hue White",
        "protocol": "zigbee",
        "state": {
          "power": true,
          "brightness": 80,
          "color_temp": 4000
        },
        "online": true,
        "last_updated": "2026-03-05T12:00:00Z"
      }
    ],
    "total": 15,
    "page": 1,
    "per_page": 20
  }
}
```

### 获取单个设备

```http
GET /devices/:id
Authorization: Bearer <token>
```

### 控制设备

```http
POST /devices/:id/control
Authorization: Bearer <token>
Content-Type: application/json

{
  "action": "turn_on",
  "params": {
    "brightness": 100
  }
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "device_id": "device_001",
    "action": "turn_on",
    "result": "success",
    "new_state": {
      "power": true,
      "brightness": 100
    },
    "execution_time": 234
  }
}
```

### 批量控制设备

```http
POST /devices/batch-control
Authorization: Bearer <token>
Content-Type: application/json

{
  "device_ids": ["device_001", "device_002"],
  "action": "turn_off",
  "params": {}
}
```

### 发现新设备

```http
POST /devices/discover
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "discovered": 3,
    "devices": [
      {
        "id": "new_device_001",
        "name": "卧室灯",
        "type": "light",
        "brand": "Xiaomi"
      }
    ]
  }
}
```

---

## 场景管理

### 获取所有场景

```http
GET /scenes
Authorization: Bearer <token>
```

### 创建场景

```http
POST /scenes
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "观影模式",
  "icon": "🎬",
  "trigger": {
    "type": "voice",
    "keyword": "看电影"
  },
  "actions": [
    {
      "device_id": "light_001",
      "action": "set_brightness",
      "params": { "brightness": 30 }
    },
    {
      "device_id": "curtain_001",
      "action": "close",
      "params": {}
    },
    {
      "device_id": "tv_001",
      "action": "turn_on",
      "params": {}
    }
  ]
}
```

### 执行场景

```http
POST /scenes/:id/execute
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "scene_id": "scene_001",
    "scene_name": "观影模式",
    "executed_at": "2026-03-05T20:00:00Z",
    "actions": [
      { "device": "客厅灯", "action": "设置亮度30%", "status": "success" },
      { "device": "窗帘", "action": "关闭", "status": "success" },
      { "device": "电视", "action": "打开", "status": "success" }
    ],
    "execution_time": 1523
  }
}
```

---

## 自动化规则

### 创建规则

```http
POST /automations
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "早上开窗帘",
  "conditions": [
    {
      "type": "time",
      "value": "07:00"
    },
    {
      "type": "device_state",
      "device_id": "presence_001",
      "field": "home",
      "operator": "eq",
      "value": true
    }
  ],
  "actions": [
    {
      "device_id": "curtain_001",
      "action": "open",
      "params": {}
    }
  ],
  "enabled": true
}
```

### 获取规则列表

```http
GET /automations
Authorization: Bearer <token>
```

### 启用/禁用规则

```http
PATCH /automations/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "enabled": false
}
```

---

## 能耗监控

### 获取实时能耗

```http
GET /energy/realtime
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "total_power": 1250.5,
    "devices": [
      {
        "device_id": "ac_001",
        "name": "客厅空调",
        "power": 850.0
      },
      {
        "device_id": "light_001",
        "name": "客厅灯",
        "power": 15.5
      }
    ],
    "timestamp": "2026-03-05T12:00:00Z"
  }
}
```

### 获取历史能耗

```http
GET /energy/history?period=daily&start=2026-03-01&end=2026-03-05
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "period": "daily",
    "data": [
      {
        "date": "2026-03-01",
        "total_kwh": 12.5,
        "cost": 8.75
      },
      {
        "date": "2026-03-02",
        "total_kwh": 15.2,
        "cost": 10.64
      }
    ]
  }
}
```

---

## WebSocket事件

### 连接

```javascript
const ws = new WebSocket('ws://localhost:3001/ws');

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'auth',
    token: '<your-jwt-token>'
  }));
};
```

### 事件类型

#### 设备状态变化

```json
{
  "event": "device_state_changed",
  "data": {
    "device_id": "device_001",
    "name": "客厅灯",
    "old_state": { "power": false },
    "new_state": { "power": true, "brightness": 100 },
    "timestamp": "2026-03-05T12:00:00Z"
  }
}
```

#### 场景执行

```json
{
  "event": "scene_executed",
  "data": {
    "scene_id": "scene_001",
    "scene_name": "回家模式",
    "triggered_by": "voice",
    "timestamp": "2026-03-05T18:30:00Z"
  }
}
```

#### 能耗告警

```json
{
  "event": "energy_alert",
  "data": {
    "type": "high_consumption",
    "message": "当前功率超过2000W",
    "current_power": 2150.5,
    "threshold": 2000,
    "timestamp": "2026-03-05T12:00:00Z"
  }
}
```

---

## 错误处理

所有错误响应遵循统一格式：

```json
{
  "success": false,
  "error": {
    "code": "DEVICE_NOT_FOUND",
    "message": "设备不存在",
    "details": {
      "device_id": "device_999"
    }
  }
}
```

### 错误代码

| 代码 | HTTP状态码 | 说明 |
|-----|----------|------|
| UNAUTHORIZED | 401 | 未授权 |
| FORBIDDEN | 403 | 权限不足 |
| DEVICE_NOT_FOUND | 404 | 设备不存在 |
| DEVICE_OFFLINE | 503 | 设备离线 |
| ACTION_FAILED | 500 | 执行失败 |
| RATE_LIMIT_EXCEEDED | 429 | 请求过于频繁 |

---

## SDK使用示例

### JavaScript/TypeScript

```typescript
import { SmartHomeClient } from '@smarthome/agent-sdk';

const client = new SmartHomeClient({
  baseURL: 'http://localhost:3001/api',
  token: '<your-jwt-token>'
});

// 获取所有设备
const devices = await client.devices.list();

// 控制设备
await client.devices.control('device_001', {
  action: 'turn_on',
  params: { brightness: 100 }
});

// 执行场景
await client.scenes.execute('scene_001');

// 监听设备状态变化
client.on('device_state_changed', (event) => {
  console.log('设备状态变化:', event);
});
```

### Python

```python
from smarthome_agent import Client

client = Client(
    base_url='http://localhost:3001/api',
    token='<your-jwt-token>'
)

# 获取设备
devices = client.devices.list()

# 控制设备
client.devices.control('device_001', action='turn_on', brightness=100)

# 执行场景
client.scenes.execute('scene_001')
```

---

**文档版本**: v1.0  
**最后更新**: 2026-03-05
