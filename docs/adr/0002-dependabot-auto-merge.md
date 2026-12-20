# 0002 — Merge small Dependabot updates automatically

Status: Accepted
Recorded: 2026-12-20

## Context

Dependabot opens pull requests every week and they wait for the owner.
[0001](0001-ticketed-agent-workflow.md) says only the owner merges, so nothing
clears them without the owner.

## Decision

Minor and patch npm updates from Dependabot are the one exception to that rule.
A workflow turns on GitHub's auto-merge for them, and GitHub merges once the
`check` job passes. Dependabot groups minor and patch updates, so one pull
request carries a week's small updates.

- **Major versions wait for the owner.** A group counts as its largest bump.
- **GitHub Actions updates wait too.** The workflow's own token may not change
  workflow files, and those updates deserve a look.
- **Protection on `main` is what makes this safe.** It requires a pull request
  and a passing `check`. Without a required check, auto-merge has nothing to
  wait for.
- **Branches do not have to be current with `main` to merge.** Requiring it
  would leave updates waiting for someone to press a button.

## Consequences

- A merge to `main` deploys through Amplify, so these updates reach the live
  site with nobody looking at them. The checks and Dependabot's seven-day
  cooldown are the guard.
- "Allow auto-merge" and the protection on `main` live in GitHub's settings, not
  in this repository. Until both are on, the workflow does nothing useful.

## Code

- `.github/workflows/dependabot-auto-merge.yml`
- `.github/workflows/ci.yml`
- `.github/dependabot.yml`
