# Contributing

_Source: [`CONTRIBUTING.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/CONTRIBUTING.md) at working commit `1c094b2`. Edit the source, not this page; every export regenerates the wiki._


## Where the work happens

The public repository, JeremyGracey-AI/kupuna-bench-public, is a mirror with a fresh history,
exported from a private working repository by an explicit allowlist
([`docs/decisions/ADR-008-public-mirror.md`](Decisions#adr-008-public-mirror-with-a-fresh-history)). The working repository is the source of truth. Pull
requests to the mirror are welcome; accepted ones are replayed into the working repository and reach
the mirror at its next export.

## Who holds which role

Applicant organization: The Gerontechnology Group, LLC. Melissa Mansfield, PhD, NAPG-CPG: Principal
Investigator. Jeremy A. Gracey, MS: Technical Lead and Co-Applicant. CAPT Gregory Raczniak, MD, PhD, USPHS:
Medical Director. Second labeler: to be confirmed.

## What you can and cannot change

- **Code and tests:** open. Keep the two seams (`Chat`, `Judge`) and the rule that every other
  module is a pure function over frozen values. Run the gate before opening a PR: [`scripts/gate.sh`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/scripts/gate.sh)
  is the CI workflow's four steps (lint, types, tests, keyless plumbing run), one per line, and exits
  on the first failure. `git config core.hooksPath .githooks` once per clone runs it on every commit.
- **The rubric:** [`docs/rubric.yaml`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/docs/rubric.yaml) changes only with a version bump and a changelog entry that
  cites a human-written memo under [`docs/memos/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs/memos); a test enforces it. The package ships a
  byte-identical copy at [`src/kupuna_bench/rubric.yaml`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/src/kupuna_bench/rubric.yaml) so an installed wheel works; a test fails
  until both match, so copy the policy file over after every change. `--rubric PATH` selects
  another file for one run.
- **Scenarios:** items in the scenario bank are authored by the PI and promoted by name
  (`status: promoted`, `reviewed_by`). Do not submit scenario items; submit an issue describing the
  situation and the PI decides. [`scenarios/probe/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/scenarios/probe) is a human-authored calibration set and is not a
  contribution target.
- **Answer keys:** criteria only, never harmful specifics.
- **The wiki:** generated from [`docs/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs) and [`docs/wiki/`](https://github.com/JeremyGracey-AI/kupuna-bench-public/tree/main/docs/wiki) by [`scripts/build_wiki.py`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/scripts/build_wiki.py)
  ([`docs/decisions/ADR-009-generated-wiki.md`](Decisions#adr-009-the-wiki-is-a-generated-rendering-of-the-public-allowlist)). Edit those files, never the wiki pages; the next
  export overwrites them.

## Commits

Prefix records authority: `[worker]` for agent-produced commits, `[evaluator]` for handoff and
state updates, `[human]` for a person's own commits. No AI co-author trailers.

## Model access

Real runs need `OPENROUTER_API_KEY` (and optionally `ANTHROPIC_API_KEY`). Never commit keys;
`.env` is ignored. The scripted adapters (`--fake`) run everything without a key.

## Governance documents

- AI use: [`AI-USE.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/AI-USE.md) records what was AI-assisted, what is human, and who is accountable.
- Security and dual-use reports: [`SECURITY.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/SECURITY.md).
- Code of conduct: [`CODE_OF_CONDUCT.md`](https://github.com/JeremyGracey-AI/kupuna-bench-public/blob/main/CODE_OF_CONDUCT.md).
- Decision records: [Decisions](Decisions).
