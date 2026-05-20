# Stage 3 — ASSEMBLE (Plan + decompose)

> **A** in C.R.A.F.T. · Owner role: **Planner** · Deliverable: **Plan + Tasks**

---

## Purpose

Translate the approved Spec into an actionable build plan. Assemble answers *how* the
work will be done and breaks it into small, ordered pieces that can be executed
reliably — and, where possible, in parallel.

## When to use

After the Spec is approved in Stage 2, and before any building starts.

## Inputs

- The approved, versioned **Spec** from Stage 2.
- Memory files for standards, tools, and constraints.

## Process

The Planner produces **two artifacts**:

### 1. The Design doc — *the how*

- The overall approach and structure.
- Dependencies (what relies on what).
- Named tools, systems, or integrations to be used.
- Risks and how each will be handled.
- Key decisions, with a one-line reason for each.

### 2. The Tasks checklist — *the steps*

- Break the work into **small units** — each one ~2–5 minutes to describe, with a
  clear, single outcome.
- Give every task a dependency order (what must come before it).
- Mark tasks that can run **in parallel** (e.g. with a `[P]` tag) so independent work
  isn't needlessly serialized.
- Each task names its expected output and how to tell it's complete.

> **Rule of thumb:** if a task is hard to describe in a sentence or two, it is too big.
> Split it until each piece is obvious.

## Deliverable

Two files:

- `plan.md` — the Design doc. Template: [`templates/plan-template.md`](../templates/plan-template.md)
- `tasks.md` — the Tasks checklist. Template: [`templates/tasks-template.md`](../templates/tasks-template.md)

## Human gate ✅

**A person approves the plan and confirms scope.** Check three things: (1) every Spec
requirement is covered by at least one task, (2) no tasks add scope the Spec never
asked for, (3) the task sizes look small enough to execute cleanly. Approve, then move
to Forge.

## Red flags (stop and fix these)

- ❌ A Spec requirement has no matching task — coverage gap.
- ❌ A task exists that no Spec requirement justifies — scope creep.
- ❌ Tasks are large and vague ("build the backend") instead of small and specific.
- ❌ No dependency order — everything looks like step one.
- ❌ Independent tasks aren't marked parallel, so the build will crawl.

## Inspired by

spec-kit `plan` + `tasks` · BMAD's Architecture + Epics & Stories ·
claude-task-master `parse-prd` · gsd-build `plan-phase`.

---

**Previous:** [02 — Record](02-record.md) · **Next stage:** [04 — Forge](04-forge.md)
