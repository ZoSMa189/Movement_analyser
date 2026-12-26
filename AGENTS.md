# Agent Guidelines

## Agent skills

### Issue tracker

GitHub Issues via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Standard five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context (`GLOSSARY.md` and `docs/adr/` at repo root). See `docs/agents/domain.md`.

## Execution workflow

1. **Planner / Debate:** Uses `/grill-me` (or `/grill-with-docs`), `/to-spec`, `/to-tickets`, and `/triage` to create issues and mark ready to-do work with `ready-for-agent`.
2. **Implementation (you + LLM or coding agent):** Picks up an unblocked `ready-for-agent` (to-do) issue, swaps `ready-for-agent` → `in-progress`, implements the ticket (with `tdd` and `codebase-design`), and when done swaps `in-progress` → `needs-code-review` (leave the issue open for review).
3. **Review:** Picks up `needs-code-review`, runs `code-review` (Standards + Spec). If approved, closes the issue (or prepares the PR with `pr`); if changes are needed, comments with findings and swaps `needs-code-review` → `in-progress`.
