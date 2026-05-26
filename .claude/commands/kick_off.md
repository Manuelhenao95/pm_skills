---
name: kick-off
description: >
  Punto de entrada universal para cualquier trabajo de producto. Clasifica el trabajo en un tier (L, M o S) y entrega el flujo exacto de skills a seguir. Usar SIEMPRE al inicio de un proyecto, feature, mejora o ajuste — antes de abrir cualquier otra skill. Frases que deben disparar este skill: "quiero empezar a trabajar en...", "tenemos una nueva iniciativa de...", "me pidieron hacer...", "vamos a construir...", "necesito arrancar con...", "por dónde empiezo para...".
---

# Kick-off — Enrutamiento de trabajo de producto

El punto de entrada para cualquier trabajo de producto. Antes de escribir un PRD, hacer un brainstorm o crear stories, esta skill clasifica el trabajo y define el flujo correcto a seguir. Evita sobredocumentar lo simple y subdocumentar lo complejo.

---

## Paso 1: Hacer las preguntas clasificadoras

Presentar las siguientes 5 preguntas en un solo mensaje. Ser directo — no introducirlas con explicaciones largas.

---

> Para ayudarte a definir el mejor flujo de trabajo, necesito entender un poco más lo que tienes en mente. Responde estas 5 preguntas:
>
> **1. ¿Qué es lo que quieres construir o mejorar?**
> (Una línea está bien — no necesitas el detalle todavía)
>
> **2. ¿El problema que resuelve ya está validado, o hay incertidumbre sobre si realmente existe o importa?**
> - Validado — tenemos datos, feedback de usuarios, o evidencia clara
> - Incertidumbre — creemos que es un problema pero no lo hemos confirmado
>
> **3. ¿Cuánto esfuerzo estimas que tiene?**
> - Días (1–5 días de desarrollo)
> - Semanas (1–6 semanas)
> - Meses (más de 6 semanas)
>
> **4. ¿Involucra más de un equipo o área?**
> - No — lo ejecuta un solo equipo
> - Sí — requiere coordinación entre equipos o áreas
>
> **5. ¿Es algo nuevo o una mejora a algo que ya existe?**
> - Nuevo — producto, flujo o funcionalidad que no existe hoy
> - Mejora — ajuste, optimización o extensión de algo ya lanzado

---

## Paso 2: Clasificar el trabajo

Con las respuestas, aplicar la siguiente lógica de clasificación:

### Tier L — Épico

Clasificar como Tier L si cumple **al menos dos** de estas condiciones:
- El problema **no está validado** (hay incertidumbre significativa)
- El esfuerzo estimado es de **meses**
- Involucra **más de un equipo**
- Es algo **completamente nuevo** (producto o flujo inexistente)
- Tiene alta incidencia estratégica aunque el esfuerzo sea menor

### Tier M — Feature

Clasificar como Tier M si:
- El problema está **validado o es razonablemente claro**
- El esfuerzo es de **semanas**
- Lo ejecuta **un solo equipo**
- Es una **mejora significativa o feature nueva** sobre algo existente

### Tier S — Quick Win

Clasificar como Tier S si:
- El problema **y** la solución son claros desde el inicio
- El esfuerzo es de **días**
- Lo ejecuta **una persona o un equipo pequeño**
- Es un **ajuste, corrección, mejora puntual o adición corta**

**Regla de desempate:** ante la duda entre dos tiers, elegir el mayor. Es mejor sobredocumentar un poco que lanzar sin claridad suficiente.

---

## Paso 3: Entregar el resultado

Presentar el tier asignado con su flujo recomendado y una justificación breve.

---

### Si es Tier L — Épico

