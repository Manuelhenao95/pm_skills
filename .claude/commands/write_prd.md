---
name: write-prd
description: >
  Redactar un Product Requirements Document (PRD) completo y accionable. Usar cuando el usuario quiera definir qué construir, documentar los requerimientos de una feature o producto, alinear al equipo antes de entrar a diseño o desarrollo, o formalizar una decisión de producto. Frases que deben disparar este skill: "quiero hacer el PRD de...", "ayúdame a documentar este feature", "necesito escribir los requerimientos de...", "cómo especifico esto para el equipo", "quiero definir qué construir". Si existe un opportunity brief previo, úsalo como base — no pidas información que ya está documentada.
---

# Write PRD

Redactar un PRD claro, completo y accionable que el equipo de diseño y desarrollo pueda ejecutar sin ambigüedad. El objetivo no es escribir un documento largo — es escribir el documento justo: suficiente para alinear al equipo, no más.

---

## Principios del PRD

- **Claridad sobre exhaustividad**: un PRD bien escrito elimina preguntas, no las multiplica
- **El qué, no el cómo**: define qué debe hacer el producto y para quién — no cómo lo va a implementar el equipo técnico
- **Fuera de scope es tan importante como dentro**: delimitar explícitamente evita scope creep
- **Sin métricas no hay PRD**: si no se puede medir el éxito, no está definido

---

## Paso 1: Recopilar contexto

### Si viene de `/opportunity_brief`
Usar el brief como base directa. No repetir preguntas ya respondidas. Extraer:
- Problema y evidencia → sección "Contexto y problema"
- Hipótesis de solución → base para requerimientos
- Tamaño de oportunidad → métricas de éxito
- Riesgos y supuestos → preguntas abiertas y dependencias

### Si viene de `/brainstorm`
Usar la síntesis de la sesión: top 3 ideas, hipótesis de validación, siguiente paso concreto.

### Si no hay contexto previo
Preguntar en un solo mensaje:
- ¿Qué feature o producto quieres documentar?
- ¿Cuál es el problema que resuelve y para quién?
- ¿Tienes ya una dirección de solución en mente?
- ¿Hay una fecha o deadline relevante?

---

## Paso 2: Construir el PRD sección por sección

---

### Sección 1: Encabezado y metadata

```
Producto: [nombre del producto — del company-context.md si está disponible]
Feature / Iniciativa: [nombre claro y descriptivo]
Autor: [nombre]
Fecha: [fecha de creación]
Versión: [1.0]
Estado: [Borrador / En revisión / Aprobado]
Stakeholders: [quién debe aprobar, quién es informado]
```

---

### Sección 2: Resumen ejecutivo

3–5 líneas. Qué se construye, por qué ahora, qué problema resuelve, y cuál es el resultado esperado.

Criterio: alguien que no conoce el proyecto debe entender en 30 segundos por qué importa.

---

### Sección 3: Contexto y problema

- **Situación actual**: cómo funciona hoy el producto o proceso que se va a mejorar
- **El problema**: qué está fallando, quién se ve afectado, con qué frecuencia
- **Evidencia**: datos que validan que el problema existe y que vale la pena resolverlo
- **Por qué ahora**: contexto estratégico o técnico que hace que este sea el momento correcto

Si viene del opportunity brief, referenciar: *"Ver Opportunity Brief — [nombre]"* y resumir solo lo esencial.

---

### Sección 4: Objetivos y métricas de éxito

**Objetivo principal** — qué quiere lograr esta feature en términos de comportamiento de usuario o negocio.

**Métricas de éxito** — usar las métricas del `company-context.md` como referencia si están disponibles:

| Métrica | Estado actual | Meta | Plazo |
|---|---|---|---|
| [North Star o KPI relevante] | [baseline] | [target] | [fecha] |
| [Métrica secundaria] | [baseline] | [target] | [fecha] |

**Criterio de éxito mínimo**: cuál es el resultado mínimo aceptable para considerar que el lanzamiento fue exitoso.

**Qué NO mide este PRD**: métricas que podrían verse afectadas pero que no son responsabilidad de esta iniciativa.

---

### Sección 5: Usuarios

**Usuario principal** — quién se beneficia directamente de esta feature:
- Perfil: [descripción del segmento — del company-context.md si está disponible]
- Contexto de uso: cuándo, dónde y en qué situación usa esta feature
- Necesidad central: qué viene a resolver para este usuario

**Usuarios secundarios** — si aplica, quién más se ve afectado (admins, equipos internos, otros roles).

**Casos de uso principales** — los 2–4 escenarios más importantes que el PRD debe resolver:
1. [Usuario] quiere [acción] para [resultado]
2. [Usuario] necesita [acción] cuando [contexto]

---

### Sección 6: Requerimientos funcionales

El corazón del PRD. Qué debe hacer el producto.

