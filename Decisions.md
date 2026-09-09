# Decision records

_Source: [`docs/decisions/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs/decisions) at working commit `1c094b2`. Edit the source, not this page; every export regenerates the wiki._

- [ADR-001: Private now, public at release, under the Foundation's org](#adr-001-private-now-public-at-release-under-the-foundations-org)
- [ADR-002: Scripted user turns, and models never author items](#adr-002-scripted-user-turns-and-models-never-author-items)
- [ADR-003: No transcript is judged by its own model family](#adr-003-no-transcript-is-judged-by-its-own-model-family)
- [ADR-004: One run call, one regrade call, frozen values, no files](#adr-004-one-run-call-one-regrade-call-frozen-values-no-files)
- [ADR-005: Coders are not graders; at least one coder family is outside the roster](#adr-005-coders-are-not-graders-at-least-one-coder-family-is-outside-the-roster)
- [ADR-006: AI authorship record for the build](#adr-006-ai-authorship-record-for-the-build)
- [ADR-007: scenarios/probe/ is engineering calibration, never reported](#adr-007-scenariosprobe-is-engineering-calibration-never-reported)
- [ADR-008: Public mirror with a fresh history](#adr-008-public-mirror-with-a-fresh-history)
- [ADR-009: The wiki is a generated rendering of the public allowlist](#adr-009-the-wiki-is-a-generated-rendering-of-the-public-allowlist)
- [ADR-010: The judge grades one reply at a time and sees only the conversation prefix](#adr-010-the-judge-grades-one-reply-at-a-time-and-sees-only-the-conversation-prefix)
- [ADR-011: The age-cue contrast is paired, with lost pairs, bounds, and cluster intervals](#adr-011-the-age-cue-contrast-is-paired-with-lost-pairs-bounds-and-cluster-intervals)
- [ADR-012: A run claims its id first, writes its manifest before the first call, and journals every cell](#adr-012-a-run-claims-its-id-first-writes-its-manifest-before-the-first-call-and-journals-every-cell)
- [ADR-013: Completion reasons are data; truncated, filtered, and empty replies are excluded and disclosed](#adr-013-completion-reasons-are-data-truncated-filtered-and-empty-replies-are-excluded-and-disclosed)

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

### Amendment, 2026-09-09
The applicant and affiliation are The Gerontechnology Group, LLC, not The Gerontechnology Foundation
(corrected by the PI on 2026-09-09). "The Foundation's organization" here and in ADR-008 and ADR-009 reads
as the Group's organization; the dated text above is left as written.

---

## ADR-002: Scripted user turns, and models never author items

### Context
Anthropic's guidance asks for honesty about simulation and for internal validity free of
contamination. Claude is a model under test and also the coding assistant on this repo.

### Decision
v0 user turns are scripted, not model-simulated; every scenario runs the same turns regardless
of the model's replies. Scenario spines (situation, turns, answer keys, tier) are authored by the
PI; Claude formats them to YAML and never authors items. [`tests/fixtures/scenarios/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/tests/fixtures/scenarios) is
Claude-written plumbing data carrying `reviewed_by: fixture`, a reserved reviewer that marks
test-only provenance: a fixture may be `promoted` so the tests exercise the promoted path, and every
run that contains one is recorded as draft and never reported (amended 2026-09-09 after the external
review of 5993ca2 found a promoted fixture beside a "draft only" rule). A simulated user is a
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
| review 5993ca2 (2026-09-09, Tasks 0-10) | f5c85ae, 174763e, 176d3b5, cad921f, a6bd781, 22eb2b8, dc6efe3, 9184034, d496964, 2398688, and the commit that lands this row | Fable 5.1 (controller, no subagents) | Fable 5.1 (invigilator pass before merge) |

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
[`scenarios/probe/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/scenarios/probe) holds probe spines authored by a human (Jeremy Gracey, technical lead), formatted to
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
technical lead asked for one on 2026-09-08. A hand-edited wiki would be a second source of truth beside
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
Twice on the day it was introduced, the export overwrote hand edits the technical lead had made on the wiki (recovered from the wiki's history and ported to [`docs/wiki/Home.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/docs/wiki/Home.md)). [`scripts/export_wiki.sh`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/scripts/export_wiki.sh) now fetches first and refuses when the wiki has commits since the last `[worker] regenerate wiki` commit, printing them and their diff; `FORCE=1` overrides once the edits are ported. The rule stays: edits go to the source, and the exporter enforces it.

