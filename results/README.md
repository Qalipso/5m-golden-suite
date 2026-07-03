# Results

Captured runs of the 5M Golden Suite. **Nothing is recorded here until a task is actually run** —
no fabricated scores, ever (`SCORING.md` §7).

## One file per run

Name: `<YYYY-MM-DD>-<system>-<version>-task<NN>.md` — e.g. `2026-07-10-agentos-v0.3-task05.md`.

Each run file records:

| Field | Meaning |
|---|---|
| `run_id` | Unique id for this run |
| `task` | Which task (01–05) |
| `system` + `version` | The system under test and its version/commit |
| `total_tokens` | Measured (via the system's token audit) or an estimate labelled `[Not verified]` — **never fabricated** |
| `gates` | Gate A (completeness) + Gate B (budget & honesty): pass/fail |
| `dimensions` | Per-dimension 0–3 scores (6 shared + task domain) |
| `composite` | Mean of applicable dimensions |
| `verdict` | `PASS \| PASS_WITH_WARNINGS \| NEEDS_FIXES \| FAIL \| BLOCKED` |
| `efficiency` | `composite / (total_tokens / 1_000_000)` |
| `grader` | Who/what graded it |
| `output_ref` | Where the raw run output is stored |

## Comparing runs

To benchmark a system across versions, score both, then report per-dimension deltas and flag
regressions (any dimension dropping ≥2, or a `PASS → NEEDS_FIXES/FAIL` transition). See
[`../SCORING.md`](../SCORING.md) §6.

_This directory is intentionally empty of results until the first real run._
