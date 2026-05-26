<!-- l10n-sync: source-file="README.md" -->
🌐 [English](README.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

**Social Bingo para encontros presenciais — conheça pessoas, marque caselas, grite BINGO!**

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-512BD4?logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![GitHub Pages](https://img.shields.io/badge/Implantado-GitHub%20Pages-222222?logo=githubpages&logoColor=white)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![License](https://img.shields.io/github/license/dotnet-presentations/vscode-github-copilot-agent-lab)](LICENSE)

[🎮 **Jogar Agora**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/) &nbsp;·&nbsp;
[📚 **Guia do Lab**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/) &nbsp;·&nbsp;
[🐛 **Reportar Bug**](https://github.com/dotnet-presentations/vscode-github-copilot-agent-lab/issues)

</div>

---

## ✨ O que é o Soc Ops?

**Soc Ops** é um jogo de **Social Bingo** baseado no navegador, criado para quebrar o gelo em meetups, conferências e eventos de equipe. Encontre pessoas na sala que correspondam à descrição de cada casela, marque-as e seja o primeiro a conseguir **5 em uma fileira**!

Além do jogo em si, este repositório é um **lab prático com GitHub Copilot Agent** que ensina como construir funcionalidades reais usando fluxos de desenvolvimento assistidos por IA — de engenharia de contexto à colaboração multi-agente.

---

## 🚀 Funcionalidades

| Funcionalidade | Descrição |
|----------------|-----------|
| 🎲 **Cartela Aleatória** | Cada jogo gera uma cartela única 5×5 a partir de um banco de perguntas |
| 🆓 **Espaço Livre** | Espaço livre clássico no centro para começar a diversão imediatamente |
| 🏆 **Detecção de Vitória** | Detecta automaticamente linhas, colunas e diagonais |
| 🎉 **Modal de BINGO** | Sobreposição de comemoração ao completar cinco em linha |
| 🔄 **Reiniciar** | Comece um novo jogo a qualquer momento |
| 📱 **Responsivo** | Funciona em navegadores de desktop e mobile |
| ⚡ **Blazor WASM** | Roda inteiramente no navegador — sem servidor necessário |

---

## 🛠️ Tecnologias

- **[Blazor WebAssembly](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)** — Framework SPA em C# que roda no navegador via WebAssembly
- **[.NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)** — Versão mais recente do .NET SDK
- **[GitHub Pages](https://pages.github.com/)** — Implantação automática a cada push para `main`
- **[GitHub Copilot Agents](https://github.com/features/copilot)** — Desenvolvimento assistido por IA utilizado ao longo do lab

---

## 📚 Guia do Lab

Este projeto também serve como workshop para aprender fluxos de trabalho com GitHub Copilot Agent. Siga os passos abaixo:

| Parte | Título | Descrição |
|-------|--------|-----------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Visão Geral & Lista Rápida | O que você vai construir e aprender |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Configuração & Engenharia de Contexto | Ambiente de dev, configuração do Copilot e contexto do repositório |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Frontend Design-First | Construir componentes de UI guiados por especificações de design |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | Criar um agente Copilot customizado para geração de perguntas |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Desenvolvimento Multi-Agent | Orquestrar múltiplos agentes trabalhando em paralelo |

> 📝 Os guias do lab também estão disponíveis na pasta [`workshop/pt_BR/`](workshop/pt_BR/) para leitura offline.

---

## ⚡ Início Rápido

### Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) ou superior

### Opção 1 — GitHub Codespaces (recomendado)

Lance um ambiente de desenvolvimento totalmente configurado no seu navegador — sem configuração local necessária!

1. Faça fork ou use este repositório como template no GitHub
2. Clique em **Code** → **Codespaces** → **Create codespace on main**
3. Aguarde o devcontainer finalizar a configuração e execute:
   ```bash
   cd SocOps && dotnet run
   ```
4. Abra a URL da porta encaminhada no seu navegador

### Opção 2 — Desenvolvimento local

```bash
# Clone o repositório
git clone https://github.com/dotnet-presentations/vscode-github-copilot-agent-lab.git
cd vscode-github-copilot-agent-lab

# Execute o app
cd SocOps
dotnet run
```

Abra `http://localhost:5000` (ou a URL exibida no terminal) no seu navegador.

---

## 🏗️ Compilar

```bash
cd SocOps
dotnet build
```

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Leia o [Guia de Contribuição](CONTRIBUTING.md) e siga o [Código de Conduta](CODE_OF_CONDUCT.md).

---

## 📄 Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).

---

<div align="center">

Implantado automaticamente no **GitHub Pages** a cada push para `main`.

Feito com ❤️ usando C# e GitHub Copilot

</div>
