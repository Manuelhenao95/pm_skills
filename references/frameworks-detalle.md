# Frameworks de Ideación — Guías Paso a Paso

> Referencia detallada para el skill `/brainstorm`. Cada sección explica cuándo usar el framework, cómo facilitarlo y qué errores evitar.

---

## 1. Jobs to Be Done (JTBD)

### ¿Cuándo usarlo?
Cuando el problema está poco definido, cuando se quiere entender la motivación real del usuario (no sus pedidos superficiales), o cuando hay riesgo de construir lo que el usuario dice que quiere en lugar de lo que realmente necesita.

### Estructura base
```
Cuando [situación o contexto],
quiero [motivación o acción],
para [resultado o beneficio esperado].
```

### Paso a paso
1. **Identifica la situación**: ¿En qué contexto exacto aparece la necesidad? (lugar, momento, estado emocional)
2. **Distingue el job funcional del emocional**: el job funcional es lo que hace; el emocional es cómo quiere sentirse
3. **Escribe 3–5 jobs** desde distintos ángulos del mismo problema
4. **Valida con el usuario**: ¿cuál de estos describe mejor lo que realmente buscan?
5. **Elige el job más prometedor** para construir soluciones sobre él

### Ejemplo
> "Cuando termino una reunión de diseño, quiero tener un resumen de los acuerdos en un lugar compartido, para no perder tiempo repasando lo hablado en la próxima sesión."

### Errores frecuentes
- Mezclar el job con la solución ("quiero un botón que...")
- Describir el job desde el punto de vista del negocio, no del usuario
- Escribir jobs demasiado amplios ("quiero ser más productivo")

---

## 2. How Might We (HMW)

### ¿Cuándo usarlo?
Después de identificar un problema o job claro. HMW convierte problemas en oportunidades de diseño, lo que abre el espacio de soluciones sin comprometerse con ninguna todavía.

### Estructura base
```
¿Cómo podríamos [verbo] [objeto] para [beneficio o contexto]?
```

### Paso a paso
1. **Parte del problema o job** identificado en el paso anterior
2. **Escribe al menos 8 HMWs** — la cantidad fuerza creatividad
3. **Varía la amplitud**: algunos muy específicos, otros más abiertos
4. **Agrúpalos por tema** si hay muchos (UX, negocio, técnico, emocional)
5. **Vota o prioriza**: ¿cuál HMW tiene más potencial de impacto?
6. **Usa el HMW seleccionado** como punto de entrada para generar soluciones

### Escala de amplitud
| Muy estrecho | Equilibrado | Muy amplio |
|---|---|---|
| ¿Cómo podríamos enviar el resumen automáticamente al terminar la reunión? | ¿Cómo podríamos ayudar a los equipos a capturar acuerdos sin esfuerzo extra? | ¿Cómo podríamos eliminar la fricción en la comunicación de equipos distribuidos? |

Apunta al **nivel equilibrado**: suficientemente específico para generar ideas, suficientemente amplio para no cerrar soluciones.

### Errores frecuentes
- Escribir HMWs que ya implican una solución ("¿Cómo podríamos hacer un bot que resuma?")
- Quedarse con el primero que suena bien sin explorar variantes
- HMWs demasiado amplios que no orientan la ideación

---

## 3. Crazy 8s Adaptado

### ¿Cuándo usarlo?
Cuando hay que generar volumen de ideas rápido, cuando el equipo está bloqueado en una sola solución, o cuando se quiere romper el pensamiento lineal.

### Estructura
8 ideas en el menor tiempo posible, sin filtrar. La velocidad fuerza creatividad y evita la autocensura.

### Paso a paso
1. **Define el HMW o problema** sobre el que se va a idear
2. **Pon un límite de tiempo**: 8 minutos en talleres presenciales; en formato texto, genera las 8 ideas de un tirón sin detenerte a evaluar
3. **Distribuye las ideas así**:
   - 2 ideas **seguras**: soluciones obvias pero sólidas, que probablemente ya se han pensado
   - 4 ideas **interesantes**: requieren esfuerzo moderado, son novedosas pero viables
   - 2 ideas **locas**: disruptivas, quizás inviables hoy, pero que inspiran nuevas direcciones
