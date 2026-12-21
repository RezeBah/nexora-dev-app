# Gerenciador de Aplicativos (Electron)

Aplicativo desktop construído com **Electron** para gerenciar projetos, gerar/atualizar instaladores Windows, administrar bots e hosts, editar arquivos locais, executar comandos em terminal integrado e acompanhar logs de sistema e erros em tempo real.

## Visão Geral do Sistema

O projeto separa a interface gráfica (Renderer) da execução nativa e de processos do sistema (Main Process), utilizando `contextBridge` e `preload` com `contextIsolation` para comunicação segura via IPC.

### Principais Módulos e Funcionalidades

* **Criar / Atualizar (Gerador de Instaladores)**
  * Lê e valida projetos Node/Electron a partir do `package.json`, detectando nome, versão, `appId`, arquivo principal, presença de `.env` e ícones válidos (`.ico` / `.png`).
  * Suporta criação de instalador e atualização de app existente (com incremento de versão, limpeza seletiva de artefatos antigos e backup em `package.json.bak`).
  * Configura `electron-builder` (`--win --x64`, alvo `nsis`), embute variáveis de `.env` quando solicitado, instala dependências ausentes (`electron` e `electron-builder`), gera o instalador e remove pastas temporárias (`build-temp`).
  * Permite desfazer alterações do build (restaurando backup e limpando temporários/`dist`/ícones gerados) e visualizar prévia do ícone.

* **Host (Gerenciamento de Bots e Processos)**
  * Cadastra, renomeia, atualiza, ajusta limite de RAM (`--max-old-space-size`), liga, desliga e reinicia bots/aplicações Node.
  * Valida sintaxe (`node --check`) e testa a inicialização antes de subir o processo.
  * Integra o módulo **Nexora Perfil** (`nexora-perfil.js`) com verificação de integridade (restaurando automaticamente caso alterado) e hook no `discord.js` para presença/status e sincronização de bio/descrição.
  * Monitora em tempo real o uso de RAM, CPU, uptime e logs individuais de cada instância ativa.

* **Gerenciador de Arquivos e Editor Integrado**
  * Navegação restrita à raiz selecionada com filtro por nome, seleção múltipla, criação de arquivos/pastas, renomeação, movimentação e exclusão segura.
  * Editor de texto embutido com atalho de salvar (`Ctrl+S`), busca por texto e salto rápido para linha (`:numero`).

* **Terminal Integrado**
  * Execução de comandos no diretório de trabalho atual (`cwd`) com suporte a troca de pasta (`cd`), interrupção de processos em andamento e dicas automáticas para erros comuns.

* **Console, Logs de Erros e Personalização**
  * Console unificado com níveis (`info`, `ok`, `warn`, `erro`, `cmd`, `dica`), cópia e exportação de logs.
  * Painel dedicado a erros com contador (*badge*) e gravação persistente em disco (`erros.log`).
  * Suporte a temas visuais, cores de destaque e persistência de configurações e último projeto utilizado.

## Stack Tecnológica

* **Electron** (`BrowserWindow`, `ipcMain`, `ipcRenderer`, `contextBridge`, `dialog`, `shell`, `clipboard`)
* **Node.js** (`fs`, `path`, `os`, `crypto`, `child_process` com `spawn`, `exec` e `execFile`)
* **HTML5, CSS3 e JavaScript** (interface modular com carregamento dinâmico de views)


# Application Manager (Electron)

A desktop application built with **Electron** to manage projects, build and update Windows installers, run and monitor bots/hosts, edit local files, execute terminal commands, and inspect system and error logs in real time.

## System Overview

The application separates the user interface (Renderer) from native operations and child process management (Main Process), using `contextBridge` and a preload script with `contextIsolation` enabled for safe IPC communication.

### Core Modules & Features

* **Create / Update (Installer Builder)**
  * Reads and validates Node/Electron projects via `package.json`, detecting app name, version, `appId`, entry point, `.env` presence, and valid icon files (`.ico` / `.png`).
  * Supports both fresh installer creation and updating existing apps (with version bumping, selective cleanup of previous build artifacts, and `package.json.bak` backups).
  * Configures `electron-builder` (`--win --x64`, `nsis` target), bundles `.env` when configured, installs missing dev dependencies (`electron` and `electron-builder`), builds the installer, and cleans up temporary folders (`build-temp`).
  * Includes a rollback/undo action to restore `package.json` from backup and clean temporary files, `dist`, or generated icons, plus icon preview support.

* **Host (Bot & Process Management)**
  * Create, rename, update, configure RAM limits (`--max-old-space-size`), start, stop, and restart Node bots/processes.
  * Runs syntax checks (`node --check`) and startup probes before launching processes.
  * Includes the **Nexora Perfil** module (`nexora-perfil.js`) with integrity checks (auto-restoring if modified) and `discord.js` hooking for presence rotation and application bio/description sync.
  * Streams per-instance logs and live resource metrics (RAM, CPU, and uptime).

* **File Manager & Built-in Editor**
  * Root-scoped directory browsing with live name filtering, multi-selection, file/folder creation, renaming, moving, and safe deletion.
  * Built-in code/text editor with `Ctrl+S` save support, text search, and quick jump-to-line (`:lineNumber`).

* **Integrated Terminal**
  * Runs shell commands in the active working directory (`cwd`), supports `cd` navigation, stops running commands, and surfaces helpful tips for common errors.

* **Console, Error Logs & Customization**
  * Unified log console with severity/type levels (`info`, `ok`, `warn`, `erro`, `cmd`, `dica`), clipboard copy, and log export.
  * Dedicated error log view with an unread/error counter badge and persistent disk logging (`erros.log`).
  * Supports themes, accent colors, and persistent user configuration including the last opened project.

## Tech Stack

* **Electron** (`BrowserWindow`, `ipcMain`, `ipcRenderer`, `contextBridge`, `dialog`, `shell`, `clipboard`)
* **Node.js** (`fs`, `path`, `os`, `crypto`, `child_process` using `spawn`, `exec`, and `execFile`)
* **HTML5, CSS3 & JavaScript** (modular UI with dynamic view loading)
