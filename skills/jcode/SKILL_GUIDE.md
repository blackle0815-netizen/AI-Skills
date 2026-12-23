# jcode 技能指南

**原仓库**: https://github.com/1jehuang/jcode  
**官网**: https://jcode.sh/  
**星数**: ~24k  
**语言**: Rust  
**许可**: MIT

## 简介

jcode 是高性能编码 Agent Harness，专为多 Agent 并行开发工作流设计。极低内存占用（额外会话仅几 MB），快速启动，支持 Swarm 协同、自开发模式、MCP、多模型提供商。

## 安装

```bash
# macOS & Linux
curl -fsSL https://jcode.sh/install | bash

# Windows 11 (PowerShell)
irm https://jcode.sh/install.ps1 | iex
```

或源码：
```bash
git clone https://github.com/1jehuang/jcode.git
cd jcode
cargo build --release
```

## 主要功能

- **Swarm**: 多个 Agent 在同一仓库协同，自动冲突检测通知
- **Self-Dev Mode**: Agent 可修改自己的源码并热重载
- **低内存**: 可同时跑 20+ Agent
- 支持 Claude OAuth、OpenAI Codex、本地模型等
- Skills 系统：~/.jcode/skills/ 放入 SKILL.md 自动加载

## 使用建议

适合编码重、多任务并行、长期仓库维护的 Agent。

建议分配给：编码 Agent、多 Agent 工作流专家。
