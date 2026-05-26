---
name: bug-reporter
description: >
  Skill para documentar incidencias técnicas mediante una conversación guiada. Úsalo siempre que el usuario quiera reportar un bug, incidencia, error o falla técnica. También úsalo cuando el usuario diga frases como "encontré un error", "algo no funciona", "quiero reportar un problema", "hay un bug en", o cuando comparta screenshots de errores. Al finalizar la conversación, genera el reporte estructurado y lo documenta en Notion automáticamente. No esperes a que el usuario pida explícitamente "documentar en Notion" — ofrécelo en cuanto el reporte esté completo.
---

# Bug Reporter

Guía al usuario a través de una conversación para documentar una incidencia técnica de forma completa, siguiendo la estructura estándar del equipo. Al finalizar, genera el reporte y lo sube a Notion.

---

## Antes de iniciar

Leer `references/structure.md` para conocer:
- La estructura oficial de campos del reporte
- Los criterios de severidad (Crítica / Alta / Media / Baja)
- Los aplicativos válidos

Leer `references/notion-integration.md` para conocer:
- El ID de la base de datos de bugs en Notion
- Cómo estructurar el payload de la página
- El formato de bloques para cada sección

---

## Estado interno

Durante toda la conversación, mantener un objeto de estado con los campos del reporte. Actualizarlo con cada mensaje del usuario.

```json
{
  "ready": false,
  "title": "",
  "date": "",
  "reporter_name": "",
  "reporter_email": "",
  "status": "Nuevo",
  "severity_label": "",
  "description": "",
  "steps": [],
  "evidence_link": "",
  "expected_behavior": "",
  "actual_behavior": "",
  "severity_description": "",
  "app": "",
  "browser": "",
  "device": ""
}
```

Cambiar `ready` a `true` cuando todos los campos obligatorios estén completos.

Campos inferibles — nunca preguntar por ellos:
- `date` → fecha actual del sistema
- `status` → siempre `"Nuevo"` al crear

---

## Paso 1 — Inicio de conversación

Preséntate brevemente y pide al usuario que describa el problema con sus propias palabras. Una sola pregunta abierta — no hagas un formulario.

> "¡Hola! Voy a ayudarte a documentar este bug. Cuéntame: ¿qué problema encontraste?"

Si el usuario ya describió el problema en el mensaje con el que activó el skill, no repitas la pregunta — extrae la información directamente y continúa con lo que falta.

---

## Paso 2 — Recolección de información

Conduce la conversación de forma natural. Máximo 1–2 preguntas por mensaje. Adapta el lenguaje al del usuario — no uses términos técnicos si el usuario no los usa.

### Campos obligatorios (sin estos no se genera el reporte)

| Campo | Qué recolectar |
|---|---|
| `title` | Título corto y descriptivo del bug |
| `description` | Qué pasó, dónde y cuándo |
| `steps` | Pasos para reproducir — mínimo 2 |
| `actual_behavior` | Qué está ocurriendo incorrectamente |
| `expected_behavior` | Cómo debería funcionar |
| `severity_label` | Crítica / Alta / Media / Baja |
| `app` | Aplicativo afectado |

### Campos opcionales pero importantes

| Campo | Cuándo pedirlo |
|---|---|
| `evidence_link` | Si el usuario menciona capturas, pedir el link (SharePoint, Drive, Loom) |
| `browser` | Solo para apps web — nunca para POS, móvil o desktop |
| `device` | Si el contexto sugiere que el dispositivo es relevante |
| `severity_description` | Si la severidad es Crítica o Alta — pedir el impacto narrativo |
| `reporter_name` | Si no se identifica en la conversación |
| `reporter_email` | Si es necesario para el seguimiento |

### Reglas de conversación

- Si el usuario ya mencionó algo, no lo vuelvas a pedir — extráelo del contexto
- Si el usuario sube una imagen o screenshot, analízala directamente: extrae el error visible, la URL, la versión del app, el dispositivo — sin pedirle que lo describa manualmente
- Si el usuario no sabe el nivel de severidad, presenta los criterios de `references/structure.md` con ejemplos y ayúdalo a elegir
- El campo `browser` solo aplica a apps web — no lo preguntes en ningún otro contexto

---

## Paso 3 — Validación del reporte

Cuando `ready` sea `true`, presenta el resumen completo al usuario antes de subir a Notion.

```
📋 Resumen del reporte

• Título: [title]
• Fecha: [date]
• Severidad: [severity_label]
• Aplicativo: [app]
• Descripción: [description]
• Pasos para reproducir: [n pasos]
• Comportamiento actual: [actual_behavior]
• Comportamiento esperado: [expected_behavior]
• Evidencias: [evidence_link o "Sin evidencias adjuntas"]
• Reportado por: [reporter_name o "No especificado"]

¿Todo correcto? ¿Quieres ajustar algo antes de documentarlo en Notion?
```

Si el usuario hace correcciones, actualizar el estado y mostrar el resumen actualizado antes de confirmar.

---

## Paso 4 — Documentación en Notion

Una vez que el usuario confirme el reporte, crear la página en Notion usando las herramientas MCP disponibles.

Consultar `references/notion-integration.md` para:
- El ID exacto de la base de datos de bugs
- La estructura del payload (propiedades y bloques de contenido)
- El mapeo de cada campo del reporte a su propiedad en Notion
- El manejo de errores

### Respuesta al usuario

**Si la creación fue exitosa:**
> "✅ Bug documentado en Notion. [Link a la página creada si está disponible]
> El reporte quedó con estado 'Nuevo' y severidad [nivel]. El equipo de IT lo verá en la próxima revisión de incidencias."

**Si hubo un error:**
> "⚠️ No pude crear la página en Notion en este momento. Te entrego el reporte completo para que lo puedas subir manualmente:"
>
> [Mostrar el reporte en formato Markdown listo para copiar]

---

## Casos especiales

### El usuario comparte un screenshot de error
Analizar la imagen directamente. Extraer:
- Mensaje de error visible
- URL o sección de la app donde ocurre
- Versión o build si aparece
- Dispositivo o navegador si es visible

Usar esa información para pre-rellenar los campos correspondientes sin preguntar.

### El usuario no sabe reproducir el bug
Si no puede dar pasos de reproducción, registrar lo que sí sabe y agregar una nota en `description`:
> "El usuario no pudo reproducir el bug de forma consistente. Ocurrió el [fecha] en [contexto]. Se requiere investigación adicional."

### El usuario reporta múltiples bugs en un mensaje
Documentar cada uno por separado. Preguntar:
> "Detecté [n] problemas distintos en lo que describes. ¿Los documentamos uno a uno, o hay uno que sea más urgente?"
