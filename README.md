# CrossRepo Task Center

A file-driven task hub for coordinating multiple Claude Code (or Codex CLI) instances across independent repositories — no server, no API, just files.

> **English** | [中文](#chinese)

## The Problem

You have a full-stack project split across multiple repositories (e.g. Java backend, Vue admin, H5 frontend). Each repo needs its own Claude Code instance because of different working directories, dependencies, and contexts. How do you coordinate them?

## The Answer

A shared directory where a **Dispatcher** writes task files and **Workers** pick them up, execute in their own repo, and report results back. Atomic file moves prevent double execution. That's it.

```
crossrepo-task-center/
├── queue/          # Dispatcher writes tasks here
├── pending/        # Workers mv tasks here (atomic claim)
├── results/        # Workers write results here
├── blocked/        # Blocked task reports
├── context/        # Shared conventions, API contracts, DB schemas
├── templates/      # Task/result templates
└── logs/           # Execution logs
```

## Quick Start

### 1. Set up the task center

```bash
git clone https://github.com/your-org/crossrepo-task-center
cd crossrepo-task-center
```

Edit `services.json` to define your repositories and service names.

### 2. Start the Dispatcher (one Claude Code / Codex CLI instance)

```
cd crossrepo-task-center
```

Then tell Claude:

> Read dispatcher-prompt.md and AGENTS.md. You are the Dispatcher.

### 3. Start Workers (one Claude Code per repo)

In each repo directory, start Claude Code and tell it:

> Read ~/ai_program/crossrepo-task-center/AGENTS.md and ~/ai_program/crossrepo-task-center/worker-prompt-{service}.md. Enter work loop.

Workers will auto-scan, claim, execute, and report until the queue is empty.

## Task Lifecycle

```
Dispatcher writes ──→ queue/task-{id}-{service}.json
                           │
              Worker scans, finds match
              mv to pending/ (atomic claim)
                           │
                   Worker executes
                           │
              Worker writes results/
              Worker rm pending/
                           │
              Dispatcher reads results/
                           │
                   Done or iterate
```

Filesystem guarantees: `mv` from `queue/` to `pending/` on the same filesystem is atomic — two Workers can never claim the same task.

## The Three Key Design Decisions

### 1. Tasks carry their own execution rules

Each task JSON contains explicit boundary instructions — what to do, what NOT to do, which existing module to reference. The Worker doesn't need to "understand" the codebase; it follows the task's instructions.

### 2. Conventions file evolves with experience

`context/coding-conventions.md` accumulates hard-won knowledge: "don't use X in this project", "always use Y pattern". Workers read this before execution. It gets better over time.

### 3. Dispatcher reads code before writing tasks

The dispatcher uses `find`/`grep` on each repo to understand actual naming conventions, annotations, and patterns — then writes tasks that match the existing code style. No guessing.

## Features

- **Zero infrastructure**: No database, no message queue, no server
- **Atomic task claiming**: `mv` prevents double execution
- **Blocked state**: Workers can report blockers and resume later
- **Partial execution**: A Worker marked `partial` signals main CC to reassign
- **Audit trail**: All results preserved in `results/` for post-mortem
- **Cross-repo API contract**: `context/api-contracts.md` keeps frontend-backend interfaces in sync

## Requirements

- Claude Code, Codex CLI, or any AI CLI that can read/write files
- A shared filesystem (local directory, or synced via Dropbox/Syncthing if remote)

## Comparison with Harness

[Harness](https://github.com/revfactory/harness) is a Team-Architecture Factory for Claude Code.

|  | Harness | CrossRepo Task Center |
|------|---------|----------------------|
| Architecture | Single-process Agent Team | Multi-process file-driven |
| Scope | One repo / working directory | Multiple independent repos |
| Coordination | SendMessage (real-time) | File system (async) |
| Setup | Plugin install, `build a harness` | Clone repo, edit `services.json` |
| Best for | Deep single-project automation | Full-stack multi-repo systems |
| Rule accumulation | Phase 7 feedback → update skills | Edit `coding-conventions.md` directly |

They're complementary: Harness gives each Worker domain-specific agents and skills; CrossRepo Task Center coordinates them across repos.

---

## <a name="chinese"></a>中文说明

### 这是什么

一个文件驱动的多 Claude Code 实例协作中心。主控写任务文件 → Worker 捡文件执行 → 汇报结果。不需要数据库、不需要消息队列、不需要后端服务。

### 为什么需要

全栈项目往往拆分在多个仓库里（后端 Java、管理后台 Vue、H5 前端等），每个仓库需要独立的 Claude Code 实例（因为工作目录、依赖、上下文各不相同）。这个项目解决的就是"如何协调这些独立实例"的问题。

### 核心理念

1. **任务自带执行边界**：每个任务 JSON 里写清楚了做什么、不做什么、参照哪个已有模块
2. **约定文件持续进化**：`coding-conventions.md` 里积累实战经验，越用越好
3. **主控先读代码再拆任务**：用 `find`/`grep` 了解实际代码风格，任务贴合现有模式

### 与 [Harness](https://github.com/revfactory/harness) 的关系

Harness 是单进程内的 Agent 团队自动化，CrossRepo Task Center 是跨进程的文件驱动协调。两者互补：Harness 给每个 Worker 配 Agent，Task Center 把多个 Worker 串起来。
