---
name: plan-tickets
description: Turn an idea or a piece of the synth's plan into small Linear tickets in the Web Synth Wizard (WSYN) team, each one pull request, with what done looks like and who it is for. Use when the owner asks to plan, scope, break down or ticket something for the synth, or to check whether a ticket is ready to build. Creates tickets only after the owner approves them.
---

# Plan tickets

Turn one piece of work into tickets small enough to build, check and review in one sitting.

## Steps

1. **Read first.** The plan note in the project's vault (through `obsidian-vault`), the records in `docs/adr/` that touch the area, and the open tickets in the `WSYN` team, so nothing is planned twice.
2. **Ask what is not settled.** Offer a recommended answer.
3. **Cut the work.** One ticket is one pull request that leaves the synth better on its own. Split anything that mixes a sound change with a layout change, or needs more than one sitting to review.
4. **Draft each ticket** in the layout below.
5. **Show the owner the list**: title, why, and what blocks it. Change it until they approve it.
6. **Create the approved tickets** in Linear, in the order they should be built, with blocking relations. Approved tickets go to Todo. Anything still open stays in Backlog.

## Ticket layout

```markdown
## Why

What is wrong or missing today. Who it is for (someone playing with the synth, the owner reading usage numbers, an engineer reading the code), and what they get from it.

## Done when

- [ ] Something a person can see or hear, or a command can prove.

## Not doing

- The nearest thing that stays out.

## Sources

- The records, mocks and anything else the work rests on. Or `none`.
```

## Ready means

A ticket is ready to build when all of these hold. If one fails, say which, and leave the ticket in Backlog.

- **Why** names who it is for and what they get. "Cleanup" is a reason when it says what gets easier.
- Every line of **Done when** can be checked. "Sounds better" and "works" cannot; a measured level, a named control or a test can.
- A changed screen says what it shows at phone and desktop width.
- A change to the sound says how it will be heard or measured, as the `verify` skill does it.
- Anything that sends data out of the browser names each field it sends and where it goes.
- It fits in one pull request.
- Nothing in it is undecided.

## Public text

Tickets feed a public repository. Keep private details out of them, as "Private details" in `CLAUDE.md` says.
