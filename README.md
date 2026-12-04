# My contributions — SentinelAI (graduation capstone)

## Demo Viewer Role 
https://drive.google.com/drive/u/0/folders/1M6VeCfeAYDUSZueLFKqPKb-czkV5zxHN

SentinelAI is a 6-person capstone project building a cross-layer
security scanner that correlates findings across code, dependency,
and infrastructure layers into exploit chains. This repo documents
my individual contributions with full detail — problems hit, how I
diagnosed them, and evidence.

**Status: project complete** — finished around August 2026, all tasks below delivered.

Main project:
- [Sentinel-AI-Sec/sentinelai-fixtures](https://github.com/Sentinel-AI-Sec/sentinelai-fixtures) — the deliberately vulnerable test app
- [Sentinel-AI-Sec/sentinelai-backend](https://github.com/Sentinel-AI-Sec/sentinelai-backend) — ASP.NET Core pipeline and background worker
- [Sentinel-AI-Sec/sentinelai-action](https://github.com/Sentinel-AI-Sec/sentinelai-action) — composite GitHub Action (runner side)

## How the system fits together (one paragraph)

A GitHub Action runs the scanners on the customer's runner and uploads a
**bundle** (findings + Terraform / Dockerfile / manifests, never application
source) to the backend. The backend normalizes the findings into one shape,
builds a resource graph, retrieves grounded security knowledge, and runs a
Red → Blue → Reporter agent debate that produces a cited **draft audit**,
posted back to the pull request. My work sits mostly on the runner side and
the front of the backend pipeline: getting trustworthy findings out of the
scanners and into one clean shape.

## Toolchain used in my work

| Layer | Tool | Output I consume |
|---|---|---|
| Code | Roslyn / Security Code Scan | SARIF |
| Dependency | OSV-Scanner | **Native JSON** (its SARIF export drops CVE/GHSA aliases) |
| Infra / dependency | Trivy | SARIF |
| Infra (Terraform / Dockerfile) | Checkov | SARIF |

> Semgrep and Dependency-Check were in the original plan and were dropped.
> Some early design documents still mention them; the table above is what
> the code actually runs.

## My Tasks

| Task | Title | Status | Writeup |
|---|---|---|---|
| SEC-12 | Scanner runners on the runner | ✅ Complete | [→](./Sprint-2/SEC-12-scanner-validation/) |
| SEC-14 | SARIF/JSON normalization | ✅ Complete | [→](./Sprint-2/SEC-14-sarif-normalization/) |
| SEC-38 | Ground-truth benchmark corpus | ✅ Complete | [→](./Sprint-5/SEC-38-benchmark-corpus/) |
| SEC-43 | GitHub Actions delivery integration | ✅ Complete | [→](./Sprint-5/SEC-43-delivery-integration/) |
| SEC-46 | Scan-time orchestration (background worker) | ✅ Complete | [→](./Sprint-5/SEC-46-scan-time-orchestration/) |

---

## SEC-12 — Scanner runners on the runner ✅

**Goal.** Make every scanner run reliably inside the composite Action, pinned to
exact versions, each producing output the backend can read, without one broken
tool taking down the whole scan.

**What I built**
- Pinned installs for each scanner so results are reproducible run to run.
- Roslyn / Security Code Scan wired into the `.NET` build rather than as a standalone
  CLI, with the build's error log captured as SARIF.
- OSV-Scanner run in native JSON mode.
- Trivy and Checkov run against the Terraform and Dockerfile.
- Graceful degradation: a failing or missing scanner yields fewer findings, not a crashed job.
- A `scanner-versions.json` recorded in the bundle for provenance.

**Problems hit and how I diagnosed them**
- *Roslyn behaves differently from the others.* It only produces findings as a side effect of
  building the project, so "run the scanner" means "run the build with an error log".
  Diagnosis: no SARIF appeared when I invoked it like Trivy; the build log showed the analyzer
  firing only during compilation.
- *Trivy and Checkov disagree on the `s3:*` wildcard IAM finding.* Checkov's default rules
  target fully unrestricted `Action: "*"` or `Resource: "*"`, so a scoped wildcard like `s3:*`
  slips past it while Trivy catches it. I treated this as a feature, not a defect: it shows
  why multi-scanner correlation has value.
- *(add any others you hit: version pin failures, runner path issues, etc.)*

**Evidence**
- Green CI run on the fixture: `[link]`
- Roslyn reporting the CWE-502 unsafe deserialization: `[screenshot / SARIF excerpt]`
- Deliberately broken scanner, job still completes: `[run link]`

---

## SEC-14 — SARIF/JSON normalization ✅

**Goal.** Turn every scanner's output into one common `Finding` shape so everything
downstream (rule-mapping, unify, graph, retrieval) deals with a single representation.

**What I built**
- A normalizer per source that emits the shared `Finding` contract from `Data_Contracts.md`.
- SARIF reader tolerant of v1 and v2 shape differences.
- OSV-Scanner read from **native JSON** so CVE/GHSA identifiers survive.
- One severity scale (0–4) across all tools.
- Trivy findings tagged `dep` when they carry a CVE/package, otherwise `infra`.

**Problems hit and how I diagnosed them**
- *Identifiers lost through SARIF.* OSV-Scanner's SARIF export drops the CVE/GHSA aliases, which
  are the linking keys into the knowledge corpus. Diagnosis: compared SARIF and native JSON
  output for the same package; only the JSON carried the aliases. This was also the main reason
  Dependency-Check was dropped.
- *Canonical node-key correctness.* `NodeId` keys in `Data_Contracts.md` are the most fragile
  detail in the system; a mismatch silently splits the graph into per-layer islands. I scope
  the exact key format explicitly whenever AI-assisted implementation touches normalization.
- *Known open seam (SEC-16 / SEC-17).* SEC-16's unifier produces file-grained keys
  (`s3:infra/iam.tf`) while SEC-17 creates resource-grained keys (`iam_role:order_task_role`).
  Documented in SEC-17's entry-point comment and intentionally deferred.

**Handoff.** The final `Finding` shape was what SEC-15 (rule mapping) and SEC-16 (unify)
built on. `[add: any late changes to the shape]`

**Evidence**
- Unit tests over v1 and v2 SARIF samples: `[link]`
- SARIF vs native JSON comparison for OSV-Scanner: `[excerpt]`

---

## SEC-38 — Ground-truth benchmark corpus ✅

**Goal.** A labeled set of vulnerable and clean projects with known answers, kept
completely separate from the RAG knowledge base, so SEC-39 can measure precision and
recall against SonarQube and Snyk fairly.

**What I built** (across six Claude Code sessions)

| Corpus | Items | Labeling |
|---|---|---|
| cfngoat | 66 | tool-derived: Checkov |
| terragoat | 327 | tool-derived: Checkov |
| kubernetes-goat | 11 | scanner-neutral |
| csharp | 21 | hand-labeled |
| clean-samples | 9 | scanner-neutral |

- Structured provenance fields for the SEC-39 harness: `ground_truth_bias`, `source_class`, `disposition`.
- The honest gap is documented: no standard C# benchmark exists, so the C# set is small and hand-made.

**Why the provenance fields matter.** Labels derived from Checkov's own output would bias any
comparison that includes Checkov. Recording where each label came from lets the harness
report that bias instead of hiding it.

**Finalization.** Cross-file consistency pass, an ingestion guard in `sentinelai-knowledge`
so the benchmark can never be embedded, and the final commit.
`[add: how SEC-39 used the corpus / results]`

---

## SEC-43 — GitHub Actions delivery integration ✅

**Goal.** Wire the composite Action end to end: authenticate, upload, poll with a
timeout, annotate the PR, with versions pinned.

**Design decisions**
- Authentication with the scoped machine token.
- Polling with a hard timeout so a silent backend can't hang the workflow.
- PR annotation via ack-then-edit: one comment posted on receipt, edited in place with the result.
- Version pinning across the Action and tools.

**Blocking issue found along the way.** Uploaded bundles sat at `queued` indefinitely
because nothing advanced them — that was SEC-46's gap. I first agreed a `trigger-stages`
flag as a stopgap (with an explicit SEC-46 reference in code comments), then decided to
build SEC-46 properly instead of shipping throwaway code. SEC-43 was completed on top of
the SEC-46 worker.

**Evidence**
- End-to-end PR run (upload → poll → annotated comment): `[link]`

---

## SEC-46 — Scan-time orchestration ✅

**Goal.** Make the backend run the whole pipeline automatically when a bundle arrives.

**Design**
- A `BackgroundService` polls for queued jobs and claims them atomically with
  `UPDATE ... OUTPUT`, so two workers can never take the same job.
- Scoped service resolution per job, and a semaphore-based concurrency cap, because the
  debate stages make real LLM calls.
- Per-stage failure tracking.

**Design decisions (settled with teammates before touching shared infrastructure)**
1. *Tenant identity in worker scope.* Recommended: a worker-settable `ICallerContext`
   with a dual-mode implementation, preserving the fail-closed guarantee of SEC-32's global
   query filter. Fabricating an auth context was rejected as wrong for a security tool.
2. *Failure attribution.* Recommended: an optional observer callback on `ThinSlicePipeline`
   to tell infrastructure failures from AI-provider failures without duplicating logic.

**Live bug flagged.** `RunAuditStageCommandHandler` left a job permanently in `Running`
when an audit stage failed. Reported to the SEC-40 owner as a separate concern.
`[add: how it was resolved]`

**Evidence**
- Bundle moving from `queued` to completed with no manual trigger: `[link / log]`

---

## How I work

- Claude Code for mechanical implementation, one checkpoint at a time.
- Architectural judgment and decisions reviewed separately before moving on.
- Real CI logs, not simulated examples, drive iteration.
- Shared infrastructure (`ICallerContext`, schema, global query filters) is never changed
  without looping in the ticket owners first.

## Repo layout

```
Sprint-2/
  SEC-12-scanner-validation/
  SEC-14-sarif-normalization/
Sprint-5/
  SEC-38-benchmark-corpus/
  SEC-43-delivery-integration/
  SEC-46-scan-time-orchestration/
```


