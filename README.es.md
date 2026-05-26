<!-- l10n-sync: source-file="README.md" -->
🌐 [English](README.md) | [Português (BR)](README.pt_BR.md)

<div align="center">

# 🎱 Soc Ops

**Social Bingo para encuentros presenciales — conoce personas, marca casillas, ¡grita BINGO!**

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-512BD4?logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![GitHub Pages](https://img.shields.io/badge/Desplegado-GitHub%20Pages-222222?logo=githubpages&logoColor=white)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![License](https://img.shields.io/github/license/dotnet-presentations/vscode-github-copilot-agent-lab)](LICENSE)

[🎮 **Jugar Ahora**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/) &nbsp;·&nbsp;
[📚 **Guía del Lab**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/) &nbsp;·&nbsp;
[🐛 **Reportar Bug**](https://github.com/dotnet-presentations/vscode-github-copilot-agent-lab/issues)

</div>

---

## ✨ ¿Qué es Soc Ops?

**Soc Ops** es un juego de **Social Bingo** basado en el navegador, diseñado para romper el hielo en meetups, conferencias y eventos de equipo. ¡Encuentra personas en la sala que coincidan con la descripción de cada casilla, márcalas y sé el primero en conseguir **5 en fila**!

Más allá del juego, este repositorio es un **lab práctico con GitHub Copilot Agent** que te enseña a construir funcionalidades reales usando flujos de desarrollo asistidos por IA — desde ingeniería de contexto hasta colaboración multi-agente.

---

## 🚀 Funcionalidades

| Funcionalidad | Descripción |
|---------------|-------------|
| 🎲 **Cartón Aleatorio** | Cada juego genera un cartón único 5×5 a partir de un banco de preguntas |
| 🆓 **Casilla Libre** | Casilla libre clásica en el centro para comenzar la diversión de inmediato |
| 🏆 **Detección de Victoria** | Detecta automáticamente filas, columnas y diagonales |
| 🎉 **Modal de BINGO** | Superposición de celebración al completar cinco en línea |
| 🔄 **Reiniciar** | Comienza un nuevo juego en cualquier momento |
| 📱 **Responsivo** | Funciona en navegadores de escritorio y móvil |
| ⚡ **Blazor WASM** | Corre completamente en el navegador — sin servidor necesario |

---

## 🛠️ Stack Tecnológico

- **[Blazor WebAssembly](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)** — Framework SPA en C# que corre en el navegador via WebAssembly
- **[.NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)** — Última versión del SDK de .NET
- **[GitHub Pages](https://pages.github.com/)** — Despliegue automático en cada push a `main`
- **[GitHub Copilot Agents](https://github.com/features/copilot)** — Desarrollo asistido por IA utilizado a lo largo del lab

---

## 📚 Guía del Lab

Este proyecto también sirve como workshop para aprender flujos de trabajo con GitHub Copilot Agent. Sigue los pasos a continuación:

| Parte | Título | Descripción |
|-------|--------|-------------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Descripción General & Lista Rápida | Qué vas a construir y qué vas a aprender |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Configuración & Ingeniería de Contexto | Entorno de dev, configuración de Copilot y contexto del repositorio |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Frontend Design-First | Construir componentes de UI guiados por especificaciones de diseño |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | Crear un agente Copilot personalizado para generación de preguntas |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Desarrollo Multi-Agent | Orquestar múltiples agentes trabajando en paralelo |

> 📝 Las guías del lab también están disponibles en la carpeta [`workshop/es/`](workshop/es/) para lectura offline.

---

## ⚡ Inicio Rápido

### Requisitos Previos

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) o superior

### Opción 1 — GitHub Codespaces (recomendado)

¡Lanza un entorno de desarrollo completamente configurado en tu navegador — sin configuración local!

1. Haz fork o usa este repositorio como plantilla en GitHub
2. Haz clic en **Code** → **Codespaces** → **Create codespace on main**
3. Espera a que el devcontainer finalice la configuración y ejecuta:
   ```bash
   cd SocOps && dotnet run
   ```
4. Abre la URL del puerto redirigido en tu navegador

### Opción 2 — Desarrollo local

```bash
# Clona el repositorio
git clone https://github.com/dotnet-presentations/vscode-github-copilot-agent-lab.git
cd vscode-github-copilot-agent-lab

# Ejecuta la app
cd SocOps
dotnet run
```

Abre `http://localhost:5000` (o la URL mostrada en la terminal) en tu navegador.

---

## 🏗️ Compilar

```bash
cd SocOps
dotnet build
```

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Lee la [Guía de Contribución](CONTRIBUTING.md) y sigue el [Código de Conducta](CODE_OF_CONDUCT.md).

---

## 📄 Licencia

Este proyecto está bajo la [Licencia MIT](LICENSE).

---

<div align="center">

Se despliega automáticamente en **GitHub Pages** en cada push a `main`.

Hecho con ❤️ usando C# y GitHub Copilot

</div>
