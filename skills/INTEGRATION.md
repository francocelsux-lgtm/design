# Integración de UI/UX Pro Max e Impeccable

**Dos nuevos skills profesionales integrados en el workflow de diseño de Celsux 360.**

## Visión general

Hemos agregado dos skills especializados que complementan el sistema de diseño de Celsux:

1. **UI/UX Pro Max** — Análisis y especificaciones técnicas de design systems
2. **Impeccable** — Auditoría, pulido y QA de interfaces

Estos skills **no reemplazan** la identidad visual de Celsux ni los skills existentes. Son **herramientas técnicas** que mejoran calidad, consistencia y documentación.

## Bootup actualizado

El orden de lectura del bootup ahora es:

| # | Archivo | Por qué |
|---|---------|---------|
| 1 | `skills/celsux-brand/brand-identity.md` | **Contrato estético.** Tipografía, colores, composición, logos. |
| 2 | `skills/celsux-brand/SKILL.md` | Clasificación de piezas y reglas de ejecución. |
| 3 | `assets/celsux-brand-prompt.md` | Identidad condensada para contexto rápido. |
| 4 | `tasks/lessons.md` | Errores anteriores y reglas derivadas. **Siempre.** |
| 5 | `skills/ui-ux-pro-max/SKILL.md` | **NUEVO.** Sistema inteligente de análisis de diseño. |
| 6 | `skills/impeccable/SKILL.md` | **NUEVO.** Auditoría y QA de interfaces. |
| 7 | `skills/canvas-design/SKILL.md` | Solo si el output es PDF o PNG. |
| 8 | `skills/frontend-design/SKILL.md` | Solo si el output es HTML o web. |

---

## Cuándo usar cada skill

### celsux-brand (SIEMPRE)
✅ Toda pieza que generes  
✅ Define paleta, tipografía, composición  
✅ Es el contrato estético de Celsux  

### ui-ux-pro-max (Análisis técnico)
- Auditar design system de propuesta existente
- Generar especificaciones de color y tipografía
- Documentar tokens CSS de componentes
- Mejorar accesibilidad técnica de interface
- Proponer paletas alternativas basadas en psicología

### impeccable (QA y pulido)
- Verificar accesibilidad, performance, responsive
- Eliminar patrones genéricos y IA-isms
- Documentar componentes reutilizables
- Paso final de audit antes de entregar
- Extraer design tokens de código

### canvas-design (Output PNG/PDF)
- Después de seguir celsux-brand
- Si el output es imagen/PDF
- Generar visual final

### frontend-design (Output HTML/web)
- Después de seguir celsux-brand
- Si el output es HTML/web
- Generar interface interactiva

---

## Workflows por tipo de pieza

### 1. Post para LinkedIn / Social (PNG)

```
1. Bootup (read celsux-brand + ui-ux-pro-max + impeccable)
2. Diseñar con canvas-design
3. Audit visual: /impeccable critique
4. Export final
```

### 2. Propuesta comercial (HTML)

```
1. Bootup completo (todos los skills)
2. Planificar: /impeccable shape
3. Diseñar con frontend-design
4. Audit técnico: /impeccable audit
5. Critique UX: /impeccable critique
6. UI/UX Pro Max: recomendaciones de mejora
7. Polish final: /impeccable polish
8. Entrega
```

### 3. Catálogo de servicios (multi-página PDF)

```
1. Bootup completo
2. Diseñar con canvas-design (componentes reutilizables)
3. Audit: /impeccable extract (documentar componentes)
4. UI/UX Pro Max: generar design tokens
5. /impeccable document (crear DESIGN.md)
6. Export final
```

### 4. Landing page o web interactiva

```
1. Bootup completo
2. Shape: /impeccable shape (planificar UX)
3. Diseñar con frontend-design
4. Audit: /impeccable audit (a11y, responsive, performance)
5. UI/UX Pro Max: recomendaciones técnicas
6. Critique: /impeccable critique (UX y tono)
7. Polish: /impeccable polish (ready to ship)
8. Extract: /impeccable extract (componentes reutilizables)
```

---

## Reglas de integración

