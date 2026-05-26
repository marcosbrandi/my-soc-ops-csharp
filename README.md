🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

**Social Bingo for in-person mixers — meet people, mark squares, shout BINGO!**

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-512BD4?logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![GitHub Pages](https://img.shields.io/badge/Deployed-GitHub%20Pages-222222?logo=githubpages&logoColor=white)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![License](https://img.shields.io/github/license/dotnet-presentations/vscode-github-copilot-agent-lab)](LICENSE)

[🎮 **Play Now**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/) &nbsp;·&nbsp;
[📚 **Lab Guide**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/) &nbsp;·&nbsp;
[🐛 **Report a Bug**](https://github.com/dotnet-presentations/vscode-github-copilot-agent-lab/issues)

</div>

---

## ✨ What is Soc Ops?

**Soc Ops** is a browser-based **Social Bingo** game designed to break the ice at meetups, conferences, and team events. Find people in the room who match each square's description, mark them off, and race to get **5 in a row**!

Beyond the game itself, this repo is a **hands-on GitHub Copilot Agent lab** that teaches you how to build real features using AI-assisted development workflows — from context engineering to multi-agent collaboration.

---

## 🚀 Features

| Feature | Description |
|---------|-------------|
| 🎲 **Random Board** | Every game generates a unique 5×5 bingo card from a curated question pool |
| 🆓 **Free Space** | Classic center free space so the fun starts immediately |
| 🏆 **Win Detection** | Automatically detects rows, columns, and diagonals |
| 🎉 **Bingo Modal** | Celebration overlay when you hit five in a row |
| 🔄 **Reset** | Start a fresh game at any time |
| 📱 **Responsive** | Works on desktop and mobile browsers |
| ⚡ **Blazor WASM** | Runs entirely in the browser — no server required |

---

## 🛠️ Tech Stack

- **[Blazor WebAssembly](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)** — C# SPA framework that runs in the browser via WebAssembly
- **[.NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)** — Latest .NET SDK
- **[GitHub Pages](https://pages.github.com/)** — Automatic deployment on every push to `main`
- **[GitHub Copilot Agents](https://github.com/features/copilot)** — AI-assisted development used throughout the lab

---

## 📚 Lab Guide

This project doubles as a workshop for learning GitHub Copilot Agent workflows. Follow the steps below:

| Part | Title | Description |
|------|-------|-------------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Overview & Checklist | What you'll build and what you'll learn |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Setup & Context Engineering | Dev environment, Copilot setup, and repo context |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Design-First Frontend | Build UI components guided by design specs |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Custom Quiz Master | Create a custom Copilot agent for quiz generation |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Orchestrate multiple agents working in parallel |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

---

## ⚡ Quick Start

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or higher

### Option 1 — GitHub Codespaces (recommended)

Launch a fully configured dev environment in your browser — no local setup needed!

1. Fork or use this template repository on GitHub
2. Click **Code** → **Codespaces** → **Create codespace on main**
3. Wait for the devcontainer to finish setup, then run:
   ```bash
   cd SocOps && dotnet run
   ```
4. Open the forwarded port URL in your browser

### Option 2 — Local development

```bash
# Clone the repo
git clone https://github.com/dotnet-presentations/vscode-github-copilot-agent-lab.git
cd vscode-github-copilot-agent-lab

# Run the app
cd SocOps
dotnet run
```

Open `http://localhost:5000` (or the URL printed in the terminal) in your browser.

---

## 🏗️ Build

```bash
cd SocOps
dotnet build
```

---

## 🤝 Contributing

Contributions are welcome! Please read the [Contributing Guide](CONTRIBUTING.md) and follow the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

Deploys automatically to **GitHub Pages** on every push to `main`.

Made with ❤️ using C# and GitHub Copilot

</div>
