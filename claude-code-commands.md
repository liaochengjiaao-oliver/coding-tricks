# Claude Code 斜杠命令速查

在 Claude Code 交互会话中，输入 `/` 即可查看所有可用命令。命令必须出现在消息开头，命令名后面的文字会作为参数传入。

---

## 常用命令 TOP 15

> Token 消耗说明：免费 = 纯本地 UI 操作，不调用模型；消耗 = 调用 AI 模型生成回复，会计入用量

| 命令 | 作用 | 使用场景 | Token |
|------|------|----------|-------|
| `/help` | 显示帮助和可用命令 | 不确定有哪些命令时 | 免费 |
| `/clear` | 清空对话，开始新会话。别名：`/reset`、`/new` | 切换任务时 | 免费 |
| `/resume` | 恢复之前的会话。别名：`/continue` | 继续未完成的工作 | 免费 |
| `/compact` | 压缩对话释放上下文窗口 | 对话太长、上下文快满时 | 免费 |
| `/model` | 切换 AI 模型 | 需要更强/更快的模型时 | 免费 |
| `/config` | 打开设置界面。别名：`/settings` | 调整主题、模型、编辑模式等 | 免费 |
| `/init` | 初始化项目 `CLAUDE.md` | 新项目首次使用 Claude Code | 消耗 |
| `/memory` | 编辑记忆文件 | 让 Claude 记住项目偏好 | 免费 |
| `/diff` | 查看未提交的代码变更 | 提交前检查改了什么 | 免费 |
| `/review [PR]` | 审查 Pull Request | Code Review | 消耗 |
| `/plan` | 进入计划模式 | 大型变更前先制定方案 | 消耗 |
| `/rewind` | 回退到检查点。别名：`/undo` | Claude 改错了，想撤回 | 免费 |
| `/usage` | 查看费用和用量。别名：`/cost` | 关心花了多少钱 | 免费 |
| `/status` | 查看版本、模型、账户状态 | 确认当前环境信息 | 免费 |
| `/doctor` | 诊断安装和设置问题 | 出了问题不知道哪里错 | 免费 |

---

## 会话管理

| 命令 | 作用 | Token |
|------|------|-------|
| `/clear [name]` | 清空当前对话，开始新会话（旧对话保留在 `/resume` 中）。别名：`/reset`、`/new` | 免费 |
| `/resume [session]` | 恢复之前的会话，支持按 ID 或名称恢复，或打开会话选择器。别名：`/continue` | 免费 |
| `/branch [name]` | 在当前对话节点创建分支，可尝试不同方向而不丢失原始对话 | 免费 |
| `/fork <directive>` | 派生一个后台子代理继承当前对话，你可以继续当前工作 | 消耗 |
| `/compact [instructions]` | 压缩/摘要当前对话以释放上下文窗口，可指定摘要侧重点 | 免费 |
| `/context [all]` | 可视化当前上下文使用情况，显示优化建议和容量警告 | 免费 |
| `/rename [name]` | 重命名当前会话，不带参数则自动从对话历史生成名称 | 免费 |
| `/export [filename]` | 将当前对话导出为纯文本，可复制到剪贴板或保存为文件 | 免费 |
| `/copy [N]` | 复制最近一条助手回复到剪贴板。`/copy 2` 复制倒数第二条 | 免费 |
| `/rewind` | 回退对话和/或代码到之前的某个检查点。别名：`/checkpoint`、`/undo` | 免费 |
| `/exit` | 退出 CLI。别名：`/quit` | 免费 |

## 模型与性能

| 命令 | 作用 | Token |
|------|------|-------|
| `/model [model]` | 切换 AI 模型并保存为新会话的默认值。不带参数打开选择器 | 免费 |
| `/effort [level]` | 设置模型推理努力等级：`low`、`medium`、`high`、`xhigh`、`max`、`ultracode`、`auto` | 免费 |
| `/fast [on\|off]` | 切换快速模式（Opus 快速输出，不降级模型） | 免费 |

## 项目设置

