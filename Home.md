# Welcome to ALICE Wiki

**ALICE** (AI Language Command-line Interface & Executive) is a modern AI-powered CLI assistant with complete Function Calling support.

[![Version](https://img.shields.io/badge/version-0.2.0-blue.svg)](https://github.com/AndersHsueh/Alice)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)

## 🚀 Quick Start

- **[Installation Guide](Installation)** - How to install ALICE
- **[Quick Start](Quick-Start)** - Get started in 5 minutes
- **[Configuration](Configuration)** - Configure ALICE for your needs

## 📚 Documentation

### User Guides
- **[Basic Usage](Basic-Usage)** - Learn the basics
- **[Commands Reference](Commands-Reference)** - All available commands
- **[Tool System](Tool-System)** - Understanding Function Calling tools
- **[Available Tools](Available-Tools)** - 7 builtin tools explained

### Configuration
- **[Settings File](Settings-File)** - Complete settings.jsonc reference
- **[Model Configuration](Model-Configuration)** - Configure LLM models
- **[Environment Variables](Environment-Variables)** - Using env vars safely

### Advanced
- **[Dangerous Commands](Dangerous-Commands)** - Safety features explained
- **[Multi-Model Setup](Multi-Model-Setup)** - Configure multiple LLM backends
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## 🔧 What's New in v0.2.0

### Function Calling Tool System
ALICE now supports complete Function Calling capabilities:

- ✅ **7 Builtin Tools** - File operations, system info, command execution
- ✅ **Smart Tool Selection** - AI automatically chooses the right tool
- ✅ **Real-time Status** - See tool execution progress
- ✅ **Safety First** - Dangerous commands require confirmation
- ✅ **Cross-platform** - Works on Windows, macOS, and Linux

### Example
```bash
> You: What time is it?

[⏰ getCurrentDateTime] Executing...
[✅ getCurrentDateTime] Success

Alice: It's February 10, 2026, 10:10 PM, Tuesday.
```

[Read the full release notes →](https://github.com/AndersHsueh/Alice/blob/master/RELEASE_v0.2.0.md)

## 🆘 Getting Help

- **[FAQ](FAQ)** - Frequently asked questions
- **[Troubleshooting](Troubleshooting)** - Fix common problems
- **[GitHub Issues](https://github.com/AndersHsueh/Alice/issues)** - Report bugs or request features

## 🤝 Contributing

Interested in contributing? Check out:
- **[Development Guide](Development-Guide)** - Set up development environment
- **[Architecture](Architecture)** - Understand ALICE's architecture
- **[Contributing Guidelines](https://github.com/AndersHsueh/Alice/blob/master/CONTRIBUTING.md)** - How to contribute

## 📄 License

ALICE is open-source software licensed under the MIT License.

---

<div align="center">
Made with ❤️ by Anders | <a href="https://github.com/AndersHsueh/Alice">GitHub Repository</a>
</div>