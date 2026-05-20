# Stage 4 — FORGE (Execute)

> **F** in C.R.A.F.T. · Owner role: **Builder** · Deliverable: **Working artifacts**

---

## Purpose

Do the work. The Builder executes the Task list one item at a time (or in parallel
waves where tasks are independent), producing the actual result the Spec describes.

## When to use

After the Plan and Tasks are approved in Stage 3.

## Inputs

- The approved `plan.md` and `tasks.md` from Stage 3.
- The Spec, for reference on what "correct" means.
- Memory files and the Skills Library for reusable procedures.

## Process

1. **Take the next task** from the checklist that has no unmet dependencies.
2. **Work in fresh or focused context.** Give each task a clean slate so the agent
   isn't distracted by unrelated earlier work. This avoids *context rot* — the quality
   drop that happens when an agent's working memory gets cluttered.
3. **Execute the task** to its defined outcome — and nothing more. Make only the
   changes the task calls for (surgical changes, not speculative extras).
4. **Run checks after the task.** Test or verify the small piece before moving on.
5. **Save / commit atomically.** Each completed task is saved as its own discrete unit
   so progress is never lost and any step can be traced or undone.
6. **Mark the task done** and repeat. Independent tasks can run as parallel waves.

> **Principle:** small task → execute → check → save → next. Never let unverified work
> pile up.

## Deliverable

**Working artifacts** — the real output, whatever its form:

- code and tests, **or**
- documents, slides, or content, **or**
- a configured workflow or automation, **or**
- a dataset or report.

Each task's output is saved as its own atomic unit (e.g. a commit, a versioned file).

## Human gate ✅

**Light by design.** During Forge the human only steps in when a task **asks for
clarification** or is **blocked**. If a task hits an unforeseen question, the Builder
pauses and asks rather than guessing. Otherwise, execution runs without interruption —
the heavy review is saved for Stage 5.

## Red flags (stop and fix these)

- ❌ The Builder changed things no task asked for (silent scope creep).
- ❌ Many tasks marked done with no checks run along the way.
- ❌ Progress saved in one giant lump instead of per-task — hard to trace or roll back.
- ❌ The Builder guessed past an ambiguity instead of pausing to ask.
- ❌ One long unbroken session — context is rotting; reset between tasks.

## Inspired by

superpowers `subagent-driven-development` · gsd-build parallel `execute-phase` ·
spec-kit `implement` · BMAD's Dev Story cycle.

---

**Previous:** [03 — Assemble](03-assemble.md) · **Next stage:** [05 — Test & Tune](05-test-and-tune.md)
