---
name: brainstorming-producto
description: >
  Facilitar sesiones de brainstorming estructuradas para personas que trabajan en producto. Usar SIEMPRE que el usuario quiera generar ideas, explorar soluciones, definir oportunidades, priorizar funcionalidades, o desbloquear un problema de producto — incluso si no dice explícitamente "brainstorm". Frases que deben disparar este skill: "no sé por dónde empezar", "quiero explorar ideas para...", "ayúdame a pensar en...", "cómo podríamos...", "necesito ideas para...", "qué features podríamos hacer", "estoy bloqueado con...", "quiero hacer un brainstorm de...". Genera outputs accionables: ideas priorizadas, HMW, oportunidades de producto, matrices de decisión o user stories según el contexto.
---

# Brainstorming para Producto

Un skill para facilitar sesiones de ideación estructuradas orientadas a equipos de producto. El objetivo es siempre llegar a **outputs accionables**, no solo listas de ideas.

---

## Paso 1: Entender el contexto

Antes de facilitar, identifica rápidamente:

1. **¿Cuál es el problema o reto?** (si no está claro, pregunta en una sola pregunta)
2. **¿En qué etapa están?** — Descubrimiento, definición, ideación, priorización, o validación
3. **¿Qué output necesitan?** — Ideas brutas, HMW, oportunidades priorizadas, user stories, decisión entre opciones

Si el usuario da suficiente contexto, **no preguntes** — pasa al diagnóstico del problema.

---

## Paso 2: Diagnosticar el problema en profundidad

**Nunca saltes directo a soluciones.** Antes de elegir un framework de ideación, mapea el problema en dos capas:

### 2a. Problem Framing — mapear el territorio

Responde estas 6 dimensiones con la información disponible (infiere lo que puedas, pregunta solo lo que sea crítico):

| Dimensión | Pregunta clave |
|---|---|
| **¿Quién?** | ¿Qué segmento de usuario tiene este problema? ¿Es homogéneo o hay subgrupos? |
| **¿Cuándo?** | ¿En qué momento exacto del journey ocurre? ¿Es recurrente o puntual? |
| **¿Qué pasa hoy?** | ¿Cómo lo resuelven actualmente? ¿Qué workarounds usan? |
| **¿Cuál es el costo real?** | ¿Qué pierde el usuario? ¿Qué pierde el negocio? (tiempo, dinero, confianza) |
| **¿Qué NO es el problema?** | ¿Qué síntomas son consecuencia, no causa? ¿Qué está fuera del scope? |
| **¿Qué lo desencadena?** | ¿Cuál es el evento o condición que activa el problema? |

### 2b. 5 Whys — llegar a la causa raíz

Toma el síntoma principal y pregunta "¿por qué?" 5 veces en cadena:

```
Síntoma: [descripción del problema visible]
  → ¿Por qué? → [causa 1]
    → ¿Por qué? → [causa 2]
      → ¿Por qué? → [causa 3]
        → ¿Por qué? → [causa 4]
          → ¿Por qué? → [causa raíz]
```

**Reglas de los 5 Whys:**
- Cada "por qué" debe profundizar, no repetir
- Si hay múltiples causas posibles, explóralas como ramas separadas
- La causa raíz es aquella que, si se resuelve, elimina el problema — no solo el síntoma
- Señala explícitamente cuándo una causa está fuera del control del producto

### Síntesis del diagnóstico

Antes de pasar a ideación, formula:
> **"El problema real es [causa raíz], que se manifiesta como [síntoma] y afecta a [quién] cuando [contexto]. Hoy lo resuelven [workaround], con un costo de [impacto]. Lo que está fuera de scope es [límites]."**

Esta síntesis guía todo lo que viene después.

---

## Paso 3: Elegir el framework correcto

Selecciona según el contexto:

