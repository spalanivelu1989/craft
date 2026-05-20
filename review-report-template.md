# Review Report — <Feature / Project Name>

> **C.R.A.F.T. Stage 5 — Test & Tune** · Owner: Reviewer · The validation record.
>
> _Save as `specs/<feature-name>/review-report.md`._

---

## Status

- **Date:** <YYYY-MM-DD>
- **Reviewer:** <name or agent>
- **Reviewed against Spec:** <link / version>
- **Overall recommendation:** ☐ **Ship** ☐ **Loop back**

---

## Layer 1 — Function: *Does it work?*

**Verdict:** ☐ PASS ☐ CONCERNS ☐ FAIL

_What was tested, how, and the evidence. Show it works — don't just assert it._

| Check | Method | Result | Evidence |
|-------|--------|--------|----------|
| <...> | <test / QA> | Pass/Fail | <link or note> |

---

## Layer 2 — Quality: *Is it clean?*

**Verdict:** ☐ PASS ☐ CONCERNS ☐ FAIL

_Clarity, simplicity, maintainability, and safety/security where relevant. Note whether
a second opinion (different reviewer or model) was used._

- Clarity / simplicity: <...>
- Unnecessary complexity removed: <...>
- Security / safety (if applicable): <...>
- Second opinion used: ☐ Yes ☐ No — <by whom>

---

## Layer 3 — Alignment: *Does it match the Spec?*

**Verdict:** ☐ PASS ☐ CONCERNS ☐ FAIL

_Check the result against every acceptance criterion. Detect drift in both directions._

| Acceptance criterion | Met? | Note |
|----------------------|------|------|
| AC1 | ☐ Yes ☐ No | <...> |
| AC2 | ☐ Yes ☐ No | <...> |
| AC3 | ☐ Yes ☐ No | <...> |

**Drift found:**
- Built but not in Spec: <...> _(or "none")_
- In Spec but missing: <...> _(or "none")_
- **Spec updated to reflect changed intent?** ☐ Yes (new version <...>) ☐ Not needed

---

## Issues by severity

| Severity | Issue | Recommended action |
|----------|-------|--------------------|
| Critical | <...> | <...> |
| Major    | <...> | <...> |
| Minor    | <...> | <...> |

_Critical or Major issues mean the work should **not** ship — loop back._

---

## Recommendation

☐ **Ship** — all layers PASS (or only minor, accepted CONCERNS).

☐ **Loop back to:**
- ☐ Stage 1 — Clarify (wrong problem understood)
- ☐ Stage 2 — Record (Spec was incomplete or wrong)
- ☐ Stage 3 — Assemble (plan or tasks were flawed)

---

## Learnings

_Write what you learned this round into `LEARNINGS.md` — copy the key points here too._

- <Learning 1>
- <Learning 2>

---

## Human Gate ✅

**Final sign-off:** a person reads this report and makes the call — ship or loop back.

- **Decision:** <Ship / Loop back to Stage __>
- **Decided by / date:** <name> / <YYYY-MM-DD>
