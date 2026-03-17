# Axiom v2.0 — Competitive Analysis

**Date:** 2026-03-17
**Scope:** Axiom vs OMC vs industry AI development tools

---

## Positioning

Axiom is an **autonomous, contract-enforced development pipeline** that runs as a Claude Code skill. It occupies a unique position: more structured than any IDE agent (Cursor, Windsurf), more opinionated about verification than cloud agents (Devin, GitHub Copilot Agent), and more self-contained than composable skill ecosystems (OMC).

The core differentiator is **contract enforcement** — Opus designs per-unit contracts with explicit signatures, return shapes, and blast radius restrictions; Sonnet implements against them; an independent reviewer evaluates without seeing the design intent. No other tool in the landscape does this.

---

## Landscape Matrix (Early 2026)

| Tool | Planning | Contract Enforcement | Parallel Agents | Self-Correction | State Persistence | Model Routing |
|------|----------|---------------------|-----------------|-----------------|-------------------|---------------|
| **Axiom v2.0** | 8-stage gated pipeline with brainstorming + Socratic clarity loop + approach selection | Per-unit contracts with signatures, return shapes, side effects, restricted files. PRD tracking. | Parallel Sonnet in isolated worktrees | Classified (SYNTAX/LOGIC/ARCH/AMBIGUOUS) with per-type budgets + UltraQA cycling | Full run state, resume at any stage, project memory across runs | Fixed per-stage: Opus (design/review), Sonnet (impl), Haiku (validation/commit) |
| **OMC (oh-my-claudecode)** | Composable: deep-interview -> ralplan -> autopilot | No formal contracts; PRD with user stories | Ultrawork parallel + team multi-agent | Ralph loop with reviewer; UltraQA 5-cycle | Mode state per skill, session-scoped | Per-task routing (Haiku/Sonnet/Opus based on complexity) |
| **Cursor 2.0** | Plan-then-execute with checkpoint gate | RLVR-trained guardrails, 25-call limit | 8 parallel via worktrees + background VMs | Trained via RLVR on test/lint loops | Session-scoped | Hierarchical auto-router (Composer for routine, frontier for complex) |
| **GitHub Copilot Agent** | Brainstorm -> Plan -> Execute | copilot-setup-steps.yml + CI/CD | Async background, concurrent issues | Repair agent for test failures, responds to PR comments | Branch-based | User-selectable + Auto mode |
| **Devin 2.2** | Proactive research + modifiable plan | Self-reviewing PRs | Multiple parallel cloud IDEs | Iterative test/fix, pulls humans in when stuck | Persistent cloud sessions | Proprietary |
| **OpenAI Codex** | Emergent from model reasoning | Server-initiated approval flows | Container-based threads | Agent loop until text output | Durable Threads with resume/fork | Single model per session |
| **Aider** | Conversational (no formal phase) | Auto lint/test fix | None | Lint/test auto-fix loop | Git history | User-configured |
| **SWE-Agent** | Minimal (LM-driven) | Test suite is the contract | External only | Self-evolving scaffolds (77.4% SWE-bench) | Ephemeral | User-selected |
| **Amazon Kiro** | EARS notation specs -> architecture -> tasks | Most explicit spec-driven approach | Not documented | Not documented | Not documented | Claude + open-weight |
| **Replit Agent 3** | Full lifecycle planning | Browser-based UI testing | Spawns sub-agents | Detects "Potemkin interfaces" via browser | Checkpoints with rollback | Not documented |
| **Windsurf** | Dual-agent (planner + executor) | Rules + CI | Multiple Cascades | Backend-centric validation | Cross-session memories | Not documented |
| **Amp (Sourcegraph)** | Goal -> plan -> execute with Deep Mode | Enterprise audit controls | Sub-agent parallelization | Sub-agent iteration | Thread-based + team sharing | Multi-model |

---

## Where Axiom Leads

### 1. Contract Enforcement (unique in the landscape)

