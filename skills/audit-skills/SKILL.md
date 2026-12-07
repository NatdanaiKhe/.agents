---
name: audit-skills
description: Audit every agent skill installed on this machine for quality, overlap, safety, and fit with my-workflow. Read-only. Use only when I type /audit-skills.
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash(find:*), Bash(wc:*), Bash(ls:*)
---

Audit all installed skills. Read-only: never edit, move, or delete anything.
Keep a todo list with one item per phase.

## 1. Discover
Find every SKILL.md in these places (skip any that don't exist):
- ~/.claude/skills, ./.claude/skills
- ~/.agents/skills, ./.agents/skills
- ~/.cursor/skills, ~/.codex/skills, ~/.pi/agent/skills
- plugin directories (~/.claude/plugins and similar)
Then run `find ~ -name SKILL.md -not -path "*/node_modules/*" 2>/dev/null` to catch the rest.
Record each skill's name, path, and scope (user, project, or plugin).

## 2. Check each skill
Read the full file. Note:
- Frontmatter: valid, `name` matches folder, `description` present
- Trigger quality: says when to use it (good), too vague (fires on everything), or too narrow (never fires)
- Size: line count. Flag over ~300 lines.
- Dependencies: other skills, commands, MCP tools, or binaries it references. Are they installed?
- Safety: scripts, network calls, secrets or env access, destructive commands (rm, force push, curl | sh)
- Staleness: hardcoded model names, old paths, tool names that no longer exist

## 3. Check across skills
- Overlap: skills that would trigger on the same request
- Conflicts: rules that contradict each other
- Broken references: a skill calls another that isn't installed
- Dead weight: skills irrelevant to full-stack web work (React, Next.js, NestJS, Go, Postgres, Docker)

## 4. Check my-workflow
Read the my-workflow skill. For every skill it calls (/how, /why, /architect, /arena, /interrogate, /tdd):
installed? name matches the command? behavior fits the phase where it's used?

## 5. Report
In this order:
1. Table: name | scope | lines | trigger (good/vague/narrow) | risk (low/med/high) | verdict (keep/fix/remove)
2. Problems by severity: broken or unsafe, then conflicts, then bloat
3. Duplicates, with the one to keep for each
4. The 5 highest-value changes, each with exact file and edit

## Rules
- Quote the line when flagging something.
- If unsure whether something is a problem, say so. Don't guess.
- Don't apply any fix. Wait for me to pick.