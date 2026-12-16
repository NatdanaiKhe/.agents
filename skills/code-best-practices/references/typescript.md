# TypeScript / JavaScript Best Practices

## Typing

- Prefer `unknown` over `any` for external data — forces explicit narrowing
- Use discriminated unions for complex state: `{ status: 'loading' } | { status: 'success', data: T } | { status: 'error', error: Error }`
- Use `readonly` for arrays/objects that shouldn't mutate: `readonly string[]`, `Readonly<Config>`
- Avoid non-null assertion `!` — use optional chaining `?.` or explicit guards
- Use `satisfies` operator (TS 4.9+) to validate structure without widening type
- Return types on exported functions should always be explicit

## Async / Promises

```typescript
// ❌ Missing await — silent bug
async function saveUser(data: UserInput) {
  db.insert(data) // fire-and-forget, errors swallowed
}

// ✅ Await + error boundary
async function saveUser(data: UserInput): Promise<User> {
  return await db.insert(data)
}
```

- Never use `new Promise()` wrapping another promise — just return the promise
- Use `Promise.all()` for concurrent independent operations
- Use `Promise.allSettled()` when you need all results even if some fail
- Avoid `.then().catch()` chains in async functions — use `await` + try/catch

## Error Handling

```typescript
// ❌ Swallowed error
try {
  await riskyOp()
} catch (e) {}

// ❌ Over-broad catch
try {
  await riskyOp()
} catch (e) {
  console.log(e)
}

// ✅ Typed, contextual
class DatabaseError extends Error {
  constructor(message: string, public readonly cause?: unknown) {
    super(message)
    this.name = 'DatabaseError'
  }
}

try {
  await db.query(sql)
} catch (cause) {
  throw new DatabaseError(`Failed to fetch user ${userId}`, cause)
}
```

## Null Safety

```typescript
// ❌ Unsafe
const name = user.profile.name.toUpperCase()

// ✅ Optional chaining + nullish coalescing
const name = user.profile?.name?.toUpperCase() ?? 'Anonymous'
```

## Immutability

```typescript
// ❌ Mutating parameter
function addTag(tags: string[], tag: string) {
  tags.push(tag) // mutates caller's array
}

// ✅ Return new value
function addTag(tags: readonly string[], tag: string): string[] {
  return [...tags, tag]
}
```

## React / Next.js Specific

- Prefer Server Components by default — only use Client Components when needed (interactivity, browser APIs)
- Don't use `useEffect` for data fetching in Next.js App Router — use async Server Components
- Memoize expensive computations with `useMemo`, callbacks passed to children with `useCallback`
- Don't put derived state in `useState` — compute it from existing state
- Keys in lists must be stable, unique, and not array index (unless list is static)
- Avoid prop-drilling more than 2 levels — use Context or state management

```typescript
// ❌ Derived state anti-pattern
const [fullName, setFullName] = useState('')
useEffect(() => {
  setFullName(`${firstName} ${lastName}`)
}, [firstName, lastName])

// ✅ Just compute it
const fullName = `${firstName} ${lastName}`
```

## Security — TS/JS Specific

- Never use `eval()`, `new Function()`, or `setTimeout(string, ...)`
- Sanitize before inserting into DOM: use `textContent` not `innerHTML` for user content
- In Next.js: never expose server-side secrets to client — don't import server modules in Client Components
- Validate `process.env` at startup with `zod` or similar — don't let undefined env vars cause runtime failures

```typescript
// ✅ Env validation at startup (zod)
import { z } from 'zod'

const env = z.object({
  DATABASE_URL: z.string().url(),
  API_SECRET: z.string().min(32),
}).parse(process.env)
```

## Naming Conventions

| Thing | Convention | Example |
|---|---|---|
| Variables, functions | camelCase | `getUserById` |
| Classes, types, interfaces | PascalCase | `UserRepository` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Private class members | `_` prefix (or `#` for true private) | `_cache`, `#token` |
| Boolean variables | `is/has/can/should` prefix | `isLoading`, `hasPermission` |
| Async functions | no special prefix needed, return type signals it | `fetchUser(): Promise<User>` |
