# FAQ

## General

### What is Axiom?

A Claude Code skill that takes a feature description and autonomously produces committed, reviewed code through a gated pipeline. It's a single `SKILL.md` file — no runtime, no server, no dependencies beyond `git` and `gh`.

### Is this a standalone tool?

No. It's a Claude Code skill. You need [Claude Code](https://claude.ai/code) installed to use it. The skill file tells Claude Code how to orchestrate the pipeline.

### How is this different from just asking Claude to build something?

Three key differences:
1. **Separation of concerns**: Opus designs and reviews, Sonnet implements. The model that architected the solution is not the same one reviewing it.
2. **Contract enforcement**: Implementation agents work against Opus-authored JSON contracts, not a vague description. This prevents scope creep and ensures architectural consistency.
3. **Self-correction**: Failures are classified and retried with per-unit budgets before escalating. One-shot generation just gives you whatever it gives you.

### How long does a typical pipeline run take?

Depends on feature complexity. A small feature (1-3 files) typically takes 5-15 minutes. A larger feature (5-10 units) with parallel implementation can take 15-30 minutes. Most time is spent in the brainstorming phase (design conversation with you) and Stage 3 (parallel implementation).

## Pipeline Behavior

### What if I need to stop a run?

```bash
touch .axiom/CANCEL
```

The pipeline checks for this file at each stage boundary, cleans up the worktree, and exits gracefully.

### What if Claude Code crashes mid-run?

Use `--resume` to pick up from the last completed stage:

```bash
/axiom --resume ax-a3f2c1d9
```

The run ID is shown at the start of every run and stored in `.axiom/state/run-state.json`.

### Can I run multiple features simultaneously?

Yes. Each feature gets its own git worktree slot. The default pool size is 3. Adjust `pool_size` in `.axiom/config.json` if you need more.

### What happens if tests fail?

The pipeline classifies the failure and applies the appropriate correction:
- **Syntax errors**: Sonnet self-corrects (up to 2 retries per unit)
- **Logic failures**: Haiku diagnoses, Sonnet re-implements
- **Architecture violations**: Opus revises the contract, Sonnet retries
- **Ambiguous failures**: Opus arbitrates

Each unit has a retry budget. If exhausted, you get an escalation report.

### What if my project has no tests?

Stage 4 verification gates will pass trivially. The pipeline is most valuable in projects with existing test infrastructure.

## Configuration

### Where is state stored?

All state lives under `.axiom/` in your project root. State and worktree directories are added to `.gitignore` automatically.

### Can I change the target branch?

Yes. Edit `.axiom/config.json` or answer the first-run setup questions when prompted.

### What's checkpoint mode?

An optional setting that pauses the pipeline between stages so you can inspect contracts, plans, or reports before they're acted on.

## Troubleshooting

### "gh auth status" fails

The `gh` CLI needs to be authenticated for PR creation and branch protection checks:

```bash
gh auth login
```

### The pipeline keeps asking questions in the premise stage

The clarity loop runs until ambiguity drops below 20%. Be specific about what you want — clearer input means fewer rounds.

### The pipeline stalls during Stage 3

Parallel agents are working in isolated worktrees. Large units can take a few minutes each. Check `.axiom/state/{run-id}/` for progress artifacts.
