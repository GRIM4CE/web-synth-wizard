# Definition of ready

A Web Synth Wizard (`WSYN`) ticket is ready to build when everything below
holds. The shared `plan-tickets` skill checks it, the shared `small-change`
skill decides whether the short path in "Small changes" applies, and the shared
`junior-engineer` agent reads it as the engineer who will build the ticket.
Record [0004](adr/0004-ticket-review-before-build.md) has the reasoning.

If an item fails, say which one, and the ticket stays in Backlog.

## Order

1. Once the owner approves the draft, save it to Backlog in the `WSYN` team.
2. Run the `small-change` check on the title and description as saved. Read
   them back from Linear first, because Linear rewrites Markdown on save.
3. **Small:** the ticket meets "Small changes" below, and the stamp is posted
   as a comment on it.
4. **Full process,** for any other verdict: a fresh `junior-engineer` agent
   reviews the ticket, and again after every revision, until it says Ready.
   The ticket meets every content item below.
5. The owner approves the ready ticket, and it moves to Todo.

## Sections

Every ticket has these sections, in the `plan-tickets` layout:

- **Why**
- **Done when**
- **Not doing**
- **Sources**, or `none`

## Content

### From `plan-tickets`

- **Why** names who it is for, from the **Audience** row in `CLAUDE.md`
  (someone playing with the synth, the owner reading usage numbers, or an
  engineer reading the code), and what they get. "Cleanup" is a reason when it
  says what gets easier.
- Every line of **Done when** can be checked by a person or a command. "Looks
  better", "sounds better" and "works" cannot.
- A changed screen says what it shows at phone 390 by 844 and at laptop 1280 by
  800.
- It fits in one pull request.
- Nothing in it is undecided.

### For the synth

- A change to the sound says how it will be heard or measured, as the `verify`
  skill does it: a measured level or a named control.
- A sound change and a layout change are separate tickets.
- Anything that sends data out of the browser names each field it sends and
  where it goes.
- Envelope times (`attack`, `decay`, `release`) are given in milliseconds, as
  "Envelope Values" in `CLAUDE.md` says.

### From the records and conventions

- Each **Done when** line names the cheapest test that proves it:
  - a Vitest unit test (Vue Test Utils, jsdom) for logic and components;
  - a `verify` measurement for the sound or a control;
  - a look in a browser at both widths for a changed screen, as "Done means" in
    `CLAUDE.md` asks.

  There are no end-to-end tests, so no line asks for one.
- **Sources** lists every file and record in `docs/adr/` the work rests on, and
  each path exists.
- It names every file and folder the work creates, moves or deletes.
- It names any new dependency, environment variable or outside service. Adding
  one is decided in the ticket, not by the builder.
- A decision that is costly to undo names the record it adds to `docs/adr/`.
  Where the ticket goes against an accepted record, it names the new record
  that supersedes it.
- It holds none of the private details in "Private details" in `CLAUDE.md`.
  The `small-change` check sends the title and description to TypeSafe, an
  outside service.

### Not asked for

Record [0001](adr/0001-ticketed-agent-workflow.md) leaves these out: a baseline
commit, a contract of shared names, and project branches.

## Mechanical

`plan-tickets` checks these itself. The `junior-engineer` agent does not judge
them.

- The ticket is in the `WSYN` team and no other.
- Blocking relations are set in Linear.
- It moves to Todo only after the owner approves it.

## Small changes

A ticket takes this short path only when the `small-change` skill's verdict is
`small`. Only the skill's rule decides: never stamp a ticket because it looks
small, and never reword a ticket to steer an answer.

### Checklist

A small ticket still has every section in "Sections", and:

- It says exactly what changes: the new wording, the package and version, or
  the new value and the element it applies to.
- **Not doing** says what stays out of scope.
- It fits in one pull request.
- It changes no sound and no control. Anything that does takes the full
  process, whatever the verdict.
- A change to how something looks says what it shows at both widths.
- It holds none of the private details in "Private details" in `CLAUDE.md`.

If an item fails, the ticket takes the full process.

### Stamp

Post this as a comment on the ticket, filled in from the skill's output. List
every kind that matched and all nine answers, in the order the output gives
them.

```markdown
Small change: approved

- **Model:** jev-1.14.0
- **Kinds:** copy_only
- **Answers:**
  - copy_only: 0.94
  - dependency_only: 0.02
  - style_only: 0.05
  - changes_behavior: 0.03
  - changes_sign_in: 0.01
  - changes_stored_data: 0.01
  - changes_outside_calls: 0.01
  - changes_deployment: 0.02
  - leaves_choice_open: 0.04

Checked on the title and description as saved. An edit to either voids this
stamp: run the check again.
```

The values above only show the layout. After an edit to a stamped ticket, run
the check again on the saved text, and post a new stamp or take the full
process.
