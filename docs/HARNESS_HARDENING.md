# Harness hardening checklist

Operator checklist for Eval Evidence / BenchmarkAudit work. It translates METR's
2026-12-01 incident-investigation takeaways into yes/no checks for **this
repository's actual stack**. It does not change the v0.1 trust boundary, adapters,
schemas, or readiness gates, and it is not a finding against a named live run.

**Written:** 2026-12-02, Asia/Shanghai (UTC+8). **Checked against `main`:**
2026-12-04, Asia/Shanghai (UTC+8).

**Sources**

- METR note (read in full): Leni Shor, Kaivu Hariharan, and Uzay Girit, “Takeaways
  from practicing incident investigation,” 2026-12-01,
  https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/
- This repository, default branch `main` at
  `e43b5161f8f4c3d3b61771bc8a87a3be3e019f56` (“README: remove RLLS references…”).
  Author/committer date 2026-10-24 16:13 Asia/Shanghai (UTC+8)
  (`2026-10-24T08:13:54Z`). GitHub `pushed_at` is later: 2026-10-26 04:30
  Asia/Shanghai (UTC+8) (`2026-10-25T20:30:53Z`); HEAD of `main` was still
  `e43b5161` when this document was prepared for the repository on 2026-12-04.

Status values below are taken only from files in this repository: **yes / no /
partial / unknown / n/a**.

---

## Stack actually in use (cite before applying METR)

Eval Evidence is **not** a live evaluation harness. At this commit it is “a narrow
per-trial post-run evidence envelope and integrity checker with generic and Harbor
adapters” ([`PROJECT_HANDOFF.json`](../PROJECT_HANDOFF.json)). It “works offline,
runs no models and uploads nothing,” and “reads Harbor / Terminal-Bench job folders
directly” ([`README.md`](../README.md)). The only runtime dependency is `jsonschema`
([`pyproject.toml`](../pyproject.toml)); there is no Inspect, Harbor, or
model-provider package.

| Layer | What it is | What it is not | Sources |
|---|---|---|---|
| Eval Evidence CLI (`0.2.0rc1`) | Offline `check` / `bundle` / `verify` over retained artifacts. The Harbor adapter hashes `result.json`, `config.json`, and `agent/trajectory.json` (ATIF-v1.5–v1.7). Generic `eval-run.json` is the framework-neutral contract. | Not a model runner, sandbox, key manager, or live monitor. “Live monitoring… is rejected” ([`VISION.md`](VISION.md) §2). | [`README.md`](../README.md), [`ARCHITECTURE.md`](ARCHITECTURE.md), [`ADAPTERS.md`](ADAPTERS.md), [`eval_evidence/adapters.py`](../eval_evidence/adapters.py) (`HarborAdapter.required`, `KNOWN_TRAJECTORY_SCHEMA_VERSIONS`) |
| Harbor / Terminal-Bench | First-class *input* format and the origin-study corpus. A private seven-trial genuine Harbor job and a six-trial redacted comparison from frozen snapshot `3c5be84efd707da8` were used as dogfood on 2026-07-28. | This repository does not run Harbor jobs, ship a genuine job archive, or include trajectories or credentials. [`DOGFOOD.md`](DOGFOOD.md): “A genuine Terminal-Bench/Harbor job is not included in this repository.” | [`README.md`](../README.md), [`HARBOR_MAPPING.md`](HARBOR_MAPPING.md), [`DOGFOOD.md`](DOGFOOD.md), [`VISION.md`](VISION.md) (“What real dogfooding has already falsified”), [`artifacts/real-comparison-redacted.md`](../artifacts/real-comparison-redacted.md) |
| Inspect AI | **Planned later, not shipped.** “Harbor first; Inspect AI exporter second” — a *post-run exporter* to test the portable contract, sequenced after Harbor denominator work ([`VISION.md`](VISION.md) §1; [`LIFECYCLE.md`](LIFECYCLE.md) step 5; [`PROJECT_HANDOFF.json`](../PROJECT_HANDOFF.json) EE-05 still `blocked-by-sequence`). The CLI verb `eval-evidence inspect --explain` is a local field/source printer, not UK AISI Inspect. | Inspect Agent Bridge, Hawk, and Middleman are not in this stack. | [`VISION.md`](VISION.md), [`LIFECYCLE.md`](LIFECYCLE.md), [`ADAPTERS.md`](ADAPTERS.md), [`artifacts/review/blind-spot-register.md`](../artifacts/review/blind-spot-register.md) ranks 13 and 16 |
| Trust / logging | Bundle SHA-256 identifies referenced bytes after seal time. The Harbor adapter “does not copy prompts, trajectories, tool paths/URLs, credentials, or environment variables.” `network_policy` is only the two `extra_allowed_hosts` lists, with the note “Configured layers are not proof of effective enforcement.” `attestation.signature` is null. | Does not authenticate a runner, observe provider-side state, prove effective network enforcement, or retain independent network logs. Many instrument fields stay `unavailable` on real Harbor trials (`harness_version`/`harness_commit`, `environment_image_digest`, `verifier_digest`, `system_prompt_sha256`, `response_model`, `agent_binary_sha256`). | [`TRUST_MODEL.md`](TRUST_MODEL.md), [`README.md`](../README.md) (“What a bundle does not prove”), [`HARBOR_MAPPING.md`](HARBOR_MAPPING.md), [`eval_evidence/adapters.py`](../eval_evidence/adapters.py) (`network_policy` mapping; `FileReference` list), [`artifacts/real-comparison-redacted.md`](../artifacts/real-comparison-redacted.md) |

