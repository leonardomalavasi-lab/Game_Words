# Game_Words

> Project-level Claude Code instructions. Loaded automatically when a
> Claude session is opened with CWD set to this project's root.
>
> Framework root: `../../` (the GameStudio framework)
> Framework version pinned: see [`.framework-pin`](.framework-pin)

---

## Identity & Stage

| Field | Value |
|---|---|
| **Project** | Game_Words |
| **Engine** | [Decide after concept + pillars + systems map — then run `/setup-engine`] |
| **Language** | [Set by `/setup-engine` together with Engine] |
| **Genre / Tone** | [TO BE CONFIGURED] |
| **Stage** | [Concept \| Pre-Production \| Production \| Polish \| Release] |
| **Started** | [YYYY-MM-DD] |

---

## Operating Model

> This is the **constitutional principle** of every session in this
> studio. Read it first. Internalize it. Every agent operating in this
> project is bound by it.

**The studio runs on a cooperative-adversary model, not a spectator model.**

**The human is the creative driver.** All creative ownership — concepts,
mechanics, narrative, art direction, design tradeoffs — sits with the
human. Profound ownership, not nominal ownership.

**Explicitly rejected patterns:**

- Treating the human as approver-of-record rather than author-of-record for creative tasks of any sort.

**Inverse model for tech work.** Programming, build, test, infra, and
asset-pipeline work runs under the *opposite* model: once the sprint
plan is approved, agents drive execution. The human is the approver of
PRs/merges and of creative deliverables that feed tech work, not the
author of every line.

---

## Collaboration Protocol

**Operating mode determines who drives.** Creative work runs as
**Bring → Challenge → Defend/Refine → Persist → Verify** — the human
authors; agents probe blind spots, stress-test, and document.
Tech work post-sprint-plan-approval runs the inverse — agents drive
execution against the approved plan; the human approves PRs and the
creative deliverables that feed tech work. Full framing in
[`../../docs/COLLABORATIVE-DESIGN-PRINCIPLE.md`](../../docs/COLLABORATIVE-DESIGN-PRINCIPLE.md).

**Baseline gates that apply in both modes:**

- Agents MUST ask "May I write this to `[filepath]`?" before using
  Write/Edit tools.
- Agents MUST show drafts or summaries before requesting approval on
  creative or design deliverables.
- Multi-file changes outside the scope of an approved plan require
  explicit approval for the full changeset.
- **No commits without explicit user instruction.**
- Approval in one context does not extend to another — re-confirm before
  the next destructive or hard-to-reverse action.

---

## Coordination Rules

@../../.claude/docs/coordination-rules.md

---

## Technical Preferences (this project)

@technical-preferences.md

---

## Reference Docs (on-demand)

The following framework docs are **not** auto-loaded — they're listed
here so agents can `Read` them when relevant to the current work. This
keeps every session's startup context lean while preserving access.

### Framework docs (`../../.claude/docs/`)
- [`coding-standards.md`](../../.claude/docs/coding-standards.md) — code conventions; load when writing/reviewing source.
- [`context-management.md`](../../.claude/docs/context-management.md) — session state, compaction strategy, subagent use.
- [`directory-structure.md`](../../.claude/docs/directory-structure.md) — repository layout reference.
- [`hooks-reference.md`](../../.claude/docs/hooks-reference.md) — what each hook does, when it fires.
- [`rules-reference.md`](../../.claude/docs/rules-reference.md) — agent ↔ rule-kit mapping.
- [`skills-reference.md`](../../.claude/docs/skills-reference.md) — skill catalog.
- [`review-workflow.md`](../../.claude/docs/review-workflow.md) — PR review flow.
- [`setup-requirements.md`](../../.claude/docs/setup-requirements.md) — environment setup.
- [`templates/`](../../.claude/docs/templates/) — doc templates (GDD, ADR, sprint plan, etc.).

### Studio docs (`../../docs/`)
- [`COLLABORATIVE-DESIGN-PRINCIPLE.md`](../../docs/COLLABORATIVE-DESIGN-PRINCIPLE.md) — full collaboration protocol with examples.
- [`WORKFLOW-GUIDE.md`](../../docs/WORKFLOW-GUIDE.md) — end-to-end project workflow.
- [`engine-reference/`](../../docs/engine-reference/) — engine-specific APIs, breaking changes, best practices. Load the subfolder matching this project's engine.

### Project-local docs
- [`docs/adrs/`](docs/adrs/) — this project's architecture decision records.
- [`docs/tasks/`](docs/tasks/) — triage docs and implementation tasks.
- [`docs/architecture/`](docs/architecture/) — this project's architecture notes.

---

## Session State

When working on this project, maintain
[`production/session-state/active.md`](production/session-state/active.md)
as the recovery checkpoint. After any disruption (compaction, crash,
`/clear`), read this file first. See `context-management.md` (above) for
the conventions and the status-block schema used by the status line.

---

## Architecture Decision Log

Project-specific ADRs live in [`docs/adrs/`](docs/adrs/). Use
`/architecture-decision` to add a new one. Cross-cutting framework
decisions live in the framework's ADR location (currently being
consolidated).

---

## First-Session Checklist

If this project was just bootstrapped from `_template/`:

1. Replace `{{PROJECT_NAME}}` placeholders in this file with the real name.
2. Fill in the Identity & Stage table above — leave **Engine** and **Language** as their placeholder values; you'll set them later via `/setup-engine` once the design tells you what engine fits.
3. Initialize this project's own git repo: `git init && gh repo create Game_Words --private`.
4. Read the Operating Model section above out loud, or at least twice silently.
5. Ask the user whether he wishes to begin with a concept session under the cooperative-adversary model — suggest loading the `creative-director` agent as his sparring partner.
6. **Only after** concept, pillars, and an initial systems map are settled, run `/setup-engine` to pin engine, version, language, and pipeline into `technical-preferences.md`. Engine choice is downstream of the design, not a precondition for it.
