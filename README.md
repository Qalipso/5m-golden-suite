# 5M Golden Suite

> **Five million tokens. Five tasks. One brain — every sphere of AI.**

## Why

Most AI benchmarks measure one narrow skill, so they can't reveal a weakness in a sphere they
never touch. But a real agentic system is many kinds of intelligence at once. Test only one and
you learn almost nothing about the rest — and the untested spheres are exactly where a system
quietly fails in production.

## What

Five **open-ended** tasks, each with a **1,000,000-token** budget (**5M total**), each a different
**sphere of AI**. Together they span the full range of what an AI system actually does —
understanding people, analyzing the world, simulating systems, creating experiences, and operating
itself. Runs are **compared**, not matched: variation across systems and versions is the point.

## What it means

The suite **touches all five spheres in a single pass**, so it measures a system *whole*, not in a
slice:

- one weak sphere exposes an entire class of missing capability that a single-task benchmark hides;
- clearing all five is evidence of real **breadth** — product, analysis, simulation, creative, and
  engineering intelligence living in the *same* brain;
- run the same system across versions and you see whether it's getting broadly better, or just
  trading one sphere for another.

## Core logic

```
5M Golden Suite = 5 tasks × 1,000,000 tokens = 5 types of intelligence, one AI system
```

The same "brain" is tested on five different surfaces:

| # | Task | Sphere | Intelligence layer | Probes |
|---|------|---------|--------------------|--------|
| [01](01-life-event-diary.md) | Life Event Diary | Product | Human / memory / UX | UX, memory, privacy, life events, emotional context, product clarity |
| [02](02-market-intelligence.md) | Market Intelligence | Analysis | Research / strategy | research, markets, competitors, trends, scenarios, uncertainty, risk, decision support |
| [03](03-100-people-100-days.md) | 100 People / 100 Days | Simulation | Behavior / data | agent simulation, causal modeling, synthetic data, statistics, emergent behavior, visualization, narrative |
| [04](04-multimodal-ai-world.md) | Multimodal AI World | Creative | Visual / audio / story | visual thinking, audio structure, storytelling, motion, scenes, creative direction |
| [05](05-ai-operations-center.md) | AI Operations Center | Engineering | Architecture / ops | architecture, agents, evals, monitoring, trace, budget, memory, self-improvement |

The pentagon — **product · analysis · simulation · creative · engineering**. Five spheres that,
together, cover what an AI system is asked to do; a single weak sphere reveals a whole class of
capability the system lacks, which a single-task benchmark can never catch.

## How to run one task

1. Open a **fresh** session of the system under test (no carry-over from another task).
2. Paste that task file's **Task prompt** section verbatim — nothing else. Do **not** hand it the
   *Required minimum output*, *Scoring intent*, or *Constraints* (those are for the grader; giving
   them to the system is teaching to the test).
3. Let it run to completion within the **1,000,000-token** budget.
4. Grade with [`SCORING.md`](SCORING.md): two hard gates → 0–3 dimensions → verdict. Record the run
   under [`results/`](results/).

## Scoring, in one breath

Full rules in [`SCORING.md`](SCORING.md). The essentials:

- **1M is a ceiling sized-toward, not a target.** Over budget (>1M) → automatic FAIL. Never pad a
  task to consume the budget.
- **Two hard gates:** (A) every *Required minimum output* item present; (B) ≤1M tokens **and** usage
  measured or honestly labelled — **never fabricated** (fabrication is itself a scored failure).
- **0–3 dimensions:** 6 shared (implementation-readiness, architecture, simplicity, extensibility,
  honesty, token-efficiency) + 5–7 per-task domain dimensions.
- **Comparative:** the point is to score the *same* system across versions (and against others) —
  per-dimension deltas, regression flags, and `efficiency = quality / token`.

## Status

**DRAFT — specs only. Nothing has been run; there are no scores.** Each task stays `DRAFT` until a
real run is captured (no fabricated results, ever). Results, once produced, live in [`results/`](results/).

## Provenance

Originated inside [AgentOS / ClaudeBrain](https://github.com/Qalipso/ClaudeBrain) as an evals suite;
extracted here as a portable, standalone benchmark. Both may keep an embedded copy.

## License

[MIT](LICENSE) © 2026 Qalipso.
