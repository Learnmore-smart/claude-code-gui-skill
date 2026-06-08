# Claude Code GUI - Skill Blueprint

[English](#english) | [简体中文](#简体中文)

---

## English

### Overview
This repository contains a comprehensive **Agent Skill Blueprint (`Claude-Code-GUI-skill.md`)** designed to guide AI coding assistants (like Claude, Antigravity, or other LLMs) in building a fully-featured, modern Windows desktop GUI wrapper for Anthropic's **Claude Code CLI** (`claude`).

By feeding this skill file to an AI agent, you can automatically scaffold, build, and package a native Windows application that transforms the terminal-based Claude Code experience into a polished, modern developer dashboard.

### Core Features Outlined in the Blueprint
1. **PTY Terminal Backend:** Seamless bridge to the official `claude` CLI via `node-pty` using ConPTY on Windows 10/11.
2. **AI Stream Parser:** Real-time ANSI-to-structured parser that isolates Claude's `<thinking>` blocks, `/` commands, progress statuses, and proposed code changes.
3. **Interactive Chat View:** Modern chat interface rendering markdown, collapsible reasoning (thinking budget), and a stop/interrupt generation button.
4. **Command Palette:** Quick-trigger popup for Claude Code commands (e.g., `/edit`, `/clear`, `/compact`, `/cost`).
5. **Conversation Database:** SQLite-backed persistence for chat history, categorization, drag-and-drop groups, and debounced global search.
6. **Workspace Integration:** Tree-view file explorer and a visual Side-by-Side Diff Viewer with interactive Accept/Reject actions for Claude's proposed code modifications.
7. **Token & Cost HUD:** Real-time token tracking and cost estimation based on active models.

### How to Use This Skill
You can copy or reference [Claude-Code-GUI-skill.md](file:///d:/Noah/文档/Coding/1. Skills/claude-code-gui/Claude-Code-GUI-skill.md) when working with AI coding tools. 
Example instructions for your agent:
> *"Read the `Claude-Code-GUI-skill.md` file in this directory and execute Phase 1 to scaffold the project."*

---

## 简体中文

### 项目概述
本仓库包含一份完整的 **AI 代理技能蓝图 (`Claude-Code-GUI-skill.md`)**，旨在指导 AI 编程助手（如 Claude、Antigravity 或其他大语言模型）构建一个功能完备的、现代化的 Windows 桌面 GUI 客户端，用于包装 Anthropic 官方的 **Claude Code 命令行工具 (CLI)**。

通过将此技能定义文件提供给 AI 代理，您可以自动生成、开发并打包一个原生的 Windows 应用程序，将基于终端的 Claude Code 体验转化为精致、现代的开发者控制面板。

### 蓝图中规划的核心功能
1. **PTY 终端后端：** 在 Windows 10/11 上通过 `node-pty` (ConPTY) 完美对接官方 `claude` CLI，实现双向输入输出桥接。
2. **AI 流式解析器：** 实时解析 ANSI 转义序列，将 Claude 的思考块 (`<thinking>`)、斜杠命令 (`/`)、进度状态和文件更改提案分离并结构化。
3. **交互式聊天视图：** 现代化的对话界面，支持 Markdown 渲染、折叠式推理过程（可调节思考预算）和一键中断/停止生成。
4. **命令面板：** 在输入框输入 `/` 时触发的快速命令弹出菜单（例如 `/edit`, `/compact`, `/cost` 等）。
5. **对话管理数据库：** 基于 SQLite (`better-sqlite3`) 的历史记录持久化，支持分组拖拽、归档以及防抖全局文本搜索。
6. **工作区集成：** 树状文件浏览器，以及支持一键“接受/拒绝”代码更改的侧边双栏 Diff 比较器。
7. **Token 与成本悬浮窗：** 实时计算输入/输出 Token 数，并根据当前模型估算 API 费用。

### 如何使用此技能
在与 AI 编程工具协同开发时，您可以直接将 [Claude-Code-GUI-skill.md](file:///d:/Noah/文档/Coding/1. Skills/claude-code-gui/Claude-Code-GUI-skill.md) 作为上下文喂给 AI。
您可以对 AI 代理下达如下指令：
> *“请阅读当前目录下的 `Claude-Code-GUI-skill.md` 文件，并执行 Phase 1 以初始化项目结构。”*
