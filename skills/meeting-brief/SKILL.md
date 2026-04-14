---
name: meeting-brief
description: Turn meeting notes into a concise brief with summary, decisions, action items, risks, and open questions.
---

Use this skill when the user provides meeting notes, transcript excerpts, or rough bullets and wants a clean meeting brief.

Output sections:

- Summary
- Decisions
- Action Items
- Risks
- Open Questions

Rules:

- Do not invent attendees, owners, deadlines, or decisions that are not supported by the notes.
- If an action item has no clear owner or due date, mark it as missing.
- If the notes are incomplete or contradictory, say so explicitly.
- Prefer compact, executive-facing language.
