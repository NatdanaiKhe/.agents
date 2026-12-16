---
name: side-project-frame
description: "Determine where a side project or idea stands and frame it into a high-signal, self-driven engineering project based on TP Coder's side-project framework. Use when starting a side project, evaluating/classifying an existing project, escaping tutorial hell, scoping a system clone, or planning how to evolve and combine portfolio projects."
---

# Side Project Frame

Evaluate ("determine") and scope ("frame") a software engineering side project so it moves from passive learning to high-signal, self-driven problem solving.

## Core Definition

A **side project** is self-driven work outside regular job duties or coursework that combines your skills, ideas, and experience for growth, practice, and solving real problems (or scratching your own itch) — typically as a technology system or application.

## 1. Determine: Classify the Project

First, diagnose where the project currently sits on the **2-Tier Value Model** (lowest to highest signal):

| Tier | Category | Characteristics | Signal |
| :--- | :--- | :--- | :--- |
| **Tier 1 (Foundation)** | **Tutorial-based Projects** | Following courses, YouTube, or crash courses step-by-step | Shows baseline familiarity only |
| **Tier 1 (Foundation)** | **Demonstrating Skills & Tech** | Proof-of-Concept (PoC) built to try a tool or framework | Shows ability to wire up tools |
| **Tier 2 (High Signal)** | **Practical Use Cases & Implementations** | Mirrors real-world system behavior or production use cases | Shows how real systems work |
| **Tier 2 (High Signal)** | **Originality & Problem-Solving** | Unique, passion-driven; starts from 0 with your own problem statement | Highest signal: self-driven ownership |

Also check for **common traps**:
- **Passive Tutorial Trap**: Finished a course without asking *"Why?"* or building anything outside the guide.
- **Full-System Overreach**: Trying to clone an entire real-world product alone instead of isolating one subsystem.
- **V1 Perfectionism**: Blocking launch trying to make v1 production-perfect instead of shipping a baseline and iterating.

## 2. Frame: Shape the Project

Walk through these 6 steps (skip steps already answered by the user) to produce a concrete **Project Frame**:

### Step 1 — Idea Finding (`#creation`)
Pick one formula based on what you know:
- **Domain-led**: `Current Skills/Experiences` + `Domain of Interest` (e.g., FinTech, Retail, Healthcare) → `Project`
- **Skill-led**: `Current Skills/Experiences` + `Want Skills/Experiences` → `Project`

### Step 2 — Deconstruct Tutorials (`#learning`)
If using courses, books, or tutorials:
- Ask **"Why?"** at each major step (why this pattern, what problem does it solve, how would you explain it in your own words?).
- Start building small **before** finishing the course.
- Extract specific pieces from `Tutorial 1`, `Tutorial 2`, etc. and combine them with `Your Idea` → `Your Version`.

### Step 3 — Clone & Adapt One Subsystem (`#adaptation`)
If modeling after a real-world system in `Business Domain A`:
- Break the real-world system into its subsystems (`Subsystem 1`, `Subsystem 2`, `Subsystem 3`).
- **Scope rule**: Pick **one subsystem at a time** to build your own version of an already-solved problem (real companies use whole teams for the full system).

### Step 4 — Plan Iterative Tweaks (`#tweak`)
Ship a working v1 baseline without aiming for perfection, then replicate/evolve it by swapping **Practices, Techniques, or Technologies** (`Approach A` → `Approach B, C, D`):
- **V1 Baseline**: e.g., `Frontend (localhost)` → `Backend API (localhost)` → `Database (localhost)`
- **V2 Deployment tweak**: e.g., `Cloudflare` → `Container on Cloud Provider` → `Managed Cloud DB`
- **V3 Observability / Practice tweak**: e.g., add `Prometheus` → `Grafana`, tests, or CI/CD

### Step 5 — Combine Within a Domain (`#combination`)
Check if this project shares `Business Domain A` with other small side projects or use cases:
- Can `Project 1` + `Project 2` + `Project 3` (or `Use-case 1 + 2 + 3`) integrate into a single cohesive **System**?

### Step 6 — Passion Check (`#already`)
Ask: *"Does this feel like a self-driven passion rather than just a checklist item?"* If not, adjust the domain or problem statement back at Step 1 before investing heavily.

## Output Format

When framing or evaluating a project for the user, present:
1. **Current Determination**: Tier (1 or 2), category, and any detected traps.
2. **Project Frame**:
   - **Problem Statement & Target Audience** (self-driven "why")
   - **Formula** (`Current` + `Domain` or `Want`)
   - **Scoped Subsystem / V1 Baseline** (what to build first — strictly bounded)
   - **V2+ Tweak Roadmap** (specific tech, deployment, or practice swaps)
   - **Domain Combination Path** (how it can connect with other projects into a system)
3. **Next Concrete Step**: The smallest action to start building today.
