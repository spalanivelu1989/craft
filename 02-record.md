# Stage 2 — RECORD (Write the spec)

> **R** in C.R.A.F.T. · Owner role: **Strategist** · Deliverable: **Spec**

---

## Purpose

Turn the approved Brief into a precise, written **Spec** — the single source of truth
for everything that follows. The Spec is a *contract*: if a requirement is not in the
Spec, it does not get built.

## When to use

Immediately after the Brief is approved in Stage 1, and before any planning. Every
non-trivial piece of work gets a Spec.

## Inputs

- The approved **Brief** from Stage 1.
- Memory files (`CONSTITUTION.md`, `CONTEXT.md`) for rules and vocabulary.

## Process

The Strategist expands the Brief into a structured document. A good Spec contains:

1. **Requirements** — what the result must do, listed as clear statements.
2. **Scenarios** — concrete "when X happens, the result should do Y" examples,
   including edge cases and exceptions.
3. **Constraints** — limits the solution must respect (rules, budgets, tools, formats).
4. **Acceptance criteria** — a checklist that, when fully ticked, means "done."
   Each item must be observable and testable by someone other than the Builder.
5. **Open questions** — anything still unknown, flagged for resolution.

Write in plain language. Use the project's shared vocabulary from `CONTEXT.md` so
everyone — and every agent — means the same thing by the same words.

## Deliverable

A **versioned Spec file**, e.g. `specs/<feature-name>/spec.md`.
Versioning matters: when intent changes later, you update the Spec and bump the version,
so there is always one current truth.

Use [`templates/spec-template.md`](../templates/spec-template.md).

## Human gate ✅

**A person reviews and edits the Spec until it accurately describes intent.** This is
the most important review in the whole framework. The Spec becomes the contract for how
the work should behave and the source of truth your tools and AI agents rely on. Spend
real time here — it is far cheaper to fix a sentence now than a finished build later.

## Red flags (stop and fix these)

- ❌ Acceptance criteria are missing, vague, or not checkable.
- ❌ The Spec describes *how* to build rather than *what* "done" means (that's Stage 3).
- ❌ Edge cases and exceptions are absent — only the "happy path" is covered.
- ❌ The Spec contradicts a rule in `CONSTITUTION.md`.
- ❌ Open questions are left buried instead of clearly flagged.

## Inspired by

spec-kit `specify` · OpenSpec `proposal.md` + `specs/` · BMAD's PRD ·
addyosmani `spec-driven-development`.

---

**Previous:** [01 — Clarify](01-clarify.md) · **Next stage:** [03 — Assemble](03-assemble.md)
