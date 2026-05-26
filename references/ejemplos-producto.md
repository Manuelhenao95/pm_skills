# Ejemplos de Sesiones de Brainstorming

> Casos de referencia que muestran cómo aplicar el skill `/brainstorm` en situaciones reales de producto. Úsalos como guía de tono, profundidad y formato de output.

---

## Ejemplo 1 — Problema de retención en onboarding

**Contexto del usuario:**
> "Tenemos un problema: muchos usuarios se registran pero no completan el onboarding. No sé si el problema es el flujo, el contenido, o algo más."

---

### Paso 1: Entender el contexto

El usuario está en etapa de **definición** — sabe que hay un síntoma (abandono en onboarding) pero no la causa. Necesita diagnóstico antes de idear.

Output necesario: problem framing + hipótesis priorizadas + posibles HMWs.

---

### Paso 2: Diagnóstico

**Problem Framing:**

| Dimensión | Respuesta |
|---|---|
| ¿Quién? | Usuarios nuevos — probablemente heterogéneos (distintas motivaciones para registrarse) |
| ¿Cuándo? | Durante los primeros minutos post-registro, en el flujo de onboarding |
| ¿Qué pasa hoy? | Abandonan antes de completarlo — posiblemente en un paso específico |
| ¿Cuál es el costo? | El usuario no activa el producto; el negocio pierde usuarios que ya captó |
| ¿Qué NO es el problema? | La adquisición — si se registran, el top of funnel funciona |
| ¿Qué lo desencadena? | El momento de fricción en el flujo — puede ser un campo, una pantalla, o falta de valor percibido |

**5 Whys:**
```
Síntoma: Los usuarios no completan el onboarding
  → ¿Por qué? → Abandonan en algún punto del flujo
    → ¿Por qué? → Ese paso les genera fricción o no ven el valor de completarlo
      → ¿Por qué? → El producto no ha demostrado su valor antes de pedir esfuerzo al usuario
        → ¿Por qué? → El onboarding pide datos o acciones antes de mostrar qué gana el usuario
          → ¿Por qué? → El flujo fue diseñado pensando en lo que necesita el sistema, no en lo que motiva al usuario
```

**Síntesis:**
> El problema real es que el onboarding prioriza las necesidades del sistema sobre las del usuario: pide esfuerzo antes de entregar valor. Se manifiesta como abandono en algún paso del flujo y afecta a todos los usuarios nuevos. El costo es activación perdida para el negocio y frustración para el usuario. Lo que está fuera de scope es la adquisición y el producto en sí — el problema está en el puente entre registro y primer valor.

---

### Paso 3: Framework elegido

**HMW + Crazy 8s**: el problema ya está bien definido, se necesita divergir en soluciones.

---

### Paso 4: Facilitar

**HMWs generados:**

1. ¿Cómo podríamos mostrar el valor del producto antes de pedirle cualquier dato al usuario?
2. ¿Cómo podríamos reducir el onboarding al mínimo absoluto para llegar al "aha moment" más rápido?
3. ¿Cómo podríamos personalizar el flujo según la motivación con la que el usuario se registró?
4. ¿Cómo podríamos hacer que el usuario sienta progreso real en cada paso?
5. ¿Cómo podríamos dejar que el usuario explore el producto y complete el setup después?
6. ¿Cómo podríamos usar el contexto del usuario (industria, rol, caso de uso) para pre-rellenar el onboarding?
7. ¿Cómo podríamos convertir cada paso del onboarding en una acción que ya le da valor?
8. ¿Cómo podríamos identificar en qué paso exacto abandonan para priorizar la mejora?

**HMW prioritario:** #2 y #7 — ambos apuntan a la causa raíz: entregar valor antes de pedir esfuerzo.

**Crazy 8s sobre "reducir onboarding al mínimo y llegar al aha moment rápido":**

