# 0001 — Small tickets, an independent review and an owner who merges

Status: Accepted, with the merge rule amended by [0002](0002-dependabot-auto-merge.md),
the skills and Linear access amended by [0003](0003-shared-skills-and-scoped-access.md),
and a review of each ticket before the build added by [0004](0004-ticket-review-before-build.md)
Recorded: 2026-12-20

## Context

Most of this synth is written by directing AI agents. Work went to `main`
through pull requests with no plan behind them and no review but the owner's.
The owner's other projects now share one way of working, and this one is being
picked up again.

## Decision

Use the same small workflow as the owner's portfolio site: the smallest version
that still puts a check at each step.

- **Plan.** Work starts as a ticket in the Web Synth Wizard (`WSYN`) team in
  Linear that says who it is for and how to tell it is done. The owner approves
  it before it is built.
- **Build.** One ticket, one branch, one pull request.
- **Check.** Lint, types, tests and the build run locally, then again on
  GitHub. A change to the sound is measured with the `verify` skill, because
  the unit tests cannot hear it.
- **Review.** A fresh agent judges the diff against the ticket without the
  builder's account. Wording-only changes skip it.
- **Merge.** Only the owner merges. `.claude/settings.json` refuses the plain
  commands for it, which guards against a slip and is not a security boundary.

Left out on purpose: shared-name contracts, project branches, a second review
of every ticket before the build, and video walkthroughs. Add one only when its
absence has cost something twice.

Notes live in this project's own Obsidian vault, and no other vault is opened
from here. The retrospective belongs to this project. Decisions stay here.

## Consequences

- A change takes a pull request, even a small one.
- The CI job is called `check`, so one required check name serves both this
  workflow and [0002](0002-dependabot-auto-merge.md).
- `npm run lint` fixes files in place, so CI fails when lint leaves a change
  behind. Otherwise a fixable error would pass unseen.
- The Linear server in `.mcp.json` serves local sessions. A cloud session needs
  the Linear connector instead, and has no access to the vault skills.

## Code

- `.claude/skills/plan-tickets/SKILL.md`
- `.claude/skills/deliver-ticket/SKILL.md`
- `.claude/skills/retrospective/SKILL.md`
- `.claude/agents/stickler.md`
- `.claude/settings.json`
- `.github/workflows/ci.yml`
- `.mcp.json`
