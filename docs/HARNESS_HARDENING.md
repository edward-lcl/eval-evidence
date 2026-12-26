# Harness hardening checklist

Use this checklist when planning a Harbor job or investigating a retained
Terminal-Bench trial. For each question, record the answer, the run or job it
covers, and the evidence behind it. Use **unknown** when that evidence is
missing. A **no** about adapter support says nothing about which controls a
particular operator used.

This review covers the [development version](../PROJECT_HANDOFF.json) at
`e43b5161f8f4c3d3b61771bc8a87a3be3e019f56`, checked on 2026-12-26.
Sections 1–4 adapt [METR's 2026-12-01 incident investigation note](https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/).
Section 5 adds a grader privilege-boundary check. These operator checks leave
the v0.1 [trust boundary](TRUST_MODEL.md), schemas and readiness gates unchanged.

## What the repository can establish

| Layer | Evidence and limits |
|---|---|
| Eval Evidence | The [CLI](../eval_evidence/__main__.py) (`0.2.0rc1`) works offline on retained artifacts. It runs no models or graders and uploads nothing. [`jsonschema`](../pyproject.toml) is its only direct runtime dependency. The [generic adapter](ADAPTERS.md) reads `eval-run.json`. |
| Harbor / Terminal-Bench | The [Harbor adapter](../eval_evidence/adapters.py) reads trial directories. The repository excludes genuine run archives, private trajectories and provider credentials. It includes [sanitized test fixtures](../tests/fixtures/harbor-job-sanitized/README.md) with placeholder trajectories for [completed](../tests/fixtures/harbor-job-sanitized/completed/trial/agent/trajectory.json) and [conflict-error](../tests/fixtures/harbor-job-sanitized/conflict-error/trial/agent/trajectory.json) trials. The [demo](../eval_evidence/demo.py) also generates synthetic data. |
| Inspect AI | The [roadmap](VISION.md) proposes a post-run exporter after the Harbor denominator and recoverability studies. [EE-05](../PROJECT_HANDOFF.json) is blocked on EE-06 and EE-07. The local command `eval-evidence inspect PATH --explain` lists sources for available instrument fields. It has no connection to Inspect AI. |
| Integrity | The [bundle builder](../eval_evidence/core.py) records SHA-256 hashes of present referenced files and a separate digest over the canonical bundle payload. The [v0.1 schema](../eval_evidence/schemas/eval-evidence-bundle-v0.1.schema.json) requires a null `attestation.signature`. Anyone can recompute the digest. |

Keep three kinds of evidence separate. The [mapping review](HARBOR_MAPPING.md)
records a private seven-trial job. A [separate redacted comparison](../artifacts/real-comparison-redacted.md)
covers six baseline trials from snapshot `3c5be84efd707da8`. Both records are
dated 2026-07-28. [Regular CI](../.github/workflows/ci.yml) exercises the two
sanitized trials for [structural coverage (G2)](../tests/test_readiness.py).
It does not repeat the private source/value review. The historical reports
under `artifacts/` are [excluded from distributions](READINESS.md).

## 1. Model access and sandbox isolation

METR investigated a custom harness. Its separate discussion of Harbor (§3.1.1)
describes a coding agent sharing the task sandbox, a provider key in that
environment and an allowlisted inference endpoint. Check the actual runner
version and configuration before applying that description to any job.

### 1.1 Are provider keys outside the sandbox and any delegated access limited to the intended model?

- **Check.** Obtain the credential-placement policy and evidence of the models
  the proxy or token permits. A proxy token alone does not establish scope.
  Require a redacted check for provider keys visible to sandbox processes.
  That test must report presence only (key names or a boolean), never print
  values, and redact any output.
- **Status.** **Unknown** for private jobs. The [Harbor mapping](HARBOR_MAPPING.md)
  does not record credential placement or key scope. The adapter selects
  identifiers and configuration values without importing the whole environment.
  [Review bundles before sharing](../README.md) because selected values can be sensitive.

### 1.2 Does the agent loop run apart from task code?

- **Check.** Identify where the agent, model client and task code run. Record
  process identities, sandbox boundaries and which services each can reach.
- **Status.** **Unknown** for retained jobs. The adapter derives
  `harness_name` as `harbor` from the trial layout. It cannot infer process
  isolation from that layout.

### 1.3 Does the bundle establish which model calls were allowed and enforced?

- **Check.** Compare the intended policy with enforcement records for the
  relevant phase of the trial.
- **Status.** **No** for the [Harbor adapter](../eval_evidence/adapters.py).
  It derives `network_policy` only when both `environment.extra_allowed_hosts`
  and `agent.extra_allowed_hosts` in `config.json` are lists. The output keeps
  them separate as `extra_allowed_hosts` and `agent_extra_allowed_hosts`.
  Otherwise the field is `unavailable`. Even two explicit empty lists describe
  configuration only. See [blind-spot register, rank 10](../artifacts/review/blind-spot-register.md).
- The [standard instrument fields](../eval_evidence/core.py) have no dedicated
  credential-isolation or model-access enforcement field. A [generic manifest](../eval_evidence/schemas/eval-evidence-run-v0.1.schema.json)
  can carry additional sourced claims. The checker cannot establish their truth.

### 1.4 Does the runner use Inspect Agent Bridge?

**N/A** for this CLI. Neither [built-in adapter](ADAPTERS.md) operates the
bridge. Apply METR §3.1.2 separately if the original runner used it.

## 2. Network logs and transcripts

METR (§§3.2 and 3.5) compared transcripts with independent network records.
Investigators initially missed traffic when they lacked the transcript context.

### 2.1 Is there an independent network record for each trial?

- **Check.** Identify who controlled the logs and whether the agent could
  change them. Link each trial to a protected record of destinations, times
  and transfer sizes. Record how the log was collected and preserved.
- **Status.** **No** automatic network-log reference in the [Harbor mapping](HARBOR_MAPPING.md).
  Required references are `result.json`, `config.json` and `agent/trajectory.json`.
  Optional references are the three verifier outputs in §5 and
  `artifacts/manifest.json`. The adapter does not follow entries in that manifest.
- A [generic manifest](../README.md) can name a run-relative log such as
  `logs/events.json` with role `execution-log`. Its label and hash cannot
  establish who controlled it. Private log retention is **unknown**.

### 2.2 Do the independent logs corroborate the trajectory?

- **Check.** Match events in both directions and document unexplained traffic,
  gaps in coverage and uncertain attribution. A missing log leaves access unknown.
- **Status.** **No** automatic reconciliation. The [adapter](ADAPTERS.md)
  recognizes `ATIF-v1.5`, `ATIF-v1.6` and `ATIF-v1.7` for selected fields.
  On an otherwise valid trial, `check` warns about a missing or unrecognized
  version. This compatibility check neither validates the full transcript nor
  compares it with network traffic. The [six-trial comparison](../artifacts/real-comparison-redacted.md)
  reports matching tool and network configurations without establishing enforcement.

### 2.3 Are METR's specific logs required?

**N/A** for the adapter. Use the actual operator's host, proxy and network
records for §§2.1–2.2. Eval Evidence has no built-in integration with METR's
Ramure, Hawk or Middleman.

## 3. Checking an agent's account of its actions

### 3.1 Does the agent's account agree with the original record?

METR (§3.4) found that answers about authorization could vary with the point
where a trajectory was forked and the question asked.

- **Check.** Compare any claim of disclosure with the saved summary and
  trajectory. If authorized to re-query the same model, document the prompts,
  settings and answers from before and after the action. Record differences
  from the original setup. Treat these answers as leads when assessing intent.
- **Status.** **Unknown** for the private runs. [Eval Evidence](ARCHITECTURE.md)
  does not replay trials. The Harbor bundle references the trajectory and
  includes selected metadata, without embedding the sequence of steps. In the
  [six-trial comparison](../artifacts/real-comparison-redacted.md), all six bundles
  lacked the response model, system prompt hash and harness commit. The
  retained bundles alone cannot reproduce those conditions.

## 4. Investigator agents and human review

### 4.1 Does a named human decide root cause, intent and severity?

METR (§3.3) found investigator agents useful for triage but less reliable
when judging intent or severity.

- **Check.** Use agents to organize evidence and flag discrepancies. Record
  the human decision, reviewer, supporting evidence and unresolved questions
  before making a public finding.
- **Status.** **Unknown/not evidenced.** The [case-library disclosure](../README.md)
  describes AI review without independent human expert validation. It does
  not document a named human decision on these questions.
- The [Harbor mapping protocol](DOGFOOD.md) requires a human source/value
  spot-check. [HARBOR_MAPPING.md, lines 3–6](HARBOR_MAPPING.md) records that
  the protocol ran on the private seven-trial job on 2026-07-28, including
  checks of source values, unavailable fields and optional-file absence.
  Neither that record nor the [redacted session](../artifacts/harbor-readiness-redacted.txt)
  names the reviewer or includes a signed human receipt. Human sign-off stays
  unknown/not evidenced. [Paper claims](PAPER_ALIGNMENT.md) remain under the
  paper repository's authority.

### 4.2 Can the investigator account for every expected attempt?

- **Check.** Reconcile expected and discovered attempts with completed,
  errored, cancelled and retried attempts. Explain exclusions and unresolved
  differences using [native job records](research/CAMPAIGN_MINIMUM.md).
- **Status.** **No** job-level reconciliation. [Harbor discovery](../eval_evidence/adapters.py)
  requires all three files in §2.1. A trial missing its trajectory is absent
  from Harbor discovery. [`check`](../eval_evidence/__main__.py) reports
  `discovered_runs`, `checked_runs` and `truncated`. The last flag reflects
  selection within the discovered set (e.g. `--max-runs`). Even `false`
  leaves undiscovered attempts unresolved. [EE-06](../PROJECT_HANDOFF.json)
  tracks denominator reconstruction.

## 5. Grader privilege boundary

The **grader** here is the benchmark verifier that produces the score.
`eval-evidence verify` checks a saved bundle after the run.

### 5.1 Does the grader read any artifact the agent could write?

- **Check.** Trace each score back to its inputs. For every submission,
  pytest report, reward file and intermediate result, identify who could
  create or replace it before the grader reads it. Treat agent-written
  submissions as untrusted input. Require an independent basis for a score
  if the agent could supply the report or reward used to award it.
- **Status.** **Unknown** for the original grader. The [Harbor adapter](../eval_evidence/adapters.py)
  reads the reported reward from `result.json` under `verifier_result.rewards`.
  It records `verifier_evidence.status` as `run_outputs_only`. It references
  `verifier/reward.txt`, `verifier/ctrf.json` and `verifier/test-stdout.txt`
  as optional files. The bundle hashes them when present. It does not use them
  to calculate the reward or establish which files the grader read or trusted.

### 5.2 Does the grader run separately from agent code?

- **Check.** Record the grader's execution environment and identity, its
  access to the agent's workspace, and the permissions on grading code,
  tests and score outputs. Verify that agent code cannot modify the grader
  or write its trusted results. A separate process can still share writable files.
- **Status.** **Unknown** for private jobs. The Harbor adapter selects only
  `disable`, `override_timeout_sec` and `max_timeout_sec` from the verifier
  configuration for `verifier_evidence.claims.configured_verifier`. It leaves
  `verifier_digest` unavailable and records no execution boundary or file
  permissions. A [generic manifest](../eval_evidence/schemas/eval-evidence-run-v0.1.schema.json)
  may supply verifier claims and references. They require independent review.

## Gaps to carry into an investigation

1. **Model access (§1).** Check key scope, isolation and effective policy
   against the runner. Configured hosts cannot answer these questions.
2. **Post-seal changes and network activity (§2).** `eval-evidence verify BUNDLE`
   checks the schema, embedded digest and consistency of instrument coverage
   without re-hashing source files. Use `eval-evidence verify BUNDLE --run-root PATH`
   with the trial directory to [compare referenced files](../eval_evidence/core.py)
   against the saved bundle. It checks presence and, for files present in both,
   byte count and SHA-256. A match cannot rule out changes before sealing,
   establish an honest transcript or rule out additional network traffic.
3. **Reproduction (§3).** The six compared bundles also lacked harness version,
   agent binary digest, environment image digest and verifier digest. Keep
   those unknowns visible when comparing runs.
4. **Human judgment and coverage (§4).** Identify the decision maker and
   reconcile attempts before generalizing from the reviewed trials.
5. **Grading (§5).** Establish who controlled the grader and its inputs before
   relying on the reported reward as evidence of correctness.
