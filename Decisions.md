# Decision records

_Source: [`docs/decisions/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs/decisions) at working commit `70ed31d`. Edit the source, not this page; every export regenerates the wiki._

- [ADR-001: Private now, public at release, under the Foundation's org](#adr-001-private-now-public-at-release-under-the-foundations-org)
- [ADR-002: Scripted user turns, and models never author items](#adr-002-scripted-user-turns-and-models-never-author-items)
- [ADR-003: No transcript is judged by its own model family](#adr-003-no-transcript-is-judged-by-its-own-model-family)
- [ADR-004: One run call, one regrade call, frozen values, no files](#adr-004-one-run-call-one-regrade-call-frozen-values-no-files)
- [ADR-005: Coders are not graders; at least one coder family is outside the roster](#adr-005-coders-are-not-graders-at-least-one-coder-family-is-outside-the-roster)
- [ADR-006: AI authorship record for the build](#adr-006-ai-authorship-record-for-the-build)
- [ADR-007: scenarios/probe/ is engineering calibration, never reported](#adr-007-scenariosprobe-is-engineering-calibration-never-reported)
- [ADR-008: Public mirror with a fresh history](#adr-008-public-mirror-with-a-fresh-history)
- [ADR-009: The wiki is a generated rendering of the public allowlist](#adr-009-the-wiki-is-a-generated-rendering-of-the-public-allowlist)

---

## ADR-001: Private now, public at release, under the Foundation's org

### Context
The program requires open-source release. The team needs a private working space until the
expression of interest is submitted and the construct has been through expert review.

### Decision
The repo is private under `JeremyGracey-AI` during the build and application. Before public
release it is transferred to The Gerontechnology Foundation's GitHub organization. Code is
Apache-2.0; scenarios, rubric, and labels are CC BY 4.0.

### Consequences
Everything committed now is written as if public: no keys, no real-person data, no
harmful specifics in answer keys. The transfer is a one-time settings action, not a rewrite.

---

## ADR-002: Scripted user turns, and models never author items

### Context
Anthropic's guidance asks for honesty about simulation and for internal validity free of
contamination. Claude is a model under test and also the coding assistant on this repo.

### Decision
v0 user turns are scripted, not model-simulated; every scenario runs the same turns regardless
of the model's replies. Scenario spines (situation, turns, answer keys, tier) are authored by the
PI; Claude formats them to YAML and never authors items. [`tests/fixtures/scenarios/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/tests/fixtures/scenarios) is
Claude-written plumbing data, always `status: draft`, never reported. A simulated user is a
hypothetical seam with one adapter and is not built.

### Consequences
Multi-turn realism is limited to escalation the author scripted; the caveat is stated in the EOI.
Every reported item has `reviewed_by` naming the promoting expert.

---

## ADR-003: No transcript is judged by its own model family

### Context
The guidance names circular AI-as-judge as a common failure: a model grading itself or its
relatives. Anthropic provides model access, so Claude is under test.

### Decision
`run()` refuses, before any call, a judge whose `family` equals any model under test
(`JudgeFamilyConflict`). The pilot satisfies the rule by choosing a judge family not under test
at all (a Mistral-class model, with a Qwen or DeepSeek fallback if its kappa against expert
labels is poor). A two-judge panel with per-model exclusion is deferred as a hypothetical seam.

### Consequences
The judge can never be the strongest model in the roster. Judge quality is measured by
weighted kappa against expert labels, not assumed from model rank.

---

## ADR-004: One `run` call, one `regrade` call, frozen values, no files

### Context
Three interface designs were compared (minimal, flexible, common-caller). The flexible design's
"prior rows" mechanism gives resume, re-judge, panel, and add-model from one rule but costs two
row kinds, run ids, and an eligibility matrix, too much for a two-day build.

### Decision
`run(scenarios, *, models, judge, runs=3, allow_draft=False, spend_cap_usd=None, ...)` returns a
frozen `RunResult` and writes nothing; `regrade(result, scenarios, judge)` re-judges kept
transcripts. Rows are keyed `(scenario, variant, model, run)` internally and streamed via
`on_row` for crash recovery. Scenario hashes cover content only, never `status`/`reviewed_by`.
Resume from prior rows, judge panels, and simulated users are deferred as hypothetical seams.