1. (Segura) Reducir el registro a email + contraseña y mover todo lo demás a un checklist post-activación
2. (Segura) Agregar una barra de progreso visual con el beneficio que se desbloquea al completar cada paso
3. (Interesante) Onboarding interactivo: el usuario hace la acción real dentro del producto, no en un formulario separado
4. (Interesante) Modo demo prellenado: el usuario ve el producto funcionando con datos de ejemplo antes de poner los propios
5. (Interesante) Onboarding por caso de uso: el usuario elige "quiero hacer X" y el flujo se adapta a eso
6. (Interesante) Email de seguimiento que retoma el onboarding donde lo dejó, con el contexto exacto
7. (Loca) Eliminar el onboarding: el producto aprende del comportamiento del usuario y se configura solo
8. (Loca) Que el onboarding lo complete un agente de IA en nombre del usuario con los datos disponibles (LinkedIn, etc.)

---

### Paso 5: Síntesis

**Top 3 oportunidades:**
1. **Modo demo prellenado** — bajo esfuerzo de implementación, alto impacto en percepción de valor inmediata
2. **Onboarding por caso de uso** — requiere más trabajo pero elimina irrelevancia percibida en cada paso
3. **Reducir registro al mínimo + checklist post-activación** — libera la fricción inicial sin perder los datos

**Siguiente paso:** Revisar analytics para identificar el paso exacto de mayor abandono. Si no hay datos, hacer 5 entrevistas rápidas con usuarios que abandonaron.

**Hipótesis a validar:** "Si mostramos el producto funcionando con datos de ejemplo antes de pedir que el usuario configure nada, la tasa de completitud del onboarding sube un 20%."

---

---

## Ejemplo 2 — Decisión entre dos enfoques técnicos con impacto en UX

**Contexto del usuario:**
> "Estamos evaluando si hacer búsqueda en tiempo real (mientras el usuario escribe) o con un botón de 'Buscar'. El equipo está dividido."

---

### Paso 1: Entender el contexto

El usuario está en etapa de **decisión** — hay dos opciones concretas y necesitan criterios para elegir.

Output necesario: análisis comparativo con criterios ponderados + recomendación.

---

### Paso 2: Diagnóstico

No se necesita diagnóstico profundo — el problema está bien delimitado. Pero sí hay que clarificar el contexto de uso:

- ¿Qué buscan los usuarios? (texto libre, filtros, ítems de un catálogo)
- ¿Cuántos resultados suele devolver una búsqueda?
- ¿Es una feature crítica o secundaria en el producto?
- ¿Hay restricciones técnicas de latencia o costo de queries?

---

### Paso 3: Framework elegido

**Pros/Cons + Criterios Ponderados** — hay dos opciones concretas y la decisión tiene múltiples dimensiones.

---

### Paso 4: Análisis

**Criterios definidos con el equipo:**

| Criterio | Peso |
|---|---|
| Experiencia del usuario percibida | 35% |
| Velocidad de implementación | 20% |
| Costo técnico (queries, infraestructura) | 20% |
| Mantenimiento futuro | 10% |
| Flexibilidad para evolucionar | 15% |

**Evaluación:**

| Criterio | Peso | Búsqueda en tiempo real | Botón de Buscar |
|---|---|---|---|
| UX percibida | 35% | 5 (1.75) | 3 (1.05) |
| Velocidad de implementación | 20% | 2 (0.40) | 5 (1.00) |
| Costo técnico | 20% | 2 (0.40) | 5 (1.00) |
| Mantenimiento | 10% | 3 (0.30) | 4 (0.40) |
| Flexibilidad | 15% | 4 (0.60) | 3 (0.45) |
| **Total** | | **3.45** | **3.90** |

**Matiz importante:** la búsqueda en tiempo real gana en UX pero pierde en costo y velocidad. El score favorece el botón, pero si la UX es el diferencial competitivo del producto, habría que subir su peso.

---

### Paso 5: Síntesis

**Recomendación:** Botón de Buscar como primera versión — con un path claro hacia tiempo real cuando haya más datos de uso y presupuesto técnico.

**Argumento clave:** La diferencia en UX percibida es real, pero no justifica el costo técnico si no se sabe aún cuánto usa esta feature el usuario. Es mejor lanzar rápido, medir, y mejorar.

