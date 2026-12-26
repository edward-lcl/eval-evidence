# Start here

This is the handoff router for Eval Evidence. The repository is intentionally in
development. A new teammate should be able to identify the current authority, choose a
bounded task, and prove completion without oral context from the original author.

The machine-readable companion is [`PROJECT_HANDOFF.json`](../PROJECT_HANDOFF.json).
When this page and that file disagree about status, stop and open a correction issue;
do not choose the more optimistic interpretation.

## Current state in one minute

- **Authority:** the latest protected commit on `main` is the development authority.
- **Current decision:** ready for a narrow Terminal-Bench/Harbor mapping review.
- **Not release-ready:** G2 structural CI is met, but upstream mapping review,
  campaign completeness, external emission, and final release authorization remain open.
- **Distribution:** `v0.1.0` is the latest tag; source identifies as `0.2.0rc1`, while
  `0.2.0` remains an unreleased final version and
  is not available from PyPI.
- **Supported claim:** deterministic per-trial evidence bundles and scoped local
  integrity/provenance checks.
- **Research decision:** the adversarial review and next experiments are frozen in
  [`research/DECISION_GATE_2026-08-15.md`](research/DECISION_GATE_2026-08-15.md);
  [`research/STATE_REGISTER.md`](research/STATE_REGISTER.md) distinguishes current
  proof, historical/local evidence, gaps, and hypotheses.
- **Unsupported claims:** campaign completeness, trusted-runner authenticity,
  leaderboard correctness, model ranking, or physical truth.
- **Research horizon (2026-08-16):** the
  [claim reconstruction study](research/CLAIM_RECONSTRUCTION.md) found that the layer
  above trial evidence is a missing *record* rather than a missing lineage abstraction —
  small, PROV-shaped, mostly owned by Harbor and publishers — with two genuinely new but
  small pieces (per-field evidence state; a claim-relative required-edge set checked
  against an expected set). Its placement recommendation, that Eval Evidence should own
  less, is a recommendation awaiting owner decision, not a gate change. No schema, CLI,
  or wire change follows from it.

Verify the checkout before doing work:

```bash
git status --short --branch
git rev-parse HEAD
git rev-list --left-right --count main...origin/main
```

Preserve unrelated working-tree changes. Use a feature branch or isolated worktree for
implementation, and keep one writer per checkout.

## Choose your role

| I am… | Read first | First useful action | Completion evidence |
|---|---|---|---|
| New teammate | this page, then the [README](../README.md) | run the synthetic quickstart and select one `ready` item in `PROJECT_HANDOFF.json` | command transcript plus any undocumented correction |
| Developer | [architecture](ARCHITECTURE.md), then [contributing](../CONTRIBUTING.md) | run tests and inspect the adapter/core boundary before editing | focused tests, full suite, and diff review |
| Repository owner | [maintainer handoff](MAINTAINER_HANDOFF.md) and [readiness gates](READINESS.md) | resolve an owner-only approval or release decision | dated sign-off with exact commit/artifact hashes |
| Terminal-Bench or Harbor maintainer | [five-minute review brief](TBENCH_REVIEW.md) | red-line the field mapping and answer the four requested decisions | recorded decisions and a reviewed G2 fixture |
| Paper author or reviewer | [paper alignment](PAPER_ALIGNMENT.md) and [trust model](TRUST_MODEL.md) | freeze the manuscript authority or review one acceptance-contract row | canonical revision plus row-level disposition |
| Agent | [`AGENTS.md`](../AGENTS.md), this page, then `PROJECT_HANDOFF.json` | choose one bounded item whose dependencies are met | tests, receipts, changed-path summary, and remaining gaps |
| Security reviewer | [security policy](../SECURITY.md), [trust model](TRUST_MODEL.md), and [harness hardening checklist](HARNESS_HARDENING.md) | test a documented threat boundary with synthetic input | minimal reproduction and scoped impact |

## How to choose work without asking the original author

1. Read `PROJECT_HANDOFF.json.next_work` in priority order.
2. Skip `blocked-owner-input` and `blocked-by-sequence` items unless the named approval
   or dependency is already recorded in the repository or issue.
3. Select one `ready` or `ready-for-review` item.
4. Read its `start_at` document and acceptance criteria.
5. State the supported claim and the claims your work will not establish.
6. Implement and validate only that bounded outcome.
7. Update code, tests, status, and reader-facing documentation together.

No silence means approval. If work would share genuine run data, materially broaden the
G2 claim, publish a release, change the paper authority, or claim upstream endorsement, stop at the owner or
external-approval boundary.

## Minimum local verification

```bash
python3 -m unittest discover -s tests -v
python3 scripts/verify_figure.py
uv build --offline --wheel --sdist --out-dir /tmp/eval-evidence-dist
python3 scripts/audit_distribution.py /tmp/eval-evidence-dist
```

For a release decision, also run the installed-wheel and tamper protocol in
[`DOGFOOD.md`](DOGFOOD.md), verify the exact GitHub Actions run, and complete the owner
sign-off in [`OWNER_WALKTHROUGH.md`](OWNER_WALKTHROUGH.md).

## What “handoff complete” means

Handoff readiness is not release authorization. It means an unfamiliar teammate can determine:

- which source is authoritative;
- what works and what is still unknown;
- which task is safe to start;
- who owns blocked decisions;
- what evidence closes the task; and
- which claims remain forbidden afterward.

If any of those answers require private verbal history, the handoff is not complete yet.
