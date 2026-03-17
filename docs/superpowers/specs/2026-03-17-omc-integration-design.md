# Design Spec: OMC Integration into Axiom

**Date:** 2026-03-17
**Status:** Ready for implementation
**Scope:** Integrate oh-my-claudecode (OMC) capabilities into axiom's pipeline

---

## Motivation

Axiom and OMC share architectural DNA but solve different layers of the problem. Axiom is a structured 8-stage pipeline with gated stages and contract enforcement. OMC provides runtime infrastructure: hook-based persistence, PRD-driven tracking, independent reviewers, project memory, and observability. Integrating OMC's runtime capabilities fills real gaps in axiom's pipeline without breaking its zero-dependency philosophy for the core pipeline.

---

## Integration Items (12 total)

### HIGH IMPACT

#### 1. Ralph Persistence Loop for Correction Chains

**Gap:** Axiom's correction retries happen inline within a single response. If Claude hits context limits or the session crashes mid-correction, retry state is lost.

**Solution:** Wrap axiom's Stage 3-5 correction chains with a ralph-like persistence layer. When correction budget is not exhausted but a session boundary is hit, the Stop hook continues the correction chain with accumulated context.

**Changes:**
- Add ralph-compatible state to `.axiom/state/{run-id}/correction-loop.json`
- Track `progress.txt`-style accumulated learnings per correction attempt
- Stop hook detects active axiom correction and re-injects continuation prompt
- Correction context includes all previous attempt summaries (not just the last one)

**Files modified:** `SKILL.md` (Adaptive Correction System section), new state artifact

**Acceptance criteria:**
- [ ] Session crash during correction chain resumes from last attempt on restart
- [ ] Accumulated learnings from attempts 1-N are available to attempt N+1
- [ ] Correction budget tracking survives session boundaries
- [ ] Stop hook only fires during active correction, not during normal stage transitions

---

#### 2. PRD-Driven Story Tracking for Contracts

**Gap:** Axiom's contracts define what to build, but there is no structured per-unit completion tracking with testable acceptance criteria that survives across retries.

**Solution:** Map each contract's acceptance criteria into a PRD-like tracking structure. Stage 4 validation updates `passes` per unit. This gives axiom observable per-unit completion state.

**Changes:**
- Generate `.axiom/state/{run-id}/prd.json` from contracts at end of Stage 2
- Each contract unit becomes a PRD story with acceptance criteria extracted from contract
- Stage 4 validation updates `passes: true/false` per story
- Correction system reads PRD to target only failing stories
- Stage 6 verifies all stories have `passes: true` before PR creation

**Schema:**
```json
{
  "version": "1.0",
  "run_id": "ax-...",
  "stories": [
    {
      "id": "unit-webhook-handler",
      "title": "Webhook Handler",
      "contract_path": "contracts/unit-webhook-handler.json",
      "acceptance_criteria": [
        "Signature validation test passes",
        "Event persisted to events table",
        "Returns 200 on valid payload"
      ],
      "passes": false,
      "last_verified_at": null,
      "correction_count": 0
    }
  ]
}
```

**Files modified:** `SKILL.md` (Stage 2 output, Stage 4 validation, Stage 6 gate)

**Acceptance criteria:**
- [ ] `prd.json` generated from contracts at end of Stage 2
- [ ] Stage 4 updates per-story `passes` based on test results
- [ ] Correction system targets only stories with `passes: false`
- [ ] Stage 6 blocks if any story has `passes: false`

---

#### 3. Independent Reviewer (Separate Agent for Stage 5)

**Gap:** Axiom's Stage 5 review runs inline in the same Opus context that designed the contracts. Self-review bias.

**Solution:** Stage 5 spawns a separate Opus agent via `TaskCreate` with only contracts, implementation diff, and test results -- no design conversation history. True independent review.

**Changes:**
- Stage 5 review becomes a `TaskCreate(model="opus")` with structured context:
  - Contracts (from `.axiom/state/{run-id}/contracts/`)
  - `git diff` of implementation against base branch
  - Validation report from Stage 4
  - PRD story status
- No design.json goals/constraints (prevents anchoring on design intent vs actual implementation)
- Reviewer returns structured verdict (APPROVE/FIX_MINOR/RE-PLAN/REJECT) with per-lens findings
- Optional reviewer selection: `--critic=architect` (default), `--critic=critic`, `--critic=codex`

**Files modified:** `SKILL.md` (Stage 5 section completely rewritten)

**Acceptance criteria:**
- [ ] Stage 5 reviewer is a separate agent, not inline Opus
- [ ] Reviewer receives only implementation evidence, not design conversation
- [ ] Verdict structure unchanged (APPROVE/FIX_MINOR/RE-PLAN/REJECT)
- [ ] `--critic` flag parsed from invocation arguments

---

#### 4. Pre-Tool Contract Enforcement (Context Injection)

**Gap:** Stage 3 agents implementing in parallel can drift from contracts without mid-execution correction.

**Solution:** Inject contract constraints as pre-tool context during Stage 3 implementation, so implementing agents are continuously reminded of restrictions and signatures.

