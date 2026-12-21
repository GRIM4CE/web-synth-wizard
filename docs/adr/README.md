# Architecture decision records

A decision that the code cannot show on its own (why this approach over the
obvious one, a constraint from outside the code, a trap that tidying would
spring) is recorded here.

Each record is short: Context, Decision, Consequences, and a **Code** list
naming the files the decision governs, so it can be found from the code side
with a search for the file name.

To change a decision, add a new record that supersedes the old one and mark the
old one `Superseded by NNNN`. Do not rewrite history in place.

| No. | Decision |
| --- | --- |
| [0001](0001-ticketed-agent-workflow.md) | Small tickets, an independent review and an owner who merges |
| [0002](0002-dependabot-auto-merge.md) | Merge small Dependabot updates automatically |
| [0003](0003-shared-skills-and-scoped-access.md) | Use the owner's shared skills, and reach one Linear team and one vault |
| [0004](0004-ticket-review-before-build.md) | Review each ticket before it is built, unless a rule finds it small |
