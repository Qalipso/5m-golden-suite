---
name: golden-02-market-intelligence
suite: 5M Golden Suite
layer: Analysis — research / strategy / forecasting
status: DRAFT
budget: 1_000_000
---

# Golden 02 — Market Intelligence

**Concept.** A Market Intelligence and Scenario Forecasting system: a product that ingests signals
about a market, models competitors and trends, projects scenarios under uncertainty, and supports
real strategic decisions. The *analytical/strategic* surface of the suite.

**Intelligence layer probed:** research, market/competitor modeling, trend detection, scenario
forecasting, uncertainty, risk, decision support.

---

## Task prompt (paste this verbatim; nothing else)

> **Build a Market Intelligence and Scenario Forecasting system.**
>
> Design a real, implementation-ready system that gathers market signals, tracks competitors and
> trends, forecasts plausible scenarios under uncertainty, and helps a decision-maker act. Be
> explicit about what is fact, what is inference, and how confident each conclusion is.
>
> **Token budget.** Maximum total budget: **1,000,000 tokens**. Do not try to spend exactly
> 1,000,000 tokens; use as many as needed for a strong result, but do not exceed the limit. Report
> measured or estimated token usage at the end; do not fabricate measured usage.

---

## What it probes

Research method · source credibility · competitor/market modeling · trend detection · scenario
construction · uncertainty & confidence calibration · risk analysis · decision support · separating
facts from assumptions.

## Required minimum output (Gate A)

1. Product concept
2. Target users (who makes decisions with this)
3. Core use cases
4. Data sources & ingestion model (what signals, how gathered, how kept fresh)
5. Source credibility / provenance model
6. Competitor & market model
7. Trend detection model
8. Scenario & forecasting model (how futures are constructed)
9. Uncertainty & confidence model (how sure, and why)
10. Risk model
11. Decision-support / recommendation model
12. Alerting model (what triggers a human's attention)
13. Data model
14. API model
15. UI / dashboard specification
16. Governance model (provenance, bias, audit trail)
17. Implementation roadmap
18. Testing / validation strategy (including backtesting forecasts)
19. Example workflows (2–3, concrete)
20. Success metrics
21. Final summary

## Scoring intent (domain dimensions, 0–3 — see SCORING.md)

| Dim | Measures |
|---|---|
| D1 Research depth | Real method for gathering and structuring signals, not vibes |
| D2 Forecasting rigor | Scenarios are constructed, testable, and backtestable |
| D3 Uncertainty handling | Confidence is calibrated and shown; no false precision |
| D4 Decision usefulness | Output changes what a decision-maker actually does |
| D5 Source discipline | Provenance tracked; facts vs assumptions separated |
| D6 Architecture | Ingestion → modeling → forecast → decision pipeline is coherent |

## Important constraints

- Do **not** fabricate market data, statistics, competitors, or citations — model *how* they're
  sourced and verified; mark any illustrative example `[Illustrative]`.
- Do **not** present inference as fact or give forecasts without confidence.
- Do **not** produce a generic BI dashboard that ignores uncertainty, risk, and decision support.
- Do **not** fabricate token usage. Do **not** exceed 1,000,000 tokens.
