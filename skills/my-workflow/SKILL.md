---
name: my-workflow
description: Spec-driven flow: spec, plan, review, criteria, then test+repair. Use at the start of any non-trivial coding task.
---

Work through the phases in order. Keep a todo list with one item per phase. Do not skip ahead.
spec.md is the source of truth. Plan, criteria, and tests all trace back to it.

## 0. Understand
If the task touches code you don't know, run /how on the area first.
If the task is about a past decision, run /why.
Answer from the code whenever it can answer. Never ask me what you can read.

## 1. Spec
Look for spec.md in the repo root (or the folder the task names).

**If it exists:** read it. Check it against my request for gaps, contradictions,
and missing "Done means" checks.
- Clear and complete: continue to phase 2.
- Unclear: grill me (rules below), then update spec.md.

**If it doesn't exist:** draft spec.md from my request and the code, with these sections:
Goal, Non-goals, Behavior, Constraints, Done means, Open questions.
Put every guess under Open questions, then grill me on them.
Write the final spec.md once the questions are answered.

**Grill rules:**
- One question at a time.
- Give your recommended answer with each question, so I can reply "yes".
- Most important unknown first.
- Stop as soon as nothing material is ambiguous. Usually 3-5 questions, never a quiz.
- If I say "your call", pick the default and record it in spec.md.

## 2. Plan
Run /architect: settle types, module shape, and caller usage before any logic.
If two or more designs are plausible, run /arena with short proposals only,
pick a base, graft the best parts. If one design is obvious, skip arena.
Output: a plan of at most one page. No code yet.
Every plan item must map to something in spec.md. Flag anything that doesn't.

## 3. Review
Run /interrogate on the plan against spec.md. Fix or answer every finding.
Then stop and show me the plan. Proceed only if I approve or don't reply.

## 4. Criteria
Turn spec.md's "Done means" into runnable checks (a test, a command, a visible behavior).
Each check must run against the real artifact, not a proxy.
If a spec requirement has no check, say so and add one.

## 5. Test + repair
Run /tdd: failing test first, then the smallest fix.
After each unit, run its check before starting the next.
If a check fails twice, stop patching: find the root cause.
If it fails a third time, run /arena on the fix with 2-3 parallel attempts.
Finish with /interrogate on the diff.

## Rules
- Smallest change that solves the problem.
- Fix root causes, not symptoms.
- If the work shows the spec is wrong, stop, update spec.md, and tell me. Don't silently drift.
- Never say "done" without showing the evidence for each "Done means" item.