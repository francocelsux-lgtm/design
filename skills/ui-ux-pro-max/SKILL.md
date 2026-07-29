---
name: ui-ux-pro-max
description: >
  Sistema de diseño inteligente con 84 estilos UI, 192 paletas de color, 74 pares tipográficos,
  98 pautas UX y 25 tipos de gráficos. Activar cuando necesites análisis profundo de UI/UX,
  recomendaciones de design system o mejora técnica de interfaces.
---

# UI/UX Pro Max — Skill de Inteligencia de Diseño

Sistema profesional de diseño impulsado por IA que proporciona análisis avanzado, recomendaciones de design system y guías de UI/UX.

## Cuándo usar

- **Análisis de design system:** Necesitas revisar y mejorar la coherencia visual de un proyecto
- **Recomendaciones de paleta:** Buscas paletas de color optimizadas basadas en psicología del color
- **Guidelines de tipografía:** Necesitas pares tipográficos coherentes y accesibles
- **Mejora de UX:** Revisión de patrones de interacción y usabilidad
- **Análisis técnico:** Verificación de accesibilidad, performance visual y responsive design
- **Documentación de tokens:** Necesitas generar tokens CSS/design system desde cero

## Características principales

- **84 Estilos UI predefinidos** con componentes listos para adaptar
- **192 Paletas de color** categorizadas por industria y psicología
- **74 Pares tipográficos** probados en accesibilidad y legibilidad
- **98 Pautas UX** de patrones comprobados
- **25 Tipos de gráficos** con especificaciones de visualización
- **Soporte para 22 stacks tecnológicos** (React, Vue, Svelte, etc.)

## Integración con Celsux

### No reemplaza, complementa
Este skill NO reemplaza el brand identity de Celsux (`skills/celsux-brand/brand-identity.md`).

**Regla:** Siempre primero:
1. Lee `skills/celsux-brand/brand-identity.md` para fijar identidad visual
2. Usa UI/UX Pro Max para análisis, mejora técnica o documentación
3. El output final debe respetar paleta, tipografía y composición de Celsux

### Casos de uso en Celsux

| Caso | Cómo usar |
|------|-----------|
| Documentar design system interno | Usa UI/UX Pro Max para generar tokens y especificaciones |
| Mejorar accesibilidad de una pieza | Solicita audit de contraste, tipografía y responsive |
| Proponer paletas alternativas | Solicita 3 paletas basadas en psicología para público objetivo |
| Crear componentes reutilizables | Usa para extraer y documentar patrones de una pieza |
| Verificar usabilidad de interface | Solicita critique de UX en piezas HTML/web |

## Flujo de trabajo

```
1. Bootup → lee brand-identity.md y este skill
2. Identifica necesidad (análisis, mejora, documentación)
3. Invoca UI/UX Pro Max con contexto de Celsux
4. Output se adapta al design system de Celsux
5. Integra recomendaciones en pieza final
```

## Comandos disponibles

El skill está disponible vía prompt directo:

```
"Analiza [archivo/código] con UI/UX Pro Max para [necesidad específica]"
"Genera una paleta de color para [público/contexto] usando UI/UX Pro Max"
"Audit de accesibilidad y tipografía con UI/UX Pro Max"
"Extrae componentes reutilizables con UI/UX Pro Max"
```

## Limitaciones

- **No genera piezas finales directamente** — genera especificaciones y recomendaciones
- **No reemplaza brand guidelines** — debe respetar identidad de Celsux
- **Requiere contexto claro** — especificar público, contexto y restricciones de marca
- **Output es técnico** — traduce recomendaciones a CSS/HTML/diseño visual después

## Referencias

- **Oficial:** https://uupm.cc
- **Repo:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Docs:** Incluye 192 paletas, 74 pares tipo, 98 pautas UX

---

**Next:** Para integrar con Celsux, combina:
1. Especificaciones técnicas de UI/UX Pro Max
2. Brand identity de Celsux
3. Output en canvas-design (PDF) o frontend-design (HTML)