```
## Tier L — Épico

Este trabajo tiene alta incertidumbre y/o alcance amplio.
Necesita discovery antes de definir soluciones.

### Flujo recomendado

1. /user_interview      → Entender el problema desde el usuario
2. /feedback_synthesis  → Sintetizar señales existentes antes de las entrevistas
3. /brainstorm          → Explorar el espacio de soluciones con evidencia
4. /opportunity_brief   → Validar si la oportunidad vale la inversión
5. /write_prd           → Definir qué construir
6. /write_stories       → Descomponer en trabajo ejecutable

### Lo que no debes saltarte en este tier
- El discovery (pasos 1 y 2) — sin él, el brainstorm parte de suposiciones
- El opportunity brief — documenta la decisión de invertir antes de comprometer al equipo

### Tiempo estimado de documentación
3–5 días de trabajo de producto antes de entrar a diseño o desarrollo.
```

---

### Si es Tier M — Feature

```
## Tier M — Feature

El problema es conocido. Se puede ir directo a definir la solución.

### Flujo recomendado

1. /brainstorm           → Explorar opciones antes de comprometerse con una
2. /opportunity_brief    → Documentar la oportunidad y tomar la decisión de avanzar
3. /write_prd            → Definir qué construir
4. /write_stories        → Descomponer en trabajo ejecutable

### Lo que puedes omitir en este tier
- Discovery formal — si ya tienes evidencia suficiente, no hace falta
- Si la solución ya es clara y el equipo está alineado, puedes ir directo a /write_prd

### Tiempo estimado de documentación
1–2 días de trabajo de producto antes de entrar a diseño o desarrollo.
```

---

### Si es Tier S — Quick Win

```
## Tier S — Quick Win

El problema y la solución son claros. No necesitas el flujo completo.

### Flujo recomendado

1. Mini spec (ver abajo) → Documentar en un solo bloque antes de ejecutar
2. /write_stories        → Solo si hay más de 2 criterios de aceptación o interviene diseño

### Lo que puedes omitir en este tier
- Brainstorm, opportunity brief y PRD completo — agregan overhead innecesario
- Si cabe en un ticket con descripción clara, no necesitas ni el mini spec

### Tiempo estimado de documentación
30 minutos o menos.
```

Para Tier S, generar el mini spec directamente (ver sección siguiente).

---

## Mini spec — Solo para Tier S

Cuando el trabajo es Tier S, generar este documento en lugar de un PRD completo:

```markdown
# Mini Spec — [Nombre del ajuste o mejora]

**Producto:** [Nombre]
**Fecha:** [Fecha]
**Autor:** [Nombre]

## Qué se hace
[1–3 líneas describiendo el cambio o adición]

## Por qué se hace
[El problema que resuelve o la oportunidad que captura — 1–2 líneas]

## Criterios de aceptación
- [ ] [Comportamiento esperado 1]
- [ ] [Comportamiento esperado 2]
- [ ] [Edge case principal cubierto]

## Fuera de scope
- [Qué no incluye esta versión]

## Notas
[Cualquier restricción técnica, de diseño o de negocio relevante]
```

---

## Paso 4: Confirmar y arrancar

Después de presentar el tier y el flujo, preguntar:

> ¿Te parece correcto este tier, o quieres ajustar algo antes de arrancar?
> Si estás listo, dime `/brainstorm`, `/user_interview` o el skill con el que quieres empezar y arrancamos.

Si el usuario quiere cambiar el tier, ajustarlo sin fricción — el tier es una recomendación, no una imposición.

---

## Tabla de referencia rápida

| | Tier L — Épico | Tier M — Feature | Tier S — Quick Win |
|---|---|---|---|
| **Problema validado** | No | Sí | Sí |
| **Esfuerzo** | Meses | Semanas | Días |
| **Equipos** | Múltiples | Uno | Uno |
| **Discovery** | Obligatorio | Opcional | No |
| **Opportunity Brief** | Sí | Sí | No |
| **PRD completo** | Sí | Sí | No |
| **Mini spec** | No | No | Sí |
| **User stories** | Sí | Sí | Solo si aplica |
