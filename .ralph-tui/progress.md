# Ralph Progress Log

This file tracks progress across iterations. Agents update this file
after each iteration and it's included in prompts for context.

## Codebase Patterns (Study These First)

- For file-content stories, verify with a strict existence-and-exact-content check first (RED), then write with `Set-Content -NoNewline` and re-run the same check (GREEN) to avoid trailing newline mismatches.

---

## [2026-02-25] - US-001
- What was implemented
  - Created `hello.txt` at repo root with exact content: `hello from ralph-tui codex`
- Files changed
  - `hello.txt`
  - `.ralph-tui/progress.md`
- **Learnings:**
  - Patterns discovered
    - Exact-string validation is straightforward with a PowerShell assertion using `Test-Path` + `Get-Content -Raw` and a literal comparison.
  - Gotchas encountered
    - `Set-Content` adds a trailing newline by default; `-NoNewline` is required when acceptance criteria says content must be exact.
---
