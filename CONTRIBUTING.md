# 贡献指南

感谢你考虑为Agent Projects做出贡献！🎉

## 📋 目录

- [行为准则](#行为准则)
- [如何贡献](#如何贡献)
- [开发流程](#开发流程)
- [代码规范](#代码规范)
- [提交规范](#提交规范)
- [Pull Request流程](#pull-request流程)

---

## 行为准则

本项目采用贡献者公约作为行为准则。参与此项目即表示你同意遵守其条款。请阅读 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) 了解详情。

---

## 如何贡献

### 报告Bug

如果你发现了bug，请创建一个Issue并包含：

1. **描述**: 清晰简洁地描述bug
2. **复现步骤**: 如何复现这个问题
3. **期望行为**: 你期望发生什么
4. **实际行为**: 实际发生了什么
5. **截图**: 如果适用，添加截图
6. **环境**: OS、Node版本、浏览器等

### 建议新功能

如果你有新功能的想法，请创建一个Issue并包含：

1. **功能描述**: 清晰简洁地描述功能
2. **使用场景**: 这个功能解决什么问题
3. **示例**: 提供使用示例

### 提交代码

1. Fork本仓库
2. 创建特性分支
3. 进行更改
4. 提交Pull Request

---

## 开发流程

### 1. 设置开发环境

```bash
# 克隆你的fork
git clone https://github.com/your-username/agent-projects.git
cd agent-projects

# 添加上游仓库
git remote add upstream https://github.com/DaimaRuge/agent-projects.git

# 安装依赖
npm run install:all

# 创建配置文件
cp .env.example .env.local
```

### 2. 创建分支

```bash
# 更新main分支
git checkout main
git pull upstream main

# 创建特性分支
git checkout -b feature/your-feature-name
```

### 3. 进行开发

```bash
# 启动开发服务器
cd smart-home-agent  # 或其他agent
npm run dev

# 运行测试
npm run test

# 代码检查
npm run lint
```

### 4. 提交更改

```bash
git add .
git commit -m "feat: add amazing feature"
```

### 5. 推送并创建PR

```bash
git push origin feature/your-feature-name
```

然后在GitHub上创建Pull Request。

---

## 代码规范

### TypeScript

- 使用TypeScript 5.3+
- 启用strict模式
- 所有公共API都需要类型注解
- 避免使用`any`，使用`unknown`并做类型守卫

```typescript
// ✅ Good
interface Device {
  id: string;
  name: string;
  type: DeviceType;
}

function getDevice(id: string): Promise<Device> {
  // ...
}

// ❌ Bad
function getDevice(id: any): any {
  // ...
}
```

### 命名规范

```typescript
// 接口: PascalCase
interface UserProfile {}

// 类: PascalCase
class SmartHomeAgent {}

// 函数: camelCase
function getDeviceInfo() {}

// 常量: UPPER_SNAKE_CASE
const MAX_RETRY_COUNT = 3;

// 文件: kebab-case
// device-manager.ts
```

### 注释规范

```typescript
/**
 * 获取设备信息
 * @param deviceId 设备ID
 * @returns 设备信息
 * @throws DeviceNotFoundError 如果设备不存在
 */
async function getDevice(deviceId: string): Promise<Device> {
  // 实现...
}
```

### 代码格式化

我们使用Prettier进行代码格式化：

```bash
# 格式化代码
npm run format

# 检查格式
npm run format:check
```

### ESLint规则

```bash
# 运行ESLint
npm run lint

# 自动修复
npm run lint:fix
```

---

## 提交规范

我们遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

### 格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type

- `feat`: 新功能
- `fix`: Bug修复
- `docs`: 文档更新
- `style`: 代码格式（不影响代码运行的变动）
- `refactor`: 重构（既不是新功能也不是bug修复）
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建过程或辅助工具的变动
- `ci`: CI配置文件和脚本的变动

### 示例

```bash
# 新功能
git commit -m "feat(smarthome): add device discovery feature"

# Bug修复
git commit -m "fix(chefmaster): fix recipe search pagination"

# 文档
git commit -m "docs(readme): update installation instructions"

# 重构
git commit -m "refactor(lifecompass): extract calendar service"
```

---

## Pull Request流程

### PR标题

PR标题应遵循与提交消息相同的格式：

```
feat(smarthome): add device control API
```

### PR描述

```markdown
## 描述
简要描述这个PR做了什么

## 改动类型
- [ ] Bug修复
- [ ] 新功能
- [ ] 重构
- [ ] 文档更新
- [ ] 其他

## 如何测试
1. 启动开发服务器
2. 访问 http://localhost:3001
3. 测试设备控制功能

## 检查清单
- [ ] 代码遵循项目规范
- [ ] 已添加测试
- [ ] 所有测试通过
- [ ] 已更新文档
- [ ] 无ESLint错误

## 相关Issue
Closes #123
```

### 代码审查

所有PR都需要至少一位维护者的审查。审查者会检查：

1. 代码质量
2. 测试覆盖率
3. 文档完整性
4. 性能影响
5. 安全性

### 合并要求

- ✅ 所有CI检查通过
- ✅ 至少一位审查者批准
- ✅ 没有合并冲突
- ✅ 遵循代码规范

---

## 测试规范

### 单元测试

```typescript
// device.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { DeviceManager } from './device-manager';

describe('DeviceManager', () => {
  let manager: DeviceManager;

  beforeEach(() => {
    manager = new DeviceManager();
  });

  it('should discover devices', async () => {
    const devices = await manager.discoverDevices();
    expect(devices).toBeInstanceOf(Array);
  });

  it('should throw error for invalid device', async () => {
    await expect(manager.getDevice('invalid')).rejects.toThrow();
  });
});
```

### 集成测试

```typescript
// api.test.ts
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import app from './app';

describe('Device API', () => {
  it('GET /api/devices should return devices', async () => {
    const response = await request(app)
      .get('/api/devices')
      .set('Authorization', `Bearer ${token}`);

    expect(response.status).toBe(200);
    expect(response.body.success).toBe(true);
  });
});
```

### 运行测试

```bash
# 运行所有测试
npm run test

# 运行特定文件
npm run test device.test.ts

# 生成覆盖率报告
npm run test:coverage
```

---

## 文档规范

### 代码注释

```typescript
/**
 * SmartHome Agent核心类
 * 
 * @example
 * ```typescript
 * const agent = new SmartHomeAgent(config);
 * const response = await agent.chat('打开客厅灯');
 * ```
 */
export class SmartHomeAgent {
  // ...
}
```

### README

每个Agent都应该有清晰的README：

- 项目简介
- 快速开始
- 功能列表
- API文档链接
- 配置说明
- 贡献指南

---

## 获取帮助

- 💬 [Discord社区](https://discord.gg/clawd)
- 📧 Email: daimaruge@example.com
- 🐛 [GitHub Issues](https://github.com/DaimaRuge/agent-projects/issues)

---

再次感谢你的贡献！🙏
