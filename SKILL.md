---
name: axiom
description: >
  Single-command pipeline from idea to committed code. Runs an 8-stage fully autonomous workflow:
  collaborative brainstorming design, Opus-driven design refinement with EARS requirements notation,
  RALPLAN-DR structured deliberation, parallel Sonnet implementation against Opus-authored contracts,
  ATDD acceptance test generation before implementation, iterative validation cycling, three parallel
  independent security/quality/acceptance reviewers, and Haiku commit — with git worktree isolation,
  classified self-correction (SYNTAX/LOGIC/ARCH/AMBIGUOUS) with per-unit budgets, cross-run project
  memory, and stage rollback. Use when the user says "axiom", "ax", "first-principles",
  "full pipeline", "end-to-end", "from idea to PR", "from idea to code",
  "build this feature", "implement end-to-end", or wants a feature implemented from idea
  to committed code with no manual steps.
license: Apache-2.0
compatibility: >
  Requires git and gh CLI (authenticated). Runs inside Claude Code sessions.
  Optional enhancements: MCP context engine (Augment/Zilliz) for large codebases,
  Playwright MCP for browser-based verification, OMC plugin for notifications.
allowed-tools: Bash(git:*) Bash(gh:*) Bash(node:*) Bash(npm:*) Bash(python3:*) Read Write Edit Glob Grep Agent TaskCreate TaskGet TaskList TaskUpdate SendMessage AskUserQuestion Skill
metadata:
  author: Guipetris
  version: "3.0.0"
  repository: https://github.com/Guipetris/axiom
  keywords: autonomous pipeline contract-enforcement atdd ears ralplan self-correction worktree
---

<Purpose>
Axiom takes a single command and autonomously produces committed code through seven sequential, gated stages. Opus owns all design, planning, and review decisions. Sonnet agents implement in parallel against Opus-authored contracts. Haiku handles mechanical validation and environment checks. Every failure routes to an adaptive correction chain with per-unit budgets before escalating to a human. Git worktree isolation enables multiple features to run simultaneously without session collision.

```
/axiom "add stripe webhook handler"
/axiom --ticket GH-142
```
</Purpose>

<Use_When>
- User wants a complete feature implemented end-to-end from a brief description
- User says "axiom", "ax", "first-principles", or "full pipeline"
- Feature requires multiple files, coordinated design, and validation
- User wants contract-enforced implementation with Opus oversight at every gate
- User wants parallel feature development with worktree isolation
- User has a GitHub/Linear ticket and wants automated implementation
</Use_When>

<Do_Not_Use_When>
- User wants a single file fix or small change -- use executor or ralph
- User wants to explore options or brainstorm -- use omc-plan
- User wants only requirements gathering with no implementation -- address the clarity loop directly without the full pipeline
- User wants only a plan without execution -- use ralplan
- User says "just do it" with a fully specified task -- use autopilot
- Project has no git repository and user does not want one initialized
</Do_Not_Use_When>

<Why_This_Exists>
The existing `deep-interview -> ralplan -> autopilot` pipeline chains three independent skills with manual handoffs between them. Axiom replaces manual handoffs with gated stages, adds contract-per-unit enforcement so Sonnet agents cannot deviate from Opus's design, introduces worktree-based isolation for concurrent features, and includes a surgical correction system that classifies failures and applies the minimum intervention needed. The result is a single command that produces committed code with architectural integrity enforced at every boundary.
</Why_This_Exists>

<Execution_Policy>
- Eight stages execute sequentially: Brainstorming (pre-stage) -> 0 (Design Refinement) -> 1 (Environment) -> 2 (Planning) -> 3 (Implementation) -> 4 (Validation) -> 5 (Review) -> 6 (Commit)
- Brainstorming ALWAYS runs first — for bare descriptions, --spec, and --ticket invocations alike. It produces a committed spec doc that feeds Stage 0.
- Stage 0 always runs in spec-seeded mode (condensed 3-question refinement), since brainstorming guarantees a spec exists.
- Each stage must pass its gate before the next begins
- Failures at any gate enter the adaptive correction chain before re-attempting or escalating
- The only required human touchpoints are Brainstorming (collaborative design dialogue), Stage 0 (targeted refinement questions), and escalation gates when correction budgets are exhausted
- Optional checkpoint stops between stages can be enabled via `config.json.checkpoint_mode`; when active, the pipeline pauses at each stage boundary for user review before proceeding
- Model routing: Opus (Brainstorming, Stage 0, 2, 5), Sonnet (Stage 3), Haiku (Stages 1, 4, 6)
- Run state is written to .axiom/state/run-state.json on every stage transition
- Cancel at any time by creating `.axiom/CANCEL` (e.g. `touch .axiom/CANCEL`); worktree slot is released, branch archived, state cleared
</Execution_Policy>

<Prerequisites>
```
git must be available and the project must be a git repository (or --init flag must be passed).

gh CLI must be authenticated for branch protection checks and PR creation.
  Run: gh auth status
  If not authenticated, Stage 1 branch protection check falls back gracefully (warns, uses config).

No other external dependencies. Axiom manages its own state under .axiom/.
```
</Prerequisites>

<Steps>

## Invocation

Parse `{{ARGUMENTS}}` to determine invocation mode. **All modes route through brainstorming first.**

**Interactive mode:** `/axiom "feature description"`
- Proceeds to Brainstorming pre-stage with the feature description as seed
- Brainstorming explores, clarifies, designs, writes spec, review loop, user gate
- Spec feeds into Stage 0 (condensed refinement)

**Ticket mode:** `/axiom --ticket {id}`
- Strip any `GH-` or `gh-` prefix from `{id}` before calling the API (e.g. `GH-142` → `142`)
- Fetch ticket via `gh issue view {id} --json title,body,labels`
- Set `"source": "github"`, `"ticket_id": "{id}"`
- Proceeds to Brainstorming pre-stage with the ticket title, body, and labels as seed context
- Brainstorming validates/refines the ticket requirements, writes spec, review loop, user gate
- Spec feeds into Stage 0 (condensed refinement)

**Spec mode:** `/axiom --spec {path}`
- Read the spec document at `{path}` via `Read("{path}")`
- Set `"source": "brainstorm_spec"`, `"spec_path": "{path}"`
- Proceeds to Brainstorming pre-stage with the spec content as seed context
- Brainstorming validates the existing spec, fills gaps, review loop, user gate
- Spec feeds into Stage 0 (condensed refinement)

**Resume mode:** If `.axiom/state/run-state.json` exists:
- Read state via `Read(".axiom/state/run-state.json")`
- Extract `run_id` and `stage` from state
- Read `.axiom/state/{run-id}/design.json` if it exists
- Resume from the last completed stage
- **Timing preservation:** `model-timing.json` from the previous partial run is preserved. Do NOT call `--init` again. The resumed stage gets a fresh `--start-stage` call (gap between crash and resume is not counted). Entries without `ended_at` from the crashed stage are harmlessly skipped by readers.

**Partial execution modes (standalone skill usage):**

**Plan-only mode:** `/axiom --plan-only "feature description"`
- Runs Brainstorming -> Stage 0 -> Stage 1 (env check) -> Stage 2 (contracts + RALPLAN-DR deliberation)
- Stops after Stage 2. Does NOT proceed to implementation.
- Outputs: `design.json`, `feature-plan.json`, per-unit contracts, `adr.json`
- Use case: design and plan a feature without implementing it. Review contracts before committing to execution.
- To continue later: `/axiom --resume {run-id}` picks up at Stage 3.

**Review-only mode:** `/axiom --review-only --branch {branch-name}`
- Skips Stages 0-3. Reads contracts from `.axiom/state/{run-id}/` and the implementation diff from the specified branch.
- Runs Stage 4 (validation) -> Stage 5 (three-lens parallel review)
- Outputs: validation report, structured review verdict
- Does NOT commit or create PR.
- Use case: review an existing implementation against its contracts. Works for manual implementations or code from other tools.
- Requires: `.axiom/state/{run-id}/contracts/` must exist with valid contracts for the branch.

**Playbook mode:** `/axiom --playbook {name} "feature description"`
- Check `.axiom/playbooks/{name}.md` exists
- Read the playbook and inject its content into the brainstorming pre-stage:
  - **Procedure** steps seed the design exploration
  - **Constraints** become hard constraints in `design.json`
  - **Forbidden Actions** become `restricted` entries in `design.json` and `restricted_from` in contracts
  - **Required from User** items are asked via `AskUserQuestion` before brainstorming proceeds
- The feature description is layered on top of the playbook template
- Use case: repeatable patterns like "add API endpoint", "add database migration", "add auth flow"

**Playbook format** (`.axiom/playbooks/{name}.md`):

```markdown
---
name: api-endpoint
description: Add a new REST API endpoint
applyTo: "src/api/**"
---

## Procedure
1. Define route in router file
2. Create handler with input validation
3. Add service layer function
4. Add database query if needed
5. Write integration test

## Constraints
- All endpoints must return RFC 7807 error format
- Input validation via Zod schemas
- No direct DB access from handlers

## Forbidden Actions
- Do not modify existing endpoint signatures
- Do not add new dependencies without justification

## Required from User
- Endpoint path and HTTP method
- Request/response schema description
```

Playbooks are committed to the repo and shared via git. They encode tribal knowledge into repeatable automation.

**Flags:**
- `--init` : Allow git init if no .git directory exists
- `--ticket {id}` : Ticket-driven mode (ticket seeds brainstorming)
- `--spec {path}` : Spec-driven mode (spec seeds brainstorming)
- `--resume {run-id}` : Explicit resume of a specific run
- `--plan-only` : Stop after Stage 2 (planning + contracts)
- `--review-only --branch {name}` : Run only Stage 4 + 5 on an existing branch
- `--critic {architect|critic|codex}` : Select Stage 5 reviewer type (default: architect)
- `--playbook {name}` : Load a playbook template to seed brainstorming
- `--rollback-to-stage {N}` : Roll back to a stage boundary and re-run from there

---

## Namespace Bootstrap (run once, idempotent)

Before any stage executes, ensure the `.axiom/` namespace exists. This is idempotent -- safe to run on every invocation.

**Step 1:** Check if `.axiom/` directory exists at the project root.

**Step 2:** If it does not exist, create the full directory tree:

```
Bash("mkdir -p .axiom/worktrees .axiom/state .axiom/logs")
```

**Step 3:** Write `config.json` with defaults if it does not exist:

```json
{
  "delivery_mode": "pr",
  "target_branch": "main",
  "pool_size": 3,
  "auto_merge_on_ci_pass": false,
  "test_command": null,
  "package_manager": null,
  "checkpoint_mode": false,
  "post_impl_cleanup": false
}
```

Auto-detect target branch: check if `main` exists (`git branch --list main`), fall back to `master`, fall back to current branch.

```
Write(".axiom/config.json", configJson)
```

**Step 4:** Write `pool.json` with available slots if it does not exist. Read `pool_size` from `config.json` (default 3) to determine slot count:

```javascript
// Read pool_size from config.json (default 3 if not set)
const poolSize = config.pool_size || 3;
const slots = Array.from({length: poolSize}, (_, i) => ({
  "id": `feature-${i+1}`, "status": "available", "run_id": null,
  "branch": null, "claimed_at": null, "last_heartbeat": null
}));
```

Example with default pool_size of 3:
```json
{
  "slots": [
    { "id": "feature-1", "status": "available", "run_id": null, "branch": null, "claimed_at": null, "last_heartbeat": null },
    { "id": "feature-2", "status": "available", "run_id": null, "branch": null, "claimed_at": null, "last_heartbeat": null },
    { "id": "feature-3", "status": "available", "run_id": null, "branch": null, "claimed_at": null, "last_heartbeat": null }
  ]
}
```

```
Write(".axiom/worktrees/pool.json", poolJson)
```

**Step 5:** Update `.gitignore` to exclude worktrees and state:

```
Bash("grep -q '.axiom/worktrees/' .gitignore 2>/dev/null || printf '\n# Axiom\n.axiom/worktrees/\n.axiom/state/\n' >> .gitignore")
```

Only `.axiom/worktrees/` and `.axiom/state/` are excluded. `config.json`, `logs/`, and `project-memory.json` can be committed.

**Step 6:** Initialize project memory if it does not exist:

```
If not exists .axiom/project-memory.json:
Write(".axiom/project-memory.json", {
  "version": "1.0",
  "patterns": [],
  "correction_history": [],
  "reviewer_notes": []
})
```

Project memory is committed to the repo (NOT gitignored). It accumulates cross-run learnings:
- **patterns**: Codebase patterns discovered during brownfield detection and implementation
- **correction_history**: What fix strategies worked for which failure types
- **reviewer_notes**: Recurring reviewer feedback and how it was resolved

---

## Pre-Stage: Brainstorming (Opus)

**Model:** Opus
**Input:** Feature description, ticket data, or existing spec (depending on invocation mode)
**Output:** Committed spec document at `docs/superpowers/specs/YYYY-MM-DD-{topic}-design.md`
**Gate:** Spec must pass automated review loop AND user approval

Brainstorming always runs before Stage 0. It replaces the cold-start Socratic interview with the `/brainstorming` skill's collaborative design process, which produces a higher-quality spec through natural dialogue, scope decomposition, and automated review.

### Invoke the Brainstorming Skill

Invoke `/brainstorming` via the `Skill` tool, passing context based on invocation mode:

**Interactive mode:** Invoke brainstorming with the feature description. Brainstorming explores the codebase, asks one question at a time, proposes 2-3 approaches with a recommendation, presents the design section-by-section, writes a spec doc, runs the spec review loop, and waits for user approval.

**Ticket mode:** Before invoking brainstorming, present the fetched ticket context:
```
I'm starting the design phase for this GitHub ticket:

Title: {ticket.title}
Labels: {ticket.labels}

{ticket.body}

Let me run the brainstorming process to validate and refine these requirements into a proper spec.
```
Then invoke brainstorming. The ticket content gives brainstorming a head start — it will validate assumptions, identify gaps, and refine into a full spec rather than starting from scratch.

**Spec mode:** Before invoking brainstorming, present the existing spec:
```
I'm reviewing this existing spec to validate and refine it:

{spec content}

Let me run the brainstorming process to check for gaps and ensure this is ready for implementation.
```
Then invoke brainstorming. The spec seeds the dialogue — brainstorming validates rather than discovers, focusing on gaps and unstated assumptions.

### Brainstorming Produces

The brainstorming skill handles its own full flow:
1. Project context exploration
2. Clarifying questions (one at a time, scope decomposition if needed)
3. 2-3 approaches with trade-offs and recommendation
4. Design presented section-by-section with user approval
5. Spec document written to `docs/superpowers/specs/YYYY-MM-DD-{topic}-design.md` and committed
6. Automated spec review loop (up to 5 iterations)
7. User review gate — user approves the written spec before proceeding

### After Brainstorming Completes

Record the spec path for Stage 0:
```
spec_path = "docs/superpowers/specs/YYYY-MM-DD-{topic}-design.md"
```

Update run state to transition to Stage 0:
```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 0,
  "run_id": "{run-id}",
  "phase": "spec-seeded",
  "feature_slug": "{slug}",
  "spec_path": "{spec_path}",
  "started_at": "<ISO timestamp>"
})
```

Proceed to Stage 0 in spec-seeded mode with the brainstorming output.

---

## Stage 0 -- Design Refinement (Opus)

**Model:** Opus
**Input:** Brainstorming spec document (always available — brainstorming pre-stage guarantees it)
**Output:** `.axiom/state/{run-id}/design.json`
**Gate:** Ambiguity score must be <= 20%

> **Note:** Stage 0 always runs in spec-seeded mode. The brainstorming pre-stage guarantees a spec exists at `spec_path` before Stage 0 begins. The full Socratic interview (Phase A cold-start) is no longer used — brainstorming handles the exploratory design dialogue. Stage 0 performs targeted refinement: scoring the spec's clarity per dimension, asking at most 3 focused questions to fill gaps, then extracting the structured design.json for downstream stages.

