# Lessons — Celsux 360 Design System

> Lecciones de las sesiones de **Claude Design** (generación de piezas). No confundir con `tasks/lessons.md`, que es del pipeline de Claude Code.

Aprendizajes acumulados. Leer antes de generar cualquier pieza nueva.
Actualizar esta lista después de cada corrección que el usuario haga sobre un output.

<!--
Formato de cada entrada:
## [Fecha] — [Tema]
**Error:** qué salió mal
**Causa:** por qué pasó
**Regla:** qué hacer diferente de ahora en más
-->

## 2026-05-15 — Tipografía y logo en piezas de catálogo
**Error:** Pieza generada con Barlow Condensed/Barlow y sin logo.
**Causa:** Trabajo hecho sin el design system v3 actualizado.
**Regla:** Sistema tipográfico canónico = Anton (display, mín 72px) + Oswald 700 (headline) + Open Sans 300 (body) + DM Mono (labels). Nunca entregar una pieza sin logo.

## 2026-05-15 — DM Sans y Bebas Neue retiradas
**Error:** Documentación vieja listaba DM Sans y Bebas Neue como fuentes válidas.
**Causa:** El design system evolucionó a v3 pero la documentación en prosa no se actualizó al mismo tiempo que los tokens CSS.
**Regla:** Body = Open Sans 300 siempre. Display = Anton siempre (no Bebas Neue, no Oswald ExtraBold). Ante cualquier duda tipográfica, `colors_and_type.css` es la fuente de verdad — no la prosa vieja.

## 2026-05-17 — Decks ≠ piezas personalizadas
**Error:** Se asumió que los decks institucionales llevan nombre de cliente y fecha, como si fueran propuestas personalizadas.
**Causa:** Los decks de catálogo (portada, casos de éxito, diferenciadores, cierre) son piezas institucionales fijas, no propuestas ad-hoc.
**Regla:** Ningún deck institucional incluye nombre de cliente ni fecha de propuesta. La selección de logos de clientes en "casos de éxito" es fija — nunca se reordena según el prospecto al que se le muestra.

## [Agregar próxima entrada acá]