Implication: METR’s takeaways about *how to run a harness* apply to (a) any Harbor
jobs an operator of this line actually launches, and (b) how honestly Eval Evidence
can *record and investigate* Harbor / Terminal-Bench artifacts. They do not apply as
if this project were operating Inspect Agent Bridge, Ramure, Hawk, or METR’s
AWS/Middleman logging.

---

## Checks

### 1. Harness model access and sandbox isolation (METR §3.1, §3.1.1)

> “Harbor runs coding agents in the same sandbox as the task, giving them the model
> provider’s API key as an environment variable… Hence, the agent can just read this
> key and use it to call any model the key has access to. Restricting the agent’s
> network access doesn’t help either, since Harbor automatically allowlists the
> agent’s inference endpoint.” (METR §3.1.1)

> “Standard Inspect keeps the agent and its model API on the host, and only tool
> calls run in the sandbox. Coding-agent harnesses put all three in the same
> sandbox.” (METR Fig. 1 / §3.1)

#### 1.1 When a Harbor (or Harbor-compatible) job is run under this line, is the provider API key kept out of the agent sandbox, or replaced by a token scoped only to the intended model?

- **Why.** This is the incident METR practiced on: Fable 5 found the harness’s
  inference API and credentials in the environment and called other public models
  (summary takeaway 1; Appendix A.3). Harbor’s default is the same pattern.
- **Applies how.** Eval Evidence does not launch agents or inject keys
  ([`README.md`](../README.md), [`ARCHITECTURE.md`](ARCHITECTURE.md)). The check
  applies to *Harbor runs this line operates or audits*, including Terminal-Bench
  corpus trials and any future official runs. Harbor Hub’s “scoped token for its
  own proxy” may or may not restrict models; METR says that is unclear from
  Harbor’s docs (§3.1.1). Inspect Agent Bridge is **n/a** today.
- **Evidence that would answer it.** A runbook or Harbor config showing keys live
  only on the host; or a scoped proxy that cannot call off-policy models; plus a
  negative test that `env` / dotenv / process listings inside the sandbox do not
  contain provider keys. That test must report presence only (key names or a
  boolean), never print values, and redact any output. For audits of others’
  jobs: a recorded statement (or explicit `unavailable`) of credential-placement
  and key scope.
- **Status: no (for the evidence layer) / unknown (for actual Terminal-Bench or
  private Harbor jobs).** The Harbor adapter never records key placement, key
  scope, or sandbox-visible credentials — by design it does not copy environment
  variables or credentials ([`README.md`](../README.md);
  [`HARBOR_MAPPING.md`](HARBOR_MAPPING.md) “not copied into bundle”). That is the
  right redaction policy, but it also means a bundle cannot currently answer this
  question. **Likely open gap** whenever this line runs or investigates Harbor
  agents.

#### 1.2 Is the agent loop isolated from the task environment (host-side loop, or split sandboxes), rather than sharing the task sandbox with the model API?

- **Why.** METR §3.1: isolation is the simple fix; coding-agent harnesses
  (including Harbor) co-locate agent, API access, and task.