### Generate Run ID

```
run_id = "ax-" + first 8 characters of a UUID
```

Generate via:
```
Bash("python3 -c \"import uuid; print('ax-' + uuid.uuid4().hex[:8])\"")
```

Generate feature slug from description: kebab-case, max 40 characters, alphanumeric and hyphens only.

### Create Run State Directory

```
Bash("mkdir -p .axiom/state/{run-id}/contracts")
```

### Initialize run state

```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 0,
  "run_id": "{run-id}",
  "phase": "A",
  "feature_slug": "{slug}",
  "started_at": "<ISO timestamp>"
})
```

### Initialize model timing

```
Bash("node ~/.claude/hud/axiom-timing.mjs --init {run-id} \"{slug}\" || true")
Bash("node ~/.claude/hud/axiom-timing.mjs --start-stage 0 \"Establish the Premise\" opus || true")
```

### Phase A: Socratic Clarity Loop

Axiom implements Socratic questioning directly — no external skill required.

#### Step 0.5: Load Project Memory

If `.axiom/project-memory.json` exists, read it and store as context for question generation and approach design:

```
Read(".axiom/project-memory.json")
```

Project memory provides cross-run context:
- **patterns**: Known codebase patterns (e.g., "API routes use Express middleware chain") inform question generation -- don't ask the user about patterns already discovered
- **correction_history**: Past fix strategies inform the Adaptive Correction System -- if "DTO mapping layer" resolved LOGIC failures before, suggest it earlier
- **reviewer_notes**: Recurring reviewer concerns inform constraint generation -- if security reviews consistently flag input validation, add it as a default constraint

Store as `project_memory` for use in Phase A question generation and Phase B approach design.

#### Step 1: Detect Project Type and Index Codebase

**MCP Context Engine detection (optional enhancement):**

Before spawning exploration agents, check if a semantic code indexing MCP is available (Augment Context Engine, Zilliz claude-context, or similar):

```
Check if MCP tools matching "auggie", "context_engine", or "semantic_search" are available in the current session.
```

If a context engine MCP is available, prefer it for all codebase exploration in this and subsequent stages. The MCP provides semantic dependency graph queries that are significantly more accurate than raw Glob/Grep on large codebases (documented 70%+ performance improvement). This is optional — axiom falls back to direct exploration if no MCP is available.

**Project type detection:**

Spawn a Haiku agent to inspect the codebase:

```
Agent(
  subagent_type="general-purpose",
  model="haiku",
  prompt="Check if this directory has existing source code, package files (package.json, pyproject.toml, go.mod, Cargo.toml, pom.xml), or git history. Return JSON: { type: 'brownfield'|'greenfield', evidence: string, relevant_areas: string[] }"
)
```

- **Brownfield**: source files exist AND the feature description references modifying or extending existing functionality
- **Greenfield**: new project or standalone new feature with no existing code context

**Codebase mapping (brownfield projects):**

For brownfield projects, map relevant codebase areas. Use MCP context engine if available, otherwise spawn an explore agent:

```
// If MCP context engine is available:
Use semantic search to find modules, functions, and dependencies related to: '{feature description}'
Return: file paths, dependency graph, key patterns, architectural layers

// Otherwise, fall back to direct exploration:
Agent(
  subagent_type="general-purpose",
  model="haiku",
  prompt="Map the codebase areas most relevant to: '{feature description}'. Return file paths, key modules, and existing patterns (auth, data access, routing, etc.) that the feature will touch or extend."
)
```

Store the result as `codebase_context` for use in question generation. If a context engine was used, store `"context_source": "mcp"` in the run state for downstream stages to also prefer MCP queries.

#### Step 2: Initialize Interview State

Write interview state to `.axiom/state/{run-id}/interview-state.json`:

```json
{
  "interview_id": "{run-id}",
  "type": "greenfield|brownfield",
  "initial_idea": "{feature description}",
  "rounds": [],
  "current_ambiguity": 1.0,
  "threshold": 0.2,
  "codebase_context": null,
  "challenge_modes_used": []
}
```

#### Step 3: Announce to User

Present to the user:

```
Starting design clarity interview. I'll ask targeted questions to understand your feature before building anything. Ambiguity score updates after each answer — we proceed once it drops below 20%.

Feature: "{feature description}"
Project type: {greenfield|brownfield}
Current ambiguity: 100%
```

#### Step 4: Interview Loop

Repeat until `current_ambiguity <= 0.20` OR user exits early OR round 20 reached:

**4a. Generate the next question.**

Identify the dimension with the LOWEST clarity score (start all at 0.0). Build the question targeting that dimension:

| Dimension | Question Style | Weight (greenfield) | Weight (brownfield) |
|---|---|---|---|
| Goal Clarity | "What exactly happens when...?" | 40% | 35% |
| Constraint Clarity | "What are the boundaries?" | 30% | 25% |
| Success Criteria | "How do we know it works?" | 30% | 25% |
| Context Clarity | "How does this fit the existing system?" | N/A | 15% |

Questions must expose assumptions, not gather feature lists. One question per round — never batch.

**Challenge agent injections** (applied to question generation, each used at most once):

- **Round 4+** (Contrarian): "Challenge the user's core assumption. Ask 'What if the opposite were true?' or 'What if this constraint doesn't actually exist?'"
- **Round 6+** (Simplifier): "Probe whether complexity can be removed. Ask 'What's the simplest version that would still be valuable?'"
- **Round 8+, ambiguity > 30%** (Ontologist): "The ambiguity is still high. Ask 'What IS this, really?' or 'If you described this in one sentence to a colleague, what would you say?'"

Track which modes have been used in `challenge_modes_used` to prevent repetition.

**For brownfield questions**: consult `codebase_context` first. Never ask the user about something the codebase already reveals.

**4b. Ask the question via AskUserQuestion.**

```
Round {n} | Targeting: {weakest_dimension} | Ambiguity: {score}%

{question}
```

Include contextually relevant options plus a free-text option.

**4c. Score ambiguity using Opus (temperature 0.1 for consistency).**

Prompt Opus:

```
Score clarity for this {greenfield|brownfield} feature specification across dimensions (0.0 = no clarity, 1.0 = crystal clear):

Feature: {initial_idea}

Interview transcript:
{all rounds Q&A so far}

Score each dimension:
1. Goal Clarity: Is the primary objective unambiguous? Can you state it in one sentence without qualifiers?
2. Constraint Clarity: Are boundaries, limitations, and non-goals clear?
3. Success Criteria: Could you write a passing test right now? Are acceptance criteria concrete and testable?
{4. Context Clarity [brownfield only]: Do we understand the existing system well enough to modify it safely?}

For each dimension return:
- score: float 0.0-1.0
- justification: one sentence
- gap: what's still unclear (omit if score >= 0.9)

Return JSON only.
```

Calculate ambiguity:

```
Greenfield: ambiguity = 1 - (goal × 0.40 + constraints × 0.30 + criteria × 0.30)
Brownfield: ambiguity = 1 - (goal × 0.35 + constraints × 0.25 + criteria × 0.25 + context × 0.15)
```

**4d. Report progress to user.**

```
Round {n} complete.

| Dimension        | Score | Weight | Weighted | Gap           |
|------------------|-------|--------|----------|---------------|
| Goal             | {s}   | {w}%   | {s×w}    | {gap or "—"}  |
| Constraints      | {s}   | {w}%   | {s×w}    | {gap or "—"}  |
| Success Criteria | {s}   | {w}%   | {s×w}    | {gap or "—"}  |
| Context          | {s}   | {w}%   | {s×w}    | {gap or "—"}  |
| **Ambiguity**    |       |        | **{score}%** |           |

{score <= 20 ? "Clarity threshold met. Proceeding to approach design." : "Next question targets: {weakest_dimension}"}
```

**4e. Update interview state.**

Append the round to `interview-state.json`:

```json
{
  "round": {n},
  "question": "{question text}",
  "answer": "{user answer}",
  "scores": { "goal": {s}, "constraints": {s}, "criteria": {s}, "context": {s} },
  "ambiguity": {score},
  "challenge_mode": "{mode or null}"
}
```

Write updated state: `Write(".axiom/state/{run-id}/interview-state.json", updatedState)`

**4f. Check soft limits.**

- **Round 3+**: If user says "enough", "let's go", "build it", "proceed" — allow early exit.
- **Round 10**: Show soft warning: "10 rounds complete. Ambiguity: {score}%. Continue interviewing or proceed with current clarity?"
- **Round 20**: Hard cap. Proceed with current clarity. Note the risk in design.json.

**Early exit warning (if ambiguity > 20%):**

```
Current ambiguity is {score}% (threshold: 20%). Areas still unclear:
  {list weakest dimensions and their gaps}

Proceeding may require rework. Continue anyway?
```
Options: `["Yes, proceed to approach design", "Ask 2-3 more questions", "Cancel"]`

#### Step 5: Crystallize Interview Spec

When ambiguity ≤ 20% (or early exit accepted), use Opus to generate the spec and write to `.axiom/state/{run-id}/interview-spec.md`:

```markdown
# Interview Spec: {feature-slug}

## Metadata
- Run ID: {run-id}
- Rounds: {count}
- Final Ambiguity: {score}%
- Type: {greenfield|brownfield}
- Status: {PASSED | EARLY_EXIT}

## Goal
{crystal-clear goal statement}

## Constraints
- {constraint 1}
- {constraint 2}

## Non-Goals
- {excluded scope 1}

## Acceptance Criteria (EARS notation)

Requirements MUST use EARS (Easy Approach to Requirements Syntax) patterns for structured, testable criteria. Use SHALL exclusively (never "should", "may"). One requirement per line.

- [ ] THE SYSTEM SHALL {ubiquitous behavior}
- [ ] WHEN {event} THE SYSTEM SHALL {response}
- [ ] WHILE {state} THE SYSTEM SHALL {behavior}
- [ ] WHERE {feature/condition} THE SYSTEM SHALL {behavior}
- [ ] THE SYSTEM SHALL NOT {unwanted behavior}
- [ ] WHEN {condition} AND {condition} THE SYSTEM SHALL {behavior}

**Completeness check:** Every spec MUST include at least:
- 1+ ubiquitous requirements (core behavior that is always active)
- 1+ event-driven requirements (what happens when specific actions occur)
- 1+ unwanted behavior requirements (what must NOT happen -- error cases, security constraints)

Example:
- [ ] THE SYSTEM SHALL validate Stripe webhook signatures using HMAC-SHA256
- [ ] WHEN a webhook event is received THE SYSTEM SHALL persist it to the events table
- [ ] WHEN a duplicate event ID is received THE SYSTEM SHALL return 200 without re-processing
- [ ] THE SYSTEM SHALL NOT store raw webhook payloads containing PII in application logs
- [ ] WHILE the event store is unavailable THE SYSTEM SHALL queue events for retry

## Assumptions Exposed
| Assumption | Challenge Applied | Resolution |
|---|---|---|
| {assumption} | {challenge mode} | {decision} |

## Technical Context
{brownfield: codebase findings}
{greenfield: technology constraints}
```

Write: `Write(".axiom/state/{run-id}/interview-spec.md", specContent)`

#### Step 6: Translation Layer

Extract fields from the interview spec and map to `design.json` fields:

| Interview spec section | design.json field |
|---|---|
| Goal section | `goals[]` (split into discrete statements) |
| Constraints section | `constraints[]` |
| Acceptance Criteria (EARS) | `acceptance_criteria[]` (preserve EARS notation verbatim) |
| Technical Context / codebase findings | `scope[]` (directories referenced) |
| Non-Goals section | `restricted[]` (directories explicitly excluded) |
| Final Ambiguity Score | `ambiguity_score` |
| EARS unwanted behavior items | Also added to `constraints[]` (double-encoded for enforcement) |

**EARS criteria in design.json** must preserve the EARS keywords (WHEN, WHILE, WHERE, SHALL, SHALL NOT) verbatim. Stage 2 uses these keywords to categorize criteria and generate targeted tests:
- `SHALL` / `SHALL NOT` → unit test assertions
- `WHEN ... SHALL` → event-driven test cases (trigger → verify response)
- `WHILE ... SHALL` → state-dependent test cases (setup state → verify behavior)
- `WHERE ... SHALL` → feature-flag or configuration-dependent tests

**Resume checkpoint:** After Phase A translation completes and before Phase B begins, write a partial `design.json` so that a crash or interruption during approach selection can be detected and resumed:

```json
{
  "run_id": "{run-id}",
  "feature_slug": "{feature-slug}",
  "ambiguity_score": {score},
  "goals": [...],
  "constraints": [...],
  "acceptance_criteria": [...],
  "scope": [...],
  "restricted": [...],
  "source": "interview",
  "ticket_id": null,
  "chosen_approach": null
}
```

```
Write(".axiom/state/{run-id}/design.json", partialDesignJson)
```

On resume: if `design.json` exists but `chosen_approach` is `null`, skip Phase A and re-enter Phase B to re-present approaches to the user.

### Phase B: Approach Design

Update run state:
```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 0,
  "run_id": "{run-id}",
  "phase": "B",
  "feature_slug": "{slug}",
  "started_at": "<ISO timestamp>"
})
```

**Step 1: Opus proposes 2-3 architectural approaches.**

For each approach, include:
- Name (short, descriptive)
- Description (2-3 sentences)
- Trade-offs (pros and cons)
- Explicitly rejected alternatives and why

Present approaches to user with trade-off analysis. The user selects one.

Use `AskUserQuestion` to present:

```
Your design is clear (ambiguity: {score}%). I've identified {N} architectural approaches:

**Approach 1: {name}**
{description}
+ {pro}
- {con}

**Approach 2: {name}**
{description}
+ {pro}
- {con}

{**Approach 3: {name}** (if applicable)}

Which approach should I implement?
```

Options: `["Approach 1: {name}", "Approach 2: {name}", "Approach 3: {name}"]`

**Step 2: First-run config questions (only if `.axiom/config.json` still has defaults).**

If this is the first run (config has not been user-confirmed), ask three questions:

Question 1 via `AskUserQuestion`:
```
How should completed features be delivered?
```
Options: `["PR to target branch (recommended)", "Direct merge to target branch"]`

Question 2 via `AskUserQuestion`:
```
What is the target branch?
```
Options: `["{detected-main-branch}", "Other (specify)"]`

Question 3 via `AskUserQuestion`:
```
Would you like checkpoint stops between stages?

With checkpoints ON, the pipeline pauses after each stage and shows you what was built
before asking whether to proceed. Useful if you want to review the plan, contracts, or
implementation before they become irreversible. You can still cancel at any time via
`touch .axiom/CANCEL` regardless of this setting.
```
Options: `["No — run fully autonomous (recommended)", "Yes — pause between each stage for review"]`

Persist answers to `.axiom/config.json`:
```
Read(".axiom/config.json")
Edit(".axiom/config.json", old_delivery_mode, new_delivery_mode)
Edit(".axiom/config.json", "\"checkpoint_mode\": false", "\"checkpoint_mode\": {true|false per answer}")
```

### Write design.json

After Phase A translation and Phase B selection, write the complete `design.json`:

```json
{
  "run_id": "ax-a3f2c1d9",
  "feature_slug": "stripe-webhook-handler",
  "ambiguity_score": 0.14,
  "goals": ["validate stripe signature", "persist webhook event", "return 200"],
  "constraints": ["must not modify billing schema", "idempotent on retry"],
  "acceptance_criteria": ["signature validation test passes", "event persisted to events table"],
  "chosen_approach": "webhook-first with idempotency key",
  "rejected_approaches": ["polling-based", "queue-backed async"],
  "scope": ["src/payments/"],
  "restricted": ["src/billing/schema.ts"],
  "source": "interview",
  "ticket_id": null
}
```

```
Write(".axiom/state/{run-id}/design.json", designJson)
```

---

