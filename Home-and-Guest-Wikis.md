---
type: decision
up: "[[Home_llm-wiki-colab]]"
decided_at: 2026-08-01
status: accepted, not yet implemented
extends: "[[Plugin-Packaging-Architecture]]"
related: ["[[Multi-Agent-Write-Protocol]]", "[[Lessons-Learned]]"]
tags: [plugin, design, multi-wiki, federation, boundary]
---

# Home and guest wikis

A design direction for how one agent should behave when it touches more than one wiki in a session: the local `.llm-wiki/` is the **home** wiki, every other wiki it reads or writes is a **guest**, and a small behavior protocol keeps guest work from polluting home and vice versa. Accepted 2026-08-01 as the model to build toward; the two concrete changes below are not yet implemented.

## Why this came up

The plugin was built **project-centric**: one repo, one `.llm-wiki/`, treated as *the* project's durable memory. The SessionStart injection names *the* wiki, the memory-boundary reminder is binary (user memory vs *the* wiki), and every `/wiki-*` command defaults to the local path.

Real usage is **agent-centric**: one operator plus the LLM hops across many wikis in a session, reading and often writing several. The plugin already has one foot in this model, the federation `ask` primitive, but that foot is **read-only** (clone-and-invoke; see [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol) for the write side). Reading *and writing* foreign wikis pushes past what the design explicitly supports. In practice the model segregates the work well, but that is emergent good behavior, not a designed guarantee.

## The model

- **Home wiki**: the `.llm-wiki/` attached to the current repo. It is what SessionStart injects, what `/wiki-*` commands default to, and the only wiki that owns this project's memory. Exactly one per session.
- **Guest wiki**: any other wiki the agent reads or writes. Two tiers:
  - **Local-foreign**: another repo's `.llm-wiki/` on the same disk. Already works today via raw `git -C … push`; this is the smooth case.
  - **Remote-foreign**: a wiki not present locally. Federation can *read* it (clone-and-invoke), but there is **no write path** yet.

## The behavior protocol

The non-pollution rules the agent should follow, stated so they are enforced by design rather than left to the model's judgment:

1. **Never cross-file.** Home-wiki content is never filed into a guest, and guest content is never filed into home. When a fact emerges, decide its owning project first, then write only to that wiki.
2. **Address guests explicitly.** A write to any non-home wiki names its target (path or slug) explicitly. No write defaults to a guest.
3. **Attribute across wikis.** A guest write stamps the originating project on the `by:`/log line, so provenance answers "written from project X into project Y," not just who authored it. Extends [Log Entry Attribution](Log-Entry-Attribution).
4. **Pull before, push after.** A guest write pulls the guest to current, edits, then pushes, so a stale clone-and-invoke cache can never be edited silently. This reuses `wiki_push` from [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol) rather than inventing a new mechanism.

## What to build (two light changes)

- **Reframe "the wiki" as "home + guests."** Change the SessionStart / memory-boundary language from singular to the home/guest framing above, with the non-pollution rule and the guest-attribution requirement made explicit. Cheap, high-leverage: it converts emergent segregation into an enforced instruction.
- **Give foreign writes a thin wrapper**: pull-before → edit → attribute → push. This is the write-side analog of the read-side `ask` primitive and closes the remote-foreign write gap plus the cache-staleness hazard, reusing existing `wiki_push` machinery.

## What NOT to build yet

Deliberately out of scope until the pain appears (YAGNI):

- A persistent working-set registry of known wikis.
- Per-wiki access-mode ACLs (read vs read-write).
- Multiple *home* wikis. The core stays project-centric; multi-wiki is a guest-access layer on top, not a flattening of every wiki into peers.

The framing decision underneath: the plugin's unit stays **one project = one wiki (home)**, with **one agent = many wikis** handled as guest access layered above it.

## Revisit triggers

- Guest writes become frequent enough that ad-hoc addressing starts misfiling: build the registry and/or access modes.
- A second home per session becomes a real need: revisit the single-home assumption.
- The federation `ask` primitive grows a write counterpart: fold the guest-write wrapper into it.

## See also

- [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture): the project-centric packaging this layers on top of.
- [Rulings](Rulings): R2 keeps the namespaced navigation files, for reading several wikis in one session.
- [Multi-Agent-Write-Protocol](Multi-Agent-Write-Protocol): the `wiki_push` machinery the guest-write wrapper reuses.
- [Log-Entry-Attribution](Log-Entry-Attribution): the attribution line the cross-wiki stamp extends.
- [Migrating-Template-Repos-to-the-Plugin](Migrating-Template-Repos-to-the-Plugin): how a repo reaches the plugin model this design assumes.
