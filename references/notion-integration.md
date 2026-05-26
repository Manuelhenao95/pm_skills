# Integración con Notion — Bug Reporter

> Referencia técnica para el skill `/bug-reporter`. Define el ID de la base de datos, el mapeo de campos y la estructura del payload para crear páginas en Notion.

---

## Configuración

> ⚠️ Completar esta sección antes de usar el skill en producción.

```
DATABASE_ID: [ID de la base de datos de bugs en Notion]
```

Para obtener el ID de la base de datos:
1. Abrir la base de datos de bugs en Notion
2. Copiar la URL — el ID es el string de 32 caracteres antes del `?`
3. Ejemplo: `https://notion.so/equipo/[ESTE-ES-EL-ID]?v=...`

---

## Herramienta a usar

Usar la herramienta MCP `notion-create-pages` disponible en el entorno. Esta herramienta crea una nueva página dentro de la base de datos configurada.

---

## Mapeo de campos

| Campo del reporte | Propiedad en Notion | Tipo en Notion |
|---|---|---|
| `title` | `Nombre` / `Title` | Title |
| `date` | `Fecha de reporte` | Date |
| `status` | `Estado` | Select |
| `severity_label` | `Severidad` | Select |
| `app` | `Aplicativo` | Select |
| `reporter_name` | `Reportado por` | Rich text |
| `reporter_email` | `Email` | Email |
| `evidence_link` | `Evidencias` | URL |
| `browser` | `Navegador` | Rich text |
| `device` | `Dispositivo` | Rich text |

> Ajustar los nombres de propiedades según los nombres exactos que estén configurados en la base de datos de Notion.

---

## Estructura del contenido de la página

El cuerpo de la página debe seguir este orden de bloques:

### 1. Descripción

```
[Encabezado H2] Descripción
[Párrafo] {description}
```

### 2. Pasos para reproducir

```
[Encabezado H2] Pasos para reproducir
[Numerado 1] {steps[0]}
[Numerado 2] {steps[1]}
[Numerado n] {steps[n]}
```

### 3. Comportamiento actual

```
[Encabezado H2] Comportamiento actual
[Párrafo] {actual_behavior}
```

### 4. Comportamiento esperado

```
[Encabezado H2] Comportamiento esperado
[Párrafo] {expected_behavior}
```

### 5. Impacto (solo si severity_description está disponible)

```
[Encabezado H2] Impacto
[Párrafo] {severity_description}
```

### 6. Evidencias (solo si evidence_link está disponible)

```
[Encabezado H2] Evidencias
[Párrafo] Ver adjuntos: {evidence_link}
```

---

## Valores de Select

Los valores de las propiedades tipo Select deben coincidir exactamente con las opciones configuradas en Notion. Si un valor no existe, Notion lo rechazará.

### Estado
- `Nuevo`
- `En revisión`
- `En progreso`
- `En QA`
- `Resuelto`
- `Cerrado`
- `Diferido`

### Severidad
- `Crítica`
- `Alta`
- `Media`
- `Baja`

### Aplicativo
> Completar con los valores exactos configurados en la base de datos de Notion. Deben coincidir con los aplicativos listados en `references/structure.md`.

---

## Manejo de errores

| Situación | Respuesta al usuario |
|---|---|
| Conexión exitosa, página creada | Confirmar con link a la página si está disponible |
| Error de autenticación (401) | "No tengo permisos para acceder a Notion. Verificar que la integración esté conectada." |
| Base de datos no encontrada (404) | "No encontré la base de datos configurada. Verificar el DATABASE_ID en `references/notion-integration.md`." |
| Valor de Select inválido | "El valor '[valor]' no existe en Notion para el campo '[campo]'. Verificar las opciones configuradas." |
| Error genérico | Entregar el reporte completo en Markdown para que el usuario lo suba manualmente |

En caso de cualquier error, nunca perder el reporte — entregarlo siempre en formato Markdown como fallback.

---

## Reporte en formato Markdown (fallback)

Si la integración falla, entregar el reporte en este formato para que el usuario lo pueda copiar y pegar manualmente:

```markdown
# [title]

**Fecha:** [date]
**Severidad:** [severity_label]
**Aplicativo:** [app]
**Estado:** Nuevo
**Reportado por:** [reporter_name] — [reporter_email]

---

## Descripción
[description]

## Pasos para reproducir
1. [step 1]
2. [step 2]
3. [step n]

## Comportamiento actual
[actual_behavior]

## Comportamiento esperado
[expected_behavior]

## Impacto
[severity_description o "No especificado"]

## Evidencias
[evidence_link o "Sin evidencias adjuntas"]

## Entorno
- Navegador: [browser o "No aplica"]
- Dispositivo: [device o "No especificado"]
```
