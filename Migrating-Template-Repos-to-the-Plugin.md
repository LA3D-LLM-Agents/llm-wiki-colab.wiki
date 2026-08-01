---
type: reference
up: "[[Home_llm-wiki-colab]]"
extends: "[[Plugin-Packaging-Architecture]]"
related: ["[[Home-and-Guest-Wikis]]", "[[Lessons-Learned]]"]
tags: [migration, template, plugin, wiki-doctor, how-to]
---

# Migrating template repos to the plugin

How to move a repo that still carries the old fork-and-run `llm-wiki-memory-template` machinery over to the machine-global plugin, without losing the wiki content and without shipping a fragile uninstaller. Companion to [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture) (why the machinery left the repo in the first place) and [Home-and-Guest-Wikis](Home-and-Guest-Wikis).

## The two systems are independent

The plugin is **machine-global but opt-in per repo**, and its opt-in signal is a gitignored `.llm-wiki/` folder:

- `.llm-wiki/` **present** → the SessionStart hook fast-forwards it and injects orientation + index + last-5 log.
- `.llm-wiki/` **absent** → **silent no-op**.

A templated repo has no `.llm-wiki/`, so the plugin is already doing nothing there. What drives wiki behavior is the *in-repo template machinery*: root guidance (`llm-wiki.md`), `.claude/rules/`, `.claude/commands/`, `.claude/skills/wiki-*`, and the `wiki/` subsystem (`init-wiki.sh` + `wiki/<repo>.wiki/`).

So migration is two separate moves, not one:

1. **Turn the plugin on** — create `.llm-wiki/`.
2. **Turn the template off** — retire the in-repo machinery.

Do only step 1 and you run both at once. They collide: the template and the plugin both define skills with the **same names** (`wiki-experiment`, `wiki-lint`, `wiki-source`) and both deliver wiki guidance, so you get duplicate slash commands and doubled orientation.

## Procedure

1. **Attach the wiki as `.llm-wiki/`.**
   - Cleanest: `/wiki-init`. If the wiki is pushed to the repo's GitHub wiki it derives the remote (`<owner>/<repo>.wiki.git`), clones it into `.llm-wiki/`, and auto-adds the `.gitignore` line. (Caveat: the `--github` clone path is smoke-tested but still wants an end-to-end check; fall back to manual if it hiccups.)
   - Manual/offline: the template's `wiki/<repo>.wiki/` is already a clone of that same GitHub wiki with the right remote, so `git clone <wiki-remote> .llm-wiki` (or relocate the existing folder). Attach is non-clobbering and the plugin does not rewrite the SCHEMA, so existing pages carry over unchanged (the plugin's `core/` was ported from this template, same conventions).

2. **Retire the in-repo template machinery** (see the three classes below for what is safe to delete).

3. **Verify** with `/wiki-doctor` and confirm `.llm-wiki/` is gitignored.

Do **not** add a managed block to `CLAUDE.md`: the plugin deliberately keeps guidance out of it and rides the SessionStart hook instead.

## The template footprint is not uniform

The reason a blind removal is dangerous: the machinery falls into three classes that must be handled differently.

| Class | Examples | Action |
|---|---|---|
| **Pure duplicate** (plugin supplies it) | `.claude/skills/wiki-*`, `.claude/commands/`, `llm-wiki.md`, `wiki/init-wiki.sh` | safe to `git rm` |
| **Possibly customized** | `.claude/rules/memory-boundary.md`, wiki entries in `.claude/settings.json` | inspect first, then remove |
| **Precious — never delete** | `wiki/<repo>.wiki/` content | migrate to `.llm-wiki/` (step 1), then remove the old copy |

A script that treats these the same is how you lose a wiki. That asymmetry is the core reason the migration is detection-first, not script-first.

## Design decision: no removal script

A shipped uninstaller re-creates the exact problem the plugin was built to eliminate — vendored machinery that lives in the repo and drifts across versions (which template vintage is a given clone?). The elegant path puts each responsibility where it is authoritative:

- **Detection lives in the plugin.** The plugin already enumerates its own commands and skills, so it knows exactly what it now supplies, at the installed version, and can compute the collision set precisely. This belongs in `/wiki-doctor` (which today checks only plugin wiring, no remnant detection). The check classifies in-repo machinery into the three classes above and **prints the exact `git rm` commands** — advisory, never auto-deleting, and it warns loudly about the precious `wiki/<repo>.wiki/` dir. This matches the project's philosophy: opt-in, advisory, non-clobbering (the same reasons attach never rewrites a SCHEMA and hooks are advisory, see [Lessons-Learned](Lessons-Learned)).
- **The action lives in git.** Migration happens once per repo over a small, stable, repo-visible set of paths, so a documented `git rm -r … && git commit -m "migrate to llm-wiki plugin"` beats a script: it is inspectable as a diff, reversible with `git revert`, and adds nothing to the repo you are trying to de-clutter. One-time work earns docs and an advisory nudge, not permanent shipped tooling.

**When a script would earn its place:** only at scale (dozens of derived repos), and even then as a `--dry-run`-first, manifest-driven remover (the template's own sync/manifest subsystem recorded what it installed — remove that) rather than a hardcoded list. For a handful of repos, doctor-detection + `git rm` wins on every axis.

## Proposed `/wiki-doctor` remnant check

Net-new behavior to add to `core/scripts/wiki-doctor.sh`:

1. Detect in-repo template machinery at the known paths (`.claude/skills/wiki-*`, `.claude/commands/*`, `.claude/rules/*`, root `llm-wiki.md`, `wiki/init-wiki.sh`, `wiki/<repo>.wiki/`).
2. Classify each hit as duplicate / possibly-customized / precious by comparing against the plugin's own inventory.
3. Emit a `git rm` line per duplicate, an "inspect then remove" note per customizable, and a "preserve — migrate with /wiki-init first" warning for the wiki content.
4. Never delete. Exit status stays advisory (a remnant is a warning, not a structural FAIL), consistent with the current doctor contract.

## Caveat: the template's own test harness

`llm-wiki-test-harness` is the template's *test harness*, not an ordinary derived project — the `wiki/init-wiki.sh`, the `wiki_A…wiki_P` fixture clones, and `WIKI-INDEX.md` exist to exercise the template. Migrating it to the plugin would break the thing it exists to test. Run this procedure on real derived projects, unless the intent is specifically to retire the harness.

## See also

- [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture): why the machinery moved out of the instance repo into the plugin.
- [Home-and-Guest-Wikis](Home-and-Guest-Wikis): the multi-wiki model this migration lands you in.
- [Lessons-Learned](Lessons-Learned): the opt-in / advisory / non-clobbering discipline this procedure follows.