| 命令 | 作用 | Token |
|------|------|-------|
| `/init` | 初始化项目，生成 `CLAUDE.md` 指导文件 | 消耗 |
| `/memory` | 编辑 `CLAUDE.md` 记忆文件，启用/禁用自动记忆，查看自动记忆条目 | 免费 |
| `/add-dir <path>` | 为当前会话添加额外的工作目录以获得文件访问权限 | 免费 |
| `/permissions` | 管理工具权限的允许/询问/拒绝规则。别名：`/allowed-tools` | 免费 |
| `/mcp` | 管理 MCP 服务器连接和 OAuth 认证 | 免费 |
| `/hooks` | 查看工具事件的钩子配置 | 免费 |
| `/agents` | 管理子代理配置 | 免费 |
| `/plugin` | 管理 Claude Code 插件 | 免费 |
| `/skills` | 列出所有可用技能 | 免费 |
| `/config` | 打开设置界面（主题、模型、输出风格等）。别名：`/settings` | 免费 |

## 代码审查

| 命令 | 作用 | Token |
|------|------|-------|
| `/diff` | 打开交互式差异查看器，显示未提交的更改和每轮的差异 | 免费 |
| `/review [PR]` | 在当前会话中本地审查一个 Pull Request | 消耗 |
| `/code-review [level] [--fix] [--comment]` | 审查当前 diff 的正确性和代码质量。`--fix` 自动修复，`--comment` 发布 PR 评论，`ultra` 云端深度审查 | 消耗 |
| `/simplify [target]` | 审查已更改代码的清理机会并自动应用修复（并行运行四个审查代理） | 消耗（较多） |
| `/security-review` | 分析当前分支的待提交更改，检查安全漏洞（注入、认证问题、数据泄露等） | 消耗 |
| `/ultrareview [PR]` | 在云端沙箱中运行深度多代理代码审查。等同于 `/code-review ultra` | 消耗（最多） |

## 任务与并行

| 命令 | 作用 | Token |
|------|------|-------|
| `/plan [description]` | 进入计划模式，在大型变更前先制定方案 | 消耗 |
| `/ultraplan <prompt>` | 在 ultraplan 会话中起草方案，在浏览器中审查，然后远程执行或发回终端 | 消耗（较多） |
| `/batch <instruction>` | 编排跨代码库的大规模并行变更，分解为 5-30 个独立单元，每个在独立 worktree 中运行 | 消耗（大量） |
| `/background [prompt]` | 将当前会话分离为后台代理运行，释放终端。别名：`/bg` | 消耗 |
| `/tasks` | 列出和管理后台任务。别名：`/bashes` | 免费 |
| `/goal [condition\|clear]` | 设置目标：Claude 持续工作直到条件满足。`clear` 清除目标 | 消耗 |
| `/loop [interval] [prompt]` | 按间隔重复运行提示（如 `/loop 5m check deploy`）。省略间隔则自动调节。别名：`/proactive` | 消耗（每轮） |
| `/stop` | 停止当前后台会话 | 免费 |

## 账户与系统

| 命令 | 作用 | Token |
|------|------|-------|
| `/login` | 登录 Anthropic 账户 | 免费 |
| `/logout` | 退出 Anthropic 账户 | 免费 |
| `/usage` | 显示会话费用、计划用量限制和活动统计。别名：`/cost`、`/stats` | 免费 |
| `/usage-credits` | 配置额外用量额度，在达到限制时继续使用 | 免费 |
| `/status` | 显示版本、模型、账户和连接状态 | 免费 |
| `/doctor` | 诊断并验证 Claude Code 安装和设置，按 `f` 自动修复问题 | 免费 |
| `/debug [description]` | 启用调试日志并排查问题 | 消耗 |
| `/feedback [report]` | 提交反馈或报告 Bug。别名：`/bug`、`/share` | 免费 |
| `/upgrade` | 打开升级页面切换更高计划 | 免费 |
| `/privacy-settings` | 查看和更新隐私设置（仅 Pro/Max 订阅者） | 免费 |
| `/heapdump` | 写入堆快照到桌面，用于诊断高内存占用 | 免费 |
| `/insights` | 生成分析报告，包括项目区域、交互模式和痛点 | 消耗 |

