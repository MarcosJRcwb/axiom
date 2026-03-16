# Launch Checklist

Steps for preparing and executing a public release.

## Pre-Launch

- [ ] **README polished** — clear value prop, install instructions, stage overview
- [ ] **SKILL.md reviewed** — all stages tested against a real project
- [ ] **Banner image** — `docs/banner.png` looks good at 1280x640px for social preview
- [ ] **License confirmed** — Apache 2.0 in place
- [ ] **CONTRIBUTING.md** — guidelines for bug reports, features, PRs
- [ ] **Issue templates** — bug report and feature request templates in `.github/ISSUE_TEMPLATE/`
- [ ] **PR template** — `.github/pull_request_template.md` in place

## Demo Assets

- [ ] **Demo GIF** — Record a real pipeline run from `/the-shaman-pipe "feature"` to PR creation
  - Keep it under 30 seconds or use a sped-up version
  - Show the stage progression in the statusline/HUD
  - Capture the final PR link in the output
  - Tools: [asciinema](https://asciinema.org/), [VHS](https://github.com/charmbracelet/vhs), or screen recording + GIF conversion
- [ ] **Example PR screenshot** — Screenshot a real PR created by the pipeline
  - Show the commit message format
  - Show the file changes summary
- [ ] **State artifact example** — Screenshot or paste a real `design.json` and a contract file to show what the pipeline produces

## GitHub Setup

- [ ] **Repo description** — Set via Settings (see `docs/repo-metadata.md` for suggested copy)
- [ ] **Topics** — Add relevant topics (see `docs/repo-metadata.md`)
- [ ] **Social preview** — Upload banner image via Settings > Social preview
- [ ] **Pin to profile** — Pin the repo if it's a top project
- [ ] **Website URL** — Set to README anchor or leave blank

## First Release

- [ ] **Tag version**:
  ```bash
  git tag -a v1.0.0 -m "Initial public release"
  git push origin v1.0.0
  ```
- [ ] **Create GitHub release** from the tag
  - Title: `v1.0.0 — The Shaman Pipe`
  - Body: Feature summary, install instructions, link to README
  - Mark as "Latest release"

## Post-Launch

- [ ] **Share on social** — Twitter/X, LinkedIn, relevant Discord/Slack communities
  - Suggested hook: "I built a Claude Code skill that turns one command into a reviewed PR through an 8-stage autonomous pipeline."
- [ ] **Post on relevant forums** — r/ClaudeAI, Hacker News (Show HN), Dev.to
- [ ] **Monitor issues** — Watch for first bug reports and feature requests
- [ ] **Star the repo yourself** — Yes, this counts
