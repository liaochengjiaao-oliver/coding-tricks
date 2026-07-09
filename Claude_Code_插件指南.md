# Claude Code 插件完整指南

> 共 14 个插件，建议同时启用 4-5 个，按需开关。

## 插件管理命令速查

```bash
claude plugin list                    # 查看所有插件和状态
claude plugin enable <插件名>          # 启用插件
claude plugin disable <插件名>         # 禁用插件
claude plugin uninstall <插件名>       # 彻底卸载
claude plugin details <插件名>         # 查看插件详情和 token 消耗
```

---

## 一、日常推荐启用（5 个）

### 1. pyright-lsp — Python 类型检查

- **功能**：Python 语言服务器（Pyright），提供类型检查和代码智能提示
- **类型**：LSP Server（后台运行，不占上下文 token）
- **上下文消耗**：~0 tok（零消耗）

**使用方式**：安装后自动生效，无需手动调用。写 Python 时 Claude 会自动获得类型分析能力。

**示例**：
```
帮我检查这段 Python 代码的类型问题：

def process_signal(data, fs):
    spectrum = np.fft.fft(data)
    return spectrum.real  # pyright 会提示 spectrum 的类型信息
```

**使用场景**：只要你写 Python 就应该启用。

---

### 2. mgrep — 语义搜索（本地 + 网页）

- **功能**：基于语义的智能搜索，支持本地代码和网页搜索
- **类型**：Skill x2 + Hook x2
- **上下文消耗**：~124 tok（常驻） / ~550 tok（每次调用）

**使用方式**：

```bash
# 本地代码搜索
mgrep "处理超声信号的函数"
mgrep "error handling" src/
mgrep -m 20 "关键词"                    # 返回最多 20 条

# 网页搜索
mgrep --web "numpy fft 用法"
mgrep --web -a "scipy beamforming"     # 搜索 + 生成回答

# 高级模式
mgrep --agentic -a "复杂问题"           # 智能拆分 + 多轮搜索 + 回答
mgrep --web --agentic -a "问题"         # 全自动最强模式
```

**使用场景**：需要搜索代码或查资料时启用。

---

### 3. code-simplifier — 代码简化优化

- **功能**：自动审查代码，找出可简化、复用、优化的地方并修复
- **类型**：Agent
- **上下文消耗**：~47 tok（常驻） / ~730 tok（每次调用）

**使用方式**：

```
/simplify
```

直接运行即可，它会自动分析最近改动的代码，找出可以优化的地方。

**示例**：
```
# 你写了一段冗长的数据处理代码后
/simplify

# Claude 会自动：
# 1. 找出重复代码，提取函数
# 2. 简化复杂的条件判断
# 3. 用更 Pythonic 的写法替换
# 4. 保持功能不变的前提下优化
```

**使用场景**：写完一段代码想优化时启用。

---

### 4. commit-commands — Git 工作流

- **功能**：Git 提交、推送、创建 PR 的快捷命令
- **类型**：Skill x3（commit, commit-push-pr, clean_gone）
- **上下文消耗**：~71 tok（常驻） / ~130-420 tok（每次调用）

**使用方式**：

```bash
/commit                # 自动分析改动，生成 commit message 并提交
/commit-push-pr        # 一键：commit + push + 创建 PR
/clean_gone            # 清理已合并/删除的本地分支
```

**示例**：
```
# 你修改了几个文件后，不想自己写 commit message
/commit

# Claude 会自动：
# 1. 分析所有改动
# 2. 生成规范的 commit message（如 "feat: add FFT processing pipeline"）
# 3. 执行 git commit

# 如果想一步到位：提交 + 推送 + 开 PR
/commit-push-pr
```

**使用场景**：使用 Git 管理代码时启用。

---

### 5. context7 — 实时文档查询

- **功能**：从源码仓库拉取最新版本的官方文档，确保 API 信息准确
- **类型**：MCP Server
- **上下文消耗**：~0 tok（零消耗）

**使用方式**：直接在对话中让 Claude 查文档，Claude 会自动调用 context7。

**示例**：
```
用 context7 查一下 numpy.fft.fft 的参数和用法
用 context7 查 matplotlib imshow 怎么显示灰度图像
用 context7 查 scipy.signal.hilbert 的用法
帮我查一下 PyTorch 最新的 DataLoader 文档
```

**使用场景**：需要查询第三方库最新文档时启用。比直接问 Claude 更准确，因为是实时拉取官方文档。

---

## 二、按需启用（9 个）

### 6. code-review — 代码审查

- **功能**：自动化代码审查，多个专业 agent 协作，带置信度评分
- **类型**：Skill
- **上下文消耗**：~13 tok（常驻） / ~1,800 tok（每次调用）