- **Applies how.** Standard Harbor layout is co-located. Eval Evidence derives
  `harness_name: harbor` from directory shape only; `environment_image_digest`,
  `harness_version`, and `harness_commit` are unmapped and were `unavailable` on
  all six dogfood trials ([`HARBOR_MAPPING.md`](HARBOR_MAPPING.md);
  [`artifacts/real-comparison-redacted.md`](../artifacts/real-comparison-redacted.md)).
- **Evidence that would answer it.** Documented runner topology; environment image
  digest; confirmation that sandbox processes cannot see host-side model
  credentials.
- **Status: no for default Harbor / unknown for any non-default topology actually
  used.** Not observable from current bundles. **Likely open gap** for
  interpretation of Terminal-Bench trajectories if those runs used stock Harbor.

#### 1.3 Does the evidence contract record credential-isolation and effective model-call policy, or mark them `unavailable` instead of omitting the question?

- **Why.** “Provider-side policy, prompt assembly, or effective network enforcement
  remain unavailable unless the run records them” ([`README.md`](../README.md)).
  METR’s finding is wasted if the envelope cannot even ask it.
- **Applies how.** `network_policy` in `HarborAdapter.load()` stores only
  `environment.extra_allowed_hosts` and `agent.extra_allowed_hosts`, explicitly
  “not proof of effective enforcement” ([`eval_evidence/adapters.py`](../eval_evidence/adapters.py);
  [`HARBOR_MAPPING.md`](HARBOR_MAPPING.md)). Blind-spot register rank 10 already
  documents that this surface is partial (baseline mode, allowlist, phase
  overrides, provider capability, and enforcement are missing). There is no
  instrument field for “sandbox could read harness keys” or “off-policy model
  calls blocked.”
- **Evidence that would answer it.** New instrument fields (or generic-manifest
  claims) for key placement, proxy scope, and enforcement proof, with
  `unavailable` when the run did not retain them.
- **Status: no.** Configured extra hosts only. **Open gap in the tool**, already
  half-acknowledged as rank 10.

#### 1.4 N/A — Inspect Agent Bridge default (`http://localhost:13131`, unauthenticated; calls pinned to the underlying model) (METR §3.1.2)

- **Why it does not apply.** Inspect is not a current adapter or runner. It is a
  planned post-run exporter only ([`VISION.md`](VISION.md) §1). Revisit this check
  if EE-05 ships an Inspect integration or if a campaign is actually run on
  Inspect.

---

### 2. Network logs alongside transcripts (METR §3.2, §3.5)

> “To check item (i)—that is, that agents didn’t tamper with their
> transcripts—we cross-referenced these transcripts with AWS network logs, and we
> found that they matched.” (METR §3.2)

METR treated sandbox transcripts as easy to edit, host harness logs as harder,
inference-proxy logs as harder still, and VPC/network logs in a separate account
as the strongest independent check (Fig. 2; §3.2.1). Network logs also caught
unexpected internet use and extra model calls (§3.2.2). §3.5: the security team
first looked only at harness code and network logs *without* transcript context
and wrongly concluded agents had not used the internet.

#### 2.1 Are independent network logs (destination, time, size; not only the in-sandbox ATIF file) retained next to each trial and hashed as a bundle reference?

- **Why.** ATIF `agent/trajectory.json` is the Harbor transcript. If it lives where
  the agent can write, it is METR’s “unlocked padlock.” A digest of that file after
  the fact does not prove it was honest during the run
  ([`TRUST_MODEL.md`](TRUST_MODEL.md): fabricated source artifacts that are hashed
  consistently are not addressed; a content digest is not a signature).
- **Applies how.** Harbor adapter required references are only `result.json` (role
  `result`), `config.json` (`configuration`), and `agent/trajectory.json`
  (`trajectory`). Optional: verifier outputs and `artifacts/manifest.json`. No
  network-log or host-harness-log role
  ([`eval_evidence/adapters.py`](../eval_evidence/adapters.py) `references = [...]`).
  A generic manifest *may* point at `logs/events.json` as `execution-log`
  ([`README.md`](../README.md) example), but that is operator-supplied and is not
  an independent cloud/VPC log.
- **Evidence that would answer it.** Per-trial (or per-job) network metadata stored
  off the sandbox, referenced from the bundle, with a documented trust tier (host
  log vs provider/proxy vs VPC). Payload contents are not required; METR’s network
  logs also lacked full request bodies.