### ✅ SÍ, usa UI/UX Pro Max para:
- Especificaciones técnicas de color, tipografía, spacing
- Análisis de accesibilidad y performance
- Documentación de tokens CSS
- Recomendaciones de mejora de interfaces existentes

### ❌ NO, no uses UI/UX Pro Max para:
- Reemplazar decisiones de celsux-brand
- Generar piezas finales (usa canvas-design o frontend-design)
- Trabajar sin antes leer brand-identity.md

### ✅ SÍ, usa Impeccable para:
- Auditar antes de entregar
- Eliminar IA-isms y patrones genéricos
- Documentar componentes
- Verificar a11y y responsive
- Paso final de QA

### ❌ NO, no uses Impeccable para:
- Generar diseño desde cero
- Reemplazar decisiones creativas
- Auditar sin contexto (siempre especifica audiencia y restricciones)

---

## Cómo invocar en la práctica

### Analizar una pieza existente

```
Usuario: "Audita esta propuesta con UI/UX Pro Max e Impeccable"

Claude: 
1. Lee contexto (celsux-brand, UI/UX Pro Max, Impeccable)
2. /impeccable audit [archivo.html]
3. Recomendaciones de UI/UX Pro Max:
   - Paleta: ¿coherente con Celsux? Mejoras
   - Tipografía: ratios, contraste, accesibilidad
   - Componentes: patrones identificados
4. /impeccable critique
5. /impeccable polish
6. Resumen de recomendaciones priorizadas
```

### Crear nueva pieza con especificaciones

```
Usuario: "Propuesta para Coca-Cola, target ejecutivos, tono premium"

Claude:
1. Bootup (todos los skills)
2. /impeccable init (o manual: crea PRODUCT.md)
3. UI/UX Pro Max: propone paleta y tipografía premium
4. canvas-design o frontend-design: genera pieza
5. /impeccable audit + critique + polish
6. Entrega
```

### Documentar design system

```
Usuario: "Documenta el design system de nuestros catálogos"

Claude:
1. /impeccable extract (saca componentes de catálogos existentes)
2. UI/UX Pro Max: genera tokens CSS
3. /impeccable document (crea DESIGN.md)
4. Output: PRODUCT.md + DESIGN.md + especificaciones
```

---

## Integración con CLAUDE.md

**Nota:** CLAUDE.md menciona "siempre main", pero para esta tarea específica trabaja en la rama designada `claude/load-design-skills-d02yr6`.

El bootup oficial sigue siendo:
1. `skills/celsux-brand/brand-identity.md`
2. `skills/celsux-brand/SKILL.md`
3. `assets/celsux-brand-prompt.md`
4. `tasks/lessons.md`

**Adicional (si es tarea de análisis/auditoría/documentación):**
5. `skills/ui-ux-pro-max/SKILL.md`
6. `skills/impeccable/SKILL.md`

---

## Cambios de estructura

```
skills/
├── celsux-brand/
│   ├── brand-identity.md
│   └── SKILL.md
├── ui-ux-pro-max/              ← NUEVO
│   ├── SKILL.md
│   └── README.md
├── impeccable/                  ← NUEVO
│   ├── SKILL.md
│   └── README.md
├── canvas-design/
│   └── SKILL.md
├── frontend-design/
│   └── SKILL.md
├── INTEGRATION.md               ← Este archivo
└── README.md (si existe)
```

---

## Principios de uso

1. **Celsux brand es siempre primero** — UI/UX Pro Max e Impeccable complementan, no reemplazan
2. **Analiza antes de diseñar** — Usa UI/UX Pro Max para especificaciones
3. **Audita antes de entregar** — Usa Impeccable como QA final
4. **Documenta siempre** — Genera DESIGN.md y PRODUCT.md en proyectos grandes
5. **Extrae componentes** — Impeccable extract para reutilización

---

## Próximos pasos

- Usar estos skills en nuevas propuestas
- Documentar componentes de catálogos existentes con Impeccable
- Generar design tokens de Celsux con UI/UX Pro Max
- Crear DESIGN.md oficial para el design system de Celsux

---

**Recuerda:** El objetivo es mejorar calidad, consistencia y profesionalismo de cada pieza. Estos skills son guardianes de esa calidad.
