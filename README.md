# PhoneIDE

轻量级移动端 Web IDE —— 代码编辑 · 文件管理 · Git 操作 · AI 编程助手

[![Download](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-%E6%9C%80%E6%96%B0%E7%89%88-blue)](https://github.com/samaidev/ide_r/releases/latest)
[![PyPI](https://img.shields.io/pypi/v/phoneide)](https://pypi.org/project/phoneide/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Termux-green)](#-下载)

---

## 简介 / Overview

PhoneIDE 是一个轻量级移动端 Web IDE，基于 Python Flask 后端 + CodeMirror 5 前端，提供完整的代码编辑、文件管理、Git 操作、代码运行、AI 编程助手等功能。本仓是**公开发布仓**，只提供安装方法与成品下载；项目源码与开发请见内部仓库。

PhoneIDE is a lightweight mobile web IDE for Termux/Ubuntu environments. This is the **release-only repository**: binaries and install instructions live here, development happens internally.

## 主要功能 / Key Features

- **代码编辑器** — CodeMirror 5 内核，支持 30+ 种语言语法高亮、自动补全、括号匹配、代码折叠
- **文件管理** — 完整的文件/目录浏览、上传、下载、重命名、删除
- **Git 操作** — 内置 Git 可视化操作，支持 commit / push / pull / branch 管理
- **代码运行** — 在线运行 Python / Shell / Node.js 等多种语言
- **AI 编程助手** — 集成 AI 代码补全与对话式编程辅助
- **多平台支持** — Windows / macOS / Linux / Termux 全平台覆盖
- **Android APK** — 可打包为 Android 应用，手机上直接使用

## 安装 / Install

### 方式一：pip（推荐）

```bash
pip install phoneide
```

安装后运行：

```bash
phoneide          # 默认 Web UI :12345，浏览器打开 http://localhost:12345
```

### 方式二：一键脚本

| 平台 | 命令 |
|------|------|
| Linux / macOS / Termux | `curl -fsSL https://phoneide.samai.cc/install.sh \| bash` |
| Windows (PowerShell) | `irm https://phoneide.samai.cc/install.ps1 \| iex` |

### 方式三：直接下载引导脚本

Linux / macOS 用户可直接下载 Releases 里的 `phoneide-linux-*` / `phoneide-darwin-*` 引导脚本，
赋权后运行（自动安装运行时并启动 Web UI）：

```bash
chmod +x phoneide-linux-amd64 && ./phoneide-linux-amd64
```

## 下载 / Download

**👉 [点击下载最新版](https://github.com/samaidev/ide_r/releases/latest)**

| 平台 | 文件 |
|------|------|
| Windows x86_64 | `phoneide-windows-amd64.exe` |
| Linux x86_64 | `phoneide-linux-amd64`（引导脚本） |
| Linux ARM64 | `phoneide-linux-arm64`（引导脚本） |
| macOS Apple Silicon | `phoneide-darwin-arm64`（引导脚本） |

> Windows exe 为免安装独立版，下载后直接运行；Linux/macOS 为引导脚本，
> 会自动创建 venv 并从 PyPI 安装运行时。

<!-- SAMAI-CI-RELEASES-START -->
## 📜 All Versions
- [v1.2.66](https://github.com/samaidev/ide_r/releases/tag/v1.2.66) (2026-12-11)
- [SamIDE v1.2.65](https://github.com/samaidev/ide_r/releases/tag/v1.2.65) (2026-12-11)
- [SamIDE v1.2.64](https://github.com/samaidev/ide_r/releases/tag/v1.2.64) (2026-12-11)
- [SamIDE v1.2.63](https://github.com/samaidev/ide_r/releases/tag/v1.2.63) (2026-12-09)
- [](https://github.com/samaidev/ide_r/releases/tag/v1.2.62) (2026-12-08)
- [](https://github.com/samaidev/ide_r/releases/tag/v1.2.61) (2026-12-06)
<!-- SAMAI-CI-RELEASES-END -->

## 链接 / Links

- **官网 Website**: [phoneide.samai.cc](https://phoneide.samai.cc)
- **在线试用 Demo**: [ide.aitun.cc](https://ide.aitun.cc)
- **PyPI**: [phoneide](https://pypi.org/project/phoneide/)

## 许可证 / License

专有软件，仅提供二进制分发。Proprietary software — binary distribution only.

---

联系方式 Contact: admin@samai.cc
