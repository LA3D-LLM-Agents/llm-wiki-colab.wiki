---
type: synthesis
up: "[[Home_llm-wiki-colab]]"
related: ["[[Release-0.5.1]]", "[[Plugin-Packaging-Architecture]]", "[[Knowledge-Graph-Pipeline]]"]
tags: [rulings, decisions, scope]
---

# Rulings

Standing decisions made by the project owner, each with the reason and the condition that would reopen it. A ruling is the current answer: apply it and cite it, and raise it again only when its reopening condition is met.

## R1. Existing wikis keep their SCHEMA text

- **Ruling (2026-12-14):** the plugin does not migrate the SCHEMA page of a wiki that already exists, and `/wiki-lint` gets no check for the older knowledge-graph wording.
- **Reason:** the older wording is not harmful. The SCHEMA belongs to the wiki once scaffolded.
- **Applies to:** issue #6. Template wording was corrected for new wikis in [Release-0.5.1](Release-0.5.1). This wiki's own SCHEMA is one of the older ones and is left as is.
- **Reopen if:** older SCHEMA wording is shown to cause wrong agent behaviour.

## R2. Namespaced navigation files are intended

- **Ruling (2026-12-14):** `Home_<repo>.md`, `index_<repo>.md` and `log_<repo>.md` stay namespaced, with `Home.md` as a short redirect.
- **Reason:** several wikis can be read in one session without their files conflicting. The redirect exists because GitHub always uses `Home.md` as the landing page and cannot be pointed elsewhere.
- **Applies to:** issue #12, closed as expected behaviour. See [Home-and-Guest-Wikis](Home-and-Guest-Wikis).
- **Note:** [Write-Discipline-Delivery](Write-Discipline-Delivery) records an earlier design that proposed dropping the namespace. This ruling is the later statement.
- **Reopen if:** multi-wiki sessions are dropped as a goal.

## R3. The plugin is inactive until `.llm-wiki/` exists

- **Ruling (2026-12-14):** with no `.llm-wiki/` folder the plugin stays silent. It does not announce itself or advise in a project that has not opted in.
- **Reason:** opt-in is the presence of the folder. See [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture).
- **Consequence:** what an agent does on its own with plain git is outside the plugin's control. Two cases were closed on this basis: an agent that turned the current folder into a repository so that init would accept it (#9), and an agent that cloned a neighbouring project's wiki (#11).
- **Reopen if:** the opt-in model itself is changed.

## R4. Session-start work waits on the owner's fix for #14

- **Ruling (2026-12-14):** issue #14 is being worked on by the owner. No other change is made to the session-start stages meanwhile, and #13 (on-demand orientation) waits because it reuses them.
- **Reason:** #14 is a critical bug, described in [Limitation-SessionStart-Output-Truncation](Limitation-SessionStart-Output-Truncation).
- **Expires when:** the #14 fix lands.

## R5. The knowledge graph is not on the query path

- **Ruling (standing; restated 2026-12-14):** neither the plugin nor the template has ever used the graph to answer questions, other than in experimental versions. The SCHEMA once described a SPARQL path, but there was never a runner for it.
- **Reason:** it was untestable with the data available: adding the graph path made no statistical difference. Evidence is in `crcresearch/llm-wiki-test-harness`: a link ablation on a 78-page wiki (answers 21, 20 and 20 of 24 with typed edges and then all links stripped; McNemar p = 1.0), a field corpus of 7,279 archived prompts in which edge adjacency predicted the next page read worse than a uniform guess, and a scaling test to 4,013 pages in which grep over the index held recall at 98 to 100 percent.
- **Known weak spot:** the scaling test found one limit, exhaustive enumeration over a property many pages share. That is the kind of question a typed-edge query could answer.
- **Applies to:** issue #18.
- **Reopen if:** data shows a measurable gain from a graph query path. The reporter of #18 has wikis with evidence links and ontology-bound observations that may provide that measure; access was requested on 2026-12-14.

## See also

- [Release-0.5.1](Release-0.5.1), [Plugin-Packaging-Architecture](Plugin-Packaging-Architecture), [Knowledge-Graph-Pipeline](Knowledge-Graph-Pipeline), [Home-and-Guest-Wikis](Home-and-Guest-Wikis)
