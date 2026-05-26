---
name: metrics-review
description: >
  Revisar y analizar los resultados de una feature o iniciativa después del lanzamiento. Usar cuando el equipo quiera evaluar si lograron el impacto esperado, entender qué movió la aguja y qué no, y extraer aprendizajes para el siguiente ciclo. Frases que deben disparar este skill: "quiero revisar los resultados de...", "cómo nos fue con...", "analicemos las métricas de...", "el feature que lanzamos está funcionando?", "hagamos el metrics review de...". Al finalizar, preguntar si los resultados implican cambios en métricas o KPIs que deban reflejarse en el contexto de la empresa.
---

# Metrics Review

Evaluar los resultados de una iniciativa de producto comparando los datos reales contra los objetivos del PRD. El objetivo es aprender, no justificar — los números que no movieron la aguja son tan valiosos como los que sí lo hicieron.

---

## Antes de iniciar

Leer `references/company-context.md` para conocer:
- Las métricas North Star de cada producto
- Los KPIs de seguimiento
- Los objetivos actuales del período

Si existe un PRD de la iniciativa a revisar, pedirlo o buscarlo — contiene las métricas de éxito y los targets definidos originalmente.

---

## Paso 1: Definir el alcance de la revisión

Preguntar en un solo mensaje:

> "¿Qué iniciativa o feature quieres revisar? Y si tienes los datos a mano, compártelos — números, capturas de dashboard, lo que tengas."

Identificar:
- Qué se lanzó y cuándo
- Cuánto tiempo lleva en producción (mínimo recomendado: 2 semanas para tener datos significativos)
- Si hay un PRD o brief con los objetivos originales

Si llevan menos de 2 semanas desde el lanzamiento, señalarlo:
> "Es pronto para sacar conclusiones definitivas — los datos pueden no ser representativos todavía. Podemos hacer una revisión preliminar ahora y una definitiva en [fecha]."

---

## Paso 2: Recolectar los datos

Pedir al usuario que comparta los datos disponibles. Organizar en dos columnas:

| Métrica | Target (del PRD) | Resultado real | Delta |
|---|---|---|---|
| [North Star o KPI principal] | [objetivo] | [dato real] | [+/- %] |
| [Métrica secundaria] | [objetivo] | [dato real] | [+/- %] |
| [Métrica de guardia] | [no empeorar] | [dato real] | [+/- %] |

Si no hay PRD con targets definidos, preguntar:
- ¿Cuál era la expectativa o hipótesis antes de lanzar?
- ¿Hay un baseline histórico para comparar?

Si no hay ningún dato todavía, señalarlo y ayudar a definir qué instrumentar antes de volver a revisar.

---

## Paso 3: Analizar los resultados

Para cada métrica, ir más allá del número:

### Si la métrica mejoró según lo esperado
- ¿A qué se atribuye el resultado? ¿Qué funcionó?
- ¿Hay algún segmento de usuario donde mejoró más que en otros?
- ¿Hay riesgo de que el resultado sea temporal (efecto novedad)?

### Si la métrica no se movió
- ¿El feature llegó a los usuarios correctos?
- ¿Hubo problemas de adopción, descubrimiento o usabilidad?
- ¿El problema que resolvimos era realmente el cuello de botella?

### Si la métrica empeoró
- ¿Es consecuencia directa del feature o hay variables externas?
- ¿Hay algún segmento especialmente afectado?
- ¿Se requiere acción inmediata o es un efecto esperado de transición?

### Métricas de guardia
Revisar siempre si alguna métrica colateral empeoró aunque no fuera el objetivo:
- Retención, churn, soporte, NPS, errores técnicos

---

## Paso 4: Extraer aprendizajes

Estructurar los aprendizajes en tres categorías:

**Lo que aprendimos sobre el usuario**
- ¿El comportamiento fue el esperado?
- ¿Hay patrones de uso que no anticipamos?
- ¿Qué nos dice esto sobre las necesidades del usuario?

**Lo que aprendimos sobre el producto**
- ¿La hipótesis de solución era correcta?
- ¿Hay aspectos del diseño o flujo que limitan el impacto?
- ¿Qué iteración valdría la pena hacer?

**Lo que aprendimos sobre el proceso**
- ¿Las métricas estaban bien definidas desde el inicio?
- ¿Teníamos los datos necesarios para medir?
- ¿El tiempo entre lanzamiento y revisión fue adecuado?

---

## Paso 5: Definir próximos pasos

Según los resultados, recomendar una de estas rutas:

| Escenario | Recomendación |
|---|---|
| Objetivo cumplido, sin efectos negativos | Documentar learnings, iterar para ampliar impacto |
| Objetivo parcialmente cumplido | Identificar el cuello de botella y hacer una iteración focalizada |
| Objetivo no cumplido | Evaluar si vale la pena iterar o si la hipótesis era incorrecta |
| Métricas de guardia empeoraron | Priorizar corrección antes de seguir iterando |

Para cada próximo paso, especificar:
- Qué acción concreta se recomienda
- Quién la lleva
- Cuándo se revisa de nuevo

---

## Paso 6: Documento de cierre

Generar el resumen final:

```markdown
# Metrics Review — [Nombre de la iniciativa]

**Producto:** [nombre]
**Fecha de lanzamiento:** [fecha]
**Fecha de revisión:** [fecha]
**Tiempo en producción:** [n semanas]

---

## Resultados vs objetivos

| Métrica | Target | Resultado | Delta | Estado |
|---|---|---|---|---|
| [métrica] | [target] | [resultado] | [delta] | ✅ / ⚠️ / ❌ |

## Análisis

### Qué movió la aguja
[Qué funcionó y por qué]

### Qué no funcionó
[Qué no se movió y la hipótesis de por qué]

### Efectos no esperados
[Métricas de guardia u otros impactos colaterales]

## Aprendizajes clave
1. [Aprendizaje sobre el usuario]
2. [Aprendizaje sobre el producto]
3. [Aprendizaje sobre el proceso]

## Próximos pasos

| Acción | Responsable | Fecha |
|---|---|---|
| [acción] | [nombre] | [fecha] |

## Decisión
[Iterar / Escalar / Pivotar / Cerrar] — [justificación en 2 líneas]
```

---

## Paso 7: Cierre y actualización de contexto

Al finalizar, preguntar:

> "¿Estos resultados implican algún cambio en las métricas o KPIs definidos para este producto que deba reflejarse en el contexto de la empresa?"

Si el usuario dice que sí, invocar `/update_context` con los cambios de métricas como punto de partida.
