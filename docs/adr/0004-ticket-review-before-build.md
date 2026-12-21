# 0004 — Review each ticket before it is built, unless a rule finds it small

Status: Accepted
Recorded: 2026-12-21

## Context

[0001](0001-ticketed-agent-workflow.md) left out "a second review of every
ticket before the build", to be added only when its absence had cost
something. The owner now keeps two shared pieces for that review, used by every
project:

- The `junior-engineer` agent reads one drafted ticket as the engineer who will
  build it, with nothing from the planning conversation, and returns Ready or
  every blocking question.
- The `small-change` skill asks TypeSafe's Jev model nine yes-or-no questions
  about the ticket's title and description, and a rule in code decides whether
  the ticket is small enough to skip that review.

Both read the project's own definition of ready from the "Shared skills" table
in `CLAUDE.md`, and stop when it is missing. Until now this project's list was
a section of `CLAUDE.md` with only the synth's additions.

## Decision

- **Adopt the review.** This amends 0001. Every drafted ticket takes the
  `small-change` check first. If the verdict is not `small`, a fresh
  `junior-engineer` agent reviews it, again after every revision, until it says
  Ready.
- **One definition of ready.** `docs/definition-of-ready.md` holds the
  `plan-tickets` list, the synth's rules, this project's conventions, and the
  short path for small changes with the stamp's layout. "Ready means, for the
  synth" in `CLAUDE.md` now points there. This amends
  [0003](0003-shared-skills-and-scoped-access.md), which named that section.
- **A sound change is never small.** Jev's questions are about wording,
  packages and looks. The synth adds a check of its own: a ticket that changes
  the sound or a control takes the full review, whatever the verdict.
- **The checks run before approval to Todo.** The owner approves a draft before
  it is saved to Backlog, because `small-change` reads the text as Linear saved
  it. The ticket moves to Todo once it is ready and the owner approves it.
- **The key stays out of the repository.** `TYPESAFE_API_KEY` is read from
  `~/.claude/.env`, the owner's shared file for every project, and this
  repository keeps no copy. A project `.env` stays ignored by Git all the same.
  The app never reads the key.

## Consequences

- Planning takes longer per ticket, and in return the builder meets fewer
  guesses.
- Each ticket's title and description go to TypeSafe, an outside service. They
  must hold none of the private details `CLAUDE.md` keeps out.
- Without the key, or if the call fails, every ticket takes the full review.
  Nothing is stamped small by hand.
- The questions, thresholds and model belong to the shared skill. A change
  there changes this project too.
- A clone without the owner's shared skills has neither check, as 0003 says for
  the others.

## Code

- `docs/definition-of-ready.md`
- `CLAUDE.md`
- `.gitignore`
