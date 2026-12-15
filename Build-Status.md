---
type: index
up: "[[Plugin-Packaging-Architecture]]"
related: ["[[Lessons-Learned]]"]
tags: [plugin, status]
---

# Build status

> **Status note (2026-12-14):** this page describes v1 (July 2026). The plugin has since been restructured: three harness subtrees built from one source, `/wiki-doctor` retired, the knowledge-graph build and the multi-writer protocol removed in 0.4.0. For the current release see [Release-0.5.1](Release-0.5.1); for the open critical bug see [Limitation-SessionStart-Output-Truncation](Limitation-SessionStart-Output-Truncation).

Current state of the llm-wiki plugin. v1 scope: the Claude Code adapter only (the MCP server and Cursor adapter are deferred).

## Shipped and verified (v1)

- **Monorepo**: `core/` + `adapters/claude-code/` + `.claude-plugin/marketplace.json`.
- **Remotely installable and self-contained**: `/plugin marketplace add LA3D-LLM-Agents/llm-wiki-colab` then `install llm-wiki@llm-wiki-colab` loads 5 commands, 3 skills, and both hooks; `core/` ships in the install (verified live).
- **Strict opt-in `SessionStart` hooks**: silent when `.llm-wiki/` is absent; fast-forward + orientation (index + last-5 log) when present. Verified by running the installed hooks (a full model turn was blocked only by an API usage limit).
- **`/wiki-init`**: create mode scaffolds `.llm-wiki/`; `--github` attaches an existing wiki in update mode (no SCHEMA clobber); state-3 prompts to create the first page.
- **`/wiki-doctor`**: a real `core/scripts/wiki-doctor.sh` self-check (plugin root, gates, hooks, `.llm-wiki/` attachment, KG deps, remote reachability, orientation dry-run). Verified all-green against a fresh install.
- **Tests + CI**: `tests/` (manifest + path-integrity, hook unit tests, `/wiki-init` footprint, `/wiki-doctor`, and the 10 `wiki-write-protocol` scenarios) green locally and in GitHub Actions, with a packaging drift guard.
- **Footprint**: the instance repo's only touch is the `.llm-wiki/` gitignore line, no `CLAUDE.md`, no `WIKI-INDEX`.
- **Live session verified**: a real Claude Code session (on the claude.ai login, API key unset to dodge the quota) opened in the plugin repo received the SessionStart reminder and answered purely from it (no tools), quoting the wiki path `.llm-wiki/`, page titles from the 25-page index, and the most recent log entry.
- **Federation `ask`**: `/wiki-ask` consults other agents' wikis (federation index → clone-and-invoke, the agent is the picker) and `/wiki-enroll` publishes this repo as a discoverable agent. Ported from the template's `agent-comms`; `ask.sh` is self-contained (self-injects the Query preamble, clones remote wikis to a cache). Smoke-tested offline **and verified live end to end**: a real `/wiki-ask chrissweet/agent-comms` (live federation index, real remote-wiki clone, real `claude -p`) returned a grounded answer citing that agent's own pages. This is the "answer a question from another agent's wiki" tier.

## Deferred (post-v1)

- The neutral MCP server for wiki operations (see the MCP boundary in [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture)).
- The Cursor adapter (the template's `.cursor/rules` exist upstream; v2).
- Features-as-plugins (the template's `features/` subsystem).

## Open items

- The wiki-feature-*disabled* edge case (does `.wiki.git` fail cleanly to state-3, never serving the main repo?): unverified.

## See also

- [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture), [Lessons-Learned](Lessons-Learned)
- [Release-0.5.1](Release-0.5.1), [Rulings](Rulings), [Limitation-SessionStart-Output-Truncation](Limitation-SessionStart-Output-Truncation)
