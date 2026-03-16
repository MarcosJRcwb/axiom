# Repository Metadata

Suggested metadata for GitHub discoverability and social sharing.

## GitHub Topics

Add these via Settings > Topics:

```
claude-code
claude-code-skill
ai-coding
autonomous-coding
code-generation
developer-tools
opus
sonnet
haiku
ai-pipeline
```

## Short Description

For the GitHub repo description field (max ~350 chars):

> A Claude Code skill that turns a feature request into reviewed, committed code through an 8-stage autonomous pipeline. Opus designs and reviews. Sonnet implements in parallel. Self-correcting with contract enforcement and git worktree isolation.

## Social Preview

Suggested headline/subheadline for a social preview image:

**Headline:** The Shaman Pipe
**Subheadline:** One command. Eight stages. A pull request at the end.

Use `docs/banner.png` as the base or create a new preview image at 1280x640px.

To set: Settings > Social preview > Edit > Upload an image

## Pinned Repo

If this is one of your top projects, pin it to your GitHub profile:
Profile > Customize your pins > Select the-shaman-pipe

## Release Tag

For the first release:

```bash
git tag -a v1.0.0 -m "Initial public release — 8-stage autonomous pipeline"
git push origin v1.0.0
```

Then create a GitHub release from the tag with:
- Title: `v1.0.0 — The Shaman Pipe`
- Description: Summary of capabilities, link to README, install instructions
