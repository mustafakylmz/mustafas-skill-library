---
name: markdown-memory-vault
description: >-
  Obsidian- and Markdown-compatible persistent memory system for storing rules, past decisions, creative logs, and performance history across agent sessions.
  Use at session start or when asked to recall history, check rules, or update memory.
---

# Markdown Memory Vault

This skill provides a local, Obsidian/Markdown-compatible memory hub so multiple agent sessions share the same rules and historical context.

## Directory Structure
Store all memory files under `<workspace>/memory/`:

- **`memory/rules/`**: Operational rules, budget locks, and safety directives.
  - `rules.md`: Red lines, authority boundaries, and reporting templates.
- **`memory/reports/`**: Daily audits, past optimization decisions, and metric logs (`YYYY-MM-DD.md`).
- **`memory/creatives/`**: Tested ad copy, landing pages, and visual performance notes.

## Agent Protocol
1. **Load Context First:**
   - Before taking action, read `<workspace>/memory/rules/rules.md`.
   - Scan the most recent dated file in `<workspace>/memory/reports/` to understand the latest decisions.
2. **Preserve Rule Integrity:**
   - Adhere strictly to budget limits and approval gates unless the user explicitly overrides them.
3. **Write Persistent Logs:**
   - Record every applied optimization or new user preference as a dated entry in `<workspace>/memory/reports/` so future sessions or models resume with full context.
