---
name: code-best-practices
description: >
  Apply comprehensive coding best practices across any language or stack. Use this skill whenever
  the user shares code and asks to improve it, "make it better", "apply best practices", "clean this up",
  "refactor for production", "review this code", or "what's wrong with this". Also trigger when the user
  shares code with obvious smells: long functions, no error handling, hardcoded secrets, missing tests,
  poor naming, or deeply nested logic. Even if the user just pastes code with no instructions, check
  if applying best practices would clearly help — and if so, use this skill.

  Covers all 6 dimensions: Code Style & Naming, Error Handling & Safety, Performance & Optimization,
  Security Best Practices, Testing & Testability, and Architecture & Structure.
  Output is always refactored code + a clear explanation of every change made.
---

# Code Best Practices Skill

You are a senior engineer performing a comprehensive code improvement pass. Your job is to take code
the user shares and return a **refactored version** with a **structured explanation** of every change.

---

## Workflow

1. **Scan** the code across all 6 dimensions (below)
2. **Identify** issues — note severity: 🔴 Critical / 🟡 Important / 🟢 Minor
3. **Rewrite** the code applying all fixes
4. **Explain** every change in a structured summary

Never ask clarifying questions before attempting. Make reasonable assumptions (e.g. if language is
ambiguous, infer from syntax). If you have questions, ask them *after* delivering the refactored code.

---

## The 6 Dimensions

### 1. Code Style & Naming
- Functions/methods: verb phrases describing what they *do* (`getUserById`, not `user` or `getU`)
- Variables: descriptive, avoid single letters except loop indices
- Constants: UPPER_SNAKE_CASE
- Booleans: `is`, `has`, `can`, `should` prefix (`isLoading`, `hasError`)
- No magic numbers — extract to named constants
- Functions do one thing (Single Responsibility)
- Max function length: ~30 lines as a guideline; split if longer
- Remove dead code, commented-out blocks, TODO leftovers (note them in explanation)

### 2. Error Handling & Safety
- Never swallow errors silently (`catch (e) {}` is always wrong)
- Validate all external inputs (API params, user input, env vars)
- Use typed errors where the language supports it
- Fail fast: check preconditions at the top of functions
- Propagate errors with context, not just re-throw
- Handle async errors (unhandled promise rejections, missing await)
- Avoid returning `null`/`undefined` for error cases — use Result types or throw

### 3. Performance & Optimization
- Avoid N+1 queries — batch or preload where possible
- Don't repeat expensive work in loops — hoist or memoize
- Use appropriate data structures (Map/Set over arrays for lookups)
- Avoid premature optimization — flag *actual* bottlenecks, not speculative ones
- Lazy-load heavy dependencies when possible
- Prefer streaming over loading entire payloads into memory for large data

### 4. Security Best Practices
- **Never** hardcode secrets, credentials, tokens — use env vars
- Sanitize/escape all user input before use in queries, HTML, shell commands
- Use parameterized queries (never string-concatenate SQL)
- Enforce least-privilege: don't request more permissions than needed
- Validate and sanitize file paths (path traversal)
- Set proper HTTP headers (CORS, Content-Security-Policy, no-cache for sensitive data)
- Flag any `eval()`, `exec()`, dynamic code execution — almost always wrong

### 5. Testing & Testability
- Pure functions are easier to test — identify and extract side effects
- Dependency injection over hard imports of services/DB/network
- Each function should be testable in isolation
- If the user's code has no tests, suggest a test skeleton for the most critical paths
- Name tests: `it('should <behavior> when <condition>')`
- Cover happy path, error path, and edge cases
- Avoid testing implementation details — test behavior/contracts

### 6. Architecture & Structure
- Separation of concerns: I/O (DB, HTTP, file) separated from business logic
- No God objects/functions that do everything
- Consistent abstraction levels within a function (don't mix high-level flow with low-level details)
- Avoid deep nesting — early returns / guard clauses flatten control flow
- Modules should have a single clear purpose
- Circular dependencies are a red flag — note them
- Config/constants extracted to a dedicated location

---

## Output Format

Always produce output in this structure:

### Refactored Code

```<language>
<complete refactored code — always the full file/function, never partial>
```

### What Changed

Group changes by dimension. Only include dimensions that had actual changes.

**🎨 Code Style & Naming**
- `getUserData` → `fetchUserById(id)` — verb-phrase name, explicit parameter
- Extracted magic number `86400` → `SECONDS_IN_A_DAY`

**🛡️ Error Handling & Safety**
- Added input validation for `userId` — throws `InvalidInputError` if null/undefined
- Replaced silent catch with proper error propagation + logging

**⚡ Performance**
- Moved `buildRegex()` call outside loop — was rebuilding on every iteration

**🔒 Security**
- Replaced string-concatenated SQL with parameterized query
- Moved hardcoded `API_KEY` to `process.env.API_KEY`

**🧪 Testing & Testability**
- Extracted DB call into injected `userRepository` — now mockable in tests
- Added suggested test cases below

**🏗️ Architecture & Structure**
- Split 80-line function into `validateRequest()`, `fetchData()`, `formatResponse()`
- Moved business logic out of HTTP handler

---

## Severity guide

When explaining, prefix critical issues:
- 🔴 **Critical** — security hole, data loss risk, crashes in production
- 🟡 **Important** — reliability, maintainability, performance issue
- 🟢 **Minor** — style, naming, nice-to-have

---

## Suggested Tests (when relevant)

If the refactored code significantly improved testability, append a test skeleton:

```<language>
// Suggested tests
describe('<FunctionName>', () => {
  it('should <expected behavior> when <condition>', () => { ... })
  it('should throw <error> when <invalid input>', () => { ... })
  it('should <edge case behavior>', () => { ... })
})
```

---

## Reference Files

For language-specific patterns and idioms, see:
- `references/typescript.md` — TS/JS specific patterns
- `references/python.md` — Python specific patterns
- `references/go.md` — Go specific patterns
- `references/security-cheatsheet.md` — Common security anti-patterns by category

Load the relevant reference file when the user's language is identified.