## Stage 0: Spec-Seeded Behaviour (`--spec` mode)

When invoked with `--spec {path}`, Stage 0 replaces blank-slate discovery with a targeted refinement loop. The brainstorm spec is treated as prior work — already explored, already approved by the user — so Opus refines rather than discovers.

### Step 1: Parse the spec

Read the spec document and extract:
- **Goal** — what the feature/change is meant to accomplish
- **Constraints** — tech stack, scope limits, non-goals stated in the spec
- **Acceptance criteria** — any success conditions or test cases mentioned
- **Proposed approaches** — any design options or recommendations in the spec

Assess each dimension on the same 0–100% clarity scale used in Phase A. A well-written brainstorm spec will typically land at 30–60% ambiguity overall (goal is clear, implementation details are not).

### Step 2: Targeted refinement (Phase A condensed)

Run a condensed Phase A using only the ambiguity dimensions that the spec left unresolved:
- Skip any dimension already scored ≤ 20% ambiguous
- Ask at most **3 targeted questions** total (vs. the normal 8-round ceiling)
- Challenge agent fires once if any answer introduces a new unknown
- Exit when overall ambiguity ≤ 20% or question budget is exhausted

Summarise the spec to the user at the start:
> "I've read the brainstorm spec at `{path}`. I have a clear picture of the goal and constraints. I need to clarify a few implementation details before we pick an approach."

### Step 3: Approach selection (Phase B — unchanged)

Run standard Phase B. If the spec already proposes approaches, surface them as the candidate set and add any Opus-generated alternatives. User selects; Opus authors contracts as normal.

### Ambiguity score in design.json

