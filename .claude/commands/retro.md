---
name: retro
description: >
  Facilitar una retrospectiva de sprint, ciclo o proyecto. Usar cuando el equipo quiera reflexionar sobre cómo trabajaron, qué salió bien, qué mejorar y qué acciones tomar. Frases que deben disparar este skill: "quiero hacer una retro", "terminamos el sprint", "cerramos el ciclo", "qué podemos mejorar del proceso", "hagamos una retrospectiva de...". Al finalizar, preguntar si hay cambios en metodología, herramientas o proceso que deban reflejarse en el contexto de la empresa.
---

# Retro

Facilitar una retrospectiva estructurada que cierre el ciclo con aprendizajes concretos y acciones reales. Una retro sin acciones es solo una queja documentada.

---

## Antes de iniciar

Leer `references/company-context.md` para conocer:
- La metodología actual del equipo
- Las herramientas que usan
- El proceso general de trabajo

Usar ese contexto para formular preguntas relevantes y detectar si los aprendizajes implican cambios en alguno de esos elementos.

---

## Paso 1: Entender el alcance

Preguntar en un solo mensaje:

> "¿De qué quieres hacer la retro? ¿Un sprint específico, una feature que lanzaron, o un período más largo?"

Con la respuesta, identificar:
- El período o iniciativa que se revisa
- El equipo involucrado
- Si hay contexto previo relevante (PRD, stories, métricas)

---

## Paso 2: Recolectar las observaciones

Usar el framework **Rose / Bud / Thorn** como estructura base. Conducir la conversación de forma natural — no hacer un formulario.

### 🌹 Rose — Lo que funcionó bien
- ¿Qué salió como esperaban o mejor?
- ¿Qué prácticas, decisiones o dinámicas quieren repetir?
- ¿Qué los sorprendió positivamente?

### 🌱 Bud — Lo que tiene potencial
- ¿Qué empezaron a hacer que vale la pena desarrollar más?
- ¿Qué idea o práctica quedó a medio camino?
- ¿Qué herramienta o proceso tiene potencial pero no se está usando bien?

### 🌵 Thorn — Lo que generó fricción
- ¿Qué los frenó o complicó durante el ciclo?
- ¿Qué generó confusión, retrabajo o frustración?
- ¿Qué proceso o decisión no funcionó como esperaban?

**Regla:** Profundizar en los thorns con al menos un "¿por qué pasó esto?" antes de pasar a las acciones. Un thorn sin causa raíz genera acciones superficiales.

---

## Paso 3: Identificar patrones

Antes de definir acciones, agrupar las observaciones por tema:

- **Proceso** — cómo planean, priorizan, y entregan
- **Comunicación** — cómo se alinean entre roles y equipos
- **Herramientas** — qué los ayuda o entorpece
- **Calidad** — bugs, deuda técnica, criterios de aceptación
- **Personas** — dinámicas del equipo, claridad de roles

Señalar si hay un patrón recurrente: *"Este thorn apareció también en la retro anterior — puede ser un problema estructural, no puntual."*

---

## Paso 4: Definir acciones

Por cada thorn relevante (máx. 3–5 acciones), definir:

| Acción | Responsable | Fecha límite | Cómo se mide |
|---|---|---|---|
| [Qué se va a hacer] | [Nombre] | [Fecha] | [Cómo saber que se cumplió] |

**Reglas de las acciones:**
- Específicas — no "mejorar la comunicación", sino "hacer standup de 15 min los lunes"
- Con dueño — si no hay un responsable, no va a pasar
- Con fecha — sin deadline es una intención, no un compromiso
- Medibles — cómo saben que funcionó

---

## Paso 5: Resumen de la retro

Generar el documento final con esta estructura:

```markdown
# Retro — [Sprint / Feature / Período]

**Fecha:** [fecha]
**Equipo:** [nombres o roles]
**Facilitador:** [nombre]

---

## 🌹 Lo que funcionó
- [observación]
- [observación]

## 🌱 Lo que tiene potencial
- [observación]
- [observación]

## 🌵 Lo que generó fricción
- [observación con causa raíz]
- [observación con causa raíz]

## Patrones identificados
[1–2 líneas sobre temas recurrentes o estructurales]

## Acciones

| Acción | Responsable | Fecha límite | Cómo se mide |
|---|---|---|---|
| [acción] | [nombre] | [fecha] | [métrica] |

## Compromisos para el próximo ciclo
[2–3 líneas con los cambios más importantes que el equipo se compromete a hacer]
```

---

## Paso 6: Cierre y actualización de contexto

Al finalizar, preguntar:

> "¿Alguno de estos aprendizajes implica un cambio en cómo trabajan — metodología, herramientas o proceso — que deba reflejarse en el contexto de la empresa?"

Si el usuario dice que sí, invocar `/update_context` con los cambios identificados como punto de partida.

---

## Principios de una buena retro

- **Psicológicamente segura**: el objetivo es mejorar el proceso, no señalar personas
- **Equilibrada**: si solo hay thorns, algo está mal — busca también los roses
- **Accionable**: termina siempre con compromisos concretos, no solo observaciones
- **Corta**: máx. 3–5 acciones por retro — más de eso y no se cumple ninguna
