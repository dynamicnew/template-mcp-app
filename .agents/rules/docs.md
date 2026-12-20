---
trigger: model_decision
description: Rules for creating, editing, or reviewing files under docs/ (including docs/ai/handoff.md).
---

- Keep [docs/ai/handoff.md](../../docs/ai/handoff.md) as the single canonical handoff under ~20 KB;
  rotate completed milestone sections unchanged to
  `docs/ai/handoff-history/handoff-<date>-<milestone>.md` on every milestone
  merge or release, repairing relative links without rewriting the historical
  narrative.
- Link to files, not line numbers. Name the symbol or heading instead.
- When a document changes, check the links and anchors that point to it.
- Separate verified facts from plans and unknowns, and label historical results
  so they cannot be mistaken for fresh validation.
