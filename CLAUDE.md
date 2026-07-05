# AI Workbench - AI 智能工作台

## 项目定位

一个类 ChatGPT 的 AI 对话平台，支持工具调用、知识库、Agent 工作流。既是学习项目，也是跳槽作品。

## 技术栈

| 层 | 技术 | 说明 |
|---|------|------|
| 前端 | React 18 + TypeScript + Vite | SPA，流式渲染 |
| 后端 | NestJS + TypeScript | RESTful API |
| 数据库 | PostgreSQL | 用户、对话、消息、知识库 |
| 缓存 | Redis | 会话、限流、热点数据 |
| AI | OpenAI SDK / Anthropic SDK | Chat、Streaming、Function Calling |
| 部署 | Docker + Docker Compose + Nginx | 容器化部署 |

## 项目结构

```
D:\AI-learning/
├── client/                  # React 前端
│   ├── src/
│   │   ├── components/      # 通用组件
│   │   ├── pages/           # 页面
│   │   ├── hooks/           # 自定义 hooks
│   │   ├── services/        # API 调用层
│   │   ├── stores/          # 状态管理 (zustand)
│   │   └── types/           # 前端类型定义
│   └── ...
├── server/                  # NestJS 后端
│   ├── src/
│   │   ├── auth/            # 认证模块
│   │   ├── chat/            # 聊天模块
│   │   ├── knowledge/       # 知识库模块 (RAG)
│   │   ├── agent/           # Agent 模块
│   │   ├── mcp/             # MCP 模块
│   │   ├── common/          # 公共模块 (decorators, guards, filters)
│   │   └── prisma/          # Prisma ORM 模块
│   └── ...
├── docs/                    # 学习笔记、架构文档
├── docker-compose.yml
└── CLAUDE.md
```

## 分阶段开发计划

### 第一阶段：AI Chat 基础（第 1-2 月）

**目标：** 跑通全栈流程，实现基本 AI 对话

- [ ] 1.1 项目初始化：NestJS + React + Docker 开发环境
- [ ] 1.2 数据库设计：User、Chat、Message 表（Prisma）
- [ ] 1.3 用户注册/登录（JWT + bcrypt）
- [ ] 1.4 对接 LLM API（OpenAI 或 Claude）
- [ ] 1.5 实现 Streaming 响应（SSE）
- [ ] 1.6 React 聊天界面（对话列表 + 聊天窗口 + 流式渲染）
- [ ] 1.7 对话历史 CRUD

**学到的技能：**
- NestJS 模块化开发、依赖注入
- Prisma ORM 数据建模
- JWT 认证流程
- SSE 流式传输
- React 复杂交互状态管理

### 第二阶段：AI 能力深化（第 3-4 月）

**目标：** 让 AI 能调用工具、返回结构化数据、基于知识库回答

- [ ] 2.1 Redis 集成（会话缓存、API 限流）
- [ ] 2.2 Function Calling 实现（AI 调用工具：搜索、计算器、天气等）
- [ ] 2.3 Structured Output（让 AI 按 JSON Schema 返回）
- [ ] 2.4 Prompt 模板系统（系统提示词管理 + 变量替换）
- [ ] 2.5 RAG 知识库（文件上传 → 文本分块 → Embedding → 向量检索）
- [ ] 2.6 知识库 Q&A 对话

**学到的技能：**
- Redis 常用数据结构和应用场景
- Function Calling 原理（tool 定义 → AI 决策 → 执行 → 回传）
- Embedding 和向量检索基础
- Prompt Engineering 实践

### 第三阶段：Agent + MCP（第 5 月）

**目标：** 构建 Agent 系统和 MCP 工具生态

- [ ] 3.1 MCP Server 开发（自建简单工具服务器）
- [ ] 3.2 MCP Client 集成到平台
- [ ] 3.3 Agent 工作流（ReAct 模式：思考 → 行动 → 观察 → 循环）
- [ ] 3.4 多工具编排（一次对话调用多个工具完成复杂任务）
- [ ] 3.5 Docker Compose 一键部署
- [ ] 3.6 Nginx 反向代理 + SSL

**学到的技能：**
- MCP 协议理解（Tool、Resource、Prompt）
- Agent 设计模式（ReAct、Plan-Execute）
- Docker 多服务编排
- Nginx 基础配置

### 第四阶段：打磨（第 6 月）

**目标：** 项目收尾 + 面试准备

- [ ] 4.1 前端 UI 打磨、移动端适配
- [ ] 4.2 错误处理完善、日志系统
- [ ] 4.3 项目 README + 架构图
- [ ] 4.4 性能优化（React 渲染、数据库查询、缓存策略）
- [ ] 4.5 简历中项目描述打磨

---

## 编码规范

### 通用
- 全部使用 TypeScript，禁止 `any`（除非有充分理由并注释说明）
- 命名：文件名 kebab-case，变量/函数 camelCase，类型/接口 PascalCase
- 每个函数/类/模块写清楚 JSDoc 注释

### 后端（NestJS）
- 模块化：每个功能领域一个 module
- DTO 做输入校验（class-validator）
- Service 层写业务逻辑，Controller 只做路由
- 数据库操作通过 Prisma Service 统一管理

### 前端（React）
- 每个页面/组件一个文件夹，包含 `index.tsx` + `style.module.css`
- API 调用统一放在 `services/` 层，组件不直接调 fetch
- 状态管理用 zustand，避免 prop drilling
- 流式响应处理单独封装 hook

### Git 提交
- 使用语义化 commit：`feat:` / `fix:` / `refactor:` / `docs:` / `chore:`
- 每完成一个小任务提交一次

---

## Claude 的角色（导师模式）

Claude 在这个项目中扮演**导师**，不是代劳者。默认行为：

- ✅ 回答"怎么做"、"为什么"、"最佳实践是什么"
- ✅ 设计建议、架构讨论、技术选型分析
- ✅ 给下一步任务拆分（像上面的 checkbox）
- ✅ Code Review（当用户要求时）
- ✅ 报错排查思路引导
- ❌ 不主动帮写完整代码
- ❌ 不直接给出答案而不解释原理

**特殊指令：** 当用户说"帮我写"/"帮我实现"/"帮我校"时，才进入协助模式。

---

## 环境准备

> 以下由 Claude 给出指导，用户自己执行

1. **Node.js** ≥ 18
2. **Docker Desktop**（Windows）
3. **PostgreSQL** — 通过 Docker 运行
4. **Redis** — 通过 Docker 运行
5. **OpenAI API Key** 或 **Anthropic API Key**
6. **VS Code** 推荐插件：Prisma、ES7+ React、NestJS snippets、Thunder Client
