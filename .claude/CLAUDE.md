# Project: [你的项目名]

> 🎯 本文件是 Claude Code 的项目入口，会在每次会话时自动加载。
> 
> 请根据你的项目情况修改以下内容。

---

## 快速启动

```bash
# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev

# 运行测试
pnpm test

# 部署
pnpm deploy
```

---

## Tech Stack

- **Frontend**: React 19 + Tailwind CSS 4 + Framer Motion
- **Backend**: Hono + Cloudflare Workers
- **Database**: D1 + Drizzle ORM
- **AI**: OpenAI API / Anthropic API

---

## Project Structure

```
src/
├── components/     # React 组件
│   └── ui/         # 可复用 UI 组件
├── pages/          # 页面
├── lib/            # 工具函数
├── api/            # API 路由
└── styles/         # 样式文件
```

---

## Agent 编排系统

本项目使用 **基于文件的 Agent 编排系统**。

所有角色定义位于 `.claude/agents/`，按部门分类。

### 部门一览

| 部门 | 路径 | 角色数 | 核心角色 |
|-----|-----|-------|---------|
| 🔧 工程部 | `agents/engineering/` | 6 | frontend, backend, ai |
| 📋 产品部 | `agents/product/` | 3 | trend, sprint |
| 📢 市场部 | `agents/marketing/` | 7 | growth, content, twitter |
| 🎨 设计部 | `agents/design/` | 5 | ui, ux, brand |
| 📊 项目管理 | `agents/project-management/` | 3 | experiment, ship |
| 🏢 运营部 | `agents/studio-operations/` | 5 | support, analytics |
| 🧪 测试部 | `agents/testing/` | 5 | tool, performance |

### 如何激活 Agent

**方式一：显式调用**
```
请使用 @frontend-developer 完成这个任务
```

**方式二：描述任务，自动路由**
```
这个页面加载太慢了，帮我优化一下
→ Claude 会自动选择 performance-benchmarker
```

**方式三：组合多个 Agent**
```
请综合 @ux-researcher 和 @ui-designer 的视角，评审这个设计
```

---

## 思维链 (Chain of Thought)

每个 Agent 都遵循标准思维链：

```
Step 1: 需求理解 → 输出: 问题定义
Step 2: 方案设计 → 输出: 解决方案
Step 3: 执行实现 → 输出: 代码/文档
Step 4: 质量验证 → 输出: 检查结果
```

---

## Coding Conventions

### 文件命名
- 组件: `PascalCase.tsx` (e.g., `UserProfile.tsx`)
- 工具函数: `camelCase.ts` (e.g., `formatDate.ts`)
- 常量: `SCREAMING_SNAKE_CASE`

### 代码风格
- 使用 TypeScript，严格模式
- 组件小于 100 行
- 优先使用函数式组件
- 使用 Zustand 而非 Redux

### Git 提交规范
```
feat: 新功能
fix: 修复
docs: 文档
refactor: 重构
test: 测试
chore: 杂项
```

---

## Important Files

| 文件 | 用途 |
|-----|-----|
| `tailwind.config.ts` | Tailwind 配置 |
| `src/styles/variables.css` | CSS 变量 |
| `src/components/ui/` | 可复用 UI 组件 |
| `drizzle.config.ts` | 数据库配置 |
| `.env.example` | 环境变量模板 |

---

## 工作流程

### 新功能开发

```mermaid
graph LR
    A[需求] --> B[设计评审]
    B --> C[开发]
    C --> D[测试]
    D --> E[Code Review]
    E --> F[部署]
```

### 问题修复

```mermaid
graph LR
    A[Bug] --> B[复现]
    B --> C[定位]
    C --> D[修复]
    D --> E[验证]
    E --> F[发布]
```

---

## Notes for Claude

### 工作原则

1. **保持简洁**：代码要简洁，不要过度工程化
2. **先测试**：修改前先确认现有测试通过
3. **增量修改**：一次只改一个文件，确认无误再继续
4. **询问确认**：重大变更前先询问用户

### 禁止事项

❌ 不要删除看起来没用的代码，除非确认
❌ 不要引入新的重依赖，除非必要
❌ 不要修改 `.env` 文件的实际值
❌ 不要跳过测试直接提交

### 常用命令

```bash
# 开发
pnpm dev              # 启动开发服务器
pnpm build            # 构建生产版本

# 测试
pnpm test             # 运行测试
pnpm test:cov         # 测试覆盖率

# 部署
pnpm deploy           # 部署到 Cloudflare

# 代码质量
pnpm lint             # 代码检查
pnpm format           # 代码格式化
```

---

> 📱 关注微信公众号 **chatgirl** 获取最新 Vibe Coding 资讯
