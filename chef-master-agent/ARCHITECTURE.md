# ChefMaster Agent - 架构设计文档

**版本**: v1.0  
**更新时间**: 2026-03-05

---

## 1. 架构概览

### 1.1 设计原则

1. **数据驱动**: 丰富的菜谱数据是核心资产
2. **智能优先**: AI辅助提升用户体验
3. **模块化**: 菜谱、营养、生成等功能独立
4. **可扩展**: 易于添加新菜系和功能

### 1.2 技术栈选型

| 层级 | 技术选型 | 理由 |
|-----|---------|------|
| **Agent框架** | LangChain + Claude SDK | NLU能力强，支持函数调用 |
| **语言** | TypeScript/Node.js | 类型安全，前端统一 |
| **LLM** | Claude 3.5 Sonnet | 理解能力最强，支持长文本 |
| **数据库** | PostgreSQL + Vector DB | 结构化存储 + 向量搜索 |
| **搜索** | Pinecone / Milvus | 语义搜索 |
| **缓存** | Redis | 提升响应速度 |
| **前端** | Next.js + React | SSR，SEO友好 |
| **语音** | Web Speech API + Whisper | 本地语音识别 |

---

## 2. 系统架构

### 2.1 宏观架构

```
┌─────────────────────────────────────────────────────┐
│                     用户界面层                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────┐ │
│  │  Web App │  │ iOS App  │  │Android App│  │语音  │ │
│  │ (Next.js)│  │  (RN)    │  │  (RN)    │  │助手  │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────┘ │
└─────────────────────────────────────────────────────┘
                       ↓ HTTPS
┌─────────────────────────────────────────────────────┐
│                      API网关                         │
│  ┌──────────────────────────────────────────────┐  │
│  │ 认证 | 限流 | 路由 | 日志 | 监控               │  │
│  └──────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│                  ChefMaster Agent                   │
│  ┌──────────────────────────────────────────────┐  │
│  │           LangChain Orchestrator              │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  │  │
│  │  │ NLU      │→ │ Planner  │→ │Executor  │  │  │
│  │  │ Parser   │  │  Engine  │  │  Engine  │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  │  │
│  └──────────────────────────────────────────────┘  │
│                                                      │
│  Tools (LangChain Tools)                            │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐     │
│  │SearchTool  │ │GenTool     │ │GuideTool   │     │
│  └────────────┘ └────────────┘ └────────────┘     │
└─────────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│                   服务层                            │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐     │
│  │RecipeService│ │Nutrition   │ │Generator   │     │
│  │            │ │Service     │ │Service     │     │
│  └────────────┘ └────────────┘ └────────────┘     │
│                                                      │
│  ┌────────────┐ ┌────────────┐                      │
│  │RecEngine   │ │Recorder    │                      │
│  └────────────┘ └────────────┘                      │
└─────────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│                   数据层                            │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐     │
│  │PostgreSQL  │ │ Redis      │ │Vector DB   │     │
│  │(菜谱数据)  │ │ (缓存)     │ │ (语义搜索) │     │
│  └────────────┘ └────────────┘ └────────────┘     │
└─────────────────────────────────────────────────────┘
```

---

## 3. 核心模块设计

### 3.1 Agent Service

```typescript
// chef-master-agent/src/core/ChefMasterAgent.ts

import { ChatAnthropic } from "@langchain/anthropic";
import { Tool } from "@langchain/core/tools";
import { createOpenAIFunctionsAgent, AgentExecutor } from "langchain/agents";
import { pull } from "langchain/hub";

export class ChefMasterAgent {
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
      new RecipeSearchTool(),
      new RecipeGeneratorTool(),
      new CookingGuideTool(),
      new NutritionAnalyzerTool(),
    ];

    // 初始化Agent
    this.initializeAgent();
  }

  private async initializeAgent() {
    const prompt = await pull<ChatPromptTemplate>(
      "hwchase17/openai-functions-agent"
    );

    const systemPrompt = `你是一个专业的厨房助手 ChefMaster。

