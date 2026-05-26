# PM Skills — Toolkit de Producto para Claude Code

Un conjunto de skills para Claude Code diseñado para apoyar el día a día de personas que trabajan en producto. Cubre el ciclo completo: desde el discovery y la ideación hasta el lanzamiento, el cierre y la mejora continua.

---

## Requisitos

- [Claude Code](https://claude.ai/code) instalado
- Acceso a Claude Code CLI o la app de escritorio

---

## Cómo empezar

### 1. Clonar el repositorio

```bash
git clone https://github.com/Manuelhenao95/pm_skills.git
cd pm_skills
```

### 2. Abrir el proyecto en Claude Code

```bash
claude
```

O desde la app de escritorio: `File → Open Folder` y selecciona la carpeta `pm_skills`.

### 3. Configurar el contexto de tu empresa

Al abrir el proyecto por primera vez, Claude te guiará automáticamente. También puedes correr:

```
/create_company_context
```

Este paso es obligatorio — sin el contexto de tu empresa, las skills trabajan sin información de tus productos, usuarios y métricas.

### 4. Empezar a trabajar

Para cualquier trabajo nuevo de producto, escribe `/kick_off` o simplemente describe lo que necesitas en lenguaje natural. Claude identificará el skill correcto automáticamente.

---

## Skills disponibles

### Configuración

| Skill | Descripción |
|---|---|
| `/create_company_context` | Configura el contexto de tu empresa y productos — primer paso obligatorio |
| `/update_context` | Actualiza el contexto después de un lanzamiento, retro o cambio de OKRs |

### Flujo de producto

| Skill | Descripción |
|---|---|
| `/kick_off` | Punto de entrada para cualquier trabajo nuevo — clasifica el tamaño y define el flujo |
| `/brainstorm` | Sesiones de ideación estructuradas con frameworks de producto (JTBD, HMW, OST, etc.) |
| `/opportunity_brief` | Documenta y valida una oportunidad antes de comprometer al equipo en un PRD |
| `/write_prd` | Redacta el PRD completo con requerimientos priorizados y criterios de aceptación |
| `/design_brief` | Prepara el handoff de producto a diseño con todo el contexto para entrar a Figma |
| `/write_stories` | Convierte requerimientos en user stories con criterios de aceptación (Given/When/Then) |

### Cierre de ciclo

| Skill | Descripción |
|---|---|
| `/retro` | Facilita una retrospectiva con aprendizajes y acciones concretas |
| `/metrics_review` | Evalúa los resultados de un lanzamiento contra los objetivos del PRD |
| `/release_notes` | Genera notas de lanzamiento para usuarios, equipo y stakeholders |

### Incidencias

| Skill | Descripción |
|---|---|
| `/bug-reporter` | Documenta bugs mediante conversación guiada y los sube a Notion automáticamente |

---

## Cómo funciona el flujo

```
DISCOVERY          DEFINICIÓN                   EJECUCIÓN          CIERRE
────────────────────────────────────────────────────────────────────────────
/kick_off          /brainstorm                  /write_prd         /release_notes
                   /opportunity_brief           /design_brief      /metrics_review  → /update_context
                                                /write_stories     /retro
```

**Tier L (Épico):** flujo completo con discovery y documentación extensa.
**Tier M (Feature):** flujo estándar sin discovery formal.
**Tier S (Quick Win):** mini spec directo + stories si aplica.

`/kick_off` clasifica automáticamente el trabajo en el tier correcto.

---

## Estructura del proyecto

```
pm_skills/
├── CLAUDE.md                          ← instrucciones automáticas para Claude
├── .claude/
│   └── commands/                      ← skills (slash commands)
│       ├── kick_off.md
│       ├── create_company_context.md
│       ├── update_context.md
│       ├── brainstorm.md
│       ├── opportunity_brief.md
│       ├── write_prd.md
│       ├── design_brief.md
│       ├── write_stories.md
│       ├── retro.md
│       ├── metrics_review.md
│       ├── release_notes.md
│       └── bug-reporter.md
└── references/
    ├── company-context-template.md    ← template para crear tu contexto
    ├── frameworks-detalle.md          ← guías de JTBD, HMW, OST y más
    ├── ejemplos-producto.md           ← ejemplos de sesiones de brainstorming
    ├── structure.md                   ← estructura de reportes de bugs
    └── notion-integration.md          ← config de integración con Notion
```

> `references/company-context.md` está en `.gitignore` — cada equipo genera el suyo con `/create_company_context`.

---

## Configurar la integración con Notion (opcional)

El skill `/bug-reporter` puede crear páginas en Notion automáticamente. Para activarlo, crea el archivo `references/notion-integration.md` localmente (no se incluye en el repositorio) con la siguiente estructura:

```markdown
# Integración con Notion — Bug Reporter

## Configuración
DATABASE_ID: [ID de tu base de datos de bugs en Notion]

## Mapeo de campos
[Ver estructura en references/structure.md]
```

Completa el `DATABASE_ID` con el ID de tu base de datos en Notion y verifica que los valores de las propiedades Select coincidan con los configurados en tu base de datos.

Sin este archivo, el skill igual funciona y entrega el reporte en formato Markdown para subirlo manualmente.

---

## Contribuir

¿Tienes ideas para nuevas skills o mejoras a las existentes? Abre un PR con tus cambios en `.claude/commands/` o `references/`.
