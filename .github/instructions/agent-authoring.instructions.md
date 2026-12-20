---
applyTo: ".agents/**,.github/agents/**,.github/instructions/**,.github/skills/**,.github/hooks/**,AGENTS.md,.github/copilot-instructions.md"
description: Guidance for authoring or modifying AGENTS.md, rules, instructions, agents, skills, and hook docs under .agents/ or .github/.
---

- Define clearly when the guidance applies, its inputs, expected outcome,
  safety boundaries, and how failures or missing context are reported.
- Reuse canonical repository docs and tools instead of duplicating workflows.
  Keep model choices, external services, and automatic side effects optional
  unless explicitly required.
- Keep shared skills in `.agents/skills/<name>/SKILL.md` (single portable
  source for Antigravity and GitHub Copilot) with frontmatter `name` matching
  the folder name; do not duplicate them under `.github/skills/`.
- Use valid platform frontmatter (`trigger: glob` with `globs:` for stack/domain
  rules, `trigger: model_decision` for cross-cutting rules in `.agents/rules/`,
  `applyTo` in `.github/instructions/`), working relative links, and no literal
  secrets or machine-specific absolute paths.
- Keep rules and agents version-agnostic; record release versions and volatile
  test/route counts only in dated [docs/ai/handoff.md](../../docs/ai/handoff.md) snapshots.
- When subagents surface unresolved decisions, return structured selectable
  options so the coordinator can present them via `ask_question`.
- Keep root [AGENTS.md](../../AGENTS.md) under ~70 lines; run
  `pwsh -NoProfile -File scripts/check-context-size.ps1` ([check-context-size.ps1](../../scripts/check-context-size.ps1)) after edits.
