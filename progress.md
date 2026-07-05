# 开发进度记录

> 最后更新：2026-07-05

## 环境准备

| 工具 | 版本 | 状态 |
|------|------|------|
| Node.js | v24.18.0 | ✅ |
| npm | 11.16.0 | ✅ |
| Git | 2.37.1 | ✅ |
| Docker Desktop | 29.6.1 | ✅ |
| WSL | 已更新 | ✅ |
| VS Code | - | ✅ |
| SSH Key (GitHub) | ED25519 | ✅ |

---

## 第一阶段：AI Chat 基础（第 1-2 月）

### 1.1 项目初始化：NestJS + React + Docker 开发环境

**状态：🟢 已完成**

- [x] 创建 NestJS 后端项目（`server/`）
- [x] 创建 React 前端项目（`client/`）
- [x] Git 仓库初始化 + 推送到 GitHub
- [x] 编写 `docker-compose.yml`（PostgreSQL + Redis）
- [x] Docker 容器启动成功
- [x] Prettier + ESLint 格式化配置

### 1.2 数据库设计：User、Chat、Message 表

**状态：🟡 进行中**

- [x] 安装 Prisma（`prisma` + `@prisma/client`）
- [x] `prisma init` 生成 schema 文件
- [x] 配置 `DATABASE_URL` 连接到 Docker PostgreSQL
- [ ] 设计 User 模型
- [ ] 设计 Chat 模型
- [ ] 设计 Message 模型
- [ ] 生成迁移 + 同步到数据库

---

## 下次继续

下次从这里开始：

> 在 `server/prisma/schema.prisma` 中继续编写表模型。
> 已写完 User 模型，接下来写 Chat 和 Message。

**唤醒提示（给 Claude）：**
```
我正在继续 AI-learning 项目的开发。上次我们完成了 1.1 项目初始化，1.2 进行到一半——Prisma 已安装配置好，User 模型刚写完。

请先运行 git pull 确认代码是最新的，然后帮我看一下当前 schema.prisma 的状态，接着从 Chat 模型开始继续。

项目根目录：D:\AI-learning
```

---

## 遇到的问题 & 解决方案

| 日期 | 问题 | 解决 |
|------|------|------|
| 07-05 | `git push` 报 permission denied (publickey) | 生成 SSH key 添加到 GitHub |
| 07-05 | `git add` 失败——`server/` 下有独立 `.git` | `rm -rf server/.git` 删掉子仓库 |
| 07-05 | `docker-compose.yml` YAML 解析失败 | 缩进混用 tab/空格，统一用空格 |
| 07-05 | Docker Desktop 报 WSL 版本太旧 | `wsl --update` 升级内核 |
| 07-05 | Prisma 文件没有语法高亮 | 安装 VS Code 插件 "Prisma" |
| 07-05 | 保存时不自动格式化 | 安装 Prettier 插件 + 设置 `formatOnSave` |
