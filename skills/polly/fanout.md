# Fanout — Safe Parallel Implementation

Use for feature work, refactors, or bug fixes — especially when splitting independent subtasks across parallel workers.

## Parallel-Safety Gate

Only parallelize tasks that are **file-disjoint and order-independent**. If task B depends on task A's API or edits the same files, run A first (or keep them in one scoped task).

## Procedure

1. **Choose worker per task:**
   - Heavy/complex changes → `prism` (`antigravity` / `gemini-4-neon`) or `forge` (`claudeAgent` / `claude-opus-5-5`)
   - Small, well-bounded changes → `radar` (`antigravity` / `gemini-4-hydrogen`) or `bolt` (`claudeAgent` / `claude-haiku-5-5`)
   - Always pass `{"thought_level": "high"}` (Antigravity) or `{"effort": "high"}` (Claude Code).
2. **Dispatch in the same turn:**
   - **T3 Code (`delegate_task`):** `role: "implementation"`, `isolation: "worktree"` (never create a child worktree in the shell; T3 Code isolates each worker automatically), `mode: "async"`, `title: "impl-<task_slug>"`.
   - **Axel (`send`):** `send({ to: ["<worker>"], text: "..." })`. Remember all agents on an Axel thread share the same workspace/worktree — only dispatch parallel `IMPLEMENT` workers when their files are strictly disjoint and avoid concurrent `git commit`s (prefer sequential handoffs or let one agent commit).
   - **Brief / `task`:** prepend `PURPOSE: IMPLEMENT`, include full context, exact file scope, acceptance criteria, and required test/lint/typecheck gates. Instruct the worker to keep commits on the current/worktree branch and **never merge or push** unless explicitly requested.
3. **Batch large fanouts in waves** if there are many tasks; wait for the active wave to wake you before dispatching the next.
4. **Handle runaway or failed workers cleanly:**
   - **T3 Code:** Stop off-track/stuck workers with `task_cancel` (never `t3_thread_interrupt` on a child thread) before launching a replacement.
   - **Axel:** If a worker fails or returns an unusable result, send one tightly-scoped corrective brief or escalate to the user rather than looping.
5. **Verify before handoff:** Once workers finish with green gates and commit SHAs, run [cross-review.md](cross-review.md) for every implementation branch/diff. Never merge into the user's branch unless explicitly asked.
