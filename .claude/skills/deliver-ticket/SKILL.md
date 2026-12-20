---
name: deliver-ticket
description: Build one ready Linear ticket from the Web Synth Wizard (WSYN) team through to an open pull request - branch, build, checks, an independent review by the stickler agent, then the pull request. Use when the owner asks to build, deliver, pick up or work on a WSYN ticket. Never merges.
---

# Deliver a ticket

One ticket, one branch, one pull request. The owner asking for a ticket to be delivered is the yes to commit, push and open that pull request. The owner merges.

## Steps

1. **Check it is ready.** Read the ticket and hold it against "Ready means" in the `plan-tickets` skill. If it fails, say what is missing and stop. Stop too if a ticket blocking it is not Done.
2. **Start clean.** Fetch. Work in a worktree on a new branch from `origin/main`, named `wsyn-<number>-<short-name>`. In a cloud session that names its own branch, use that branch instead and name the ticket in the pull request. Run `npm ci`. Move the ticket to In Progress.
3. **Build what the ticket says**, and nothing else. A small choice is yours: make it and list it in the pull request. If the ticket is wrong, or needs a fact, a package or a service it does not name, ask the owner. Put the answer in the ticket's description before going on.
4. **Check it.** Run everything in "Done means" in `CLAUDE.md`, the independent commands at the same time. For a change to the sound or a screen, use the `verify` skill.
5. **Commit, then review.** Start a fresh `stickler` agent with the ticket id, the worktree path and `origin/main`, and nothing about how the build went. Fix what it finds and start a new one. After three failed rounds, stop and ask the owner.
   - **Wording only:** skip this step when the diff changes nothing but words on the page or in Markdown. Say so in the pull request.
6. **Open the pull request** into `main`, ready for review rather than a draft, and move the ticket to In Review. Keep it short:
   - what changed and why, with the ticket id,
   - a screenshot of each changed screen, and the measured levels for a sound change,
   - which checks ran and how they came out, and what was not checked,
   - Stickler's verdict and rounds, or "Wording only",
   - the choices made along the way,
   - what is worth the owner's eye.
7. **See the GitHub checks through.** If one fails, fix it and repeat steps 4 and 5 for the new commit. Then hand over. Never merge.

## After the owner merges

1. Confirm the live site shows the change, then move the ticket to Done. A ticket that changes nothing there goes straight to Done.
2. **Keep what was learned.** A small problem goes through `log-improvement`. After two or more related tickets, run `retrospective`.

## The ticket's log

Comment on the ticket only when something blocked or changed the work, when Stickler fails it, and when the pull request opens. Three lines at most.
