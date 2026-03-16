# Architecture

The Shaman Pipe is a Claude Code skill — a single `SKILL.md` file that Claude Code loads and follows as orchestration instructions. There is no runtime, no server, no compiled code.

## Core Concept

The pipeline is a **gated sequential workflow** with eight stages. Each stage has:

- A **model assignment** (Opus, Sonnet, or Haiku)
- A **gate condition** that must pass before the next stage begins
- A **failure handler** that classifies problems and routes to correction strategies

## Model Routing

| Role | Model | Why |
|------|-------|-----|
| Design, planning, review | Opus | Architectural decisions need the strongest reasoning |
| Implementation | Sonnet | Fast, capable code generation against clear contracts |
| Validation, environment, commit | Haiku | Mechanical checks that don't need deep reasoning |

This mirrors a real engineering org: senior architects design and review, mid-level engineers implement against specs, junior engineers run the test suite and handle merges.

## Data Flow

```
User input (feature description / ticket / spec)
  │
  ▼
Brainstorming → docs/superpowers/specs/YYYY-MM-DD-{topic}-design.md (committed)
  │
  ▼
Stage 0 → .shaman-pipe/state/{run-id}/design.json
  │
  ▼
Stage 1 → .shaman-pipe/worktrees/pool.json (slot claimed)
  │
  ▼
Stage 2 → .shaman-pipe/state/{run-id}/feature-plan.json
         → .shaman-pipe/state/{run-id}/contracts/{unit-id}.json (per unit)
  │
  ▼
Stage 3 → Code written in .shaman-pipe/worktrees/{slot}/ (one branch per feature)
  │
  ▼
Stage 4 → .shaman-pipe/state/{run-id}/validation-report.json
  │
  ▼
Stage 5 → Gate pass/fail (Opus review, no persistent artifact)
  │
  ▼
Stage 6 → PR created on GitHub, worktree cleaned up
```

## Contract Enforcement

The key architectural insight is that **implementation agents never see the original feature request**. They only see their per-unit contract — a JSON document authored by Opus that specifies:

- What the unit does (inputs, outputs, behavior)
- What files it touches
- What dependencies it has on other units
- What acceptance criteria it must satisfy

This prevents scope creep, ensures architectural consistency, and makes the implementation phase embarrassingly parallel.

## Self-Correction

Failures at validation gates are classified before retrying:

```
Test fails → classify failure type
  │
  ├─ SYNTAX → Sonnet self-corrects (budget: 2/unit)
  ├─ LOGIC → Haiku diagnoses, Sonnet re-implements (budget: 2/unit)
  ├─ ARCH → Opus revises contract, Sonnet retries (budget: 1/unit)
  └─ AMBIGUOUS → Opus arbitrates (budget: 1/unit)
  │
  ▼ (budget exhausted)
Escalation report → human
```

## State Management

All state is file-based JSON under `.shaman-pipe/`. No database, no external service. State is designed to be:

- **Resumable**: `run-state.json` tracks the current stage, so `--resume` can pick up exactly where a crash left off
- **Observable**: Every decision is written to disk as it happens — you can inspect contracts, plans, and reports at any time
- **Disposable**: Delete `.shaman-pipe/state/{run-id}/` to clean up a run completely

## Worktree Isolation

Each active feature gets its own git worktree:

```
.shaman-pipe/worktrees/
├── pool.json          # Tracks which slots are available/claimed
├── feature-1/         # git worktree for run sp-a3f2c1d9
├── feature-2/         # git worktree for run sp-b7e4f2a1
└── feature-3/         # available
```

This allows multiple pipeline runs in parallel without branch conflicts. Worktrees are created at Stage 1 and cleaned up at Stage 6 (or on cancellation).
