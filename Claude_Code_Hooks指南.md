# Claude Code Hooks 配置指南

## 什么是 Hooks

Hooks 是 Claude Code 的自动化钩子系统。你可以定义 shell 脚本，让 Claude 在特定动作（执行命令、编辑文件、结束会话等）的前后自动执行自定义逻辑。

类似 Git Hooks（pre-commit、post-commit），但作用于 Claude 的每一次工具调用。

## 核心概念

### 触发时机

| 事件 | 时机 | 能做什么 |
|------|------|----------|
| `PreToolUse` | 工具调用**之前** | 拦截（deny）、提醒、修改输入 |
| `PostToolUse` | 工具调用**之后** | 格式化、检查、审计 |
| `Stop` | Claude **结束回答**时 | 最终审计、收尾检查 |
| `SessionStart` | 会话开始/恢复 | 环境初始化 |
| `UserPromptSubmit` | 用户提交 prompt 时 | 拦截或扩展 prompt |

### 配置位置

```
~/.claude/settings.json   ← 全局生效
.claude/settings.json     ← 项目级别（放在项目根目录）
```

### 配置格式

```json
{
  "hooks": {
    "事件名": [
      {
        "matcher": "工具名匹配",
        "hooks": [
          {
            "type": "command",
            "if": "更细粒度的条件",
            "command": "/path/to/script.sh"
          }
        ]
      }
    ]
  }
}
```

### Matcher 匹配规则

| 写法 | 含义 | 示例 |
|------|------|------|
| `"Bash"` | 精确匹配工具名 | 只匹配 Bash 工具 |
| `"Edit\|Write"` | 多个工具用 `\|` 分隔 | 匹配 Edit 或 Write |
| `"mcp__memory__.*"` | 正则表达式 | 匹配 memory MCP 的所有工具 |
| `"*"` 或省略 | 匹配所有 | 任何工具都触发 |

### if 条件（更细粒度过滤）

```
"if": "Bash(git push*)"        → 只匹配 git push 开头的命令
"if": "Write(*.md)"            → 只匹配写入 .md 文件
"if": "Edit(*.ts|*.tsx)"       → 只匹配编辑 TS 文件
```

### Hook 类型

| 类型 | 说明 | Token 消耗 |
|------|------|-----------|
| `command` | 执行 shell 脚本 | 无（本地执行） |
| `prompt` | 用 LLM 判断 | 有（调用 API） |
| `http` | 发送 HTTP 请求 | 无 |

## 脚本编写规则

### 输入

Claude Code 通过 **stdin** 传入 JSON，包含工具调用信息：

```json
{
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm install"
  },
  "session_id": "...",
  "project_dir": "/path/to/project"
}
```

用 `jq` 提取：
```bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path')
```

### 输出

#### 什么都不做（放行）
```bash
exit 0
```

#### 输出提醒消息（不阻止）
```bash
jq -n '{
  hookSpecificOutput: {
    hookEventName: "PreToolUse",
    message: "你的提醒消息"
  }
}'
```

#### 阻止执行（仅 PreToolUse）
```bash
jq -n '{
  hookSpecificOutput: {
    hookEventName: "PreToolUse",
    permissionDecision: "deny",
    permissionDecisionReason: "阻止原因"
  }
}'
```

## 当前已配置的 Hooks

配置文件：`~/.claude/settings.json`
脚本目录：`~/.claude/hooks/`

---

### 1. tmux-reminder.sh — 长命令提醒

**触发条件：** 执行 npm / pnpm / yarn / cargo / pytest 命令前

**效果：** 提醒你可以用 tmux session 运行，避免长时间占用主终端

**配置：**
```json
{
  "matcher": "Bash",
  "hooks": [{
    "type": "command",
    "if": "Bash(npm *|pnpm *|yarn *|cargo *|pytest*)",
    "command": "/Users/liaochengjiaao/.claude/hooks/tmux-reminder.sh"
  }]
}
```

---

### 2. block-md-creation.sh — 拦截 .md 文件创建

**触发条件：** Claude 尝试创建 .md 文件时

**效果：** 除 README / CLAUDE / CHANGELOG / LICENSE / CONTRIBUTING 外，其他 .md 文件一律拦截

