# 0003 — Use the owner's shared skills, and reach one Linear team and one vault

Status: Accepted, with the place of the ready list amended by
[0004](0004-ticket-review-before-build.md)
Recorded: 2026-12-20

## Context

[0001](0001-ticketed-agent-workflow.md) gave this project its own `stickler`
agent and its own `plan-tickets`, `deliver-ticket` and `retrospective` skills.
The owner now keeps one shared copy of each for every project, outside the
repositories, and two copies drift apart.

A Linear sign-in reaches every team its user can see. An agent working here has
no reason to read another project's tickets or notes.

## Decision

- **Use the shared copies.** This repository keeps only `verify`, which is about
  the synth.
- **The project's facts stay here.** "Shared skills", "Review" and "Ready means,
  for the synth" in `CLAUDE.md` hold what the shared copies need to know. The
  first two use the names those copies look for.
- **Linear goes through a key, not a sign-in.** `.mcp.json` sends
  `LINEAR_API_KEY`, a key limited to the `WSYN` team. The key lives in the
  owner's environment and never in a file. The server is named `linear`,
  because the `stickler` agent asks for its tools by that name.
- **One vault.** The owner's local settings refuse the other projects' vaults.

## Consequences

- A clone without the owner's `~/.claude` has none of the four, and that
  includes cloud sessions.
- Without `LINEAR_API_KEY` the Linear server does not connect.
- The key is the real limit on Linear, but only while no other Linear connector
  is turned on beside it.
- The vault rules match paths and command text. They guard against a slip and
  are not a security boundary.

## Code

- `CLAUDE.md`
- `.mcp.json`
