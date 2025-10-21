# Agent Maker

<div align="center">

**通用 LLM Agent 构建器**

一个零依赖的 Python 框架，帮助你快速构建符合最佳实践的自主 Agent

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![零核心依赖](https://img.shields.io/badge/dependencies-zero-green.svg)](pyproject.toml)

</div>

---

## 特性

- 🚀 **零依赖核心** - 仅使用 Python 标准库，无需额外安装
- 🛠️ **完整工具生态** - 内置 7 个通用工具（文件、Shell、搜索、测试等）
- 🏗️ **一键脚手架** - 快速生成可运行的 Agent 项目
- 🤖 **多 Provider 支持** - DummyProvider（离线开发）+ OpenAI（真实模型）
- 📋 **规划与 TODO** - 内置计划管理和任务追踪
- 🔍 **完整可观测性** - JSONL 格式 trace 输出，支持隐私保护
- 🔒 **安全设计** - 文件系统沙箱、Shell 白名单、路径越界防护

---

## 快速开始

### 安装 UV（推荐）

推荐使用 [uv](https://github.com/astral-sh/uv) 管理 Python 环境和依赖：

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# macOS（使用 Homebrew）
brew install uv

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 立即试用

无需配置，直接运行：

```bash
# 列出所有内置工具
uv run python -m agent_maker.cli list-tools

# 运行一个简单任务
uv run python -m agent_maker.cli run --task "创建一个 TODO 并写入 demo.txt"

# 查看运行 trace（输出在 runs/ 目录）
cat runs/*/trace.jsonl
```

### 创建你的第一个 Agent

**方式 1：快速创建**

```bash
# 创建新 Agent（指定工具）
uv run python -m agent_maker.cli new my_agent \
  --desc "一个能管理文件和待办的助手" \
  --tools todo,fs.read,fs.write

# 运行你的 Agent
uv run python agents/my_agent/main.py \
  --task "创建一个待办列表并保存到 tasks.txt"
```

**方式 2：使用 LLM 设计（需要 OpenAI API）**

```bash
# 安装 OpenAI 依赖
uv add openai

# 设置 API Key
export OPENAI_API_KEY="sk-..."

# 让 LLM 帮你设计 Agent
uv run python -m agent_maker.cli design \
  --prompt "设计一个能读写文件、搜索代码并运行测试的 Agent" \
  --provider openai \
  --out spec.json

# 根据设计生成项目
uv run python -m agent_maker.cli scaffold \
  --spec spec.json \
  --dest agents/code_assistant

# 运行生成的 Agent
uv run python agents/code_assistant/main.py \
  --task "搜索项目中的所有 TODO 注释"
```

---

## 内置工具

Agent Maker 提供 7 个开箱即用的工具：

| 工具名 | 功能 | 示例 |
|--------|------|------|
| `todo` | 待办管理 | 添加、完成、列出任务 |
| `fs.read` | 读取文件 | 读取工作区内的文件（只读） |
| `fs.write` | 写入文件 | 创建或覆盖文件（带安全确认） |
| `shell` | Shell 命令 | 执行白名单内的命令（默认：echo, ls） |
| `code.search` | 代码搜索 | 使用 ripgrep 或正则搜索代码 |
| `fs.patch` | 应用补丁 | 应用 unified diff 格式的补丁 |
| `test.run` | 运行测试 | 自动检测并运行 pytest 测试 |

### 工具使用示例

```python
# Agent 可以这样使用工具
{
  "thought": "用户想要创建一个待办事项",
  "tool": {
    "name": "todo",
    "args": {
      "action": "add",
      "text": "完成项目文档"
    }
  }
}

# 然后写入文件
{
  "thought": "现在把待办列表保存到文件",
  "tool": {
    "name": "fs.write",
    "args": {
      "path": "todos.txt",
      "content": "1. 完成项目文档\n"
    }
  }
}

# 最后给出结果
{
  "final": "已创建待办事项并保存到 todos.txt"
}
```

---

## CLI 命令参考

### `list-tools` - 列出所有工具

```bash
uv run python -m agent_maker.cli list-tools
```

### `new` - 快速创建 Agent

```bash
uv run python -m agent_maker.cli new <名称> \
  [--desc <描述>] \
  [--tools <工具列表>]

# 示例
uv run python -m agent_maker.cli new file_manager \
  --desc "文件管理助手" \
  --tools fs.read,fs.write,code.search
```

### `design` - 使用 LLM 设计 Agent 规范

```bash
uv run python -m agent_maker.cli design \
  --prompt <设计提示> \
  [--provider dummy|openai] \
  [--out <输出文件>]

# 示例
uv run python -m agent_maker.cli design \
  --prompt "创建一个代码审查 Agent，能搜索代码、读取文件、运行测试" \
  --provider openai \
  --out code_reviewer_spec.json
```

### `scaffold` - 根据规范生成项目

```bash
uv run python -m agent_maker.cli scaffold \
  --spec <规范文件> \
  [--dest <目标目录>]

# 示例
uv run python -m agent_maker.cli scaffold \
  --spec code_reviewer_spec.json \
  --dest agents/code_reviewer
```

### `run` - 运行内置最小 Agent

```bash
uv run python -m agent_maker.cli run \
  --task <任务描述> \
  [--max-steps <最大步数>]

# 示例
uv run python -m agent_maker.cli run \
  --task "创建三个待办事项并写入 tasks.txt" \
  --max-steps 10
```

---

## 配置选项

### 环境变量

复制 `.env.example` 到 `.env` 并配置：

```bash
# OpenAI Provider 配置（可选）
OPENAI_API_KEY=sk-...
OPENAI_BASE_URL=https://api.openai.com/v1  # 可选，支持自定义端点
OPENAI_MODEL=gpt-4o-mini                   # 可选，默认 gpt-4o-mini

# Agent Maker 运行时配置
AGENT_MAKER_PRIVACY=standard               # off | standard | strict
AGENT_MAKER_TRACE_ENABLED=true             # 是否启用 trace 输出
AGENT_MAKER_REDACT_PLACEHOLDER=***         # 敏感数据替换符
AGENT_MAKER_MAX_VALUE_LEN=2000             # 大值截断长度
```

### 隐私级别说明

- **`off`** - 不做任何 redact，保存完整数据
- **`standard`**（默认）- 截断大值，mask 敏感键（api_key, token, password 等）
- **`strict`** - 完全 mask，模型输出省略，文件内容隐藏

---

## 项目结构

```
agent_maker/
├── agent_maker/              # 核心库
│   ├── cli.py               # CLI 入口
│   ├── spec.py              # Agent 规范定义
│   ├── scaffold.py          # 脚手架生成器
│   └── core/
│       ├── agent.py         # Agent 执行循环
│       ├── state.py         # 状态管理
│       ├── tools.py         # 工具系统
│       ├── llm.py           # LLM Provider
│       ├── config.py        # 配置管理
│       └── runner.py        # 运行器
├── agents/                   # 生成的 Agent 项目
│   └── demo_agent/
│       ├── agent.json       # Agent 配置
│       └── main.py          # 可执行脚本
├── runs/                     # 运行 trace 输出
│   └── <run_id>/
│       └── trace.jsonl      # JSONL 格式 trace
├── tests/                    # 单元测试
├── pyproject.toml           # 项目配置
└── README.md                # 本文件
```

---

## Agent 输出格式

Agent 每一步的输出遵循以下 JSON 格式：

```json
{
  "thought": "我需要先创建一个待办事项",
  "plan": [
    "创建待办事项",
    "写入文件",
    "返回结果"
  ],
  "tool": {
    "name": "todo",
    "args": {
      "action": "add",
      "text": "完成文档"
    }
  }
}
```

**字段说明**：
- `thought` - Agent 的思考过程（可选）
- `plan` - 任务计划列表（可选，会被记录和追踪）
- `tool` - 工具调用（可选，与 `final` 二选一）
- `final` - 最终答案（可选，表示任务完成）

---

## 高级用法

### 使用不同的 Provider

```python
# 在生成的 Agent 中使用 OpenAI
python agents/my_agent/main.py \
  --task "你的任务" \
  --provider openai

# 使用 Dummy Provider（离线开发）
python agents/my_agent/main.py \
  --task "你的任务" \
  --provider dummy
```

### 自定义工具白名单

修改 Shell 工具的允许命令列表：

```python
# 在 agent_maker/core/tools.py 中
ALLOWED_COMMANDS = ["echo", "ls", "pwd", "date", "cat"]
```

### 查看 Trace 日志

```bash
# Trace 以 JSONL 格式保存
cat runs/<run_id>/trace.jsonl | jq .

# 查看最新运行
cat runs/$(ls -t runs/ | head -1)/trace.jsonl | jq .
```

---

## 测试

运行单元测试：

```bash
# 使用 Make
make test

# 或直接使用 Python
python -m unittest discover -s tests -p "test_*.py"

# 使用 uv
uv run python -m unittest discover -s tests
```

---

## 设计理念

### 零依赖核心
Agent Maker 的核心完全基于 Python 标准库，无需安装任何第三方包。OpenAI 等 Provider 仅在需要时作为可选依赖安装。

### 工具协议
所有工具使用统一的 JSON Schema 描述参数，调用经过安全网关验证。

### 规划与执行
Agent 可以维护计划（Plan）和待办列表（TODO），支持"思考-规划-行动-反思"循环。

### 可观测性
每次运行生成完整的 JSONL trace，包括所有消息、工具调用和状态变化，支持事后分析和调试。

### 安全优先
- 文件系统操作限制在工作区内（路径越界检测）
- Shell 命令白名单机制
- 敏感数据自动 redact
- 超时保护

---

## 使用场景

- **本地 AI 工具开发** - 无需联网即可开发和测试
- **Agent 原型设计** - 快速验证 Agent 想法
- **任务自动化** - 文件管理、代码搜索、测试运行
- **代码辅助** - 代码审查、重构建议
- **学习研究** - 理解 Agent 架构和最佳实践

---

## 常见问题

### Q: 为什么使用 DummyProvider？
**A:** DummyProvider 允许你在没有 API Key 的情况下开发和测试 Agent 逻辑，适合离线开发和演示。

### Q: 如何添加自定义工具？
**A:** 在 `agent_maker/core/tools.py` 中定义新的 `Tool` 实例，包括 name、description、schema 和 handler 函数。

### Q: Trace 文件太大怎么办？
**A:** 设置 `AGENT_MAKER_PRIVACY=strict` 减少输出，或设置 `AGENT_MAKER_TRACE_ENABLED=false` 禁用 trace。

### Q: 支持其他 LLM 吗？
**A:** 可以通过实现 `ProviderBase` 接口添加新的 Provider（如 Anthropic、本地模型等）。

---

## 贡献

欢迎提交 Issue 和 Pull Request！请确保：
1. 运行测试并通过：`make test`
2. 保持代码风格一致
3. 更新相关文档

---

## 许可证

本项目示例代码供学习和开发使用。如需开源发布，请添加合适的 LICENSE 文件。

---

## 相关文档

- [AGENTS.md](AGENTS.md) - AI Agent 开发指南
- [pyproject.toml](pyproject.toml) - 项目配置

---

<div align="center">

**Happy Agent Building!** 🤖

</div>
