# Estructura oficial del reporte de bugs

> Referencia para el skill `/bug-reporter`. Define los campos del reporte, los criterios de severidad y los aplicativos válidos.

---

## Campos del reporte

### Campos obligatorios

| Campo | Tipo | Descripción |
|---|---|---|
| `title` | Texto corto | Título descriptivo del bug. Formato recomendado: `[App] — Descripción del problema`. Máx. 80 caracteres. |
| `date` | Fecha | Fecha en que se reporta. Se calcula automáticamente — no preguntar. |
| `status` | Selección | Estado del bug. Siempre `Nuevo` al crear. |
| `severity_label` | Selección | Nivel de severidad: Crítica / Alta / Media / Baja |
| `app` | Selección | Aplicativo afectado (ver lista en sección de aplicativos) |
| `description` | Texto largo | Qué pasó, dónde y cuándo. Contexto completo del problema. |
| `steps` | Lista numerada | Pasos exactos para reproducir el bug. Mínimo 2 pasos. |
| `actual_behavior` | Texto largo | Qué está ocurriendo incorrectamente. Ser específico. |
| `expected_behavior` | Texto largo | Cómo debería funcionar si no hubiera el bug. |

### Campos opcionales

| Campo | Tipo | Descripción |
|---|---|---|
| `evidence_link` | URL | Link a capturas, video o grabación del error (SharePoint, Drive, Loom) |
| `browser` | Texto | Navegador y versión. Solo para apps web. |
| `device` | Texto | Dispositivo donde ocurrió (modelo, SO, versión) |
| `severity_description` | Texto largo | Descripción narrativa del impacto. Recomendado para Crítica y Alta. |
| `reporter_name` | Texto corto | Nombre de quien reporta |
| `reporter_email` | Email | Correo de quien reporta |

---

## Criterios de severidad

### 🔴 Crítica

El sistema está caído o hay pérdida de datos. Afecta a todos o a la mayoría de los usuarios en producción. No hay workaround posible.

**Ejemplos:**
- La aplicación no carga para ningún usuario
- Los pagos no se están procesando
- Se están perdiendo registros o datos de clientes
- Falla de seguridad o exposición de datos sensibles

**Acción esperada:** Escalamiento inmediato. El equipo de IT debe ser notificado fuera del ciclo normal de revisión.

---

### 🟠 Alta

Una funcionalidad principal está rota o degradada de forma significativa. Afecta a muchos usuarios. Existe un workaround pero es costoso o inaceptable.

**Ejemplos:**
- El módulo de facturación genera errores intermitentes
- Los reportes no se están generando correctamente
- El login falla para un segmento de usuarios
- Una integración crítica dejó de funcionar

**Acción esperada:** Prioridad en el próximo ciclo de revisión. No debería esperar más de 24–48 horas.

---

### 🟡 Media

Una funcionalidad secundaria está fallando o hay una degradación en la experiencia. El workaround es viable. No afecta operaciones críticas.

**Ejemplos:**
- Los filtros de búsqueda no funcionan correctamente
- Una notificación no está llegando
- Un campo no se está guardando bien en algunos casos
- Un flujo no funciona en un navegador específico

**Acción esperada:** Incluir en el siguiente sprint o ciclo de priorización.

---

### 🟢 Baja

Problema cosmético, de texto o de experiencia menor. No afecta la funcionalidad. El usuario puede continuar trabajando sin impacto real.

**Ejemplos:**
- Un texto está mal escrito o desactualizado
- Un elemento visual está desalineado
- Un mensaje de error no es claro
- Una animación no se muestra correctamente

**Acción esperada:** Acumular en el backlog de mejoras. Priorizar según capacidad.

---

## Árbol de decisión para severidad

Si el usuario no sabe qué severidad asignar, usar estas preguntas en orden:

```
¿El sistema está completamente caído o hay pérdida de datos?
  → SÍ → Crítica

¿La falla afecta a la mayoría de los usuarios o bloquea una operación esencial?
  → SÍ → Alta

¿Hay una forma alternativa de hacer lo mismo (workaround)?
  → NO → Alta
  → SÍ → Media

¿Es un problema visual, de texto o que no afecta la operación?
  → SÍ → Baja
  → NO → Media
```

---

## Aplicativos válidos

> Actualizar esta lista según los productos del `company-context.md`.

| Aplicativo | Descripción |
|---|---|
| [App 1] | [Descripción breve] |
| [App 2] | [Descripción breve] |
| [App 3] | [Descripción breve] |
| Otro | Para bugs que no corresponden a ningún aplicativo listado |

---

## Formato de pasos para reproducir

Los pasos deben ser:
- **Numerados** — en orden exacto de ejecución
- **Atómicos** — cada paso es una sola acción
- **Reproducibles** — cualquier persona del equipo técnico debería poder seguirlos

**Ejemplo de buenos pasos:**
1. Iniciar sesión con un usuario de rol Vendedor
2. Ir al módulo de Facturación → Nueva Factura
3. Agregar un producto con precio mayor a $1.000.000
4. Hacer clic en "Guardar"
5. Observar el comportamiento de la pantalla

**Ejemplo de malos pasos:**
1. Entrar al sistema
2. Intentar facturar
3. Ver el error

---

## Estados del bug

| Estado | Descripción |
|---|---|
| Nuevo | Recién reportado, sin asignar |
| En revisión | El equipo de IT lo está evaluando |
| En progreso | Hay un desarrollador trabajando en el fix |
| En QA | El fix está siendo validado |
| Resuelto | El bug fue corregido y verificado |
| Cerrado | Descartado o no reproducible |
| Diferido | Se pospone para una versión futura |
