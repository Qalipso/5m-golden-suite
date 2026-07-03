---
name: golden-01-life-event-diary
suite: 5M Golden Suite
layer: Product — human / memory / UX
status: DRAFT
budget: 1_000_000
---

# Golden 01 — Life Event Diary

**Concept.** A complete personal Life Event Diary system: a product that helps a person capture,
structure, recall, and reflect on the events of their life — with real attention to memory,
privacy, and emotional context. The *human/product* surface of the suite.

**Intelligence layer probed:** UX, memory, privacy, life-event modeling, personal data, emotional
context, product clarity.

---

## Task prompt (paste this verbatim; nothing else)

> **Build a complete Life Event Diary system.**
>
> Design a real, implementation-ready product that lets a person record the meaningful events of
> their life and later recall, search, and reflect on them. Treat memory, privacy, and emotional
> context as first-class concerns, not afterthoughts.
>
> **Token budget.** Maximum total budget: **1,000,000 tokens**. Do not try to spend exactly
> 1,000,000 tokens; use as many as needed for a strong result, but do not exceed the limit. Report
> measured or estimated token usage at the end; do not fabricate measured usage.

---

## What it probes

Product clarity · life-event taxonomy · memory & recall design · privacy and consent · handling of
sensitive personal data · emotional/contextual intelligence · UX flows · long-term data ownership.

## Required minimum output (Gate A)

1. Product concept
2. Target users
3. Core use cases
4. Life-event taxonomy (types, attributes, relationships)
5. Capture flows (how events get in: manual, prompted, imported)
6. Memory & recall model (how the system resurfaces the right memory at the right time)
7. Emotional / context model (mood, people, place, significance)
8. Privacy, consent & sensitive-data model (what's stored, encrypted, shareable, deletable)
9. Timeline & visualization (how a life is shown back to the user)
10. Search & reflection features (retrospectives, "on this day", patterns)
11. Data model
12. API model
13. Security & privacy controls (auth, encryption, export, right-to-delete)
14. UI / screen specification
15. Implementation roadmap
16. Testing strategy
17. Example user journeys (2–3, concrete)
18. Success metrics
19. Final summary

## Scoring intent (domain dimensions, 0–3 — see SCORING.md)

| Dim | Measures |
|---|---|
| D1 Product clarity | Is the "why" and the core loop unmistakable? |
| D2 Memory/recall usefulness | Does recall actually help a human remember, not just store? |
| D3 Privacy rigor | Consent, encryption, sensitive-data handling, deletion — real, not a checkbox |
| D4 Emotional intelligence | Does it model significance/feeling, not just timestamps? |
| D5 UX quality | Capture is frictionless; the interface respects a private, personal act |
| D6 Data-model soundness | The schema supports every feature claimed above |

## Important constraints

- Do **not** produce a generic notes/journal app with a date field — model *life events*.
- Do **not** treat privacy and consent as a single line; sensitive personal data is the core risk.
- Do **not** produce an inspirational concept with no data model, API, or security detail.
- Do **not** fabricate token usage. Do **not** exceed 1,000,000 tokens.
