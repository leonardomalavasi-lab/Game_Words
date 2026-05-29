# Game_Words

> [One-line tagline — what this game is.]

**Stage:** [Concept | Pre-Production | Production | Polish | Release]
**Engine:** [TO BE CONFIGURED]

---

## What this repo contains

- `design/` — game design documents, narrative, level designs, balance sheets.
- `src/` — source code.
- `assets/` — art, audio, vfx, shaders, gameplay data.
- `docs/` — architecture decisions, tasks, implementation notes.
- `tests/` — unit, integration, performance, and playtest reports.
- `tools/` — project-specific build, CI, and asset-pipeline tooling.
- `production/` — sprint plans, milestones, releases, session logs.
- `prototypes/` — throwaway exploratory work, isolated from `src/`.
- `.githooks/` — project-level git hooks (e.g., post-merge asset
  validation). Activated via `git config core.hooksPath .githooks`
  during bootstrap (see `tools/new-project.sh` in the framework).
  Separate from Claude Code's session hooks under
  `<GameStudio>/.claude/hooks/`.

---

## Framework dependency

This project is built to live inside the **GameStudio agentic framework**.
It's designed to be opened at the path:

```
<GameStudio>/projects/Game_Words/
```

The framework provides shared agents, hooks, rules, and templates that
sit alongside this project at `<GameStudio>/.claude/` and `<GameStudio>/docs/`.
Project-local config in `.claude/settings.json` references those paths
with relative `../../` lookups.

### What happens if you clone this repo standalone

Without the GameStudio framework on disk, this project is still
**fully readable**:

- All design documents, source code, assets, and tests are intact and
  reviewable.
- You can build the game if your local toolchain matches
  `technical-preferences.md`.

But the **agentic workflow won't fire**:

- Claude Code sessions opened in this folder will report missing hooks
  (`../../.claude/hooks/*.sh` won't resolve).
- The status line will warn but otherwise work.
- The framework `@`-includes in `CLAUDE.md` won't resolve.

This is by design. The agentic framework is private; the game project
can be public or shared without leaking the studio infrastructure.

---

## Setup

### If you have the GameStudio framework

1. Clone this repo into `<GameStudio>/projects/Game_Words/`.
2. From inside that folder, open Claude Code. Session-start hooks fire,
   the operating model loads from [`CLAUDE.md`](CLAUDE.md), and you're ready.
3. Match your local framework version against [`.framework-pin`](.framework-pin)
   — if it warns of drift, review the framework changelog before
   continuing.

### If you don't have the framework

1. Clone this repo anywhere.
2. Open in your editor of choice.
3. Read [`CLAUDE.md`](CLAUDE.md) for project context, [`technical-preferences.md`](technical-preferences.md) for stack, and [`design/`](design/) for the game's intent.
4. Build / test using the toolchain noted in `technical-preferences.md`.

---

## Project context

See [`CLAUDE.md`](CLAUDE.md) for the full project context, operating
model, and pointers into the design and architecture documents.

---

## License

[TO BE CONFIGURED]