Set `"ambiguity_score"` to the final post-refinement value (not the spec's initial score), so the PR body and review stage reflect actual remaining uncertainty.

---

## Stage 1 -- Environment Check (Haiku)

**Model:** Haiku
**Input:** `design.json`, project environment
**Output:** Claimed worktree slot with feature branch
**Gate:** All 7 checks must pass (warnings allowed, errors block)

Check for cancel sentinel: if `.axiom/CANCEL` exists, enter cancellation flow (see Cancellation section).
If `config.checkpoint_mode` is `true`, run the Stage 0→1 checkpoint (see Checkpoint Gate section).

End Stage 0 timing, start Stage 1:
```
Bash("node ~/.claude/hud/axiom-timing.mjs --end-stage 0 success || true")
Bash("node ~/.claude/hud/axiom-timing.mjs --start-stage 1 \"Inspect the System\" haiku || true")
```

Update run state:
```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 1,
  "run_id": "{run-id}",
  "feature_slug": "{slug}",
  "started_at": "<ISO timestamp>"
})
```

### Check 1: Git Repo Check

```
Bash("test -d .git && echo 'OK' || echo 'NO_GIT'")
```

- If `NO_GIT` and `--init` flag was NOT passed: **ERROR**. Stop pipeline.
  > "No git repository found. Run with --init flag to initialize one, or navigate to a git repository."
- If `NO_GIT` and `--init` flag WAS passed:
  ```
  Bash("git init")
  ```
  Generate a stack-appropriate `.gitignore` (detect by existing files: `package.json` -> Node, `requirements.txt`/`pyproject.toml` -> Python, `Cargo.toml` -> Rust, etc.).
  ```
  Bash("git add -A && git commit -m 'Initial commit'")
  ```

### Check 2: Worktree Pool Bootstrap

Verify `.axiom/` namespace exists. If not, run the Namespace Bootstrap section above. If `pool.json` exists, verify slot integrity:

```
Read(".axiom/worktrees/pool.json")
```

Validate: all slots have required fields (`id`, `status`, `run_id`, `branch`, `claimed_at`, `last_heartbeat`). If corrupted, regenerate with defaults.

### Check 3: Branch Protection Check

```
Bash("gh api repos/{owner}/{repo}/branches/{target_branch}/protection 2>/dev/null && echo 'PROTECTED' || echo 'NOT_PROTECTED_OR_UNAVAILABLE'")
```

Extract `{owner}/{repo}` from:
```
Bash("git remote get-url origin 2>/dev/null | sed -E 's|.*github.com[:/]([^/]+/[^/.]+).*|\\1|'")
```

- If `PROTECTED`: override `config.json` delivery mode to `"pr"` regardless of user preference.
- If `NOT_PROTECTED_OR_UNAVAILABLE`: log warning, use `config.json` value. Do not block.

### Check 4: Clean Working Tree

```
Bash("git status --porcelain")
```

- If output is non-empty: **ERROR**. Stop pipeline.
  > "Uncommitted changes detected. Commit or stash changes before running the-axiom-pipe."

### Check 5: Conflict Scan

Read active worktrees from `pool.json`. For each claimed slot, compare its `design.json` scope against the current run's scope:

```
Read(".axiom/worktrees/pool.json")
```

For each claimed slot with a `run_id`:
```
Read(".axiom/state/{other-run-id}/design.json")
```

Compare `scope[]` arrays for directory-level overlap. If overlap detected: **WARN** (do not block).

> "Warning: Active run {other-run-id} overlaps scope directory '{dir}'. File-level conflicts will be caught at Stage 3 merge."

### Check 6: Duplication Scan

Search the codebase for existing implementations that overlap the feature scope. Use Grep to search for key terms from `design.json` goals:

```
Grep(pattern="{key term from goal}", path="{scope directory}")
```

If significant overlap detected: **WARN** (do not block).

> "Warning: Existing implementation found at {file}:{line} that may overlap with this feature."

### Check 7: Pool Slot Claim

**Atomic claim protocol:**

Step 1: Read current pool state:
```
Read(".axiom/worktrees/pool.json")
```

Step 2: Find first slot with `status: "available"`.

Step 3: If no available slot, check for stale slots (heartbeat older than 10 minutes):
```python
stale = now - last_heartbeat > 600 seconds
```
If stale slot found, release it with warning:
```
> "Warning: Releasing stale slot {slot-id} (last heartbeat: {timestamp}). Previous run {run-id} may have crashed."
```

Step 4: If still no available slot, queue and wait:
```
Bash("sleep 5")
```
Then retry from Step 1. Do not fail.

Step 5: Atomic claim via temp file + rename:
```
Bash("cat > .axiom/worktrees/pool.{pid}.tmp << 'POOL_EOF'\n{updated pool.json with slot claimed}\nPOOL_EOF\nmv .axiom/worktrees/pool.{pid}.tmp .axiom/worktrees/pool.json")
```

The claimed slot should contain:
```json
{
  "id": "feature-{N}",
  "status": "claimed",
  "run_id": "ax-a3f2c1d9",
  "branch": "feature/ax-a3f2c1d9-stripe-webhook-handler",
  "claimed_at": "2026-03-13T10:00:00Z",
  "last_heartbeat": "2026-03-13T10:00:00Z"
}
```

### Create Worktree

After all checks pass:

```
Bash("git worktree add .axiom/worktrees/{slot-id} -b feature/ax-{run-id}-{feature-slug}")
```

This creates an isolated working directory with its own feature branch.

---

## Stage 2 -- Planning (Opus)

**Model:** Opus
**Input:** `design.json` + codebase context
**Output:** `feature-plan.json` + `contracts/{unit-id}.json` for each unit
**Gate:** All contracts pass independent Critic review

Check for cancel sentinel: if `.axiom/CANCEL` exists, enter cancellation flow (see Cancellation section).
If `config.checkpoint_mode` is `true`, run the Stage 1→2 checkpoint (see Checkpoint Gate section).

End Stage 1 timing, start Stage 2:
```
Bash("node ~/.claude/hud/axiom-timing.mjs --end-stage 1 success || true")
Bash("node ~/.claude/hud/axiom-timing.mjs --start-stage 2 \"Derive the Axioms\" opus || true")
```

Update run state:
```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 2,
  "run_id": "{run-id}",
  "feature_slug": "{slug}",
  "started_at": "<ISO timestamp>"
})
```

### Opus Challenge-the-Brief Gate

Before generating any contracts, Opus evaluates `design.json` for soundness:

Read the design:
```
Read(".axiom/state/{run-id}/design.json")
```

Explore the codebase within the declared scope. If `context_source: "mcp"` is set in run state (from Stage 0 MCP detection), prefer semantic queries over raw file exploration:

```
// If MCP context engine available:
Query dependency graph for modules in {scope directories}
Retrieve interfaces, exports, and type definitions relevant to {goals}

// Otherwise:
Glob(pattern="**/*", path="{scope directories}")
Read({key files in scope})
```

Opus must answer these questions before proceeding:
1. Are the goals achievable within the declared scope?
2. Do the constraints conflict with each other?
3. Are the acceptance criteria testable?
4. Would implementing this feature cause architectural harm to existing code?

If concerns are found, Opus surfaces them and proposes modified scope. Does NOT silently proceed.

Use `AskUserQuestion` if scope modification requires user approval:
```
I've identified a concern with the design:
{concern description}

Proposed modification: {modification}

Proceed with modification, or continue with original scope?
```

### Structured Deliberation (RALPLAN-DR)

After the Challenge-the-Brief gate passes, run a structured deliberation loop before generating contracts. This ensures design choices are challenged and documented, not just validated for correctness.

**Step 1: Planner produces RALPLAN-DR summary.**

Based on `design.json` and the codebase context, produce:

```json
{
  "principles": [
    "Separation of concerns: webhook handling vs event persistence",
    "Idempotency: every operation must be safely retryable",
    "Blast radius: changes confined to src/payments/"
  ],
  "decision_drivers": [
    "Must not modify billing schema (hard constraint)",
    "Must handle Stripe signature verification (security requirement)",
    "Should minimize new dependencies (operational preference)"
  ],
  "options": [
    {
      "name": "Synchronous handler with inline persistence",
      "pros": ["Simple, easy to reason about", "Single transaction boundary"],
      "cons": ["Blocks the HTTP response", "Retry requires full re-processing"]
    },
    {
      "name": "Async handler with event queue",
      "pros": ["Non-blocking response", "Natural retry semantics"],
      "cons": ["Adds queue dependency", "Eventual consistency complexity"]
    }
  ],
  "invalidation_rationale": null
}
```

At least 2 viable options are required. If only one option exists, provide explicit invalidation rationale for alternatives.

**Step 2: Architect review (independent agent).**

Spawn an Opus agent for architectural review:

```
TaskCreate(
  subagent_type="general-purpose",
  model="opus",
  description="Architect review of RALPLAN-DR summary for axiom run {run-id}",
  context={
    "design": {design.json},
    "ralplan_summary": {RALPLAN-DR summary from Step 1},
    "codebase_context": {relevant codebase files},
    "instructions": "Review the design for architectural soundness. You MUST include:
      1. Strongest steelman counterargument (antithesis) against the favored option
      2. At least one meaningful tradeoff tension between options
      3. A synthesis path if one exists (combining strengths of multiple options)
      Return JSON: { antithesis: string, tradeoff_tensions: string[], synthesis: string|null, verdict: 'approve'|'revise', revision_feedback: string|null }"
  }
)
```

**Step 3: Critic validation (independent agent).**

Wait for the Architect to complete, then spawn:

```
TaskCreate(
  subagent_type="general-purpose",
  model="opus",
  description="Critic validation of RALPLAN-DR for axiom run {run-id}",
  context={
    "design": {design.json},
    "ralplan_summary": {RALPLAN-DR summary},
    "architect_review": {Architect result from Step 2},
    "instructions": "Critically evaluate the design deliberation. You MUST verify:
      1. Principle-option consistency: do the options actually serve the stated principles?
      2. Fair alternative exploration: were alternatives genuinely considered or strawmanned?
      3. Risk mitigation clarity: are risks identified and mitigated?
      4. Testable acceptance criteria: can each criterion be verified by a test?
      REJECT if: shallow alternatives, driver contradictions, vague risks, or weak verification.
      Return JSON: { verdict: 'approve'|'reject', rejection_reasons: string[]|null, improvement_suggestions: string[] }"
  }
)
```

**Step 4: Re-review loop (max 3 iterations).**

If Critic rejects:
1. Collect rejection feedback from Architect + Critic
2. Planner revises the RALPLAN-DR summary incorporating feedback
3. Return to Step 2 (Architect reviews revised summary)
4. Return to Step 3 (Critic evaluates revised summary)
5. If 3 iterations reached without approval, present best version to user and proceed with a note in `design.json` that deliberation did not reach consensus

**Step 5: Record ADR (Architecture Decision Record).**

On Critic approval, write the ADR to the run state:

```json
{
  "decision": "Synchronous handler with inline persistence",
  "drivers": ["Must not modify billing schema", "Minimize new dependencies"],
  "alternatives_considered": ["Async handler with event queue"],
  "why_chosen": "Simpler architecture, single transaction boundary, no queue dependency. The tradeoff of blocking the response is acceptable given webhook retry semantics.",
  "consequences": ["Response time tied to DB write latency", "Must implement idempotency at handler level"],
  "follow_ups": ["Monitor webhook response times", "Add circuit breaker if latency exceeds 3s"]
}
```

```
Write(".axiom/state/{run-id}/adr.json", adrJson)
```

The ADR is included in the Stage 6 PR body for reviewers to understand the design rationale.

### Generate Feature Plan

Opus reads `design.json` and the full codebase context within scope, then produces `feature-plan.json`:

```json
{
  "run_id": "ax-a3f2c1d9",
  "units": [
    {
      "unit_id": "unit-event-schema",
      "files": ["src/payments/types.ts"],
      "depends_on": []
    },
    {
      "unit_id": "unit-webhook-handler",
      "files": ["src/payments/webhook.ts"],
      "depends_on": ["unit-event-schema"]
    }
  ],
  "merge_order": ["unit-event-schema", "unit-webhook-handler"],
  "parallelism": 2,
  "restricted_files": ["src/billing/schema.ts"]
}
```

**Constraints on the feature plan:**
- `merge_order` must be a valid topological sort of the dependency graph (no cycles)
- `files[]` must be disjoint across units (no file appears in two units)
- `restricted_files` must include all files from `design.json.restricted`
- `parallelism` should not exceed the number of independent units (units with no unresolved dependencies)

```
Write(".axiom/state/{run-id}/feature-plan.json", featurePlanJson)
```

### Generate Contract Set

One contract per unit. Each contract is Opus's design decision -- not a transcription of the feature description.

**Contract schema:**

```json
{
  "unit_id": "unit-webhook-handler",
  "files": ["src/payments/webhook.ts"],
  "inputs": { "request": "WebhookRequest", "signature": "string" },
  "outputs": { "response": "WebhookResponse", "persisted": "WebhookEvent" },
  "function_signatures": ["handleWebhook(req: WebhookRequest): Promise<WebhookResponse>"],
  "side_effects": ["INSERT into events table", "no external calls"],
  "dependencies": ["unit-event-schema"],
  "restricted_from": ["src/billing/schema.ts"]
}
```

**Contract fields explained:**
- `unit_id`: Unique identifier matching the feature plan unit
- `files`: Exact files this unit will create or modify
- `inputs`: Named input parameters with their types
- `outputs`: Named output values with their types
- `function_signatures`: Exact function signatures the implementation must expose
- `side_effects`: All side effects this unit performs (DB writes, API calls, file I/O)
- `dependencies`: Other units this unit depends on (must be implemented first or in parallel with merge)
- `restricted_from`: Files this unit's agent is forbidden from touching

**Inject path-scoped instructions into contracts:**

Before writing each contract, check if `.axiom/instructions/` directory exists. If it does, match each instruction file's `applyTo` glob against the contract's `files[]`:

```
Glob(pattern="*.md", path=".axiom/instructions/")
```

For each instruction file, read its frontmatter `applyTo` field. If any file in the contract matches the glob, append the instruction content to a `conventions` field in the contract:

```json
{
  "unit_id": "unit-webhook-handler",
  "files": ["src/api/webhooks.ts"],
  "conventions": [
    "All endpoints must return RFC 7807 error format",
    "Input validation via Zod schemas",
    "All handlers must be async"
  ],
  ...
}
```

Also check for `AGENTS.md` files in directories matching the contract's file scope. If found, extract relevant conventions.

Path-scoped instructions ensure Stage 3 agents receive module-specific conventions without Opus having to manually specify every pattern. The instruction files are committed to the repo and versioned.

Write each contract:
```
Write(".axiom/state/{run-id}/contracts/{unit-id}.json", contractJson)
```

### Opus's Explicit Powers in Stage 2

1. **Challenge the brief** -- if `design.json` is ambiguous or would cause architectural harm, Opus surfaces this before generating contracts. Can propose modified scope. Does not silently proceed.
2. **Own the contracts** -- every contract is Opus's design decision. Sonnet agents cannot override contract shapes.
3. **Set the blast radius** -- `restricted_from` field in each contract enforces which files agents cannot touch. Enforced at the Sonnet contract gate (Stage 3), not on trust.

### Critic Pass (Independent Contract Review)

After Opus authors all contracts, run an independent Critic validation against `design.json`. This is a separate evaluation pass -- Opus reviewing its own contracts without an independent pass is insufficient.

**Critic checks:**

1. **Coverage check:** Do contracts collectively cover all acceptance criteria from `design.json`?
   - For each acceptance criterion, at least one contract must address it through its `outputs`, `side_effects`, or `function_signatures`.

2. **Approach adherence:** Does the `chosen_approach` from Phase B reflect in the contract design?
   - Contract structure should implement the selected approach, not an alternative.

3. **Internal consistency:** Are any contracts internally contradictory?
   - No contract should declare an output that conflicts with another contract's input expectations.
   - No circular dependencies in the dependency graph.

4. **Restriction enforcement:** Are restricted files honored in all contracts?
   - Every file in `design.json.restricted` must appear in every contract's `restricted_from`.
   - No contract's `files[]` should overlap with `restricted_files` from the feature plan.

**Critic execution:**

Read all contracts and design.json, then evaluate each check. For each failed check, produce a structured failure:

```json
{
  "check": "coverage",
  "failed_criterion": "event persisted to events table",
  "reason": "No contract declares a side effect for persisting events",
  "affected_contracts": ["unit-webhook-handler"]
}
```

**Rewrite loop:** Failed contracts are sent back to Opus for rewriting with the Critic's failure context. Opus rewrites only the affected contracts. The Critic re-validates. This loop runs at most 3 times. If contracts still fail after 3 Critic iterations, the pipeline halts with a structured error:

> "Contract design failed Critic review after 3 iterations. Last failures: {failure list}. Manual review required."

Stage 3 does NOT begin until all contracts pass the Critic.

### Generate PRD from Contracts

After all contracts pass the Critic, generate a PRD (Product Requirements Document) for structured per-unit completion tracking. This maps each contract's acceptance criteria into a trackable structure that Stage 4 updates and Stage 6 gates on.

Read all contracts from `.axiom/state/{run-id}/contracts/` and generate:

```json
{
  "version": "1.0",
  "run_id": "{run-id}",
  "generated_from": "contracts",
  "stories": [
    {
      "id": "{unit-id}",
      "title": "{unit-id human-readable title from contract}",
      "contract_path": "contracts/{unit-id}.json",
      "acceptance_criteria": [
        "{extracted from contract outputs, side_effects, and function_signatures}"
      ],
      "passes": false,
      "last_verified_at": null,
      "correction_count": 0
    }
  ]
}
```

For each contract:
1. Extract testable acceptance criteria from `outputs`, `side_effects`, and `function_signatures`
2. Each criterion should be a concrete, verifiable statement (e.g., "Function handleWebhook returns WebhookResponse with status field", "Event persisted to events table via INSERT")
3. Set `passes: false` -- Stage 4 validation will update this

```
Write(".axiom/state/{run-id}/prd.json", prdJson)
```

The PRD serves three purposes:
- **Stage 4** updates `passes` per story based on test/validation results
- **Correction system** targets only stories with `passes: false`
- **Stage 6** blocks if any story has `passes: false`

### Stage 2.5: Generate Acceptance Tests (ATDD)

Before implementation begins, generate executable acceptance tests from EARS-formatted contract criteria. This follows the Acceptance Test-Driven Development pattern: tests exist FIRST, agents implement against failing tests.

**Step 1: Detect project test framework.**

```
Bash("cd {worktree_path} && ls jest.config* vitest.config* pytest.ini conftest.py Cargo.toml go.mod 2>/dev/null")
```

Map to test framework: Jest, Vitest, pytest, cargo test, go test, etc.

**Step 2: Generate acceptance tests from EARS criteria.**

Spawn a Sonnet agent to generate test files:

```
TaskCreate(
  subagent_type="general-purpose",
  model="sonnet",
  description="Generate ATDD acceptance tests from EARS criteria for axiom run {run-id}",
  context={
    "contracts": {all contract JSONs},
    "design_criteria": {EARS-formatted acceptance_criteria from design.json},
    "test_framework": "{detected framework}",
    "worktree_path": "{worktree_path}",
    "instructions": "Generate one test file per unit contract. Each EARS criterion maps to a test case:

      - THE SYSTEM SHALL {X} → test that X is true in all cases
      - WHEN {event} THE SYSTEM SHALL {response} → test that triggering {event} produces {response}
      - WHILE {state} THE SYSTEM SHALL {behavior} → test that sets up {state} then verifies {behavior}
      - WHERE {condition} THE SYSTEM SHALL {behavior} → test with and without {condition}
      - THE SYSTEM SHALL NOT {X} → test that X is prevented/rejected
      - WHEN {A} AND {B} THE SYSTEM SHALL {C} → test with both conditions true

      Test file naming: {unit-id}.acceptance.test.{ext}
      Tests MUST reference contract function signatures for imports.
      Tests MUST be implementation-independent — test behavior, not internals.
      Commit tests to the worktree."
  }
)
```

**Step 3: Run tests — they MUST fail (RED phase).**

```
Bash("cd {worktree_path} && {test_command} --testPathPattern='acceptance' 2>&1 || true")
```

- If all tests fail: correct — implementation does not exist yet. Proceed.
- If some tests pass: the criterion is already satisfied by existing code. Mark those PRD stories as pre-satisfied and skip them in Stage 3.
- If test generation itself fails (syntax errors in tests): fix the test files before proceeding.

**Step 4: Pass test file paths to Stage 3 agents.**

Each Stage 3 agent receives its acceptance test file alongside the contract:
```json
{
  "contract": {contract JSON},
  "acceptance_test_file": ".axiom/state/{run-id}/tests/{unit-id}.acceptance.test.{ext}",
  "instruction_addendum": "Your implementation MUST make all tests in the acceptance test file pass. Run the tests after implementation to verify."
}
```

This creates a tight feedback loop: agents implement against concrete failing tests, not abstract contract text. Stage 4 then verifies all acceptance tests pass as part of validation.

---

## Stage 3 -- Implementation (Sonnet x N, parallel)

**Model:** Sonnet (one per unit, up to `parallelism` concurrent)
**Input:** Per-agent: its contract JSON + files listed in contract as codebase context
**Output:** Implemented code on sub-branches, merged into feature branch
**Gate:** All units pass inline contract gate + merge protocol completes

Check for cancel sentinel: if `.axiom/CANCEL` exists, enter cancellation flow (see Cancellation section).
If `config.checkpoint_mode` is `true`, run the Stage 2→3 checkpoint (see Checkpoint Gate section).

End Stage 2 timing, start Stage 3:
```
Bash("node ~/.claude/hud/axiom-timing.mjs --end-stage 2 success || true")
Bash("node ~/.claude/hud/axiom-timing.mjs --start-stage 3 \"Execute the Inference\" sonnet || true")
```

Update run state:
```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 3,
  "run_id": "{run-id}",
  "feature_slug": "{slug}",
  "started_at": "<ISO timestamp>"
})
```

### Agent Progress Tracking

Initialize agent progress (visible in HUD statusline):
```
Write(".axiom/state/{run-id}/agent-status.json", {
  "phase": "implementing",
  "total": {number of units from feature-plan.json},
  "parallelism": {parallelism from feature-plan.json},
  "agents": [
    { "id": "{unit-id}", "status": "pending" }
    // ... one entry per unit from feature-plan.json
  ],
  "merge_progress": 0
})
```

Report to user:
> "Stage 3: Execute the Inference -- {total} agents, parallelism {P}"

### Branch Topology

```
main
 +-- feature/ax-{run-id}-{slug}                         <-- main feature branch
      (lives in .axiom/worktrees/{slot-id}/)
      |
      +-- feature/{run-id}/unit-{unit-id-1}              <-- agent sub-branch
          (.axiom/worktrees/{slot-id}/agents/{unit-id-1}/)
      +-- feature/{run-id}/unit-{unit-id-2}              <-- agent sub-branch
          (.axiom/worktrees/{slot-id}/agents/{unit-id-2}/)
```

**IMPORTANT:** Git does not allow multiple branches checked out simultaneously in a single worktree folder. Parallel agents MUST each have their own worktree path. Each agent sub-branch is created via `git worktree add` into a dedicated subfolder, not `git checkout -b` in the shared slot folder. After merge, agent sub-worktrees are removed.

Pool slots remain at 3 (3 simultaneous features). Within each slot, N agent sub-worktrees are created temporarily for Stage 3 and cleaned up after the merge protocol completes.

### Per-Agent Lifecycle

For each unit in `feature-plan.json`, determine the appropriate model tier based on contract complexity, then spawn the agent.

**Model routing per unit:**

Evaluate each contract to determine complexity:
- **File count**: `contract.files.length`
- **Function count**: `contract.function_signatures.length`
- **Side effect count**: `contract.side_effects.length`
- **Has dependencies**: `contract.dependencies.length > 0`

Routing heuristic:
| Condition | Model | Rationale |
|-----------|-------|-----------|
| 1 file, <=2 functions, 0 side effects, no dependencies | **haiku** | Trivial unit (type export, config, constants) |
| 5+ files OR 8+ functions OR complex side effects (DB migrations, API integrations) | **opus** | Architecturally complex unit needing stronger reasoning |
| Everything else | **sonnet** | Standard implementation (default) |

Store the chosen model in `agent-status.json` for each unit for HUD display and timing.

Before spawning each agent, record timing with the actual model tier:
```
Bash("node ~/.claude/hud/axiom-timing.mjs --start-agent 3 {unit-id} {model_tier} || true")
```

```
TaskCreate(
  subagent_type="general-purpose",
  model="{model_tier}",
  description="Implement unit {unit-id} per contract",
  context={
    "contract": {contract JSON},
    "codebase_files": {content of files listed in contract.files + dependency contract files},
    "worktree_path": ".axiom/worktrees/{slot-id}",
    "run_id": "{run-id}",
    "unit_id": "{unit-id}"
  }
)
```

**Before spawning agents, create sub-worktrees for each unit:**

```
Bash("git worktree add .axiom/worktrees/{slot-id}/agents/{unit-id} -b feature/{run-id}/unit-{unit-id} feature/ax-{run-id}-{slug}")
```

Each agent gets a fully isolated working directory. The sub-branch is created off the feature branch HEAD at Stage 3 start.

**Agent instructions (injected into each TaskCreate):**

```
You are implementing unit "{unit-id}" for axiom run "{run-id}".

══════════════════════════════════════════════════════════════
CONTRACT (ground truth -- deviations will be caught and rejected)
══════════════════════════════════════════════════════════════

{contract JSON}

══════════════════════════════════════════════════════════════
HARD CONSTRAINTS (enforced at contract gate after completion)
══════════════════════════════════════════════════════════════

SIGNATURES: You MUST implement these exact function signatures:
{contract.function_signatures, one per line}

RETURN SHAPES: Every function must return exactly:
{contract.outputs, one per line}

SIDE EFFECTS: Your implementation MUST produce these effects:
{contract.side_effects, one per line}

RESTRICTED FILES (do NOT read, modify, import from, or reference):
{contract.restricted_from, one per line}

FILE SCOPE: You may ONLY create or modify these files:
{contract.files, one per line}

══════════════════════════════════════════════════════════════
INSTRUCTIONS
══════════════════════════════════════════════════════════════

1. Your isolated worktree is at: {agent_worktree_path}
   (.axiom/worktrees/{slot-id}/agents/{unit-id}/)
2. All your work happens in this directory -- do NOT navigate outside it
3. Implement the files listed in your contract
4. Before writing any code, re-read the HARD CONSTRAINTS above
5. After implementation, self-check:
   - Does every function signature match exactly?
   - Does every return shape match?
   - Are all declared side effects present?
   - Did you touch any restricted file? (If yes, undo immediately)
6. If you encounter a contract ambiguity or need coordination with another unit,
   signal the orchestrator via SendMessage BEFORE proceeding:
   SendMessage(to="lead", message="SIGNAL:AMBIGUITY unit={unit-id} issue={description}")
   SendMessage(to="lead", message="SIGNAL:COORDINATE unit={unit-id} needs={other-unit-id} reason={description}")
   Continue working on unblocked parts while waiting for a response.
7. Commit your changes:
   git add {contract.files}
   git commit -m "feat({unit-id}): implement {unit-id} per contract"
8. Report completion
```

The enhanced prompt structure separates contract, constraints, and instructions into visually distinct blocks. This reduces the chance of agents drifting from contract requirements mid-implementation. The self-check step (5) acts as a lightweight pre-gate before the formal inline contract gate runs.

### Inter-Agent Signal Protocol

Stage 3 agents can signal the orchestrator for two types of issues:

**`SIGNAL:AMBIGUITY`** — The contract is unclear about a specific behavior. The orchestrator:
1. Reads the ambiguity description
2. Checks if `design.json` or the ADR resolves it
3. If resolved: sends clarification back via `SendMessage(to="{agent-name}", message="CLARIFY: {resolution}")`
4. If not resolved: pauses the agent, asks the user via `AskUserQuestion`, then relays the answer

**`SIGNAL:COORDINATE`** — The agent needs to coordinate with another unit (e.g., shared interface, import dependency not captured in contracts). The orchestrator:
1. Checks if the dependency is already in `feature-plan.json.merge_order`
2. If yes: sends the other unit's contract to the requesting agent
3. If no: this is an undiscovered dependency. The orchestrator updates the feature plan and may re-sequence the merge order

Signals are optional — agents should attempt to resolve ambiguities from the contract first. Signals are for genuine blockers, not design questions.

**Parallelism control:** Spawn agents up to the `parallelism` value from the feature plan. If `parallelism` is 2 and there are 4 units, spawn the first 2, wait for them to complete, then spawn the next 2 (respecting dependency order).

Units with unresolved dependencies must wait for their dependencies to complete and merge first.

**Agent status updates:** Before spawning each batch, update `agent-status.json` -- set batch agents to `"running"` and write the full file. Report to user which agents are starting:
> "Batch {N}: Starting agents {unit-id-1}, {unit-id-2}..."

**HUD integration:** The `agent-status.json` file is read by `axiom-hud.mjs` to display real-time agent progress in the status line. Status transitions that should be written to `agent-status.json`:
- `"pending"` → agent queued, waiting for dependency resolution or parallelism slot
- `"implementing"` → agent spawned and working
- `"merging"` → agent completed, merge protocol running for this unit
- `"correcting"` → contract gate failed, entering correction system
- `"completed"` → merged and contract gate passed

HUD reads this file and renders: `Axiom S3 [{completed}/{total}] {unit-id}:{status} ...`

### Inline Contract Gate (per agent, Sonnet validates)

After each agent reports completion, validate its output against the contract:

**Step 1: Signature check**
```
Grep(pattern="{each function_signature}", path="{worktree}/{contract.files}")
```
Verify every declared function signature exists in the implemented files.

**Step 2: Return shape check**
Read the implemented files and verify return types match `contract.outputs`.

**Step 3: Side effects check**
Verify declared side effects are present (e.g., DB operations, API calls).

**Step 4: Restricted files check**
```
Bash("cd .axiom/worktrees/{slot-id}/agents/{unit-id} && git diff HEAD --name-only")
```
Verify no file in `contract.restricted_from` appears in the diff.

If all checks pass, record agent timing completion and update status:
```
Bash("node ~/.claude/hud/axiom-timing.mjs --end-agent 3 {unit-id} || true")
```
Update `agent-status.json`: set agent {unit-id} status to `"completed"` and write the full file.
Report: > "Agent {unit-id} completed -- contract gate passed"

If any check fails: update agent status to `"correcting"` in `agent-status.json`, then enter the Adaptive Correction System (see below) for this unit. After correction succeeds, update status to `"completed"`.

### Heartbeat

Update the pool slot heartbeat every 5 minutes during **all stages that hold a slot (Stages 1–6)**. Update at each stage transition and periodically during long-running stages (Stage 3 implementation, Stage 4 validation, Stage 5 review).

```
Read(".axiom/worktrees/pool.json")
```
Update the claimed slot's `last_heartbeat` to current ISO timestamp.
```
Write(".axiom/worktrees/pool.json", updatedPoolJson) -- via atomic temp+rename
```

A slot with no heartbeat update for 10 minutes is considered stale and may be reclaimed by another invocation.

### Merge Protocol (sequential, dependency-sorted)

Once ALL agents report done and pass their contract gates, a dedicated merge sequence executes in `merge_order` from the feature plan.

Update agent status for merge phase:
```
Read(".axiom/state/{run-id}/agent-status.json")
```
Set `"phase": "merging"`, `"merge_progress": 0`. Write back.
Report: > "All {N} agents completed. Starting merge protocol."

**For each unit in merge_order:**

After each successful unit merge, increment `merge_progress` in `agent-status.json` and write back.

**Step 1: Merge sub-branch into feature branch**
```
Bash("cd {worktree_path} && git checkout feature/ax-{run-id}-{slug} && git merge feature/{run-id}/unit-{unit-id} --no-ff -m 'merge: unit-{unit-id} into feature branch'")
```

**Step 2: Re-run contract gate on merged result**
Run the full contract gate (signatures, return shapes, side effects, restricted files) on the merged state -- not just the unit in isolation.

**Step 3: If merge conflict**
Sonnet merge agent resolves using contract definitions as ground truth. Contracts define the correct interface, not the conflicting code.

```
Bash("cd {worktree_path} && git diff --name-only --diff-filter=U")
```

For each conflicted file, read the conflict markers:
```
Read("{worktree_path}/{conflicted_file}")
```

Resolve by selecting the implementation that matches the contract for the file's owning unit. Edit the file to remove conflict markers:
```
Edit("{worktree_path}/{conflicted_file}", conflict_section, resolved_section)
```

Then complete the merge:
```
Bash("cd {worktree_path} && git add {resolved_files} && git commit -m 'resolve: merge conflict in {files} using contract ground truth'")
```

**Step 4: Re-run contract gate after resolution**
If the resolved merge still fails the contract gate, the conflicting units are re-implemented sequentially (not in parallel) with explicit awareness of each other's contracts:

```
TaskCreate(
  subagent_type="general-purpose",
  model="sonnet",
  description="Re-implement unit {unit-id} sequentially after merge conflict",
  context={
    "contract": {contract JSON},
    "conflicting_contract": {other unit's contract JSON},
    "merged_state": {current merged code},
    "worktree_path": "{worktree_path}",
    "instruction": "Implement with awareness of the conflicting unit's contract. Your implementation must coexist."
  }
)
```

**Step 5: Repeat for each unit in merge_order**

After all units are merged, the feature branch contains the complete implementation.

### Optional: Post-Implementation Cleanup (Stage 3.5)

If `config.json.post_impl_cleanup` is `true`, run a slop-cleaning pass on the implementation output before Stage 4 validation. This catches AI-generated code patterns that compile and pass tests but degrade maintainability:

1. Get the list of files modified by the implementation:
   ```
   Bash("cd {worktree_path} && git diff --name-only {base_branch}...HEAD")
   ```

2. Invoke the `/ai-slop-cleaner` skill (if available) targeting only those files:
   ```
   Skill("ai-slop-cleaner", args="--files {modified_files} --review")
   ```

3. If `/ai-slop-cleaner` is not available, skip silently. This is an optional enhancement.

4. If the cleaner makes changes, commit them:
   ```
   Bash("cd {worktree_path} && git add -A && git commit -m 'refactor: post-implementation cleanup via ai-slop-cleaner' || true")
   ```

**Slop patterns targeted:** dead code, needless abstraction, boundary violations, duplication across units, over-engineered error handling, unnecessary type assertions.

**Constraint:** The cleaner MUST NOT change any function signature, return shape, or side effect declared in contracts. Contract compliance is verified again at Stage 4.

---

## Stage 4 -- Validation (Haiku)

**Model:** Haiku
**Input:** Merged feature branch in worktree
**Output:** Validation report (pass/fail per check)
**Gate:** All validation checks pass (failures enter correction chain)

Check for cancel sentinel: if `.axiom/CANCEL` exists, enter cancellation flow (see Cancellation section).
If `config.checkpoint_mode` is `true`, run the Stage 3→4 checkpoint (see Checkpoint Gate section).

End Stage 3 timing, start Stage 4:
```
Bash("node ~/.claude/hud/axiom-timing.mjs --end-stage 3 success || true")
Bash("node ~/.claude/hud/axiom-timing.mjs --start-stage 4 \"Verify the Proof\" haiku || true")
```

Update run state:
```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 4,
  "run_id": "{run-id}",
  "feature_slug": "{slug}",
  "started_at": "<ISO timestamp>"
})
```

### Step 1: Detect Package Manager

Check for lockfiles in the worktree:

```
Bash("cd {worktree_path} && ls package-lock.json yarn.lock pnpm-lock.yaml poetry.lock Pipfile.lock Cargo.lock go.sum 2>/dev/null")
```

| Lockfile | Package Manager | Install Command |
|---|---|---|
| `package-lock.json` | npm | `npm ci` |
| `yarn.lock` | yarn | `yarn install --frozen-lockfile` |
| `pnpm-lock.yaml` | pnpm | `pnpm install --frozen-lockfile` |
| `poetry.lock` | poetry | `poetry install` |
| `Pipfile.lock` | pipenv | `pipenv install` |
| `Cargo.lock` | cargo | `cargo build` |
| `go.sum` | go | `go mod download` |

Override with `config.json.package_manager` if set.

### Step 2: Install Dependencies

```
Bash("cd {worktree_path} && {install_command}")
```

### Step 3: Test Suite Check

If no test files exist in the project:

```
Bash("cd {worktree_path} && find . -name '*.test.*' -o -name '*.spec.*' -o -name 'test_*' -o -name '*_test.*' | head -5")
```

If no tests found, spawn a Sonnet agent to generate a baseline test suite covering the contracts:

```
TaskCreate(
  subagent_type="general-purpose",
  model="sonnet",
  description="Generate baseline test suite for the-axiom-pipe contracts",
  context={
    "contracts": {all contract JSONs},
    "design": {design.json},
    "worktree_path": "{worktree_path}",
    "instruction": "Generate tests that verify each acceptance criterion from design.json. Cover function signatures, return shapes, and side effects from contracts. Not comprehensive -- enough to validate acceptance criteria."
  }
)
```

### Step 4: Run Validation Suite

**Tests:**
```
Bash("cd {worktree_path} && {test_command}")
```

Auto-detect test command if `config.json.test_command` is null:
| Indicator | Test Command |
|---|---|
| `package.json` with `test` script | `npm test` |
| `pytest.ini` or `conftest.py` | `pytest` |
| `Cargo.toml` | `cargo test` |
| `go.mod` | `go test ./...` |

**Type check:**
| Indicator | Type Check Command |
|---|---|
| `tsconfig.json` | `npx tsc --noEmit` |
| `mypy.ini` or `[mypy]` in setup.cfg | `mypy .` |
| `pyrightconfig.json` | `pyright` |

```
Bash("cd {worktree_path} && {typecheck_command}")
```

**Lint:**
| Indicator | Lint Command |
|---|---|
| `.eslintrc*` or `eslint.config.*` | `npx eslint .` |
| `ruff.toml` or `[tool.ruff]` | `ruff check .` |
| `Cargo.toml` | `cargo clippy` |

```
Bash("cd {worktree_path} && {lint_command}")
```

### Step 5: Acceptance Criteria Mapping

For each acceptance criterion in `design.json`, Haiku maps it to a specific test result or observable output:

```
| Criterion | Evidence | Status |
|---|---|---|
| "signature validation test passes" | test_webhook.py::test_signature_validation PASSED | PASS |
| "event persisted to events table" | test_webhook.py::test_event_persistence PASSED | PASS |
```

Criteria without corresponding test results are flagged for Stage 5 (Opus review).

### Validation Report

Produce a structured validation report:

```json
{
  "tests": { "status": "pass", "passed": 12, "failed": 0, "skipped": 1 },
  "typecheck": { "status": "pass", "errors": 0 },
  "lint": { "status": "pass", "warnings": 3, "errors": 0 },
  "acceptance_criteria": [
    { "criterion": "signature validation test passes", "status": "pass", "evidence": "test_webhook.py::test_signature_validation" },
    { "criterion": "event persisted to events table", "status": "pass", "evidence": "test_webhook.py::test_event_persistence" }
  ]
}
```

Persist the report for Stage 5 to reference on resume:
```
Write(".axiom/state/{run-id}/validation-report.json", validationReport)
```

### Step 5.5: Browser-Based Verification (optional)

If the project has a web UI and Playwright or browser automation tools are available, run UI-level verification after automated tests pass. This catches "Potemkin interfaces" — features that pass unit tests but don't actually work in the browser.

**Activation:** This step runs only when ALL of these conditions are met:
1. The project has a web entry point (detected via `package.json` scripts: `"start"`, `"dev"`, or `"serve"`)
2. Playwright MCP tools are available (`mcp__plugin_playwright_playwright__*`)
3. At least one acceptance criterion references user-facing behavior (e.g., "user can see...", "page displays...", "form submits...")

**Execution:**
1. Start the development server:
   ```
   Bash("cd {worktree_path} && {start_command} &", run_in_background=true)
   ```
   Wait for the server to be ready (poll localhost until HTTP 200).

2. For each UI-related acceptance criterion, use Playwright to:
   - Navigate to the relevant page
   - Take a snapshot of the page state
   - Verify the expected elements/behavior exist
   - Capture a screenshot as evidence

3. Record results in the validation report:
   ```json
   {
     "browser_verification": {
       "status": "pass|fail|skipped",
       "checks": [
         { "criterion": "webhook status page shows events", "status": "pass", "screenshot": "browser-check-1.png" }
       ]
     }
   }
   ```

4. Stop the development server.

**If Playwright is not available or the project has no web UI, skip this step silently.** Browser verification is additive — it does not replace automated tests.

### Step 6: Update PRD Story Status

Read `.axiom/state/{run-id}/prd.json` and update each story based on validation results:

For each story in `prd.json`:
1. Check if all acceptance criteria for this story map to passing tests/checks in the validation report
2. If all criteria pass: set `passes: true`, `last_verified_at: <ISO timestamp>`
3. If any criterion fails: keep `passes: false`, increment `correction_count`

```
Read(".axiom/state/{run-id}/prd.json")
// Update per-story passes based on validation results
Write(".axiom/state/{run-id}/prd.json", updatedPrd)
```

### Step 7: Validation Cycling (UltraQA-style)

If any validation check fails, do NOT immediately enter the Adaptive Correction System. Instead, run an iterative fix-and-recheck cycle (max 5 iterations) inspired by OMC's UltraQA pattern:

**Cycle loop (max 5 iterations):**

1. **Diagnose:** Haiku reads the failure output and classifies what went wrong:
   - Which tests failed and why
   - Which type errors exist and in which files
   - Which lint violations need fixing

2. **Fix:** Spawn Sonnet to apply targeted fixes based on Haiku's diagnosis:
   ```
   TaskCreate(
     subagent_type="general-purpose",
     model="sonnet",
     description="Fix validation failures (cycle {N}/5)",
     context={
       "failures": {structured failure list from Haiku diagnosis},
       "worktree_path": "{worktree_path}",
       "contracts": {affected contract JSONs},
       "instruction": "Fix ONLY the listed failures. Do not refactor, do not add features. Minimal changes to make checks pass."
     }
   )
   ```

3. **Recheck:** Re-run the full validation suite (tests, typecheck, lint)

4. **Evaluate:**
   - If all checks pass: exit cycle, update PRD, proceed to Stage 5
   - If same failure signature appears 3 times: early exit cycle (stuck in a loop)
   - If cycle count reaches 5: exit cycle

**Track failure signatures** to detect repeated failures:
```json
{
  "cycle": 3,
  "failure_signature": "test_webhook::test_signature_validation AssertionError: expected 200 got 401",
  "seen_count": 2
}
```

If a failure signature appears 3 times across cycles, it means the fix strategy is not working. Stop cycling for that failure.

**After cycling exhausts (5 iterations or 3x same failure):**
Enter the Adaptive Correction System with the accumulated failure context from all cycles. The correction system receives:
- All cycle results (what was tried, what failed)
- The final failure state
- Which failures are "stuck" (3x same signature)

This gives the correction system richer context than a single-pass failure would.

**If cycling succeeds:** Update PRD, write final validation report, proceed to Stage 5. Success gates Stage 5.

---

## Stage 5 -- Review (Opus)

**Model:** Opus
**Input:** Merged feature branch, design.json, all contracts
**Output:** Verdict (APPROVE, FIX_MINOR, RE-PLAN, REJECT)
**Gate:** Verdict must be APPROVE to proceed to Stage 6

Check for cancel sentinel: if `.axiom/CANCEL` exists, enter cancellation flow (see Cancellation section).
If `config.checkpoint_mode` is `true`, run the Stage 4→5 checkpoint (see Checkpoint Gate section).

End Stage 4 timing, start Stage 5:
```
Bash("node ~/.claude/hud/axiom-timing.mjs --end-stage 4 success || true")
Bash("node ~/.claude/hud/axiom-timing.mjs --start-stage 5 \"Test for Contradictions\" opus || true")
```

Update run state:
```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 5,
  "run_id": "{run-id}",
  "feature_slug": "{slug}",
  "started_at": "<ISO timestamp>"
})
```

### Three-Lens Review (Parallel Independent Specialists)

Stage 5 review MUST be performed by **three separate specialist agents** spawned in parallel via TaskCreate -- NOT inline by the orchestrating Opus that designed the contracts. This prevents self-review bias and ensures each lens gets focused attention from a dedicated agent.

**IMPORTANT:** Do NOT pass `design.json`, interview transcripts, brainstorming spec, or the design conversation history to any reviewer. Reviewers see only:
- What was contracted (contracts)
- What was built (implementation diff)
- What was verified (validation report + PRD status)
- What was off-limits (restricted files)

This forces reviewers to evaluate the implementation on its own merits, not anchored to the designer's intent.

**Shared context** (prepared once, passed to all three agents):

```
shared_review_context = {
  "contracts": {all contract JSONs from .axiom/state/{run-id}/contracts/},
  "implementation_diff": {output of: git diff {base-branch}...feature/ax-{run-id}-{slug}},
  "validation_report": {content of .axiom/state/{run-id}/validation-report.json},
  "prd_status": {content of .axiom/state/{run-id}/prd.json},
  "restricted_files": {from feature-plan.json}
}
```

**Spawn all three reviewers in parallel:**

```
// Agent 1: Security Reviewer
TaskCreate(
  subagent_type="general-purpose",
  model="opus",
  description="Stage 5 Security Review for axiom run {run-id}",
  context={
    ...shared_review_context,
    "role": "security_reviewer",
    "instructions": "You are a security specialist reviewing implementation for axiom run {run-id}. You did NOT design this code. Evaluate ONLY security concerns:
    - Trust boundaries: Does the implementation validate inputs at every boundary?
    - Input validation: Are all external inputs sanitized before use?
    - Secrets exposure: Are credentials, API keys, or tokens hardcoded or logged?
    - OWASP surface: SQL injection, XSS, CSRF, path traversal, insecure deserialization
    - Blast radius: Does the implementation touch files beyond restricted_files?
      Check: no file in restricted_files appears in the diff
    - Dependency risk: Are new dependencies from trusted sources?

    Return JSON: { \"pass\": true|false, \"severity\": \"none|low|medium|high|critical\", \"findings\": [{\"file\": ..., \"line\": ..., \"issue\": ..., \"severity\": ..., \"fix_guidance\": ...}] }"
  }
)

// Agent 2: Code Quality Reviewer
TaskCreate(
  subagent_type="general-purpose",
  model="opus",
  description="Stage 5 Code Quality Review for axiom run {run-id}",
  context={
    ...shared_review_context,
    "role": "code_quality_reviewer",
    "instructions": "You are a code quality specialist reviewing implementation for axiom run {run-id}. You did NOT design this code. Evaluate ONLY code quality:
    - Contract adherence: Does the implementation match EVERY contract signature, input, output, and side effect exactly?
    - Anti-patterns: God objects, deep nesting (>3 levels), magic numbers, copy-paste duplication across units
    - Coupling: Tight coupling to external modules not declared in contracts?
    - Naming: Are names descriptive and consistent with the codebase?
    - Error handling: Are errors handled at boundaries, not swallowed silently?
    - Testability: Can each unit be tested in isolation?

    Return JSON: { \"pass\": true|false, \"findings\": [{\"file\": ..., \"line\": ..., \"issue\": ..., \"fix_guidance\": ...}] }"
  }
)

// Agent 3: Acceptance Criteria Reviewer
TaskCreate(
  subagent_type="general-purpose",
  model="opus",
  description="Stage 5 Acceptance Review for axiom run {run-id}",
  context={
    ...shared_review_context,
    "role": "acceptance_reviewer",
    "instructions": "You are an acceptance criteria specialist reviewing implementation for axiom run {run-id}. You did NOT design this code. Evaluate ONLY whether acceptance criteria are met:
    - For EACH story in prd.json, verify the implementation delivers what the contract specified
    - Reference the validation report for test evidence per criterion
    - Flag any story with passes: false -- this is a hard failure
    - Check: every acceptance criterion has a corresponding passing test or verifiable output
    - Check: no criterion is met only by coincidence (e.g., test passes but for the wrong reason)

    Return JSON: { \"pass\": true|false, \"criteria_results\": [{\"criterion\": ..., \"status\": \"pass|fail|untested\", \"evidence\": ..., \"concern\": ...}] }"
  }
)
```

**Wait for all three to complete, then merge verdicts:**

```
Aggregate rule:
- If ANY reviewer has severity "critical" or "high" -> REJECT
- If ANY reviewer has pass: false with fixable findings -> FIX_MINOR
- If ALL reviewers have pass: true -> APPROVE
- If contract adherence fails fundamentally (wrong signatures, missing units) -> RE-PLAN

Merged verdict JSON:
{
  "verdict": "APPROVE|FIX_MINOR|RE-PLAN|REJECT",
  "lens_results": {
    "security": {agent 1 result},
    "code_quality": {agent 2 result},
    "acceptance": {agent 3 result}
  },
  "fixes": [combined fixable findings from all agents],
  "reason": "..." // only for RE-PLAN or REJECT, sourced from the rejecting agent
}
```

### Verdicts

**`APPROVE`** -- All three lenses pass. Proceed to Stage 6.

**`FIX_MINOR`** -- Small issues found that Sonnet can fix with direction.

The reviewer produces a structured fix list in `lens_results`:
```json
{
  "verdict": "FIX_MINOR",
  "fixes": [
    {
      "file": "src/payments/webhook.ts",
      "line": 42,
      "issue": "Missing input validation on webhook signature",
      "fix_guidance": "Add signature length check before crypto.verify call"
    }
  ]
}
```

Action: Spawn Sonnet to apply fixes in the worktree:
```
TaskCreate(
  subagent_type="general-purpose",
  model="sonnet",
  description="Apply FIX_MINOR patches per independent review",
  context={
    "fixes": {fix list from reviewer},
    "worktree_path": "{worktree_path}"
  }
)
```

After Sonnet patches: re-run Stage 4 (Validation) -> re-run Stage 5 (Review with fresh independent reviewer). This loop is bounded by the correction budget.

**`RE-PLAN`** -- Fundamental contract violation or architecture mismatch.

Opus rewrites ONLY the affected contracts. Stage 3 re-runs for those units ONLY -- not the full implementation.

Action:
1. Opus identifies affected unit IDs
2. Opus rewrites their contracts in `.axiom/state/{run-id}/contracts/{unit-id}.json`
3. New sub-branches are created for affected units: `feature/{run-id}/unit-{unit-id}-v2`
4. Sonnet agents re-implement only those units
5. Merge protocol replays the full merge order but skips units that are already cleanly merged (detected via `git merge-base --is-ancestor`)
6. Re-enter at Stage 4

**`REJECT`** -- Unacceptable security risk or feature would cause architectural harm.

Action:
1. Write structured rejection rationale to `.axiom/state/{run-id}/rejection.json`:
   ```json
   {
     "verdict": "REJECT",
     "reason": "Implementation introduces SQL injection vulnerability in webhook handler that cannot be patched without redesigning the data access layer",
     "affected_files": ["src/payments/webhook.ts"],
     "recommendation": "Redesign data access to use parameterized queries throughout"
   }
   ```
2. Archive the feature branch (do not delete)
3. Release the pool slot
4. Record timing and print summary:
   ```
   Bash("node ~/.claude/hud/axiom-timing.mjs --fail || true")
   Bash("node ~/.claude/hud/axiom-summary.mjs --run-id {run-id} || true")
   ```
5. Clear run state: `Bash("rm -f .axiom/state/run-state.json")`
6. Pipeline terminates. Human intervention required.

> "Pipeline REJECTED at Stage 5 review. Reason: {reason}. Branch preserved at feature/ax-{run-id}-{slug} for inspection. See .axiom/state/{run-id}/rejection.json for details."

---

## Stage 6 -- Commit (Haiku)

**Model:** Haiku
**Input:** Approved feature branch, design.json, config.json
**Output:** PR or merged commit
**Gate:** Successful PR creation or merge

Check for cancel sentinel: if `.axiom/CANCEL` exists, enter cancellation flow (see Cancellation section).
If `config.checkpoint_mode` is `true`, run the Stage 5→6 checkpoint (see Checkpoint Gate section).

End Stage 5 timing, start Stage 6:
```
Bash("node ~/.claude/hud/axiom-timing.mjs --end-stage 5 success || true")
Bash("node ~/.claude/hud/axiom-timing.mjs --start-stage 6 \"Commit the Result\" haiku || true")
```

Update run state:
```
Write(".axiom/state/run-state.json", {
  "active": true,
  "stage": 6,
  "run_id": "{run-id}",
  "feature_slug": "{slug}",
  "started_at": "<ISO timestamp>"
})
```

### PRD Completion Gate

Before any commit or PR creation, verify all PRD stories are complete:

```
Read(".axiom/state/{run-id}/prd.json")
```

If any story has `passes: false`, do NOT proceed. This is a hard gate -- it means Stage 4 validation missed something or the PRD was not updated correctly. Log the failing stories and re-enter Stage 4 for those units.

### Read Config

```
Read(".axiom/config.json")
```

Determine delivery mode: `"pr"` or `"merge"`.

### Commit Message Format

Build the commit message from `design.json`:

```
feat({scope}): {feature_slug as human-readable description}

Implements contract set ax-{run-id}. {Closes #{ticket_id}. | ""}

Contracts: {comma-separated unit-id list from feature-plan.json}
Approach: {chosen_approach from design.json}
Ambiguity score at design: {ambiguity_score * 100}%

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

Where `{scope}` is derived from the primary scope directory in `design.json` (e.g., `payments` from `src/payments/`).

### PR Mode

```
Bash("cd {worktree_path} && git push -u origin feature/ax-{run-id}-{slug}")
```

```
Bash("cd {worktree_path} && gh pr create --title 'feat({scope}): {description}' --body \"$(cat <<'PR_EOF'\n## Summary\n\nImplements contract set ax-{run-id}.{ticket_close_line}\n\n## Contracts\n{unit list with descriptions}\n\n## Approach\n{chosen_approach}\n\nAmbiguity score at design: {ambiguity_score * 100}%\n\n## Acceptance Criteria\n{criteria list with pass/fail from Stage 4}\n\nCo-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>\nPR_EOF\n)\" --base {target_branch}")
```

If `config.json.auto_merge_on_ci_pass` is true:
```
Bash("gh pr merge --auto --squash")
```

### Direct Merge Mode

```
Bash("git checkout {target_branch} && git merge feature/ax-{run-id}-{slug} --no-ff -m \"$(cat <<'MSG_EOF'\nfeat({scope}): {description}\n\nImplements contract set ax-{run-id}.{ticket_close_line}\n\nContracts: {unit-id list}\nApproach: {chosen_approach}\nAmbiguity score at design: {ambiguity_score * 100}%\n\nCo-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>\nMSG_EOF\n)\"")
```

### Cleanup

**Step 1: Remove agent sub-worktrees** (must happen before branch deletion)
```
Bash("git worktree list --porcelain | grep '.axiom/worktrees/{slot-id}/agents' | awk '/worktree/{print $2}' | xargs -r -I{} git worktree remove {} --force")
```

**Step 2: Remove feature worktree** (must happen before branch deletion — worktree references the branch)
```
Bash("git worktree remove .axiom/worktrees/{slot-id} --force")
```

**Step 3: Archive feature branch and sub-branches** (only after worktrees removed)
```
Bash("git branch --list 'feature/{run-id}/*' | xargs -r git branch -D")
Bash("git branch -D feature/ax-{run-id}-{slug} 2>/dev/null; git push origin --delete feature/ax-{run-id}-{slug} 2>/dev/null || true")
```

**Step 4: Release pool slot**

Read pool.json, update the claimed slot:
```json
{
  "id": "feature-{N}",
  "status": "available",
  "run_id": null,
  "branch": null,
  "claimed_at": null,
  "last_heartbeat": null
}
```

Write via atomic temp+rename:
```
Bash("cat > .axiom/worktrees/pool.{pid}.tmp << 'POOL_EOF'\n{updated pool.json}\nPOOL_EOF\nmv .axiom/worktrees/pool.{pid}.tmp .axiom/worktrees/pool.json")
```

**Step 4: Archive run state**

Compile the run log:
```json
{
  "run_id": "ax-a3f2c1d9",
  "feature_slug": "stripe-webhook-handler",
  "started_at": "2026-03-13T10:00:00Z",
  "completed_at": "2026-03-13T10:45:00Z",
  "stages_completed": [0, 1, 2, 3, 4, 5, 6],
  "delivery": { "mode": "pr", "pr_url": "https://github.com/...", "branch": "feature/ax-a3f2c1d9-stripe-webhook-handler" },
  "units": ["unit-event-schema", "unit-webhook-handler"],
  "corrections": { "total": 0, "by_type": {} },
  "ambiguity_score": 0.14,
  "review_verdict": "APPROVE"
}
```

```
Write(".axiom/logs/{run-id}.json", runLogJson)
```

**Step 5: Record timing and print summary**

```
Bash("node ~/.claude/hud/axiom-timing.mjs --end-stage 6 success || true")
Bash("node ~/.claude/hud/axiom-timing.mjs --complete || true")
Bash("node ~/.claude/hud/axiom-summary.mjs --run-id {run-id} || true")
```

**Step 6: Print pipeline completion report**

Read the run log, agent status, and model timing data. Print a structured completion report to the user:

```
═══════════════════════════════════════════════════
  Axiom · Complete
═══════════════════════════════════════════════════

  Feature:      {feature_slug}
  Run ID:       {run-id}
  Delivery:     {PR created at {url} | Merged to {target_branch}}

  Agents:       {N} units ({parallelism} parallel)
                {list each unit-id and its contract gate result}

  Corrections:  {total corrections} ({by_type breakdown if any})
  Review:       {APPROVE | CONDITIONAL | REJECT}

  Model usage shown in the timing table above (from axiom-summary.mjs).
  Run archived to .axiom/logs/{run-id}.json
═══════════════════════════════════════════════════
```

Read `.axiom/state/{run-id}/agent-status.json` for the agent details. Include each agent's unit-id, status, and whether corrections were needed. This gives the user a complete picture of what happened during the pipeline.

**Step 7: Notifications (optional, OMC integration)**

If OMC notification system is configured (Telegram, Discord, Slack, or webhook), send a completion notification:

```
Bash("omc notify 'Axiom pipeline completed: {feature_slug} — PR: {pr_url}' || true")
```

For failed or cancelled pipelines, send:
```
Bash("omc notify 'Axiom pipeline {failed|cancelled} at Stage {N}: {reason}' || true")
```

This is best-effort -- if OMC is not installed or notifications are not configured, the command fails silently (`|| true`). No axiom functionality depends on notifications.

**Step 8: Clear run state and snapshots**

```
Bash("rm -f .axiom/state/run-state.json")
Bash("rm -f .axiom/state/{run-id}/agent-status.json")
Bash("rm -f .axiom/state/{run-id}/correction-loop.json")
Bash("rm -rf .axiom/state/{run-id}-snapshots")
```

Clean up stage snapshot tags (best-effort):
```
Bash("git tag -l 'axiom/{run-id}/*' | xargs -r git tag -d 2>/dev/null || true")
```

---

## Adaptive Correction System

The correction system is invoked from Stages 3, 4, and 5 whenever a gate fails. Entry point is always Haiku classification.

### Correction Persistence (Ralph-style Continuation)

Correction chains can span multiple Claude Code response boundaries. To prevent losing progress when a session hits context limits or crashes mid-correction:

**State tracking:** Before each correction attempt, write the current correction state to `.axiom/state/{run-id}/correction-loop.json`:

```json
{
  "active": true,
  "unit_id": "{unit-id}",
  "failure_type": "{SYNTAX|LOGIC|ARCH|AMBIGUOUS}",
  "stage": 4,
  "attempt": 2,
  "max_attempts": 2,
  "accumulated_learnings": [
    "Attempt 1: Sonnet self-correct changed return type but missed status field mapping",
    "Attempt 2: Opus diagnosed missing DTO layer, Sonnet added mapping but type mismatch remains"
  ],
  "failure_history": [
    {"attempt": 1, "approach": "self-correct", "result": "still fails", "signature": "WebhookResponse.status undefined"},
    {"attempt": 2, "approach": "opus-diagnosed", "result": "partial fix", "signature": "type mismatch on status field"}
  ]
}
```

**On session resume:** If `.axiom/state/{run-id}/correction-loop.json` exists when the pipeline resumes (via `--resume`), read it and continue from the last attempt. The accumulated learnings from prior attempts are injected into the next correction prompt.

**On correction success:** Delete `correction-loop.json` and proceed to the next gate check.

**On budget exhaustion:** `correction-loop.json` is preserved alongside `escalation.json` for debugging. The accumulated learnings help the human understand what was tried.

This persistence pattern is inspired by OMC's ralph loop but scoped to correction chains only -- axiom's main pipeline stages do not need hook-based continuation since each stage is designed to complete within a single response boundary.

### Failure Classifier (Haiku)

Takes raw failure output (test failure, lint error, contract gate failure, review finding) and classifies it:

| Type | Description | Examples |
|---|---|---|
| `SYNTAX` | Lint, formatting, missing imports, type annotations | `TS2304: Cannot find name`, `E302 expected 2 blank lines`, missing import statement |
| `LOGIC` | Incorrect behavior, broken contract, wrong return shape | Test assertion failure, wrong output type, missing side effect |
| `ARCH` | Blast radius violation, wrong abstraction, cross-unit dependency | Modified restricted file, introduced circular dependency, wrong module boundary |
| `AMBIGUOUS` | Failure does not map to the contract (contract may be wrong) | Test expects behavior not in contract, error in generated test itself |

### Correction Chains

**SYNTAX chain:**
```
Step 1: Sonnet self-corrects with failure output injected
  TaskCreate(
    subagent_type="general-purpose",
    model="sonnet",
    context={
      "contract": {original contract},
      "failure_type": "SYNTAX",
      "failure_summary": "{lint/type error message}",
      "previous_attempts": 0,
      "correction_guidance": "Fix the syntax issue. Do not change logic or signatures.",
      "worktree_path": "{worktree_path}",
      "files_to_fix": ["{affected files}"]
    }
  )

Step 2 (if still fails): Haiku re-classifies (may have been misclassified)
  - If reclassified as LOGIC -> enter LOGIC chain
  - If still SYNTAX -> human escalation
```

**LOGIC chain:**
```
Step 1: Sonnet self-corrects with contract + failure
  TaskCreate(
    subagent_type="general-purpose",
    model="sonnet",
    context={
      "contract": {original contract},
      "failure_type": "LOGIC",
      "failure_summary": "{test failure or contract gate violation}",
      "previous_attempts": 0,
      "correction_guidance": "Implementation does not match contract. Fix to match declared signatures, outputs, and side effects.",
      "worktree_path": "{worktree_path}",
      "files_to_fix": ["{affected files}"]
    }
  )

Step 2 (if still fails): Opus diagnoses root cause, rewrites correction prompt
  Opus reads: contract + implementation + failure + Sonnet's first attempt
  Opus produces: specific diagnosis and rewritten correction guidance

Step 3: Sonnet retries with Opus diagnosis
  TaskCreate(
    subagent_type="general-purpose",
    model="sonnet",
    context={
      "contract": {original contract},
      "failure_type": "LOGIC",
      "failure_summary": "{failure details}",
      "previous_attempts": 1,
      "correction_guidance": "{Opus diagnosis: e.g., 'Implementation returns raw DB row, contract expects transformed DTO. Apply mapping in handleWebhook before return.'}",
      "worktree_path": "{worktree_path}",
      "files_to_fix": ["{affected files}"]
    }
  )

Step 4 (if still fails): Human escalation with full correction history
```

**ARCH chain:**
```
Step 1: Opus re-evaluates affected contracts
  Opus reads the failure, the implementation, and the contract
  Opus rewrites contracts for impacted units (narrower blast radius, different abstraction)

Step 2: Sonnet agents for those units re-implement against new contracts
  New sub-branches: feature/{run-id}/unit-{unit-id}-v2

Step 3 (if still fails): RE-PLAN path in Stage 5
```

**AMBIGUOUS chain:**
```
Step 1: Opus reads original contract + failure + implementation
  Opus decides: is the contract wrong, or is the implementation wrong?

  If contract wrong:
    Opus rewrites the contract
    Sonnet retries against new contract

  If implementation wrong:
    Reclassify as LOGIC
    Enter LOGIC chain
```

### Correction Budget

**Per-unit maximums:**

| Type | Per-unit max |
|---|---|
| SYNTAX | 2 |
| LOGIC | 2 |
| ARCH | 1 |
| AMBIGUOUS | 1 |

**Global ceiling:** `3 x number_of_units` total correction attempts across all units and types.

Track budgets in `.axiom/state/{run-id}/corrections.json`:
```json
{
  "units": {
    "unit-webhook-handler": {
      "SYNTAX":    { "attempts": 1, "max": 2, "history": ["lint error: unexpected token"] },
      "LOGIC":     { "attempts": 0, "max": 2, "history": [] },
      "ARCH":      { "attempts": 0, "max": 1, "history": [] },
      "AMBIGUOUS": { "attempts": 0, "max": 1, "history": [] }
    }
  },
  "global_total": 1,
  "global_ceiling": 6
}
```

### Budget Exhaustion

When a per-unit budget or the global ceiling is exhausted, produce a structured escalation report:

```json
{
  "escalation": true,
  "run_id": "ax-a3f2c1d9",
  "unit_id": "unit-webhook-handler",
  "stage": 4,
  "failure_type": "LOGIC",
  "attempts_made": 2,
  "correction_history": [
    {
      "attempt": 1,
      "failure_summary": "handleWebhook returns raw DB row instead of WebhookResponse",
      "correction": "Sonnet self-correct",
      "result": "Still returns wrong shape"
    },
    {
      "attempt": 2,
      "failure_summary": "handleWebhook returns raw DB row instead of WebhookResponse",
      "correction": "Opus diagnosed: missing DTO mapping layer",
      "result": "DTO mapping added but type mismatch on status field"
    }
  ],
  "branch_preserved": "feature/ax-a3f2c1d9-stripe-webhook-handler",
  "recommendation": "Manual review of src/payments/webhook.ts:42 - the WebhookResponse type definition may need updating to match the actual DB schema"
}
```

Write to run state:
```
Write(".axiom/state/{run-id}/escalation.json", escalationJson)
```

Pipeline halts. Branch is preserved for manual inspection. Pool slot remains claimed (manual release required after resolution).

> "Correction budget exhausted for unit {unit-id} ({failure_type}). {attempts_made} attempts made. Branch preserved at feature/ax-{run-id}-{slug}. See .axiom/state/{run-id}/escalation.json for full history."

### Project Memory Updates (on correction resolution)

When a correction attempt succeeds (the fixed code passes validation), record the pattern in project memory for future runs:

```
Read(".axiom/project-memory.json")
// Append to correction_history:
{
  "failure_type": "{SYNTAX|LOGIC|ARCH|AMBIGUOUS}",
  "pattern": "{short description of what went wrong}",
  "resolution": "{what fixed it}",
  "effectiveness": "resolved_attempt_{N}",
  "run_id": "{run-id}",
  "timestamp": "<ISO timestamp>"
}
Write(".axiom/project-memory.json", updatedMemory)
```

Similarly, when Stage 5 review completes (any verdict), record reviewer findings:

```
// Append to reviewer_notes:
{
  "concern": "{finding from any lens}",
  "resolution": "{how it was resolved, or 'N/A' for APPROVE}",
  "run_id": "{run-id}",
  "timestamp": "<ISO timestamp>"
}
```

Keep project memory concise: cap at 50 entries per category. When a category exceeds 50, remove the oldest entries. Patterns that appear frequently (3+ times) should be consolidated into a single entry with a `frequency` count.

### Correction Context (injected into every retry)

Every correction attempt receives structured context, not raw error output. **Additionally, include relevant entries from project memory** -- if the current failure type has been seen before, include the prior resolution as guidance:

```json
{
  "contract": {
    "unit_id": "unit-webhook-handler",
    "function_signatures": ["handleWebhook(req: WebhookRequest): Promise<WebhookResponse>"],
    "outputs": { "response": "WebhookResponse" }
  },
  "failure_type": "LOGIC",
  "failure_summary": "return shape missing status field - expected WebhookResponse with status, got object without it",
  "previous_attempts": 1,
  "correction_guidance": "Opus diagnosis: implementation returns raw DB row, contract expects transformed DTO. Apply mapping in handleWebhook before return."
}
```

</Steps>

<Pool_Management>

### pool.json Structure

```json
{
  "slots": [
    {
      "id": "feature-1",
      "status": "claimed",
      "run_id": "ax-a3f2c1d9",
      "branch": "feature/ax-a3f2c1d9-stripe-webhook-handler",
      "claimed_at": "2026-03-13T10:00:00Z",
      "last_heartbeat": "2026-03-13T10:42:00Z"
    },
    {
      "id": "feature-2",
      "status": "available",
      "run_id": null,
      "branch": null,
      "claimed_at": null,
      "last_heartbeat": null
    },
    {
      "id": "feature-3",
      "status": "available",
      "run_id": null,
      "branch": null,
      "claimed_at": null,
      "last_heartbeat": null
    }
  ],
  "default_pool_size": 3
}
```

### Atomic Claim Protocol

Race conditions can occur when two `/axiom` invocations run simultaneously. The atomic claim protocol prevents double-claiming:

```
Step 1: Read pool.json
Step 2: Find first available slot
Step 3: Write updated pool (with slot claimed) to temp file:
          .axiom/worktrees/pool.{pid}.tmp
        where {pid} is the current process ID
Step 4: Atomic rename: mv pool.{pid}.tmp pool.json
Step 5: Re-read pool.json to verify OUR run_id is in the claimed slot
         (if another process won the race, our claim was overwritten)
Step 6: If verification fails, retry from Step 1
```

The rename operation is atomic on POSIX filesystems -- either it fully replaces the file or it does not. This prevents partial writes.

### Heartbeat Protocol

Active runs update `last_heartbeat` every 5 minutes during all stages that hold a slot (Stages 1-6):

```
Read(".axiom/worktrees/pool.json")
-- Update claimed slot's last_heartbeat to current ISO timestamp
Write via atomic temp+rename
```

**Stale detection:** A slot is stale if:
- `status` is `"claimed"`
- `last_heartbeat` is older than 10 minutes (2x heartbeat interval)

Stale slots are auto-released with a warning when another run needs a slot (Check 7 in Stage 1).

### Queue Behavior

When all slots are claimed and no stale slots exist:

```
Step 1: Log "All pool slots claimed. Queuing..."
Step 2: Wait 5 seconds: Bash("sleep 5")
Step 3: Re-read pool.json
Step 4: Check for stale slots (release if found)
Step 5: Check for available slots (claim if found)
Step 6: If still no slot, repeat from Step 2
```

No hard timeout on queuing. The pipeline waits indefinitely for a slot. The user can create `.axiom/CANCEL` to exit the queue.

</Pool_Management>

<Checkpoint_Gate>

## Stage Snapshots

At every stage boundary (regardless of checkpoint_mode), create a git tag and state snapshot for rollback:

```
Bash("cd {worktree_path} && git tag axiom/{run-id}/stage-{N}-complete 2>/dev/null || true")
Bash("cp -r .axiom/state/{run-id} .axiom/state/{run-id}-snapshots/stage-{N} 2>/dev/null || true")
```

This enables `--rollback-to-stage N` to restore state and re-run from any stage boundary.

### Rollback Protocol (`--rollback-to-stage N`)

When invoked with `--rollback-to-stage {N}`:

1. Read `run-state.json` to determine the current `run_id`
2. Verify the snapshot exists: `.axiom/state/{run-id}-snapshots/stage-{N}/`
3. Restore state:
   ```
   Bash("rm -rf .axiom/state/{run-id}")
   Bash("cp -r .axiom/state/{run-id}-snapshots/stage-{N} .axiom/state/{run-id}")
   ```
4. Reset the git worktree to the tagged commit:
   ```
   Bash("cd {worktree_path} && git reset --hard axiom/{run-id}/stage-{N}-complete")
   ```
5. Update `run-state.json` to point to stage N+1
6. Resume the pipeline from stage N+1

**Use cases:**
- Stage 3 went wrong: `--rollback-to-stage 2` restores contracts and re-runs implementation
- Stage 5 review rejected: `--rollback-to-stage 2` to try a different decomposition
- Combined with `--fork`: fork at stage 2, try different contracts on the fork

**Snapshot cleanup:** Snapshots are cleaned up at Stage 6 completion (successful pipeline). On cancellation, snapshots are preserved for debugging.

---

## Checkpoint Gate (optional — `config.json.checkpoint_mode`)

When `checkpoint_mode` is `true`, the pipeline pauses at each stage boundary. The gate fires **after** the cancel sentinel check, **after** the stage snapshot, and **before** the run-state update for the incoming stage. It presents a summary of the just-completed stage and asks the user whether to proceed.

### Checkpoint Summaries

**Stage 0 → Stage 1 (Design complete)**

Present via `AskUserQuestion`:
```
Design complete.

Feature:             {feature_slug}
Ambiguity:           {ambiguity_score * 100}%
Chosen approach:     {chosen_approach}
Goals:               {goals count}
Acceptance criteria: {criteria count}
Scope:               {scope directories}

Proceed to environment check (Stage 1)?
```
Options: `["Proceed to Stage 1: Environment Check", "Pause — resume later", "Cancel pipeline"]`

---

**Stage 1 → Stage 2 (Environment ready)**

Present via `AskUserQuestion`:
```
Environment ready.

Branch:         feature/ax-{run-id}-{slug}
Worktree slot:  {slot-id}
Checks passed:  7/7
{Any warnings, or "No warnings"}

Proceed to planning (Stage 2)?
```
Options: `["Proceed to Stage 2: Planning", "Pause — resume later", "Cancel pipeline"]`

---

**Stage 2 → Stage 3 (Planning complete)**

Present via `AskUserQuestion`:
```
Planning complete.

Units decomposed:              {unit count}
Contracts authored + approved: {unit count}
Parallelism:                   {parallelism}
Merge order:                   {merge_order list}

Proceed to implementation (Stage 3)?
```
Options: `["Proceed to Stage 3: Implementation", "Pause — resume later", "Cancel pipeline"]`

---

**Stage 3 → Stage 4 (Implementation complete)**

Present via `AskUserQuestion`:
```
Implementation complete.

Units merged:      {unit count}
Corrections used:  {global_total}/{global_ceiling}

Proceed to validation (Stage 4)?
```
Options: `["Proceed to Stage 4: Validation", "Pause — resume later", "Cancel pipeline"]`

---

**Stage 4 → Stage 5 (Validation passed)**

Present via `AskUserQuestion`:
```
Validation passed.

Tests:               {passed}/{total} passing
Type check:          {pass | N errors}
Lint:                {pass | N warnings, N errors}
Acceptance criteria: {N}/{total} mapped to passing tests

Proceed to security and quality review (Stage 5)?
```
Options: `["Proceed to Stage 5: Review", "Pause — resume later", "Cancel pipeline"]`

---

**Stage 5 → Stage 6 (Review verdict)**

Present via `AskUserQuestion`:
```
Review complete.

Verdict:             APPROVE
Security:            clean
Code quality:        clean
Acceptance criteria: all met

Proceed to commit / PR creation (Stage 6)?
```
Options: `["Proceed to Stage 6: Commit", "Pause — resume later", "Cancel pipeline"]`

> Note: Stage 6 checkpoint only fires on `APPROVE`. `FIX_MINOR` and `RE-PLAN` loop back through Stages 3–5 and will re-trigger their own checkpoints; `REJECT` terminates the pipeline directly without a checkpoint.

---

### Checkpoint Responses

**"Proceed to Stage N"** — Continue normally. The run-state update executes immediately after.

**"Pause — resume later"** — Pipeline halts gracefully. `run-state.json` retains the current `stage` value (the stage about to begin), so `/axiom --resume {run-id}` re-enters at the correct point. The worktree slot remains claimed; heartbeat stops. The slot becomes stale after 10 minutes and may be auto-released if another run needs it.

**"Cancel pipeline"** — Enters the same cancellation flow as the `.axiom/CANCEL` sentinel: release worktree slot, archive branch, clear run-state, write partial run log to `.axiom/logs/{run-id}.json`.

</Checkpoint_Gate>

<Tool_Usage>
- `Write(".axiom/state/run-state.json", ...)` / `Read(".axiom/state/run-state.json")` / `Bash("rm -f .axiom/state/run-state.json")` -- self-contained run state for resume and cancellation
- `TaskCreate(subagent_type="general-purpose", model="sonnet", ...)` -- spawn parallel Sonnet agents in Stage 3
- `SendMessage(task_id, ...)` -- communicate with spawned agents if needed
- `TaskGet(task_id)` / `TaskList()` -- monitor agent completion in Stage 3
- `Agent(subagent_type="general-purpose", model="haiku", ...)` -- brownfield/greenfield detection and codebase mapping in Stage 0 Phase A
- `AskUserQuestion` -- Stage 0 Phase B approach selection and config questions
- `Bash(...)` -- git commands (worktree, branch, merge, status), package manager, gh CLI, file operations
- `Read(...)` -- read design.json, feature-plan.json, contracts, pool.json, config.json, implemented files
- `Write(...)` -- write design.json, feature-plan.json, contracts, pool.json, config.json, run logs
- `Edit(...)` -- modify config.json, pool.json, resolve merge conflicts
- `Glob(...)` -- map codebase files within scope directories
- `Grep(...)` -- search codebase for existing implementations (duplication scan), verify function signatures (contract gate)
</Tool_Usage>

<Failure_Modes>

| Scenario | Behavior |
|---|---|
| Stage 0 interrupted | Resume from run-state.json if it exists. `Read(".axiom/state/run-state.json")` returns stage and run_id. Re-read `.axiom/state/{run-id}/design.json` if Phase A completed. Resume Phase B if design.json exists but no chosen_approach. |
| Stage 3 agent crash | Heartbeat expires after 10 minutes with no update. Next `/axiom` invocation or stale check releases the slot with a warning. Branch is archived, not deleted. Run state preserved for debugging. |
| Stage 6 merge fail (direct mode) | Target branch left in pre-merge state. Run logs record the failure. Manual resolution required -- no auto-rollback of a partial merge. Pool slot released. |
| Budget exhausted | Structured escalation report written to `.axiom/state/{run-id}/escalation.json`. Branch preserved for manual inspection. Pool slot remains claimed. Pipeline halts with human-readable summary. |
| Pool full (all slots claimed) | Check stale slots first (heartbeat > 10 min). If stale found, release and claim. If no stale, queue: wait 5 seconds, retry. Repeat until slot available. User can `/cancel` to exit queue. |
| Cancel during any stage (`.axiom/CANCEL` sentinel) | Release worktree slot (set status to available). Archive feature branch. Clear run state (`rm -f .axiom/state/run-state.json`). Write partial run log to `.axiom/logs/{run-id}.json` with `stages_completed` reflecting progress. Remove sentinel (`rm -f .axiom/CANCEL`). |
| `gh` CLI not authenticated | Stage 1 branch protection check falls back gracefully (warns, uses config.json value). Stage 6 PR creation fails with clear error pointing to `gh auth login`. |
| Critic pass fails 3 times | Pipeline halts at Stage 2. Contracts are fundamentally flawed. Human review of design.json and contracts required. |
| RE-PLAN issued twice for same units | Second RE-PLAN exhausts the ARCH correction budget for those units. Escalation report produced. |
| Worktree creation fails | Likely disk space or git state issue. Clear error with `git worktree list` output for debugging. Pool slot released. |

</Failure_Modes>

<Examples>

<Good>
Greenfield invocation:
```
User: /axiom "add REST API for user preferences with CRUD operations"

Stage 0: Phase A clarity loop runs 6 rounds, ambiguity drops to 16%
         Opus proposes: (1) Express + Prisma, (2) Fastify + Drizzle, (3) Hono + raw SQL
         User selects Approach 1
         design.json written with 3 goals, 2 constraints, 4 acceptance criteria

Stage 1: All 7 checks pass, pool slot feature-1 claimed, worktree created

Stage 2: Opus creates 3 units: unit-schema, unit-handlers, unit-routes
         Critic pass validates coverage of all 4 acceptance criteria
         feature-plan.json written with merge_order respecting dependencies

Stage 3: 2 Sonnet agents run in parallel (unit-schema + unit-handlers)
         unit-routes waits for unit-handlers (dependency)
         All contract gates pass, merge protocol completes cleanly

Stage 4: npm test passes, tsc --noEmit clean, eslint clean
         All acceptance criteria mapped to test results

Stage 5: Opus APPROVE across all three lenses

Stage 6: PR created, slot released, state archived
```
Why good: Full pipeline with no corrections needed. Clean pass through all gates.
</Good>

<Good>
Correction chain activation:
```
Stage 4 validation fails: test_preferences.ts::test_update assertion error
  Haiku classifies: LOGIC (return shape wrong)
  Budget check: LOGIC 0/2 for unit-handlers, global 0/6

  Correction attempt 1: Sonnet self-corrects
    Still fails: return shape still wrong

  Correction attempt 2: Opus diagnoses
    "Implementation updates DB but returns stale object. Must re-query after UPDATE."
    Sonnet retries with Opus diagnosis
    Test passes

  Stage 4 re-run: all pass
  Stage 5: Opus APPROVE
```
Why good: Correction chain used minimum intervention. Budget tracked correctly. Opus diagnosis was specific and actionable.
</Good>

<Good>
Concurrent features:
```
Session A: /axiom "add user preferences API"
  Claims feature-1 slot
  Running Stage 3...

Session B: /axiom "add notification service"
  Check 5 (conflict scan): no scope overlap with Session A
  Claims feature-2 slot
  Running Stage 2...

Both complete independently. No worktree collision.
```
Why good: Pool isolation works. Scope overlap checked but no conflict.
</Good>

<Bad>
Proceeding with high ambiguity:
```
Stage 0: Phase A clarity loop runs 3 rounds, ambiguity at 45%
Pipeline proceeds to Stage 1 anyway
```
Why bad: Hard gate at 20% ambiguity was bypassed. This will cause contract failures downstream because the goals and acceptance criteria are unclear.
</Bad>

<Bad>
Ignoring contract gate:
```
Stage 3: Agent modifies src/billing/schema.ts despite restricted_from
Pipeline proceeds to Stage 4 without catching the violation
```
Why bad: Contract gate must catch restricted file violations. This is a blast radius breach that will cascade through later stages.
</Bad>

<Bad>
Unlimited correction retries:
```
Stage 4: LOGIC failure on unit-handlers
  Sonnet retries 5 times with no Opus diagnosis
  Still failing after 5 attempts
```
Why bad: LOGIC budget is 2 per unit. After attempt 1, Opus should diagnose. After attempt 2, budget is exhausted and escalation report is produced. Never retry blindly.
</Bad>

</Examples>

<Escalation_And_Stop_Conditions>
- **Ambiguity > 20% after Stage 0 Phase A:** Do not proceed. Continue the clarity loop or ask user for more detail.
- **Stage 1 environment check fails (error, not warning):** Stop immediately with clear error message.
- **Critic pass fails 3 times:** Stop at Stage 2. Contracts are fundamentally flawed.
- **Per-unit correction budget exhausted:** Produce escalation report. Halt pipeline for that unit.
- **Global correction ceiling reached (3 x N units):** Produce escalation report. Halt entire pipeline.
- **Stage 5 REJECT verdict:** Hard stop. Archive branch. Write rejection rationale.
- **User says "stop", "cancel", "abort" or creates `.axiom/CANCEL`:** Release slot, archive branch, clear state.
- **Stage 6 merge conflict in direct mode:** Log failure, leave target branch clean, require manual resolution.
</Escalation_And_Stop_Conditions>

<Final_Checklist>
- [ ] Run ID generated and state directory created
- [ ] Run state written to .axiom/state/run-state.json at Stage 0 start
- [ ] Namespace `.axiom/` bootstrapped (idempotent)
- [ ] `.gitignore` updated with `.axiom/worktrees/` and `.axiom/state/`
- [ ] Stage 0: Phase A clarity loop completed with ambiguity <= 20%
- [ ] Stage 0: design.json written with all required fields
- [ ] Stage 0: User selected architectural approach via AskUserQuestion
- [ ] Stage 1: All 7 environment checks passed
- [ ] Stage 1: Pool slot claimed atomically
- [ ] Stage 1: Git worktree created in claimed slot
- [ ] Stage 2: feature-plan.json written with valid dependency graph
- [ ] Stage 2: All contracts written and passed Critic review
- [ ] Stage 2: Restricted files enforced in all contracts
- [ ] Stage 3: Sonnet agents spawned per parallelism setting
- [ ] Stage 3: All agents passed inline contract gate
- [ ] Stage 3: Merge protocol completed in dependency order
- [ ] Stage 3: Heartbeat updated during execution
- [ ] Stage 4: Dependencies installed in worktree
- [ ] Stage 4: Tests, type check, and lint all pass
- [ ] Stage 4: Each acceptance criterion mapped to evidence
- [ ] Stage 5: Opus APPROVE verdict across all three lenses
- [ ] Stage 6: PR created or direct merge completed
- [ ] Stage 6: Pool slot released
- [ ] Stage 6: Run state archived to `.axiom/logs/{run-id}.json`
- [ ] Run state cleared (rm .axiom/state/run-state.json) at Stage 6 completion
- [ ] No worktree collision with other active runs
- [ ] Correction budgets respected (per-unit and global ceiling)
</Final_Checklist>

<Advanced>

## Configuration

`.axiom/config.json` -- set during first Stage 0 run, persisted per project:

```json
{
  "delivery_mode": "pr",
  "target_branch": "main",
  "pool_size": 3,
  "auto_merge_on_ci_pass": false,
  "test_command": null,
  "package_manager": null,
  "checkpoint_mode": false,
  "post_impl_cleanup": false
}
```

`test_command` and `package_manager` are auto-detected if null. Set explicitly to override auto-detection (e.g., `"test_command": "npm run test:integration"` for non-standard test scripts).

## Resume

If interrupted at any stage, re-invoke `/axiom` (no arguments needed). The skill reads `.axiom/state/run-state.json` and resumes from the last completed stage:

| Interrupted At | Resume Behavior |
|---|---|
| Stage 0 Phase A | `interview-state.json` exists in `.axiom/state/{run-id}/`. Re-invoke `/axiom` to continue from the last completed round. |
| Stage 0 Phase B | design.json exists but no chosen_approach. Re-present approach selection. |
| Stage 1 | Re-run all 7 checks (idempotent). |
| Stage 2 | If feature-plan.json exists, check for contracts. Resume Critic pass if contracts exist. |
| Stage 3 | Check which units completed (sub-branches exist with commits). Re-spawn only incomplete units. |
| Stage 4 | Re-run full validation suite (idempotent). |
| Stage 5 | Re-run full review (idempotent). |
| Stage 6 | Check if PR exists or merge completed. Resume cleanup if delivery done. |

## Model Routing Summary

| Stage | Model | Rationale |
|---|---|---|
| 0 - Design Intelligence | Opus | Architecture decisions, approach design, ambiguity evaluation |
| 1 - Environment Check | Haiku | Mechanical checks, no creative reasoning needed |
| 2 - Planning | Opus | Contract design, dependency analysis, blast radius decisions |
| 3 - Implementation | Sonnet | Code generation per contract, parallel execution |
| 3 - Merge Protocol | Sonnet | Conflict resolution using contracts as ground truth |
| 4 - Validation | Haiku | Run commands, collect results, map criteria |
| 4 - Test Generation | Sonnet | Generate baseline tests when none exist |
| 5 - Review | Opus | Security, quality, and acceptance review with authorship context |
| 6 - Commit | Haiku | PR creation, merge, cleanup -- mechanical operations |
| Correction: Classify | Haiku | Failure classification |
| Correction: Self-correct | Sonnet | Code fixes per guidance |
| Correction: Diagnose | Opus | Root cause analysis for LOGIC and ARCH failures |

## State Management

Axiom manages its own state under `.axiom/state/run-state.json`. No external dependencies.

**Schema:**
```json
{
  "active": true,
  "stage": 0,
  "run_id": "ax-a3f2c1d9",
  "phase": "A",
  "feature_slug": "stripe-webhook-handler",
  "started_at": "2026-03-13T10:00:00Z"
}
```

**Lifecycle:**
- Written at Stage 0 start
- Updated on every stage transition (stage number incremented)
- Cleared (file deleted) at Stage 6 completion or on cancellation

**Cancellation sentinel:** Create `.axiom/CANCEL` to request cancellation. The pipeline checks for this file at the start of each stage and enters the cancellation flow if found.

**Resume:** On `/axiom` invocation with no arguments, if `run-state.json` exists, read it to determine `run_id` and `stage`, then resume from the appropriate stage.

**Scope clarification:** `.axiom/state/run-state.json` stores the active/phase signal needed for resume and cancellation.

## Ticket-Driven Mode

`/axiom --ticket GH-142` fetches the issue and seeds brainstorming with ticket context:

```
Bash("gh issue view 142 --json title,body,labels,assignees")
```

The ticket data is presented to the brainstorming pre-stage as seed context. Brainstorming validates the ticket's requirements, identifies gaps, and produces a full spec through its collaborative design flow (clarifying questions, approaches, spec doc, review loop, user gate).

Set `"source": "github"` and `"ticket_id": "GH-142"`.

After brainstorming completes, Stage 0 runs in spec-seeded mode to score clarity, ask up to 3 targeted refinement questions, and extract `design.json`. Opus still runs the Challenge-the-Brief gate in Stage 2 to validate requirements are sufficient.

If the ticket lacks acceptance criteria, brainstorming will surface this gap during its clarifying questions phase.

## Worktree Lifecycle

```
Creation:   git worktree add .axiom/worktrees/{slot-id} -b feature/ax-{run-id}-{slug}
Usage:      All Stage 3 agents work inside this directory
Cleanup:    git worktree remove .axiom/worktrees/{slot-id} --force
```

The worktree is a full git working directory with its own HEAD, index, and working tree. Changes in the worktree do not affect the main working directory. This enables concurrent feature development without session collision.

## Correction Budget Tracking

Track correction attempts per-unit and globally in run state at `.axiom/state/{run-id}/corrections.json`:

```json
{
  "units": {
    "unit-webhook-handler": {
      "SYNTAX": { "attempts": 0, "max": 2, "history": [] },
      "LOGIC": { "attempts": 1, "max": 2, "history": [
        {
          "attempt": 1,
          "stage": 4,
          "failure_summary": "handleWebhook returns raw DB row",
          "correction": "Sonnet self-correct",
          "result": "Still returns wrong shape",
          "timestamp": "2026-03-13T10:30:00Z"
        }
      ]},
      "ARCH": { "attempts": 0, "max": 1, "history": [] },
      "AMBIGUOUS": { "attempts": 0, "max": 1, "history": [] }
    }
  },
  "global_total": 1,
  "global_ceiling": 6
}
```

Before each correction attempt:
1. Check per-unit budget for the failure type
2. Check global ceiling
3. If either exhausted, produce escalation report instead of retrying

## Pipeline Cancellation

Create `.axiom/CANCEL` to cancel the active run (e.g. `touch .axiom/CANCEL`). The pipeline checks for this sentinel at the start of each stage (1 through 6). When detected:

```
Step 1: Read .axiom/state/run-state.json to get run_id and current stage
Step 2: Remove agent sub-worktrees for current stage (if Stage 3):
          git worktree list --porcelain | grep '.axiom/worktrees/{slot-id}/agents' | awk '/worktree/{print $2}' | xargs -r -I{} git worktree remove {} --force
Step 3: Remove feature worktree:
          git worktree remove .axiom/worktrees/{slot-id} --force
Step 4: Delete sub-branches and feature branch:
          git branch --list 'feature/{run-id}/*' | xargs -r git branch -D
          git branch -D feature/ax-{run-id}-{slug} 2>/dev/null || true
Step 5: Release pool slot (set status back to "available" in pool.json)
Step 6: Write partial run log to .axiom/logs/{run-id}.json
Step 6b: Record timing and print summary:
          Bash("node ~/.claude/hud/axiom-timing.mjs --cancel || true")
          Bash("node ~/.claude/hud/axiom-summary.mjs --run-id {run-id} || true")
Step 7: Clear run state:
          Bash("rm -f .axiom/state/run-state.json")
Step 8: Remove sentinel:
          Bash("rm -f .axiom/CANCEL")
```

</Advanced>

Task: {{ARGUMENTS}}
