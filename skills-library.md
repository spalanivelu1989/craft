# Supporting Layer — 🧩 Skills Library

> Reusable "how-to" modules the agent loads on demand. Always on, underneath every stage.

---

## What it is

A Skill is a small, self-contained module that teaches an agent *how* to do one
specific thing well — and can be reused across many projects. Instead of re-explaining a
procedure every time, you write it down once as a Skill and the agent loads it whenever
it's relevant.

Think of the Skills Library as your team's shared playbook: each play is written down,
named, and ready to run.

## Why it matters

- **Stop repeating yourself.** Explain a procedure once, reuse it forever.
- **Consistency.** Everyone (and every agent) does the task the same proven way.
- **Composable.** Small skills combine to handle bigger jobs.
- **Portable.** Skills are plain text — they move between projects, teams, and tools.
- **Improvable.** When a review finds a recurring mistake, fix the Skill so it never
  happens again.

## What a Skill looks like

A Skill is a folder with a main `SKILL.md` file and optional supporting files:

```
skills/
└── summarize-meeting/
    ├── SKILL.md          ← name, description, and the step-by-step procedure
    ├── scripts/          ← optional helper scripts
    ├── references/       ← optional reference material
    └── assets/           ← optional templates or examples
```

The `SKILL.md` file has a short header (the skill's **name** and a one-line
**description** of when to use it) followed by the procedure itself.

### Minimal `SKILL.md` structure

```
---
name: summarize-meeting
description: Use when turning raw meeting notes into a clear, action-focused summary.
---

# Summarize Meeting

## When to use
When you have unstructured notes and need a shareable summary with clear next steps.

## Steps
1. List the decisions made.
2. List the action items, each with an owner.
3. Note any unresolved questions.
4. Write a 3-sentence summary at the top.

## Verification
- Every action item has an owner.
- The summary is readable by someone who wasn't in the meeting.
```

## On-demand loading

A good Skills Library can hold dozens of skills without slowing anything down, because
the agent only loads a skill's full content **when that skill is actually needed**. At
rest, the agent only "sees" each skill's name and one-line description — enough to know
the skill exists and when to reach for it.

## How Skills connect to the stages

- **Clarify** can use an `interview` skill to run a consistent question set.
- **Record** can use a `write-spec` skill so every Spec has the same structure.
- **Assemble** can use a `task-breakdown` skill for consistent decomposition.
- **Forge** uses task-specific skills (e.g. `draft-policy`, `build-report`).
- **Test & Tune** can use a `review-checklist` skill for the three-layer review.

## Examples for non-technical teams

- `interview-customer` — run a structured discovery interview.
- `draft-policy` — write a clear internal policy document.
- `qa-marketing-copy` — check copy against brand and clarity rules.
- `summarize-meeting` — turn notes into an action-focused summary.
- `build-status-report` — assemble a consistent weekly status update.

## Practical tips

- **Start with three skills**, not thirty. Add skills as real needs appear.
- **Name skills by the job**, not the tool — `summarize-meeting`, not `notes-tool`.
- **Keep each skill focused** on one job. If it grows two jobs, split it.
- **Skills are plain Markdown** — anyone, technical or not, can read and edit them.
- **Feed reviews back into skills.** A recurring defect means a skill needs updating.

## Red flags

- ❌ The same instructions are pasted into prompts over and over.
- ❌ One giant "do everything" skill instead of small focused ones.
- ❌ Skills exist but are never updated when reviews expose gaps.
- ❌ Skill names describe a tool or a person instead of the job to be done.