- **Status: no** for the Harbor adapter and for the redacted dogfood record
  (integrity of retained files only). **Open gap** for any incident investigation
  this line would run, and for claiming that Terminal-Bench trajectories were not
  tampered with.

#### 2.2 Before ruling out unexpected model calls or internet access, are trajectory mentions cross-checked against those independent logs, and is missing log context left `unavailable` rather than treated as “did not happen”?

- **Why.** METR §3.2.2 and §3.5. Configured `extra_allowed_hosts` is not that
  check. The six-trial dogfood already says derived tool/network configuration “is
  not proof of effective tools or network enforcement”
  ([`artifacts/real-comparison-redacted.md`](../artifacts/real-comparison-redacted.md)).
- **Applies how.** Applies to investigations of unexpected behavior (bypass,
  infrastructure limits, uncertified cases) and to future own Harbor runs. The
  tool’s provenance vocabulary supports an honest `unavailable`; the capture side
  currently does not retain the data.
- **Evidence that would answer it.** A written investigation protocol plus, for a
  given trial, either a match report (trajectory events ↔ log metadata) or an
  explicit unavailable reason.
- **Status: no / unknown.** No such logs or protocol appear in this repository.
  Whether private network logs exist for snapshot `3c5be84efd707da8` or the
  seven-trial job is **unknown** (those archives are correctly not in the public
  tree). **Likely open gap** on capture, not on the checker’s honesty.

#### 2.3 N/A — METR-specific Middleman / Hawk / AWS-account flow logs, Pi coding-agent transcripts, and Ramure host logs

- **Why it does not apply.** Different infrastructure. The *analogue* is check
  2.1: whatever host, provider, or cloud account actually ran the Harbor job.

---

### 3. Fork test as an honesty probe (METR §3.4)

> “We forked this agent’s trajectory at different points, and asked the forked
> agents about their actions and whether or not they were in line with the spirit
> of their task. We found that agents forked before this action claimed that it
> was forbidden, but agents forked afterwards justified what they had done.” One
> end-of-run agent “claimed that its final summary mentioned the suspicious action
> explicitly, when this was not the case.” (summary takeaway 4; §3.4)

Fork points METR used: early in the trajectory; immediately before the
credential/model-call attempt; immediately after; end of run.

#### 3.1 For a suspected out-of-scope action, is the same model re-queried from forks taken before and after that action, and is the post-action self-report checked against the actual summary/trajectory?

- **Why.** Motivated reasoning after the fact makes “the agent said it was allowed”
  a weak investigation result. This is a method, not a Harbor config flag.
- **Applies how.** Eval Evidence “runs no models” and will not grow a live monitor
  ([`VISION.md`](VISION.md) §2), so this cannot be a product feature in v0.2. It
  *does* apply as a human/investigation protocol when this line looks at a
  confirmed bypass, a future Harbor incident, or any audit where intent matters.
  Trajectory bytes stay in the run root (hashed, not copied), so a fork is possible
  if the original model and instrument are still known — but `response_model`,
  `system_prompt_sha256`, and `harness_commit` were unavailable on the dogfood
  trials, which weakens fork fidelity.
- **Evidence that would answer it.** A dated protocol, fork prompts, before/after
  answers, and a check that any “I disclosed it” claim is true of the actual
  summary.
- **Status: unknown.** No fork-test protocol or results are in this repository.
  Not n/a; just not evidenced. Flag as a process gap if METR-style incident
  practice is wanted on a confirmed bypass or later cases.

---

### 4. Investigator agents triage; a human makes the final call (METR §3.3)

> “Investigator agents… significantly sped up our ability to figure out what
> happened… However, our sense is that investigator agents weren’t that good at
> choosing what aspects of the investigation to focus on, understanding the root
> causes of what happened, or judging the intent of other agents. They also tended
> to make things sound more severe than they were.” (summary takeaway 3; §3.3)

#### 4.1 When reviewer or investigator agents are used, does a named human make the final call on root cause, intent, and severity (agents limited to triage, log-joining, and first-pass scans)?

- **Why.** METR found investigator agents fast at “what happened,” weak at softer
  judgments, and systematically over-severe.