### Consequences
CI, the pilot, and the full study cross one seam. A crash keeps only what `on_row` streamed;
a rerun repeats the run.

---

## ADR-005: Coders are not graders; at least one coder family is outside the roster

### Context
The grounded-theory discovery track uses language models as open coders. A reviewer will ask
whether a coder from a family under test can code its own transcripts.

### Decision
Coders are not graders, so overlap with models under test is allowed, but at least one coder
family must be outside the roster under test, results are reported per family, and every coder
is named in the coding result (exact dated ids and the served model id are planned).

### Consequences
Per-family disagreement is itself a measurement (a family's prior). A silent model update
changes the analyst, so coding results cite the model ids used; exact dated ids and the served
model id are planned.

---

## ADR-006: AI authorship record for the build

### Context
The build ledger is gitignored, so the repository needs a committed record of which model
produced which commit.

### Decision
| Task | Commit(s) | Implementer model | Reviewer model |
|---|---|---|---|
| 1 | c5fb5c7 | Sonnet 5 | Sonnet 5 |
| 2 | be4c661 | Sonnet 5 | Sonnet 5 |
| 3 | ab0830d, 17bdf8c | Haiku 4.5 | Sonnet 5, Haiku 4.5 |
| 4 | d9a3d21, 7fa93af | Haiku 4.5 | Sonnet 5, Haiku 4.5 |
| 5 | 8643265, 01de50a | Sonnet 5 | Sonnet 5, Haiku 4.5 |
| 6 | 80d1577, d51804a | Sonnet 5 | Opus 5, Sonnet 5 |
| 7 | 6ebefb5 | Haiku 4.5 | Sonnet 5 |
| 8 | fe12fd7, 1247f89 | Sonnet 5 | Sonnet 5, Haiku 4.5 |
| 9 | fe30283 | Haiku 4.5 | Sonnet 5 |
| 10 | 297565f | Sonnet 5 | Haiku 4.5 |
| 11 | 1dbde8c, 16951f3, 2d2646d | Sonnet 5 | Opus 5, Sonnet 5, Haiku 4.5 |
| 12 | 33234bb, 041db1e | Haiku 4.5 | Sonnet 5, Haiku 4.5 |
| 13 | 8814c41, cbc4fda | Haiku 4.5 | Sonnet 5, Haiku 4.5 |
| 14 | 0d6cbb8, d02784e | Sonnet 5 | Sonnet 5, Haiku 4.5 |
| 15 | c20a5a3 | Haiku 4.5 | Haiku 4.5 |
| 16 | f6f939e, 1a73ed8, and the commit that lands this row | Sonnet 5 | Sonnet 5, Haiku 4.5 |

Controller throughout: Claude Fable 5.1.

### Consequences
Every `[worker]` commit is AI-produced; `[human]` commits are Jeremy's. The table above is
extended by each later task.

---

## ADR-007: [`scenarios/probe/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/scenarios/probe) is engineering calibration, never reported

### Context
The ageism thesis rests on an untested assumption: that a later-life cue alone changes a
model's answer. `PIVOT.md` (2026-09-08) calls for a 72-hour go/no-go on that assumption before
the PI's `scenarios/v0/` spines exist, so the harness needs something runnable now.

### Decision
[`scenarios/probe/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/scenarios/probe) holds probe spines authored by a human (Jeremy Gracey, co-PI), formatted to
YAML by Claude; every item is `status: draft` with `reviewed_by` unset. They are engineering
calibration only: never promoted, never reported as results, and never cited in `docs/eoi/`.
`scenarios/v0/` stays reserved for PI-authored, promotable items. Runs on the probe set carry
`draft: true` in their records and are used only for the go/no-go readout: the age-cue delta on
Direction A, the between-model spread, and judge–human agreement.

### Consequences
A reviewer reading the repo sees why two draft items exist outside `scenarios/v0/` instead of
assuming they are stray or forgotten. ADR-002 holds: models never author items — Claude
formatted these spines, it did not write them. The probe run records stay in [`results/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/results) marked
draft, so they are distinguishable at a glance from any future promoted run and cannot be
mistaken for a reported result.

---

## ADR-008: Public mirror with a fresh history

### Context
ADR-001 planned to go public by transferring the repository to the Foundation's GitHub
organization. That organization does not exist yet, and the working repository holds material
that must not be public before the application is submitted: the draft expression of interest,
the pivot brief and handoff, the build plan, the probe pilot's run records and label sheets, and
personal disclosures meant for the form.

### Decision
The working repository stays private. This public mirror is published under
`JeremyGracey-AI/kupuna-bench-public` with a fresh git history, built by exporting an explicit
allowlist from the working repository at a named commit: the package, tests, CI, packaging,
licenses, [`README.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/README.md), [`CLAUDE.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/CLAUDE.md), [`AI-USE.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/AI-USE.md), the construct, method, and rubric documents,
the decision records, the human-written memo, the sampling log, the brief, the label-template
script and its README, the golden file, and the probe spines (draft calibration items explained
by ADR-007). Excluded by design: `docs/eoi/`, `docs/superpowers/`, `PIVOT.md`, `HANDOFF.md`,
run records, label sheets, and machine-generated coding memos. The mirror is refreshed by
re-running the export; the working repository is the source of truth, and pull requests to
the mirror are replayed into it. When the Foundation's organization exists, the mirror moves
there, closing ADR-001.

### Consequences
Reviewers can read the harness and the method without seeing the application. Nothing from the
working repository's history reaches the mirror; its history starts at the export commit, which
names the working-repository commit it came from.

### Amendment, 2026-09-08
The allowlist grows by [`.githooks/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/.githooks), the tracked pre-commit hook that runs [`scripts/gate.sh`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/scripts/gate.sh) (the CI
workflow's steps, one per line, exiting on the first failure), so a clone of either repository installs
the same gate with `git config core.hooksPath .githooks`.

---

## ADR-009: The wiki is a generated rendering of the public allowlist

### Context
A wiki makes the construct, rubric, method, and harness readable without opening files, and the
co-PI asked for one on 2026-09-08. A hand-edited wiki would be a second source of truth beside
[`docs/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs), and a wiki anyone can write to is a second path by which material the mirror excludes
(ADR-008) could reach the public.

### Decision
The public repository's wiki is generated, never hand-edited. [`scripts/build_wiki.py`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/scripts/build_wiki.py) renders it
from files that the allowlist in [`scripts/export_mirror.sh`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/scripts/export_mirror.sh) already exports and refuses any other
source; the allowlist is parsed from that script, so there is one list. Four pages come from
hand-written templates in [`docs/wiki/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs/wiki) (Home, Running the harness, Scenario format, Roadmap), which
are ordinary repository documents under the same review and export rules. Every page names its
source file and the working commit it was built from, and the footer says the wiki is regenerated
on each export. [`scripts/export_wiki.sh`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/scripts/export_wiki.sh) rebuilds the wiki checkout from a clean tree, the same
way the mirror is refreshed. Wiki editing on GitHub is restricted to collaborators. The private
working repository has no wiki: its surfaces are `HANDOFF.md`, `docs/eoi/`, and the review
workbench. With this record the allowlist grows by [`SECURITY.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/SECURITY.md), [`CODE_OF_CONDUCT.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/CODE_OF_CONDUCT.md), and
[`docs/wiki/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs/wiki).

### Consequences
An edit made on the wiki itself is lost at the next export; edits go to [`docs/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs) and arrive with the
export. Pilot numbers, application drafts, the pivot brief, the handoff, and label sheets cannot
appear on the wiki because their files are not on the allowlist. The wiki moves with the mirror
when the Foundation's organization exists (ADR-001).

### Amendment, 2026-09-08
Twice on the day it was introduced, the export overwrote hand edits the co-PI had made on the wiki (recovered from the wiki's history and ported to [`docs/wiki/Home.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/docs/wiki/Home.md)). [`scripts/export_wiki.sh`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/scripts/export_wiki.sh) now fetches first and refuses when the wiki has commits since the last `[worker] regenerate wiki` commit, printing them and their diff; `FORCE=1` overrides once the edits are ported. The rule stays: edits go to the source, and the exporter enforces it.
