# Stage 5 — TEST & TUNE (Validate + iterate)

> **T** in C.R.A.F.T. · Owner role: **Reviewer** · Deliverable: **Review Report**

---

## Purpose

Confirm the work is correct, clean, and faithful to the Spec — then either ship it or
loop back with everything you learned. Test & Tune is what separates "looks done" from
"is done."

## When to use

After the Builder finishes the Task list in Stage 4. Also run a lighter pass after any
significant change.

## Inputs

- The **working artifacts** from Stage 4.
- The approved **Spec** from Stage 2 (the contract to check against).
- The **Tasks** list from Stage 3 (to confirm every item is truly complete).

## Process — three layers of review

The Reviewer runs all three layers and records the result of each.

### Layer 1 — Function: *Does it work?*
- Run tests, manual QA, and trials.
- Collect **evidence**, not claims — show that it works, don't just assert it.

### Layer 2 — Quality: *Is it clean?*
- Review the work for clarity, simplicity, and maintainability.
- Remove unnecessary complexity.
- Check security and safety where relevant.
- Optionally get a **second opinion** — a different reviewer or a different AI model —
  for high-stakes work.

### Layer 3 — Alignment: *Does it match the Spec?*
- Compare the result against every acceptance criterion in the Spec.
- Detect **drift** — anything built that the Spec didn't ask for, or anything the Spec
  asked for that's missing.
- If intent legitimately changed during the build, **update the Spec** and note it.

Each layer gets a verdict: **PASS**, **CONCERNS**, or **FAIL**.

## Deliverable

A **Review Report** containing the three verdicts, the evidence, a list of issues by
severity, and a recommendation. Plus an **updated Spec** if intent shifted during Forge.

Use [`templates/review-report-template.md`](../templates/review-report-template.md).

## Human gate ✅

**The final decision point.** A person reads the Review Report and chooses one of:

- **Ship it** — all layers PASS (or only minor, accepted CONCERNS). Done. ✅
- **Loop back** — a layer is FAIL or has serious CONCERNS. Return to Stage 1, 2, or 3:
  - Wrong problem understood → back to **Clarify**.
  - Spec was incomplete or wrong → back to **Record**.
  - Plan or tasks were flawed → back to **Assemble**.

Whichever path: **record the learnings** in `LEARNINGS.md` so the next pass — and the
next project — is faster and avoids the same mistake.

## Red flags (stop and fix these)

- ❌ "It works" asserted with no evidence behind it.
- ❌ Only Layer 1 was run — quality and alignment skipped.
- ❌ Drift found but the Spec was never updated to reflect reality.
- ❌ The work shipped despite a FAIL because of time pressure.
- ❌ The loop happened but no learnings were written down — the lesson is lost.

## Inspired by

superpowers' two-stage review · addyosmani `code-review-and-quality` ·
gstack `/review` + `/qa` + `/codex` (cross-model second opinion) ·
BMAD `check-implementation-readiness` (PASS/CONCERNS/FAIL) · OpenSpec `verify`.

---

**Previous:** [04 — Forge](04-forge.md) · **Loop back to:** [01 — Clarify](01-clarify.md)
