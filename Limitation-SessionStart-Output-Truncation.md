---
type: synthesis
up: "[[Build-Status]]"
related: ["[[Release-0.5.1]]", "[[Rulings]]", "[[Lesson-Hook-Type-Matters]]"]
tags: [limitation, hooks, session-start, critical]
---

# Limitation: session-start output is truncated

On Claude Code the session-start hook's output is over the harness limit for hook output, so the model receives only the first 2 KB and never sees the wiki maintenance instructions, the index or the log. This is issue #14, open and critical as of 2026-12-14.

## What happens

1. The hook builds one block: an opening reminder, the guidance (memory boundary, then wiki maintenance behaviour), the whole index, and the last five log entries.
2. When that block is over the limit, Claude Code saves it to a file and gives the model a 2 KB preview with a note naming the file.
3. The model does not open the file unless something prompts it to.

## Measurements

| Session | Hook output | Delivered to the model |
|---|---|---|
| This project's wiki, 2026-12-14 | 13,016 characters | first 2 KB |
| A larger wiki, after each of three compactions, 2026-12-04 to 12-05 | about 41,600 characters | first 2 KB each time |

Section offsets in the 13,016-character output:

| Section | Starts at character |
|---|---|
| Opening reminder | 0 |
| Memory boundary | 1,107 |
| Wiki maintenance behaviour | 1,839 |
| Index | 3,971 |

The preview ends just after the "Wiki maintenance behaviour" heading. The larger wiki was cut at the same place (character 1,835). In both sessions the agent never read the saved file, and in both it under-used the wiki.

## What follows from it

- **Small wikis are affected.** 13 KB is already over the limit. The owner puts the limit at about 6,000 characters; that figure was not independently verified here.
- **Truncation is by position.** Only the start survives. The instructions come before the index, but the index pushes the total over the limit and the instructions are cut with it.
- **The instructions alone nearly fit.** Everything before the index is 3,971 characters.
- **It repeats.** The hook is registered with no matcher, so on Claude Code it runs on startup, resume, clear and after compaction.
- **The hook cannot be the only route.** In the larger-wiki session, one compaction had no hook record after it at all. Nothing in the plugin skips a run, so this looks like harness behaviour.
- **Codex and Cursor were not checked.**

## Direction

The whole output has to stay under the limit, with the instructions first: instructions plus a pointer to the index file, or an index trimmed to fit. The fix is the owner's work in progress ([Rulings](Rulings), R4). Issue #13, on-demand orientation, would give a second route and waits on this.

## See also

- [Release-0.5.1](Release-0.5.1), [Rulings](Rulings), [Build-Status](Build-Status), [Lesson-Hook-Type-Matters](Lesson-Hook-Type-Matters)