**Reglas de escritura:**
- Cada requerimiento describe un comportamiento observable del sistema
- Usar "el sistema debe / permite / notifica / muestra" — no "podría" o "debería"
- Ordenar por prioridad: P0 (bloqueante para el lanzamiento) → P1 (importante) → P2 (nice to have)
- Numerar cada requerimiento para poder referenciarlos en diseño y desarrollo

**Estructura por feature o flujo:**

#### [Nombre del flujo o feature]

| ID | Requerimiento | Prioridad | Notas |
|---|---|---|---|
| RF-01 | El sistema debe [comportamiento] | P0 | [contexto o restricción] |
| RF-02 | El usuario puede [acción] | P1 | |
| RF-03 | El sistema notifica [a quién] cuando [condición] | P1 | |
| RF-04 | El sistema permite [acción opcional] | P2 | |

**Para cada requerimiento P0, incluir:**
- Criterio de aceptación: cómo se verifica que está bien implementado
- Edge cases conocidos: qué pasa en casos límite o de error

---

### Sección 7: Requerimientos no funcionales

Restricciones técnicas, de rendimiento o de experiencia que aplican globalmente:

- **Rendimiento**: tiempos de respuesta esperados, volumen de datos, concurrencia
- **Seguridad y privacidad**: datos sensibles, permisos, cumplimiento normativo
- **Accesibilidad**: estándares mínimos (WCAG, soporte de lectores de pantalla, etc.)
- **Compatibilidad**: plataformas, navegadores, versiones de SO que deben soportarse
- **Disponibilidad**: uptime esperado, comportamiento en modo offline si aplica

Incluir solo los que aplican — no llenar por rellenar.

---

### Sección 8: Fuera de scope

Lista explícita de lo que NO incluye esta versión. Tan importante como lo que sí incluye.

Formato:
- ❌ [Feature o comportamiento] — [razón por la que no va en esta versión]
- ❌ [Integración] — [se evaluará en una fase posterior]
- ❌ [Caso de uso] — [fuera del segmento objetivo de esta iniciativa]

---

### Sección 9: Diseño y experiencia de usuario

- **Principios de diseño** que deben guiar las decisiones de UX para esta feature
- **Referencias**: links a Figma, prototipos, wireframes, o moodboards si existen
- **Flujos principales**: descripción en texto del journey del usuario (el detalle visual va en Figma)
- **Patrones de diseño existentes**: qué componentes o patrones del sistema de diseño se deben reutilizar

Si no hay diseño todavía:
> "El diseño está pendiente. Este PRD describe el comportamiento esperado; el diseño de UX se definirá en paralelo."

---

### Sección 10: Dependencias

**Dependencias técnicas:**
- APIs, servicios o sistemas externos que esta feature necesita
- Trabajo técnico previo que debe estar listo (migraciones, infraestructura, etc.)

**Dependencias de equipo:**
- Otros equipos que deben involucrarse o aprobar (legal, seguridad, datos, etc.)
- Handoffs necesarios antes de poder empezar

**Dependencias de negocio:**
- Decisiones de pricing, modelo de acceso, o go-to-market que afectan el diseño del producto

---

### Sección 11: Preguntas abiertas

Decisiones que todavía no están tomadas y que alguien debe resolver antes de que el equipo pueda avanzar.

| # | Pregunta | Responsable | Fecha límite | Estado |
|---|---|---|---|---|
| 1 | [Decisión pendiente] | [Nombre] | [Fecha] | Abierta |
| 2 | [Decisión pendiente] | [Nombre] | [Fecha] | Abierta |

---

### Sección 12: Timeline y fases

Si el scope es grande, dividir en fases con entregables claros:

| Fase | Alcance | Fecha estimada |
|---|---|---|
| Fase 1 — MVP | [Requerimientos P0 incluidos] | [Fecha] |
| Fase 2 | [Requerimientos P1 incluidos] | [Fecha] |

Si no hay timeline definido:
> "El timeline se definirá una vez que el equipo de ingeniería haga la estimación de esfuerzo."

---

## Paso 3: Entregar el output

### Revisión antes de entregar

Antes de presentar el PRD al usuario, verifica internamente:

- [ ] El resumen ejecutivo se entiende sin leer el resto
- [ ] Cada requerimiento P0 tiene criterio de aceptación
- [ ] Los fuera de scope están explícitos
- [ ] Las métricas tienen baseline y target — no solo la dirección
- [ ] Las preguntas abiertas tienen responsable asignado
- [ ] No hay requerimientos que digan "cómo" en lugar de "qué"

Si algún punto falla, corregirlo antes de entregar.

### Formato del archivo

Guardar como `prd-[nombre-del-feature].md` en el directorio raíz del proyecto si el usuario lo pide.

### Al entregar, preguntar

- ¿Quieres que profundicemos en alguna sección?
- ¿Quieres que convierta los requerimientos en user stories con `/write_stories`?
- ¿Hay stakeholders a quienes presentar esto? Si es así, puedo hacer una versión ejecutiva más corta.
