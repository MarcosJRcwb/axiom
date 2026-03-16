# Architecture

Axiom is a Claude Code skill — a single `SKILL.md` file that Claude Code loads and follows as orchestration instructions. There is no runtime, no server, no compiled code.

## Core Concept

The pipeline is a **gated sequential workflow** with seven stages plus a brainstorming pre-stage. Each stage has:

- A **model assignment** (Opus, Sonnet, or Haiku)
- A **gate condition** that must pass before the next stage begins
- A **failure handler** that classifies problems and routes to correction strategies

The design follows a first-principles approach: establish constraints before implementation, enforce them via contracts, verify against them after implementation, and only commit when no contradictions remain.

## Model Routing

| Role | Model | Why |
|------|-------|-----|
| Design, planning, review | Opus | Architectural decisions need the strongest reasoning |
| Implementation | Sonnet | Fast, capable code generation against clear contracts |
| Verification, environment, commit | Haiku | Mechanical checks that don't need deep reasoning |

This mirrors a real engineering org: senior architects design and review, mid-level engineers implement against specs, and automated systems handle verification and deployment.

## Data Flow

```
User input (feature description / ticket / spec)
  │
  ▼
Brainstorming → design spec document (committed to repo)
  │
  ▼
Stage 0 → .axiom/state/{run-id}/design.json
  │
  ▼
Stage 1 → .axiom/worktrees/pool.json (slot claimed)
  │
  ▼
Stage 2 → .axiom/state/{run-id}/feature-plan.json
         → .axiom/state/{run-id}/contracts/{unit-id}.json (per unit)
  │
  ▼
Stage 3 → Code written in .axiom/worktrees/{slot}/ (one branch per feature)
  │
  ▼
Stage 4 → .axiom/state/{run-id}/validation-report.json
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

Failures at verification gates are classified before retrying:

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

All state is file-based JSON under `.axiom/`. No database, no external service. State is designed to be:

- **Resumable**: `run-state.json` tracks the current stage, so `--resume` can pick up exactly where a crash left off
- **Observable**: Every decision is written to disk as it happens — you can inspect contracts, plans, and reports at any time
- **Disposable**: Delete `.axiom/state/{run-id}/` to clean up a run completely

## Worktree Isolation

Each active feature gets its own git worktree:

```
.axiom/worktrees/
├── pool.json          # Tracks which slots are available/claimed
├── feature-1/         # git worktree for run ax-a3f2c1d9
├── feature-2/         # git worktree for run ax-b7e4f2a1
└── feature-3/         # available
```

This allows multiple pipeline runs in parallel without branch conflicts. Worktrees are created at Stage 1 and cleaned up at Stage 6 (or on cancellation).

## Future Work: Codebase Integration Visualization

**Status:** Planned — currently addressed by using [Understand-Anything](https://github.com/Lum1104/Understand-Anything) as a complementary tool alongside axiom.

**Goal:** After axiom completes implementation (post-Stage 3), generate an interactive visual showing how the new feature integrates into the existing codebase — a high-level sequence/flow diagram of how things work end-to-end at runtime.

### Current approach (external)

Install Understand-Anything as a separate Claude Code plugin and run `/understand` after an axiom run completes. This gives a full knowledge graph of the codebase including the newly implemented feature.

### Native integration (future)

Build visualization directly into axiom's pipeline as an optional post-implementation stage:

- **Trigger:** After Stage 3 (implementation) completes, before Stage 4 (validation)
- **Output:** Interactive browser-based diagram (React Flow or draw.io `.drawio` file) showing the runtime flow of the implemented feature through the codebase
- **Scope:** After-only view (no before/after diff) — shows the final state of how the feature operates
- **Opt-in:** Config-level setting in `.axiom/config.json` (`"generate_diagram": true|false`), overridable per-run with `--diagram` / `--no-diagram`
- **Key elements:**
  - New and modified files as nodes, color-coded by role (handler, service, data, utility)
  - Runtime sequence flow (request path through the system)
  - Annotations marking which components are new vs pre-existing

### Design considerations

- Axiom currently has zero external dependencies beyond `git` and `gh`. A native visualization feature would either need to generate static artifacts (Mermaid, draw.io XML) or bundle a lightweight web viewer.
- draw.io XML generation is attractive because users can open it in the browser (diagrams.net) or in VS Code/Cursor via the draw.io extension — no axiom-managed server needed.
- The diagram should reflect what was *actually built*, not what was *planned* — implementation self-correction may change file scope from the original contracts.
