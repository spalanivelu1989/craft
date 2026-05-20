# Stage 1 — CLARIFY (Frame the problem)

> **C** in C.R.A.F.T. · Owner role: **Interviewer** · Deliverable: **Brief**

---

## Purpose

Surface the *real* intent behind a request before any work begins. Most AI projects
fail not because the agent is weak, but because the goal was vague. Clarify replaces a
fuzzy idea with a sharp, agreed understanding.

## When to use

At the very start of **every** piece of work — even when the idea "seems obvious."
Especially when the request is one sentence long, uses words like *"just"* or
*"simple"*, or comes from someone other than the person who will do the work.

## Inputs

- A raw idea, request, or problem statement (often a single sentence).
- Relevant Memory files, if they exist (`CONSTITUTION.md`, `CONTEXT.md`).

## Process

The Interviewer runs a short interview — about **5 to 10 questions** — and pushes back
on vague framing. Recommended question areas:

1. **Problem** — What is the actual problem? Who feels it, and how often?
2. **Audience** — Who is this for? Who will use or be affected by the result?
3. **Success** — How will we know it worked? What does "done" look like?
4. **Constraints** — What are the limits? Budget, time, tools, rules, must-nots.
5. **Out of scope** — What are we deliberately *not* doing right now?
6. **Prior art** — Has this been tried before? What happened?
7. **Risks** — What could go wrong, or make this harder than it looks?

The Interviewer should **stop and ask** rather than guess, present multiple
interpretations when the request is ambiguous, and challenge assumptions politely.

## Deliverable

A **one-page Brief** containing:

- The problem, stated plainly.
- Who it is for.
- What success looks like (concrete and observable).
- What is explicitly out of scope.

Use [`templates/brief-template.md`](../templates/brief-template.md).

## Human gate ✅

**A person approves the Brief.** Read it back: does it match what you actually meant?
Edit until yes. Do not move to Stage 2 until the Brief is approved.

## Red flags (stop and fix these)

- ❌ The agent started planning or building during this stage.
- ❌ "Success" is described in vague words ("better", "faster") with no measure.
- ❌ Nothing is listed as out of scope — scope is unbounded.
- ❌ The Brief is longer than one page — it's a Spec in disguise; trim it.

## Inspired by

gstack `/office-hours` · mattpocock `/grill-me` · addyosmani `interview-me` ·
superpowers `brainstorming` · BMAD's Analyst role.

---

**Next stage:** [02 — Record](02-record.md)
