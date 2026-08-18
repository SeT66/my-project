# Cursor 使用说明

> 本文档介绍 Cursor AI 代码编辑器的安装、核心功能、进阶配置与最佳实践。  
> 官方文档：https://docs.cursor.com  
> 最后更新：2026 年 8 月

---

## 目录

1. [什么是 Cursor](#1-什么是-cursor)
2. [安装与初始配置](#2-安装与初始配置)
3. [核心功能概览](#3-核心功能概览)
4. [交互模式详解](#4-交互模式详解)
5. [上下文引用（@ 符号）](#5-上下文引用-符号)
6. [Rules 规则系统](#6-rules-规则系统)
7. [Skills 技能](#7-skills-技能)
8. [MCP 外部工具集成](#8-mcp-外部工具集成)
9. [Cloud Agents 云端代理](#9-cloud-agents-云端代理)
10. [模型选择与定价](#10-模型选择与定价)
11. [快捷键速查](#11-快捷键速查)
12. [最佳实践](#12-最佳实践)
13. [常见问题](#13-常见问题)

---

## 1. 什么是 Cursor

Cursor 是由 Anysphere 开发的 **AI 原生代码编辑器**，基于 Visual Studio Code 深度定制。它在保留 VS Code 熟悉界面的同时，内置了强大的 AI 编程助手能力，可以帮助你：

- **理解代码库**：快速梳理项目结构、追踪调用链、定位关键模块
- **规划与实现功能**：从需求分析到多文件代码修改
- **排查与修复 Bug**：复现问题、定位根因、验证修复
- **审查变更**：检查 diff、运行测试、在合并前发现问题
- **连接工作流**：与 GitHub、GitLab、Slack、Linear 等工具集成

### 四大核心交互界面

| 功能 | 快捷键（macOS） | 快捷键（Windows/Linux） | 适用场景 |
|------|----------------|------------------------|----------|
| **Tab 自动补全** | `Tab` | `Tab` | 行内代码预测与补全 |
| **Inline Edit 行内编辑** | `Cmd + K` | `Ctrl + K` | 对选中代码做精准修改 |
| **Chat / Ask 对话** | `Cmd + L` | `Ctrl + L` | 问答、探索代码库 |
| **Agent 代理** | `Cmd + I` | `Ctrl + I` | 多文件自主任务执行 |

---

## 2. 安装与初始配置

### 2.1 下载安装

1. 访问 [cursor.com](https://cursor.com) 下载对应平台的安装包
2. 支持 macOS、Windows、Linux
3. 安装后启动，使用邮箱或 GitHub 账号注册/登录

### 2.2 从 VS Code 迁移

首次启动时，Cursor 会提示是否导入 VS Code 配置，建议选择 **是**，可一键迁移：

- 扩展（Extensions）
- 主题（Themes）
- 快捷键（Keybindings）
- 用户设置（Settings）

### 2.3 打开项目

1. 使用 `File → Open Folder` 打开项目目录
2. Cursor 会在后台自动 **索引代码库**（Codebase Indexing）
3. 索引完成后，AI 可以更准确地理解整个项目上下文

### 2.4 基础设置建议

在 `Settings → Cursor` 中可配置：

- **默认 AI 模型**：根据任务类型选择（见第 10 节）
- **隐私模式**：控制代码是否用于模型训练
- **自动保存与索引**：确保 AI 始终基于最新代码工作

---

## 3. 核心功能概览

### 3.1 Tab 自动补全

Tab 是 Cursor 最基础也最高频的功能，在你输入代码时实时预测下一行或多行代码。

**使用方式：**

- 正常输入代码，灰色预览即为 AI 建议
- 按 `Tab` 接受完整建议
- 按 `Esc` 拒绝建议
- 可连续按 `Tab` 接受多步预测

**适用场景：**

- 编写重复性代码（样板代码、测试用例）
- 根据上下文补全函数体
- 快速完成 import 语句

**技巧：**

- 写好函数签名和注释，Tab 补全质量会显著提升
- 保持文件上下文连贯，AI 能更好理解你的意图

---

### 3.2 Inline Edit（行内编辑）

对选中的代码块进行精准、局部的 AI 修改。

**使用方式：**

1. 选中目标代码（或将光标放在目标位置）
2. 按 `Cmd + K`（macOS）或 `Ctrl + K`（Windows/Linux）
3. 在弹出框中输入修改指令，例如：
   - "将这个函数改为 async/await 风格"
   - "添加错误处理和日志"
   - "把这段代码重构为更简洁的形式"
4. 预览 diff，确认后接受或拒绝

**适用场景：**

- 单文件、小范围的精准修改
- 重构某个函数或类
- 添加类型注解、注释、单元测试

---

### 3.3 Chat / Ask（对话）

在侧边栏与 AI 进行对话，探索代码库、提问、获取解释。

**使用方式：**

1. 按 `Cmd + L` 打开 Chat 面板
2. 输入问题或指令
3. 使用 `@` 引用文件、文件夹、文档等上下文（见第 5 节）

**适用场景：**

- "这个项目的认证流程是怎么实现的？"
- "解释一下 `UserService` 的作用"
- "这段代码有什么潜在问题？"
- 在动手改代码之前先理解和规划

**Ask 模式（只读）：**

Ask 模式不会修改任何文件，适合纯探索和学习。在 Agent 面板中可切换到 Ask 模式。

---

### 3.4 Agent（代理）

Agent 是 Cursor 最强大的功能，可以自主执行多步骤、跨文件的任务。

**使用方式：**

1. 按 `Cmd + I` 打开 Agent 面板
2. 描述你的任务，例如：
   - "为用户模块添加邮箱验证功能，包括 API、数据库迁移和前端表单"
   - "修复登录页面的 500 错误"
3. Agent 会自动：
   - 搜索相关文件
   - 阅读和理解代码
   - 制定计划并执行修改
   - 运行终端命令（如测试、构建）
   - 报告结果

**Agent 可用工具：**

- 读写文件
- 搜索代码库
- 执行终端命令
- 浏览网页（用于查阅文档）
- 调用 MCP 集成的外部服务

---

## 4. 交互模式详解

Cursor Agent 提供多种模式，适用于不同场景：

### 4.1 Agent 模式（默认）

- **可读写文件**，可执行命令
- 适合实现功能、修复 Bug、重构代码
- 会自主规划和执行多步骤任务

### 4.2 Ask 模式

- **只读**，不会修改任何文件
- 适合代码探索、架构理解、方案讨论
- 回答"这段代码做什么？""哪里可能有问题？"

### 4.3 Plan 模式（计划模式）

- 先制定详细计划，**等你确认后再执行**
- 适合大型、复杂、有风险的改动
- 避免 AI 直接动手造成意外修改

**推荐使用流程：**

```
复杂任务 → Plan 模式审阅计划 → 确认后切换到 Agent 模式执行
```

### 4.4 Debug 模式（调试模式）

- 系统化排查 Bug
- 提出假设、收集证据、逐步缩小范围
- 适合难以定位的间歇性错误

### 4.5 Subagents（子代理）

对于复杂任务，Agent 可以启动专门的子代理并行处理：

- **explore**：快速探索代码库
- **generalPurpose**：通用多步骤任务
- **computerUse**：GUI 应用手动测试
- 自定义子代理：在 `.cursor/agents/` 目录下配置

---

## 5. 上下文引用（@ 符号）

在 Chat 或 Agent 输入框中输入 `@`，可以精确引用上下文，避免手动粘贴大段代码。

### 常用 @ 引用类型

| 引用 | 说明 | 示例 |
|------|------|------|
| `@file` | 引用特定文件 | `@src/auth/login.ts` |
| `@folder` | 引用整个文件夹 | `@src/components/` |
| `@code` | 引用代码片段 | 选中代码后自动引用 |
| `@docs` | 引用文档 | 项目文档或外部库文档 |
| `@web` | 搜索网络信息 | 查阅最新 API 文档 |
| `@git` | 引用 Git 变更 | 当前 diff、某次 commit |
| `@terminal` | 引用终端输出 | 将错误日志提供给 AI |
| `@rules` | 引用项目规则 | 查看当前生效的 Rules |

### 使用技巧

- **精准引用**比粘贴全文更高效，节省上下文窗口
- 大任务拆分时，每次只 `@` 相关文件
- 报错时 `@terminal` 把错误信息直接给 AI

---

## 6. Rules 规则系统

Rules 让你把项目规范、编码风格、业务约束**一次性写好**，AI 在每次对话中自动遵守。

### 6.1 规则存放位置

```
项目级：.cursor/rules/*.md
用户级：Cursor Settings → Rules
```

### 6.2 规则文件示例

在 `.cursor/rules/general.md` 中：

```markdown
# 项目通用规则

- 使用 TypeScript，启用 strict 模式
- 函数命名使用 camelCase，组件使用 PascalCase
- 所有 API 路由必须有输入验证
- 错误信息使用中文
- 不要修改与当前任务无关的文件
- 提交前必须运行 `npm test`
```

### 6.3 规则类型

| 类型 | 作用范围 | 说明 |
|------|----------|------|
| **Always** | 每次对话 | 始终生效的核心规范 |
| **Auto Attached** | 匹配文件时 | 按 glob 模式自动附加 |
| **Agent Requested** | AI 按需读取 | AI 判断是否需要 |
| **Manual** | 手动 @rules 引用 | 特定场景使用 |

### 6.4 编写好规则的建议

- 具体、可执行，避免模糊描述
- 按职责拆分多个规则文件，不要写成一个巨大文件
- 定期审查，删除过时或冲突的规则
- 团队项目将 `.cursor/rules/` 纳入版本控制

---

## 7. Skills 技能

Skills 是可复用的**工作流模板**，适合重复性、标准化的任务流程。

### 7.1 存放位置

```
项目级：.cursor/skills/<skill-name>/SKILL.md
用户级：~/.cursor/skills/<skill-name>/SKILL.md
```

### 7.2 Skill 文件结构

```markdown
---
name: deploy-staging
description: 将当前分支部署到 staging 环境
---

# Staging 部署流程

1. 运行 `npm run build`
2. 运行 `npm test` 确保测试通过
3. 执行 `npm run deploy:staging`
4. 验证 https://staging.example.com 可访问
5. 在 Slack #deploys 频道通知团队
```

### 7.3 Rules vs Skills

| | Rules | Skills |
|---|-------|--------|
| **目的** | 约束 AI 行为 | 指导 AI 执行特定流程 |
| **触发** | 自动生效 | AI 识别相关任务时调用 |
| **内容** | 编码规范、风格 | 步骤化工作流 |

---

## 8. MCP 外部工具集成

MCP（Model Context Protocol）让 Cursor 连接外部系统，扩展 AI 的能力边界。

### 8.1 什么是 MCP

MCP 是一种开放协议，允许 AI 代理调用外部工具和服务，例如：

- **GitHub**：查看 Issue、PR、CI 状态
- **数据库**：执行查询、检查 schema
- **Slack**：发送通知
- **Linear**：管理任务
- **浏览器**：自动化网页操作

### 8.2 配置 MCP 服务器

在 `Cursor Settings → MCP` 中添加服务器配置：

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "your-token"
      }
    }
  }
}
```

### 8.3 使用 MCP

配置完成后，Agent 会在需要时自动调用 MCP 工具。你也可以在对话中明确要求：

> "查看 GitHub 上 #42 号 Issue 的详情"
> "查询 users 表的前 10 条记录"

---

## 9. Cloud Agents 云端代理

Cloud Agents 让 AI 在**云端独立环境**中执行任务，无需本地机器保持运行。

### 9.1 主要能力

- 在隔离的云端 VM 中克隆仓库、修改代码、运行测试
- 自动创建 Git 分支并提交 Pull Request
- 支持自定义环境配置（`environment.json`）
- 可通过网页或 Slack 触发

### 9.2 使用场景

- 长时间运行的重构任务
- 修复 GitHub Issue（指派给 Cursor Agent）
- 在 CI 之外独立验证改动
- 团队异步协作：发起任务后继续其他工作

### 9.3 触发方式

1. **Cursor 桌面端**：在 Agent 面板选择 Cloud 模式
2. **GitHub**：在 Issue 或 PR 评论中 `@cursor` 指派任务
3. **Slack**：通过 Slack 集成发送任务
4. **网页**：在 [cursor.com/agents](https://cursor.com/agents) 管理任务

### 9.4 环境配置

在项目根目录创建环境配置，定义依赖安装、启动命令等：

```json
{
  "install": "npm install",
  "start": "npm run dev",
  "test": "npm test"
}
```

---

## 10. 模型选择与定价

### 10.1 可用模型（2026 年）

| 模型 | 默认上下文 | 最大上下文 | 特点 |
|------|-----------|-----------|------|
| Claude Opus 5 | 300k | 1M | 最强推理，适合复杂任务 |
| Claude Sonnet 5 | 200k | 1M | 平衡性能与速度 |
| Claude Fable 5 | 300k | 1M | 高效日常开发 |
| Composer 2.5 | 200k | - | Cursor 自研，速度极快 |
| GPT-5.6 Sol | 272k | 1M | 通用能力强 |
| Gemini 3.7 Flash | 200k | 1M | 快速响应 |
| Grok 4.6 | 256k | - | 适合特定场景 |

### 10.2 模型选择建议

| 任务类型 | 推荐模型 |
|----------|----------|
| 日常补全、小修改 | Composer 2.5 / Gemini Flash |
| 多文件功能开发 | Claude Sonnet 5 / GPT-5.6 Sol |
| 复杂架构设计、疑难 Bug | Claude Opus 5 |
| 快速问答、代码解释 | Claude Fable 5 / Composer 2.5 |

### 10.3 订阅计划

| 计划 | 说明 |
|------|------|
| **Hobby（免费）** | 有限的 Agent 请求和 Tab 补全 |
| **Pro** | 更多请求额度，优先访问新功能 |
| **Business** | 团队管理、共享 Rules、审计日志 |
| **Enterprise** | 私有部署、SSO、高级安全控制 |

详细定价请访问：https://cursor.com/pricing

---

## 11. 快捷键速查

### macOS

| 快捷键 | 功能 |
|--------|------|
| `Tab` | 接受 AI 补全建议 |
| `Cmd + K` | 行内编辑（Inline Edit） |
| `Cmd + L` | 打开 Chat 面板 |
| `Cmd + I` | 打开 Agent 面板 |
| `Cmd + Shift + L` | 将选中代码添加到 Chat |
| `Cmd + .` | 切换 Agent 模式 |
| `Cmd + Enter` | 接受 Agent 的所有更改 |
| `Cmd + Backspace` | 拒绝 Agent 的更改 |

### Windows / Linux

| 快捷键 | 功能 |
|--------|------|
| `Tab` | 接受 AI 补全建议 |
| `Ctrl + K` | 行内编辑（Inline Edit） |
| `Ctrl + L` | 打开 Chat 面板 |
| `Ctrl + I` | 打开 Agent 面板 |
| `Ctrl + Shift + L` | 将选中代码添加到 Chat |
| `Ctrl + .` | 切换 Agent 模式 |
| `Ctrl + Enter` | 接受 Agent 的所有更改 |
| `Ctrl + Backspace` | 拒绝 Agent 的更改 |

---

## 12. 最佳实践

### 12.1 写好 Prompt

**差的 Prompt：**
> "修复 bug"

**好的 Prompt：**
> "用户登录后跳转到空白页。错误日志显示 `TypeError: Cannot read property 'id' of undefined`，出现在 `src/pages/Dashboard.tsx` 第 42 行。请定位原因并修复，确保登录后正确跳转到用户仪表盘。"

要点：
- 描述**期望行为**和**实际行为**
- 提供**错误信息**和**相关文件**
- 说明**约束条件**（不要改哪些文件、必须跑哪些测试）

### 12.2 任务拆分

大任务拆成小步骤，每步验证：

```
❌ "重构整个后端架构"
✅ 第一步："将 UserService 从 class 改为函数式模块"
✅ 第二步："为 UserService 添加单元测试"
✅ 第三步："更新所有调用 UserService 的 API 路由"
```

### 12.3 始终审查 Diff

- Agent 修改代码后，**务必查看 diff**
- 不要盲目接受所有更改
- 对不理解的修改提问："为什么这样改？"

### 12.4 使用 Git 检查点

- 在让 Agent 做大改动前，先 `git commit` 或创建分支
- 出问题可以随时回滚
- 鼓励 Agent 按步骤提交，便于 review

### 12.5 保持上下文整洁

- 长对话会消耗上下文窗口，适时开新对话
- 用 `@file` 精准引用，避免粘贴无关代码
- 在 `.cursorignore` 中排除 `node_modules`、构建产物等

### 12.6 编码规范前置

- 把团队规范写入 `.cursor/rules/`
- 比每次对话重复说明更高效
- 规范要具体，例如"使用 Zod 做输入验证"而非"注意代码质量"

---

## 13. 常见问题

### Q1：Tab 补全不出现或很慢？

- 检查网络连接和 Cursor 账号登录状态
- 确认项目已完成代码库索引（右下角状态栏）
- 在 Settings 中检查 Tab 补全是否启用
- 免费计划有使用额度限制

### Q2：Agent 修改了不该改的文件？

- 在 Rules 中明确："只修改与当前任务相关的文件"
- 使用 Plan 模式先审阅计划
- 大改动前创建 Git 分支

### Q3：AI 不理解我的项目？

- 确保代码库索引完成
- 使用 `@folder` 或 `@file` 提供关键上下文
- 在 Rules 中补充项目架构说明
- 检查 `.cursorignore` 是否排除了重要目录

### Q4：如何保护代码隐私？

- 在 Settings → Privacy 中启用 **Privacy Mode**
- Privacy Mode 下代码不会用于模型训练
- Enterprise 计划支持完全私有部署

### Q5：Agent 执行命令失败？

- 检查终端环境（Node 版本、依赖是否安装）
- 在 `environment.json` 中配置正确的 install/start 命令
- 将错误日志通过 `@terminal` 提供给 Agent

### Q6：如何在团队中统一 AI 规范？

- 将 `.cursor/rules/` 纳入 Git 版本控制
- 使用 Business/Enterprise 计划管理团队 Rules
- 定期同步和审查规则，避免冲突

---

## 附录：学习资源

| 资源 | 链接 |
|------|------|
| 官方文档 | https://docs.cursor.com |
| 下载页面 | https://cursor.com/download |
| 定价说明 | https://cursor.com/pricing |
| 更新日志 | https://cursor.com/changelog |
| 社区论坛 | https://forum.cursor.com |

---

*本文档基于 Cursor 官方文档与社区最佳实践整理，功能可能随版本更新而变化，请以官方文档为准。*
