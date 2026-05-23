<div align="center">

# pi-omo-slim

**Multi-model specialist subagents for [`pi`](https://pi.dev/) — fast explorers, careful oracles, polished designers.**

[![pi package](https://img.shields.io/badge/pi-package-7c3aed)](https://pi.dev/)
[![status](https://img.shields.io/badge/status-experimental-orange)](#)
[![inspired by](https://img.shields.io/badge/inspired_by-oh--my--opencode--slim-blue)](https://github.com/alvinunreal/oh-my-opencode-slim)

</div>

---

A drop-in package for the [`pi`](https://pi.dev/) coding agent that adds a roster of **purpose-built subagents** and a `subagent` tool to delegate work to them. Each agent picks its own model, reasoning budget, and tool surface — so you can route work by cost, latency, and quality instead of running everything through one model.

Inspired by [oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim).

## ✨ Highlights

- **5 ready-to-use specialists** — explorer / librarian / fixer / oracle / designer
- **Three delegation modes** — `single`, `parallel` (up to 8 tasks, 4 concurrent), `chain` (with `{previous}` placeholder)
- **Per-agent model & thinking budget** — match cost to task; e.g. cheap spark for search, deep reasoning for review
- **Tool sandboxing** — each agent declares its own tool whitelist
- **Project overrides** — drop `.pi/agents/*.md` into any repo to add or replace agents (with safety prompt)
- **Zero global config** — agents ship inside the package, no `~/.pi/agent/agents/*.md` needed

## 🤖 The roster

| Agent       | Role                                | Model                                   | Thinking | Mode       |
| ----------- | ----------------------------------- | --------------------------------------- | -------- | ---------- |
| `explorer`  | Fast codebase search & discovery    | `openai-codex/gpt-5.3-codex-spark`      | low      | read-only  |
| `librarian` | Library / docs research             | `openai-codex/gpt-5.3-codex-spark`      | low      | read-only  |
| `fixer`     | Bounded implementation              | `openai-codex/gpt-5.3-codex-spark`      | low      | read+write |
| `oracle`    | Strategic review & architecture     | `openai-codex/gpt-5.5`                  | xhigh    | read-only  |
| `designer`  | UI/UX styling & visual polish       | `github-copilot/gemini-3.1-pro-preview` | high     | read+write |

Source: [`extensions/omo-slim/agents/`](extensions/omo-slim/agents)

## 📦 Install

```bash
pi install /path/to/pi-omo-slim
```

…or add the package path to `~/.pi/agent/settings.json`:

```jsonc
{
  "packages": [
    "/home/you/dev/pi-omo-slim"
  ]
}
```

The package registers the `subagent` tool and bundles its agents — nothing else to wire up.

## 🚀 Usage

### Slash commands

| Command              | Description                                              |
| -------------------- | -------------------------------------------------------- |
| `/orchestrate <task>` | Activate orchestrator mode with specialist delegation    |

<details>
<summary>Always-on without <code>/orchestrate</code></summary>

`/orchestrate` is a one-shot prompt. To make `pi` always aware of the
roster, copy the body of [`prompts/orchestrate.md`](prompts/orchestrate.md)
into one of:

- `~/.pi/AGENTS.md` — user-wide, every session
- `./AGENTS.md` — repo root, that project only

Trade-off: a few hundred tokens per turn in exchange for never typing the
slash command. Prefer `/orchestrate` if you only delegate occasionally.

</details>

### The `subagent` tool

Once installed, the main coding agent can call `subagent` in three shapes:

**Single** — one specialist, one task

```jsonc
{ "agent": "explorer", "task": "find every call site of `parseFrontmatter`" }
```

**Parallel** — independent tasks fanned out (max 8, concurrency 4)

```jsonc
{
  "tasks": [
    { "agent": "explorer",  "task": "locate the auth middleware" },
    { "agent": "librarian", "task": "summarize @earendil-works/pi-ai tool API" }
  ]
}
```

**Chain** — sequential pipeline, with `{previous}` substituted into the next task

```jsonc
{
  "chain": [
    { "agent": "explorer", "task": "find where rate limiting is enforced" },
    { "agent": "oracle",   "task": "review this code for race conditions:\n{previous}" },
    { "agent": "fixer",    "task": "apply the recommended fix:\n{previous}" }
  ]
}
```

## 🛠 Project-local agents

Drop markdown files into `.pi/agents/` at the repo root to add or override agents for a single project:

```
your-repo/
└── .pi/
    └── agents/
        └── reviewer.md
```

By default `agentScope` is `"user"` (package agents only). Switch to `"both"` (or `"project"`) to pick up local agents — `pi` will prompt for confirmation before running them, since they come from the repo.

### Agent file format

```markdown
---
name: explorer
description: Short one-liner shown to the orchestrator
tools: read, grep, find, ls, bash
model: openai-codex/gpt-5.3-codex-spark
thinking: low
---

You are Explorer — a fast codebase navigation specialist.
...
```

| Field         | Required | Notes                                                                 |
| ------------- | -------- | --------------------------------------------------------------------- |
| `name`        | ✅       | Unique handle used in `subagent` calls                                |
| `description` | ✅       | Shown to the orchestrator to decide when to invoke                    |
| `tools`       | ⬜       | Comma-separated tool whitelist; omit for full toolbox                 |
| `model`       | ⬜       | Any model `pi` can dispatch to (`provider/model-id`)                  |
| `thinking`    | ⬜       | Reasoning budget: `low` / `medium` / `high` / `xhigh`                 |

## 🧩 How it works

Each `subagent` invocation spawns a **separate `pi` process** in JSON mode with:

- the agent's system prompt appended via `--append-system-prompt`
- `--model` and `--thinking` from the agent's frontmatter
- `--tools` restricted to the declared whitelist
- `--no-session` so contexts stay isolated

Output is streamed back as structured events, surfaced in the TUI as a collapsible task tree with per-agent token/cost usage.

## 📁 Layout

```
pi-omo-slim/
├── extensions/omo-slim/
│   ├── index.ts          # subagent tool registration
│   ├── agents.ts         # agent discovery (package + project)
│   └── agents/           # bundled agent definitions
│       ├── explorer.md
│       ├── fixer.md
│       ├── librarian.md
│       ├── oracle.md
│       └── designer.md
├── prompts/
│   └── orchestrate.md    # /orchestrate slash command
└── package.json
```

## 🙏 Credits

- [oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim) — original inspiration and roster design
- [`pi`](https://pi.dev/) — the coding agent runtime this plugs into
