---
applyTo: "src/**,apps/**,packages/**,docs/**"
description: Guardrails for LLM/AI provider configuration, model selection, prompts, and generated copy.
---

- Never hardcode LLM model IDs or closed model allowlists in application code
  when dynamic discovery or user configuration is possible; keep model choices
  configurable and version-agnostic.
- Never invent silent system prompts or hidden prompt overrides; keep user-facing
  AI behavior transparent and documented.
- Avoid AI-filler phrasing and em-dashes (`\u2014`) in user-facing UI copy,
  generated titles, and documentation; prefer plain, direct language.
