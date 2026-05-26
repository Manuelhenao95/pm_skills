---
name: update-context
description: >
  Actualizar el archivo company-context.md con cambios recientes en la empresa o los productos. Usar al cierre de un ciclo de producto, después de un lanzamiento, al inicio de un nuevo período de OKRs, o cuando el usuario indique que algo cambió. También se invoca automáticamente al finalizar los skills de cierre (retro, metrics_review, release_notes) si hay información que deba reflejarse en el contexto. Frases que deben disparar este skill: "actualiza el contexto", "cambiaron los OKRs", "lanzamos X", "quiero actualizar la información de la empresa", "hay cambios en el producto".
---

# Update Context

Actualizar el archivo `references/company-context.md` con los cambios recientes sin rehacer todo desde cero. El objetivo es mantener el contexto vivo y preciso para que las demás skills trabajen con información actualizada.

---

## Antes de iniciar

Leer `references/company-context.md` para conocer el estado actual del contexto. Si el archivo no existe, sugerir correr `/create_company_context` en su lugar.

---

## Paso 1: Identificar qué cambió

Si el usuario viene de un skill de cierre (`/retro`, `/metrics_review`, `/release_notes`), usar la información de esa sesión directamente — no preguntar de nuevo.

Si el usuario llega directamente a este skill, preguntar en un solo mensaje:

> "¿Qué cambió desde la última vez que actualizamos el contexto? Puede ser cualquier cosa: nuevos OKRs, un producto que lanzó, cambios en el equipo, nuevas métricas, ajustes en la metodología."

---

## Paso 2: Revisar secciones por probabilidad de cambio

Según lo que el usuario mencione, enfocarse en las secciones más relevantes. No revisar todo si no es necesario.

### 🔴 Alta frecuencia de cambio

**Objetivos actuales (OKRs)**
Preguntar solo si el período cambió o si el usuario lo menciona:
- ¿Cuáles son los objetivos del período actual?
- ¿Cambió la prioridad de algún producto?

**Estado de productos**
Preguntar si hubo lanzamientos recientes:
- ¿Algún producto cambió de estado? (Beta → Producción, En desarrollo → Beta)
- ¿Se descontinuó o pausó algún producto?
- ¿Hay algún producto nuevo que agregar?

### 🟡 Frecuencia media

**Métricas clave**
Revisar si hubo un metrics review reciente:
- ¿Cambió la métrica North Star de algún producto?
- ¿Se agregaron o eliminaron KPIs?
- ¿Hay nuevos baselines o targets?

**Modelo de negocio**
Revisar si hubo cambios estratégicos:
- ¿Cambió cómo genera ingresos la empresa?
- ¿Hay nuevos segmentos de mercado o clientes?

### 🟢 Baja frecuencia

**Cómo trabajan**
Revisar después de retros importantes:
- ¿Cambió la metodología o alguna herramienta?
- ¿Cambió el proceso de discovery, diseño o entrega?

**Glosario**
Revisar si aparecieron nuevos términos internos:
- ¿Hay términos nuevos que Claude debería conocer?
- ¿Cambió el significado de algún término existente?

---

## Paso 3: Actualizar el archivo

Con la información recopilada, editar **solo las secciones que cambiaron** en `references/company-context.md`. No tocar las secciones que no tuvieron cambios.

Para cada sección modificada:
1. Preservar el formato y estructura existente
2. Reemplazar únicamente los valores desactualizados
3. Agregar una nota al final del archivo con la fecha de la última actualización

Formato de la nota de actualización:
```markdown
---
*Última actualización: [fecha] — [breve descripción de qué cambió]*
```

Si hay múltiples actualizaciones acumuladas, mantener solo la más reciente.

---

## Paso 4: Confirmar los cambios

Mostrar un resumen de lo que se actualizó antes de guardar:

> "Estos son los cambios que voy a aplicar al contexto:
> - **[Sección]**: [qué cambió]
> - **[Sección]**: [qué cambió]
>
> ¿Los confirmas?"

Si el usuario aprueba, aplicar los cambios. Si quiere ajustar algo, corregir antes de guardar.

---

## Reglas

- **Nunca borrar información sin confirmación explícita** — si un producto se descontinúa, marcarlo como `Descontinuado` en la tabla, no eliminarlo
- **No actualizar lo que no cambió** — editar quirúrgicamente, no reescribir
- **Si hay conflicto entre lo que dice el contexto y lo que dice el usuario**, preguntar antes de sobreescribir
- **Si el usuario no sabe qué cambió**, hacer un recorrido rápido por las secciones de alta frecuencia solamente

---

## Cuándo invocar este skill automáticamente

Los skills de cierre deben terminar con esta pregunta cuando generen información que pueda afectar el contexto:

> "¿Alguno de estos resultados debería reflejarse en el contexto de la empresa? Si es así, puedo actualizar `references/company-context.md` ahora."

Si el usuario dice que sí, invocar `/update_context` con la información de esa sesión como punto de partida.

Los skills que deben hacer esta pregunta al finalizar:
- `/retro` — cambios en metodología, herramientas o proceso
- `/metrics_review` — cambios en métricas, North Star o KPIs
- `/release_notes` — cambios en estado de productos
