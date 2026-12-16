# Security Anti-Patterns Cheatsheet

## Injection Attacks

### SQL Injection
```python
# ❌ CRITICAL — string concatenation
query = f"SELECT * FROM users WHERE email = '{email}'"

# ✅ Parameterized query
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
```

```typescript
// ❌
const result = await db.query(`SELECT * FROM users WHERE id = ${userId}`)

// ✅
const result = await db.query('SELECT * FROM users WHERE id = $1', [userId])
```

### Command Injection
```python
# ❌ CRITICAL
import os
os.system(f"convert {filename} output.png")

# ✅ Use list form + validated input
import subprocess
subprocess.run(["convert", filename, "output.png"], check=True)
```

### Path Traversal
```typescript
// ❌
const content = fs.readFileSync(`./uploads/${req.params.filename}`)

// ✅ Resolve and validate stays within allowed dir
import path from 'path'
const UPLOAD_DIR = path.resolve('./uploads')
const filePath = path.resolve(UPLOAD_DIR, req.params.filename)
if (!filePath.startsWith(UPLOAD_DIR)) throw new Error('Path traversal detected')
```

## Secrets & Credentials

**Never:**
- Hardcode API keys, passwords, tokens in source code
- Commit `.env` files to git
- Log secrets (even partially — `sk-...` is still a leak)
- Include secrets in error messages returned to clients

**Always:**
- Use environment variables
- Validate env vars exist at startup
- Rotate secrets if they were ever exposed
- Use secret managers (AWS Secrets Manager, GCP Secret Manager) in production

## Authentication & Authorization

- Never roll your own crypto — use established libraries (bcrypt, argon2 for passwords)
- Always hash passwords before storing (`bcrypt.hash(password, 12)`)
- Compare password hashes in constant time (most libraries do this — don't use `===`)
- JWT: validate signature AND expiry on every request
- Check authorization on every protected route — don't assume middleware always runs
- Enforce resource ownership: user A should not access user B's resources

```typescript
// ❌ Assumes auth middleware ran — fragile
router.get('/orders/:id', async (req, res) => {
  const order = await db.orders.findById(req.params.id)
  res.json(order)
})

// ✅ Explicitly check ownership
router.get('/orders/:id', requireAuth, async (req, res) => {
  const order = await db.orders.findById(req.params.id)
  if (order.userId !== req.user.id) return res.status(403).json({ error: 'Forbidden' })
  res.json(order)
})
```

## Input Validation

- Validate at the boundary (HTTP handlers, queue consumers, file parsers) — not deep inside business logic
- Define exact schema of what's allowed — reject anything else
- Validate types, lengths, formats, ranges
- For file uploads: validate MIME type (not just extension), scan content, limit size

```typescript
// ✅ Zod schema validation at handler boundary
const createUserSchema = z.object({
  email: z.string().email().max(255),
  name: z.string().min(1).max(100),
  age: z.number().int().min(0).max(150),
})

router.post('/users', async (req, res) => {
  const parsed = createUserSchema.safeParse(req.body)
  if (!parsed.success) return res.status(400).json(parsed.error)
  // use parsed.data — now type-safe and validated
})
```

## HTTP Security Headers

```typescript
// Recommended headers for any web app
res.setHeader('X-Content-Type-Options', 'nosniff')
res.setHeader('X-Frame-Options', 'DENY')
res.setHeader('X-XSS-Protection', '1; mode=block')
res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains')
res.setHeader('Content-Security-Policy', "default-src 'self'")
```

## Sensitive Data Exposure

- Don't return full objects from DB — select only needed fields
- Strip internal fields (passwords, tokens, internal IDs) before returning to client
- Use HTTPS everywhere
- Don't cache sensitive API responses: `Cache-Control: no-store`
- Mask sensitive data in logs: replace card numbers, tokens with `***`

## CSRF

- Use CSRF tokens for state-changing form submissions
- Check `Origin`/`Referer` headers on sensitive endpoints
- `SameSite=Strict` or `SameSite=Lax` on session cookies

## Dependencies

- Audit dependencies regularly (`npm audit`, `pip-audit`, `govulncheck`)
- Pin dependency versions in production
- Remove unused dependencies — each one is an attack surface
