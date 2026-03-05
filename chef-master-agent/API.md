# ChefMaster Agent - API文档

**版本**: v1.0  
**Base URL**: `http://localhost:3002/api`

---

## 📋 目录

- [认证](#认证)
- [菜谱搜索](#菜谱搜索)
- [菜谱详情](#菜谱详情)
- [AI菜谱生成](#ai菜谱生成)
- [营养分析](#营养分析)
- [烹饪指导](#烹饪指导)
- [用户收藏](#用户收藏)

---

## 认证

与SmartHome Agent相同，使用JWT认证。

---

## 菜谱搜索

### 搜索菜谱

```http
POST /recipes/search
Authorization: Bearer <token>
Content-Type: application/json

{
  "query": "红烧肉",
  "filters": {
    "cuisine": "中餐",
    "cooking_time": "<30",
    "difficulty": "简单",
    "dietary": ["素食", "减脂"]
  },
  "limit": 10,
  "offset": 0
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "recipes": [
      {
        "id": "recipe_001",
        "name": "红烧肉",
        "image": "https://example.com/hongshaorou.jpg",
        "rating": 4.8,
        "review_count": 1234,
        "view_count": 5678,
        "cuisine": "中餐",
        "cooking_method": "炖",
        "prep_time": 15,
        "cook_time": 45,
        "difficulty": "中等",
        "tags": ["家常菜", "肉类", "下饭"]
      }
    ],
    "total": 150,
    "page": 1,
    "per_page": 10
  }
}
```

### 向量搜索（语义搜索）

```http
POST /recipes/semantic-search
Authorization: Bearer <token>
Content-Type: application/json

{
  "query": "适合夏天的清淡菜",
  "limit": 10
}
```

---

## 菜谱详情

### 获取菜谱详情

```http
GET /recipes/:id
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "id": "recipe_001",
    "name": "红烧肉",
    "description": "经典中式菜肴...",
    "images": ["url1", "url2"],
    "rating": 4.8,
    "review_count": 1234,
    
    "ingredients": [
      {
        "name": "五花肉",
        "quantity": "500",
        "unit": "克"
      },
      {
        "name": "生抽",
        "quantity": "3",
        "unit": "勺"
      }
    ],
    
    "steps": [
      {
        "number": 1,
        "content": "五花肉切块，冷水下锅焯水",
        "image": "url",
        "estimated_time": 5,
        "tips": "焯水可以去除血沫"
      },
      {
        "number": 2,
        "content": "热锅冷油，下肉煸炒至出油",
        "image": "url",
        "estimated_time": 8,
        "tips": "小火慢炒，避免糊锅"
      }
    ],
    
    "nutrition": {
      "calories": 650,
      "protein": 32,
      "carbs": 45,
      "fat": 48,
      "fiber": 2
    },
    
    "cuisine": "中餐",
    "cooking_method": "炖",
    "prep_time": 15,
    "cook_time": 45,
    "servings": 4,
    "difficulty": "中等",
    
    "tags": ["家常菜", "肉类", "下饭"],
    "related_recipes": ["recipe_002", "recipe_003"]
  }
}
```

---

## AI菜谱生成

### 根据食材生成菜谱

```http
POST /recipes/generate
Authorization: Bearer <token>
Content-Type: application/json

{
  "ingredients": ["鸡蛋", "西红柿", "豆腐"],
  "style": "中餐",
  "meal_type": "晚餐",
  "preferences": {
    "spicy": false,
    "vegetarian": true
  }
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "generated_recipes": [
      {
        "id": "gen_recipe_001",
        "name": "西红柿鸡蛋豆腐汤",
        "description": "营养丰富的快手汤品",
        "ingredients": [
          { "name": "鸡蛋", "quantity": "2", "unit": "个" },
          { "name": "西红柿", "quantity": "2", "unit": "个" },
          { "name": "豆腐", "quantity": "200", "unit": "克" }
        ],
        "steps": [
          {
            "number": 1,
            "content": "豆腐切块，西红柿切块",
            "estimated_time": 3
          },
          {
            "number": 2,
            "content": "热锅下油，炒鸡蛋",
            "estimated_time": 2
          },
          {
            "number": 3,
            "content": "加水烧开，放入豆腐和西红柿",
            "estimated_time": 10
          }
        ],
        "nutrition": {
          "calories": 180,
          "protein": 15,
          "carbs": 12,
          "fat": 10
        },
        "cook_time": 15,
        "difficulty": "简单"
      }
    ],
    "recommendation": {
      "recipe_id": "gen_recipe_001",
      "reason": "食材利用率最高，营养均衡"
    }
  }
}
```

---

## 营养分析

### 分析菜谱营养

```http
GET /nutrition/analyze/:recipeId
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "recipe_id": "recipe_001",
    "recipe_name": "红烧肉",
    "nutrition_per_serving": {
      "calories": 650,
      "protein": 32,
      "carbs": 45,
      "fat": 48,
      "fiber": 2,
      "sodium": 1200,
      "vitamins": {
        "A": "10%",
        "C": "5%",
        "D": "0%"
      }
    },
    "health_score": 65,
    "suggestions": [
      "脂肪含量较高，建议搭配蔬菜",
      "钠含量偏高，减少酱油用量"
    ]
  }
}
```

### 分析用户饮食记录

```http
GET /nutrition/daily-summary
Authorization: Bearer <token>
Query: date=2026-03-05
```

**响应**:
```json
{
  "success": true,
  "data": {
    "date": "2026-03-05",
    "total_nutrition": {
      "calories": 1850,
      "protein": 85,
      "carbs": 200,
      "fat": 70
    },
    "target_nutrition": {
      "calories": 2000,
      "protein": 100,
      "carbs": 200,
      "fat": 67
    },
    "completion_percentage": {
      "calories": 92.5,
      "protein": 85,
      "carbs": 100,
      "fat": 104.5
    },
    "meals": [
      {
        "type": "早餐",
        "recipes": ["recipe_010"],
        "nutrition": { "calories": 450, "protein": 20 }
      },
      {
        "type": "午餐",
        "recipes": ["recipe_001"],
        "nutrition": { "calories": 650, "protein": 32 }
      }
    ]
  }
}
```

---

## 烹饪指导

### 开始烹饪会话

```http
POST /cooking/start
Authorization: Bearer <token>
Content-Type: application/json

{
  "recipe_id": "recipe_001",
  "mode": "voice"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "session_id": "session_001",
    "recipe_name": "红烧肉",
    "total_steps": 5,
    "current_step": 1,
    "estimated_time": 60,
    "voice_enabled": true
  }
}
```

### 获取当前步骤

```http
GET /cooking/:sessionId/current-step
Authorization: Bearer <token>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "step_number": 2,
    "content": "热锅冷油，下肉煸炒至出油",
    "estimated_time": 8,
    "timer": {
      "enabled": true,
      "duration": 480,
      "remaining": 300
    },
    "tips": "小火慢炒，避免糊锅",
    "image": "url",
    "voice_text": "现在进行第2步，热锅冷油，下肉煸炒至出油。记得用小火慢炒，避免糊锅。预计需要8分钟。"
  }
}
```

### 完成步骤

```http
POST /cooking/:sessionId/complete-step
Authorization: Bearer <token>
Content-Type: application/json

{
  "step_number": 2
}
```

### 询问问题

```http
POST /cooking/:sessionId/ask
Authorization: Bearer <token>
Content-Type: application/json

{
  "question": "这个步骤怎么做？"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "answer": "您可以把五花肉切成2-3cm见方的块，记得冷水下锅，这样可以去除血沫。需要我详细解释吗？",
    "related_tips": [
      "切肉时保持刀刃锋利",
      "冷水下锅能更好地去除杂质"
    ]
  }
}
```

---

## 用户收藏

### 收藏菜谱

```http
POST /favorites
Authorization: Bearer <token>
Content-Type: application/json

{
  "recipe_id": "recipe_001"
}
```

### 获取收藏列表

```http
GET /favorites
Authorization: Bearer <token>
Query: page=1&limit=20
```

### 删除收藏

```http
DELETE /favorites/:recipeId
Authorization: Bearer <token>
```

---

## 饮食记录

### 添加饮食记录

```http
POST /food-log
Authorization: Bearer <token>
Content-Type: application/json

{
  "recipe_id": "recipe_001",
  "meal_type": "午餐",
  "servings": 1,
  "date": "2026-03-05"
}
```

### 拍照识别

```http
POST /food-log/recognize
Authorization: Bearer <token>
Content-Type: multipart/form-data

image: <file>
```

**响应**:
```json
{
  "success": true,
  "data": {
    "recognized_items": [
      {
        "name": "红烧肉",
        "confidence": 0.95,
        "nutrition": {
          "calories": 650,
          "protein": 32
        }
      }
    ]
  }
}
```

---

## WebSocket事件

### 连接

```javascript
const ws = new WebSocket('ws://localhost:3002/ws');

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'auth',
    token: '<your-jwt-token>'
  }));
};
```

### 烹饪进度更新

```json
{
  "event": "cooking_progress",
  "data": {
    "session_id": "session_001",
    "step_number": 2,
    "progress": 40,
    "remaining_time": 300
  }
}
```

### 计时器提醒

```json
{
  "event": "timer_alert",
  "data": {
    "session_id": "session_001",
    "step_number": 2,
    "message": "第2步已完成，请进行第3步"
  }
}
```

---

## SDK示例

### JavaScript/TypeScript

```typescript
import { ChefMasterClient } from '@chefmaster/agent-sdk';

const client = new ChefMasterClient({
  baseURL: 'http://localhost:3002/api',
  token: '<your-jwt-token>'
});

// 搜索菜谱
const recipes = await client.recipes.search({
  query: '红烧肉',
  filters: { cuisine: '中餐' }
});

// 生成菜谱
const generated = await client.recipes.generate({
  ingredients: ['鸡蛋', '西红柿'],
  style: '中餐'
});

// 开始烹饪
const session = await client.cooking.start('recipe_001');
await client.cooking.completeStep(session.id, 1);

// 监听烹饪进度
client.on('cooking_progress', (event) => {
  console.log('当前步骤:', event.step_number);
});
```

---

**文档版本**: v1.0  
**最后更新**: 2026-03-05
