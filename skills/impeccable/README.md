# Impeccable

**23 comandos de auditoría, pulido y mejora de interfaces. 60 reglas determinísticas de detección de IA-isms y patrones genéricos.**

## Quick Start

Este skill ya está integrado. Para usarlo en tus diseños:

### 1. Bootup (siempre primero)
Lee en orden:
1. `/home/user/design/skills/celsux-brand/brand-identity.md` — identidad visual de Celsux
2. `/home/user/design/skills/impeccable/SKILL.md` — este skill
3. Tu pieza específica

### 2. Usar en tu trabajo

**Para primer proyecto Impeccable:**
```
"/impeccable init"
→ Responde preguntas sobre audiencia y brand
→ Genera PRODUCT.md y DESIGN.md
→ Sugiere próximos comandos
```

**Para auditar pieza existente:**
```
"/impeccable audit [archivo.html o descripción]"
→ Verifica: accesibilidad, performance, responsive
```

**Para critique de diseño:**
```
"/impeccable critique [archivo o descripción]"
→ Revisa: jerarquía visual, claridad, tono emocional
```

**Para pulir antes de entregar:**
```
"/impeccable polish [archivo]"
→ Paso final: verifica todo antes de ship
```

## 60 Reglas determinísticas

Detecta automáticamente:

| Categoría | Qué detecta |
|-----------|------------|
| **Tipografía** | Inter por defecto, tracking inconsistente, line-height genérico |
| **Color** | Gradientes púrpura-azul SaaS, contraste bajo, grises sobre color |
| **Componentes** | Cards anidadas, iconos genéricos, nesting excesivo |
| **Layout** | Márgenes inconsistentes, padding al azar, grid roto |
| **Interacción** | States hover/focus faltantes, botones sin feedback |
| **Responsive** | Breakpoints inconsistentes, móvil no testeable |
| **Accesibilidad** | Alt text faltante, labels no vinculados, ratios bajos |
| **Performance** | Imágenes pesadas, animaciones jank, CSS no limpiado |

## 23 Comandos disponibles

| Comando | Cuándo usar |
|---------|-------------|
| `init` | Primera vez en un proyecto |
| `craft` | Shape → build → iterate completo |
| `shape` | Planificar UX/UI antes de codificar |
| `audit` | Verificación técnica (a11y, perf, responsive) |
| `critique` | Review de UX (hierarchy, clarity) |
| `polish` | Paso final antes de ship |
| `extract` | Sacar componentes reutilizables |
| `document` | Generar DESIGN.md desde código |
| `component` | Documentar componente para design system |
| `token` | Extraer design token (color, spacing, type) |
| `bolder` | Amplificar diseño aburrido |
| `quieter` | Simplificar y reducir ruido visual |
| `animate` | Agregar transiciones y micro-interacciones |
| `distill` | Simplificar hierarchy |
| `contrast` | Mejorar contraste y legibilidad |
| `spacing` | Optimizar rhythm del espacio blanco |
| `scale` | Revisar ratios tipográficos |
| `align` | Verificar grid y alineación |
| `palette` | Audit de paleta de color |
| `type` | Audit de tipografía |
| `responsive` | Audit de mobile/tablet/desktop |
| `iterate` | Ciclo rápido de mejora |
| `reference` | Buscar referencias visuales |

## Integración con Celsux

✅ **QA final** antes de entregar  
✅ **Detección de IA-isms** — elimina patrones genéricos  
✅ **Documentación de design system** — extrae especificaciones  
✅ **Guía técnica viva** — genera DESIGN.md y PRODUCT.md  
✅ **No reemplaza** brand identity — complementa y audita  

## Flujo recomendado en Celsux

```
Idea → Bootup (brand-identity.md)
    ↓
Diseño (canvas-design o frontend-design)
    ↓
Audit técnico: /impeccable audit
    ↓
Review UX: /impeccable critique
    ↓
Pulir: /impeccable polish
    ↓
Extraer componentes: /impeccable extract
    ↓
Entrega final
```

## Casos de uso real en Celsux

### 1. Nueva propuesta comercial (HTML)

