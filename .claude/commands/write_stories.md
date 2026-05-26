---
name: write-stories
description: >
  Escribir user stories bien estructuradas con criterios de aceptación listos para desarrollo. Usar cuando el usuario quiera convertir requerimientos en historias para el equipo, preparar el backlog de una feature, o desglosar un PRD en trabajo ejecutable. Frases que deben disparar este skill: "ayúdame a escribir las stories de...", "convierte esto en user stories", "necesito el backlog de...", "cómo desgloso este PRD", "escríbeme las historias de usuario para...", "quiero preparar el sprint de...". Si existe un PRD previo, úsalo como fuente principal — no pidas información que ya está documentada.
---

# Write Stories

Convertir requerimientos de producto en user stories claras, pequeñas e independientes que el equipo de desarrollo pueda estimar y ejecutar sin ambigüedad. El objetivo es que cada historia sea un contrato entre producto y desarrollo — no un documento de análisis.

---

## Principios INVEST

Cada user story debe cumplir estos criterios antes de entregarse:

| Letra | Criterio | Qué significa |
|---|---|---|
| **I** | Independent | No depende de otra story para poder desarrollarse |
| **N** | Negotiable | El cómo está abierto a discusión — el qué no |
| **V** | Valuable | Entrega valor al usuario o al negocio por sí sola |
| **E** | Estimable | El equipo puede dimensionar el esfuerzo |
| **S** | Small | Cabe en un sprint (máx. 1–2 semanas de trabajo) |
| **T** | Testable | Tiene criterios de aceptación verificables |

Si una story no cumple alguno de estos criterios, señalarlo y proponer cómo ajustarla.

---

## Paso 1: Recopilar contexto

### Si viene del `/write_prd`
Usar los requerimientos funcionales como fuente directa. Cada bloque de requerimientos del PRD se convierte en un épico o en un conjunto de stories.

Extraer del PRD:
- Requerimientos P0 → stories de la primera iteración o MVP
- Requerimientos P1 → stories del siguiente ciclo
- Requerimientos P2 → backlog futuro
- Usuarios definidos → sujetos de las stories
- Criterios de aceptación del PRD → base para los criterios de cada story

### Si no hay PRD previo
Preguntar en un solo mensaje:
- ¿Qué feature o flujo quieres descomponer en stories?
- ¿Quiénes son los usuarios involucrados?
- ¿Tienes una lista de requerimientos o lo definimos juntos?
- ¿Hay alguna restricción técnica o de diseño que deba reflejarse en las stories?

---

## Paso 2: Organizar por épicos

Antes de escribir las stories, agrupar los requerimientos en épicos — conjuntos temáticos de trabajo relacionado.

Formato del épico:
```
Épico: [Nombre descriptivo]
Objetivo: [Qué logra este conjunto de trabajo para el usuario o el negocio]
Stories incluidas: [lista de IDs o títulos]
```

Ejemplo de épicos para un flujo de onboarding:
- Épico 1: Registro y creación de cuenta
- Épico 2: Configuración inicial del perfil
- Épico 3: Primer uso guiado (aha moment)
- Épico 4: Comunicaciones de activación

---

## Paso 3: Escribir las stories

### Formato base de cada story

```
## [ID] — [Título descriptivo en una línea]

**Épico:** [Nombre del épico]
**Prioridad:** [P0 / P1 / P2]
**Tamaño estimado:** [XS / S / M / L / XL]

### Historia
Como [tipo de usuario],
quiero [acción o capacidad],
para [beneficio o resultado esperado].

### Criterios de aceptación
- [ ] Dado [contexto inicial], cuando [acción del usuario], entonces [resultado esperado]
- [ ] Dado [contexto], cuando [acción], entonces [resultado]
- [ ] [Criterio adicional verificable]

### Edge cases
- [Qué pasa si el usuario hace X en lugar de Y]
- [Qué pasa cuando falta un dato o el sistema falla]
- [Límites: máximos, mínimos, casos vacíos]

### Notas técnicas
[Solo si hay restricciones técnicas relevantes que el equipo debe conocer. Omitir si no aplica.]

### Dependencias
[Otras stories que deben completarse antes, o sistemas externos requeridos. Omitir si no aplica.]
```

---

### Reglas de escritura

**El sujeto de la historia es siempre el usuario**, no el sistema:
- ✅ "Como usuario, quiero ver un resumen de mi actividad..."
- ❌ "Como sistema, debo calcular el resumen..."

**El "para qué" es obligatorio** — sin él, la story no tiene valor verificable:
- ✅ "...para no tener que revisar cada sección por separado"
- ❌ "...para poder verlo" (demasiado vago)

**Los criterios de aceptación usan Given / When / Then**:
- **Dado** [el estado inicial del sistema o usuario]
- **Cuando** [el usuario realiza una acción]
- **Entonces** [el sistema responde de esta manera]

**El tamaño se estima por complejidad**, no por tiempo:
| Tamaño | Descripción |
|---|---|
| XS | Cambio simple, sin lógica de negocio compleja — menos de medio día |
| S | Lógica clara, sin dependencias complejas — 1 día |
| M | Requiere diseño e implementación coordinada — 2–3 días |
| L | Múltiples componentes o integraciones — 1 semana |
| XL | Demasiado grande — debe dividirse antes de entrar al sprint |

Si una story es XL, dividirla antes de entregarla.

---

## Paso 4: Casos especiales

### Stories de error y estado vacío
Por cada flujo principal, generar al menos una story de error:
- ¿Qué ve el usuario cuando algo falla?
- ¿Qué ve cuando no hay datos todavía?
- ¿Cómo se recupera el usuario de un error?

### Stories de administrador o rol interno
Si el producto tiene roles distintos (admin, operador, soporte), escribir stories separadas para cada rol — no mezclarlos en una sola historia.

### Stories técnicas (tech stories)
Si hay trabajo técnico sin valor directo al usuario (migraciones, refactors, infraestructura), usar este formato alternativo:

```
## [ID] — [Título]

**Tipo:** Tech story
**Épico:** [Épico relacionado]

### Contexto
[Por qué se necesita este trabajo técnico]

### Tarea
[Qué debe hacer el equipo técnico]

### Criterio de completitud
[Cómo se verifica que el trabajo técnico está listo]
```

---

## Paso 5: Revisión antes de entregar

Verificar internamente antes de presentar las stories:

- [ ] Cada story tiene un usuario claro como sujeto
- [ ] El "para qué" es específico y verificable
- [ ] Los criterios de aceptación están en formato Given/When/Then
- [ ] Los edge cases están cubiertos para todas las stories P0
- [ ] Ninguna story es XL — si lo es, proponer cómo dividirla
- [ ] Las dependencias entre stories están identificadas
- [ ] Hay al menos una story de error por cada flujo principal

---

## Paso 6: Entregar el output

### Presentación

Entregar las stories organizadas por épico, en orden de prioridad dentro de cada uno.

Al final del listado, incluir un resumen:

```
## Resumen del backlog

| Épico | Stories | P0 | P1 | P2 |
|---|---|---|---|---|
| [Épico 1] | X | X | X | X |
| [Épico 2] | X | X | X | X |
| **Total** | X | X | X | X |

**Scope del MVP (solo P0):** X stories
**Estimación total MVP:** [suma de tamaños]
```

### Al entregar, preguntar

- ¿Quieres ajustar el tamaño o la prioridad de alguna story?
- ¿Hay edge cases o roles adicionales que no hayan quedado cubiertos?
- ¿Quieres exportar esto como archivo `.md` para importarlo a tu herramienta de gestión?