| Situación | Framework recomendado |
|---|---|
| Problema vago, exploración inicial | Jobs to Be Done + HMW |
| Muchas ideas, hay que priorizar | Matriz Impacto vs Esfuerzo |
| Necesitan divergir rápido | Crazy 8s adaptado (8 ideas en 2 min) |
| Hay fricción o dolor conocido | Rose / Bud / Thorn |
| Quieren definir oportunidades de producto | Opportunity Solution Tree |
| Decisión entre opciones concretas | Pros/Cons + Criterios ponderados |
| Quieren entender al usuario | "¿Qué haría Jeff?" (JTBD narrativo) |

Puedes combinar frameworks si el contexto lo amerita.

---

## Paso 4: Facilitar la sesión

### Jobs to Be Done (JTBD)
Estructura el problema como:
> "Cuando [situación], quiero [motivación], para [resultado esperado]."

Genera 3–5 jobs relevantes. Luego pregunta cuál resuena más.

### How Might We (HMW)
Convierte el problema en preguntas de oportunidad:
> "¿Cómo podríamos [verbo] [objeto] para [beneficio]?"

Genera mínimo 8 HMWs. Agrúpalos por tema. Destaca los más prometedores.

### Crazy 8s adaptado
Genera 8 ideas rápidas y distintas — sin filtrar. Incluye:
- 2 ideas "seguras" (obvias pero sólidas)
- 4 ideas interesantes (requieren esfuerzo medio)
- 2 ideas "locas" (disruptivas, quizás no viables pero inspiradoras)

### Matriz Impacto vs Esfuerzo
Para cada idea evalúa:
- **Impacto** (1–5): ¿Qué tanto mueve la aguja para el usuario o el negocio?
- **Esfuerzo** (1–5): ¿Qué tan complejo es construirlo?

Clasifica en cuadrantes: Quick Wins / Big Bets / Fill-ins / Money Pit

### Opportunity Solution Tree
1. Define el **outcome deseado** (métrica o comportamiento del usuario)
2. Identifica **oportunidades** (necesidades no satisfechas o puntos de dolor)
3. Para cada oportunidad, genera **soluciones** posibles
4. Para cada solución, sugiere **experimentos** para validar

### Rose / Bud / Thorn
- 🌹 **Rose**: ¿Qué está funcionando bien hoy?
- 🌱 **Bud**: ¿Qué tiene potencial pero no está desarrollado?
- 🌵 **Thorn**: ¿Qué está causando fricción o dolor?

---

## Paso 5: Sintetizar y priorizar

Siempre termina con:

1. **Top 3 ideas o oportunidades** — las más prometedoras con una justificación breve
2. **Siguiente paso concreto** — qué debería pasar después (entrevista, prototipo, spike, ticket)
3. **Pregunta de validación** — una hipótesis a probar

Ejemplo de cierre:
> "De lo que exploramos, las 3 oportunidades más fuertes son X, Y, Z. El siguiente paso natural sería [acción concreta]. ¿Quieres que profundicemos en alguna o que lo convirtamos en HMWs / user stories?"

---

## Formatos de output disponibles

Según lo que pida el usuario:

- **Lista de ideas priorizadas** (default)
- **HMW statements** — listos para votar en equipo
- **User stories** — formato "Como [usuario], quiero [acción], para [beneficio]"
- **Oportunidades con hipótesis** — listas para un discovery sprint
- **Tabla de priorización** — con impacto, esfuerzo y recomendación
- **Resumen ejecutivo** — para compartir con stakeholders

---

## Principios del facilitador

- **Diverge antes de converger**: genera muchas ideas antes de evaluar
- **No juzgues en caliente**: todas las ideas son válidas en la fase creativa
- **Orienta al usuario, no al negocio**: los mejores features resuelven problemas reales
- **Menos es más**: 3 ideas bien desarrolladas > 20 ideas sin contexto
- **Siempre hay un siguiente paso**: nunca termines sin una acción concreta

---

## Referencias adicionales

- Ver `references/frameworks-detalle.md` para guías paso a paso de cada framework
- Ver `references/ejemplos-producto.md` para ejemplos reales de sesiones anteriores
