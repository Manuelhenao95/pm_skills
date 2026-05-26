---
name: release-notes
description: >
  Redactar las notas de lanzamiento de una feature, mejora o corrección. Usar cuando el equipo quiera comunicar qué se lanzó, por qué importa y cómo usarlo. Genera versiones para distintas audiencias: interna (equipo), usuarios finales, y stakeholders. Frases que deben disparar este skill: "quiero escribir las release notes de...", "lanzamos X y necesito comunicarlo", "cómo anuncio este feature", "escríbeme el changelog de...", "necesito el anuncio de lanzamiento de...". Al finalizar, preguntar si el estado del producto debe actualizarse en el contexto de la empresa.
---

# Release Notes

Comunicar qué se lanzó de forma clara y orientada al valor — no como un log de cambios técnicos, sino como una historia de lo que el usuario ya puede hacer que antes no podía.

---

## Antes de iniciar

Leer `references/company-context.md` para conocer:
- El producto que se lanzó y su propuesta de valor
- El perfil de los usuarios
- El tono y las herramientas de comunicación del equipo

Si existe el PRD de la iniciativa, usarlo como fuente de:
- La propuesta de valor y el problema que resuelve
- Los usuarios objetivo
- Los requerimientos funcionales lanzados

---

## Paso 1: Entender el lanzamiento

Preguntar en un solo mensaje:

> "¿Qué lanzaron? Cuéntame qué cambió, qué está disponible ahora que antes no estaba, y si hay algo que el usuario deba saber para empezar a usarlo."

Con la respuesta, identificar:
- Qué se lanzó (feature nueva, mejora, corrección, cambio de comportamiento)
- A quién afecta (todos los usuarios, un segmento, roles específicos)
- Si hay pasos de activación necesarios (configurar algo, actualizar, migrar)
- Si hay limitaciones conocidas en esta versión

---

## Paso 2: Generar las versiones

Generar tres versiones del mismo lanzamiento, adaptadas a cada audiencia.

---

### Versión 1 — Interna (para el equipo de producto y desarrollo)

Orientada a personas que conocen el contexto técnico y de negocio. Incluye detalles de implementación, decisiones tomadas y lo que quedó fuera.

```markdown
## [Nombre del feature o fix] — [Fecha]

### Qué se lanzó
[Descripción técnica y funcional de lo que está en producción]

### Por qué se lanzó ahora
[Contexto: oportunidad, métrica que se busca mover, decisión de priorización]

### Qué incluye esta versión
- [Requerimiento o funcionalidad 1]
- [Requerimiento o funcionalidad 2]
- [Corrección o mejora incluida]

### Qué quedó fuera (y por qué)
- [Item descartado o pospuesto] — [razón]

### Métricas a observar
- [Métrica principal] — baseline actual: [valor]
- [Métrica de guardia] — no debe bajar de: [valor]

### Limitaciones conocidas
- [Limitación o deuda técnica conocida]

### Próximos pasos
- [Iteración planificada o criterio para evaluar si se necesita]
```

---

### Versión 2 — Usuarios finales (para comunicación directa al usuario)

Orientada al valor del usuario. Sin jerga técnica. Enfocada en qué pueden hacer ahora que antes no podían.

```markdown
## [Título atractivo y orientado al beneficio]

[1–2 líneas de apertura: qué cambió y por qué les importa]

### ¿Qué hay de nuevo?
[Descripción en lenguaje del usuario — qué puede hacer ahora]

### ¿Cómo empezar?
1. [Paso de activación o acceso si es necesario]
2. [Segundo paso si aplica]

[Si no hay pasos de activación: "Ya está disponible — no necesitas hacer nada para empezarlo a usar."]

### ¿Tienes preguntas?
[Canal de soporte o contacto]
```

---

### Versión 3 — Stakeholders (para reporte ejecutivo o actualización de liderazgo)

Orientada al impacto de negocio. Concisa. Conecta el lanzamiento con los objetivos estratégicos.

```markdown
## Actualización de producto — [Fecha]

**Iniciativa:** [Nombre]
**Producto:** [Nombre del producto]
**Estado:** Lanzado en producción

### Qué lanzamos
[1 línea: qué feature o mejora]

### Por qué importa
[Qué problema resuelve, qué usuario beneficia, qué métrica busca mover]

### Resultado esperado
[Impacto proyectado en la métrica North Star o KPI principal]

### Próxima revisión de resultados
[Fecha del metrics review]
```

---

## Paso 3: Adaptar el tono

Antes de entregar, verificar que el tono de la versión para usuarios finales esté alineado con el producto:

- **Producto B2C o consumer**: tono más cercano, dinámico, primera persona del plural ("ya pueden", "ahora tienen")
- **Producto B2B o empresarial**: tono más formal, orientado a eficiencia y resultados ("los usuarios de [rol] ahora pueden")
- **Producto interno**: directo y técnico, sin adornos

Si hay dudas sobre el tono, consultar el perfil de usuarios en `references/company-context.md`.

---

## Paso 4: Checklist antes de entregar

- [ ] El título de la versión para usuarios describe el beneficio, no la función técnica
- [ ] No hay jerga técnica en la versión para usuarios finales
- [ ] Los pasos de activación (si los hay) son claros y en orden
- [ ] Las limitaciones conocidas están documentadas en la versión interna
- [ ] La versión para stakeholders conecta con una métrica o KPI del `company-context.md`

---

## Paso 5: Cierre y actualización de contexto

Al finalizar, preguntar:

> "¿Este lanzamiento cambia el estado de algún producto — por ejemplo, pasó de Beta a Producción, o es un producto nuevo que hay que agregar al ecosistema?"

Si el usuario dice que sí, invocar `/update_context` con el cambio de estado como punto de partida.
