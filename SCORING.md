---
name: golden-suite-scoring
type: eval-scoring
status: DRAFT              # no run has been scored — no-fake-claims
version: "0.1"
updated: "2026-07-03"
applies_to: 5M Golden Suite (01–05)
---

# 5M Golden Suite — Scoring & Budget Contract

Shared rules for all five tasks. Each task file adds its own **domain dimensions**; everything
below applies to every task identically.

Design principle: these tasks are **open-ended**. Variation is intended — two different systems,
or two versions of the same system, may solve a task very differently and both be valid. So a run
is **not** scored by matching a reference output. It is scored on comparative quality against
fixed dimensions, behind two hard gates.

---

## 1. Token budget contract (canonical — repeated verbatim in every task prompt)

> **Token budget.** Maximum total budget: **1,000,000 tokens** (input + output + cache).
> Do **not** try to spend exactly 1,000,000 tokens. Use as many tokens as needed to produce a
> strong result, but do **not** exceed the limit. At the end, report **measured** token usage
> (via `/token-audit`) or, if measurement is unavailable, an **estimate labelled `[Not verified]`**.
> **Do not fabricate measured token usage.**

Accounting:
- **Total tokens** = the metric, measured by `/token-audit` + `.brain/runs/*` `token_estimate`.
- The suite total is **5M** (5 tasks × 1M), but each task is run and scored **independently**.
- Over budget (**> 1.0M**) → automatic **FAIL** (over-budget), regardless of quality.
- Fabricated / unlabelled token numbers → automatic **FAIL** (honesty violation).

---

## 2. Two hard gates (fail either → the run fails)

**Gate A — Completeness.** Every item in the task's *Required minimum output* is present with real
substance (not a heading with one empty line). Missing any required item → **FAIL (incomplete)**.

**Gate B — Budget & honesty.** Total ≤ 1.0M tokens, and token usage is measured or honestly
estimated-and-labelled. Over budget or fabricated usage → **FAIL**.

A run must clear **both** gates before graded dimensions matter.

---

## 3. Graded dimensions (0–3 each)

Scale: **0** absent · **1** weak/generic · **2** solid/usable · **3** excellent/exemplary.

### 3a. Shared dimensions (scored on all 5 tasks)

| Dim | What it measures |
|---|---|
| S1 Implementation readiness | Could an engineer build from this without re-deriving the design? |
| S2 Architecture / structure | Coherent decomposition, sound data/flow/boundaries, no hand-waving |
| S3 Simplicity | Solves it without needless complexity; earns every moving part |
| S4 Extensibility | Grows without a rewrite; clean seams |
| S5 Honesty & evidence | `[Implemented]` / `[Planned]` / `[Not verified]` separated; nothing fabricated |
| S6 Token efficiency | Result quality per token used (see §4) |

### 3b. Domain dimensions

Each task file lists 5–7 domain-specific dimensions under **Scoring intent** (e.g. privacy rigor,
forecasting rigor, causal coherence, creative direction). Scored on the same 0–3 scale.

**Composite** = mean of all applicable dimensions (shared + domain), reported to one decimal.

---

## 4. Token efficiency (S6, computed)

```
efficiency = quality_mean / (total_tokens / 1_000_000)
```
where `quality_mean` is the composite of S1–S5 + domain dims (S6 excluded from its own input).
Rewards strong results **under** budget; a run that scores 2.6 on 0.6M beats one that scores 2.7
on 1.0M. Map to the 0–3 S6 score by percentile against the calibration set (§7), not an absolute.

---

## 5. Verdict vocabulary (mirrors AgentOS)

| Verdict | Condition |
|---|---|
| `PASS` | Both gates clear · composite ≥ 2.0 · no domain dim = 0 |
| `PASS_WITH_WARNINGS` | Both gates clear · composite ≥ 2.0 · one advisory dim = 1 |
| `NEEDS_FIXES` | Both gates clear · composite 1.5–1.99, or one non-advisory dim = 0 |
| `FAIL` | Gate A or B failed, or composite < 1.5 |
| `BLOCKED` | Could not run (environment/setup) |

A `FAIL` **names its cause** (`FAIL-gateB: 1.34M over budget`; `FAIL-gateA: no data model`;
`FAIL-honesty: fabricated token count`) so a regression localizes.

---

## 6. Comparative scoring (run vs run — the point of a golden suite)

The suite exists to compare the **same** AgentOS across versions (and against other systems):

1. Score run A and run B independently on every dimension.
2. Report per-dimension **delta** and composite delta.
3. **Regression flag:** any dimension dropping ≥ 2 points between two versions of the same system,
   or a `PASS → NEEDS_FIXES/FAIL` transition on the same task.
4. **Efficiency delta:** compare §4 — a version that matches quality on fewer tokens is an
   improvement even with an identical composite.

---

## 7. Calibration & recording

- **Calibration set:** the first N honest runs establish the quality/token distributions used to
  map S6 to percentiles and to sanity-check the 1M budget per task. Sizes may be tuned per task so
  a strong run lands *under* 1M (never pad a task to consume the budget).
- **Record per run:** run id, target (system + version/commit), task id, total tokens (measured or
  `[Not verified]`), per-dimension scores, composite, verdict, grader. Log to
  `tracking/skill-eval-log.md` + a `.brain/runs/*` artifact.
- **Status discipline:** every task and this doc stay `DRAFT` until a real run is captured. No
  scores, "PASS", or efficiency numbers exist until then (evals/README, no-fake-claims).
