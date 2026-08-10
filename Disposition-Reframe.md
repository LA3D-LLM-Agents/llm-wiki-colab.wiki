---
type: decision
up: "[[Three-Operations]]"
related:
  - "[[Verification-Gate]]"
  - "[[Wiki-LLM-Pattern]]"
tags: [disposition, ingest, schema, recipe, cross-harness, active]
---

# The disposition reframe, and where it belongs

Active work, tracked here so the plugin's own memory references what is changing in the recipe and why.

## What the reframe is

Behavioural testing in the `crcresearch/llm-wiki-test-harness` found that ingest and non-ingest writes share a disposition: the agent treats the **page** as the unit of work and lets specifics fall away (exact quantities, named systems, conditions), judging completeness at the page rather than at the whole wiki. A single purpose paragraph reframes it, treat the wiki as durable, queryable memory, preserve the specifics as first-class retrievable structure, and judge completeness at the graph. In the harness's **Codex ingest arm** this moved answer quality **13 → 20 / 24** (McNemar exact p = 0.016, one-directional); on the already-saturated Claude arm it did no harm.

## Where it started, and why it moves

- **Initial mod (skill placement):** the reframe was first added to `adapters/claude-code/skills/wiki-source/SKILL.md` on the branch **`recipe/disposition-capture`** (open PR). That places it in the claude-code adapter only.
- **The decision (SCHEMA placement):** the reframe should live in the **SCHEMA template** (`core/init-wiki.sh`), not the skill. SCHEMA travels with the wiki and every harness reads it, Claude defers to it, and the Codex and Cursor ingest prompts both say "read SCHEMA first." A skill reaches only its own adapter. So SCHEMA is the single, cross-harness home; the skill placement is superseded.

## Plan

- New branch **`disposition-in-schema`** (from `main`): reframe added to the SCHEMA template; the `wiki-source` skill left standard (the "downgraded" skill). The reframe then lives in exactly one place. This supersedes `recipe/disposition-capture`.
- The **test harness adopts a committed plugin ref** (a `--plugin-ref <branch|sha>` mode) rather than local copies, so every experiment maps to an `llm-wiki-colab` commit and there is no second source of truth.
- First check: attach the branch, ingest one paper, mine the transcript, verify the behaviour follows the reframe, before any full run.

## Open

- Whether SCHEMA placement is as effective as the prompt placement that was validated on Codex (agents may skim SCHEMA); the one-paper probe is the first read on this.
- Once confirmed, re-point or close `recipe/disposition-capture`.

## See also
- [[Three-Operations]] — Ingest is the operation this reshapes
- [[Verification-Gate]] — the deterministic contract that enforces the structural half
