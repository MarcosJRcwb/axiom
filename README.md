# The Shaman Pipe

**A Claude Code skill that turns a feature request into reviewed, validated, committed code through a staged autonomous workflow.**

![The Shaman Pipe](docs/banner.png)

One command. Eight stages. A pull request at the end.

You describe what to build. Opus designs and reviews. Sonnet agents implement in parallel against Opus-authored contracts. Haiku validates. The pipeline self-corrects failures, classifies them by type, and only escalates to you when it genuinely needs help.

```bash
/the-shaman-pipe "add stripe webhook handler"
```

---

## Start in 60 Seconds

**Prerequisites:** [Claude Code](https://claude.ai/code) installed, `git`, and [`gh` CLI](https://cli.github.com/) authenticated.

```bash
# Install the skill
mkdir -p ~/.claude/skills/the-shaman-pipe
cp SKILL.md ~/.claude/skills/the-shaman-pipe/SKILL.md

# Or clone and symlink (edits stay in sync)
git clone https://github.com/Guipetris/the-shaman-pipe.git
ln -s "$(pwd)/the-shaman-pipe/SKILL.md" ~/.claude/skills/the-shaman-pipe/SKILL.md
```

Then in any project:

```bash
/the-shaman-pipe "add user authentication with JWT"
```

**What happens next:**

1. Brainstorming explores your idea — asks clarifying questions one at a time, proposes approaches, writes a design spec
2. Opus scores the spec for clarity gaps and asks up to 3 targeted refinement questions
3. Haiku checks your repo state (clean tree, branch protection, conflicts)
4. Opus decomposes the feature into units with per-unit contracts
5. Parallel Sonnet agents implement each unit in isolated git worktrees
6. Haiku runs tests, lints, and checks acceptance criteria
7. Opus reviews security, blast radius, and whether the code matches the design
8. Haiku commits and opens a PR

You interact during the design phase. Everything after that is autonomous.

---

## What It Does

The Shaman Pipe is a single Claude Code skill (`SKILL.md`) that orchestrates an end-to-end feature pipeline. It replaces the manual workflow of: brainstorm → plan → implement → test → review → commit — with a gated, self-correcting autonomous process.

### The Stages

| Stage | What happens | Who runs it |
|-------|-------------|-------------|
| **Pre-stage** | Brainstorm: explore context, clarify requirements, propose approaches, write & review a design spec | Opus |
| **Stage 0** | Refine: score spec clarity, ask targeted gap-fill questions, extract structured design | Opus |
| **Stage 1** | Environment: check git state, branch protection, detect conflicts | Haiku |
| **Stage 2** | Plan: decompose into units, author per-unit contracts with acceptance criteria | Opus |
| **Stage 3** | Implement: parallel agents, each working against an Opus contract in an isolated worktree | Sonnet x N |
| **Stage 4** | Validate: run tests, type checks, lint, verify acceptance criteria | Haiku |
| **Stage 5** | Review: security audit, blast radius analysis, design conformance check | Opus |
| **Stage 6** | Commit: conventional commit message, open PR (or direct merge) | Haiku |

Each stage must pass its gate before the next begins. Failures enter a correction chain that classifies the problem before retrying.

### Invocation Modes

```bash
# Describe what you want — full brainstorming + pipeline
/the-shaman-pipe "add stripe webhook handler"

# From a GitHub issue — ticket context seeds brainstorming
/the-shaman-pipe --ticket GH-142

# From an existing design spec — validates and refines before pipeline
/the-shaman-pipe --spec docs/superpowers/specs/2026-03-15-webhooks-design.md

# Resume an interrupted run
/the-shaman-pipe --resume sp-a3f2c1d9
```

---

## Use This When

- You want a complete feature implemented end-to-end from a brief description
- The feature touches multiple files and needs coordinated design
- You want Opus reviewing every architectural decision, not just the final PR
- You want contract-enforced implementation — Sonnet agents can't deviate from the design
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

Most AI coding workflows are either too simple (one-shot generation with no review) or require manual orchestration (brainstorm in one session, plan in another, implement in a third, review separately).

The Shaman Pipe solves this by:

- **Separating design from implementation.** Opus designs and reviews. Sonnet implements. They never cross roles. This mirrors how senior engineers work — the person who designs the architecture shouldn't also be the only one reviewing their own implementation.

- **Enforcing contracts.** Each implementation unit gets an Opus-authored contract specifying inputs, outputs, dependencies, and acceptance criteria. Sonnet agents implement against these contracts, not against a vague description. Contract violations are caught at the validation gate.

- **Self-correcting before escalating.** Failures are classified (`SYNTAX`, `LOGIC`, `ARCH`, `AMBIGUOUS`) and routed to the appropriate fix strategy. The pipeline only asks for your help when correction budgets are exhausted — with a clear report of what it tried and why it failed.

- **Isolating parallel work.** Each feature runs in its own git worktree. Multiple features can run simultaneously in separate terminal sessions without branch conflicts.

---

## How It Works

```
User: "add stripe webhook handler"
  │
  ▼
Brainstorming (Opus)
  │ Explore codebase, clarify requirements, propose approaches
  │ Write design spec → automated review loop → user approval
  │
  ▼
Stage 0 — Design Refinement (Opus)
  │ Score spec clarity per dimension, ask up to 3 gap-fill questions
  │ Extract structured design.json with goals, constraints, approach
  │
  ▼
Stage 1 — Environment Check (Haiku)
  │ Git status, branch protection, conflict scan
  │ Claim a worktree slot from the pool
  │
  ▼
Stage 2 — Planning & Contracts (Opus)
  │ Decompose feature into units
  │ Author per-unit JSON contracts with acceptance criteria
  │ Independent critic reviews contracts before implementation
  │
  ▼
Stage 3 — Parallel Implementation (Sonnet × N)
  │ Each agent gets one contract, works in isolated worktree
  │ Agents are unaware of each other — coordination is via contracts
  │
  ▼
Stage 4 — Validation (Haiku)
  │ Run tests, type checks, lint
  │ Failures → classify → correct → retry (per-unit budgets)
  │
  ▼
Stage 5 — Security & Quality Review (Opus)
  │ OWASP surface analysis, blast radius check
  │ Does the code match what was designed in Stage 0?
  │
  ▼
Stage 6 — Commit & PR (Haiku)
  │ Conventional commit, open PR to target branch
  │ Worktree cleanup, state archival
  │
  ▼
Pull request waiting for you.
```

### Self-Correction

| Failure Type | Trigger | Fix Strategy |
|---|---|---|
| `SYNTAX` | Parse/compile error | Sonnet self-corrects (max 2 retries per unit) |
| `LOGIC` | Test failure | Haiku diagnoses → Sonnet re-implements |
| `ARCH` | Contract violation | Opus revises contract → Sonnet retries |
| `AMBIGUOUS` | Unclear failure | Opus arbitrates contract vs implementation |

Per-unit budgets prevent infinite loops. When budgets exhaust, the pipeline surfaces a clear escalation report rather than silently degrading.

---

## State & Isolation

All state lives under `.shaman-pipe/` in your project root:

```
.shaman-pipe/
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

On first run, the pipe asks three setup questions and writes answers to `.shaman-pipe/config.json`:

| Setting | Options | Default |
|---------|---------|---------|
| Delivery mode | PR to target branch, direct merge | PR |
| Target branch | Auto-detected (main/master) | main |
| Checkpoint mode | Fully autonomous, pause between stages | Autonomous |

Config is project-local. `.shaman-pipe/state/` and `.shaman-pipe/worktrees/` are added to `.gitignore` automatically.

### Checkpoints (Optional)

Enable `checkpoint_mode` to pause between stages for review:

```
Stage N completes → summary shown → you choose: proceed / pause / cancel
```

Useful for inspecting Opus-authored contracts before implementation begins, or reviewing the validation report before the security review.

### Cancellation

```bash
touch .shaman-pipe/CANCEL
```

The pipeline checks for this sentinel at each stage boundary, releases the worktree slot, archives the branch, and cleans up.

---

## Known Limitations

- **Context window pressure.** Large codebases with many files can push context limits during the design and review stages. The pipeline handles this with targeted exploration, but very large monorepos may need scope constraints.
- **Test infrastructure required.** Stage 4 validation is only as good as your test setup. If the project has no tests, validation gates pass trivially — the pipeline won't invent a test framework for you.
- **OAuth rate limits.** The HUD's quota display depends on the Anthropic OAuth usage API, which has strict rate limits. Numbers may be slightly delayed.
- **Single-session pipeline.** Each pipeline run lives in one Claude Code session. If the session crashes mid-run, use `--resume` to pick up from the last completed stage.
- **No CI integration.** The pipeline runs locally in Claude Code. It doesn't trigger or wait for CI pipelines — it creates the PR, and your CI takes over from there.

---

## Project Structure

```
the-shaman-pipe/
├── SKILL.md           # The skill definition — this IS the product
├── README.md          # You are here
├── LICENSE            # Apache 2.0
└── docs/
    ├── banner.png     # Hero image
    ├── architecture.md
    └── superpowers/specs/
        └── *.md       # Design specs for upcoming features
```

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on reporting bugs, suggesting features, and submitting improvements.

## License

Apache 2.0 — see [LICENSE](LICENSE).

---

## The Lore

*For those who appreciate the ceremonial names behind the stages.*

> Light the pipe. The smoke carries your feature through seven gates.

- **The Clarity Ritual** — Opus interrogates your vague idea until ambiguity drops below 20%. It will ask uncomfortable questions. You will realize you did not know what you wanted.
- **The Environment Reading** — Haiku checks if your working tree is clean. It is not.
- **The Contract Ceremony** — Opus authors sacred JSON contracts. Sonnet agents must not deviate from them.
- **The Summoning** — Parallel Sonnet agents appear in isolated worktrees, implement their unit, commit, and vanish. They are unaware of each other's existence. This is intentional.
- **The Validation Rite** — Haiku runs your tests. If they fail, the correction chain begins its ancient cycle.
- **The Final Judgment** — Opus reviews blast radius and whether the code delivers what you described. It remembers everything you said.
- **The Sealing** — Haiku creates the PR. The smoke clears. The pipe is spent.

*You return to your terminal to find a pull request waiting. You did not write a single line of code. Whether this is enlightenment or delegation is left as an exercise for the reader.*

---

<!-- TODO: Replace with a real demo GIF once you record a pipeline run -->
<!-- Suggested tools: asciinema, VHS (charmbracelet/vhs), or screen recording + gifski -->

## Example Artifacts

Want to see what the pipeline actually produces? Check out the [example artifacts](docs/examples/) from a Stripe webhook handler run — includes the `design.json`, per-unit contracts, and an explanation of what each stage outputs.

---

If this project helped you, consider giving it a star. It helps others find it.
