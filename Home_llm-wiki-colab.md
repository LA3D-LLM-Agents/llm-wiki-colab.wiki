---
type: index
up: "[[Home_llm-wiki-colab]]"
tags: [meta, plugin]
---

# llm-wiki-colab

Durable memory for the **llm-wiki plugin**: a Claude Code (and later Cursor) plugin that packages the [llm-wiki](https://github.com/tobi/llm-wiki) memory pattern as installable, opt-in tooling, ported from [`crcresearch/llm-wiki-memory-template`](https://github.com/crcresearch/llm-wiki-memory-template). The plugin lives in this repo (`LA3D-LLM-Agents/llm-wiki-colab`); this wiki is its project memory, maintained by the plugin itself.

## Navigation

- **[Index](index_llm-wiki-colab)** — full catalog of pages
- **[Log](log_llm-wiki-colab)** — chronological activity
- **[Schema](SCHEMA_llm-wiki-colab)** — conventions and operations

## Categories

### The plugin
- [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture) — the design decision: a monorepo with a shared neutral core plus a thin per-vendor plugin, and the `.llm-wiki/` opt-in model.
- [Build-Status](Build-Status) — v1 status: remotely installable, test-backed, CI green, strict opt-in.
- [Lessons-Learned](Lessons-Learned) — bugs and insights from building it.
- [Disposition-Reframe](Disposition-Reframe) — **active**: moving the ingest disposition reframe from the `wiki-source` skill to the SCHEMA template for cross-harness reach; tracked branch work.
- [Write-Discipline-Delivery](Write-Discipline-Delivery) — **active/design**: one authored discipline spliced into SCHEMA + guidance + skills; structural pre-commit gate; `_<repo>` namespace removal. The definitive delivery architecture.

### Foundation (the pattern it implements)
- [Wiki-LLM-Pattern](Wiki-LLM-Pattern), [Three-Operations](Three-Operations), [Typed-Edges-and-Frontmatter](Typed-Edges-and-Frontmatter)

### Mechanisms (what it ships)
- Gates: [Verification-Gate](Verification-Gate), [Discipline-Gates](Discipline-Gates), [Log-Entry-Attribution](Log-Entry-Attribution)
- [Knowledge-Graph-Pipeline](Knowledge-Graph-Pipeline), [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol), [PostToolUse-Hook](PostToolUse-Hook)

### Lessons and limitations
- [Lesson-Parallel-File-Drift](Lesson-Parallel-File-Drift), [Lesson-Hook-Type-Matters](Lesson-Hook-Type-Matters), and more in the [Index](index_llm-wiki-colab)
- [Limitation-Prompt-Injection-Residual](Limitation-Prompt-Injection-Residual) and others

> Foundation, mechanism, lesson, and limitation pages are transferred from the `llm-wiki-memory-template` wiki and adapted for the plugin. Where the template said the wiki lives at `wiki/<repo>.wiki/`, this plugin uses `.llm-wiki/`, and the gates/scripts it references live under the plugin's `core/`.