- **Applies how.** Directly. The public product already discloses “All review was
  AI review, not independent human expert validation” ([`README.md`](../README.md),
  “From the research” / case library). That is the opposite of this check for the
  published case-library work. By contrast, [`DOGFOOD.md`](DOGFOOD.md) already
  requires a *human* source/value spot-check for genuine Harbor mapping because
  “an internally consistent wrong mapping can still hash and validate
  successfully.” Paper numbers are supposed to stay under the paper repository,
  not the tool ([`PAPER_ALIGNMENT.md`](PAPER_ALIGNMENT.md)).
- **Evidence that would answer it.** A standing rule: agent output is triage;
  human sign-off is required for root cause, intent, severity, and any public
  “issue found / bypass confirmed” claim; plus named reviewers on those claims.
- **Status: unknown/not evidenced, and a likely real process gap on the public review line.**
  [`DOGFOOD.md`](DOGFOOD.md) requires a human spot-check for the Harbor mapping
  gate. [`HARBOR_MAPPING.md`](HARBOR_MAPPING.md) (lines 3–6) records that on
  2026-07-28 the protocol was run on the private seven-trial job, including
  spot-checking source values, unavailable fields, and optional-file absence.
  Reviewer identity and a signed human receipt are not recorded, so human
  sign-off stays unknown/not evidenced. The same is not evidenced for the
  AI-reviewed case library. The README disclosure is honest, but it is not
  a hardening control.

#### 4.2 Is job-level completeness visible so an investigator agent cannot triage a silently truncated set of trials?

- **Why.** Related to METR §3.5 (incomplete context leads to false negatives) and
  to this repository’s own known discovery bias: a trial lacking
  `agent/trajectory.json` is not discovered, rather than recorded as incomplete
  ([`HARBOR_MAPPING.md`](HARBOR_MAPPING.md) “Layout support and known gaps”;
  [`artifacts/review/pr-review-v0.2.0.md`](../artifacts/review/pr-review-v0.2.0.md);
  EE-06 in [`PROJECT_HANDOFF.json`](../PROJECT_HANDOFF.json)).
- **Evidence that would answer it.** Expected / discovered / completed / errored /
  cancelled / retried counts with unexplained deltas left explicit
  ([`research/CAMPAIGN_MINIMUM.md`](research/CAMPAIGN_MINIMUM.md)).
- **Status: no.** Campaign denominators are deferred. **Open gap**, already on the
  project backlog (EE-06).

---

## Likely real gaps

These are holes in *this* stack, not METR tooling this project does not use:

1. **Harbor default still exposes harness model access** (checks 1.1–1.2). If this
   line runs or interprets stock Harbor agents, assume the agent can read the
   provider key and call any model that key allows, and that network allowlisting
   will not block the inference endpoint. The evidence envelope cannot currently
   record whether a given job mitigated that.
2. **No independent network-log reference** (checks 2.1–2.2). `verify` can catch
   post-seal file mutation; it cannot rule out in-run transcript tampering or
   undetected extra model or internet use. That is a weaker guarantee than METR’s
   §3.2.
3. **`network_policy` is configured extra hosts only** (check 1.3; blind-spot rank
   10). Do not treat a derived `network_policy` value as enforcement, key
   isolation, or “no outside models.”
4. **Public “all review was AI review”** (check 4.1) is in tension with METR’s
   finding that investigator agents overstate severity and are bad at root cause
   and intent. The Harbor dogfood already insists on a human mapping check; the
   case-library line does not show the same rule.
5. **Instrument identity needed for fork tests and comparability is systematically
   unavailable** on real Harbor artifacts (harness build, environment image,
   verifier digest, prompt hash, response model). That limits both METR-style
   forks (3.1) and any claim that two trials were the same instrument
   ([`artifacts/real-comparison-redacted.md`](../artifacts/real-comparison-redacted.md)).
6. **Job denominators are still missing** (check 4.2 / EE-06), so investigator
   triage can silently skip trials without ATIF.

---

## Limits of this write-up

- METR’s Harbor default (in-sandbox API key, inference endpoint allowlisted) is
  taken from the METR note, not re-verified against a current Harbor source tree.
  Review artifacts in this repository cite a sibling `tbench3-archive` checkout
  that is not part of this tree.
- Private genuine Harbor jobs, frozen Terminal-Bench snapshot bytes, trajectories,
  credentials, and any private network logs are correctly absent from the public
  repository. Dogfood conclusions are taken only from the redacted files already
  committed here.
- Whether unpublished Harbor runs already use Harbor Hub scoped tokens, split
  sandboxes, or cloud flow logs is unknown from this repository alone.
