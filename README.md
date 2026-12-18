<div align="center">

<img src="assets/logo.png" alt="CodeSpace logo: an astronaut whose visor reflects a galaxy" width="120" />

# CodeSpace

**Your VS Code workspaces, their tasks, their git and their Todos in one window, with an AI assistant that works on your real projects.**

<a href="https://github.com/Davide-Scarsi/CodeSpace/releases/latest"><img src="https://img.shields.io/github/v/release/Davide-Scarsi/CodeSpace?style=for-the-badge&label=version&color=8957e5" alt="Latest version" height="28" /></a>
<a href="https://github.com/Davide-Scarsi/CodeSpace/releases"><img src="https://img.shields.io/github/downloads/Davide-Scarsi/CodeSpace/total?style=for-the-badge&color=2f81f7" alt="Downloads" height="28" /></a>
<a href="#getting-started"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows 10 and 11" height="28" /></a>
<a href="#getting-started"><img src="https://img.shields.io/badge/Tauri%20%C2%B7%20Vue%20%C2%B7%20Rust-24C8DB?style=for-the-badge&logo=tauri&logoColor=white" alt="Built with Tauri, Vue and Rust" height="28" /></a>
<a href="#ai-assistant"><img src="https://img.shields.io/badge/AI-Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="AI: Claude Code" height="28" /></a>
<a href="#license"><img src="https://img.shields.io/badge/license-proprietary-6e7681?style=for-the-badge" alt="License: proprietary" height="28" /></a>

<br /><br />

<img src="docs/screenshots/git.png" alt="CodeSpace: the Git view of a project, with the map of how it works and the assistant at work on a Todo" width="900" />

<br />

