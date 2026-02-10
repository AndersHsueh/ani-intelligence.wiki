# ALICE Wiki 首页

**ALICE** (AI Language Command-line Interface & Executive) 是一个现代化的 AI 驱动的 CLI 助手，完整支持函数调用功能。

[![版本](https://img.shields.io/badge/version-0.2.0-blue.svg)](https://github.com/AndersHsueh/Alice)
[![协议](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)

> 📖 **其他语言**: [English](Home-en) | 中文 | [日本語](Home-ja)

## 🚀 快速开始

- **[安装指南](Installation-zh)** - 如何安装 ALICE
- **[快速入门](Quick-Start-zh)** - 5 分钟上手
- **[配置说明](Configuration)** - 配置 ALICE 满足您的需求

## 📚 文档

### 用户指南
- **[工具系统](Tool-System)** - 理解函数调用工具
- **[可用工具](Available-Tools)** - 7 个内置工具详解

### 配置
- **[配置文件](Configuration)** - 完整的 settings.jsonc 参考

### 高级
- **[危险命令](Dangerous-Commands)** - 安全功能说明
- **[故障排除](Troubleshooting)** - 常见问题和解决方案

## 🔧 v0.2.0 新功能

### 函数调用工具系统
ALICE 现在支持完整的函数调用功能：

- ✅ **7 个内置工具** - 文件操作、系统信息、命令执行
- ✅ **智能工具选择** - AI 自动选择合适的工具
- ✅ **实时状态** - 查看工具执行进度
- ✅ **安全优先** - 危险命令需要确认
- ✅ **跨平台** - 支持 Windows、macOS 和 Linux

### 示例
```bash
> You: 现在几点了？

[⏰ getCurrentDateTime] 执行中...
[✅ getCurrentDateTime] 成功

Alice: 现在是 2026 年 2 月 10 日，星期二，下午 3:15。
时区：Asia/Shanghai (UTC+8)

> You: 这个项目有多少个 TypeScript 文件？

[🔍 searchFiles] 搜索 **/*.ts
[✅ searchFiles] 找到 25 个文件

Alice: 这个项目包含 25 个 TypeScript 文件，包括：
- src/index.ts
- src/cli/app.tsx
- src/core/llm.ts
...
```

## ✨ 主要特性

- **🤖 对话式 AI** - 自然语言交互界面
- **🔧 函数调用** - 执行真实世界的任务
- **🛠️ 7 个内置工具** - 文件系统、Git、命令等
- **🛡️ 安全执行** - 危险命令保护
- **⚡ 流式响应** - 实时渲染响应
- **🌐 跨平台** - Windows、macOS、Linux
- **🏠 本地 LLM 支持** - 支持 LM Studio 离线运行

## 📦 安装

### 快速安装 (npm)

```bash
npm install -g alice-cli
alice
```

### 从源码安装

```bash
git clone https://github.com/AndersHsueh/Alice.git
cd Alice
npm install
npm run dev
```

[查看详细安装指南 →](Installation-zh)

## 🛠️ 可用工具

ALICE 内置 7 个跨平台工具：

| 工具 | 类别 | 描述 |
|------|------|------|
| **readFile** | 文件系统 | 读取文件内容 |
| **listFiles** | 文件系统 | 列出目录内容 |
| **searchFiles** | 文件系统 | 按模式搜索文件 |
| **getCurrentDirectory** | 工作区 | 获取当前工作目录 |
| **getGitInfo** | 工作区 | 获取 Git 仓库信息 |
| **getCurrentDateTime** | 系统 | 获取当前日期和时间 |
| **executeCommand** | 系统 | 执行 shell 命令 ⚠️ |

⚠️ = 危险操作需要用户确认

[查看所有工具的详细文档 →](Available-Tools)

## 📖 学习资源

### 新手入门
1. **[安装 ALICE](Installation-zh)** - 在您的系统上安装
2. **[快速入门](Quick-Start-zh)** - 第一次对话
3. **[配置说明](Configuration)** - 自定义设置

### 深入了解
- **[工具系统](Tool-System)** - 工具如何工作
- **[危险命令](Dangerous-Commands)** - 安全机制
- **[开发指南](Development-Guide)** - 贡献代码

### 遇到问题？
- **[常见问题](FAQ-zh)** - 常见问题解答
- **[故障排除](Troubleshooting)** - 常见错误和解决方案
- **[GitHub Issues](https://github.com/AndersHsueh/Alice/issues)** - 报告 bug

## 🔗 链接

- **GitHub**: https://github.com/AndersHsueh/Alice
- **问题反馈**: https://github.com/AndersHsueh/Alice/issues
- **讨论区**: https://github.com/AndersHsueh/Alice/discussions
- **最新版本**: [v0.2.0](https://github.com/AndersHsueh/Alice/releases/tag/v0.2.0)

## 📄 许可证

MIT 许可证 - 详见 [LICENSE](https://github.com/AndersHsueh/Alice/blob/master/LICENSE)

---

**准备好开始了吗？** → [安装指南](Installation-zh) | [快速入门](Quick-Start-zh)
