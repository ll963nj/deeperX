# deeperX

[English](#english) · [中文](#中文)

## English

deeperX is an on-device AI agent for Android, built with Kotlin and Jetpack Compose. It offers two ways of working: everyday conversation for questions and lightweight tasks, and an engineering mode for programming work — it first searches GitHub for existing open-source solutions and evaluates their licenses, then decides whether to reuse or build from scratch, and finally generates code and verifies it with tests.

The app embeds a Python 3.11 runtime, can operate the phone at shell level through Shizuku, and provides long-term memory and tool-call auditing. Model access uses OpenAI-compatible and Anthropic protocols, configured by the user.

[![Platform](https://img.shields.io/badge/Platform-Android-green.svg)](#download)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF.svg)](#tech-stack)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB.svg)](#tech-stack)
[![Status](https://img.shields.io/badge/Status-Actively%20developed-brightgreen.svg)](#notes)

### Features

- **Everyday conversation**: Q&A, writing and information tasks, with tools for file operations, shell execution and system status
- **Engineering mode**: a complete pipeline for programming tasks — open-source scouting, license evaluation, reuse/build decisions, code generation and test verification
- **GitHub integration**: OAuth device-flow sign-in, repository search and code reuse
- **License gate**: reuse follows each repository's license; sources and notices are archived with the project
- **Phone control**: shell-level commands and file access through Shizuku (UID 2000), no root required
- **Plugin skills**: read plugin skill docs on demand and run plugin scripts with safety confirmation
- **Embedded Python**: Chaquopy Python 3.11 with the standard library, no Termux needed
- **Long-term memory**: Room database with FTS full-text search, retained across sessions
- **Tool auditing**: every tool call is logged; sensitive actions require confirmation first
- **Secure key storage**: API keys and GitHub tokens encrypted with Android Keystore
- **Multiple model profiles**: OpenAI-compatible and Anthropic endpoints, with automatic model detection

### Two modes

#### Everyday conversation

A general assistant mode, conversation first and tools on hand. Beyond answering questions, it can operate files, run shell commands and read device status, then briefly report the result. Without a model API configured, local commands such as `/sh`, `/ls`, `/device` and `/storage` are still available.

#### Engineering mode

Engineering mode handles programming tasks through a fixed pipeline with a hard gate:

```text
Planning → GitHub scouting → Candidate search → License & maintenance review
        → Reuse/build decision → Code generation → Unit tests → Fix loop → Delivery
```

1. **Planning**: break the request into ordered implementation steps.
2. **Open-source scouting**: judge task difficulty and reuse value, generate search terms and query GitHub.
3. **License review**: evaluate each candidate's license and maintenance state. Permissive licenses may be reused with notices retained; weak copyleft is integrated as a separate module; strong copyleft code is not copied, only its design is referenced; repositories without a license are never copied automatically.
4. **Reuse/build decision**: every module gets an explicit decision. Reused code is shallow-cloned and its core algorithm ported into a clean Python standard-library module, with sources and licenses recorded in `THIRD_PARTY_NOTICES.md` and archived under `THIRD_PARTY_LICENSES/`.
5. **Hard gate**: no code is written before search and review are complete. Skipping the search after a GitHub failure requires explicit user approval and is written to the audit log.
6. **Code and tests**: generates a complete Python project (`src/solution.py` and `tests/test_solution.py`) with at least five real assertions; placeholder implementations and weakening tests to pass are not allowed.
7. **Fix loop**: when tests fail, it locates the problem from the real logs, fixes it and re-runs until the result is verifiable.

In short: everyday conversation is an assistant with tools; engineering mode is a software delivery pipeline with license review and test verification.

### Phone control

Through Shizuku, deeperX gains shell-level capabilities without root: running commands, browsing and editing files, and reading system status. The app includes a Shizuku setup guide; chat and everyday Q&A work without it. All tool calls are audit-logged, and sensitive actions ask for confirmation first.

### Data and memory

Sessions, messages, projects, tasks and audit records are stored locally in a Room database. Long-term memory uses FTS full-text search for cross-session recall. Model profiles support multiple configurations over OpenAI-compatible and Anthropic protocols; enter an endpoint and key to test the connection and detect available models. API keys and tokens are encrypted with Android Keystore.

### Tech stack

| Area | Technology |
|---|---|
| UI | Kotlin, Jetpack Compose, Material 3 |
| Data | Room (sessions, messages, memory FTS, projects, tasks, audit) |
| Python | Embedded Python 3.11 via Chaquopy |
| Git | JGit, GitHub OAuth device flow |
| Phone control | Shizuku UserService (shell UID 2000) |
| Background | Foreground service, battery-optimization exemption guidance |
| Architectures | arm64-v8a, x86_64 |

### Download

Download the latest APK from [Releases](../../releases) and allow installation from unknown sources. The package is about 35 MB.

On first use, open Settings → Model & API, enter an OpenAI-compatible or Anthropic endpoint and key, and tap Test Connection. Phone control is optional: activate Shizuku following the in-app guide to enable it.

### Roadmap

- A more complete local runtime environment
- Accessibility-based screen reading and UI control
- Remote session takeover (SSH / remote hosts)
- A richer plugin and skill ecosystem
- In-app updates

### Notes

- The project is under active development; features and UI may change between versions.
- Model usage is billed by the API provider you configure; the app itself provides no model quota.
- Shizuku grants elevated access; enable it only on devices you trust and watch the confirmation prompts.
- Open-source code referenced in engineering mode follows each repository's license, with sources and notices archived alongside the project.

---

## 中文

deeperX 是一款 Android 本地 AI Agent 应用，使用 Kotlin 与 Jetpack Compose 开发。它提供两种工作方式：日常对话用于问答和轻量任务处理，工程模式用于编程任务——先检索 GitHub 上的开源方案并评估许可证，再决定复用还是自研，最后生成代码并运行测试验证。

应用内置 Python 3.11 运行时，可通过 Shizuku 获得 Shell 级别的手机操作能力，并提供长期记忆和工具调用审计。模型接口支持 OpenAI 兼容与 Anthropic 两种协议，由用户自行配置。

[![Platform](https://img.shields.io/badge/Platform-Android-green.svg)](#下载)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF.svg)](#技术栈)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB.svg)](#技术栈)
[![Status](https://img.shields.io/badge/状态-持续更新中-brightgreen.svg)](#说明)

## 功能概览

- **日常对话**：问答、写作与信息处理，可调用工具操作文件、执行 Shell、读取系统状态
- **工程模式**：面向编程任务的完整流水线，包含开源侦察、许可证评估、复用/自研决策、代码生成与测试验证
- **GitHub 集成**：OAuth 设备码登录，仓库检索与代码借鉴
- **许可证门禁**：按许可证类型决定复用方式，来源与声明随项目归档
- **手机操控**：通过 Shizuku 以 Shell（UID 2000）权限执行命令和文件操作，免 Root
- **插件技能**：按需读取插件技能说明，可执行插件自带脚本，带安全确认
- **内置 Python**：Chaquopy 嵌入式 Python 3.11，标准库可直接使用，无需 Termux
- **长期记忆**：基于 Room 与 FTS 全文检索的记忆系统，跨会话保留
- **工具审计**：工具调用全程记录，敏感操作执行前需确认
- **密钥安全存储**：API Key 与 GitHub Token 使用 Android Keystore 加密
- **多模型配置**：OpenAI 兼容与 Anthropic 接口，多档案管理，自动识别模型

## 两种模式

### 日常对话

通用助手模式，以对话为主、工具为辅。除了回答问题，还可以操作手机文件、执行 Shell 命令、读取设备状态，完成后简要汇报结果。未配置模型 API 时，可使用本地命令 `/sh`、`/ls`、`/device`、`/storage`。

### 工程模式

工程模式处理编程任务，流程固定且带有门禁：

```text
任务规划 → GitHub 开源侦察 → 候选仓库检索 → 许可证与维护度评估
        → 复用/自研决策 → 代码生成 → 单元测试 → 失败修复 → 交付
```

1. **任务规划**：将需求拆解为有序的实现步骤。
2. **开源侦察**：判断任务难度与借鉴价值，生成检索词并搜索 GitHub 候选仓库。
3. **许可证评估**：逐仓库评估许可证与维护状态。宽松许可证可直接复用并保留声明；弱 Copyleft 以独立模块方式集成；强 Copyleft 不复制代码，仅参考设计；无许可证的仓库不自动复制源码。
4. **复用/自研决策**：每个模块明确判定复用或自研。复用时浅克隆仓库，将核心算法移植为独立的 Python 标准库模块，来源与许可证记录在 `THIRD_PARTY_NOTICES.md`，并归档至 `THIRD_PARTY_LICENSES/`。
5. **强制门禁**：未完成检索与评估前不开始编写代码。如 GitHub 检索失败，跳过该环节需要用户明确批准，并写入审计记录。
6. **代码与测试**：生成完整的 Python 项目（`src/solution.py` 与 `tests/test_solution.py`），测试包含至少 5 个真实断言，不允许占位实现或通过删减断言使测试通过。
7. **失败修复**：测试未通过时，根据实际日志定位问题、修改并重新运行，直至结果可验证。

两种模式的区别在于：日常对话是助手加工具，工程模式是一条带许可证审查和测试验证的软件交付流水线。

## 手机操控

通过 Shizuku 通道，deeperX 可在免 Root 的情况下获得 Shell 级能力，包括执行命令、浏览与读写文件、读取系统状态。应用内提供 Shizuku 连接引导；未启用时不影响聊天与日常问答。所有工具调用均记录审计日志，敏感操作执行前会请求确认。

## 数据与记忆

会话、消息、项目、任务与审计记录均保存在本地 Room 数据库中。长期记忆使用 FTS 全文检索，支持跨会话召回。模型 API 档案支持多配置切换，接口支持 OpenAI 兼容与 Anthropic 协议，填写地址与密钥后可测试连接并自动识别可用模型。API Key 与 Token 使用 Android Keystore 加密存储。

## 技术栈

| 部分 | 技术 |
|---|---|
| 界面 | Kotlin、Jetpack Compose、Material 3 |
| 数据 | Room（会话、消息、记忆 FTS、项目、任务、审计） |
| Python | Chaquopy 内置 Python 3.11 |
| Git | JGit、GitHub OAuth 设备码登录 |
| 手机操控 | Shizuku UserService（Shell UID 2000） |
| 后台运行 | 前台服务、电池优化豁免引导 |
| 支持架构 | arm64-v8a、x86_64 |

## 下载

在 [Releases](../../releases) 页面下载最新 APK，安装时允许未知来源即可，安装包约 35MB。

首次使用时，在「设置 → 模型与 API」中填写 OpenAI 兼容或 Anthropic 接口地址与密钥，点击「测试连接」完成配置。手机操控为可选项，按应用内引导激活 Shizuku 后启用。

## 路线图

- 更完整的本地运行环境
- 无障碍读屏与界面操控
- 远程会话接管（SSH / 远程主机）
- 更丰富的插件与技能生态
- 应用内更新

## 说明

- 项目仍在持续更新，功能与界面可能随版本调整。
- 模型请求由用户配置的 API 提供方计费，应用本身不提供模型额度。
- Shizuku 权限较高，建议仅在可信设备上启用，并留意工具确认提示。
- 工程模式引用开源代码时遵守各仓库许可证，来源与声明随项目一同归档。
