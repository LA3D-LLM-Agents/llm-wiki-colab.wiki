---
type: index
up: "[[Home_llm-wiki-colab]]"
---

# Log — llm-wiki-colab

Chronological record of wiki activity.

## [2026-07-22] create | Wiki initialized
- by: Chris Sweet via claude-code
- Created the wiki structure with namespaced navigation files (Home, Index, Log, Schema).

## [2026-07-22] update | SessionStart announces the attached wiki; plugin bumped to 0.1.1

- by: Chris Sweet via claude-code
- The SessionStart hook (`adapters/claude-code/hooks/session-start.sh`) now leads with a one-line status the model surfaces to the user: `llm-wiki: memory ACTIVE ... (namespace, N pages, M log entries)`. The absent case stays silent per the opt-in contract, so it never announces "no wiki" across unrelated repos (the user chose the silent no-wiki behavior over detect-and-prompt). Added `test_hooks.sh` coverage for the announcement plus the page/log counts; full suite and CI green. See [Build-Status](Build-Status).
- Bumped the plugin to **0.1.1** (`adapters/claude-code/.claude-plugin/plugin.json`) so `/plugin marketplace update` version-detects the change instead of no-op'ing. Update path on an installed machine: `/plugin marketplace update llm-wiki-colab` then `/reload-plugins`; the announcement fires on the next **session start**, not on reload. Verified live: a fresh session reported "llm-wiki is active for this repo (26 pages, 8 log entries in namespace llm-wiki-colab)".

## [2026-07-22] update | Fixed the init-wiki attach quirk (no divergent commits); recovered Edge-Types

- by: Chris Sweet via claude-code
- `init-wiki.sh` update-mode (attaching to an existing wiki) used to rewrite the SCHEMA, stamp pages, and append a gratuitous "frontmatter convention" log entry, then commit, un-pushed local commits that diverged a session's `.llm-wiki/` from the pushed wiki. Attach is now clone + gitignore + report, zero commits; added `test_attach_idempotent.sh` (a second `/wiki-init` leaves HEAD and the tree unchanged). See [Lessons-Learned](Lessons-Learned).
- While resolving the divergence, recovered `Edge-Types.md` (the 16-predicate typed-edge vocabulary) that the original wiki seed had missed even though the SCHEMA and `Limitation-Inverse-Edges-Missing` reference it; added it to the wiki and index.

## [2026-07-22] update | Verified /wiki-ask live against a real federation agent

- by: Chris Sweet via claude-code
- Ran a real end-to-end ask (not just the offline smoke test): `ask.sh chrissweet/agent-comms "..."` fetched the live federation index, cloned the real `agent-comms` wiki, and `claude -p` answered from it, grounded in that agent's own pages (`Comms-Feature-Design`, `Agent-Matching-Specification`, `index_agent-comms`), pages not in this repo, and surfacing details (the `message`/`post` primitives, `--resume` fast-follow) that confirm it read the remote wiki rather than answering from session context. The clone-and-invoke federated consultation works, not just the wiring. (For this session only, the over-quota `ANTHROPIC_API_KEY` was unset so the call ran on the claude.ai login; `ask.sh` itself leaves auth to the environment.)

## [2026-07-22] ingest | Ported the federation ask primitive (/wiki-ask, /wiki-enroll)

- by: Chris Sweet via claude-code
- Ported the template's `agent-comms` ask primitive: `core/scripts/agent-comms/ask.sh` (verbatim, a self-contained clone-and-invoke that self-injects the wiki Query preamble and clones remote wikis to a cache) and `enroll.sh` (repathed to `.llm-wiki/`). Added `/wiki-ask` (federation discovery + direct clone-and-invoke; the agent is the picker, never the TTY picker) and `/wiki-enroll` (publish an agent Card + the `nd-llm-wiki` discovery topic). `test_ask.sh` smoke-tests usage plus an offline direct-mode resolve/clone/invoke; `/wiki-doctor` gained a `jq`/`curl`/`gh` deps check. Full suite and CI green. This is the federated "answer a question from another agent's wiki" tier, and it transferred cleanly because `ask.sh` is path-independent of `.llm-wiki/`.

## [2026-07-22] update | Porting-discipline follow-up: reciprocity linter, mechanics test, command path fixes

- by: Chris Sweet via claude-code
- Acted on the always-port rule: ported `wiki-reciprocity.py` verbatim (wired into `/wiki-lint`, with fixtures + `test_reciprocity.sh`), and the upstream self-contained `update_mechanics_test.py` (real added coverage of `ensure-wiki.py`'s `update_wiki` fast-forward, 19 checks). Fixed the ported commands/skills, which had been copied too literally (unsubstituted `{{REPO_NAME}}`, `wiki/<repo>.wiki/`, `wiki/agents/`, `scripts/` paths), now adapted to `.llm-wiki/` and `${CLAUDE_PLUGIN_ROOT}/core/...`. Full suite and CI green. See [Lessons-Learned](Lessons-Learned).

## [2026-07-22] decision | Porting discipline: always port tested code, never reinvent

- by: Chris Sweet via claude-code
- Standing rule: where the template already ships functionality, port it (tested code that behaves as expected) and adapt only paths/framing; author fresh only what the plugin format genuinely requires. Recorded on [Lessons-Learned](Lessons-Learned).
- Set after a sanity check found two misses in the build: the test harness was reinvented rather than ported, and `wiki-reciprocity.py` was not ported. Both are being corrected (porting reciprocity + evaluating the rest of the upstream test harness).

## [2026-07-22] update | Live session verified: the SessionStart reminder fires

- by: Chris Sweet via claude-code
- Confirmed end to end in a real Claude Code session (on the claude.ai login, with the rate-limited API key unset) opened in the plugin repo with `.llm-wiki/` attached: the model received the SessionStart reminder and answered purely from it (no tools), quoting the wiki path `.llm-wiki/`, page titles from the 25-page index, and the most recent log entry. Closes the live in-session open item on [Build-Status](Build-Status).

## [2026-07-22] ingest | Seeded the plugin plan, lessons, and curated template pages
- by: Chris Sweet via claude-code
- Filed the plugin's own memory: [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture) (the packaging decision), [Lessons-Learned](Lessons-Learned) (bugs and insights from the build), and [Build-Status](Build-Status) (v1 status).
- Transferred a curated set of foundation, mechanism, lesson, and limitation pages from the [`crcresearch/llm-wiki-memory-template`](https://github.com/crcresearch/llm-wiki-memory-template) wiki, adapted for the plugin: `.llm-wiki/` in place of `wiki/<repo>.wiki/`, gate and script paths under `core/`, and dead links to template-only pages removed.
- Skipped template-only machinery the plugin retires (sync/manifest, instantiate, template-vs-derived, adopt) and the template-project field reports (the model_fusion analyses, OKF alignment, the microelectronics applied example, implementation-status and corrections-log).
