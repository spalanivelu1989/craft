# Supporting Layer — 🧠 Memory

> Project DNA, decisions, and learnings. Always on, underneath every stage.

---

## What it is

Memory is a small set of stable text files that travel with the project. They give
every role — and every AI agent — a consistent, shared understanding so you never have
to re-explain the basics. Memory is the difference between an agent that "forgets"
every session and one that gets steadily smarter about *your* project.

## The four Memory files

| File              | Holds                                   | Changes how often |
|-------------------|------------------------------------------|-------------------|
| `CONSTITUTION.md` | Immutable rules and standards            | Rarely            |
| `CONTEXT.md`      | Shared vocabulary and background         | Occasionally      |
| `STATE.md`        | Where the project is right now           | Constantly        |
| `LEARNINGS.md`    | Patterns, pitfalls, and preferences found| After each loop   |

### `CONSTITUTION.md` — the rules
The handful of principles the project will never break. Keep it short — about five
rules. Examples: "Always favor the simplest solution that works." · "Never ship without
a Review Report." · "Plain language over jargon." Every stage must respect it.

### `CONTEXT.md` — the shared language
The vocabulary, background, and definitions specific to this project. When the human
and the agent use the same words for the same things, misunderstandings drop sharply
and work goes faster. Define your key terms here once.

### `STATE.md` — the current position
A running log of where things stand: what's done, what's in progress, what's next, and
recent decisions. Update it as you go so anyone — or any fresh agent session — can pick
up exactly where the last one left off.

### `LEARNINGS.md` — the growing wisdom
Every time Stage 5 sends you back through the loop, write down *why* and *what you'd do
differently*. Over time this becomes the most valuable file you own: it makes each new
project cheaper than the last.

## How Memory connects to the stages

- **Clarify** reads `CONSTITUTION.md` and `CONTEXT.md` to frame the problem correctly.
- **Record** uses `CONTEXT.md` vocabulary so the Spec is unambiguous.
- **Assemble** respects `CONSTITUTION.md` rules when designing the plan.
- **Forge** updates `STATE.md` after each task.
- **Test & Tune** writes new entries into `LEARNINGS.md` on every loop-back.

## Practical tips

- **Start tiny.** A `CONSTITUTION.md` and a `CONTEXT.md` are enough to begin. Add the
  others as the project grows.
- **Tell the agent to read them.** Begin work with: *"Read CONSTITUTION.md and
  CONTEXT.md before answering."* This one habit removes most misalignment.
- **Keep files short.** Memory works because it's quick to read. Long files get ignored.
- **Treat Memory as living.** It is meant to be edited. Stale Memory is worse than none.

## Red flags

- ❌ The same context gets re-explained to the agent every session.
- ❌ `LEARNINGS.md` is empty after several loops — lessons are being lost.
- ❌ Memory files have grown into long documents nobody reads.
- ❌ A decision was made but never recorded in `STATE.md`.
