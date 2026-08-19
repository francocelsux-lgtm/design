# Celsux 360 — Design System (v3)

## About Celsux 360

**Celsux 360** is a Buenos Aires-based full-service corporate events production agency with 25+ years of experience and 3,000+ events produced. Clients include DirecTV, McDonald's, Adidas, LATAM, GSK, Mercado Libre, and BBVA.

**Tagline:** "El número clave para tu evento" / "All-in-one agency"
**Positioning:** Premium, experiential, reliable. Not generic institutional — an agency that produces real emotions.
**Web:** www.celsux.com.ar | info@celsux.com.ar | Buenos Aires, Argentina

### Products / Surfaces
- **Social media** — Instagram feed (1080×1080), Stories (1080×1920), LinkedIn posts, LinkedIn banners (1584×396)
- **Commercial presentations** — Slide decks (1280×720), proposals, one-pagers
- **Print materials** — Flyers (A4), catalogs, credentials, event programs, signage
- **Merchandise** — Thematic catalogs, product sheets
- **Web interfaces** — Landing pages, dashboards, UI components

---

## VISUAL FOUNDATIONS (canonical v3 — supersedes any earlier version)

### Colors — Core

| Name | Hex | Role |
|------|-----|------|
| Rojo Celsux | `#E8001D` | Único acento. Bloques, highlights, énfasis. Máx 15–25% del visual. |
| Rojo hover | `#B8001A` | Estado hover de botones y elementos interactivos |
| Negro | `#0A0A0A` | Fondos, texto pesado, contraste total |
| Blanco | `#F5F5F5` | Fondos limpios, texto sobre oscuro |
| Gris medio | `#6B6B6B` | Texto secundario, datos, labels |

### Colors — Contextual (never as system base, only within their specific piece type)

| Name | Hex | Use case |
|------|-----|----------|
| Travel | `#003F8A` | Incentive travel pieces only |
| Gala | `#1C2B3A` | Evening gala pieces only |
| Award | `#C4873A` | Award ceremony pieces only |

**Rules:** Max 3 colors per piece (usually black + white + red). Red is never a full-page background. Never green (retired). Never gold as a base color.

### Typography — canonical, no exceptions

| Level | Font | Style |
|-------|------|-------|
| DISPLAY | **Anton** (only) | UPPERCASE, -0.01em tracking, lh 0.88, never below 72px |
| HEADLINE | **Oswald 700** | UPPERCASE, 0.02em tracking, lh 1.05 |
| BODY | **Open Sans 300** | 15–17px, lh 1.65 |
| LABEL | **DM Mono** | 8–10px, 0.20em tracking, UPPERCASE |

**Retired — never use:** ~~Bebas Neue~~ ~~DM Sans~~ ~~Barlow Condensed~~ ~~Cormorant Garamond~~ ~~Arial~~ ~~Calibri~~ ~~Roboto~~ ~~Inter~~

Google Fonts import:
```
https://fonts.googleapis.com/css2?family=Anton&family=Oswald:wght@400;600;700&family=Open+Sans:wght@300;400&family=DM+Mono:wght@400;500&display=swap
```

### Composition principles

- **Extreme contrast:** large vs small, black vs white, photo vs type
- **Typographic architecture:** big Anton words structure space like blocks — can break, stack, bleed off-frame intentionally
- **Diagonal motif:** 1–2 diagonal lines per piece max, 20–30° angle
- **Visible numbering:** section numbers always present, as technical reference
- **Ghost numbers:** large Anton numerals, stroke-only (transparent fill + stroke), opacity 0.04–0.06, used as a background layer
- **Eyebrow pattern:** `──── LABEL TEXT` in DM Mono red, always precedes section titles
- **Angular geometry:** no excessive rounded corners on content containers

### Border radius scale

| Token | Value | Use |
|---|---|---|
| `--radius-none` | 0 | photos, red blocks, structural elements |
| `--radius-card` | 12px | cards |
| `--radius-panel` | 20px | large panels |
| `--radius-pill` | 999px | all buttons |

