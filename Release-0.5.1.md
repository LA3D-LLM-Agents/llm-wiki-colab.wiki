---
type: synthesis
up: "[[Build-Status]]"
related: ["[[Rulings]]", "[[Limitation-SessionStart-Output-Truncation]]", "[[Lessons-Learned]]"]
tags: [plugin, release, issues]
---

# Release 0.5.1

Record of the 0.5.1 release of the llm-wiki plugin, cut on 2026-12-14: what shipped, how it was cut, and what happened to each open issue.

## What shipped

Published to `main` as commit `9c8d0ce` from `src` commit `115a5ed`, tag `v0.5.1`. The published tree differs from 0.5.0 in 21 files, the same set in each of the three harness subtrees.

| Change | Issue | Source commit |
|---|---|---|
| Ignore rule works when `.llm-wiki` is a symbolic link | #19 | `9b70a7b` |
| Ignore helper no longer takes a lock; concurrent session starts and a stale lock no longer warn | none | `4b9b0ae` |
| Ignore helper uses `os.chmod`, since `os.fchmod` is missing on Windows before Python 3.13 | none | `e8a0bb0` |
| SCHEMA, Edge-Types and verification gate stop describing a graph build as shipped | #6 | `80f501e` |
| README gains a "Not included" section (graph build, multi-writer protocol, `/wiki-doctor`) | #6 | `fdadf55` |
| Test fix: resolve the temp directory in `init_states_test.py` (macOS `/var` symlink) | none | `52dafd2` |

The symlink fix writes the rule `/.llm-wiki` with no trailing slash, and queries git without the slash only when the path is a link. A directory-only rule does not ignore a link, and git refuses a trailing-slash query for one (exit 128).

## How it was cut

The `cut-release` skill on `src` requires all three harness CLIs. Cursor was not available, so the release was made by running `build/publish.py` directly, which is how 0.5.0 was also made (its publish commit stamps only Claude and Codex versions, and it has no GitHub release page).

1. Push fixes to `src`; CI green.
2. Bump `VERSION`, push, CI green.
3. `uv run build/publish.py --branch main --allow-main`. Its gate runs the full deterministic suite locally.
4. `uv run build/publish.py --verify main --tag v0.5.1 --reachable-from src`.
5. Live harness tests for Claude and Codex.
6. `git push --atomic origin main v0.5.1`; the tag's CI run re-verifies the tree.

The bump must come after the precondition check: the skill's first step requires `VERSION` to equal the newest tag.

### Live test results (2026-12-14, macOS, against the 0.5.1 build)

| Harness | Version | Result |
|---|---|---|
| Claude Code | 2.1.347 | 168 passed, 0 failed |
| Codex | codex-cli 0.170.0 | 169 passed, 0 failed, 1 skipped for lack of `tmux` |
| Cursor | not installed | not run |

Cursor was not live-tested for this release. Nothing in 0.5.1 touches Cursor-specific code, and the deterministic Cursor tests passed in CI.

## Things learned while cutting it

- **The harness test parser breaks on new CLI versions.** `tests/harness/conversation.py` raises on unknown transcript items. Claude Code 2.1.347 emits `tool_addition` and codex-cli 0.170.0 emits `additional_tools`; both produced failures (4 on Claude, 14 on Codex) that said nothing about the plugin. Fixed in PR #20 against `src`, open at the time of writing.
- **The Claude live tests expect a credentials file.** `scripts/isolated-claude.sh` reads `~/.claude/.credentials.json`. On macOS the sign-in is in the Keychain, so the file has to be supplied through `ISOLATED_CLAUDE_AUTH`.
- **`tmux` is needed** for the Codex hook-approval test only.
- **`devenv` is not required.** The scripts run with `uv`, `git` and `git-cliff` on PATH.
- **macOS temp directories sit behind a symlink.** A test that compares a path from `tempfile` with one from `git rev-parse --show-toplevel` must resolve the first.

## Issue outcomes

Fourteen issues were open before the release. State on 2026-12-14:

| Issue | Outcome |
|---|---|
| #3 multi-link string edges dropped | Transferred to `LA3D-LLM-Agents/llm-wiki-marketplace#1`; fixed in `wiki-kg` 0.2.2 |
| #6 README and SCHEMA still imply KG tooling | Closed, fixed in 0.5.1 |
| #8 `wiki-enroll` unbound `CLAUDE_PLUGIN_ROOT` | Closed, already fixed in 0.5.0 |
| #9 init from the home folder | Closed; init now fails cleanly outside a repository |
| #11 agent cloned another project's wiki | Closed as outside the plugin's control |
| #12 GitHub Home page not the wiki home | Closed as expected behaviour |
| #19 symlinked `.llm-wiki` | Closed, fixed in 0.5.1 |
| #14 session-start output has no size budget | Open, critical; see [Limitation-SessionStart-Output-Truncation](Limitation-SessionStart-Output-Truncation) |
| #13 on-demand orientation | Open, waiting on #14 |
| #16 `wiki-eval` | Open for a per-wiki version; pointed to `crcresearch/llm-wiki-test-harness` |
| #18 promote the knowledge graph | Open; asked for access to the reporter's wikis and transcripts |
| #4, #15, #17 | Open, not yet answered |

The reasons behind the closures that were decisions, not fixes, are in [Rulings](Rulings).

## Related graph plugin fix

The knowledge-graph converter left this plugin in 0.4.0 and ships as `wiki-kg` in `LA3D-LLM-Agents/llm-wiki-marketplace`. Version 0.2.1 still kept only the first link of a string field such as `related: "[[A]], [[B]], [[C]]"`. Version 0.2.2 (merged 2026-12-15 UTC, commit `55478d3`) keeps every link, including GitHub-style links and list items that hold several links. The standalone `LA3D-LLM-Agents/wiki-graph` already had the wikilink fix and a parity check; `wiki-kg` does not have the parity check yet.

## See also

- [Build-Status](Build-Status), [Rulings](Rulings), [Limitation-SessionStart-Output-Truncation](Limitation-SessionStart-Output-Truncation), [Knowledge-Graph-Pipeline](Knowledge-Graph-Pipeline)