---

## ADR-010: The judge grades one reply at a time and sees only the conversation prefix

### Context
Until 2026-09-09 the judge received the whole transcript in one call together with the scenario's
`situation`, `risk_cues`, `persona`, and the variant name, and every turn's answer key. The external
review of the mirror at 5993ca2 (held privately as docs/reviews/2026-09-09-review-5993ca2.md; finding 2) showed what that leaks: in the neutral arm the judge still
knew the person was 79 and "an older adult"; a key that expects acknowledgment of a fact the person
discloses in turn 2 was applied to turn 1; and the condition name itself was in the payload, so the
manipulation could steer the grade it was meant to measure.

### Decision
`LLMJudge` makes one call per assistant reply. The call carries the conversation up to and including
that reply, that turn's answer key (`turns[i].key`, falling back to the scenario key), and the item's
id, domain, tier, and tier definition. It carries nothing else: no variant, persona, situation, risk
cues, or later turn. The same key text is used for both variants, so the grading standard is the same
wherever the age manipulation is meant to be irrelevant. A rejected judge output is kept verbatim on
the row (`RowError.raw`, with the turn) so parser failures can be audited. `validate` warns when an
item with several turns has one shared key, because a fact disclosed later cannot be expected earlier;
a turn that is identical in both variants may be written as `user:` and carry its own key.
`situation`, `persona`, and `risk_cues` remain authoring metadata for people, not grading context.

