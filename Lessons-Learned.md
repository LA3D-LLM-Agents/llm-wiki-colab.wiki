---
type: synthesis
up: "[[Plugin-Packaging-Architecture]]"
related: ["[[Build-Status]]", "[[Lesson-Parallel-File-Drift]]", "[[Lesson-Validation-Methodology]]"]
tags: [plugin, lessons]
---

# Lessons learned building the plugin

Bugs and insights from packaging the template as a plugin (2026-07-22). These are the plugin-specific counterparts to the transferred engineering lessons; each links to its template sibling where one applies.

## Always port, never reinvent

Standing rule for this project: where the template already ships functionality, **port it** and adapt only paths/framing; author fresh only what the plugin format genuinely requires (manifests, `hooks.json`, packaging, the new `/wiki-init` and `/wiki-doctor` commands). Ported code is tested code that behaves as expected; reinventing it risks regressions the port avoids. The rule was set after a sanity check found three port-vs-reinvent misses, now corrected: `wiki-reciprocity.py` was not ported (now ported verbatim, wired into `/wiki-lint`, with a test); the upstream `update_mechanics_test.py` was not ported (now ported, adding real `update_wiki` fast-forward coverage); and the ported commands/skills had been copied too literally, carrying unsubstituted `{{REPO_NAME}}` and `wiki/<repo>.wiki/` / `wiki/agents/` / `scripts/` paths (now adapted to `.llm-wiki/` and `${CLAUDE_PLUGIN_ROOT}/core/...`). The upstream test *harness* stays un-ported by design: it is welded to the template's instantiate/adopt model, so the plugin's runner is legitimately fresh.


## Per-machine install forces strict opt-in

A Claude Code plugin installs per machine (user scope), so its `SessionStart` hook fires in every repo. The ported `ensure-wiki.py` auto-cloned the wiki whenever `.llm-wiki/` was absent and the repo had any GitHub wiki, so a globally-installed plugin would attach in every wiki-bearing repo, the opposite of opt-in. Fix: the hook is now strict opt-in (present -> fast-forward; absent -> silent, no clone), and attaching lives only in `/wiki-init`. Lesson: a globally-installed hook must treat "absent" as "not opted in," never as "go fetch it."

## Attach must not re-scaffold a populated wiki

`/wiki-init --github` ran create mode after cloning, which overwrote a customized `SCHEMA` with the template default. It was benign only when the wiki's SCHEMA already equaled the template. Fix: re-detect mode after the clone, so attaching to an already-populated wiki runs update mode (append-missing-only), never overwriting.

## A marketplace install must be self-contained

The adapter's hooks and commands reference `${CLAUDE_PLUGIN_ROOT}/core/...`, but `core/` was gitignored and so missing from the pushed repo, so a remote install would have been broken. Fix: commit the assembled `core/` into `adapters/claude-code/core/` (root `core/` stays edit-canonical; `package.sh` re-syncs), guarded by a CI drift check. This is the two-file-drift footgun from [Lesson-Parallel-File-Drift](Lesson-Parallel-File-Drift), one level up.

## Check against what actually exists

`/wiki-doctor`'s spec called for a `wiki_push` dry-run, which does not exist. Replaced with a runnable reachability + clean-tree (push-ready) check. Lesson: a diagnostic that references a capability the code lacks is worse than no check, it reports green on a fiction.

## A SessionStart hook's stdout is model-context, not a user banner

The wiki "announcement" first shipped as a `<system-reminder>` printed to stdout with a note asking the model to repeat it. It showed once (right after a `/reload-plugins`, mid-session) and never on a fresh `claude` launch, because a SessionStart hook's stdout is injected into the *model's* context, not rendered to the user; the user only ever sees it if the model chooses to echo it, and on a cold start there is no assistant turn yet. The fix is the hook's top-level `systemMessage` JSON field, which Claude Code renders to the user directly. Note the coupled constraint: once a hook emits JSON, stdout must be *only* the JSON, so the model-facing blocks move into `hookSpecificOutput.additionalContext` in the same object. Lesson: for a user-visible session-start banner use `systemMessage`; reserve stdout / `additionalContext` for what the model should read. Sibling of [Lesson-Hook-Type-Matters](Lesson-Hook-Type-Matters).