4. **Presenta las 8 sin editar** — el filtro viene después
5. **Selecciona 1–3** para desarrollar con más detalle

### Reglas
- No evalúes mientras generas
- Ninguna idea es demasiado absurda en esta fase
- Cada idea debe ser distinta — no variaciones de la misma

### Errores frecuentes
- Detenerse a evaluar antes de llegar a 8
- Generar 8 variaciones del mismo concepto
- Descartar las ideas "locas" antes de extraer lo que inspiran

---

## 4. Matriz Impacto vs Esfuerzo

### ¿Cuándo usarlo?
Cuando ya hay un conjunto de ideas y hay que decidir qué priorizar. Es el framework de convergencia por excelencia.

### Los 4 cuadrantes

```
              ALTO IMPACTO
                    |
   Big Bets         |    Quick Wins
   (apostar con     |    (hacer ya)
    criterio)       |
                    |
ALTO ───────────────┼─────────────── BAJO
ESFUERZO            |               ESFUERZO
                    |
   Money Pit        |    Fill-ins
   (evitar)         |    (si hay tiempo)
                    |
              BAJO IMPACTO
```

| Cuadrante | Descripción | Acción recomendada |
|---|---|---|
| **Quick Wins** | Alto impacto, bajo esfuerzo | Priorizar ahora |
| **Big Bets** | Alto impacto, alto esfuerzo | Planificar con cuidado, validar antes |
| **Fill-ins** | Bajo impacto, bajo esfuerzo | Hacer si hay capacidad libre |
| **Money Pit** | Bajo impacto, alto esfuerzo | Descartar o replantear |

### Paso a paso
1. **Lista todas las ideas** a evaluar
2. **Define impacto en términos de negocio o usuario**: ¿cuánto mueve la aguja en la North Star o en el KPI relevante?
3. **Define esfuerzo en términos reales**: tiempo de desarrollo, complejidad técnica, dependencias
4. **Puntúa cada idea** de 1 a 5 en ambas dimensiones
5. **Ubica en el cuadrante** y discute los casos límite
6. **Decide**: ¿qué va al roadmap, qué se descarta, qué necesita más validación?

### Consideraciones importantes
- El esfuerzo es relativo al equipo y momento actual — calibra con el equipo técnico
- Una idea en "Money Pit" puede convertirse en "Quick Win" si se replantea el alcance
- No uses esta matriz sola para ideas muy nuevas — primero valida las hipótesis de impacto

### Errores frecuentes
- Sobreestimar impacto de ideas que gustan emocionalmente
- No involucrar al equipo técnico para estimar esfuerzo
- Tratar el cuadrante como decisión final en lugar de insumo para la conversación

---

## 5. Opportunity Solution Tree (OST)

### ¿Cuándo usarlo?
Cuando se quiere conectar explícitamente las soluciones con los outcomes del negocio y las necesidades del usuario. Ideal para estructurar un discovery sprint o para comunicar estrategia de producto.

### Estructura
```
Outcome deseado
└── Oportunidad 1 (necesidad o dolor del usuario)
    ├── Solución A
    │   └── Experimento para validar A
    └── Solución B
        └── Experimento para validar B
└── Oportunidad 2
    └── Solución C
        └── Experimento para validar C
```

### Paso a paso
1. **Define el outcome**: una métrica o comportamiento de usuario que quieres mover (no un feature, no una solución)
   - Bien: "Aumentar la retención al día 30"
   - Mal: "Lanzar la feature de notificaciones"
2. **Identifica oportunidades**: necesidades no satisfechas o puntos de dolor que, si se resuelven, mueven el outcome
3. **Genera soluciones**: para cada oportunidad, al menos 2–3 soluciones distintas
4. **Define experimentos**: para cada solución, ¿cuál es la forma más rápida de saber si funciona?
5. **Prioriza por oportunidad primero**, no por solución — trabaja en profundidad antes de saltar a la siguiente rama

