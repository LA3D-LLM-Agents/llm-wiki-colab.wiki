---
type: decision
up: "[[Home_llm-wiki-colab]]"
decided_at: 2026-07-22
extends: "[[Wiki-LLM-Pattern]]"
related: ["[[Build-Status]]", "[[Lessons-Learned]]", "[[Multi-Agent-Write-Protocol]]"]
tags: [plugin, packaging, architecture, decision]
---

# Plugin packaging architecture

How this project repackages the `llm-wiki-memory-template` so the agent machinery stops living as vendor-specific files inside every fork, and instead travels as a shared neutral core plus a thin per-vendor plugin. Decided 2026-07-22; v1 (the Claude Code adapter) is built and installable, see [Build-Status](Build-Status).

## Question

The template was fork-and-run: the machinery that makes wiki-as-memory work (a managed `CLAUDE.md` block, `.claude/commands`, `.claude/skills`, hooks, a Cursor overlay, an update subsystem) lived in each instance repo. Updates were manual and drifted; the repo was polluted with vendor config other tools read; it was not portable. How should the template be packaged so updates are painless, vendor config stays out of the instance repo, and one neutral memory serves many agents?

## Options considered

- **Where ongoing agent behavior lives**: in-repo `CLAUDE.md` + `.claude/*` (drift, pollution) versus a per-vendor plugin updatable via `/plugin update` (painless, no pollution). Chose the plugin.
- **Where always-on guidance lives** (a plugin cannot edit `CLAUDE.md`): a `SessionStart` hook versus keeping `CLAUDE.md`. Chose the hook.
- **Repo shape for multiple vendors**: a monorepo (shared core once, per-vendor adapters, one CI) versus a polyrepo. Chose the monorepo.
- **What moves to MCP**: only the wiki operations to a neutral MCP server versus everything. Chose operations only (see the boundary below).

## Decision

A monorepo with a shared neutral core plus a thin adapter per vendor:

```
llm-wiki-colab/
  core/        neutral, shared: SCHEMA, gates, wiki-write-protocol, kg/, init-wiki.sh, lib/, templates
  adapters/claude-code/   the installed plugin: commands/, skills/, hooks/, plugin.json (+ core/ copied in)
  .claude-plugin/marketplace.json   self-exposing marketplace (source -> adapters/claude-code)
  tests/       repo-only CI: hook unit tests, /wiki-init footprint, /wiki-doctor, wiki-write-protocol scenarios
```

- **Neutral memory**: the project repo's GitHub wiki, cloned by `/wiki-init` into a gitignored `.llm-wiki/`. It carries the pages, index, log, and its own `SCHEMA`, so the memory is self-describing and portable to any agent.
- **Procedural core in the plugin, not the instance repo**: the gates ([Verification-Gate](Verification-Gate), [Discipline-Gates](Discipline-Gates), write-protocol), `wiki_push` ([Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol)), and the [Knowledge-Graph-Pipeline](Knowledge-Graph-Pipeline) ship with the plugin. Only the wiki's own `SCHEMA` travels with the memory.
- **Thin per-vendor adapter**: the Claude Code plugin (commands/skills/hooks) is v1; a Cursor adapter is v2.
- **Always-on guidance rides the `SessionStart` hook**, not `CLAUDE.md`.
- **Distribution**: the monorepo self-exposes `marketplace.json`; installed via `/plugin marketplace add LA3D-LLM-Agents/llm-wiki-colab` then `/plugin install llm-wiki@llm-wiki-colab`.
- **Instance-repo footprint**: nothing tracked except one neutral `.gitignore` line (`.llm-wiki/`). The packaging had to commit `core/` into the adapter so a marketplace install ships it, see [Lessons-Learned](Lessons-Learned).

### The MCP boundary (deferred)

A neutral MCP server is the vendor-neutral way to expose wiki operations (query/ingest/lint/push), written once and shared by every vendor. But MCP is agent-invoked and passive-optional, so operations can move to it while lifecycle behavior cannot: enforced gates and always-on guidance stay in hooks (MCP has no lifecycle primitive, and a gate behind a callable is not enforcement). Deferred past v1.

## Lifecycle and opt-in

The plugin installs per machine (user scope), so its `SessionStart` hook is present in every repo. The default is therefore off, and being an llm-wiki repo is an explicit per-repo, per-machine opt-in whose signal is the gitignored `.llm-wiki/` folder:

- `.llm-wiki/` **present** -> the hook fast-forwards it and injects orientation + index + last-5 log.
- `.llm-wiki/` **absent** -> silent no-op. The hook never auto-clones and never prompts; attaching is `/wiki-init`'s job only.

This strict opt-in was a correction: the ported hook originally auto-cloned in any repo with a GitHub wiki. See [Lessons-Learned](Lessons-Learned). `/wiki-init` resolves three states: local present -> fast-forward; local absent but the GitHub wiki exists -> clone into `.llm-wiki/`; neither -> prompt to create the first page.

## Testing

A repo-only `tests/` suite plus GitHub Actions CI: manifest validation and path-integrity, hook unit tests (opt-in silence, last-5-log, PostToolUse scoping), `/wiki-init` create-mode footprint, `/wiki-doctor` structural checks, and the transferred [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol) scenarios. A packaging drift guard fails if the adapter's copied `core/` falls out of sync with the canonical root `core/`. See [Build-Status](Build-Status).

## Rejected alternatives

- **Keep the machinery in the instance repo.** Rejected: drift, pollution, no portability.
- **Put guidance in `CLAUDE.md`.** Rejected: vendor-specific, pollutes the repo, and a plugin cannot edit it. The hook carries it.
- **Move all functionality (incl. gates) to MCP.** Rejected: MCP has no lifecycle primitive; enforced gates and always-on guidance would be lost.
- **Polyrepo.** Rejected: the shared core would duplicate and drift; the monorepo gives one source of truth and one CI.
- **Keep the template's own update / instantiate / adopt subsystem.** Rejected: superseded by `/plugin update` and `/wiki-init`.

## Revisit triggers

- Claude Code ships a first-class static plugin-instructions file: move the guidance there.
- MCP gains a deterministic lifecycle primitive: reconsider moving more behavior into a neutral server.
- A second vendor adapter (Cursor) lands: confirm the core/adapter split holds without leaking vendor specifics into `core/`.

## See also

- [Build-Status](Build-Status), [Lessons-Learned](Lessons-Learned)
- [Rulings](Rulings): standing decisions, including R3 on the opt-in model
- [Wiki-LLM-Pattern](Wiki-LLM-Pattern), [Three-Operations](Three-Operations)
- [Verification-Gate](Verification-Gate), [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol), [Knowledge-Graph-Pipeline](Knowledge-Graph-Pipeline)
- [Home-and-Guest-Wikis](Home-and-Guest-Wikis): the multi-wiki guest-access layer proposed on top of this project-centric packaging.
- [Migrating-Template-Repos-to-the-Plugin](Migrating-Template-Repos-to-the-Plugin): how to move an old fork-and-run template repo onto this packaging.
