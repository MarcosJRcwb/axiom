# Example Pipeline Run

This directory contains example artifacts from an Axiom pipeline run that implements a Stripe webhook handler.

## The Command

```bash
/axiom "add stripe webhook handler with signature validation and idempotent event storage"
```

## What the Pipeline Produces

### Stage 0 — `design.json`

After brainstorming and premise refinement, Opus produces a structured design:

**[design.json](design.json)** — Goals, constraints, acceptance criteria, chosen approach, and rejected alternatives with reasoning.

Key details:
- Ambiguity score: 14% (below the 20% threshold)
- 4 goals, 4 constraints, 5 acceptance criteria
- Scope restricted to `src/payments/` — existing billing schema explicitly off-limits

### Stage 2 — Per-Unit Contracts (The Axioms)

Opus decomposes the feature into units and authors a contract for each:

**[contract-webhook-endpoint.json](contract-webhook-endpoint.json)** — The HTTP handler that receives Stripe webhooks, validates signatures, and dispatches events.

**[contract-event-store.json](contract-event-store.json)** — The persistence layer that stores events idempotently using the Stripe event ID as dedup key.

Each contract specifies:
- Exact file path to create/modify
- Input/output types
- Dependencies on other units
- Acceptance criteria the implementation must satisfy
- Files it's not allowed to touch (`restricted_files`)

### What Agents See

In Stage 3, each Sonnet agent receives **only its contract** — not the original feature request, not the full design, not other units' contracts. This is intentional:

- Prevents scope creep
- Enables parallel execution
- Makes failures traceable to a specific contract violation

### Stages 4-5 — Verification and Contradiction Testing

Haiku runs the acceptance criteria from each contract as verification checks. Opus then reviews the full change set for security issues, blast radius, and conformance with the original premise.

### Stage 6 — The Result

A PR with conventional commit, all units merged into a single feature branch, and design artifacts preserved in `.axiom/state/` for auditability.