```
/impeccable init
→ Responde: "Product" o "Brand"
→ Describe Celsux y objetivo
→ Genera PRODUCT.md y DESIGN.md

/impeccable audit [archivo.html]
→ Verifica a11y, responsive, performance

/impeccable critique
→ Revisa hierarchy y tono

/impeccable polish
→ Último pass antes de enviar a cliente
```

### 2. Documentar catálogo reutilizable

```
/impeccable extract [catalogo.html]
→ Extrae componentes y tokens

/impeccable component "Tarjeta de Servicio"
→ Documenta estructura y variantes

/impeccable token "color" 
→ Especifica paleta en CSS
```

### 3. Mejorar propuesta genérica

```
/impeccable critique
→ Identifica problemas de hierarchy

/impeccable bolder
→ Amplifica impacto visual

/impeccable contrast
→ Mejora legibilidad
```

### 4. QA final de flyer

```
/impeccable audit
→ Verifica antes de exportar

/impeccable responsive
→ Comprueba en todos los tamaños

/impeccable polish
→ Ready to ship
```

## Prompts de ejemplo

### Audit completo
```
"/impeccable audit [archivo.html]

Luego, verifica:
- Accesibilidad: WCAG AA, contraste 4.5:1, font size mínimo 14px
- Responsive: mobile (375px), tablet (768px), desktop (1440px)
- Performance: CSS utilizado, imágenes optimizadas
- Tipografía: coherencia, ratios legibles
- Componentes: están documentados, son reutilizables"
```

### Critique de UX
```
"/impeccable critique [descripción de pieza]

Específicamente:
- Jerarquía visual: ¿cuál es el focal point?
- Claridad: ¿entiende el usuario qué hacer?
- Tono emocional: ¿qué siente? ¿coincide con Celsux?
- Call-to-action: ¿es clara? ¿suficientemente destacada?
- Spacing: ¿hay breathing room? ¿o está apretado?"
```

### Polir antes de entregar
```
"/impeccable polish [archivo]

Checklist final:
- Colores: respeta paleta de Celsux (#E8001D acento, #0A0A0A/#F5F5F5 base)
- Tipografía: Anton, Oswald 700, Open Sans 300, DM Mono (según contexto)
- Logo: presente y bien posicionado
- Contacto: www.celsux.com.ar, mail, teléfono (si aplica)
- Responsive: testeable en mobile
- Accesibilidad: alt text, contraste, labels"
```

## Output esperado

Impeccable genera:

- **Reporte de audit:** Severidad, issue, solución
- **PRODUCT.md:** Contexto del proyecto (audiencia, brand, voz)
- **DESIGN.md:** Sistema de diseño vivo (paleta, tipo, componentes, tokens)
- **Especificaciones de token:** CSS variables listas para aplicar
- **Recomendaciones priorizadas:** Qué arreglar primero

## No es para...

- ❌ Generar diseño desde cero (usa canvas-design o frontend-design primero)
- ❌ Crear sin contexto (siempre especifica audiencia, brand, restricciones)
- ❌ Reemplazar diseño humano (audita, mejora, pero no reemplaza idea)
- ❌ Ignorar el brief original (verifica que las mejoras van alineadas)

## Cómo funciona

1. **Análisis determinístico:** 60 reglas sin LLM (funciona offline)
2. **Critique de LLM:** Análisis de UX y emoción (si lo solicitas)
3. **Generación de specs:** DESIGN.md, PRODUCT.md, tokens CSS
4. **Iteración rápida:** /impeccable iterate para ciclo shape-review-refine

## Integración con otros skills

| Skill | Cómo combinar |
|-------|--------------|
| `celsux-brand` | Brand es constraint, Impeccable verifica cumplimiento |
| `ui-ux-pro-max` | Genera specs técnicas, Impeccable audita y verifica |
| `canvas-design` | Canvas genera PNG, Impeccable audita HTML preview |
| `frontend-design` | Frontend genera HTML, Impeccable audita antes de publicar |

## Links útiles

- **Oficial:** https://impeccable.style
- **GitHub:** https://github.com/pbakaus/impeccable
- **CLI:** Disponible en este proyecto
- **Docs:** Generadas por `/impeccable init`

---

**Principio:** No genera, pero pulsa. Usa como guardia de calidad técnica y QA visual final antes de cualquier entrega.
