---
name: implement-spec
description: "Implement a specification and its dependency-ordered tickets on one integration branch, using a single agent by default."
disable-model-invocation: true
---

Build the supplied spec on one integration branch. Work in the current agent unless the user explicitly requests delegation.

## Process

1. Read the spec, ticket dependencies and available tracker instructions (including `docs/agents/issue-tracker.md`). Use supplied requirements even if tracker setup is missing. Reuse settled decisions, permissions and research. Ask only for missing decisions or permissions that affect the task.
2. Reuse the intended integration branch or create one when authorized. Record the starting base. A tracker convention describes how to deliver work. It grants no permission to publish or change shared state.
3. Work through the **frontier**, tickets whose blockers are integrated. Apply `tdd` to each behaviour, run relevant and required checks, then record the integrated result. Recompute readiness from the work itself. If a ticket stalls, continue independent tickets and identify any remaining blockers.
4. Apply `code-review` to the full integrated change against the spec, including any in-scope uncommitted files. Fix substantiated findings and rerun affected checks. For a partial delivery, identify unfinished criteria separately.
5. Account for every acceptance criterion with evidence or a gap. Report the integration branch and distinguish verified implementation from pending delivery.

## Delivery

Use existing authorization for each action. For authorized PR delivery, open a draft after a meaningful commit, linking the spec and tickets. Update its evidence within scope. Mark ready only with permission and passing required checks on the current head. Honor requests to stay in draft. Resolve tickets only as authorized under the tracker workflow. Otherwise prepare the remaining handoff locally.

## Explicit multi-agent mode

When the user requests delegation, assign only independent frontier tickets to subagents, each with ownership of its files or module and a separate worktree and branch based on the current integration branch. Share the spec, ticket and relevant source paths. Tell each worker that others are working in the codebase, to preserve their changes, and to implement its assigned ticket directly without further delegation, calling the Skill tool with `tdd`. Before reporting done, each worker integrates the current integration-branch tip and reruns affected checks.

The current agent integrates completed branches, resolves conflicts using their intent, updates the frontier, and performs the final review and fixes. A task that cannot be isolated safely stays sequential. Follow the requested agent count and available capacity; use one agent if delegation is unavailable and disclose that limitation.

Clean up only task-created worktrees after their work is integrated and no uncommitted changes remain, subject to the user's deletion permissions.
