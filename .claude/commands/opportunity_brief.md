---
name: opportunity-brief
description: >
  Crear un opportunity brief estructurado para evaluar si una oportunidad de producto vale la pena antes de ir a un PRD. Usar cuando el usuario quiera documentar una oportunidad, validar si algo vale la pena construir, presentar una idea a stakeholders, o decidir si avanzar al PRD. Frases que deben disparar este skill: "quiero documentar esta oportunidad", "cómo presento esta idea", "vale la pena hacer esto", "necesito justificar este feature", "quiero hacer un brief de...", "ayúdame a estructurar esta oportunidad".
---

# Opportunity Brief

Un documento ligero para evaluar si una oportunidad de producto vale la pena antes de comprometer tiempo en un PRD. El objetivo es tomar una decisión informada: ¿seguimos adelante, hacemos más discovery, o descartamos?

---

## Principio fundamental

**Sin evidencia no hay oportunidad.** Un brief sin datos es solo una opinión. Si el usuario no tiene evidencia, el skill debe señalarlo explícitamente y sugerir cómo conseguirla antes de avanzar.

---

## Paso 1: Recopilar contexto

Si el usuario viene de una sesión de `/brainstorm`, probablemente ya hay suficiente contexto. Úsalo directamente.

Si no, pregunta en un solo mensaje:
- ¿Cuál es la oportunidad o problema que quieres documentar?
- ¿Tienes algún dato o evidencia que lo respalde?
- ¿Ya tienes una dirección de solución en mente?

No hagas más de 3 preguntas. Si el usuario da contexto parcial, completa las secciones con lo disponible y marca las que faltan como `[pendiente — requiere validación]`.

---

## Paso 2: Construir el brief

Genera el documento sección por sección en este orden exacto.

---

### Sección 1: Resumen ejecutivo

2–3 líneas. La esencia del problema y la oportunidad, escrita para alguien que no tiene contexto previo.

Formato:
> [Quién] tiene [problema], lo que genera [impacto]. Existe una oportunidad de [dirección de solución] que podría [beneficio esperado].

Criterio de calidad: si alguien lee solo esta sección, debe entender por qué importa.

---

### Sección 2: El problema

Describir con precisión:
- **Qué está pasando**: el comportamiento o situación problemática
- **Quién se ve afectado**: segmento de usuario específico, no "todos los usuarios"
- **Con qué frecuencia**: ¿es un problema constante, recurrente, o puntual?
- **Cuál es el costo real**: qué pierde el usuario o el negocio (tiempo, dinero, confianza, retención)

Si el usuario viene del `/brainstorm`, usar la síntesis del diagnóstico como base.

---

### Sección 3: Evidencia

Este es el corazón del brief. Sin evidencia, no hay oportunidad — hay una hipótesis.

Tipos de evidencia válidos (en orden de peso):
1. **Datos cuantitativos**: métricas de producto, analytics, tasas de conversión, NPS, churn
2. **Feedback directo de usuarios**: entrevistas, tickets de soporte, encuestas, reseñas
3. **Benchmarks de mercado**: cómo lo resuelve la competencia, estándares del sector
4. **Señales indirectas**: búsquedas internas, workarounds que usan los usuarios, features más pedidos

Si el usuario no tiene evidencia suficiente:
> "Esta sección está incompleta. Antes de avanzar al PRD, se recomienda [acción específica: 5 entrevistas de usuario / revisar analytics de X / encuesta rápida]. Sin esta evidencia, el brief no puede respaldar una decisión de inversión."

---

### Sección 4: Hipótesis de solución

La dirección de solución, sin entrar en detalle técnico ni de diseño.

Formato sugerido:
> "Creemos que si [acción de producto], [segmento de usuario] podrá [beneficio], lo que se traducirá en [resultado de negocio]."

Incluir:
- Qué tipo de solución se plantea (nueva feature, mejora de flujo existente, cambio de modelo, integración)
- Qué NO incluye esta hipótesis (para acotar el scope desde el inicio)
- Qué debe ser validado antes de diseñar

---

### Sección 5: Tamaño de la oportunidad

