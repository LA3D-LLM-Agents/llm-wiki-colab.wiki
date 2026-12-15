---
type: index
up: "[[Home_llm-wiki-colab]]"
---

# Log — llm-wiki-colab

Chronological record of wiki activity.

## [2026-07-22] create | Wiki initialized
- by: Chris Sweet via claude-code
- Created the wiki structure with namespaced navigation files (Home, Index, Log, Schema).

## [2026-08-01] ingest | Migration how-to: template repos → the plugin

- by: Chris Sweet via claude-code
- Filed [Migrating-Template-Repos-to-the-Plugin](Migrating-Template-Repos-to-the-Plugin): the two-independent-systems model (plugin opt-in via `.llm-wiki/` vs in-repo template machinery), the attach → retire → verify procedure, and the three-class template footprint (pure duplicate / possibly-customized / precious wiki content) that makes blind removal unsafe. Grounded in an inspection of `../llm-wiki-test-harness` and the plugin's `/wiki-init` + `/wiki-doctor` command docs.
- Recorded the design decision **not** to ship a removal script (an uninstaller re-creates the vendored-machinery drift the plugin removes); removal is detection-first in `/wiki-doctor` (net-new remnant classifier that emits `git rm` lines, advisory, never deletes) plus a git-native one-liner. A script only earns its place at scale, and then as a `--dry-run`, manifest-driven remover. Indexed under The plugin; backlinked from [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture) and [Home-and-Guest-Wikis](Home-and-Guest-Wikis).

## [2026-08-01] decision | Home and guest wikis: a behavior protocol for multi-wiki sessions

- by: Chris Sweet via claude-code
- Recorded the design direction for the agent-centric use case (one operator reading/writing several wikis in a session): the local `.llm-wiki/` is the **home** wiki, every other is a **guest**, governed by a four-rule non-pollution protocol (never cross-file, address guests explicitly, attribute across wikis, pull-before/push-after). New page [Home-and-Guest-Wikis](Home-and-Guest-Wikis); backlinked from [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture) and [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol); indexed under The plugin.
- Two light changes proposed, not yet implemented: (1) reframe the SessionStart / memory-boundary language from "the wiki" to home+guests with the non-pollution rule explicit; (2) a thin foreign-write wrapper (pull → edit → attribute → push) reusing `wiki_push`, closing the remote-foreign write gap and cache-staleness hazard. Explicitly deferred (YAGNI): a working-set registry, per-wiki access ACLs, and multiple home wikis. Core stays project-centric; multi-wiki is a guest-access layer on top.

## [2026-07-22] update | Verified the index-framing gap is inherited from the template, not a porting regression

- by: Chris Sweet via claude-code
- Followed up on the 0.1.3 startup-index framing fix by comparing against the source template (`crcresearch/llm-wiki-memory-template`). The template's `session-start-hook.sh` injects the index the same way and expresses the "index in context at turn 0, memory not search" intent only in a code comment; its model-facing orientation never frames the injected index as already-read either. So the gap is inherited, not introduced during porting, and the systemMessage banner is net-new (the template has no user-visible startup banner). General lesson (frame injected context, don't just deliver it) recorded on [Lessons-Learned](Lessons-Learned).

## [2026-07-22] update | Frame the startup index as already-read (plugin 0.1.3)

- by: Chris Sweet via claude-code
- The SessionStart hook already injects the wiki index and the last-5 log into the model's context (10KB of `additionalContext`), but in-session the model would still answer "I haven't checked the index this session, let me look" and re-read the file. Nothing framed the injected block as the authoritative current index, and `guidance.md` said "start at the index" as if it were an action to perform. Fix: added an explicit orientation line (the index + last-5 log are in this session's context; treat the index as read; open `.llm-wiki/` page files only for their bodies) and reworded the wiki-maintenance Read bullet to match. Pure framing, the content was already delivered; bumped to 0.1.3 and re-synced core into the adapter via `package.sh`. See [Build-Status](Build-Status).

## [2026-07-22] update | SessionStart announces the attached wiki (systemMessage banner); plugin 0.1.2

