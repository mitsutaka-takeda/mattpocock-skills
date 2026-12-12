---
name: to-spec
description: "Turn settled decisions from a conversation into a spec for review or publication."
disable-model-invocation: true
---

Synthesize the conversation and relevant code into the template below. Reuse project vocabulary, ADRs and agreed test seams. Fill gaps from the repository. Only ask about unresolved design decisions that materially affect the spec. Keep drafting independent sections.

Describe how to observe each required behaviour through an existing public interface where possible. Distinguish proposed seams from decisions already made. Check coverage against the agreed scope.

A draft needs no tracker setup. Publish only when authorized and required decisions are settled. Use the specified tracker and its label rules. Apply `ready-for-agent` only when authorized, since it may trigger automation. Verify the resulting issue or local file. If publication is blocked, return the draft and identify the missing condition.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A numbered list covering the agreed actors and behaviours, without duplicates or invented scope. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

Include only stories needed to cover the agreed feature. Completeness is coverage of the requirements, not length.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
