# grill-me

## Purpose

`grill-me` interviews the user relentlessly about a plan or design until both sides reach a shared understanding. It walks down every branch of the design tree, resolving dependencies between decisions one-by-one. For each question, Claude provides a recommended answer, but the user decides.

This is a human-in-the-loop stress-test: the goal is to surface hidden assumptions, unresolved trade-offs, and implicit dependencies before a single line of code is written.

## When to Use

- The user says **"grill me"** or **"/grill-me"**.
- The user wants to **stress-test a plan**, **get grilled on their design**, or **validate an architecture** before building.
- After `kitchen-rai` has refined the plan internally and the user wants to validate it with human judgment.
- Any time there are more unknowns than knowns in a design.

## How to Use

Trigger with `/grill-me` after describing a plan, design, or idea.

Claude will ask **exactly one question at a time** using the `AskUserQuestion` tool. Wait for your answer, then the next question follows. Continue until the entire decision tree is resolved.

If a question can be answered by reading the codebase, Claude will explore the codebase instead of asking.

## Example

**User:** "I want to build a real-time chat app. /grill-me"

**Claude (question 1):** "What's the maximum number of concurrent users you need to support per room?"
→ User answers.

**Claude (question 2):** "Do you need message persistence, or is ephemeral acceptable?"
→ User answers.

**Claude (question 3):** "If persistent, what's the retention policy — 7 days, 90 days, forever?"
→ User answers.

...and so on, until every branch is resolved.

---

## Attribution

`grill-me` is an adaptation from the original `skills` repository by Matt Pocock:
https://github.com/mattpocock/skills/tree/main

The original concept has been extended with explicit `AskUserQuestion` tool usage for reliable single-question-at-a-time interviewing.

## License

MIT License — see [LICENSE](./LICENSE).
