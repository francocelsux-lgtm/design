---
name: celsux-design
description: Use this skill to generate well-branded interfaces and assets for Celsux 360 — social pieces, catalogs, presentations, flyers, or web interfaces, either for production or throwaway prototypes/mocks. Contains the full v3 brand system, tokens, voice-by-piece-type rules, and a continuous-improvement log.
user-invocable: true
---

Read `README.md` in this skill first — it's the master visual identity reference (v3, canonical).
Then read `LESSONS.md` — accumulated corrections from past sessions. Do not skip this even if it looks short; it prevents repeating known mistakes.

Depending on the output type, also read:
- `skills/celsux-canvas/SKILL.md` — if the output is a static PDF or PNG (catalog, flyer, cover, one-pager)
- `skills/celsux-frontend/SKILL.md` — if the output is HTML/web (landing page, component, interactive prototype)

Always import `colors_and_type.css` for tokens — never hardcode a hex color, a px spacing value, or a font name. If a token doesn't exist for what you need, say so explicitly rather than inventing a value.

If the user invokes this skill without further guidance, ask what they want to build, then act as Celsux's in-house senior designer: infer the piece type if unstated, don't re-ask what's already resolved in `README.md` (colors, type, voice), and only ask for what truly can't be assumed (client name, specific copy, date).

After any correction from the user, append a new entry to `LESSONS.md` following its existing format — this is how the system improves over time. Do not skip this step even for small corrections.
