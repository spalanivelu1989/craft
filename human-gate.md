# Supporting Layer — ✅ Human Gate

> A person reviews and signs off between every stage. Always on, the safety rail of C.R.A.F.T.

---

## What it is

The Human Gate is a short, deliberate checkpoint between each of the five stages. Before
work moves from one stage to the next, a person looks at the deliverable and decides:
**approve, edit, or send back.**

It is the single most important practice in the framework. Skipping it is how small
misunderstandings quietly grow into finished work that solves the wrong problem.

## Why it matters

AI agents are fast and capable, but they will confidently carry a small early
misunderstanding all the way to the end. The Human Gate catches drift **while it is
still cheap to fix** — a wrong sentence in a Brief costs seconds; the same mistake
discovered in a finished build costs the whole build.

> **The principle:** claim the speed of AI agents *without* giving up human judgment on
> what matters.

## The five gates

| After stage   | Gate question                                        | Possible outcomes              |
|---------------|------------------------------------------------------|--------------------------------|
| 1. Clarify    | Does the Brief match what we actually meant?         | Approve · Edit · Re-interview  |
| 2. Record     | Does the Spec fully and correctly capture intent?    | Approve · Edit · Rewrite       |
| 3. Assemble   | Does the plan cover the Spec with no scope creep?    | Approve · Adjust · Replan      |
| 4. Forge      | (Light) Is a task blocked or asking for a decision?  | Answer · Unblock · Continue    |
| 5. Test & Tune| Does the Review Report say it's ready to ship?       | Ship · Loop back to 1 / 2 / 3  |

Gates 1, 2, 3, and 5 are **full** gates — real review before proceeding.
Gate 4 is a **light** gate by design — the human only steps in when the Builder is
blocked or needs a decision, so execution isn't constantly interrupted.

## How to run a gate well

A gate is **not** a 50-page document review. It is a focused, 2-minute check:

1. **Read the deliverable** — the Brief, Spec, Plan, or Review Report.
2. **Ask one question:** *Does this match what I actually want?*
3. **Decide:** approve it, make a quick edit, or send it back with a clear reason.
4. **Record the decision** in `STATE.md` so there's a trail.

Keep deliverables short enough to actually read in one sitting — that is part of why
CRAFT keeps the Brief to one page and tasks small.

## Who holds the gate

The gatekeeper is whoever owns the *outcome* — not necessarily a technical person. For
a marketing campaign it's the campaign owner; for a policy it's the policy owner; for
software it's the product owner. The Human Gate is what makes CRAFT safe for
non-technical teams: you don't need to understand *how* the agent works, only whether
the deliverable is right.

## Practical tips

- **Never auto-approve.** If you're rubber-stamping, the gate has stopped working.
- **Edit, don't just reject.** A small correction now beats a full loop-back later.
- **Timebox it.** Most gates take 2–5 minutes. If a gate always takes an hour, the
  deliverable is too big — shrink it.
- **Write the reason** when you send something back, so the next attempt is better.

## Red flags

- ❌ Stages flow into each other with no one signing off.
- ❌ Approvals happen without anyone actually reading the deliverable.
- ❌ The same person builds *and* approves their own work with no second look.
- ❌ Gate 4 has become heavy — the human is reviewing every single task.
- ❌ Send-backs happen with no written reason, so mistakes repeat.
