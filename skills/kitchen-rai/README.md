# kitchen-rai

## Purpose

`kitchen-rai` runs an internal critique board on Claude's own plans or completed work **before** showing anything to the user. It spawns parallel specialist agents, each scoped to one domain, to find defects, risks, and gaps. Claude revises the work based on their feedback, repeating until all agents pass or a cycle limit is hit.

The goal is **automated brainstorming and defect detection without bothering the user** — internal quality assurance that catches problems before they reach human eyes.

## When to Use

- After finishing a plan (in plan mode or otherwise) and **before presenting it**.
- After completing a task and **before declaring success**.
- When user explicitly asks for critique, review, stress-test, or defect detection.
- Trigger on phrases like **"kitchen-rai"**, **"red-team"**, **"find holes in"**, **"check my plan"**, **"what could go wrong"**.
- **If user also triggered `grill-me`, run `kitchen-rai` FIRST, then `grill-me`.**

## How to Use

Trigger with `/kitchen-rai` (optionally followed by a cycle limit, e.g., `/kitchen-rai 5`). Default is 3 critique cycles.

Claude will:
1. Read `references/field-guide.md` to infer 3-5 relevant critique fields from your task context (security, performance, correctness, etc.).
2. Spawn parallel specialist agents to critique the plan/work.
3. Revise based on their feedback.
4. Repeat until all agents pass or max cycles reached.
5. Present a **Review Board** summary before the final refined output.

> **Tip:** Edit `references/field-guide.md` to add custom task types or field descriptions for your domain.

## Example

**User:** "Plan a user authentication system for our web app."

**Claude:** Writes an initial plan.

**Claude (triggers kitchen-rai):**
- Fields inferred: security, performance, correctness, maintainability, scalability
- Cycle limit: 3 (default)

**Cycle 1:**
- Security agent: Missing rate limiting on login → suggests adding rate limiting.
- Performance agent: Plaintext session storage → suggests Redis-backed sessions.
- Correctness agent: Race condition in token refresh → suggests atomic compare-and-swap.
- Maintainability agent: PASS
- Scalability agent: PASS

**Claude revises plan** to address all three issues.

**Cycle 2:**
- All agents return PASS.

**Claude presents Review Board + refined plan.**

## Key Differences from `grill-me`

| | `kitchen-rai` | `grill-me` |
|---|---|---|
| **Who critiques** | Automated specialist agents | Human user |
| **When** | After planning / before presenting | After planning / before building |
| **Goal** | Catch defects internally | Validate assumptions with user |
| **User involvement** | None during cycles | Required for every question |

Use them together: `kitchen-rai` first to harden the plan, then `grill-me` to validate it with the user.