Estimación del impacto potencial. Usar los parámetros del `company-context.md` si están disponibles (métricas North Star, KPIs por producto).

Evaluar al menos dos de estas dimensiones:
- **Impacto en revenue**: ¿cuántos usuarios afecta? ¿cuánto podría mejorar conversión, retención o ARPU?
- **Impacto en NPS / satisfacción**: ¿es un pain point frecuente que genera fricción medible?
- **Eficiencia operativa**: ¿reduce carga del equipo de soporte, operaciones, o ventas?

Si hay datos suficientes, construir una estimación simple:
```
Usuarios afectados: X
Mejora esperada en [métrica]: Y%
Impacto en [North Star o KPI]: Z
```

Si no hay datos para estimar, señalarlo y proponer cómo conseguirlos.

---

### Sección 6: Riesgos y supuestos

Qué debe ser verdad para que esta oportunidad funcione, y qué podría fallar.

**Supuestos críticos** — ordenados de mayor a menor riesgo:
- [Supuesto 1]: lo que se asume sobre el usuario
- [Supuesto 2]: lo que se asume sobre el mercado o la competencia
- [Supuesto 3]: lo que se asume sobre la capacidad técnica o de negocio

**Riesgos principales**:
- [Riesgo 1]: qué podría salir mal y cuál sería el impacto
- [Riesgo 2]: dependencias externas o internas que podrían bloquearlo

Para cada riesgo, indicar: **Probabilidad** (alta / media / baja) y **Mitigación posible**.

---

### Sección 7: Próximos pasos de discovery

Qué hay que validar antes de comprometerse con un PRD.

Formato de cada paso:
- **Qué validar**: la hipótesis o supuesto específico
- **Cómo**: entrevistas, prototipo, A/B test, análisis de datos, spike técnico
- **Responsable**: quién lo lleva
- **Tiempo estimado**: cuánto tarda

Si la solución ya es clara y la evidencia es sólida, esta sección puede reducirse a:
> "Evidencia suficiente para avanzar directamente al PRD. No se requiere discovery adicional."

---

### Sección 8: Decisión recomendada

Una recomendación clara. No neutral — el brief debe tomar posición.

Opciones:
- **Avanzar al PRD** — la evidencia es suficiente, la oportunidad es clara, la hipótesis es sólida
- **Hacer discovery primero** — hay supuestos críticos sin validar que podrían cambiar la dirección
- **Descartado por ahora** — el tamaño de la oportunidad no justifica la inversión en este momento

Incluir:
- La justificación de la recomendación en 2–3 líneas
- Si es "avanzar al PRD": prioridad sugerida (alta / media / baja) con justificación
- Si es "discovery primero": cuándo volver a evaluar

---

## Paso 3: Entregar el output

### Formato del documento final

```markdown
# Opportunity Brief — [Nombre de la oportunidad]

**Producto:** [Nombre del producto]
**Fecha:** [Fecha]
**Autor:** [Nombre]
**Estado:** [Borrador / En revisión / Aprobado]

---

## Resumen ejecutivo
[2–3 líneas]

## El problema
[Descripción estructurada]

## Evidencia
[Datos y fuentes]

## Hipótesis de solución
[Dirección sin detalle técnico]

## Tamaño de la oportunidad
[Estimación de impacto]

## Riesgos y supuestos
[Lista priorizada]

## Próximos pasos de discovery
[Acciones concretas o nota de que no aplica]

## Decisión recomendada
[Avanzar / Discovery / Descartar + justificación]
```

### Al entregar

Pregunta al usuario:
- ¿Quieres que lo guarde como archivo `.md` en el proyecto?
- ¿Quieres convertir esto en un PRD con `/write_prd`?
- ¿Hay alguna sección que quieras profundizar antes de compartirlo?

---

## Señales de un brief bien hecho

- El resumen ejecutivo se entiende sin leer el resto
- La sección de evidencia tiene datos reales, no suposiciones
- Los supuestos más críticos están identificados y tienen mitigación
- La decisión recomendada es clara y no ambigua
- Alguien externo al equipo podría leerlo y entender por qué importa