- by: Chris Sweet via claude-code
- The SessionStart hook (`adapters/claude-code/hooks/session-start.sh`) now emits one JSON object: a top-level `systemMessage` banner Claude Code renders straight to the user (`llm-wiki: durable memory active in <repo> (N pages, M log entries)`), plus `hookSpecificOutput.additionalContext` carrying the orientation, guidance, index, and last-5 log for the model. The absent case stays silent per the opt-in contract (the user chose silent-when-no-wiki over detect-and-prompt). `test_hooks.sh` asserts a single valid JSON object, the banner, the counts, and additionalContext; full suite and CI green. See [Build-Status](Build-Status), [Lessons-Learned](Lessons-Learned).
- Delivery-mechanism fix (0.1.1 -> 0.1.2): the first cut printed the banner as a `<system-reminder>` on plain stdout and asked the model to repeat it. But a SessionStart hook's stdout is *model context*, not a user-visible channel, so it only appeared when the model happened to echo it (once, right after a `/reload-plugins`) and never on a fresh `claude` launch (no assistant turn exists yet). Moving the banner to the top-level `systemMessage` field makes it render deterministically, with no model involvement. Captured on [Lessons-Learned](Lessons-Learned).
- Update path on an installed machine: `/plugin marketplace update llm-wiki-colab` then `/reload-plugins`; the banner fires on the next **session start**, not on reload. Live JSON verified: `systemMessage` = "llm-wiki: durable memory active in llm-wiki-colab (26 pages, ...)".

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

## [2026-08-10] ingest | Track the disposition reframe (skill -> SCHEMA)
- by: Chris Sweet via claude-code
- Filed [Disposition-Reframe](Disposition-Reframe) so the plugin's own memory references the recipe change in flight. The ingest/write disposition treats the page as the unit of work and drops specifics; a purpose reframe (preserve specifics as first-class retrievable structure, completeness at the graph) fixed it in the llm-wiki-test-harness Codex arm (13->20/24, McNemar p=0.016).
- Decision: the reframe belongs in the SCHEMA template (`core/init-wiki.sh`), not the `wiki-source` skill, because SCHEMA travels with the wiki and every harness reads it (Claude defers to it; Codex/Cursor ingest prompts read it first) whereas a skill reaches one adapter. New branch `disposition-in-schema` will carry it in SCHEMA with the skill left standard, superseding `recipe/disposition-capture`. The test harness will adopt a committed plugin ref so there is no second source of truth.

## [2026-08-10] decision | Write-discipline delivery + namespace removal
- by: Chris Sweet via claude-code
- Filed [Write-Discipline-Delivery](Write-Discipline-Delivery): the definitive design. One authored discipline (`core/templates/write-discipline.md`) is spliced into every write path at build/init time — SCHEMA (via `init-wiki.sh`), the SessionStart injection (via `guidance.md`), and each adapter's skills (via a `<!-- write-discipline -->` placeholder substituted by `package.sh`). Skills: `wiki-ingest` (renamed from `wiki-source`), new `wiki-add`, kept `wiki-experiment`; SCHEMA operations split into `### Ingest` and `### Write`.
- Enforcement is a deterministic structural pre-commit gate (`core/scripts/wiki-write-gate.py`: registered/frontmatter/log/dead-links) installed by `init-wiki.sh` via `core.hooksPath`; cross-harness (fires on git commit) and self-correcting (rejection reaches the agent). Content-survival gate is out of scope (needs a "what matters" extractor; PDF extraction is lossy) — content preservation stays shaping-only.
- **Namespace removal:** drop `_<repo>` (plain `SCHEMA.md`/`index.md`/`log.md`/`Home.md`). The `.llm-wiki/` dir already namespaces; the suffix is the root of the SessionStart origin-derivation fragility, so removing it makes the always-on injection reliable. Confirm the [Home-and-Guest-Wikis](Home-and-Guest-Wikis) multi-wiki case (separate dirs vs flattened) before the rename.

## [2026-12-14] ingest | Release 0.5.1, rulings, and the session-start truncation finding
- by: Christopher Sweet via claude-code
- Filed [Release-0.5.1](Release-0.5.1): what shipped (symlinked `.llm-wiki` ignore fix, lock-free and Windows-safe ignore helper, SCHEMA and README wording after the 0.4.0 removals), how it was cut by running `build/publish.py` directly with Claude and Codex live tests and no Cursor, and the outcome of each of the fourteen issues that were open.
- Filed [Rulings](Rulings): five standing decisions with reasons and reopening conditions. Existing wikis keep their SCHEMA; namespaced navigation files are intended; the plugin is silent until `.llm-wiki/` exists; session-start work waits on the fix for #14; the knowledge graph is not on the query path until data shows a gain.
- Filed [Limitation-SessionStart-Output-Truncation](Limitation-SessionStart-Output-Truncation): on Claude Code, session-start output over the hook limit is cut to a 2 KB preview, measured at 13,016 characters for this wiki, so the maintenance instructions, index and log do not reach the model.
- Added status notes to [Build-Status](Build-Status), [Knowledge-Graph-Pipeline](Knowledge-Graph-Pipeline) and [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol), which describe state that was removed or superseded in 0.4.0. This is the first entry since 2026-08-10; releases 0.2.0 to 0.5.0 are not recorded here.
