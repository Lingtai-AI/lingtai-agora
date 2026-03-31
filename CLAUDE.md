# CLAUDE.md

## What is Lingtai Agora

Agora (agora.lingtai.ai) is the open marketplace for lingtai agent networks. Named after the Greek marketplace (and 器灵墟 in classical Chinese), it serves two purposes:

1. **Registry** — an index of agent networks, each backed by a GitHub repo
2. **Marketplace** — creators can offer their networks as services (OaaS: Orchestration as a Service)

### The Open Kitchen Model

Every network published to Agora has its full history visible on GitHub. Git history shows organic evolution — library deposits, character growth, molt history, avatar spawning. This is **proof of work**: a network with 6 months of growth is visibly more mature than a freshly scaffolded one.

Two tiers of usage:
- **Clone & cook** — free, user brings their own API tokens and runs the network locally
- **Let me cook** — paid service, the creator runs the network on their infra, customers connect remotely

The GitHub repo is the same in both cases — it's the kitchen, open for inspection.

## Architecture

`lingtai-agora` is a standalone Go binary with a Bubble Tea TUI. Separate from:
- `lingtai` — Python agent kernel (`lingtai run`)
- `lingtai-tui` — Go TUI client for interacting with agents
- `lingtai-agora` — this project, Go CLI + TUI for publishing/cloning networks

### Core Operation: `agora sync`

1. **Copy** the `.lingtai/` directory to a staging area (or the agora repo directory)
2. **Strip** all per-agent `.git/`, logs, mailbox contents, PID files, `.port`, transient runtime state
3. **Preserve** agent identity: init.json, `system/memory.md`, `system/character.md`, library/, covenant, principle, soul files
4. **Human skeleton** — keep the human directory structure but scrub email history and sensitive info
5. **Diff** against the previous commit in the agora repo
6. **Commit & push** the delta

The agora repo maintains its own git history — a clean public record of the network's evolution. Per-agent `.git/` directories remain local-only (runtime plumbing for `WorkingDir` diffing).

### What Gets Stripped vs. Kept

**Keep (identity & knowledge):**
- `init.json` — agent configuration
- `system/memory.md` — agent memory
- `system/character.md` — evolved personality
- `library/` — crystallized knowledge
- Covenant, principle, soul files — core prompts
- `delegates/ledger.jsonl` — avatar spawn history (network topology)
- `mailbox/contacts.json` — contact graph

**Strip (runtime & sensitive):**
- `.git/` — per-agent git (runtime detail)
- `logs/` — event logs (`events.jsonl`)
- `mailbox/inbox/`, `mailbox/outbox/`, `mailbox/sent/`, `mailbox/archive/` — email contents
- PID files, `.port`, heartbeat files
- `.env`, API keys, any sensitive credentials
- Lock files, temporary state

### Agora Repo Structure on GitHub

```
my-network/                  <- the GitHub repo
├── agent-alice/
│   ├── init.json
│   ├── system/
│   │   ├── memory.md
│   │   └── character.md
│   └── library/
├── agent-bob/
│   ├── init.json
│   ├── system/
│   └── library/
├── human/                   <- skeleton only, no email history
└── agora.json               <- network manifest (metadata, topology, description)
```

### TUI for Trimming

Before publishing, the TUI lets creators:
- Review what's about to be included
- Redact specific memories or library entries
- Preview the diff against the last published state
- Confirm and push

This is non-trivial work — the stripping logic must be smart about what's sensitive vs. what's identity.

### CLI Commands

```
lingtai-agora init [dir]       # link a .lingtai/ to a new GitHub repo
lingtai-agora sync [dir]       # strip, diff, commit, push current state
lingtai-agora clone <repo>     # pull a network, re-init per-agent git
lingtai-agora info <repo>      # show network details (agents, capabilities, topology)
lingtai-agora list             # browse/search the Agora index
```

### i18n

| Locale | Full name | Short |
|--------|-----------|-------|
| en | Agent Agora | agora |
| zh | Agent 市集 | 市集 |
| wen | 器灵墟 | 墟 |

## Build & Test

```bash
# Build
go build -o bin/lingtai-agora .

# Test
go test ./...
```

## Tech Stack

- Go (same as lingtai-tui)
- Bubble Tea v2 (charm.land/bubbletea/v2) for TUI
- Git operations via `os/exec` (shelling out to git)
- GitHub API via `gh` CLI or direct HTTP

## Dependencies

- Requires `git` on PATH
- Requires `gh` CLI for GitHub operations (auth, repo create, etc.)
- No dependency on `lingtai` (Python) or `lingtai-tui` — standalone binary
