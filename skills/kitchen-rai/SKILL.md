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

### 0. Initialize Output Directory

Before starting critiques, set up the recording directory.

1. Generate folder name: `<task-slug>-<timestamp>` (e.g., `auth-api-20260524-143022`).
2. Target path: `./kitchen-rai-critics/<name>/`.
3. Check if the folder already exists:
   - If yes: use `AskUserQuestion` to ask:
     - **Continue** from last existing cycle (resume with last `plan-after.md`).
     - **Start from scratch** (overwrite existing folder).
     - **Continue from specific cycle** (ask which cycle number, then load that cycle's `plan-after.md`).
   - If no: create the folder.
4. Inside `<name>/`, create `cycle-1/`, `cycle-2/`, etc. as needed.
5. Inside each `cycle-N/`, create a `shared/` subfolder for agent-discovered facts.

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

Infer 3-5 relevant critique dimensions from the task context.

1. **Read `references/field-guide.md`** for the complete task-type-to-fields mapping and field descriptions. Use the field descriptions when constructing agent prompts.
2. If the file is unreadable or missing, fall back to the baseline examples below and general context inference.

**Baseline examples (quick reference):**
- Web app / API → security, performance, correctness, maintainability, scalability
- Data pipeline → correctness, performance, scalability, ops
- Writing / content → clarity, accuracy, tone, structure, accessibility
- IMRD research → methodology, reproducibility, statistical_rigor, clarity, ethics, novelty, limitations

- If user explicitly lists fields, use those.
- If context is too vague to infer fields, use `AskUserQuestion` to ask: "Which aspects should the critique board focus on?"

### 3.5. Prepare Shared Context

Before spawning agents for cycle N:

1. If N == 1: `shared/` is empty. No history.
2. If N > 1:
   - Main Claude reads all `shared/` files from previous cycles (skip any `merged-history.md` to avoid recursion).
   - Synthesizes a concise `merged-history.md` into the current cycle's `shared/` folder.
   - Format for `merged-history.md`: structured sections (Source, Facts, Notes), timestamped, factual only.
3. The merged history gives agents a single file to check before exploring.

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

Shared Context:
- Current cycle shared folder: ./kitchen-rai-critics/<name>/cycle-<N>/shared/
- Previous cycle critique result: ../cycle-<N-1>/cycle-<N-1>-<field>.md (if N > 1)
- Merged history summary: ./kitchen-rai-critics/<name>/cycle-<N>/shared/merged-history.md (if N > 1)

Before exploring any repo, web, or external source, check the shared/ folder for existing context. Only explore new topics not already covered. When you discover facts relevant to your critique, write a concise summary to `./kitchen-rai-critics/<name>/cycle-<N>/shared/<field>-<topic>.md` following the structured sections format (Source, Facts, Notes). Write facts only — no critiques or opinions.

Please review the subject from the <FIELD> perspective and follow the instructions in your role.
```

### 5. Collect & Synthesize Critiques

After all agents return:

1. Parse each response:
   - If response contains `PASS` and no substantive issues → mark field **PASSED**.
   - Otherwise → extract issues with severity [critical / high / medium / low] and suggested fixes.
2. After all agents finish, check the current cycle's `shared/` folder for any new `<field>-<topic>.md` files agents wrote during exploration.
3. For each agent, write a structured summary to `./kitchen-rai-critics/<name>/cycle-<N>/cycle-<N>-<field>.md`:
   ```markdown
   ## <Field> Critique — Cycle <N>

   **Status:** PASS / FAIL

   **Issues Found:**
   - [severity] <issue description>
     - Fix: <actionable suggestion>

   **Suggested Fixes:**
   - ...
   ```
4. Consolidate all non-pass critiques into a single adjustment set.
5. If critiques conflict, resolve based on task priorities. General priority order (adapt as needed):
   - **Security / correctness** over performance
   - **Correctness** over UX polish
   - **Maintainability** over premature optimization

### 6. Revise & Repeat

1. At the start of the cycle, save the current subject as `plan-before.md` in `./kitchen-rai-critics/<name>/cycle-<N>/`.
2. Adjust the plan/work to address all non-pass critiques.
3. After revising, save the updated subject as `plan-after.md` in the same cycle folder.
4. Increment cycle counter.
5. If cycle < limit:
   - Re-spawn all agents with the **revised** subject.
   - Repeat from step 5.
6. If cycle == limit and not all passed:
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

After completing the final Review Board in chat, save it as `review-board.md` in `./kitchen-rai-critics/<name>/`.

### 8. Cleanup

After the main task implementation is complete:

1. Ask the user: `Keep or remove the critique folder ./kitchen-rai-critics/<name>/?` with explicit choices:
   - **Keep** — retain the folder for future reference.
   - **Remove** — delete the folder.
2. If user chooses **Remove**, confirm once more, then use `rm -rf ./kitchen-rai-critics/<name>/` (or equivalent).

## Rules

- **Always spawn agents in parallel.** Do not run them sequentially.
- **Never ask the user during the critique cycle.** The point is automated internal review. Only ask before starting (fields/cycles) or after finishing (if max cycles reached with unresolved issues).
- **Use `AskUserQuestion` for all user interactions** within this skill.
- **If all agents pass before max cycles, stop early.** Do not run extra cycles.
- **Keep critiques actionable.** Vague complaints are useless. Every issue must have a quoted source and a fix.
- **Agents write facts to shared/.** If an agent explores the repo, web, or external sources, they must summarize findings as factual context files in the current cycle's `shared/` folder.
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