**配置：**
```json
{
  "matcher": "Write",
  "hooks": [{
    "type": "command",
    "if": "Write(*.md)",
    "command": "/Users/liaochengjiaao/.claude/hooks/block-md-creation.sh"
  }]
}
```

---

### 3. pre-git-push.sh — git push 前检查

**触发条件：** 执行 git push 前

**效果：** 显示将要推送的 commits 列表和文件变动统计

**配置：**
```json
{
  "matcher": "Bash",
  "hooks": [{
    "type": "command",
    "if": "Bash(git push*)",
    "command": "/Users/liaochengjiaao/.claude/hooks/pre-git-push.sh"
  }]
}
```

---

### 4. prettier-format.sh — 自动格式化

**触发条件：** 编辑或创建 .js / .jsx / .ts / .tsx 文件后

**效果：** 自动运行 `prettier --write` 格式化代码

**依赖：** `npm install -g prettier`

**配置：**
```json
{
  "matcher": "Edit|Write",
  "hooks": [{
    "type": "command",
    "if": "Edit(*.js|*.jsx|*.ts|*.tsx)|Write(*.js|*.jsx|*.ts|*.tsx)",
    "command": "/Users/liaochengjiaao/.claude/hooks/prettier-format.sh"
  }]
}
```

---

### 5. tsc-check.sh — TypeScript 类型检查

**触发条件：** 编辑或创建 .ts / .tsx 文件后

**效果：** 自动运行 `tsc --noEmit`，如有类型错误则输出前 20 行

**依赖：** `npm install -g typescript`

**配置：**
```json
{
  "matcher": "Edit|Write",
  "hooks": [{
    "type": "command",
    "if": "Edit(*.ts|*.tsx)|Write(*.ts|*.tsx)",
    "command": "/Users/liaochengjiaao/.claude/hooks/tsc-check.sh"
  }]
}
```

---

### 6. console-log-warn.sh — console.log 警告

**触发条件：** 任何文件被编辑或创建后

**效果：** 如果文件中包含 `console.log`，输出行号和警告

**配置：**
```json
{
  "matcher": "Edit|Write",
  "hooks": [{
    "type": "command",
    "command": "/Users/liaochengjiaao/.claude/hooks/console-log-warn.sh"
  }]
}
```

---

### 7. stop-console-log-audit.sh — 会话结束审计

**触发条件：** Claude 结束回答时

**效果：** 扫描 git 中所有已修改的 JS/TS 文件，检查是否有遗漏的 `console.log`

**配置：**
```json
{
  "matcher": "*",
  "hooks": [{
    "type": "command",
    "command": "/Users/liaochengjiaao/.claude/hooks/stop-console-log-audit.sh"
  }]
}
```

## 如何管理

### 临时禁用某个 hook

编辑 `~/.claude/settings.json`，删除或注释对应的 hook 条目。

### 修改 hook 行为

直接编辑 `~/.claude/hooks/` 下的脚本，**无需重启 Claude Code**，下次触发时自动使用新逻辑。

### 调试 hook

手动测试脚本：
```bash
echo '{"tool_name":"Bash","tool_input":{"command":"npm install"}}' | ~/.claude/hooks/tmux-reminder.sh
```

### 添加新 hook

1. 在 `~/.claude/hooks/` 创建新脚本并 `chmod +x`
2. 在 `~/.claude/settings.json` 的 `hooks` 字段中添加配置

## 性能影响

- `command` 类型 hooks **不消耗 API token**
- 脚本返回的 message 会占用少量上下文窗口
- 大部分情况下脚本直接 `exit 0`，对性能零影响
- 避免在 hook 脚本中执行耗时操作（如网络请求、大规模编译）

## 更多事件类型

除了已配置的三种，Claude Code 还支持：

| 事件 | 用途 |
|------|------|
| `SessionStart` | 会话开始时初始化环境 |
| `UserPromptSubmit` | 用户提交 prompt 前拦截/修改 |
| `PostToolUseFailure` | 工具调用失败后处理 |
| `PostToolBatch` | 一批并行工具调用完成后 |
| `PreCompact` | 上下文压缩前 |
| `FileChanged` | 监视文件变动 |
| `CwdChanged` | 工作目录切换时 |

完整文档：https://code.claude.com/docs/en/hooks
