---
name: celsux-frontend
description: Web interfaces for Celsux 360 — landing pages, React components, dashboards, forms, interactive prototypes. Use after loading the main celsux-design skill.
user-invocable: true
---

# Celsux Frontend — Web Output

## Before writing a line of code

Define:
- **Purpose:** what problem does this interface solve?
- **Tone:** commit to one clear direction
- **Differentiator:** what makes this UI memorable rather than generic?

## Applying the Celsux system

- Import `colors_and_type.css` with a relative path — never hardcode colors or fonts.
- Colors: black `#0A0A0A`, white `#F5F5F5`, red `#E8001D`. Max 3 per piece.
- Typography: Anton (display, ≥72px, UPPERCASE), Oswald 700 (headline), Open Sans 300 (body), DM Mono (labels). Never Inter, Roboto, Arial, DM Sans, or Bebas Neue.
- Border radius: 0 on blocks/photos, 12px cards, 20px panels, 999px buttons (pill).
- Animations have a purpose — CSS-only when possible. One well-orchestrated entrance beats ten micro-interactions.

## Execution principles

- Pair a striking display font with a neutral body font.
- CSS variables for every color and spacing value — no magic numbers.
- Intentional asymmetry, broken grids, generous negative space.
- One element per screen that "breaks" the otherwise clean order.

## Output

Production-grade, functional code. Single HTML file when possible. React + Tailwind if a component is requested. No unnecessary code comments — the code should explain itself.
