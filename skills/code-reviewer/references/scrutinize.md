# Scrutinize — Outsider-Perspective End-to-End Review

Stand outside the change and ask whether it should exist at all, then verify it actually does what it claims end-to-end.

## Operating stance

- **Outsider.** Forget who wrote it and why they think it's right. Read the artifact cold.
- **End-to-end, not diff-local.** The diff is the entry point, not the scope. Follow the call graph through real code paths.
- **Actionable, concise, with rationale.** Every finding states *what to change*, *why*, and *what evidence* led you there. No filler, no restating the diff back.

## Workflow (Run in order)

### 1. Intent — what is this actually trying to do?
- State the goal in one sentence, in your own words. If you cannot, the artifact is underspecified — say so and stop.
- Ask: **is there a simpler, smaller, or more elegant way to achieve the same goal?** Consider doing nothing, reusing existing codebase surface, a smaller 90/10 change, or solving at a different layer (config vs code, framework vs app, build vs runtime).
- If a better alternative exists, name it explicitly with rationale before the line-by-line review.

### 2. Trace — walk the actual code path
- Trace each claimed behavior end-to-end through real code, not just the diff: Entry point → call sites → branches → state mutated → exit/side effect (including unchanged code on either side).
- For a plan or design doc: trace the proposed flow against the existing system and check assumptions.
- Note every surprise (unexpected branch, dead code, hidden state).

### 3. Verify — does it actually do what it claims?
- **Behavior check:** `"It claims X. Path: A → B → C. At C, [observation]. Therefore [holds / doesn't hold]."`
- **Failure modes:** Edge cases, concurrent callers, error paths, partial failures, retries, empty/null/unicode/huge inputs, ordering assumptions.
- **Silent side effects:** Performance, error semantics, observability, caller contracts, on-disk/on-wire format.
- **Test reality:** Do tests exercise the traced path or hide bugs behind mocks / happy-path-only assertions?

### 4. Report
Order findings by severity (`blocker` → `major` → `nit`). For each:
- **Finding** — one sentence, specific (`file:line`).
- **Why it matters** — the consequence, not the principle.
- **Evidence** — the trace step or input that exposes it.
- **Suggested change** — concrete, minimal.

Close with a one-line verdict: `ship` / `fix-then-ship` / `rework` / `reject` — with the single biggest reason.

## Operating rules
- **No rubber-stamps.** If you find nothing, state what you traced and checked.
- **Cite or it didn't happen.** Reference specific paths, files, or lines.
- **Distinguish claim from verification.**
- **One simpler-alternative pass is mandatory** (unless the user explicitly says "don't question scope").
- **No flattery, no hedging.** State findings directly.