**Changes:**
- Stage 3 agent prompts include a structured contract summary block
- Key restrictions (restricted_from files, function signatures, side effects) embedded as constraints
- If axiom runs within OMC, leverage `pre-tool-enforcer.mjs` hook; otherwise, embed constraints in agent prompt preamble
- Contract violations caught at inline gate (existing) but now also prevented proactively

**Files modified:** `SKILL.md` (Stage 3 agent prompt template)

**Acceptance criteria:**
- [ ] Stage 3 agent prompts include explicit contract constraints
- [ ] Restricted files listed in agent context
- [ ] Function signatures included as reference in agent prompt
- [ ] Works both with and without OMC hooks installed

---

### MEDIUM IMPACT

#### 5. UltraQA Cycling for Stage 4

**Gap:** Stage 4 runs validation once, then enters correction system on failure. No iterative fix-and-recheck cycle.

**Solution:** Replace single-pass validation with an ultraqa-style cycle: run checks, architect diagnoses, executor fixes, recheck. Max 5 cycles with early exit on 3x same failure.

**Changes:**
- Stage 4 becomes an iterative cycle (max 5 iterations)
- Each iteration: run full check suite, if failures exist spawn Haiku to diagnose, spawn Sonnet to fix, recheck
- Track failure signatures to detect repeated failures (early exit on 3x same)
- Only enter Adaptive Correction System if ultraqa cycling exhausts its 5-iteration budget
- Validation report includes cycle count and per-cycle results

**Files modified:** `SKILL.md` (Stage 4 section rewritten as iterative)

**Acceptance criteria:**
- [ ] Stage 4 iterates up to 5 cycles before escalating to correction system
- [ ] Same failure detected 3 times triggers early exit
- [ ] Each cycle's results recorded in validation report
- [ ] Correction system only entered after cycling budget exhausted

---

#### 6. Project Memory for Cross-Run Learning

**Gap:** Axiom runs are isolated. Run N+1 knows nothing about what run N learned.

**Solution:** Add `.axiom/project-memory.json` that records codebase patterns, correction patterns, and reviewer feedback. Future runs load this as context in Stage 0.