**[Download the latest version](https://github.com/Davide-Scarsi/CodeSpace/releases/latest)**

</div>

---

## Overview

CodeSpace is a Windows desktop app for people who work on many projects at once. It finds every VS Code workspace on your computer and gives each one a home: its tasks run in a built-in terminal, its git history and branches are one click away, its credentials sit in an encrypted vault, and the work on it is kept as Todos, with the request, the plan, what was found along the way and how it ended.

At its side there is an AI assistant that knows where you are and what you are working on. It reads your code, edits files with you, runs the tests and keeps the Todo up to date, while you see every change it makes. Each closed Todo becomes part of the project's knowledge, so the next time you, a colleague or the assistant can start from what is already known instead of rediscovering it.

---

## Visual Showcase

### An assistant that works on your project

The chat is Claude Code, inside CodeSpace. It knows the project, the view you are in and the Todo of the conversation. It reads, searches and edits with you, and every edit shows its diff with line numbers.

<div align="center">
<img src="docs/screenshots/files.png" alt="The File view with the source open in the editor, and the assistant's edits with their diffs" width="840" />
</div>

---

### Every project, and the assistant of all of them

With no project open, the assistant answers about all of them: what you worked on this week, which Todos are urgent, whether something was already solved in another project.

<div align="center">
<img src="docs/screenshots/assistant.png" alt="The list of workspaces and the assistant summarizing the week across projects" width="840" />
</div>

---

### A map of what it knows, and of what it does not

Everything CodeSpace learns about your work is drawn as a living network. Your knowledge sits at the center. Around it are your projects, each with a ring that shows how well it is known. Each project has its areas (stack, history, lessons, Todos, tasks), and every point of an area is something real: a closed Todo, a lesson, a task. The technologies are the links between projects that share them. The dashed points are the gaps, so the map also shows what it does not know yet.

<div align="center">
<img src="docs/screenshots/knowledge-map.png" alt="The knowledge map: the core, six projects with their coverage rings, their areas and the technologies they share" width="840" />
</div>

Click a project and the map zooms in on it. The panel lists what is known in each area, so you can see at a glance where to write a lesson or close a Todo.

<div align="center">
<img src="docs/screenshots/knowledge-project.png" alt="A project selected on the knowledge map, with its stack, history, lessons, Todos and tasks" width="840" />
</div>

---

### Todos, tasks and the vault

| Todos: request, plan, findings | Tasks in a built-in terminal |
| :---: | :---: |
| <img src="docs/screenshots/todo.png" alt="A Todo with its request and understanding" width="420" /> | <img src="docs/screenshots/tasks.png" alt="The dev server and the unit tests running in the built-in terminal" width="420" /> |

<details>
<summary><strong>The Vault: credentials unlocked with Windows Hello</strong></summary>
<br />
<div align="center">
<img src="docs/screenshots/vault.png" alt="The credentials of a project in the Vault" width="760" />
</div>
</details>

---

## Features

### Workspaces

- Finds all the VS Code workspaces on your computer, and opens one in VS Code with a click
- Brings an open workspace to the front; a second click minimizes it
- A color for each workspace, so you tell them apart at a glance
- Drag a folder into the app to make it a new workspace

### AI assistant

- Claude Code in a chat beside your project, with two modes: **Regia** to talk it through, **Lavoro** to let it work on the files
- Several chats open at once, each with its own conversation and its own Todo; past conversations come back from a list and pick up where they stopped
- It sees what it is doing for you: files read, searches, edits with their diff, commands with their outcome
- Steps it gives you become a checklist: tick what you did and it goes on from there
- Follow a chat from your phone in the Claude app, and approve the project's tasks from there
- Your provider is your choice: Claude Code, a Claude API key or, experimentally, GitHub Copilot

### Todos and project knowledge

- Each piece of work is a Todo: the request, what was understood, the plan, the findings and the conclusions
- Paste an email or a ticket and the assistant turns it into a Todo with a plan based on your real code
- Closed Todos feed the project's profile: its history, its traps and the lessons learned
- The knowledge map shows how well each project is known, and its gaps
- Your other AI tools can use it too: Claude Code and Copilot in VS Code read and update your Todos and knowledge
- "Today" writes the end-of-day report from the Todos you worked on and your commits

### Git

- The branch you are on, its Todo, what is waiting to be sent or received, and the changes in progress
- Commit, sync and merge with the assistant: it proposes the message in your project's style and you confirm; nothing is ever forced
- **How it works**: a map of the project rebuilt by the AI from the code, where your changes light up the parts they touch
- The history of the branches with their Todos and releases; open any commit to see what it changed

### Files

- The project's files with the icons of VS Code, and an editor with syntax highlighting
- Never overwrites a file that changed on disk; pin the folders you use most above the chat

### Tasks

- Run the project's tasks in a built-in terminal, one tab each, with colored output
- A task that starts a local server opens its page, in the browser or in a tab of CodeSpace
- Ask the assistant for a new task: you review it and add it with a click

### Vault

- The credentials of each project in one place: logins, FTP, databases, API tokens, notes
- Unlocked with Windows Hello (PIN, fingerprint or face), encrypted on your computer, never sent anywhere
- Tasks can use a credential without you pasting it anywhere

---

## Getting Started

### Option 1: Windows installer (recommended)

Download `CodeSpace_Setup.exe` from the [latest release](https://github.com/Davide-Scarsi/CodeSpace/releases/latest) and run it. CodeSpace updates itself when a new version is out.

### Option 2: Portable

Download `CodeSpace.exe` from the same release and run it from any folder, with no installation.

#### Requirements

- Windows 10 or 11
- VS Code, for the workspaces
- For the assistant: [Claude Code](https://claude.com/claude-code) signed in, or a Claude API key

---

## Recent versions

- **1.10.0**: several chats open at once, each with its own conversation, mode and Todo; the chat's topic at the top
- **1.9.6**: steps of the assistant as a checklist; the chat always on the accurate model
- **1.9.5**: follow a chat from your phone and approve tasks from there
- **1.9.4**: the Todo of the conversation above the chat; pinned folders

All versions and their notes are in [Releases](https://github.com/Davide-Scarsi/CodeSpace/releases).

---

## License

Proprietary. © 2026 Davide Scarsi. All rights reserved. This repository contains the official releases only.
