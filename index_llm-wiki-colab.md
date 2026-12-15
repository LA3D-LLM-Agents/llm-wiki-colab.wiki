---
type: index
up: "[[Home_llm-wiki-colab]]"
---

# Index — llm-wiki-colab

Catalog of all wiki pages, organized by category.

## Overview
- [Home](Home_llm-wiki-colab): project summary and navigation
- [Schema](SCHEMA_llm-wiki-colab): conventions and operations reference
- [Log](log_llm-wiki-colab): chronological record of wiki activity

## The plugin
- [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture): the design decision — a monorepo with a shared neutral core plus a thin per-vendor plugin; the `.llm-wiki/` opt-in model; the MCP-operations-vs-hooks boundary; the per-machine-install lifecycle.
- [Build-Status](Build-Status): v1 status — remotely installable, test-backed, CI green, strict opt-in, self-diagnosable via `/wiki-doctor`.
- [Release-0.5.1](Release-0.5.1): the 0.5.1 release (2026-12-14): what shipped, how it was cut without Cursor, live test results, and the outcome of each open issue.
- [Rulings](Rulings): standing decisions with reasons and reopening conditions (SCHEMA not migrated, namespaced files, opt-in silence, #14 hold, graph not on the query path).
- [Lessons-Learned](Lessons-Learned): bugs and insights from building the plugin (opt-in auto-clone, SCHEMA-overwrite, packaging gap, flaky tests, naming collision, live-test / API limit).
- [Home-and-Guest-Wikis](Home-and-Guest-Wikis): design direction for multi-wiki sessions — the local wiki is home, others are guests, with a non-pollution behavior protocol (never cross-file, address guests explicitly, attribute across wikis, pull-before/push-after). Accepted, not yet implemented.
- [Migrating-Template-Repos-to-the-Plugin](Migrating-Template-Repos-to-the-Plugin): how-to for moving an old fork-and-run template repo to the machine-global plugin — attach the wiki as `.llm-wiki/`, retire the in-repo machinery, and why removal is detection-first (`/wiki-doctor`) + git-native rather than a shipped uninstaller.
- [Disposition-Reframe](Disposition-Reframe): active recipe work — moving the ingest disposition reframe (preserve specifics as first-class retrievable structure) from the `wiki-source` skill (`recipe/disposition-capture`) to the SCHEMA template for cross-harness reach; the `disposition-in-schema` branch and the test harness's committed-plugin-ref approach.
- [Write-Discipline-Delivery](Write-Discipline-Delivery): the final architecture — one authored discipline (`core/templates/write-discipline.md`) spliced into SCHEMA + guidance + skills; `wiki-ingest`/`wiki-add`/`wiki-experiment`; the deterministic structural pre-commit gate; and removal of the `_<repo>` namespace (which is the root of the SessionStart injection fragility). Supersedes the Disposition-Reframe placement decision.

## Foundation (transferred from the template wiki)
- [Wiki-LLM-Pattern](Wiki-LLM-Pattern): compounding wiki vs RAG; the three-layer architecture.
- [Three-Operations](Three-Operations): Ingest, Query, Lint.
- [Typed-Edges-and-Frontmatter](Typed-Edges-and-Frontmatter): frontmatter conventions; edges as interface operations.
- [Edge-Types](Edge-Types): the canonical 16-predicate typed-edge vocabulary, referenced by the SCHEMA and by inline body annotations.

## Mechanisms (shipped by the plugin)
- [Verification-Gate](Verification-Gate): four-criteria pre-commit gate.
- [Discipline-Gates](Discipline-Gates): universal rationalizations always wrong.
- [Log-Entry-Attribution](Log-Entry-Attribution): the `by:` line; one commit per entry.
- [Knowledge-Graph-Pipeline](Knowledge-Graph-Pipeline): rdflib + pyshacl; SPARQL over wiki frontmatter.
- [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol): collision-free multi-writer pushes (`wiki_push`).
- [PostToolUse-Hook](PostToolUse-Hook): advisory write-time gate reminder.

## Lessons learned (transferred)
- [Lesson-Hook-Type-Matters](Lesson-Hook-Type-Matters): prompt-type hooks cannot be advisory.
- [Lesson-Parallel-File-Drift](Lesson-Parallel-File-Drift): same content in two files (maps onto `core/` vs the adapter's copied `core/`).
- [Lesson-Gitignore-Anchor-Propagation](Lesson-Gitignore-Anchor-Propagation): leading-slash `.gitignore` anchoring.
- [Lesson-Bash32-Empty-Array-Hazard](Lesson-Bash32-Empty-Array-Hazard): macOS bash 3.2 + `set -u` empty-array trap.
- [Lesson-Validation-Methodology](Lesson-Validation-Methodology): structural + behavioral testing.

## Open limitations (transferred)
- [Limitation-Prompt-Injection-Residual](Limitation-Prompt-Injection-Residual): dominant residual risk.
- [Limitation-Inverse-Edges-Missing](Limitation-Inverse-Edges-Missing): no declared edge inverses.
- [Limitation-SessionStart-Output-Truncation](Limitation-SessionStart-Output-Truncation): critical, issue #14: session-start output over the hook limit is cut to 2 KB, so the instructions, index and log never reach the model.
- [Limitation-Untested-Overlays](Limitation-Untested-Overlays): Cursor / none not behaviorally validated.