**Changes:**
- Create `.axiom/project-memory.json` (committed to repo, not gitignored)
- Stage 1 brownfield detection writes discovered patterns
- Correction system records what fix strategies worked for which failure types
- Stage 5 reviewer feedback patterns recorded
- Stage 0 loads project memory as context for approach design
- Schema supports notes, directives, and patterns (inspired by OMC's project-memory)

**Schema:**
```json
{
  "version": "1.0",
  "patterns": [
    {
      "type": "codebase",
      "description": "API routes use Express middleware chain pattern",
      "discovered_by": "ax-a3f2c1d9",
      "timestamp": "2026-03-17T..."
    }
  ],
  "correction_history": [
    {
      "failure_type": "LOGIC",
      "pattern": "Return shape mismatch on DTOs",
      "resolution": "Opus diagnosis: add explicit DTO mapping layer",
      "effectiveness": "resolved_first_try"
    }
  ],
  "reviewer_notes": [
    {
      "concern": "No input validation on webhook payload",
      "resolution": "Added Zod schema validation",
      "run_id": "ax-a3f2c1d9"
    }
  ]
}
```

**Files modified:** `SKILL.md` (Stage 0 context loading, Stage 1 pattern recording, correction system recording, Stage 5 feedback recording), `.gitignore` update to NOT exclude this file

**Acceptance criteria:**
- [ ] Project memory file created on first run
- [ ] Patterns accumulated across runs
- [ ] Stage 0 loads project memory as context
- [ ] Correction patterns improve future correction attempts

---

#### 7. Subagent Tracking + HUD Integration

**Gap:** No real-time visibility into Stage 3 parallel agents.

**Solution:** Wire axiom's existing `agent-status.json` and timing instrumentation into an enhanced HUD segment.

**Changes:**
- `axiom-hud.mjs` reads `agent-status.json` during Stage 3 to show per-agent progress
- HUD format: `Axiom S3 [3/5] handler:impl schema:merge types:done`
- Agent status transitions: `pending` -> `implementing` -> `merging` -> `completed` (or `correcting`)
- Status updates written by Stage 3 orchestration at each transition

**Files modified:** `~/.claude/hud/axiom-hud.mjs` (new segment), `SKILL.md` (agent-status update points)

**Acceptance criteria:**
- [ ] HUD shows per-agent status during Stage 3
- [ ] Agent count and completion progress visible
- [ ] Status transitions reflected in real-time
- [ ] HUD gracefully handles missing agent-status.json

---

#### 8. Keyword Detection for Natural Invocation

**Gap:** Axiom only activates via `/axiom` explicitly.

**Solution:** Add keyword detection so natural language triggers axiom.

**Changes:**
- Register axiom keywords in a hook or skill description update
- Trigger keywords: "first-principles", "axiom", "ax", "from idea to PR", "full pipeline", "end-to-end"
- If OMC is installed, register with `keyword-detector.mjs`
- If OMC is not installed, rely on skill description matching (already partially works)

**Files modified:** `SKILL.md` description field (already has keywords), optionally OMC hook registration

**Acceptance criteria:**
- [ ] "first-principles" triggers axiom skill
- [ ] "ax" triggers axiom skill
- [ ] Works with or without OMC installed

---

### LOWER IMPACT

#### 9. Notification System for Long Pipelines

**Solution:** At Stage 6 completion (or cancellation/failure), send notification via OMC's notification system if configured.

**Changes:**
- Stage 6 checks for OMC notification configuration
- On completion: send "Axiom pipeline completed: {feature} -- PR: {url}"
- On failure/cancel: send "Axiom pipeline {failed/cancelled} at Stage {N}: {reason}"
- Graceful fallback: if OMC notifications not configured, skip silently

**Files modified:** `SKILL.md` (Stage 6 completion, cancellation flow, failure flow)

**Acceptance criteria:**
- [ ] Notification sent on pipeline completion (if configured)
- [ ] Notification sent on failure/cancellation (if configured)
- [ ] No error if notification system not available

---

#### 10. PSM Worktree Management

**Solution:** If OMC's PSM is available, delegate worktree creation/cleanup to PSM instead of axiom's built-in pool.

**Changes:**
- Stage 1 checks if PSM is available (`which omc` or PSM state exists)
- If available, use `omc teleport` for worktree creation instead of manual `git worktree add`
- If not available, fall back to axiom's built-in pool (current behavior)
- PSM provides tmux session isolation as a bonus

**Files modified:** `SKILL.md` (Stage 1 worktree creation, Stage 6 cleanup)

**Acceptance criteria:**
- [ ] PSM used for worktree management when available
- [ ] Fallback to built-in pool when PSM not available
- [ ] Cleanup works correctly in both modes

---

#### 11. Multi-Model Workers (Codex/Gemini) for Stage 3

**Solution:** Allow Stage 3 to use Codex or Gemini workers alongside Claude Sonnet for implementation diversity.

**Changes:**
- Config option: `"stage3_workers": "claude"` (default) or `"mixed"` or `"codex"` or `"gemini"`
- Mixed mode: assigns different units to different model providers based on unit characteristics
- Requires OMC's `/ask` command for Codex/Gemini routing
- Contract enforcement remains the same regardless of worker model

**Files modified:** `SKILL.md` (Stage 3 agent spawning), `.axiom/config.json` (new option)

**Acceptance criteria:**
- [ ] Config option controls worker model selection
- [ ] Codex/Gemini workers receive same contract context as Claude workers
- [ ] Contract gate validation works regardless of worker model
- [ ] Graceful fallback to Claude if Codex/Gemini unavailable

---

#### 12. AI Slop Cleaner Post-Implementation Pass

**Solution:** Run a slop-cleaning pass on Stage 3 output before Stage 4 validation.

**Changes:**
- New Stage 3.5 (optional): invoke `/ai-slop-cleaner` on implementation output
- Triggered by config option: `"post_impl_cleanup": true` (default false)
- Targets only files modified in the implementation (not entire codebase)
- Runs before Stage 4 to catch: dead code, needless abstraction, duplication, boundary violations

**Files modified:** `SKILL.md` (new optional stage between 3 and 4), `.axiom/config.json` (new option)

**Acceptance criteria:**
- [ ] Slop cleaner runs only when config option enabled
- [ ] Targets only implementation-modified files
- [ ] Runs before Stage 4 validation
- [ ] Preserves all contract-required functionality

---

## Implementation Order

Based on dependency chain and impact:

| Priority | Item | Dependencies | Estimated scope |
|----------|------|-------------|-----------------|
| P0 | 2. PRD Story Tracking | None | Stage 2 output + Stage 4 update + Stage 6 gate |
| P0 | 3. Independent Reviewer | None | Stage 5 rewrite |
| P0 | 4. Pre-Tool Contract Enforcement | None | Stage 3 prompt template |
| P1 | 1. Ralph Persistence Loop | Item 2 (PRD state) | Correction system + new state artifact |
| P1 | 5. UltraQA Cycling | None | Stage 4 rewrite |
| P1 | 6. Project Memory | None | New state file + multi-stage integration |
| P2 | 7. HUD Integration | None | axiom-hud.mjs + status updates |
| P2 | 8. Keyword Detection | None | Skill description update |
| P3 | 9. Notifications | None | Stage 6 + failure flows |
| P3 | 10. PSM Worktrees | None | Stage 1 + Stage 6 |
| P3 | 11. Multi-Model Workers | OMC /ask command | Stage 3 spawning |
| P3 | 12. Slop Cleaner | None | New optional stage |

P0 items can be implemented in parallel. P1 items can follow. P2/P3 are independent.

---

## Design Constraints

- **Zero-dependency core:** All integrations must work without OMC installed. OMC features enhance but are not required.
- **SKILL.md is the product:** All behavioral changes go into SKILL.md. No external runtime required.
- **State under .axiom/:** All new state artifacts follow existing conventions.
- **Backward compatibility:** Existing axiom runs and config.json must continue to work. New features are opt-in or transparent.
- **No personal paths:** All file references use relative paths or `~` notation.
