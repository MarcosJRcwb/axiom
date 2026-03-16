# Axiom

**A Claude Code skill that turns a feature request into reviewed, validated, committed code through a first-principles workflow.**

![Axiom](docs/banner.png)

One command. Seven stages. A pull request built from constraints.

You state the premise. Opus derives the plan and reviews the result. Sonnet agents implement in parallel against Opus-authored contracts. Haiku verifies. The pipeline classifies failures, retries with budgets, and only escalates when it genuinely needs help.

```bash
/axiom "add stripe webhook handler"
```

<details>
<summary>See the full pipeline in action</summary>

![Demo](docs/demo.gif)

</details>

---

## Start in 60 Seconds

**Prerequisites:** [Claude Code](https://claude.ai/code) installed, `git`, and [`gh` CLI](https://cli.github.com/) authenticated.

```bash
# Install the skill
mkdir -p ~/.claude/skills/axiom
cp SKILL.md ~/.claude/skills/axiom/SKILL.md

# Or clone and symlink (edits stay in sync)
git clone https://github.com/Guipetris/the-shaman-pipe.git
ln -s "$(pwd)/the-shaman-pipe/SKILL.md" ~/.claude/skills/axiom/SKILL.md
```

Then in any project:

```bash
/axiom "add user authentication with JWT"
```

**What happens next:**

1. Brainstorming explores your idea — asks clarifying questions, proposes approaches, writes a design spec
2. Opus scores the spec for clarity gaps and asks targeted refinement questions
3. Haiku inspects the repo state (clean tree, branch protection, conflicts)
4. Opus decomposes the feature into units with per-unit contracts
5. Parallel Sonnet agents implement each unit in isolated git worktrees
6. Haiku verifies tests, lint, and acceptance criteria
7. Opus tests for contradictions — security, blast radius, design drift
8. Haiku commits and opens a PR

You interact during the design phase. Everything after that is autonomous.

---

## What It Does

Axiom is a single Claude Code skill (`SKILL.md`) that orchestrates an end-to-end feature pipeline. It replaces the manual workflow of: brainstorm → plan → implement → test → review → commit — with a gated, self-correcting autonomous process governed by constraints and contracts.

### The Stages

| Stage | What happens | Model |
|-------|-------------|-------|
| **Pre-stage** | **Establish the Premise.** Explore context, clarify requirements, propose approaches, write & review a design spec | Opus |
| **Stage 0** | **Refine the Premise.** Score spec clarity, ask targeted gap-fill questions, extract structured design | Opus |
| **Stage 1** | **Inspect the System.** Check git state, branch protection, detect conflicts, claim worktree | Haiku |
| **Stage 2** | **Derive the Axioms.** Decompose into units, author per-unit contracts with acceptance criteria | Opus |
| **Stage 3** | **Execute the Inference.** Parallel agents, each implementing against one contract in an isolated worktree | Sonnet x N |
| **Stage 4** | **Verify the Proof.** Run tests, type checks, lint, verify acceptance criteria | Haiku |
| **Stage 5** | **Test for Contradictions.** Security audit, blast radius analysis, design conformance check | Opus |
| **Stage 6** | **Commit the Result.** Conventional commit message, open PR (or direct merge) | Haiku |

Each stage must pass its gate before the next begins. Failures enter a correction chain that classifies the problem before retrying.

### Invocation Modes

```bash
# Describe what you want — full brainstorming + pipeline
/axiom "add stripe webhook handler"

# From a GitHub issue — ticket context seeds brainstorming
/axiom --ticket GH-142

# From an existing design spec — validates and refines before pipeline
/axiom --spec docs/specs/2026-03-15-webhooks-design.md

# Resume an interrupted run
/axiom --resume ax-a3f2c1d9
```

---

## Use This When

- You want a complete feature implemented end-to-end from a brief description
- The feature touches multiple files and needs coordinated design
- You want Opus reviewing every architectural decision, not just the final PR
- You want contract-enforced implementation — agents can't deviate from the plan
- You want parallel development with git worktree isolation
- You have a GitHub issue and want it turned into a PR automatically

## Don't Use This When

- You need a quick single-file fix — just ask Claude directly
- You want to explore options without committing to implementation — use `/brainstorming` alone
- You only want a plan without execution — ask for a plan
- The task is fully specified and trivial — direct implementation is faster
- Your project has no git repository and you don't want one

---

## Why This Exists

Most AI coding workflows are either too simple (one-shot generation with no review) or require manual orchestration across multiple sessions.

Axiom solves this by applying three constraints:

**Separation of concerns.** Opus derives the plan and reviews the result. Sonnet implements. The model that designed the architecture is not the same one reviewing its own implementation.

**Contract enforcement.** Each implementation unit gets an Opus-authored contract specifying inputs, outputs, dependencies, and acceptance criteria. Agents implement against these contracts — not a vague description. Violations are caught at verification.

**Classified self-correction.** Failures are typed (`SYNTAX`, `LOGIC`, `ARCH`, `AMBIGUOUS`) and routed to the appropriate fix strategy with per-unit budgets. The pipeline only escalates when it has exhausted its correction capacity — with a clear report of what it tried.

---

## How It Works

```
User: "add stripe webhook handler"
  │
  ▼
Brainstorming (Opus)
  │ Explore codebase, clarify requirements, propose approaches
  │ Write design spec → automated review → user approval
  │
  ▼
Stage 0 — Refine the Premise (Opus)
  │ Score spec clarity per dimension
  │ Ask up to 3 targeted gap-fill questions
  │ Extract structured design with goals, constraints, approach
  │
  ▼
Stage 1 — Inspect the System (Haiku)
  │ Git status, branch protection, conflict scan
  │ Claim a worktree slot from the pool
  │
  ▼
Stage 2 — Derive the Axioms (Opus)
  │ Decompose feature into units
  │ Author per-unit contracts with acceptance criteria
  │ Independent critic reviews contracts before implementation
  │
  ▼
Stage 3 — Execute the Inference (Sonnet × N)
  │ Each agent gets one contract, works in isolated worktree
  │ Agents are independent — coordination is via contracts
  │
  ▼
Stage 4 — Verify the Proof (Haiku)
  │ Run tests, type checks, lint
  │ Failures → classify → correct → retry (per-unit budgets)
  │
  ▼
Stage 5 — Test for Contradictions (Opus)
  │ Security analysis, blast radius check
  │ Does the implementation contradict the premise?
  │
  ▼
Stage 6 — Commit the Result (Haiku)
  │ Conventional commit, open PR to target branch
  │ Worktree cleanup, state archival
  │
  ▼
Pull request.
```

### Self-Correction

| Failure Type | Trigger | Resolution |
|---|---|---|
| `SYNTAX` | Parse/compile error | Sonnet self-corrects (max 2 retries per unit) |
| `LOGIC` | Test failure | Haiku diagnoses → Sonnet re-implements |
| `ARCH` | Contract violation | Opus revises contract → Sonnet retries |
| `AMBIGUOUS` | Unclear failure | Opus arbitrates contract vs implementation |

Per-unit budgets prevent infinite loops. When budgets exhaust, the pipeline produces a clear escalation report.

---

## State & Isolation

All state lives under `.axiom/` in your project root:

```
.axiom/
├── config.json                      # Delivery config (PR vs direct merge)
├── worktrees/
│   ├── pool.json                    # Slot pool for concurrent features
│   └── {slot}/                      # Git worktrees, one per active feature
└── state/
    └── {run-id}/
        ├── design.json              # Goals, constraints, chosen approach
        ├── interview-spec.md        # Crystallized feature spec
        ├── feature-plan.json        # Unit decomposition
        ├── contracts/{unit-id}.json # Per-unit Opus-authored contracts
        ├── corrections.json         # Retry budget tracking
        └── validation-report.json   # Stage 4 → Stage 5 handoff
```

No external tools, no MCP servers, no plugin dependencies. Only `git` and `gh` CLI.

---

## Configuration

On first run, Axiom asks three setup questions and writes answers to `.axiom/config.json`:

| Setting | Options | Default |
|---------|---------|---------|
| Delivery mode | PR to target branch, direct merge | PR |
| Target branch | Auto-detected (main/master) | main |
| Checkpoint mode | Fully autonomous, pause between stages | Autonomous |

Config is project-local. `.axiom/state/` and `.axiom/worktrees/` are added to `.gitignore` automatically.

### Checkpoints (Optional)

Enable `checkpoint_mode` to pause between stages for review:

```
Stage N completes → summary shown → you choose: proceed / pause / cancel
```

Useful for inspecting contracts before implementation, or reviewing the proof before the contradiction check.

### Cancellation

```bash
touch .axiom/CANCEL
```

The pipeline checks for this sentinel at each stage boundary, releases the worktree slot, archives the branch, and cleans up.

---

## Known Limitations

- **Context window pressure.** Large codebases can push context limits during design and review. The pipeline uses targeted exploration, but very large monorepos may need scope constraints.
- **Test infrastructure required.** Stage 4 verification is only as good as your test setup. If the project has no tests, verification gates pass trivially.
- **Single-session pipeline.** Each run lives in one Claude Code session. If the session crashes, use `--resume` to pick up from the last completed stage.
- **No CI integration.** The pipeline runs locally. It creates the PR — your CI takes over from there.

---

## Example Artifacts

Want to see what the pipeline actually produces? Check out the [example artifacts](docs/examples/) from a Stripe webhook handler run — includes `design.json`, per-unit contracts, and an explanation of what each stage outputs.

---

## Project Structure

```
axiom/
├── SKILL.md           # The skill definition — this IS the product
├── README.md          # You are here
├── LICENSE            # Apache 2.0
└── docs/
    ├── architecture.md
    ├── faq.md
    └── examples/      # Example pipeline artifacts
```

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on reporting bugs, suggesting features, and submitting improvements.

## License

Apache 2.0 — see [LICENSE](LICENSE).

---

*From premise to pull request.*

If this project helped you, consider giving it a star. It helps others find it.