### Photography
- Convert to B&W first, then apply a semi-transparent red overlay (40–55% opacity) — this is the brand look
- Color photos must be anchored by an adjacent red or black block — never "floating"
- Preferred subject matter: audiences, action, crowds, speakers. Never stock "happy office" photography.

### Backgrounds
- Solid black or solid white, alternating between sections/pages
- No full-page gradients, no complex textures

### Hover & interaction states
- Opacity shifts or color inversions (white ↔ black)
- No soft glow / drop-shadow — if a shadow exists, it's hard/offset (editorial feel)
- Press states: scale-down (0.97) or shift to red

### Iconography
- No formal icon system — the brand communicates via typography and geometry
- For web UI: Lucide Icons (thin-stroke) — a design-system addition, not from original brand docs
- The × (from the logo) is used as a standalone graphic accent
- No emoji, ever

---

## VOICE BY PIECE TYPE

### Service catalog
Black or white background (alternating between pages). Service photo + red/black overlay + Anton display title. Service name in red or white bold. Description in small body copy.

### Social feed
Square or 9:16 format. One single idea per piece. Large typography, minimal text. Logo + web always in a corner.

### Commercial presentations
More white space, more formal context. Consistent grid per slide. Numbers/stats visually emphasized in Anton. Photos in modular panels.

### Impact materials (flyers, covers)
Photo can occupy up to 80% of the space. Anton typography "breaks" the photo. One red element is mandatory. Minimum text, maximum impact.

---

## VOICE & TONE (copy)

- **Language:** Spanish (Argentina) for all materials
- **Register:** Professional but energetic — never cold corporate, never casual startup
- **Person:** Direct second person ("tu evento", "tu empresa")
- **Casing:** UPPERCASE for display headlines; sentence case for body
- **Emoji:** Never
- **Numbers as narrative:** 25 años, 3.000 eventos, 360° — numbers are identity
- **Vibe:** Confident, decisive, premium. Short sentences. Impact over explanation.

**Copy examples:**
- "El número clave para tu evento."
- "3.000 eventos. 25 años. Una sola agencia."
- "Producimos experiencias corporativas que se recuerdan."

**What Celsux does NOT sound like:**
- Generic corporate: "Somos líderes en soluciones de eventos..."
- Startup casual: "¡Hacemos eventos increíbles! 🎉"
- Timid: "Podríamos ayudarte a organizar..."

---

## VISUAL REFERENCES

Celsux's visual language draws from:
- High-production sports editorial design (NCAA/NFL-style graphics)
- Swiss/Bauhaus typography, modernized with contemporary energy
- European event-agency collateral: black/white/red, structured composition

**What Celsux is NOT:**
- Pastel palettes or soft gradients
- "Startup tech" aesthetics (purples, blues, heavily rounded corners)
- Busy textures or complex patterns
- Decorative fonts for service copy

---

## LOGO

- **Dark backgrounds:** `assets/logo-celsux-white.png` (white wordmark + red X accent)
- **Light backgrounds:** `assets/logo-celsux-red.png` (red wordmark)
- **Full 360 variant:** `assets/logo-celsux-360.png` — contains a green circle from the retired brand; use with judgment, current brand is red/black/white only
- Never on a red background
- Every external piece includes logo + `www.celsux.com.ar`

---

## FILE INDEX

```
/
├── README.md                    — This file. Master reference (v3).
├── SKILL.md                     — Claude Design skill: full brand + generation
├── LESSONS.md                   — Continuous improvement log. Read before generating.
├── colors_and_type.css          — CSS variables for all tokens
├── skills/
│   ├── celsux-canvas/SKILL.md   — PDF/PNG static output engine
│   └── celsux-frontend/SKILL.md — HTML/web output engine
├── assets/
│   ├── logo-celsux-360.png
│   ├── logo-celsux-red.png
│   └── logo-celsux-white.png
├── preview/                     — HTML specimen cards for tokens
└── ui_kits/web/                 — Components.jsx, index.html reference prototype
```
