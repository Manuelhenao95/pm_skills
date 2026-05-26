---
name: design-brief
description: >
  Redactar el brief de diseño para hacer el handoff de producto a diseño. Usar cuando el PRD esté aprobado y el equipo esté listo para entrar a diseño, o cuando el equipo de diseño necesite contexto antes de abrir Figma. Frases que deben disparar este skill: "necesito el brief para diseño", "quiero hacer el handoff a diseño", "el diseñador necesita el contexto de...", "vamos a empezar a diseñar...", "prepara el brief de diseño para...". Si existe un PRD, úsalo como fuente principal — no pidas información que ya está documentada.
---

# Design Brief

Preparar el documento de handoff entre producto y diseño. El objetivo es que el equipo de diseño tenga todo el contexto necesario para empezar a trabajar en Figma sin tener que volver al PM con preguntas básicas.

---

## Principio fundamental

Un buen brief define el **qué y el por qué** con precisión — y deja el **cómo** en manos del diseño. No dicta soluciones visuales, no prescribe componentes, no describe pantallas en detalle. Eso es trabajo del diseñador.

---

## Antes de iniciar

Leer `references/company-context.md` para conocer:
- El producto y su propuesta de valor
- El perfil de usuarios
- Las métricas clave del producto

Si existe un PRD de la iniciativa, usarlo como fuente directa de:
- Problema y contexto
- Usuarios y casos de uso
- Requerimientos funcionales (P0 y P1)
- Fuera de scope
- Métricas de éxito

---

## Paso 1: Recopilar contexto

### Si viene del `/write_prd`
Usar el PRD directamente. No repetir preguntas ya respondidas. El brief es una destilación del PRD orientada al diseñador.

### Si no hay PRD previo
Preguntar en un solo mensaje:
- ¿Qué hay que diseñar y para quién?
- ¿Cuál es el problema que resuelve?
- ¿Hay requerimientos o restricciones que el diseñador deba conocer?
- ¿Cuándo se necesita el diseño?

---

## Paso 2: Construir el brief

---

### Sección 1: Contexto del proyecto

Dónde encaja este trabajo dentro del producto y por qué se está haciendo ahora.

- **Producto:** nombre y plataforma
- **Iniciativa:** nombre de la feature o flujo a diseñar
- **Contexto:** 2–3 líneas que ubican al diseñador — qué está pasando en el producto, qué problema se identificó, por qué este es el momento de resolverlo

---

### Sección 2: El problema de diseño

Traducir el problema de producto en un problema de diseño. Son distintos:

- **Problema de producto:** "Los usuarios abandonan el onboarding antes de completarlo"
- **Problema de diseño:** "¿Cómo diseñamos un flujo de onboarding que entregue valor percibido antes de pedir esfuerzo al usuario?"

Formato sugerido:
> "¿Cómo podríamos diseñar [experiencia] para que [usuario] pueda [acción], sin [fricción o costo que queremos eliminar]?"

---

### Sección 3: Usuarios

Quién va a usar lo que se diseñe. Usar el perfil del `company-context.md` como base.

- **Usuario principal:** perfil, contexto de uso, nivel de familiaridad con el producto
- **Necesidad central:** qué viene a resolver este diseño para ese usuario
- **Estado emocional en el momento de uso:** ¿está apurado, confundido, motivado, frustrado?
- **Usuarios secundarios:** si hay otros roles que interactúan con la misma interfaz

---

### Sección 4: Flujos y pantallas a diseñar

Lista explícita de qué hay que diseñar. Ni más ni menos.

| # | Flujo o pantalla | Descripción | Prioridad |
|---|---|---|---|
| 1 | [nombre] | [qué hace, cuándo aparece] | P0 |
| 2 | [nombre] | [qué hace, cuándo aparece] | P0 |
| 3 | [nombre] | [qué hace, cuándo aparece] | P1 |

