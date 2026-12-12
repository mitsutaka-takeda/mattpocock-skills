---
name: implement
description: "Implement one agreed change from a ticket, spec or conversation."
disable-model-invocation: true
---

Build the agreed change. For a ticket, resolve the tracker reference and state its title before editing. Clarify ambiguous targets or material design decisions while continuing independent work.

Apply the `tdd` skill to behaviour changes at agreed public seams where possible. Run relevant tests, typechecks and required checks. Broaden verification when the affected scope or unresolved risks warrant it. Validate documentation and formatting directly.

Apply `code-review` to the actual changes, including in-scope uncommitted and new files. Review in the current agent unless the user explicitly requests delegation. Fix substantiated findings in scope and recheck affected behaviour.

Commit only the reviewed changes on the current branch when authorized. Preserve unrelated staged and unstaged work. Otherwise leave a reviewable diff. Report what satisfies the requirements, verification gaps and the commit or remaining diff.