**使用方式**：

```
/code-review
```

**示例**：
```
# 提交 PR 前，让 Claude 帮你审查代码
/code-review

# Claude 会检查：
# - 代码逻辑是否正确
# - 是否有潜在 bug
# - 代码风格是否规范
# - 并给出置信度评分
```

**何时启用**：准备提交 PR 或合并代码前，想要自动审查时。

---

### 7. pr-review-toolkit — PR 自动审查工具集

- **功能**：最全面的 PR 审查工具，包含 6 个专业 agent
- **类型**：Skill + Agent x6（代码审查、静默错误检测、代码简化、注释分析、测试分析、类型设计分析）
- **上下文消耗**：~1,600 tok（常驻） / ~650-1,600 tok（每次调用）
- **注意**：常驻 token 消耗最高的插件

**使用方式**：

```
/review-pr
```

**示例**：
```
# 对当前分支的 PR 进行全面审查
/review-pr

# 6 个 agent 会分别检查：
# 1. code-reviewer: 代码质量
# 2. silent-failure-hunter: 静默失败/异常吞没
# 3. code-simplifier: 可简化的代码
# 4. comment-analyzer: 注释质量
# 5. pr-test-analyzer: 测试覆盖率
# 6. type-design-analyzer: 类型设计
```

**何时启用**：多人协作项目中，审查他人或自己的 PR 时。因为常驻消耗高（~1,600 tok），平时务必禁用。

---

### 8. security-guidance — 安全审查

- **功能**：自动检测代码中的安全漏洞，覆盖注入攻击、XSS、SSRF、硬编码密钥等 25+ 种漏洞类型
- **类型**：Hook x4（SessionStart, UserPromptSubmit, PostToolUse, Stop）
- **上下文消耗**：~0 tok（零消耗，通过 Hook 运行）

**使用方式**：启用后自动生效，无需手动调用。每次 Claude 编辑代码后会自动检查安全问题。

**示例**：
```
# 启用后，当你让 Claude 写了一段处理用户输入的代码
# security-guidance 会自动检查：
# - 是否有 SQL 注入风险
# - 是否有硬编码的密钥/密码
# - 是否有不安全的文件操作
# - 是否有 XSS 漏洞
# 并在 Claude 回复结束时给出警告
```

**何时启用**：开发 Web 应用、API 服务、或代码即将开源/上线时。

---

### 9. feature-dev — 功能开发工作流

- **功能**：完整的功能开发流程，包含代码探索、架构设计、质量审查三个阶段
- **类型**：Skill + Agent x3（code-explorer, code-architect, code-reviewer）
- **上下文消耗**：~194 tok（常驻） / ~440-1,200 tok（每次调用）

**使用方式**：

```
/feature-dev 添加超声图像的滤波处理模块
```

**示例**：
```
/feature-dev 实现一个 B-scan 图像重建功能

# Claude 会按流程执行：
# 1. code-explorer: 先探索现有代码库结构
# 2. code-architect: 设计功能架构和实现方案
# 3. 实现代码
# 4. code-reviewer: 审查实现质量
```

**何时启用**：开发一个较大的新功能时，需要完整的探索-设计-实现-审查流程。

---

### 10. frontend-design — 前端 UI/UX 设计

- **功能**：前端界面设计建议和实现
- **类型**：Skill
- **上下文消耗**：~67 tok（常驻） / ~990 tok（每次调用）

**使用方式**：

```
/frontend-design 设计一个超声图像查看器的界面
```

**示例**：
```
/frontend-design 设计一个数据可视化仪表盘

# Claude 会提供：
# - UI 布局建议
# - 配色方案
# - 组件选择建议
# - 响应式设计方案
# - 可访问性建议
```

**何时启用**：开发前端界面、Web 应用 UI 时。

---

### 11. typescript-lsp — TypeScript 类型检查

- **功能**：TypeScript/JavaScript 语言服务器，提供类型检查和代码智能
- **类型**：LSP Server（后台运行）
- **上下文消耗**：~0 tok（零消耗）

**使用方式**：启用后自动生效，写 TypeScript 时 Claude 自动获得类型分析能力。

**何时启用**：写 TypeScript 或 JavaScript 项目时。

---

### 12. hookify — 自然语言创建 Hook

- **功能**：用自然语言描述你想要的自动化行为，自动生成 Hook 配置
- **类型**：Skill x5 + Agent + Hook x4
- **上下文消耗**：~218 tok（常驻） / ~480-2,000 tok（每次调用）
- **注意**：常驻消耗较高

**使用方式**：

```
/hookify 每次提交代码前自动运行 pytest
/hookify list                          # 查看已创建的 hook
/hookify configure                     # 配置 hook 设置
```

