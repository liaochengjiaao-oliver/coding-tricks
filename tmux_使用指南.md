# tmux 使用指南

## 什么是 tmux

tmux（Terminal Multiplexer）是终端复用器。它能：

1. 在一个终端窗口里运行多个独立 shell 会话
2. 断开连接后进程不中断（关掉终端、SSH 断线都不影响）
3. 分屏同时查看多个任务

## 核心概念

```
tmux
├── Session（会话）     ← 最外层容器，可以断开/重连
│   ├── Window（窗口）  ← 类似浏览器标签页
│   │   ├── Pane（面板）← 分屏后的每一块
│   │   └── Pane
│   └── Window
└── Session
```

## 会话管理

```bash
tmux                        # 创建新会话（自动编号 0, 1, 2...）
tmux new -s name            # 创建命名会话
tmux ls                     # 列出所有会话
tmux attach -t name         # 连接到指定会话
tmux kill-session -t name   # 关闭指定会话（注意：kill-session 不能缩写为 kill session）
tmux kill-server            # 关闭所有会话和 tmux 服务
```

### 常见错误

```bash
# 错误 — "kill" 有歧义（kill-pane/kill-session/kill-window/kill-server）
tmux kill session -t 0

# 正确
tmux kill-session -t 0
```

## 快捷键

所有快捷键以 **`Ctrl+B`** 为前缀（按下松开后再按下一个键）。

### 会话操作

| 快捷键 | 说明 |
|--------|------|
| `Ctrl+B` → `d` | 断开当前会话（detach），会话后台继续运行 |
| `Ctrl+B` → `s` | 列出所有会话并切换 |
| `Ctrl+B` → `$` | 重命名当前会话 |

### 窗口操作

| 快捷键 | 说明 |
|--------|------|
| `Ctrl+B` → `c` | 新建窗口 |
| `Ctrl+B` → `n` | 下一个窗口 |
| `Ctrl+B` → `p` | 上一个窗口 |
| `Ctrl+B` → `数字` | 切换到第 N 个窗口 |
| `Ctrl+B` → `,` | 重命名当前窗口 |
| `Ctrl+B` → `&` | 关闭当前窗口（会确认） |

### 面板操作（分屏）

| 快捷键 | 说明 |
|--------|------|
| `Ctrl+B` → `"` | 水平分屏（上下） |
| `Ctrl+B` → `%` | 垂直分屏（左右） |
| `Ctrl+B` → 方向键 | 切换到对应方向的面板 |
| `Ctrl+B` → `x` | 关闭当前面板（会确认） |
| `Ctrl+B` → `z` | 当前面板全屏/恢复 |
| `Ctrl+B` → `Space` | 循环切换面板布局 |
| `Ctrl+B` → `{` | 当前面板左移 |
| `Ctrl+B` → `}` | 当前面板右移 |

### 调整面板大小

| 快捷键 | 说明 |
|--------|------|
| `Ctrl+B` → `Ctrl+方向键` | 微调面板大小（每次 1 格） |
| `Ctrl+B` → `Alt+方向键` | 大幅调整面板大小（每次 5 格） |

### 复制模式

| 快捷键 | 说明 |
|--------|------|
| `Ctrl+B` → `[` | 进入复制模式（可翻页/搜索） |
| `q` | 退出复制模式 |
| 方向键 / `PgUp` / `PgDn` | 复制模式中翻页 |
| `/` | 复制模式中搜索 |

## 实用场景

### 场景 1：后台跑 dev server

```bash
tmux new -s dev           # 创建会话
npm run dev               # 启动服务
# Ctrl+B → d             # 断开，服务继续跑

# 想看输出时
tmux attach -t dev
```

### 场景 2：同时看代码和日志

```bash
tmux new -s work
# Ctrl+B → "             # 水平分屏
# 上面面板写代码，下面面板 tail -f log
```

### 场景 3：SSH 远程开发防断线

```bash
ssh server
tmux new -s remote-work
# 做你的事...
# 网络断了也没关系

# 重新 SSH 后
tmux attach -t remote-work   # 一切还在
```

### 场景 4：Claude Code 中跑长命令

```bash
# 先开 tmux
tmux new -s build

# 在里面跑耗时任务
cargo build --release

# Ctrl+B → d 断开
# 回到 Claude Code 继续干别的事
# 想看进度时 tmux attach -t build
```

## 配置文件

tmux 配置文件位于 `~/.tmux.conf`，常用配置：

```bash
# 改前缀键为 Ctrl+A（更顺手）
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# 开启鼠标支持（点击切换面板、拖拽调整大小、滚轮翻页）
set -g mouse on

# 面板分屏时保持当前目录
bind '"' split-window -c "#{pane_current_path}"
bind % split-window -h -c "#{pane_current_path}"

# 新窗口保持当前目录
bind c new-window -c "#{pane_current_path}"

# 设置历史行数
set -g history-limit 10000

# 窗口编号从 1 开始（0 太远了）
set -g base-index 1
setw -g pane-base-index 1
```

修改后重载配置：
```bash
tmux source-file ~/.tmux.conf
```

## 命令行操作速查

```bash
# 会话
tmux new -s name              # 新建
tmux ls                       # 列出
tmux attach -t name           # 连接
tmux kill-session -t name     # 关闭
tmux rename-session -t old new # 重命名

# 窗口
tmux new-window -t session    # 在指定会话新建窗口
tmux list-windows -t session  # 列出窗口

# 面板
tmux split-window -h          # 垂直分屏
tmux split-window -v          # 水平分屏

# 发送命令到指定会话/窗口（自动化用）
tmux send-keys -t session:window "command" Enter
```

## 常见问题

### Q: 怎么退出 tmux？

- `exit` 或 `Ctrl+D` — 关闭当前面板/窗口（所有都关了会话就结束了）
- `Ctrl+B → d` — 断开但不关闭（后台继续跑）

### Q: 忘了有哪些会话？

```bash
tmux ls
```

### Q: 面板全屏后怎么恢复？

`Ctrl+B → z` 再按一次。

### Q: 鼠标滚轮不能翻页？

在 `~/.tmux.conf` 加 `set -g mouse on` 然后 `tmux source-file ~/.tmux.conf`。

### Q: 复制文字到系统剪贴板？

macOS 下按住 `Option` 键再用鼠标选择，就是普通终端选择（绕过 tmux）。