No other tool produces per-unit contracts with function signatures, return shapes, side effects, and restricted files that are:
- Designed by a different model (Opus) than the implementer (Sonnet)
- Validated by an independent Critic before implementation begins
- Enforced via inline contract gates after each agent completes
- Re-validated on merged state (catches cross-unit integration issues)

Amazon Kiro comes closest with EARS notation specs, but its enforcement is not documented at the same level of rigor. The GitHub Spec Kit ecosystem formalizes the concept academically but has no production pipeline.

### 2. Failure Classification

Axiom is the only tool that **classifies failures before retrying**. SYNTAX gets cheap Sonnet self-correction. LOGIC gets Opus root-cause diagnosis. ARCH triggers contract rewriting. AMBIGUOUS goes to Opus arbitration. Every other tool (OMC, Cursor, Devin, Copilot) treats all failures the same: retry with error context.

This matters for cost and convergence — wasting Opus calls on missing semicolons is expensive, and retrying architectural problems with the same approach is futile.

### 3. Reviewer Information Isolation

Stage 5 deliberately withholds design intent from the reviewer. The reviewer sees only contracts, implementation diff, test results, and PRD status — not the goals, constraints, or brainstorming conversation that produced the design. This prevents anchoring bias.

OMC's autopilot runs multi-perspective review but passes full context. Cursor and Copilot don't have independent review phases. Devin 2.2 added self-reviewing PRs but with full context access.

### 4. Worktree Isolation Model

Per-feature worktree pools with per-unit sub-worktrees within each feature. Atomic slot claiming with stale detection. Only Cursor (8 worktree agents) matches this level of isolation. OMC's ultrawork and team operate in the same working directory.

### 5. Cross-Run Learning (Project Memory)

`.axiom/project-memory.json` records codebase patterns, successful correction strategies, and reviewer feedback across runs. No other tool in the landscape has this — sessions are either ephemeral (SWE-Agent, Aider) or cloud-persisted but not learnable (Devin, Codex Threads).

---

## Where Axiom Lags

### 1. Composability (vs OMC)

OMC's 29 skills can be invoked independently or chained in any order. Axiom is a monolith — you cannot use just the planning stage or just the review stage independently. If you want to plan without implementing, you need OMC's `/plan`.

**Impact:** Users who want partial automation (plan only, review only, implement a pre-existing spec) must use the full pipeline or exit early.

### 2. Per-Task Model Routing (vs OMC, Cursor)

Axiom assigns models per stage (all Stage 3 = Sonnet). OMC routes per-task (trivial unit = Haiku, complex = Opus). Cursor's hierarchical router auto-classifies task complexity.

**Impact:** Cost — trivial units (add a type export) consume Sonnet tokens when Haiku would suffice.

### 3. Multi-Perspective Review (vs OMC Autopilot)

Axiom collapses three review lenses (Security, Code Quality, Acceptance) into a single agent prompt. OMC's autopilot Phase 4 runs three parallel specialist agents: Architect (functional), Security-reviewer, Code-reviewer.

**Impact:** A single agent context-switching between security analysis and code quality is likely less thorough than three focused specialists.

### 4. Inter-Agent Communication (vs OMC Team)

Axiom's Stage 3 agents are fire-and-forget. OMC's team skill allows workers to message each other and the lead during execution. If a Stage 3 agent discovers a contract ambiguity mid-implementation, it has no way to signal the orchestrator.

### 5. RALPLAN-DR Deliberation (vs OMC Plan)

OMC's planning consensus mode mandates: Principles, Decision Drivers, Options (min 2), mandatory antithesis (steelman the alternative), tradeoff tensions, and ADR documentation. Axiom's Stage 2 Critic validates contracts for correctness but does not challenge the design choices themselves.

### 6. Autonomous Runtime (vs Devin, Replit, Codex)

