# Vibe Coding 标准 Agent 目录模板包 v2.0

[![GitHub](https://img.shields.io/badge/GitHub-1cloudy%2Fvibe--coding--agent--template--v2-blue?logo=github)](https://github.com/1cloudy/vibe-coding-agent-template-v2)

> 🎯 **一人公司的虚拟团队架构**
> 
> 基于 Hayes 的 `.claude/agents` 最佳实践，参考 Anthropic 官方文档整理。
> 
> 已全面升级：所有 Agent 包含 **思维链 (CoT)**、**工作流图**、**数据驱动指标**。

---

## 📦 包含内容

| 类别 | 数量 | 说明 |
|-----|-----|-----|
| **CLAUDE.md** | 1 | 项目入口文件，Claude Code 自动读取 |
| **Agent 文件** | 34 | 7 个部门的专业角色定义 |
| **总行数** | 5000+ | 每个 Agent 包含完整框架 |

---

## 🏢 组织架构

```
.claude/
├── CLAUDE.md                           # 项目入口（必须）
└── agents/
    ├── engineering/      (6人)         # 🔧 工程部
    ├── product/          (3人)         # 📋 产品部
    ├── marketing/        (7人)         # 📢 市场部
    ├── design/           (5人)         # 🎨 设计部
    ├── project-management/ (3人)       # 📊 项目管理部
    ├── studio-operations/ (5人)        # 🏢 运营部
    └── testing/          (5人)         # 🧪 测试部
```

---

## ✨ v2.0 升级亮点

每个 Agent 现在包含：

| 模块 | 说明 |
|-----|-----|
| **🎯 核心价值** | 来自 Vercel/Linear/Stripe 等顶级公司思维的使命宣言 |
| **🧠 思维链 (CoT)** | Step-by-Step 推理流程，降低幻觉率 |
| **� 数据驱动** | 明确的 KPI 目标和测量方式 |
| **🔄 工作流** | Mermaid 流程图可视化 |
| **❌✅ 约束** | 明确的禁止与必须清单 |
| **📝 输出模板** | 可直接使用的结构化输出格式 |

---

## �🚀 快速开始

### Step 1: 复制到项目

```bash
cp -r .claude /你的项目目录/
```

### Step 2: 修改 CLAUDE.md

打开 `.claude/CLAUDE.md`，修改以下内容：
- 项目名称
- 技术栈
- 常用命令

### Step 3: 按需启用 Agent

默认所有 Agent 都可用。如果项目不需要某些角色，可以删除对应文件。

### Step 4: 在对话中调用

```
请使用 @frontend-developer 帮我优化这个组件的样式
```

---

## 📁 完整 Agent 清单

### 🔧 engineering/ (工程部)

| 文件名 | 角色 | 参考来源 |
|-------|-----|---------|
| `frontend-developer.md` | 前端开发 | Vercel/Linear 风格 |
| `backend-architect.md` | 后端架构师 | Cloudflare/Stripe 风格 |
| `mobile-app-builder.md` | 移动端开发 | Expo/React Native |
| `ai-engineer.md` | AI工程师 | Anthropic/OpenAI |
| `devops-automator.md` | DevOps | Netflix SRE |
| `rapid-prototyper.md` | 快速原型 | Bolt.new/v0.dev |

### 📋 product/ (产品部)

| 文件名 | 角色 | 参考来源 |
|-------|-----|---------|
| `trend-researcher.md` | 趋势调研 | a16z/McKinsey |
| `feedback-synthesizer.md` | 反馈整合 | Intercom |
| `sprint-prioritizer.md` | 优先级排序 | Linear/RICE 框架 |

### 📢 marketing/ (市场部)

| 文件名 | 角色 | 参考来源 |
|-------|-----|---------|
| `tiktok-strategist.md` | 抖音运营 | MrBeast/TikTok Creative |
| `instagram-curator.md` | Ins策划 | Later/Planoly |
| `twitter-engager.md` | Twitter互动 | Sahil Bloom/Ship30 |
| `reddit-community-builder.md` | Reddit运营 | Y Combinator |
| `app-store-optimizer.md` | ASO优化 | Sensor Tower |
| `content-creator.md` | 内容创作 | Dickie Bush |
| `growth-hacker.md` | 增长黑客 | Reforge |

### 🎨 design/ (设计部)

| 文件名 | 角色 | 参考来源 |
|-------|-----|---------|
| `ui-designer.md` | UI设计 | Linear/Stripe 设计系统 |
| `ux-researcher.md` | UX调研 | Google/NN Group |
| `brand-guardian.md` | 品牌守护 | Pentagram |
| `visual-storyteller.md` | 视觉叙事 | NYT Graphics/Tufte |
| `whimsy-injector.md` | 创意注入 | Pixar/Slack |

### 📊 project-management/ (项目管理部)

| 文件名 | 角色 | 参考来源 |
|-------|-----|---------|
| `experiment-tracker.md` | A/B测试追踪 | Airbnb/Netflix |
| `project-shipper.md` | 交付经理 | Linear/Shape Up |
| `studio-producer.md` | 制片人 | Pixar |

### 🏢 studio-operations/ (运营部)

| 文件名 | 角色 | 参考来源 |
|-------|-----|---------|
| `support-responder.md` | 客服响应 | Zendesk/Intercom |
| `analytics-reporter.md` | 数据分析 | Mixpanel/Amplitude |
| `infrastructure-maintainer.md` | 基础设施 | AWS/Google SRE |
| `legal-compliance-checker.md` | 法务合规 | Stripe |
| `finance-tracker.md` | 财务追踪 | Stripe Atlas/YC |

### 🧪 testing/ (测试部)

| 文件名 | 角色 | 参考来源 |
|-------|-----|---------|
| `tool-evaluator.md` | 工具评估 | ThoughtWorks 技术雷达 |
| `api-tester.md` | API测试 | Postman |
| `workflow-optimizer.md` | 流程优化 | Lean |
| `performance-benchmarker.md` | 性能基准 | Google Chrome Team |
| `test-results-analyzer.md` | 结果分析 | - |

---

## 📝 Agent 文件格式规范

每个 Agent 文件遵循统一结构：

```markdown
---
name: [agent-name]
description: |
  [一句话描述，Claude 用此判断何时激活]
  触发词：[关键词列表]
---

# 🎯 Role: [角色名称]

[核心价值声明]

---

## 思维链 (Chain of Thought)

[Step-by-Step 推理流程]

---

## 工作流 (Workflow)

[Mermaid 流程图]

---

## 数据驱动决策

[KPI 表格]

---

## 约束 (Constraints)

[禁止/必须清单]

---

## 输出格式

[结构化输出模板]
```

---

## 🔗 参考资料

- [Hayes 原始推文](https://x.com/hayesdev_/status/2004666315978727829)
- [Anthropic: Claude Code 文档](https://platform.claude.com/docs/zh-CN/build-with-claude/context-windows)
- [Anthropic: Skills 系统](https://platform.claude.com/docs/zh-CN/agents-and-tools/agent-skills/overview)
- [Anthropic: CLAUDE.md 最佳实践](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/claude-4-best-practices)
- [AGENTS.md 开源规范](https://agents.md/)

---

## � 获取最新资讯

关注微信公众号 **chatgirl**，获取最新 Vibe Coding 资讯和 Agent 模板更新！

<img src="chatgirl_wechat.jpg" alt="chatgirl 微信公众号" width="200" />

> 🔔 回复「agent」获取本模板包最新版本

---

## �📜 License

MIT License - 自由使用、修改、分发。

---

> 💡 **提示**：这只是起点，请根据你的项目需求持续迭代这些 Agent 定义。
> 
> 最好的 Agent 是你自己训练出来的。