**Estados a cubrir por cada pantalla:**
- Estado normal / default
- Estado vacío (primer uso o sin datos)
- Estado de error
- Estado de carga (si aplica)
- Estado de éxito (si aplica)

---

### Sección 5: Objetivos del diseño

Qué debe lograr el diseño para considerarse exitoso. Conectar con las métricas del PRD.

**Objetivo principal:**
> "El diseño debe lograr que [usuario] pueda [acción] de forma [adjetivo: rápida, intuitiva, sin fricción] para que [resultado medible]."

**Criterios de evaluación:**
- ¿Cómo sabremos que el diseño resuelve el problema? (métrica, test de usabilidad, heurística específica)
- ¿Qué métricas del producto esperamos que mejoren con este diseño?

---

### Sección 6: Restricciones

Todo lo que el diseñador debe respetar o tener en cuenta.

**Restricciones de plataforma:**
- Plataforma(s): Web / iOS / Android / Desktop
- Tamaños de pantalla mínimos a soportar
- Comportamientos nativos de la plataforma que deben respetarse

**Restricciones técnicas:**
- Limitaciones del sistema que afectan el diseño (datos disponibles, tiempos de respuesta, etc.)
- Componentes existentes que deben reutilizarse
- Integraciones de terceros con UI propia

**Restricciones de negocio:**
- Fechas límite
- Decisiones ya tomadas que no están abiertas a rediseño
- Elementos de la UI actual que no pueden modificarse en esta versión

**Sistema de diseño:**
- ¿Hay un design system o librería de componentes que usar?
- ¿Qué componentes existentes aplican a este flujo?
- ¿Hay algo que este diseño deba agregar al sistema?

---

### Sección 7: Fuera de scope de diseño

Qué no hay que diseñar en esta iteración. Tan importante como lo que sí.

- ❌ [Pantalla o flujo] — se diseñará en una fase posterior
- ❌ [Feature] — fuera del alcance de esta versión
- ❌ [Rediseño de X] — no tocar lo que ya existe y funciona

---

### Sección 8: Referencias e inspiración

Orientaciones visuales o de experiencia que pueden guiar al diseñador. No son instrucciones — son un punto de partida.

- **Patrones de referencia:** ejemplos de otras apps o productos que resuelven algo similar bien
- **Pantallas existentes:** flujos del mismo producto que sirven como referencia de consistencia
- **Lo que NO queremos:** ejemplos de lo que hay que evitar (si aplica)

Si no hay referencias específicas, dejarlo en blanco — no inventar.

---

### Sección 9: Proceso y entregables esperados

Qué se necesita del equipo de diseño y cuándo.

| Entregable | Descripción | Fecha |
|---|---|---|
| Exploración / concepto | Primeras ideas o wireframes para alinear dirección | [fecha] |
| Propuesta de diseño | Flujo completo en alta fidelidad para revisión | [fecha] |
| Handoff a desarrollo | Especificaciones listas en Figma | [fecha] |

**Proceso de revisión:**
- ¿Quién revisa el diseño antes de aprobarlo? (PM, liderazgo, stakeholder específico)
- ¿Habrá sesión de feedback o es revisión asíncrona?

---

## Paso 3: Checklist antes de entregar

Verificar internamente antes de presentar el brief:

- [ ] El problema de diseño está formulado como una pregunta, no como una solución
- [ ] Los usuarios tienen contexto de uso y estado emocional, no solo un nombre de rol
- [ ] Todos los flujos y pantallas a diseñar están listados con sus estados
- [ ] Las restricciones técnicas y de negocio están documentadas
- [ ] El fuera de scope es explícito
- [ ] Los entregables tienen fecha

---

## Paso 4: Entregar el output

Guardar como `design-brief-[nombre-del-feature].md` si el usuario lo pide.

Al entregar, preguntar:
- ¿Quieres compartir esto directamente con el diseñador o ajustamos algo primero?
- ¿Hay referencias visuales o de Figma que quieras agregar antes de enviarlo?
