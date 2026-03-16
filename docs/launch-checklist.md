# Launch Checklist

## Pre-Launch

- [ ] README polished with Axiom identity
- [ ] SKILL.md reviewed — all stages tested
- [ ] Social preview image ready (`docs/social-preview.png`)
- [ ] License confirmed (Apache 2.0)
- [ ] CONTRIBUTING.md in place
- [ ] Issue templates and PR template in place

## GitHub Setup

- [ ] Repo description set (see `docs/repo-metadata.md`)
- [ ] Topics added
- [ ] Social preview uploaded via Settings
- [ ] Pin to profile if desired

## Release

```bash
git tag -a v2.0.0 -m "Axiom — first-principles workflow for Claude Code"
git push origin v2.0.0
```

Create GitHub release:
- Title: `v2.0.0 — Axiom`
- Body: Feature summary, install instructions, link to README

## Post-Launch

- [ ] Share on social
  - Hook: "I built a Claude Code skill that turns one command into a reviewed PR through a first-principles pipeline."
- [ ] Post on r/ClaudeAI, Hacker News (Show HN), Dev.to
- [ ] Monitor issues
