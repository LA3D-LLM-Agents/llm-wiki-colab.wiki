---
type: decision
up: "[[Three-Operations]]"
related:
  - "[[Disposition-Reframe]]"
  - "[[Verification-Gate]]"
  - "[[PostToolUse-Hook]]"
  - "[[Plugin-Packaging-Architecture]]"
tags: [write-discipline, ingest, gate, namespace, packaging, decision, active]
---

# Write-discipline delivery, and namespace removal

How the one write discipline is authored once and delivered to every write path across harnesses, how the deterministic gate enforces the structural half, and why the `_<repo>` namespace on wiki files is removed. Supersedes the placement decision in [[Disposition-Reframe]] (which put the reframe in the `wiki-source` skill).

## Two layers

A wiki write has two halves, handled by two mechanisms:

- **Shaping (best-effort):** the *write discipline* — one paragraph, "treat the wiki as durable, queryable memory; preserve the specifics (exact quantities with units, named systems, conditions) as first-class retrievable structure; completeness is judged at the graph, not the page." It shapes *how* the agent writes. It cannot be guaranteed (reads decay, hooks can't shape an in-flight write), only made likely.
- **Enforcement (guaranteed):** a deterministic **pre-commit gate** on the wiki repo. Checks the *structural* invariants and blocks a non-compliant commit. The content half (did the specifics survive) is **not** gated, see "Out of scope."

## The single source of the instruction

The write discipline is authored **once**:

    core/templates/write-discipline.md

Nothing else states it; every delivery channel copies from this file at build/init time. This is the fix for the drift we hit when the same paragraph lived independently in an ingest prompt, a skill, and a SCHEMA branch.

## Delivery channels (all fed from that one file)

| channel | where it's spliced | when it's read | covers | decay |
|---|---|---|---|---|
| **SCHEMA** | `core/init-wiki.sh` splices it into generated `SCHEMA.md` as a `## Write discipline` section | when the agent reads SCHEMA at ingest | ingest, and cross-harness (Codex/Cursor read SCHEMA before they have a skill) | read-once, decays over a long session |
| **SessionStart injection** | `core/templates/guidance.md` includes it; `hooks/session-start.sh` injects guidance each session | every session start | self-determined / proactive writes (invoke no skill) | per-session |
| **Skills** | each adapter skill carries a `<!-- write-discipline -->` placeholder; `package.sh` substitutes the core file when assembling the adapter | when the skill loads (invocation) | invoked writes (`/wiki-ingest`, `/wiki-add`, `/wiki-experiment`, or auto-select) | fresh per invocation |

Each channel keeps its own decay profile; together they cover ingest, invoked, self-determined, and cross-harness. The gate sits underneath as the guarantee.

## Skills

Three thin leaves, each = mode-specific "what to capture" + the shared discipline (via placeholder):

- `wiki-ingest` (renamed from `wiki-source`) — ingest an external source.
- `wiki-add` (new) — a directed "add/update a page" write.
- `wiki-experiment` (kept) — file an experiment result.

SCHEMA `## Operations` mirrors this: `### Ingest` (a source) and `### Write` (own work: add / experiment / proactive), both pointing at the one `## Write discipline` block.

## The gate (enforcement)

    core/scripts/wiki-write-gate.py

Structural, deterministic, decidable with no judgment:

1. every content page is **registered** in an index,
2. **frontmatter** present (`type:` + `up:`),
3. a **log** entry was appended,
4. no **dead links**.

Installed by `init-wiki.sh` as the wiki repo's **pre-commit hook** (commit the hook + set `core.hooksPath`). Properties that make it the guarantee:

- **Cross-harness** — every harness commits through git, so it fires for Claude / Codex / Cursor alike, no per-adapter work.
- **Self-correcting** — the agent runs `git commit` via a shell; a non-zero hook exit is output the agent *sees*, so it reads the reason, fixes, and re-commits. (Unlike a PreToolUse deny, whose reason goes only to the user.)
- Ingest-regression-passed: replayed over 12 real ingest commits, 0 false-blocks, after calibrating the dead-link check to ignore inline math.

## Namespace removal

Drop the `_<repo>` suffix: `SCHEMA.md`, `index.md`, `log.md`, `Home.md` (was `SCHEMA_<repo>.md`, etc.).

Rationale:

- **The `.llm-wiki/` directory already is the namespace.** Each wiki lives in its own `.llm-wiki/`, so `index_<repo>.md` duplicates what the directory disambiguates.
- **The suffix is the root of the SessionStart injection fragility.** `session-start.sh` derives `REPO_NAME` from `git origin` to locate `index_${REPO_NAME}.md`; it silently no-ops when origin doesn't match (temp builds, forks, renames — see the template's build-path-injection finding). With plain `index.md`, the hook reads `.llm-wiki/index.md` unconditionally, no derivation, always fires. So removing the namespace is what makes the always-on injection (the self-determined-write channel) reliable.
- **It deletes the `<repo>` substitution machinery** from skills, prompts, and the gate.

Changes required (all in `core/`):

- `init-wiki.sh` — generate plain `SCHEMA.md` / `index.md` / `log.md` / `Home.md`; splice `write-discipline.md` into SCHEMA; install the pre-commit gate.
- `session-start.sh` — remove the origin-derivation; read fixed `.llm-wiki/{index,log,SCHEMA}.md`.
- skills + gate — drop the `<repo>` placeholders (keep the `<!-- write-discipline -->` placeholder).
- migration — rename `*_<repo>.md → *.md` in existing wikis (including this one).

**One dependency to confirm first:** the [[Home-and-Guest-Wikis]] multi-wiki design. If guests attach in **separate dirs**, plain filenames + dir-namespacing are fine. If anything **flattens multiple wikis into one dir**, plain `index.md` collides and the namespace earns its keep. Verify before the rename.

## Out of scope (future project)

- **Specifics-survival gate** (source quantities/entities present in the wiki). Not built: it requires knowing *which* specifics matter (semantic judgment), and sources are **PDFs** ingested as lossy `pdftotext` text, so mining them for specifics inherits the format-variant fragility (`110 million` vs `110M`, `0.96 A` vs `0.96 Å`) that made grading error-prone. At best a noisy warning, never a clean block. Content preservation stays **shaping-only** (the discipline; probe-validated on a fresh ingest).
- **Codex / Cursor adapters** — the skill channel is per-adapter; only `claude-code` exists today. SCHEMA + gate reach them for free; their skills come when the adapters are built.

## Validation so far

- SCHEMA-placement probe (branch `disposition-in-schema`, 1 paper via the harness `--plugin-ref` runner): the agent read SCHEMA and preserved the SDL specifics (cost tiers, six-campaign yields as a case-studies table, named systems as pages); gate clean; traceable to plugin SHA `60afe23`. n=1, a mechanism probe, not proof.

## See also
- [Rulings](Rulings): R2 (2026-12-14) keeps the `_<repo>` namespace, which is later than the namespace-removal proposal on this page
- [[Disposition-Reframe]] — the earlier (superseded) skill-placement decision and the disposition evidence
- [[Verification-Gate]] — the agent-run four-criteria gate this deterministic gate hardens
- [[Three-Operations]] — Ingest / Query / Lint; this reshapes the write operations
