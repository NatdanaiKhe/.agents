---
name: obsidian-vault
description: Search, create, and manage notes in the Obsidian vault with wikilinks and index notes. Use when user wants to find, create, or organize notes in Obsidian.
---

# Obsidian Vault

## Vault location

Resolve the vault path in this order so the skill works across Windows, macOS, Linux, and WSL:
1. Environment variable `OBSIDIAN_VAULT` (if set and the directory exists)
2. OS-specific defaults:
   - Windows: `D:\Obsidian Vault\AI Research\` or `$HOME\Obsidian Vault\AI Research\`
   - macOS / Linux: `~/Obsidian Vault/AI Research/`
   - WSL: `/mnt/d/Obsidian Vault/AI Research/`
3. If none exist, ask the user for the vault path before running searches or creating notes.

Mostly flat at root level.

## Naming conventions

- **Index notes**: aggregate related topics (e.g., `Ralph Wiggum Index.md`, `Skills Index.md`, `RAG Index.md`)
- **Title case** for all note names
- No folders for organization - use links and index notes instead

## Linking

- Use Obsidian `[[wikilinks]]` syntax: `[[Note Title]]`
- Notes link to dependencies/related notes at the bottom
- Index notes are just lists of `[[wikilinks]]`

## Workflows

### Search for notes

Use the agent's file/search tools (or `rg` / PowerShell `Get-ChildItem` / `find`) against the resolved `$VAULT_PATH`:

```bash
# Search by filename (POSIX / Git Bash)
find "$VAULT_PATH" -name "*.md" | grep -i "keyword"

# Search by content (cross-platform with ripgrep)
rg -l "keyword" "$VAULT_PATH" --glob "*.md"
```

### Create a new note

1. Use **Title Case** for filename
2. Write content as a unit of learning (per vault rules)
3. Add `[[wikilinks]]` to related notes at the bottom
4. If part of a numbered sequence, use the hierarchical numbering scheme

### Find related notes

Search for `[[Note Title]]` across `$VAULT_PATH` to find backlinks:

```bash
rg -l "\[\[Note Title\]\]" "$VAULT_PATH"
```

### Find index notes

```bash
rg --files "$VAULT_PATH" -g "*Index*"
```
