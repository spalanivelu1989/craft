# The Five Roles

C.R.A.F.T. is run by a small, named cast of five roles. Each role owns exactly one
stage. Keeping the cast small keeps the workflow simple to learn and easy to delegate.

**A role can be:**
- a separate AI agent (true multi-agent setup), **or**
- a "persona" the same AI agent switches into per stage, **or**
- a hat that a single human team member wears.

The framework works the same way regardless — what matters is that each stage has a
clear owner and a clear handoff.

---

## Role summary

| Role        | Owns stage      | Hands off        | Receives         |
|-------------|-----------------|------------------|------------------|
| Interviewer | 1 — Clarify     | Brief            | A raw idea       |
| Strategist  | 2 — Record      | Spec             | The Brief        |
| Planner     | 3 — Assemble    | Plan + Tasks     | The Spec         |
| Builder     | 4 — Forge       | Working artifacts| Plan + Tasks     |
| Reviewer    | 5 — Test & Tune | Review Report    | Artifacts + Spec |

Each handoff passes through a **Human Gate** — see
[`../supporting-layers/human-gate.md`](../supporting-layers/human-gate.md).

---

## 1. Interviewer — *owns Clarify*

**Job:** Ask sharp questions, push back on vague framing, and write the Brief.

- Runs a short 5–10 question interview to surface real intent.
- Challenges assumptions politely; presents alternatives when a request is ambiguous.
- Stops and asks rather than guessing.
- **Produces:** a one-page Brief.
- **Mindset:** "I don't build. I make sure we're solving the right problem."

## 2. Strategist — *owns Record*

**Job:** Translate the Brief into a precise written Spec with explicit acceptance
criteria.

- Expands the Brief into requirements, scenarios, constraints, and a checkable
  definition of "done."
- Uses the project's shared vocabulary so words mean one thing to everyone.
- Flags open questions instead of hiding them.
- **Produces:** a versioned Spec.
- **Mindset:** "If it isn't written here, it doesn't get built."

## 3. Planner — *owns Assemble*

**Job:** Decompose the Spec into a Design plus a Task list with dependencies and
parallel markers.

- Designs the *how*: approach, dependencies, tools, risks.
- Breaks work into small (~2–5 minute) tasks with a clear order.
- Marks independent tasks so they can run in parallel.
- Ensures every Spec requirement maps to at least one task — and nothing extra sneaks in.
- **Produces:** `plan.md` + `tasks.md`.
- **Mindset:** "Small, ordered, traceable. No surprises during the build."

## 4. Builder — *owns Forge*

**Job:** Execute each task atomically, checking and saving after every unit.

- Takes one ready task at a time; works in fresh, focused context.
- Makes only the changes the task calls for — surgical, not speculative.
- Runs a check after each task; saves each result as its own atomic unit.
- Pauses to ask if a task is blocked or ambiguous.
- **Produces:** working artifacts.
- **Mindset:** "One task, done well and saved, then the next."

## 5. Reviewer — *owns Test & Tune*

**Job:** Run the three review layers — Function, Quality, Alignment — and produce a
report.

- **Function:** does it work? (evidence, not claims)
- **Quality:** is it clean, simple, safe?
- **Alignment:** does it match the Spec? (drift detection)
- Gives each layer a PASS / CONCERNS / FAIL verdict and recommends ship or loop-back.
- **Produces:** a Review Report (and an updated Spec if intent changed).
- **Mindset:** "Looks done isn't done. Prove it."

---

## Why the cast is small

Large agent libraries exist (some with 100+ specialists), but for most teams — and
especially non-technical ones — **five clear roles beat fifty fuzzy ones.** A small cast
is easy to remember, easy to hand off between, and easy to scale up later by splitting a
role into specialists only when a real need appears.