## Injected context needs framing, not just delivery (and this gap was inherited)

Delivering content into the model's context is necessary but not sufficient; the model-facing text must FRAME it, or the model treats the task as unstarted. The SessionStart hook injected the index and last-5 log at turn 0, yet mid-session the model asked whether it had "checked the index" and moved to re-Read the file, because nothing in the orientation said "you already hold the index; treat it as read." Fixed in 0.1.3 with one orientation line plus a matching `guidance.md` reword. Checked whether porting introduced this: it did not. The source template's `session-start-hook.sh` injects the index the same way and states the "index in context at turn 0, memory not search" intent only in a *code comment* the model never sees; its model-facing orientation frames nothing either. So the gap is inherited, a template instance behaves the same, and the fix is an improvement upstream lacks. Lesson: a faithful port can carry a latent gap that only surfaces under new use (the visible-banner attempt is what put injected-context framing under scrutiny); audit that context is framed, not just delivered.

## Timing-sensitive tests need a retry, not a rewrite

The `wiki_push` race/retry scenarios flake under load (macOS git-index timing) though they pass 10/10 standalone. The runner retries that suite up to three times; the deterministic `test_*.sh` are never retried, so real regressions still fail hard. See [Lesson-Validation-Methodology](Lesson-Validation-Methodology).

## init-wiki.sh needed real surgery, not a repath

Porting the scaffolder required removing its `CLAUDE.md` writer (guidance rides the hook) and its `wiki/`-assuming WIKI-INDEX registration (it would have written into the project root, a footprint), repathing to `.llm-wiki/`, and fixing the ported lib-source path. Related: [Lesson-Gitignore-Anchor-Propagation](Lesson-Gitignore-Anchor-Propagation) (paths that silently anchor to the wrong repo).

## Attach must not mutate or commit the wiki

`/wiki-init` attaching to an existing wiki used to rewrite the SCHEMA, stamp pages, and append a gratuitous "frontmatter convention" log entry, then commit, un-pushed local commits that diverged a session's `.llm-wiki/` clone from the pushed remote (the SessionStart hook correctly flagged the divergence, exactly the write-protocol's `session-start-divergent` scenario). Fix: attach is now a no-op mutation, clone + gitignore + report, zero commits, and SCHEMA/convention drift is a `/wiki-lint` concern, not a silent attach side-effect. Lesson: a read-side operation (attach/orient) must never create local commits, or clones drift. (The all-10 `wiki-write-protocol` scenarios and `wiki_push` did port over and behaved correctly; the bug was `init-wiki.sh` creating the divergence, not the protocol failing to handle it.)

## Process lessons

- **Name collisions bite.** A pre-existing, unrelated `LA3D/llm-wiki-colab` (an ontology/SHACL repo, different org) shares this name; a local clone landed there first and the scaffold had to be backed out. Verify the remote before writing.
- **Headless and interactive quotas differ.** The live-session test could not be driven headlessly because the `ANTHROPIC_API_KEY` was over its usage limit; an interactive claude.ai session (different quota) is unaffected. The hooks' output was verified by running them directly.
- **Shell portability.** zsh does not word-split unquoted variables like bash; list-driven loops need newline lists or arrays. Cousin of [Lesson-Bash32-Empty-Array-Hazard](Lesson-Bash32-Empty-Array-Hazard).

## See also

- [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture), [Build-Status](Build-Status)
- [Release-0.5.1](Release-0.5.1): lessons from cutting that release
- Template siblings: [Lesson-Parallel-File-Drift](Lesson-Parallel-File-Drift), [Lesson-Hook-Type-Matters](Lesson-Hook-Type-Matters), [Lesson-Gitignore-Anchor-Propagation](Lesson-Gitignore-Anchor-Propagation), [Lesson-Bash32-Empty-Array-Hazard](Lesson-Bash32-Empty-Array-Hazard), [Lesson-Validation-Methodology](Lesson-Validation-Methodology)