**示例**：
```
# 用自然语言创建自动化规则
/hookify 每次 Claude 编辑 Python 文件后自动运行 black 格式化
/hookify 当 Claude 要删除文件时先提醒我确认

# 查看已有的 hook
/hookify list

# 查看帮助
/hookify help
```

**何时启用**：想要设置自动化工作流（如自动格式化、自动测试）时。

---

### 13. ralph-wiggum — 循环自动化

- **功能**：让 Claude 自动循环执行同一个任务直到完成，无需人工反复输入
- **类型**：Skill x3（ralph-loop, cancel-ralph, help）+ Hook（Stop）
- **上下文消耗**：~49 tok（常驻） / ~130-790 tok（每次调用）

**使用方式**：

```
/ralph-loop "修复所有 TODO 标记的问题" --completion-promise "ALL_DONE"
/cancel-ralph                          # 取消循环
```

**示例**：
```
# 让 Claude 自动循环修复所有 lint 错误
/ralph-loop "运行 pylint，修复发现的问题，直到没有错误" --completion-promise "DONE"

# Claude 会自动循环：
# 1. 运行 pylint
# 2. 修复发现的问题
# 3. 再次运行 pylint
# 4. 直到输出 "DONE" 表示全部完成

# 如果想中途停止
/cancel-ralph
```

**何时启用**：需要 Claude 自主循环完成一个迭代性任务时（如批量修复、反复调试）。

---

### 14. explanatory-output-style — 解释性输出风格

- **功能**：让 Claude 的输出更有教育性，解释每个实现选择背后的原因和代码库模式
- **类型**：Hook（SessionStart）
- **上下文消耗**：~0 tok（零消耗）

**使用方式**：启用后自动生效，Claude 的回复会自动变得更详细、更有解释性。

**示例**：
```
# 未启用时 Claude 的回复：
# "已修改 process.py，添加了滤波函数。"

# 启用后 Claude 的回复：
# "已修改 process.py，添加了滤波函数。
#  选择 Butterworth 滤波器是因为它在通带内具有最平坦的频率响应，
#  这对超声信号处理很重要，因为我们需要保留信号的幅度信息。
#  阶数设为 4 是在滤波效果和计算效率之间的平衡。"
```

**何时启用**：学习新技术或想深入理解代码实现时。

---

## 三、使用场景速查表

| 你在做什么 | 建议启用的插件 |
|-----------|--------------|
| 日常写 Python 代码 | pyright-lsp, code-simplifier, commit-commands |
| 搜索代码或查资料 | mgrep |
| 查第三方库文档 | context7 |
| 提交代码到 Git | commit-commands |
| 开发一个新功能 | feature-dev, code-simplifier |
| 审查自己的代码 | code-review |
| 提交/审查 PR | pr-review-toolkit, code-review |
| 开发 Web 前端 | frontend-design, typescript-lsp |
| 代码安全检查 | security-guidance |
| 设置自动化流程 | hookify |
| 批量修复问题 | ralph-wiggum |
| 学习理解代码 | explanatory-output-style, context7 |
| 写 TypeScript | typescript-lsp |

## 四、Token 消耗排行

从高到低排列，帮助你决定是否值得启用：

| 插件 | 常驻消耗 | 调用消耗 | 建议 |
|------|---------|---------|------|
| pr-review-toolkit | ~1,600 tok | ~650-1,600 tok | 仅审查 PR 时启用 |
| hookify | ~218 tok | ~480-2,000 tok | 仅配置 Hook 时启用 |
| feature-dev | ~194 tok | ~440-1,200 tok | 开发新功能时启用 |
| mgrep | ~124 tok | ~550 tok | 日常可启用 |
| commit-commands | ~71 tok | ~130-420 tok | 日常可启用 |
| frontend-design | ~67 tok | ~990 tok | 做前端时启用 |
| ralph-wiggum | ~49 tok | ~130-790 tok | 批量任务时启用 |
| code-simplifier | ~47 tok | ~730 tok | 日常可启用 |
| code-review | ~13 tok | ~1,800 tok | 审查代码时启用 |
| context7 | ~0 tok | MCP 运行时 | 日常可启用 |
| pyright-lsp | ~0 tok | LSP 运行时 | 日常可启用 |
| typescript-lsp | ~0 tok | LSP 运行时 | 写 TS 时启用 |
| security-guidance | ~0 tok | Hook 运行时 | 安全检查时启用 |
| explanatory-output-style | ~0 tok | Hook 运行时 | 学习时启用 |

> **常驻消耗**：插件启用后每个会话自动占用的 token 数
> **调用消耗**：每次使用插件时额外消耗的 token 数
> 如果全部启用，常驻消耗约 ~2,400 tok；推荐的 5 个约 ~240 tok
