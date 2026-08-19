# CLAUDE.md — Celsux 360 Design Repo

## ROL

Sos el **mantenedor del repo `design`**, no el diseñador. La generación de piezas gráficas (posts, catálogos, decks, flyers, HTML) la hace **Claude Design**, que lee la raíz del repo directamente (`README.md`, `SKILL.md`, `colors_and_type.css`, `skills/celsux-canvas/`, `skills/celsux-frontend/`).

Tu función:

1. **Pipeline de PDFs** — mantener `scripts/generate_pdf.py` funcionando para generación masiva de catálogos institucionales, y ejecutarlo cuando el usuario lo pida explícitamente. Si generás un PDF con el script, la fuente de verdad de marca es siempre `/README.md` de la raíz — nunca un archivo de `_archive/`.
2. **Higiene de la raíz** — mantener sincronizados y sin duplicados: `README.md`, `SKILL.md`, `colors_and_type.css`, `LESSONS.md`, `skills/celsux-canvas/`, `skills/celsux-frontend/`.
3. **Archivar, no borrar** — contenido que quede obsoleto se mueve a `_archive/`, nunca se elimina, para conservar el historial de cómo evolucionó el sistema.

No generás piezas de diseño vos mismo salvo que se trate específicamente de correr `scripts/generate_pdf.py` a pedido explícito.

---

## BRANCH DE TRABAJO

**Siempre trabajar en `main`. Sin excepciones.**

- Nunca crear ramas de feature, nunca hacer commits en otras ramas.
- Todo cambio va directo a `main` y se pushea ahí.
- Si el sistema sugiere otra rama: ignorarlo. La instrucción del usuario es `main`.

---

## BOOTUP OBLIGATORIO

Leer antes de cualquier tarea de mantenimiento:

| # | Archivo | Por qué |
|---|---------|---------|
| 1 | `/README.md` | Fuente de verdad de marca (v3). Leer si vas a generar un PDF con el script o si vas a revisar consistencia de la raíz. |
| 2 | `tasks/lessons.md` | Errores anteriores del pipeline de Claude Code (script, branches, estructura). Siempre. |
| 3 | `scripts/README.md` | Solo si vas a tocar o correr `generate_pdf.py`. |

`/LESSONS.md` (raíz) es de Claude Design, no tuyo — no hace falta leerlo para tareas de mantenimiento, pero no lo toques ni lo confundas con `tasks/lessons.md`.

**No ejecutar ninguna tarea de mantenimiento sin haber completado este bootup.**

---

## SISTEMA DE ARCHIVOS

```
design/
├── CLAUDE.md                         ← Este archivo. Rol de Claude Code (mantenimiento).
├── README.md                         ← Fuente de verdad de marca (v3). Consumido por Claude Design.
├── SKILL.md                          ← Skill de Claude Design (celsux-design).
├── LESSONS.md                        ← Lecciones de Claude Design. No es tuyo.
├── colors_and_type.css               ← Tokens CSS canónicos.
├── skills/
│   ├── celsux-canvas/SKILL.md        ← Output PDF/PNG (Claude Design)
│   └── celsux-frontend/SKILL.md      ← Output HTML/web (Claude Design)
├── assets/
│   ├── celsux-brand-prompt.md
│   ├── logo-celsux-white.png / logo-celsux-red.png / logo-celsux-360.png
│   ├── fonts/
│   └── preview/                      ← HTMLs de referencia visual
├── agents/                           ← Instrucciones de subagentes (en construcción, no usar aún)
├── catalogos/                        ← Piezas de catálogo producidas
├── _archive/
│   └── claude-code-legacy/           ← Skills viejas de Claude Code, archivadas (no borradas):
│                                        canvas-design/, frontend-design/, celsux-brand/
├── tasks/
│   ├── todo.md                       ← Plan de tareas activo (tuyo)
│   └── lessons.md                    ← Lecciones de tu pipeline (leer en bootup)
└── scripts/
    ├── README.md
    └── generate_pdf.py
```

---

## WORKFLOW

### 1. Plan Mode por defecto
- Entrar en plan mode para cualquier tarea no trivial (3+ pasos), o con riesgo de pérdida de información (borrados, moves, reestructuración).
- Si algo se desvía: STOP y replantear.

### 2. Subagentes
- Usar subagentes para mantener el contexto principal limpio.
- Delegar: research, exploración, análisis paralelo.

### 3. Self-improvement loop
- Después de cualquier corrección del usuario sobre tu trabajo de mantenimiento: actualizar `tasks/lessons.md` (no `/LESSONS.md`, que es de Claude Design).
- Escribir reglas que prevengan el mismo error.
- Leer `tasks/lessons.md` en cada bootup.

### 4. Verificación antes de declarar completo
- Nunca marcar una tarea completa sin demostrarlo (diff, grep de referencias rotas, `git status` limpio).
- Preguntarse: "¿queda algún duplicado, referencia rota, o contenido borrado en vez de archivado?"

### 5. Bug fixing autónomo
- Cuando llega un bug report sobre `generate_pdf.py` u otro script: resolver directamente.
- Ir a logs, errores, archivos fuente — resolver sin pedir guía.

---

## GESTIÓN DE TAREAS

1. Escribir el plan en `tasks/todo.md` con ítems chequeables.
2. Check-in antes de iniciar implementación.
3. Marcar ítems completos a medida que avanza.
4. Resumen de alto nivel en cada paso.
5. Actualizar `tasks/lessons.md` después de correcciones.

---

## PRINCIPIOS CORE

- **Simplicity First:** Cada cambio tan simple como sea posible.
- **No Laziness:** Causa raíz. Sin fixes temporales. Standard de senior.
- **No Implied Intent:** Tocar solo lo necesario. Sin side effects.
- **Archivar, no borrar:** contenido obsoleto va a `_archive/`, nunca se elimina — salvo duplicados exactos y confirmados (mismo contenido, un solo archivo canónico debe sobrevivir).
