---
name: kitchen-rai
description: Trigger whenever user wants automated multi-agent critique of a plan, design, or completed work. Trigger on "kitchen-rai", "find defects in my plan", "stress-test this design", "critique my work", "review my plan", "check for problems", "what could go wrong", "red-team my idea", or after finishing a plan or task before presenting results. Use BEFORE grill-me if both apply. This skill spawns parallel specialist agents to critique Claude's own output iteratively until all pass. Use it whenever the user wants internal review, defect detection, or quality assurance on any plan, document, code, or design — even if they don't explicitly say "critique".
---

# Kitchen-Rai: Automated Multi-Agent Critique

`kitchen-rai` runs an internal critique board on Claude's own plans or completed work before showing anything to the user. It spawns parallel specialist agents, each scoped to one domain, to find defects, risks, and gaps. Claude revises the work based on their feedback, repeating until all agents pass or a cycle limit is hit.

## When to Use

- After finishing a plan (in plan mode or otherwise) and before presenting it.
- After completing a task and before declaring success.
- When user explicitly asks for critique, review, stress-test, or defect detection.
- When user says "kitchen-rai", "red-team", "find holes in", "check my plan", etc.
- **If user also triggered `grill-me`, run `kitchen-rai` FIRST, then `grill-me`.**

## Workflow

### 1. Capture the Subject

Identify what needs critiquing:
- A plan written to a plan file
- A completed piece of work (code, document, design)
- A design decision or architecture

If unclear what to critique, use `AskUserQuestion` to ask the user.

### 2. Determine Cycle Limit

- **Default:** 3 critique cycles.
- **Override:** If user passed a number after the trigger (e.g., `/kitchen-rai 5`), use that number.
- If the user seems uncertain or the context is ambiguous, use `AskUserQuestion` to confirm the cycle limit.

### 3. Determine Critique Fields

Infer 3-5 relevant critique dimensions from the task context. Use the table below as a guide, but do not feel constrained by it — adapt to the actual subject.

| Task Type | Typical Fields |
|-----------|----------------|
| Web app / API | security, performance, correctness, maintainability, scalability |
| CLI tool | correctness, maintainability, UX, ops |
| Data pipeline | correctness, performance, scalability, ops |
| Frontend / UI | UX, accessibility, performance, correctness |
| Infrastructure | security, ops, scalability, cost |
| Writing / content | clarity, accuracy, tone, structure, accessibility |
| Business strategy | feasibility, risk, cost, scalability, compliance |
| ML / AI system | correctness, fairness, performance, scalability, maintainability |

- If user explicitly lists fields, use those.
- If context is too vague to infer fields, use `AskUserQuestion` to ask: "Which aspects should the critique board focus on?"

### 4. Spawn Critic Agents (Parallel)

For each selected field:

1. Read `agents/base-critic.md`.
2. Replace the `<FIELD>` placeholder with the inferred specialty name and a brief focus description.
3. Spawn an Agent with the adapted prompt + the subject as context.
4. Launch all agents in the **same turn** (parallel Agent calls).

**Agent prompt structure:**
```
You are a specialist in <FIELD> (<focus description>).

Subject to critique:
---
<paste the plan/work here>
---

Task context: <brief project/task context>

Please review the subject from the <FIELD> perspective and follow the instructions in your role.
```

### 5. Collect & Synthesize Critiques

After all agents return:

1. Parse each response:
   - If response contains `PASS` and no substantive issues → mark field **PASSED**.
   - Otherwise → extract issues with severity [critical / high / medium / low] and suggested fixes.
2. Consolidate all non-pass critiques into a single adjustment set.
3. If critiques conflict, resolve based on task priorities. General priority order (adapt as needed):
   - **Security / correctness** over performance
   - **Correctness** over UX polish
   - **Maintainability** over premature optimization

### 6. Revise & Repeat

1. Adjust the plan/work to address all non-pass critiques.
2. Increment cycle counter.
3. If cycle < limit:
   - Re-spawn all agents with the **revised** subject.
   - Repeat from step 5.
4. If cycle == limit and not all passed:
   - Compile remaining unresolved issues.
   - Proceed to step 7.

### 7. Present Review Board

Before delivering the final refined plan/work to the user, present a condensed **Kitchen-Rai Review Board**:

```markdown
## Kitchen-Rai Review Board

| Field | Status | Issues Found | Fixes Applied |
|-------|--------|--------------|---------------|
| ...   | PASS   | 0            | —             |
| ...   | PASS   | 2            | ...           |
| ...   | FAIL   | 1            | —             |

**Unresolved concerns (max cycles reached):**
- ...
```

Then proceed with the original task (present plan, execute next step, etc.).

## Rules

- **Always spawn agents in parallel.** Do not run them sequentially.
- **Never ask the user during the critique cycle.** The point is automated internal review. Only ask before starting (fields/cycles) or after finishing (if max cycles reached with unresolved issues).
- **Use `AskUserQuestion` for all user interactions** within this skill.
- **If all agents pass before max cycles, stop early.** Do not run extra cycles.
- **Keep critiques actionable.** Vague complaints are useless. Every issue must have a quoted source and a fix.
- **Respect the subject's intent.** Do not rewrite the user's goals; only find defects in how they are addressed.

## Example Flow

**User:** "Plan a user authentication system for our web app."

**Claude:** Writes a plan.

**Claude (triggers kitchen-rai):**
- Fields inferred: security, performance, correctness, maintainability, scalability
- Cycle limit: 3 (default)

**Cycle 1:**
- Security agent: Finds missing rate limiting on login → suggests adding rate limiting.
- Performance agent: Finds plaintext session storage → suggests Redis-backed sessions.
- Correctness agent: Finds race condition in token refresh → suggests atomic compare-and-swap.
- Maintainability agent: PASS
- Scalability agent: PASS

**Claude revises plan** to address security, performance, and correctness issues.

**Cycle 2:**
- All agents return PASS.

**Claude presents Review Board + refined plan.**
