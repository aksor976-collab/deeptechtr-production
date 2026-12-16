<div align="center">

<img src="app/src/main/res/drawable/deeptechtr_logo.png" alt="Antigrav App Icon" width="120">

# Antigrav

**Mobile AI Coding Studio by DeepTechTR Production**

*A complete AI-powered software development environment, Linux terminal, code editor, and autonomous agent workspace — engineered to run natively on Android.*

[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B%20(arm64--v8a)-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/aksor976-collab/deeptechtr-production)
[![Kotlin](https://img.shields.io/badge/UI-Kotlin%20%2B%20Jetpack%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Bridge](https://img.shields.io/badge/Bridge-Go%201.23-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![Version](https://img.shields.io/badge/Version-1.0.0-0EA5E9?style=flat-square)](version.json)
[![License](https://img.shields.io/badge/License-GPLv3-blue?style=flat-square)](LICENSE)

[Releases](https://github.com/aksor976-collab/deeptechtr-production/releases) · [Changelog](CHANGELOG.md) · [Plugin SDK](extension_docs/README.md) · [Support DeepTechTR](https://buymeacoffee.com/yigitbaba9r)

<br>

[![Support DeepTechTR Production](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DeepTechTR%20Production-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/yigitbaba9r)

<br>

<img src="docs/readme/hero_antigrav.png" alt="Antigrav — Mobile AI Coding Studio on Android" width="100%">

</div>

---

## Why Antigrav?

**Antigrav** transforms your Android smartphone into a full-featured, zero-compromise AI software engineering workstation. Instead of relying on remote web shells or limited mobile editors, Antigrav runs a native Linux userspace, a high-performance Go agent bridge, and a touch-optimized Jetpack Compose IDE directly on your device.

- **Package ID:** `ai.dtprotr` (Release) / `ai.dtprdev` (Debug)
- **Version:** `1.0.0`
- **Brand:** DeepTechTR Production (`deeptechtr.support@gmail.com`)

---

## Core Capabilities

### Multi-Agent AI Workspace
Run industry-leading coding agents side-by-side inside a unified, streaming chat interface with live diffs, tool approval cards, plan mode, subagents, token/cost tracking, and slash commands:

| Agent | Highlights |
| :--- | :--- |
| **Antigravity (`agy`)** | Google's agentic CLI with live quota tracking, security presets, and cloud agents. |
| **Claude Code (`claude`)** | Anthropic's coding CLI plus OpenRouter, Kimi, DeepSeek, and GLM support via your own API keys. |
| **OpenCode** | Open-source agent supporting 200+ providers, local Ollama/LM Studio models, and free tiers. |
| **Codex (`codex`)** | OpenAI's coding CLI with plan mode, `/review`, and queued execution. |
| **DeepSeek Harness (`dsh`)** | Multi-provider harness with OpenAI, Anthropic, and Gemini compatible endpoints. |
| **On-Device Models** | Chat and code completely offline using local models running on your phone's GPU. |

---

### Native Linux & Mobile Development
- **Native Linux Terminal:** Full `pkg` package manager with Python, Node.js, Git, Go, and native binaries — no root and no `proot` overhead.
- **Touch-Friendly Code Editor & Git:** Syntax highlighting, inline diffs, staging, commit, pull, push, and GitHub authentication.
- **Integrated Browser & Automation:** Preview local web apps live, or let AI agents inspect and drive pages with Playwright and Puppeteer.
- **Build Android Apps On-Device:** Develop Kotlin/Compose, Flutter, and React Native projects directly from your phone.
- **Project Checkpoints:** Automatic snapshot before every agent turn so you can roll back any change instantly.

---

### Agent Tools, MCP & Extensibility
- **Built-in MCP Servers:** Grant agents instant access to the terminal, browser, filesystem, notes, themes, and Android automation.
- **Plugins & Skills:** Extend agents with custom tools and workflows via ZIP archives or Git repositories ([Plugin SDK](extension_docs/README.md)).
- **Android Automation:** Accessibility-powered screen reading, tapping, swiping, and typing for end-to-end mobile testing.
- **Network Interceptor:** Inspect, modify, and replay HTTP/HTTPS traffic directly from the app.
- **Private Space:** Encrypted vault for API keys, passwords, and 2FA secrets — isolated from AI agents.

---

### Voice, Personalization & Remote Workflows
- **Jarvis Voice Mode:** Control your workspace hands-free and delegate long-running tasks even with the screen off.
- **Teams & Shared Memory:** Coordinate multiple specialized AI agents with shared global context and persistent memory.
- **Custom Themes & Floating Chat:** Light, dark, and custom wallpaper themes, plus floating overlay chat and home-screen widgets.
- **Server Mode:** Run the Go bridge on your own Linux VPS so agents keep working continuously in the background ([Remote Server Guide](docs/remote-server.md)).

---

## Architecture

```text
┌──────────────────────────────────────────────────────────┐
│                 Antigrav Android App                     │
│        (Kotlin · Jetpack Compose · Material 3)           │
├──────────────────────────┬───────────────────────────────┤
│   Local Go IDE Bridge    │   Native Linux Userspace      │
│   (agy_ide_bridge · Go)  │   (Termux PTY · pkg · Tools)  │
└──────────────────────────┴───────────────────────────────┘
```

- **Frontend (`app/`):** Modern Kotlin & Jetpack Compose UI with custom animated DeepTechTR Production splash intro.
- **Bridge (`agy_ide_bridge/`):** Lightweight Go server managing agent lifecycles, structured streaming, tool execution, and MCP routing.
- **Terminal (`termux-terminal-emulator-build/` & `termux-am-build/`):** Native JNI PTY engine with 16 KB ELF page-size alignment for Android 15/16+ compatibility.

---

## Building from Source

### Requirements
- **JDK 17**
- **Go 1.23+**
- **Android SDK & NDK** (configured automatically in GitHub Actions)

### Build Commands
```bash
# Clone repository with submodules
git clone --recurse-submodules https://github.com/aksor976-collab/deeptechtr-production.git
cd deeptechtr-production

# Build arm64-v8a Debug APK
chmod +x gradlew
./gradlew :app:assembleArm64Debug
```

---

## Support & Contact

- **Developer / Brand:** DeepTechTR Production
- **Support Email:** `deeptechtr.support@gmail.com`
- **Support the Project:** [Buy Me a Coffee](https://buymeacoffee.com/yigitbaba9r)

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPLv3)**. See [LICENSE](LICENSE) for full details.
