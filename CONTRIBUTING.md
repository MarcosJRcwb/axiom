# Contributing to The Shaman Pipe

Thanks for your interest in improving The Shaman Pipe. This project is a Claude Code skill — the entire product is a single `SKILL.md` file that orchestrates an autonomous development pipeline.

## How to Contribute

### Reporting Bugs

If the pipeline misbehaves, please [open an issue](https://github.com/Guipetris/the-shaman-pipe/issues/new?template=bug_report.md) with:

- The command you ran
- Which stage failed
- The error message or unexpected behavior
- Your environment (OS, Claude Code version, git version)
- The contents of `.shaman-pipe/state/run-state.json` if available

### Suggesting Features

Have an idea for improving the pipeline? [Open a feature request](https://github.com/Guipetris/the-shaman-pipe/issues/new?template=feature_request.md) describing:

- The problem you're trying to solve
- Your proposed solution
- How it fits into the existing stage flow

### Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b improve-stage-4-validation`)
3. Edit `SKILL.md` or supporting docs
4. Test your changes by running the skill in Claude Code against a real project
5. Open a PR with a clear description of what changed and why

### What Can Be Improved

- **Stage behavior**: Better question strategies, smarter failure classification, improved contract formats
- **Documentation**: Clearer explanations, more examples, better onboarding
- **Correction strategies**: New failure types, better retry logic, smarter escalation
- **Integration**: Additional invocation modes, CI hooks, notification support

### Local Development

The Shaman Pipe is a skill file, not a traditional codebase. To test changes:

1. Symlink your fork's `SKILL.md` into your Claude Code skills directory:
   ```bash
   ln -sf /path/to/your/fork/SKILL.md ~/.claude/skills/the-shaman-pipe/SKILL.md
   ```

2. Open Claude Code in any project and run:
   ```bash
   /the-shaman-pipe "test feature description"
   ```

3. Observe the pipeline behavior, check state files under `.shaman-pipe/`, and verify your changes work as expected.

### Style Guidelines

- Keep instructions precise — Claude follows them literally
- Prefer explicit over implicit in stage definitions
- Test with both greenfield and brownfield projects
- Document trade-offs when adding complexity

## Code of Conduct

Be respectful, constructive, and helpful. This is a small project with a clear purpose — contributions that improve the pipeline's reliability, clarity, or developer experience are welcome.

## License

By contributing, you agree that your contributions will be licensed under the Apache 2.0 License.