## 界面与终端

| 命令 | 作用 | Token |
|------|------|-------|
| `/theme` | 更换颜色主题（含自动、深色、浅色、色盲友好等） | 免费 |
| `/color [color]` | 设置当前会话的提示栏颜色（red/blue/green/yellow/purple/orange/pink/cyan） | 免费 |
| `/tui [default\|fullscreen]` | 切换终端 UI 渲染器，`fullscreen` 启用无闪烁全屏渲染 | 免费 |
| `/focus` | 切换焦点视图，仅显示最后提示、工具摘要和最终回复（仅全屏模式） | 免费 |
| `/scroll-speed` | 交互式调整鼠标滚轮速度（仅全屏模式） | 免费 |
| `/terminal-setup` | 配置终端快捷键（Shift+Enter 等），适用于 VS Code、Cursor 等终端 | 免费 |
| `/keybindings` | 打开或创建快捷键配置文件 | 免费 |
| `/statusline` | 配置 Claude Code 的状态栏 | 免费 |

## 集成与协作

| 命令 | 作用 | Token |
|------|------|-------|
| `/remote-control` | 将当前会话开放为远程控制，可从 claude.ai 操作。别名：`/rc` | 免费 |
| `/teleport` | 将网页端的 Claude Code 会话拉入本地终端。别名：`/tp` | 免费 |
| `/desktop` | 将当前会话切换到 Claude Code 桌面应用继续。别名：`/app` | 免费 |
| `/chrome` | 配置 Chrome 集成设置 | 免费 |
| `/ide` | 管理 IDE 集成并显示状态 | 免费 |
| `/install-github-app` | 设置 Claude GitHub Actions 应用 | 免费 |
| `/install-slack-app` | 安装 Claude Slack 应用 | 免费 |
| `/web-setup` | 用本地 `gh` CLI 凭证将 GitHub 账户连接到网页版 Claude Code | 免费 |
| `/remote-env` | 配置网页会话的默认远程环境 | 免费 |
| `/autofix-pr [prompt]` | 启动网页会话监控当前分支 PR，CI 失败或有评论时自动推送修复 | 消耗（持续） |
| `/schedule [description]` | 创建、更新、列出或运行例行任务（在 Anthropic 云端执行）。别名：`/routines` | 消耗（每次运行） |
| `/deep-research <question>` | 扇出网络搜索，获取并交叉检查来源，综合生成带引用的研究报告 | 消耗（大量） |
| `/workflows` | 打开工作流进度视图，查看、暂停、恢复或保存工作流 | 免费 |

## 其他

| 命令 | 作用 | Token |
|------|------|-------|
| `/btw <question>` | 提一个不会加入对话历史的快速旁问 | 消耗 |
| `/help` | 显示帮助和可用命令 | 免费 |
| `/run` | 启动项目应用以验证变更效果 | 消耗 |
| `/verify` | 构建并运行项目应用，确认代码变更的实际行为 | 消耗 |
| `/run-skill-generator` | 教会 `/run` 和 `/verify` 如何构建和启动你的项目 | 消耗 |
| `/fewer-permission-prompts` | 扫描历史记录，自动添加权限白名单以减少权限弹窗 | 消耗 |
| `/claude-api [migrate]` | 加载 Claude API 参考资料；`migrate` 子命令升级到新模型版本 | 消耗 |
| `/recap` | 生成当前会话的单行摘要 | 消耗 |
| `/team-onboarding` | 从你的使用历史生成团队上手指南 | 消耗 |
| `/passes` | 分享 Claude Code 免费试用（仅限有资格的账户） | 免费 |
| `/release-notes` | 查看版本更新日志 | 免费 |
| `/reload-plugins` | 重新加载所有活动插件 | 免费 |
| `/reload-skills` | 重新扫描技能目录，无需重启即可使用新技能 | 免费 |
| `/powerup` | 通过交互式动画演示发现 Claude Code 功能 | 免费 |
| `/sandbox` | 切换沙箱模式（仅支持的平台） | 免费 |
| `/mobile` | 显示二维码下载 Claude 移动端应用。别名：`/ios`、`/android` | 免费 |
| `/radio` | 打开 Claude FM lo-fi 电台 | 免费 |
| `/stickers` | 订购 Claude Code 贴纸 | 免费 |
| `/voice [hold\|tap\|off]` | 切换语音听写模式 | 免费 |