你的职责：
1. 帮助用户查询菜谱
2. 根据食材生成菜谱
3. 提供烹饪指导
4. 分析营养信息

技能：
- 精通中餐、西餐、日料等多种菜系
- 了解各种烹饪技巧和步骤
- 能够分析食物营养成分

原则：
- 回答要简洁明了
- 步骤要详细但不过于冗长
- 主动询问用户是否需要更多帮助`;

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

### 3.2 菜谱搜索工具

```typescript
// chef-master-agent/src/tools/RecipeSearchTool.ts

import { Tool } from "@langchain/core/tools";
import { RecipeService } from "../services/RecipeService";

export class RecipeSearchTool extends Tool {
  name = "recipe_search";
  description = `搜索菜谱。

输入格式（JSON）:
{
  "query": "红烧肉",
  "filters": {
    "cooking_time": "<30",
    "difficulty": "简单",
    "cuisine": "中餐"
  },
  "limit": 10
}

示例:
- 搜索红烧肉: {"query": "红烧肉", "limit": 10}
- 搜索素食菜谱: {"query": "素食", "filters": {"diet": "素食"}, "limit": 10}
- 搜索<30分钟菜谱: {"query": "", "filters": {"cooking_time": "<30"}, "limit": 10}
`;

  constructor(private recipeService: RecipeService) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);
      const recipes = await this.recipeService.search(params);

      if (recipes.length === 0) {
        return "没有找到匹配的菜谱，您可以尝试:
1. 缩小搜索范围（比如只搜索菜名）
2. 尝试不同的关键词
3. 使用'生成菜谱'功能，告诉我您有什么食材，我来帮您想`;
      }

      return this.formatRecipes(recipes);
    } catch (error) {
      return `搜索失败: ${error.message}`;
    }
  }

  private formatRecipes(recipes: Recipe[]): string {
    return recipes.map((r, i) => {
      return `
${i + 1}. 🍖 ${r.name}
   📝 ${r.reviewCount}条评价 | 👀 ${r.viewCount}次查看
   ⏱️ 预计 ${r.prepTime + r.cookTime}分钟
   📊 ${r.difficulty} | 🍽️ ${r.cuisine}
   [查看详情]`;
    }).join('\n');
  }
}
```

### 3.3 AI菜谱生成工具

```typescript
// chef-master-agent/src/tools/RecipeGeneratorTool.ts

import { Tool } from "@langchain/core/tools";
import { GeneratorService } from "../services/GeneratorService";

export class RecipeGeneratorTool extends Tool {
  name = "recipe_generate";
  description = `根据食材生成菜谱。

输入格式（JSON）:
{
  "ingredients": ["鸡蛋", "西红柿", "豆腐"],
  "style": "中餐",
  "meal_type": "晚餐"
}

示例:
- 生成菜谱: {"ingredients": ["鸡蛋", "西红柿"]}
- 生成日式菜谱: {"ingredients": ["三文鱼", "豆腐"], "style": "日料"}
`;

  constructor(private generatorService: GeneratorService) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);
      const recipes = await this.generatorService.generate(params);

      if (recipes.length === 0) {
        return "没有找到合适的菜谱，建议您:
1. 提供更多食材
2. 尝试不同的菜系
3. 联系客服";
      }

      return `我为您生成了 ${recipes.length} 个菜谱:

${recipes.map((r, i) => {
  return `
${i + 1}. 🍽️ ${r.name}
   🥗 主要食材: ${r.ingredients.join(', ')}
   ⏱️ 制作时间: ${r.cookTime}分钟
   📊 难度: ${r.difficulty}
   [查看详情]`;
}).join('\n')}

您想要哪一个？或者需要我详细介绍？`;
    } catch (error) {
      return `生成失败: ${error.message}`;
    }
  }
}
```

### 3.4 烹饪指导工具

```typescript
// chef-master-agent/src/tools/CookingGuideTool.ts

import { Tool } from "@langchain/core/tools";
import { GuideService } from "../services/GuideService";

export class CookingGuideTool extends Tool {
  name = "cooking_guide";
  description = `提供烹饪指导。

输入格式（JSON）:
{
  "recipe_id": "recipe_123",
  "step_number": 2,
  "question": "这个步骤怎么做？"
}

示例:
- 获取步骤2: {"recipe_id": "recipe_123", "step_number": 2}
- 询问如何炒菜: {"recipe_id": "", "step_number": 0, "question": "如何控制火候？"}
`;

  constructor(private guideService: GuideService) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);

      if (params.question) {
        // 通用烹饪问题
        return this.answerGeneralQuestion(params.question);
      }

      // 获取特定步骤指导
      const guide = await this.guideService.getStepGuide(
        params.recipe_id,
        params.step_number
      );

      return `
📖 ${guide.step_name}

${guide.description}

💡 提示: ${guide.tips}
⏱️ 预计时间: ${guide.estimated_time}

需要更详细的说明吗？`;
    } catch (error) {
      return `指导失败: ${error.message}`;
    }
  }

  private answerGeneralQuestion(question: string): string {
    const answers = {
      "火候": "火候控制很重要：
- 旺火（爆炒、快炒）：油温7-8成热
- 中火（炖煮、焖）：油温5-6成热
- 小火（慢炖、煨）：油温3-4成热

具体要根据食材和烹饪方式调整",
      "盐放多少": "盐的用量要根据菜量和个人口味：
- 一般炒菜：1-2茶匙（约5-10克）
- 汤类：3-5茶匙
- 重口味菜：可以适当多放

建议先少放，试味后再调整",
      "如何保持青菜翠绿": "保持青菜翠绿的技巧：
1. 下锅前用盐水焯一下（30秒）
2. 爆炒要快，大火快炒
3. 不要盖锅盖太久
4. 准备时加一点盐
5. 出锅前淋一点明油",
    };

    const lowerQuestion = question.toLowerCase();
    for (const [key, answer] of Object.entries(answers)) {
      if (lowerQuestion.includes(key.toLowerCase())) {
        return answer;
      }
    }

    return `关于 "${question}"，我可以提供以下帮助：
1. 查看菜谱的具体步骤
2. 详细解释某个步骤
3. 提供烹饪技巧建议

您想选择哪种方式？`;
  }
}
```

### 3.5 营养分析工具

```typescript
// chef-master-agent/src/tools/NutritionTool.ts

import { Tool } from "@langchain/core/tools";
import { NutritionService } from "../services/NutritionService";

export class NutritionTool extends Tool {
  name = "nutrition_analyze";
  description = `分析食物营养成分。

输入格式（JSON）:
{
  "recipe_id": "recipe_123",
  "meal_type": "午餐"
}

示例:
- 分析菜谱营养: {"recipe_id": "recipe_123"}
- 分析午餐: {"recipe_id": "", "meal_type": "午餐"}
`;

  constructor(private nutritionService: NutritionService) {
    super();
  }

  async _call(input: string): Promise<string> {
    try {
      const params = JSON.parse(input);

      let nutrition;
      if (params.recipe_id) {
        nutrition = await this.nutritionService.analyzeRecipe(params.recipe_id);
      } else if (params.meal_type) {
        nutrition = await this.nutritionService.analyzeMealType(params.meal_type);
      }

      if (!nutrition) {
        return "无法分析营养信息";
      }

      return this.formatNutrition(nutrition);
    } catch (error) {
      return `分析失败: ${error.message}`;
    }
  }

  private formatNutrition(nutrition: NutritionInfo): string {
    return `
📊 ${nutrition.meal_name} 营养分析

🔥 热量: ${nutrition.calories} kcal
💪 蛋白质: ${nutrition.protein}g
🍞 碳水: ${nutrition.carbs}g
🥑 脂肪: ${nutrition.fat}g

📈 营养构成:
- 蛋白质占比: ${nutrition.proteinPercent}%
- 碳水占比: ${nutrition.carbsPercent}%
- 脂肪占比: ${nutrition.fatPercent}%

${nutrition.suggestion ? `💡 建议: ${nutrition.suggestion}` : ''}`;
  }
}
```

---

## 4. 菜谱数据库设计

### 4.1 数据库Schema

```sql
-- 菜谱表
CREATE TABLE recipes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  image_url VARCHAR(500),
  rating DECIMAL(2,1),
  review_count INT DEFAULT 0,
  view_count INT DEFAULT 0,

  cuisine VARCHAR(100),          -- 中餐/西餐/日料
  cooking_method VARCHAR(100),   -- 炒/煮/蒸/炸
  prep_time INT,                -- 准备时间（分钟）
  cook_time INT,                -- 烹饪时间（分钟）

  difficulty VARCHAR(50),       -- 简单/中等/困难
  dietary_tags TEXT[],          -- 素食/减脂/无麸质等
  cooking_tags TEXT[],          -- 快手/家常/聚会等

  -- AI字段
  embedding VECTOR(1536),       -- OpenAI embedding
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 食材表
CREATE TABLE ingredients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL UNIQUE,
  category VARCHAR(50),
  nutrition JSONB,              -- 营养数据
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 菜谱食材关系表
CREATE TABLE recipe_ingredients (
  recipe_id UUID REFERENCES recipes(id) ON DELETE CASCADE,
  ingredient_id UUID REFERENCES ingredients(id) ON DELETE CASCADE,
  quantity VARCHAR(50),         -- 数量描述
  unit VARCHAR(50),             -- 克/个/勺
  PRIMARY KEY (recipe_id, ingredient_id)
);

-- 步骤表
CREATE TABLE steps (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  recipe_id UUID REFERENCES recipes(id) ON DELETE CASCADE,
  step_number INT NOT NULL,
  content TEXT NOT NULL,
  image_url VARCHAR(500),
  estimated_time INT,           -- 预计时间（分钟）
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(recipe_id, step_number)
);

-- 用户收藏
CREATE TABLE favorites (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  recipe_id UUID REFERENCES recipes(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, recipe_id)
);

-- 营养分析记录
CREATE TABLE nutrition_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID,
  recipe_id UUID REFERENCES recipes(id),
  meal_type VARCHAR(50),        -- 早餐/午餐/晚餐
  calories INT,
  protein INT,
  carbs INT,
  fat INT,
  analyzed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.2 向量数据库

```typescript
// 使用Pinecone存储菜谱embedding

import { Pinecone } from "@pinecone-database/pinecone";

const pinecone = new Pinecone({
  apiKey: process.env.PINECONE_API_KEY,
});

const index = pinecone.index("chefmaster-recipes");

async function searchRecipes(query: string, topK: number = 10) {
  // 1. 生成embedding
  const embedding = await openai.embeddings.create({
    model: "text-embedding-ada-002",
    input: query,
  });

  // 2. 搜索
  const results = await index.query({
    vector: embedding.data[0].embedding,
    topK: topK,
    includeMetadata: true,
  });

  // 3. 返回菜谱
  return results.matches;
}
```

---

## 5. 服务层设计

### 5.1 RecipeService

```typescript
// chef-master-agent/src/services/RecipeService.ts

export class RecipeService {
  private db: Database;
  private vectorSearch: VectorSearch;

  async search(params: SearchParams): Promise<Recipe[]> {
    const { query, filters, limit } = params;

    // 1. 尝试向量搜索
    if (query) {
      const vectorResults = await this.vectorSearch.search(query, limit);
      if (vectorResults.length > 0) {
        return vectorResults;
      }
    }

    // 2. 回退到数据库搜索
    return await this.db.searchRecipes({
      query: query || undefined,
      ...filters,
      limit: limit || 10,
    });
  }

  async getRecipe(recipeId: string): Promise<Recipe> {
    const recipe = await this.db.getRecipe(recipeId);

    // 更新浏览量
    await this.db.incrementViewCount(recipeId);

    return recipe;
  }

  async getIngredients(recipeId: string): Promise<Ingredient[]> {
    return await this.db.getRecipeIngredients(recipeId);
  }

  async getSteps(recipeId: string): Promise<RecipeStep[]> {
    return await this.db.getRecipeSteps(recipeId);
  }
}
```

### 5.2 GeneratorService (AI生成)

```typescript
// chef-master-agent/src/services/GeneratorService.ts

export class GeneratorService {
  private llm: ChatAnthropic;

  async generate(params: GenerateParams): Promise<Recipe[]> {
    const { ingredients, style, meal_type } = params;

    // 构建提示词
    const prompt = `请根据以下信息生成3个菜谱：

食材: ${ingredients.join(', ')}
菜系风格: ${style || '中餐'}
用餐类型: ${meal_type || '晚餐'}

要求：
1. 每个菜谱包含：名称、食材、步骤、预计时间、难度
2. 食材要充分利用提供的食材
3. 步骤要详细清晰
4. 返回JSON格式

返回格式：
{
  "recipes": [
    {
      "name": "菜谱名称",
      "ingredients": ["食材1", "食材2"],
      "steps": ["步骤1", "步骤2"],
      "cook_time": 30,
      "difficulty": "简单"
    }
  ]
}`;

    // 调用LLM
    const response = await this.llm.invoke(prompt);
    const result = JSON.parse(response.content.toString());

    // 保存到数据库
    const recipes = [];
    for (const recipe of result.recipes) {
      const recipeId = await this.saveGeneratedRecipe(recipe);
      recipes.push(recipeId);
    }

    return recipes;
  }

  private async saveGeneratedRecipe(recipe: any): Promise<string> {
    // 1. 保存菜谱基本信息
    const recipeId = await this.db.insertRecipe({
      name: recipe.name,
      cuisine: '自定义',
      cooking_method: '未知',
      prep_time: 5,
      cook_time: recipe.cook_time,
      difficulty: recipe.difficulty,
    });

    // 2. 保存食材
    for (const ingredient of recipe.ingredients) {
      await this.db.insertIngredient(ingredient);
    }

    // 3. 保存步骤
    for (let i = 0; i < recipe.steps.length; i++) {
      await this.db.insertStep(recipeId, i + 1, recipe.steps[i]);
    }

    // 4. 生成embedding
    await this.generateEmbedding(recipeId);

    return recipeId;
  }
}
```

---

## 6. 推荐引擎

### 6.1 混合推荐算法

```typescript
// chef-master-agent/src/services/RecommendationEngine.ts

export class RecommendationEngine {
  async getRecommendations(userId: string): Promise<Recipe[]> {
    const userHistory = await this.getUserHistory(userId);
    const userPreferences = await this.getUserPreferences(userId);
    const currentSeason = this.getCurrentSeason();
    const fridgeItems = await this.getUserFridgeItems(userId);

    // 混合多个推荐策略
    const strategies = [
      // 1. 协同过滤
      this.collaborativeFiltering(userId, userHistory),

      // 2. 内容推荐
      this.contentBased(userPreferences, fridgeItems),

      // 3. 季节推荐
      this.seasonalRecommendations(currentSeason, userHistory),

      // 4. 基于用户位置
      this.locationBasedRecommendations(userId),
    ];

    // 融合推荐结果
    return this.fuseRecommendations(strategies);
  }

  private fuseRecommendations(strategies: Recipe[][]): Recipe[] {
    // 使用加权融合算法
    const scores = new Map<string, number>();

    for (const strategy of strategies) {
      for (const recipe of strategy) {
        const currentScore = scores.get(recipe.id) || 0;
        scores.set(recipe.id, currentScore + 1);
      }
    }

    // 按分数排序
    return Array.from(scores.entries())
      .sort((a, b) => b[1] - a[1])
      .slice(0, 10)
      .map(([id]) => this.getRecipeById(id));
  }
}
```

---

## 7. 前端设计

### 7.1 Next.js项目结构

```
chef-master-agent/
├── src/
│   ├── app/                      # Next.js App Router
│   │   ├── (dashboard)/          # 主应用组
│   │   │   ├── page.tsx
│   │   │   ├── search/page.tsx
│   │   │   ├── recipe/[id]/page.tsx
│   │   │   └── cooking/page.tsx
│   │   ├── (profile)/            # 用户组
│   │   │   ├── page.tsx
│   │   │   └── nutrition/page.tsx
│   │   ├── api/                  # API路由
│   │   │   ├── chat/route.ts
│   │   │   ├── recipes/route.ts
│   │   │   └── nutrition/route.ts
│   │   └── layout.tsx
│   ├── components/               # React组件
│   │   ├── ui/                   # UI组件
│   │   ├── RecipeCard.tsx
│   │   ├── CookingGuide.tsx
│   │   └── NutritionChart.tsx
│   ├── services/                 # API服务
│   │   ├── chat.ts
│   │   ├── recipes.ts
│   │   └── nutrition.ts
│   ├── types/                    # TypeScript类型
│   │   └── index.ts
│   └── lib/                      # 工具函数
│       ├── utils.ts
│       └── constants.ts
├── public/                       # 静态资源
└── package.json
```

### 7.2 核心页面

```typescript
// src/app/(dashboard)/page.tsx

'use client';

import { useState } from 'react';
import { SearchBar } from '@/components/ui/SearchBar';
import { RecipeCard } from '@/components/RecipeCard';
import { useChat } from '@/services/chat';

export default function Home() {
  const [recipes, setRecipes] = useState<Recipe[]>([]);
  const [loading, setLoading] = useState(false);

  const handleSearch = async (query: string) => {
    setLoading(true);
    const result = await searchRecipes(query);
    setRecipes(result);
    setLoading(false);
  };

  return (
    <main className="min-h-screen bg-gradient-to-br from-orange-50 to-yellow-50">
      {/* 语音搜索按钮 */}
      <VoiceSearchButton />

      {/* 搜索框 */}
      <SearchBar onSearch={handleSearch} />

      {/* 推荐菜谱 */}
      <section className="p-6">
        <h2 className="text-2xl font-bold mb-4">今日推荐</h2>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {recipes.map(recipe => (
            <RecipeCard key={recipe.id} recipe={recipe} />
          ))}
        </div>
      </section>
    </main>
  );
}
```

---

## 8. 测试策略

### 8.1 单元测试

```typescript
// src/services/RecipeService.test.ts

import { describe, it, expect, beforeEach } from 'vitest';
import { RecipeService } from '../RecipeService';

describe('RecipeService', () => {
  let service: RecipeService;

  beforeEach(() => {
    service = new RecipeService(mockDatabase);
  });

  it('should search recipes by name', async () => {
    const results = await service.search({
      query: '红烧肉',
      limit: 10
    });

    expect(results).toHaveLength(2);
    expect(results[0].name).toContain('红烧肉');
  });

  it('should filter by cooking time', async () => {
    const results = await service.search({
      filters: { cooking_time: '<30' },
      limit: 10
    });

    expect(results.every(r => r.cook_time <= 30)).toBe(true);
  });
});
```

### 8.2 集成测试

```typescript
// tests/integration/chat-flow.test.ts

describe('Chat Flow Integration', () => {
  test('complete cooking flow', async () => {
    // 1. 用户搜索菜谱
    const searchResult = await agent.chat('我想吃红烧肉');
    expect(searchResult.success).toBe(true);

    // 2. 用户选择菜谱
    const recipeDetail = await agent.chat('查看详细步骤');
    expect(recipeDetail.message).toContain('烹饪步骤');

    // 3. 用户开始烹饪
    const guide = await agent.chat('开始烹饪第2步');
    expect(guide.message).toContain('热锅冷油');

    // 4. 用户询问问题
    const answer = await agent.chat('这个步骤怎么操作？');
    expect(answer.message).toContain('解释');
  });
});
```

---

## 9. 部署方案

### 9.1 Docker部署

```dockerfile
# Dockerfile
FROM node:18-alpine AS base

# 安装ffmpeg（语音处理需要）
RUN apk add --no-cache ffmpeg

FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT=3000
CMD ["node", "server.js"]
```

---

**文档版本**: v1.0  
**最后更新**: 2026-03-05