Cloud-based agents (Devin, Replit Agent 3, Codex) run in persistent sandboxes with full IDE/browser/shell access and can operate for 200+ minutes autonomously. Axiom runs within a Claude Code session — subject to context window limits and session boundaries. The correction-loop persistence mitigates this but doesn't eliminate it.

### 7. UI-Level Verification (vs Replit Agent 3)

Replit's "Potemkin interface detection" — clicking around the app like a real user — catches features that pass tests but don't actually work in the browser. Axiom's verification is purely code-level (tests, typecheck, lint).

---

## Axiom vs OMC — Direct Comparison

### What Axiom Adopted Well

| OMC Concept | Axiom Implementation | Quality |
|-------------|---------------------|---------|
| Socratic clarity loop | Stage 0 Phase A — identical dimensions, weights, challenge agents | Strong |
| Ambiguity gating (20%) | Hard gate before implementation | Strong |
| PRD tracking | Generated from contracts (better than user-authored) | Strong — improves on OMC |
| UltraQA cycling | Stage 4 with failure signature tracking | Strong — adds stuck detection |
| Correction persistence | correction-loop.json with accumulated learnings | Strong |
| Project memory | Novel — OMC has no equivalent | Novel addition |

### What Axiom Adopted Superficially

| OMC Concept | Axiom Implementation | Gap |
|-------------|---------------------|-----|
| Multi-provider workers | Config option exists, no Stage 3 protocol for Codex/Gemini | Dead config |
| PSM worktree management | Config option exists, no integration protocol | Dead config |
| Multi-perspective review | Three lenses in one agent prompt | Should be three parallel agents |

### What Axiom Still Lacks

| OMC Capability | Impact |
|---------------|--------|
| RALPLAN-DR structured deliberation | Higher-quality design decisions |
| Per-task model routing | Cost optimization |
| Inter-agent runtime communication | Better coordination during implementation |
| Skill composability | Partial pipeline usage |
| Interactive QA testing | UI-level verification |
| Cost mode optimization | Budget control |

---

## Strategic Recommendations

### Short-term (v2.1)

1. **Split Stage 5 into parallel specialist agents** — Spawn three independent Opus agents (Security, Quality, Acceptance) instead of one with three lenses. Low effort, high review quality improvement.

2. **Add per-unit model routing in Stage 3** — Read contract complexity (file count, function count) and route trivial units to Haiku. Simple heuristic, meaningful cost savings.

3. **Remove or implement dead config** — `stage3_workers: "codex"/"gemini"` and `worktree_manager: "psm"` have no backing implementation. Either build the protocol or remove the options.

### Medium-term (v2.5)

4. **Adopt RALPLAN-DR in Stage 2** — Add structured deliberation (Principles, Decision Drivers, Options with antithesis, ADR) to the contract design phase. This is the highest-value OMC concept that axiom does not have.

5. **Extract Stage 2 (planning) and Stage 5 (review) as standalone skills** — Allow users to invoke `/axiom-plan` and `/axiom-review` independently. First step toward composability without abandoning the monolith.

### Long-term (v3.0)

6. **Add inter-agent communication** — Allow Stage 3 agents to signal the orchestrator for contract clarification via SendMessage.

7. **Integrate browser-based verification** — Leverage Playwright or Understand-Anything for UI-level validation at Stage 4.

---

## Key Insight

Axiom's fundamental bet is that **contract enforcement at the design-implementation boundary** produces better code than any amount of post-hoc review or test-driven correction. The landscape data supports this: tools that plan before implementing (Cursor 2.0, Copilot Agent, Kiro) consistently outperform tools that reason emergently (SWE-Agent, Aider, Codex). Axiom pushes this further than anyone by making contracts machine-enforceable, not just human-readable.

The risk is rigidity. OMC's composability lets users match the tool to the task. Axiom's monolith forces every task through the same 8-stage pipeline. The v2.5 recommendation to extract planning and review as standalone skills is the highest-leverage architectural change for adoption.
