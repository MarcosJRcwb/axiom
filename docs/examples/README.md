# Example Pipeline Run

This directory contains example artifacts from a pipeline run that implements a Stripe webhook handler. These show what the pipeline produces at each stage.

## The Command

```bash
/the-shaman-pipe "add stripe webhook handler with signature validation and idempotent event storage"
```

## What the Pipeline Produces

### Stage 0 Output — `design.json`

After the brainstorming and design refinement stages, Opus produces a structured design document:

**[design.json](design.json)** — Contains goals, constraints, acceptance criteria, the chosen approach ("webhook-first with idempotency key"), and two rejected alternatives with reasoning.

Key details:
- Ambiguity score: 14% (below the 20% threshold)
- 4 goals, 4 constraints, 5 acceptance criteria
- Scope restricted to `src/payments/` — existing billing schema is explicitly off-limits

### Stage 2 Output — Per-Unit Contracts

Opus decomposes the feature into implementation units and writes a JSON contract for each:

**[contract-webhook-endpoint.json](contract-webhook-endpoint.json)** — The HTTP handler that receives Stripe webhooks, validates signatures, and dispatches events.

**[contract-event-store.json](contract-event-store.json)** — The persistence layer that stores events idempotently using the Stripe event ID as a dedup key.

Each contract specifies:
- Exact file path to create/modify
- Input/output types
- Dependencies on other units
- Acceptance criteria the implementation must satisfy
- Files it's not allowed to touch (`restricted_files`)

### What Sonnet Sees

In Stage 3, each Sonnet agent receives **only its contract** — not the original feature request, not the full design, not the other units' contracts. This is intentional:

- Prevents scope creep (agent can't decide to "also fix" something outside its contract)
- Enables parallel execution (agents don't need to coordinate)
- Makes failures traceable (if a test fails, you know which contract was violated)

### Stage 4-5 — Validation and Review

After implementation, Haiku runs the acceptance criteria from each contract as validation checks. Opus then reviews the full change set for security (OWASP surface), blast radius, and conformance with the original design.

### Stage 6 — The Result

A PR with:
- Conventional commit message referencing the run ID
- All units merged into a single feature branch
- Design artifacts preserved in `.shaman-pipe/state/` for auditability