### Reglas del OST
- Un outcome, muchas oportunidades
- Una oportunidad, muchas soluciones
- Nunca te enamores de una solución antes de validar la oportunidad
- Los experimentos deben ser más baratos que construir la solución

### Errores frecuentes
- Empezar con soluciones y trabajar hacia atrás
- Confundir oportunidades con soluciones ("oportunidad: hacer un onboarding")
- Tener un árbol tan amplio que no permite decidir por dónde empezar

---

## 6. Rose / Bud / Thorn

### ¿Cuándo usarlo?
Cuando se quiere hacer una retrospectiva de un producto o feature existente, cuando hay que identificar qué mejorar en una experiencia ya lanzada, o cuando el equipo necesita alinear perspectivas antes de idear.

### Las tres categorías

| Símbolo | Nombre | Pregunta |
|---|---|---|
| 🌹 Rose | Lo que funciona bien | ¿Qué está dando valor hoy? ¿Qué debemos proteger? |
| 🌱 Bud | Lo que tiene potencial | ¿Qué está a medio desarrollar? ¿Qué podría florecer si se le da atención? |
| 🌵 Thorn | Lo que genera fricción | ¿Qué está fallando o frustrando a los usuarios? ¿Qué quita valor? |

### Paso a paso
1. **Define el foco**: ¿sobre qué producto, feature o experiencia se hace el análisis?
2. **Genera items** para cada categoría — mínimo 3 por categoría
3. **Prioriza los thorns**: ¿cuáles son los más críticos? ¿cuáles tienen mayor impacto negativo?
4. **Explora los buds**: ¿cuáles vale la pena desarrollar ahora? ¿cuál tiene más potencial?
5. **Conecta con oportunidades**: usa los thorns y buds como insumo para HMWs o para el OST

### Cuándo no usarlo
- Cuando todavía no hay nada lanzado (no hay roses ni thorns reales, solo supuestos)
- Cuando el equipo ya sabe bien qué está fallando y necesita pasar a soluciones

### Errores frecuentes
- Llenarlo de opiniones del equipo sin datos de usuarios
- Ignorar los roses y trabajar solo sobre los thorns (lleva a destruir lo que funciona)
- No conectar los resultados con acciones concretas

---

## 7. Pros / Cons + Criterios Ponderados

### ¿Cuándo usarlo?
Cuando hay 2–4 opciones concretas y se necesita decidir entre ellas con criterios explícitos. Es el framework de decisión, no de ideación.

### Versión simple: Pros / Cons

Para cada opción, lista:
- **Pros**: ventajas, beneficios, lo que juega a favor
- **Cons**: desventajas, riesgos, lo que juega en contra

Útil para decisiones rápidas o cuando los criterios son obvios.

### Versión avanzada: Criterios Ponderados

1. **Define los criterios de decisión** (máx. 5):
   - Impacto en usuario
   - Velocidad de implementación
   - Riesgo técnico
   - Alineación con estrategia
   - Costo
2. **Asigna un peso** a cada criterio (deben sumar 100%)
3. **Puntúa cada opción** del 1 al 5 en cada criterio
4. **Calcula el score ponderado**: puntuación × peso para cada criterio, suma por opción
5. **La opción con mayor score** es la ganadora — pero discute si el resultado es contraintuitivo

### Ejemplo de tabla

| Criterio | Peso | Opción A | Opción B | Opción C |
|---|---|---|---|---|
| Impacto en usuario | 40% | 4 (1.6) | 3 (1.2) | 5 (2.0) |
| Velocidad | 30% | 5 (1.5) | 2 (0.6) | 3 (0.9) |
| Riesgo técnico | 30% | 3 (0.9) | 5 (1.5) | 2 (0.6) |
| **Total** | | **4.0** | **3.3** | **3.5** |

### Errores frecuentes
- Definir los criterios después de tener la opción favorita (confirmation bias)
- Usar demasiados criterios — pierde claridad
- Ignorar el resultado porque "no se siente bien" sin cuestionar los pesos
