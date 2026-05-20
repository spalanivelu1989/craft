# The C.R.A.F.T. Framework

> A simple, modular, reusable AI agent workflow for everyone — technical and non-technical.

C.R.A.F.T. is a five-stage lifecycle for getting work done with AI agents. It turns a
rough idea into a finished, validated result by moving through five clear steps, with a
human signing off between each one.

It works for **coding**, **business processes**, **marketing campaigns**, and
**enterprise automation** — the stages are the same, only the deliverables change.

---

## The five stages

| # | Stage | Nickname | Question it answers |
|---|-------------|------------|--------------------------------------|
| 1 | **C**larify | Frame      | What are we really trying to do?     |
| 2 | **R**ecord  | Spec       | What exactly does "done" look like?  |
| 3 | **A**ssemble| Plan       | How will we build it, step by step?  |
| 4 | **F**orge   | Execute    | Build it, one task at a time.        |
| 5 | **T**est    | Tune       | Does it work, and what did we learn? |

```
 ┌──────────┐   ┌──────────┐   ┌──────────────┐   ┌──────────┐   ┌──────────┐
 │ 1.CLARIFY│ → │ 2.RECORD │ → │  3.ASSEMBLE  │ → │ 4.FORGE  │ → │ 5.TEST   │
 │  (Frame) │   │  (Spec)  │   │  (Plan)      │   │ (Execute)│   │ & TUNE   │
 └──────────┘   └──────────┘   └──────────────┘   └──────────┘   │(Validate/│
      ▲                                                          │ Iterate) │
      └──────────────────────────────────────────────────────────┴──────────┘
                          (loop back to refine)
```

Stage 5 either ships the work **or** loops back to Stage 1, 2, or 3 — with everything
you learned written down so the next pass is faster.

---

## Three always-on supporting layers

These run underneath **every** stage. They are not steps — they are foundations.

- **Memory** — the project's DNA, decisions, and learnings. See
  [`supporting-layers/memory.md`](supporting-layers/memory.md).
- **Skills Library** — reusable "how-to" modules the agent can load on demand. See
  [`supporting-layers/skills-library.md`](supporting-layers/skills-library.md).
- **Human Gate** — a person reviews and signs off between every stage. See
  [`supporting-layers/human-gate.md`](supporting-layers/human-gate.md).

---

## The five roles

A small, named cast. Each role owns one stage. They can be five different AI agents,
five "personas" of one agent, or five hats worn by one person.

| Role          | Owns stage      | In one line                                  |
|---------------|-----------------|-----------------------------------------------|
| Interviewer   | 1 — Clarify     | Asks sharp questions, writes the Brief.       |
| Strategist    | 2 — Record      | Turns the Brief into a precise Spec.          |
| Planner       | 3 — Assemble    | Breaks the Spec into a Design + Task list.    |
| Builder       | 4 — Forge       | Executes each task and saves progress.        |
| Reviewer      | 5 — Test & Tune | Checks function, quality, and alignment.      |

Full details: [`roles/roles.md`](roles/roles.md).

---

## Folder structure

```
craft-framework/
├── README.md                    ← you are here
├── 00-overview.md               ← the framework on one page
├── stages/
│   ├── 01-clarify.md
│   ├── 02-record.md
│   ├── 03-assemble.md
│   ├── 04-forge.md
│   └── 05-test-and-tune.md
├── roles/
│   └── roles.md
├── supporting-layers/
│   ├── memory.md
│   ├── skills-library.md
│   └── human-gate.md
└── templates/
    ├── brief-template.md
    ├── spec-template.md
    ├── plan-template.md
    ├── tasks-template.md
    └── review-report-template.md
```

---

## Quick start

1. **Set up Memory.** Copy the Memory layer files into your project (a `CONSTITUTION.md`
   and a `CONTEXT.md` are enough to begin). See `supporting-layers/memory.md`.
2. **Pick one piece of work.** Don't boil the ocean — choose a single small project.
3. **Run the five stages in order.** Use the matching template for each stage:
   Brief → Spec → Plan + Tasks → (build) → Review Report.
4. **Honor the Human Gate.** Don't move to the next stage until a person approves the
   current deliverable. This is the single most important rule.
5. **Loop and improve.** When Stage 5 finds gaps, write them into `LEARNINGS.md` and
   loop back. Each pass gets faster.

---

## The golden rules

1. **Never skip Clarify.** A vague start guarantees a vague finish.
2. **The Spec is the contract.** If it isn't in the Spec, it doesn't get built.
3. **Small tasks win.** If a task takes more than ~5 minutes to describe, split it.
4. **A human signs off between stages.** Always. No exceptions.
5. **Write down what you learn.** Memory is what makes the next project cheaper.