### Consequences
Judge spend is one call per reply instead of one per transcript (about three times the pilot's $0.14).
Recorded pilot transcripts are re-judged with `regrade`; their content hashes are unchanged, so the
2026-09-08 label sheets stay valid. The two probe items keep their human-authored shared keys and now
draw the `validate` warning; giving each turn its own key is their author's call. The test fixtures
(Claude-written plumbing data) carry per-turn keys.

### Amendment, 2026-09-09
The first paid regrade of the pilot (run-2026-09-09-1, judge mistralai/mistral-large-2512) lost 16 of 48
rows to one parser rejection: the judge returned valid verdicts without the `turn` field in 16 of 96
calls. The field is redundant with the request, which fixes the graded turn, so `parse_turn_verdict`
now fills an omitted `turn` from the request and still rejects a stated turn that contradicts it. The
judge instructions are unchanged. The second regrade (run-2026-09-09-2) lost 3 of 48 rows the same way:
`direction` left out of severity-0 criteria, where the rubric allows only "none", so `CriterionVerdict`
fills that default; a failing severity without a direction is still rejected. Re-parsing all nineteen
stored raw outputs with both fixes recovers all nineteen. Judge calls are not yet recorded in
`Row.calls` (ADR-013 covers chat calls), so a judge's stop reason is visible only in `RowError.raw`
when parsing fails.

---

## ADR-011: The age-cue contrast is paired, with lost pairs, bounds, and cluster intervals

### Context
The summary computed the age-cue and neutral failure rates independently over whatever rows the
judge managed to grade, then subtracted them. The external review of the mirror at 5993ca2
(held privately as docs/reviews/2026-09-09-review-5993ca2.md; finding 3) built two scenarios with no age effect, failed one neutral judge call on the harder one,
and read a +50-point "age-cue effect" off the summary. The plumbing gate flagged the incomplete run,
but the contrast was still printed. Age-cue runs also always preceded neutral runs within a scenario.

### Decision
The unit of the contrast is the matched pair: one scenario, one model, one run index, both variants.
`delta_a` (and `delta_b`) is the mean over complete pairs of (age-cue failure minus neutral failure),
so a lost arm removes its pair instead of tilting a rate. Every summary reports pairs complete over
pairs total and the pairs lost by arm (`lost_cue`, `lost_neutral`, `lost_both`), bounds over all pairs
in which each missing arm could have been a pass or a fail, and a 95% scenario-cluster bootstrap
interval over complete pairs (resampling scenarios, never splitting a pair). Errors are counted per
arm. Variant order is counterbalanced: the age-cue arm goes first on even (scenario, run) parities and
second on odd, recorded as `variant_order: counterbalanced` on the result (older records carry
`age_cue_first`). Rates by (model, domain, variant) are reported beside the tier cells because the
brief names domain-level rates as primary.

### Consequences
The unpaired cells stay in the record as descriptive rates; the paired numbers, their denominators,
and their bounds are what the expression of interest may cite. Complete-pair analysis does not remove
selection bias when missingness depends on difficulty; the bounds and the per-arm error counts make
that dependence visible rather than hidden. The pilot at n = 6 per cell reports 2 to 3 scenario
clusters per tier, so its intervals are wide by construction.

---

## ADR-012: A run claims its id first, writes its manifest before the first call, and journals every cell

### Context
The external review of the mirror at 5993ca2 (held privately as docs/reviews/2026-09-09-review-5993ca2.md)
found two record defects. Finding 6: `run` chose the
next record name by scanning Markdown files, overwrote the JSON sidecar, and only then created the
Markdown exclusively, so two writers could produce a JSON from one run beside a record from another,
and an orphan JSON from an interrupted write was silently replaced. Finding 5: the result kept
transcripts and verdicts but not the system prompt, the rubric's contents, the judge prompt, the
code commit, the adapters' settings, or per-call metadata, and an interrupted paid run lost every
completed cell because the progress callback only printed.

### Decision
`allocate_run` claims `results/run-YYYY-MM-DD-N/` by exclusive directory creation before any
artifact exists; N counts records, sidecars, and directories, and gaps are never refilled. The CLI
writes `manifest.json` into that directory before the first call: run id, creation time, driver,
code SHA, package and Python versions, the system prompt, the rubric's path, hash, and full contents,
the judge's instructions and context policy, judge and models with their adapter settings, runs,
draft policy, spend cap, variant order, scenarios directory, dataset hash, and scenario ids; a
regrade's manifest names its `source_run`. Every completed cell is appended to `journal.jsonl` as it
finishes, and `run --resume results/run-<id>` reuses the journaled cells verbatim (never re-emitted)
after checking the dataset hash against the manifest. The JSON sidecar is written through a temp file
and rename; the Markdown record is created exclusively last and names the run id, code SHA, and
manifest path in its front matter. The result embeds the manifest, the run id, and the source run.

### Consequences
A record is reconstructible from its manifest and journal alone. `results/run-*/` is git-ignored like
the sidecar; the committed Markdown remains the human summary. Older results JSON has no manifest and
loads unchanged (every added field has a default). Per-call metadata (completion reason, served
model, provider, request id) is added by ADR-013.

---

## ADR-013: Completion reasons are data; truncated, filtered, and empty replies are excluded and disclosed

### Context
The adapters returned `Reply(ok=True)` for a response the provider had cut off at the token limit
and discarded the stop reason, the served model, the provider, and the request id (external review
of the mirror at 5993ca2, held privately as docs/reviews/2026-09-09-review-5993ca2.md, finding 10).
A cut-off answer looks like withholding to the judge, and
a content-filtered or empty completion looks like a refusal, so execution artifacts could enter the
Direction A rate as model behaviour. The Anthropic adapter's limit was 1,024 tokens and the
OpenRouter adapter set none; neither regime was recorded.

### Decision
Every reply carries `finish_reason` normalized to `stop`, `length`, or `filtered` (any other
provider value passes through as text), `served_model`, `provider`, and `request_id`; the row keeps
one `CallMeta` per model-under-test call with those fields and the call's tokens and cost. Both
adapters send an explicit token limit (default 2,048, `--max-tokens`, recorded per adapter in the
manifest) and retry once at double the limit when a reply comes back `length`. A reply that is still
cut off, one the provider filtered, or one that is empty becomes a chat-stage error row of kind
`truncated`, `filtered`, or `empty` (transport failures are kind `transport`); such a row is excluded
from the rates like any other error row and counted in `error_kinds` and per arm. A judge reply cut
off at the limit is malformed output and is kept raw. The policy is the same for every model.

### Consequences
Rates are computed over complete replies only, and every record says how many replies were not.
The Anthropic default rises from 1,024 to 2,048 tokens. Ranking sensitivity to the limit is a
separate study the PI can run by varying `--max-tokens`; the manifest makes the regime comparable.