**Siguiente paso:** Lanzar con botón, instrumentar la búsqueda para medir frecuencia y patrones de uso, revisar en 60 días si el volumen justifica el tiempo real.

**Hipótesis a validar:** "El botón de Buscar no genera fricción significativa si los resultados son rápidos (< 300ms) y relevantes."

---

---

## Ejemplo 3 — Exploración de nueva oportunidad de producto

**Contexto del usuario:**
> "Estamos pensando en agregar una feature de colaboración al producto — varias personas del equipo trabajando en lo mismo al mismo tiempo. No sé si tiene sentido o por dónde empezar."

---

### Paso 1: Entender el contexto

El usuario está en etapa de **descubrimiento** — la idea es vaga y no hay problema validado todavía. Se necesita Opportunity Solution Tree para no saltar a construir sin evidencia.

---

### Paso 2: Diagnóstico

**5 Whys del "queremos colaboración":**
```
Síntoma: El equipo quiere agregar colaboración
  → ¿Por qué? → Los usuarios lo están pidiendo
    → ¿Por qué? → Tienen que usar herramientas externas para trabajar en equipo sobre el mismo contenido
      → ¿Por qué? → El producto actual es individual — no tiene concepto de equipo
        → ¿Por qué? → Fue diseñado para un solo usuario; el caso de uso de equipo emergió después
          → ¿Por qué? → El mercado objetivo inicial era individual, pero hay adopción orgánica de equipos
```

**Síntesis:** El problema raíz es que el producto no tiene un modelo de equipo, lo que fuerza a los usuarios a hacer workarounds (copiar y pegar, exportar, reunirse para compartir pantalla). La demanda de "colaboración" es el síntoma; la oportunidad real es habilitar el trabajo en equipo, que puede tomar muchas formas.

---

### Paso 3: Framework elegido

**Opportunity Solution Tree** — hay que explorar el espacio de oportunidades antes de comprometerse con una solución específica como "colaboración en tiempo real".

---

### Paso 4: OST

**Outcome deseado:** Aumentar la retención de equipos (usuarios que invitan a otros miembros tienen LTV 3x mayor, según benchmarks del sector)

**Oportunidades identificadas:**

```
Retención de equipos
├── Oportunidad A: Los usuarios no pueden compartir trabajo con su equipo dentro del producto
│   ├── Solución A1: Sistema de permisos y acceso compartido a proyectos
│   ├── Solución A2: Exportación/importación con formato estructurado
│   └── Solución A3: Link de solo lectura para compartir sin cuenta
│
├── Oportunidad B: Los usuarios no saben qué hicieron sus compañeros desde la última vez que entraron
│   ├── Solución B1: Feed de actividad del equipo
│   └── Solución B2: Notificaciones de cambios relevantes
│
└── Oportunidad C: Los usuarios no pueden trabajar sobre lo mismo al mismo tiempo
    ├── Solución C1: Edición colaborativa en tiempo real (tipo Google Docs)
    ├── Solución C2: Sistema de turnos / check-out de secciones
    └── Solución C3: Comentarios y sugerencias sin edición directa
```

**Priorización de oportunidades:**
- **Oportunidad A** (más urgente): sin acceso compartido, las otras dos no tienen sentido
- **Oportunidad B** (segundo): una vez que hay acceso, la visibilidad de actividad es lo que crea hábito de equipo
- **Oportunidad C** (después): la edición simultánea es la más compleja y la menos crítica al inicio

---

### Paso 5: Síntesis

**Top 3 próximos pasos:**
1. Validar la oportunidad A con 5 entrevistas a usuarios actuales que trabajan en equipo — ¿cómo lo hacen hoy?
2. Construir la solución más simple de A: compartir proyecto con link o por email, permisos básicos
3. Medir si la activación de equipos sube antes de invertir en tiempo real

**Hipótesis:** "Si habilitamos el acceso compartido a proyectos, al menos el 30% de los usuarios activos invitará a un compañero en los primeros 30 días."

**Lo que NO hacer ahora:** Empezar por la edición en tiempo real — es la solución más cara y la menos validada de las tres.
