# Tasks — <Feature / Project Name>

> **C.R.A.F.T. Stage 3 — Assemble** · Owner: Planner · The execution checklist.
>
> _Pairs with `plan.md`. Save as `specs/<feature-name>/tasks.md`._

---

## How to read this list

- Each task is **small** — about 2–5 minutes to describe, one clear outcome.
- **Order** column = dependency order. Higher-numbered tasks may depend on lower ones.
- **`[P]`** in the Parallel column = this task can run **in parallel** with other `[P]`
  tasks in the same wave (no dependency between them).
- The Builder works one task at a time (or one parallel wave at a time), checks the
  result, saves it atomically, then ticks the box.

---

## Status

- **Date:** <YYYY-MM-DD>
- **Planner:** <name or agent>
- **Gate status:** ☐ Draft ☐ Under review ☐ **Approved**

---

## Task list

| ☐ | ID | Order | Task | Depends on | Parallel | Spec ref | Done means |
|---|----|-------|------|------------|----------|----------|------------|
| ☐ | T1 | 1 | <...> | — | | R1 | <observable outcome> |
| ☐ | T2 | 2 | <...> | T1 | `[P]` | R1 | <observable outcome> |
| ☐ | T3 | 2 | <...> | T1 | `[P]` | R2 | <observable outcome> |
| ☐ | T4 | 3 | <...> | T2, T3 | | R3 | <observable outcome> |

_Add rows as needed. Every task must reference at least one Spec requirement._

---

## Parallel waves (optional summary)

_Group tasks that can run together to speed up Forge._

- **Wave 1:** T1
- **Wave 2:** T2, T3  *(parallel)*
- **Wave 3:** T4

---

## Coverage check

_Every Spec requirement should appear in the "Spec ref" column at least once._

- [ ] R1 covered
- [ ] R2 covered
- [ ] R3 covered

---

## Human Gate ✅

**Approve when:** task sizes are small, the order is sound, parallel tasks are truly
independent, and every Spec requirement is covered with nothing extra added.

**Next:** Stage 4 — Forge. The Builder executes these tasks.
