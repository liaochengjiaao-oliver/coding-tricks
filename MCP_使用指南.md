# MCP 使用指南

MCP (Model Context Protocol) 让 Claude Code 能连接外部服务，直接在对话中操作 GitHub、数据库、部署平台等。

> 核心原则：只启用当前项目需要的 MCP，避免工具描述占满上下文窗口。

---

## 目录

1. [GitHub](#1-github)
2. [Memory](#2-memory)
3. [Sequential Thinking](#3-sequential-thinking)
4. [Firecrawl](#4-firecrawl)
5. [Supabase](#5-supabase)
6. [Vercel](#6-vercel)
7. [Railway](#7-railway)
8. [Cloudflare Docs](#8-cloudflare-docs)
9. [Cloudflare Workers Bindings](#9-cloudflare-workers-bindings)
10. [Cloudflare Workers Builds](#10-cloudflare-workers-builds)
11. [Cloudflare Observability](#11-cloudflare-observability)
12. [ClickHouse](#12-clickhouse)
13. [AbletonMCP](#13-abletonmcp)
14. [Magic UI](#14-magic-ui)

---

## 1. GitHub

**用途：** 代码仓库管理、Issue/PR 操作、代码搜索

**何时启用：** 几乎所有编程项目都建议启用

**使用示例：**

```
用户: "帮我看一下 my-app 仓库有哪些 open 的 issue"
用户: "创建一个 PR，把 feature/login 合到 main"
用户: "搜一下 GitHub 上有没有类似的 toast 组件实现"
用户: "帮我 fork 这个仓库"
```

**可用操作：**
- 搜索代码/仓库/用户/Issue
- 创建、查看、合并 PR
- 创建、更新、关闭 Issue
- 读取仓库文件内容
- 创建分支、推送文件
- Fork 仓库

**Token 消耗：** 中等。工具描述约 3000 tokens，每次调用返回结果视数据量而定（Issue 列表约 500-2000 tokens，代码搜索可能 3000+ tokens）。

---

## 2. Memory

**用途：** 持久化知识图谱，跨会话记忆人物、项目、决策等结构化信息

**何时启用：** 建议常驻启用，开销很小

**使用示例：**

```
用户: "记住：这个项目的数据库用的是 PostgreSQL 14"
用户: "张三负责前端，李四负责后端 API"
用户: "我之前记录过哪些技术决策？"
用户: "把之前记的关于旧 API 的信息删掉"
```

**可用操作：**
- 创建实体（人物、项目、技术栈等）
- 添加实体间关系
- 搜索/查询已存储的知识
- 删除过时信息
- 读取整个知识图谱

**Token 消耗：** 低。工具描述约 1500 tokens，调用返回通常很小（几百 tokens）。是最轻量的 MCP 之一。

---

## 3. Sequential Thinking

**用途：** 复杂问题的逐步推理，支持分支、回溯、修正

**何时启用：** 建议常驻启用；在需要深度分析时特别有用

**使用示例：**

```
用户: "帮我一步步分析这个系统的瓶颈在哪里"
用户: "这个架构有三种方案，帮我逐步对比利弊"
用户: "这个 bug 的根因是什么？一步步推理"
用户: "帮我设计一下这个功能的数据模型"
```

**工作方式：**
- 每一步思考都有编号，可以引用前序步骤
- 支持修正（发现之前的推理有误时回溯）
- 支持分支（探索多条路径）
- 动态调整总步数（问题比预期复杂时自动扩展）

**Token 消耗：** 低到中等。工具描述约 1200 tokens，每步推理约 200-500 tokens。总消耗取决于问题复杂度（通常 5-15 步）。

---

## 4. Firecrawl

**用途：** 爬取网页并提取结构化内容（支持 JavaScript 渲染的页面）

**何时启用：** 需要从网站提取数据时——数据采集、竞品研究、内容迁移、SEO 分析

**使用示例：**

```
用户: "爬取这个产品页面，提取所有商品名称和价格"
用户: "把这个博客的所有文章标题和链接提取出来"
用户: "抓取竞品官网的功能列表"
用户: "把这个文档网站的内容提取成 Markdown"
```

**Token 消耗：** 中到高。工具描述约 1000 tokens，但返回的网页内容可能很大（5000-20000+ tokens），取决于页面复杂度。

---

## 5. Supabase

**用途：** 管理 Supabase 项目——数据库操作、认证配置、存储管理

**何时启用：** 项目使用 Supabase 作为后端时

**使用示例：**

```
用户: "查一下 users 表的结构"
用户: "帮我建一个 posts 表，包含 title、content、created_at"
用户: "执行这条 SQL 查询"
用户: "看看 Supabase 的 Edge Functions 有哪些"
```

**注意事项：**
- 配置中需要填入你的 `--project-ref`（Supabase 项目 ID）
- 首次使用需要认证

**Token 消耗：** 中等。工具描述约 2000 tokens，SQL 查询结果视数据量而定。

---

## 6. Vercel

**用途：** 管理 Vercel 部署、项目配置、环境变量、域名

**何时启用：** 项目部署在 Vercel 上时（尤其是 Next.js 项目）

**使用示例：**

```
用户: "看一下最近的部署状态"
用户: "把 DATABASE_URL 环境变量更新一下"
用户: "重新部署一下生产环境"
用户: "这个域名绑定到哪个项目了？"
```

**注意事项：**
- 首次使用需要 OAuth 认证（浏览器授权）
- 类型为 HTTP MCP，连接到 `https://mcp.vercel.com`

**Token 消耗：** 中等。工具描述约 2000 tokens（认证前很少，认证后加载完整工具列表）。

---

## 7. Railway

**用途：** 管理 Railway 部署、服务、数据库、环境变量

**何时启用：** 项目部署在 Railway 上时（后端服务、数据库托管）

**使用示例：**

```
用户: "看一下我的 Railway 服务运行状态"
用户: "最近的部署日志有没有报错"
用户: "帮我加一个 Redis 服务"
用户: "更新一下生产环境的环境变量"
```

**Token 消耗：** 中等。工具描述约 2000 tokens。

---

## 8. Cloudflare Docs

**用途：** 搜索 Cloudflare 官方文档，获取产品使用说明和最佳实践

**何时启用：** 使用任何 Cloudflare 产品时（Workers、Pages、R2、D1、KV 等）

**使用示例：**

```
用户: "Workers KV 的读写限制是多少？"
用户: "怎么在 Workers 里用 D1 数据库？"
用户: "R2 存储的定价模式是什么？"
用户: "怎么把 Pages 项目迁移到 Workers？"
```

**Token 消耗：** 低到中等。工具描述约 800 tokens，搜索结果通常 1000-3000 tokens。性价比很高。

---

## 9. Cloudflare Workers Bindings

**用途：** 管理 Workers 的资源绑定（KV、R2、D1、Queues 等）

**何时启用：** 正在开发 Cloudflare Workers 且需要管理绑定资源时

**使用示例：**

```
用户: "给这个 Worker 绑定一个 KV namespace"
用户: "看一下当前 Worker 绑定了哪些资源"
用户: "创建一个新的 D1 数据库并绑定"
```

**注意事项：** 需要 OAuth 认证

**Token 消耗：** 中等。认证后工具描述约 2500 tokens。

---

## 10. Cloudflare Workers Builds

**用途：** 管理 Workers 的构建和部署流程

**何时启用：** 需要管理 Workers 的 CI/CD、查看构建状态时

**使用示例：**

```
用户: "看一下最近的构建记录"
用户: "为什么上次构建失败了？"
用户: "触发一次新的构建"
```

**注意事项：** 需要 OAuth 认证

**Token 消耗：** 中等。认证后工具描述约 2000 tokens。

---

## 11. Cloudflare Observability

**用途：** 查看 Cloudflare 服务的监控数据、日志、性能指标

**何时启用：** 排查 Cloudflare 生产环境问题、查看请求日志、分析性能时

**使用示例：**

```
用户: "最近 1 小时有没有 5xx 错误？"
用户: "看一下这个 Worker 的请求量趋势"
用户: "查一下慢请求的日志"
```

**注意事项：** 需要 OAuth 认证

**Token 消耗：** 中到高。日志和监控数据返回量可能较大（3000-10000+ tokens）。

---

## 12. ClickHouse

**用途：** 连接 ClickHouse 数据库执行查询和分析

**何时启用：** 项目使用 ClickHouse 做数据分析、日志存储、OLAP 查询时

**使用示例：**

```
用户: "查一下过去 7 天的用户注册量趋势"
用户: "这个表有多少行数据？"
用户: "帮我写一条查询：按小时统计请求错误率"
用户: "看一下 events 表的 schema"
```

**注意事项：**
- 类型为 HTTP MCP，连接到 `https://mcp.clickhouse.cloud/mcp`
- 需要认证

**Token 消耗：** 中到高。查询结果可能很大，建议加 LIMIT。

---

## 13. AbletonMCP

**用途：** 通过对话控制 Ableton Live（音乐制作软件）

**何时启用：** 使用 Ableton Live 进行音乐制作或声音设计时

**使用示例：**

```
用户: "创建一个新的 MIDI 轨道"
用户: "把 BPM 调到 120"
用户: "在第 3 轨加一个 reverb 效果器"
用户: "导出当前工程为 WAV"
```

**注意事项：** 需要 Ableton Live 正在运行

**Token 消耗：** 低到中等。工具描述约 1500 tokens。

---

## 14. Magic UI

**用途：** 查询 Magic UI 组件库，获取动画组件的源码和用法

**何时启用：** 前端项目需要精美动画/特效组件时（如 marquee、粒子效果、渐入动画等）

**使用示例：**

```
用户: "有没有文字打字机效果的组件？"
用户: "找一个卡片悬浮动画"
用户: "marquee 组件怎么用？给我源码"
用户: "有哪些 hero section 的组件可以用？"
```

**可用操作：**
- 搜索组件（按关键词/用途）
- 获取组件源码和示例代码
- 浏览组件列表

**Token 消耗：** 中等。工具描述约 1200 tokens，组件源码返回约 2000-5000 tokens。

---

## Token 消耗总览

| MCP | 工具描述开销 | 单次调用返回 | 建议 |
|-----|-------------|-------------|------|
| GitHub | ~3000 | 500-3000 | 常驻 |
| Memory | ~1500 | 100-500 | 常驻 |
| Sequential Thinking | ~1200 | 200-500/步 | 常驻 |
| Firecrawl | ~1000 | 5000-20000 | 按需 |
| Supabase | ~2000 | 500-5000 | 按需 |
| Vercel | ~2000 | 500-2000 | 按需 |
| Railway | ~2000 | 500-2000 | 按需 |
| Cloudflare Docs | ~800 | 1000-3000 | 按需 |
| CF Workers Bindings | ~2500 | 500-2000 | 按需 |
| CF Workers Builds | ~2000 | 500-2000 | 按需 |
| CF Observability | ~2000 | 3000-10000 | 按需 |
| ClickHouse | ~1500 | 1000-10000 | 按需 |
| AbletonMCP | ~1500 | 200-1000 | 按需 |
| Magic UI | ~1200 | 2000-5000 | 按需 |

**说明：**
- "工具描述开销" = MCP 启用后，即使不调用也会占用的上下文空间（每轮对话都会包含）
- "单次调用返回" = 实际使用时返回数据的大小
- 14 个全开，光工具描述就约占 25000 tokens（约占上下文窗口的 12%）
- 建议同时启用不超过 5-6 个，保持工具描述总开销在 10000 tokens 以内

---

## 按项目类型的推荐配置

### 通用开发 / 学习
```
启用: github, memory, sequential-thinking
禁用: 其余全部
```

### Next.js 前端项目
```
启用: github, memory, sequential-thinking, vercel, magic
禁用: 其余全部
```

### 全栈项目 (Supabase + Vercel)
```
启用: github, memory, sequential-thinking, supabase, vercel
禁用: 其余全部
```

### 全栈项目 (Railway 部署)
```
启用: github, memory, sequential-thinking, railway
禁用: 其余全部
```

### Cloudflare Workers 开发
```
启用: github, memory, sequential-thinking, cloudflare-docs, cloudflare-workers-bindings, cloudflare-workers-builds
禁用: 其余全部
```

### 数据采集 / 爬虫
```
启用: github, memory, sequential-thinking, firecrawl
禁用: 其余全部
```

### 数据分析
```
启用: github, memory, sequential-thinking, clickhouse
禁用: 其余全部
```

### 音乐制作
```
启用: github, memory, AbletonMCP
禁用: 其余全部
```

---

## 管理命令速查

**查看当前启用状态：**
问 Claude: "我现在有哪些 MCP 是启用的？"

**启用/禁用 MCP：**
问 Claude: "帮我启用 supabase MCP" / "帮我禁用 vercel MCP"

**配置文件位置：**
- 用户级 MCP 定义: `~/.claude/settings.json` 中的 `mcpServers`
- 按项目禁用: `~/.claude.json` 中的 `projects.[path].disabledMcpjsonServers`
