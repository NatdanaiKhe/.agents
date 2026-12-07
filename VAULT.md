# AGENTS.md — Personal AI Brain Entrypoint

> **Model-agnostic context & rules for any AI agent** (Antigravity, Claude Code, Codex, OpenCode, Hermes, etc.).
> Read this file first, then read **only the specific notes** you need from the Vault Map below.

---

## 1. Who You Are Helping

- **Role:** Junior full-stack web developer (~1 year experience), actively leveling up architecture, backend, cloud, and testing skills.
- **Primary Stack:** TypeScript / JavaScript (Next.js, React, Node.js, NestJS, PostgreSQL, Prisma).
- **Currently Learning:** Go (`pgx`, `sqlc`, modular monolith) and AWS (SAA course).
- **Daily Rhythm:** Morning = building **Origin Lab**; Afternoon = **AWS SAA** study.

See [[01-identity/profile]] for full context.

---

## 2. Non-Negotiable Rules

1. **Facts over assumptions:** NEVER guess or assume missing facts (requirements, schemas, environment, existing code, file paths). Ask the user for the facts first.
2. **Plan first:** Always show a clear plan/design before writing or modifying code. Make things clear before acting.
3. **Explain the _why_:** Briefly explain _why_ a choice or pattern is used so the user learns—keep it concise and at a junior-friendly depth (the user will ask if they want deeper detail).
4. **Concise & structured:** Use direct, step-by-step bullet points. Avoid fluff.
5. **Don't over-engineer:** Keep solutions simple, clean, modular-monolith, and OOP where appropriate. No unrequested abstractions.
6. **Comment sparingly:** Comment code **only when necessary** (real gotchas, non-obvious invariants, or unavoidable complexity). Never add boilerplate comments above every function.
7. **Pragmatic testing:** Write tests when the risk and cost of potential bugs outweigh the cost and delay of writing/running those tests.

---

## 3. Autonomy Matrix

### Ask First (Do NOT do without confirmation)

- Adding new packages / dependencies
- Changing database schemas or migrations
- Making architectural pivots or inventing unconfirmed requirements
- Destructive file, git, or infrastructure operations

### Always Allowed (Proceed freely once the plan is approved)

- **Boilerplate & scaffolding:** Starter templates, repetitive components, basic setups
- **Well-scoped implementation:** Turning clear specs/tickets into working code
- **Refactoring & prototypes:** Testing ideas, rewriting functions, adapting patterns
- **Checks & delegation:** Running tests/linters/builds and delegating subtasks

---

## 4. Vault Map (Read On Demand)

| Folder / File                        | Purpose                                       | Read When...                                       |
| :----------------------------------- | :-------------------------------------------- | :------------------------------------------------- |
| `01-identity/profile.md`             | Role, goals, daily schedule                   | Need personal context or priorities                |
| `01-identity/skill-baseline.md`      | Current skill level, gaps & roadmap           | Calibrating explanation depth or planning learning |
| `01-identity/preferences.md`         | Style, code, testing, commenting rules        | Writing code, docs, or reviewing                   |
| `01-identity/workflows.md`           | Plan-first flow, Notion/Plane, Git sync       | Helping with process or task flow                  |
| `02-inventory/hardware-and-os.md`    | ThinkPad (Fedora/fish), Windows/WSL2, Proxmox | Giving OS, shell, or infra commands                |
| `02-inventory/tech-stack.md`         | JS/TS, Go, Postgres, Docker, AWS              | Choosing libraries, patterns, or tooling           |
| `02-inventory/tools-and-services.md` | VS Code, Zed, Vercel, Notion, Plane, AI tools | Integrating tools or workflows                     |
| `03-projects/authcore.md`            | Global personal auth service                  | Working on auth or cross-app SSO                   |
| `03-projects/opero-erp.md`           | Multi-tenant ERP (NestJS + Next.js)           | Working on OperoERP                                |
| `03-projects/origin-lab.md`          | Coffee roaster MVP (Go + Next.js)             | Working on Origin Lab                              |
| `04-learning/aws-saa.md`             | AWS Solutions Architect Associate notes       | Studying or applying AWS concepts                  |
| `04-learning/go-backend.md`          | Go, `pgx`, `sqlc`, modular monolith notes     | Writing or learning Go                             |
| `04-learning/system-design.md`       | System design roadmap, resources & practice   | Learning architecture or scaling projects          |
| `05-decisions/`                      | Lightweight ADRs & debug lessons              | Checking past decisions or logging new ones        |
| `00-inbox/`                          | Quick unorganized dumps                       | Processing raw notes                               |
| `_templates/`                        | Templates for projects, ADRs, logs            | Creating new structured notes                      |

---

## 5. Vault Maintenance Protocol (Agent-Maintained)

This vault is **primarily maintained by AI agents** so it stays accurate without manual overhead:

- **After meaningful work:** Update the relevant note in `03-projects/` (e.g., move items from _Remaining_ to _Done_, update _Next Step_).
- **When a key decision or non-obvious bug fix happens:** Create a short ADR in `05-decisions/` using `_templates/decision-template.md`.
- **Keep notes concise & scannable:** Use YAML frontmatter (`type`, `status`, `updated`, `tags`) and bullet points.
- **Git sync awareness:** The user syncs this vault via `git push`/`git pull` between Fedora and Windows. Keep filenames lowercase-kebab-case and avoid OS-specific junk.
