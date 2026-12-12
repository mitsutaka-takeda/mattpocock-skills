## What it does

`implement` builds one agreed change from a ticket, spec or conversation. It tests behaviour at public interfaces and reviews the actual diff, including new files.

It reuses settled decisions. Ambiguous ticket references and design choices that change the result are worth clarifying.

## When to reach for it

You invoke this by typing `/implement` yourself: the agent won't reach for it on its own. It ships with `disable-model-invocation: true`, so no other skill can call it either. Wherever [ask-matt](https://aihero.dev/skills-ask-matt) or [to-tickets](https://aihero.dev/skills-to-tickets) says "then `/implement` per ticket", that is an instruction to you, not something the agent will do unprompted.

Where the work currently lives decides whether this is the right skill:

| The work is… | Reach for |
| --- | --- |
| A ticket on the tracker | `/implement #42`, one ticket per [session](https://www.aihero.dev/ai-coding-dictionary/session), [clearing](https://www.aihero.dev/ai-coding-dictionary/clearing) context between tickets |
| A spec, not yet split up, and the build spans sessions | [to-tickets](https://aihero.dev/skills-to-tickets) first, then `/implement` per ticket |
| A spec, and the build is small | `/implement` directly against the spec |
| Only in the conversation you just had, and it's still small | `/implement` right there, in the same window |
| Not written down anywhere yet | [grill-with-docs](https://aihero.dev/skills-grill-with-docs), or [grill-me](https://aihero.dev/skills-grill-me) if there's no codebase |
| One concrete behaviour you want test-first, with no spec | [tdd](https://aihero.dev/skills-tdd) directly |
| Already built, and you want it checked | [code-review](https://aihero.dev/skills-code-review) directly |

A plan already agreed in the conversation is valid input. The agent reuses it without requiring a separate spec file or another interview.

## Prerequisites

Choose the intended branch first. With permission to commit, the agent commits only its reviewed work there. Otherwise it leaves a reviewable diff.

If the tickets came from [to-tickets](https://aihero.dev/skills-to-tickets), the tracker they live on was configured by [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills). `code-review` reads the same configuration to find the originating spec at close-out.

## What one run does

A run is five beats, in order:

1. Read the ticket or spec and work out the seams.
2. Drive [tdd](https://aihero.dev/skills-tdd) at the pre-agreed seams, one red-green slice at a time.
3. Run tests and typechecks relevant to the changed behaviour.
4. Complete required checks; use the full suite when the repository requires it or the affected scope warrants it.
5. Run [code-review](https://aihero.dev/skills-code-review), fix supported findings, recheck and commit if authorized.

Use one run per ticket. Each [ticket](https://aihero.dev/skills-to-tickets) should describe enough behaviour to verify it independently.

## Pre-agreed seams

The idea the skill runs on is the **seam**: the public boundary you observe behaviour at, without reaching inside. Tests live at seams. Working at a seam agreed before any code is written is what keeps the tests durable, because the implementation underneath can be rewritten without the tests moving.

The agent reuses seams established in the spec, conversation or existing public interface tests. It asks when a new interface choice needs a design decision, rather than reconfirming a seam already agreed.

## Common questions

**It finished, but my ticket is still open and the acceptance criteria are still unchecked.**

Closing issues and checking off acceptance criteria on a tracker require a request covering those actions.

**Can I point it at all my tickets at once, or run several in parallel?**

Use [implement-spec](https://aihero.dev/skills-implement-spec) for the whole graph. It works sequentially by default. Request delegation explicitly for independent tickets in separate worktrees.

**Can it open a pull request instead of committing?**

Request a PR explicitly. The [pr](https://aihero.dev/skills-pr) skill can help write the body.

**`code-review` says it cannot see my changes.**

Choose a review scope that includes the working tree and inspect new files separately. A comparison between commits misses both.

Review in the authoring session is the default. A fresh session remains useful when you want independent context, and parallel reviewers require an explicit request.

**One ticket burned 150k tokens. Am I using it wrong?**

Check repeated exploration, unrelated checks and the ticket scope before attributing cost to the model. This version runs relevant and required checks, expanding only for concrete risk or failures. Split work when its dependencies and acceptance criteria need separate sessions, rather than treating a fixed token count as normal or unavoidable.

**`/implement #2` in a fresh session worked on something completely unrelated.**

Provide the issue URL or `owner/repo#2`. The agent checks the title and asks if the reference is ambiguous.

## It's working if

- The session opens by reading the ticket or spec and restating what it will build, rather than asking you what to build.
- Behaviour changes have a meaningful failing example and a passing check where feasible.
- Relevant tests and required checks pass; repeat runs correspond to changes, failures or unresolved risks.
- The result is a reviewed diff or an authorized commit on the current branch.
- The diff is one ticket's worth of change: a vertical slice through every layer, not several tickets swept together.

## Where it fits

`implement` is the build step of the main chain:

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

Its neighbours are [to-tickets](https://aihero.dev/skills-to-tickets), which produces the tickets it consumes and declares the blocking edges that decide their order; [tdd](https://aihero.dev/skills-tdd), which it drives internally at each seam; and [code-review](https://aihero.dev/skills-code-review), which it runs before committing. It sits downstream of the planning skills and trusts them. It does not re-validate the shape of what it was handed, so a badly-structured map or a horizontally-layered ticket gets built as written.

That trust is why [wayfinder](https://aihero.dev/skills-wayfinder) merges onto the chain at [to-spec](https://aihero.dev/skills-to-spec) rather than looping its map straight into `implement`. Go straight to `implement` from a map only when the effort turned out genuinely small.

[ask-matt](https://aihero.dev/skills-ask-matt) is the router over the whole set when you are not sure which flow you are in.