---

## 我的自定义命令（~/.claude/commands/）

> 这些是我参考 ECC 仓库创建的自定义命令，输入 `/` 后同样可用。

| 命令 | 作用 | 使用场景 | Token |
|------|------|----------|-------|
| `/plan [需求描述]` | 探索代码库模式 → 规划分阶段实现方案 → **等确认后才写代码** | 新功能、多文件改动、架构变更 | 消耗 |
| `/build-fix` | 自动检测构建系统 → 解析错误 → 逐个修复 → 验证通过 | `npm run build` 或 `tsc` 报错时 | 消耗 |
| `/debug [错误描述]` | 系统化调试：复现 → 缩小范围 → 假设 → 修复 → 验证 → 回归测试 | 复杂 bug、不确定根因 | 消耗 |
| `/review` | 自动跑测试/类型检查/lint → 三级 checklist 审查 → 给出 verdict | 提交前最后检查 | 消耗 |
| `/security-scan` | 扫描 secrets/注入/XSS/路径穿越/依赖漏洞/配置问题 | 部署前、涉及认证/支付代码时 | 消耗 |
| `/explain [文件或概念]` | 一句话总结 + 关键逻辑 + 设计决策 + 陷阱提醒 | 看不懂别人代码时 | 消耗 |
| `/learn` | 从当前会话提取可复用模式，保存为 skill 或 memory | 解决了非平凡问题之后 | 消耗 |

### 使用示例

```bash
# 规划一个新功能（大任务必用）
/plan 给用户添加 OAuth2 第三方登录，支持 Google 和 GitHub

# 构建报错一条命令搞定
/build-fix

# 系统化调试复杂 bug
/debug 用户在 Safari 上提交表单后数据重复写入，Chrome 正常

# 提交前审查
/review

# 安全扫描
/security-scan

# 解释不熟悉的代码
/explain src/lib/auth/jwt-middleware.ts

# 提取本次会话的经验
/learn
```

### 自定义命令 vs 内置命令的区别

| 类型 | 存放位置 | 特点 |
|------|---------|------|
| 内置命令 | Claude Code 自带 | 功能固定，随版本更新 |
| 自定义命令 | `~/.claude/commands/*.md` | 你自己定义的工作流，可随时修改 |
| Skills | `~/.claude/skills/*.md` | 类似命令但更完整的工作流定义 |
| 插件命令 | 通过 `/plugin` 安装 | 第三方提供的命令包 |

### 我的 Skills（通过 `/` 同样可触发）

| 命令 | 作用 | 使用场景 |
|------|------|----------|
| `/tdd` | TDD 工作流：RED → GREEN → REFACTOR，带 git checkpoint + 80% 覆盖率门槛 | 新功能开发、bug 修复 |
| `/refactor-clean` | 安全删除死代码：分层检测 → 每次删一个 → 测试验证 → 依赖修剪 | 功能完成后清理、发布前 |
| `/codemap` | 生成 token-lean 架构地图，优化 Claude 的文件导航效率 | 新项目入手、大重构后 |

---

## 小贴士

- 输入 `/` 后可直接输入字母进行模糊过滤
- MCP 服务器可暴露自定义命令，格式为 `/mcp__<server>__<prompt>`
- 可通过编写自定义 Skill 来创建自己的斜杠命令
- `/vim` 已在 v2.1.92 移除，请通过 `/config` → Editor mode 切换 Vim 模式
- 自定义命令文件修改后，用 `/reload-skills` 立即生效，无需重启
