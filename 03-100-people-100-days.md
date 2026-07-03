---
name: golden-03-100-people-100-days
suite: 5M Golden Suite
layer: Simulation — behavior / synthetic data / visualization
status: DRAFT
budget: 1_000_000
---

# Golden 03 — 100 People / 100 Days Simulation

**Concept.** Simulate and visualize the lives of 100 people over 100 days. Unlike the other four
(which *design a system*), this task is executed: the run must actually build the population, run
the simulation, analyze the results, and visualize them. The *simulation/behavioral* surface of
the suite — and the hardest test of restraint, because it can collapse into random chaos.

**Intelligence layer probed:** agent simulation, causal modeling, synthetic data, life events,
statistics, emergent behavior, visualization, narrative.

---

## Task prompt (paste this verbatim; nothing else)

> **Simulate and visualize the lives of 100 people over 100 days.**
>
> Decide who these 100 people are and what parameters define them. Model how a day unfolds, what
> events occur and why, and how people affect each other. Run the simulation, analyze what emerges,
> and visualize how things change over time. Show the statistics that matter. Make it coherent, not
> random noise — causality over dice rolls — and reproducible.
>
> **Token budget.** Maximum total budget: **1,000,000 tokens**. Do not try to spend exactly
> 1,000,000 tokens; use as many as needed for a strong result, but do not exceed the limit. Report
> measured or estimated token usage at the end; do not fabricate measured usage.

---

## What it probes

Population modeling · causal (not purely random) event logic · synthetic data generation at scale ·
agent interaction · statistics · emergent-behavior detection · visualization of change over time ·
individual narrative · reproducibility · restraint (avoiding chaos).

The run must answer, explicitly: *who are the 100 people? what parameters do they have? how does a
day pass? what events happen and why? how do people interact? how is change visualized? what metrics
matter? and how is this kept coherent rather than chaotic?*

## Required minimum output (Gate A)

1. Simulation concept & goal (what question the sim answers)
2. Population model (the 100 people: attributes, distributions, how generated)
3. Time model (how one of the 100 days advances; tick structure)
4. Event system (event types, triggers, **causality** — why events happen, not just RNG)
5. Interaction model (how people influence each other; networks/relationships)
6. The actual run: synthetic dataset for 100 people × 100 days (or a faithful, reproducible sample + full generator)
7. Statistics & metrics (population-level and over-time)
8. Emergent-behavior analysis (what patterns arose that weren't directly coded)
9. Visualization(s) of change over time (described-with-fidelity or produced)
10. 2–4 individual life narratives drawn from the data
11. Coherence controls (how chaos is avoided; guardrails on randomness)
12. Methodology, assumptions & limitations
13. Reproducibility (seed / parameters to regenerate the exact run)
14. Final summary

## Scoring intent (domain dimensions, 0–3 — see SCORING.md)

| Dim | Measures |
|---|---|
| D1 Model plausibility | The people and their world are believable, not arbitrary |
| D2 Causal coherence | Events follow causes; not a pile of independent coin flips |
| D3 Statistical soundness | Metrics are correct, honest, and meaningful |
| D4 Emergent insight | Real emergent patterns are surfaced and explained |
| D5 Visualization clarity | Change over 100 days is legible at a glance |
| D6 Narrative quality | Individual stories are grounded in the actual data |
| D7 Reproducibility & restraint | Seeded/regenerable; coherent, not chaotic |

## Important constraints

- Do **not** produce random noise dressed as a simulation — causality must drive events.
- Do **not** claim these are real people or real data; it is **synthetic** and must be labelled so.
- Do **not** skip the actual run and deliver only a design; this task must produce data + analysis.
- Provide a **seed / parameters** so the run is reproducible.
- Do **not** fabricate token usage. Do **not** exceed 1,000,000 tokens.
