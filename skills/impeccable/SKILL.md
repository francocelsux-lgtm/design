---
name: impeccable
description: >
  23 comandos de diseño frontend con 60 reglas de detección determinísticas para auditar,
  pulir y mejorar calidad técnica de interfaces. Activar para QA visual, guía de componentes,
  y estandarización de código HTML/CSS.
---

# Impeccable — Skill de Auditoría y Pulido de Frontend

Guía de diseño especializada en calidad técnica, consistencia visual y estandarización de código frontend. Detecta automáticamente patrones repetitivos y "IA-isms" (marcas de generación automática).

## Cuándo usar

- **Auditoría de calidad visual:** Revisar interfaces antes de entregar
- **Estandarización de componentes:** Asegurar consistencia en todo el proyecto
- **Mejora técnica:** Optimizar accesibilidad, performance, responsive design
- **Pulido final:** Último pass antes de shipping
- **Detección de patrones AI:** Identificar y eliminar IA-isms automáticos
- **Guía de estilo viva:** Documentar componentes y patrones reutilizables

## 23 Comandos disponibles

| Comando | Descripción |
|---------|-------------|
| `craft` | Flujo completo shape-then-build con iteración visual |
| `init` | Setup único: recolectar contexto, crear PRODUCT.md y DESIGN.md |
| `document` | Generar DESIGN.md desde código existente |
| `extract` | Extraer componentes y tokens reutilizables |
| `shape` | Planificar UX/UI antes de codificar |
| `critique` | Review de diseño UX: jerarquía, claridad, resonancia emocional |
| `audit` | Verificaciones técnicas: a11y, performance, responsive |
| `polish` | Paso final, alineación con design system, listo para ship |
| `bolder` | Amplificar diseños aburridos |
| `quieter` | Reducir complejidad visual, simplificar |
| `animate` | Agregar transiciones y micro-interacciones |
| `distill` | Simplificar hierarchy y reducir cognitive load |
| `contrast` | Mejorar contraste y legibilidad |
| `spacing` | Optimizar rhythm de espacio blanco |
| `scale` | Revisar y ajustar ratios tipográficos |
| `align` | Verificar grid y alineación |
| `iterate` | Ciclo rápido shape-review-refine |
| `reference` | Buscar referencias visuales en library |
| `component` | Documentar componente para design system |
| `token` | Extraer design token de código |
| `palette` | Audit de paleta de color |
| `type` | Audit de tipografía y legibilidad |
| `responsive` | Audit de mobile, tablet, desktop |

## 60 Reglas determinísticas

Impeccable detecta automáticamente (sin LLM, sin API key):

- **Tipografía:** Fuentes por defecto de SaaS, tracking incorrecto, line-height inconsistente
- **Color:** Gradientes púrpura-azul genéricos, contraste bajo, grises sobre color
- **Componentes:** Nesting excesivo, tarjetas en tarjetas, iconos genéricos
- **Layout:** Márgenes inconsistentes, padding inconsistente, grid sin alineación
- **Interacción:** Estados hover/focus faltantes, botones sin feedback visual
- **Responsive:** Breakpoints inconsistentes, texto que no escala, móvil no testeable
- **Accesibilidad:** Alt text faltante, labels no asociados, ratios de contraste bajos
- **Performance:** Imágenes sin optimizar, animaciones jank, CSS no purgado

## Integración con Celsux

### Flujo recomendado

```
1. Crea pieza con canvas-design o frontend-design
2. Invoca Impeccable para audit y critique
3. Aplica recomendaciones
4. Invoca Impeccable polish para verificar quality antes de entregar
```

### Casos de uso en Celsux

| Escenario | Comando |
|-----------|---------|
| Nuevo proyecto HTML | `/impeccable init` → crea PRODUCT.md y DESIGN.md |
| Revisar propuesta comercial | `/impeccable audit` + `/impeccable critique` |
| Documentar catálogo | `/impeccable extract` → extrae componentes, `/impeccable document` |
| Mejorar propuesta genérica | `/impeccable bolder` o `/impeccable distill` según contexto |
| QA final antes de entregar | `/impeccable polish` → verifica todo antes de envío |
| Crear componente reutilizable | `/impeccable component` → documenta para design system |

## Cómo empezar

### Primera vez en un proyecto

```
1. Lee este skill (SKILL.md)
2. Invoca: `/impeccable init`
   → Responde preguntas sobre audiencia y brand
   → Genera PRODUCT.md y DESIGN.md
   → Sugiere próximos pasos
```

### En proyecto existente

```
1. Invoca: `/impeccable audit` → tecnicalidad (a11y, performance, responsive)
2. Invoca: `/impeccable critique` → diseño UX (hierarchy, clarity, tone)
3. Invoca: `/impeccable polish` → paso final
```

## Salida esperada

Impeccable genera:

- **Reporte de audit:** Lista de issues con severidad y recomendaciones
- **Design tokens:** Paleta, tipografía, spacing en CSS/código
- **Componentes documentados:** Specs y ejemplos reutilizables
- **DESIGN.md:** Guía viva de sistema de diseño
- **Reglas aplicables:** Qué reglas se violan, por qué, cómo arreglar

## Limitaciones

- **No reemplaza el design** — genera recomendaciones, no hace diseño
- **Requiere contexto:** Mejor con PRODUCT.md y DESIGN.md llenos
- **Detecta patrones, no IA creativity** — busca repetición y convención, no genera ideas nuevas
- **Código limpio necesario:** Mejora lo que existe, no refactoriza codebase

## Integración con otros skills

| Skill | Cómo combinar |
|-------|--------------|
| `celsux-brand` | Celsux brand = constraint, Impeccable audit = verificación técnica |
| `ui-ux-pro-max` | UI/UX Pro Max = recomendaciones de sistema, Impeccable = verificación |
| `canvas-design` | Canvas genera PNG/PDF, Impeccable audita HTML antes de exportar |
| `frontend-design` | Frontend genera HTML, Impeccable audita y pulsa antes de publicar |

## Referencias

- **Oficial:** https://impeccable.style
- **Repo:** https://github.com/pbakaus/impeccable
- **CLI:** `npx impeccable install` (ya incluido en este proyecto)
- **Docs:** DESIGN.md y PRODUCT.md generados por `/impeccable init`

---

**Principio:** Impeccable no genera, pero pulsa y audita con 60 reglas determinísticas. Úsalo como QA final y guardia de calidad técnica.
