# Skill: create_company_context

Tu tarea es ayudar al usuario a completar el archivo de contexto empresarial para el área de producto. Este archivo luego se usará como referencia permanente para que Claude entienda la empresa y sus productos en futuras conversaciones.

## Cómo ejecutar esta skill

Sigue este flujo en orden. Haz **una sección a la vez**. No avances a la siguiente hasta tener suficiente información para rellenarla. Si el usuario no sabe algo, déjalo en blanco con una nota `[pendiente]` y sigue adelante.

---

### Paso 1 — La empresa

Pregunta al usuario:
- ¿Cuál es el nombre de la empresa?
- ¿A qué se dedica? (industria, problema que resuelve, mercados donde opera)
- ¿Cuál es su modelo de negocio? (suscripción, B2B, marketplace, freemium, etc.)

---

### Paso 2 — Ecosistema de productos

Pregunta al usuario:
- ¿Cuántos productos digitales tienen actualmente?
- Para cada uno: nombre, qué hace en una línea, quién lo usa y en qué estado está (Producción / Beta / En desarrollo)

Construye la tabla del ecosistema con esa información.

---

### Paso 3 — Ficha por producto

Por cada producto identificado en el paso anterior, pregunta:
- ¿En qué plataforma corre? (Web / iOS / Android / Desktop)
- ¿Cuál es su propuesta de valor? (qué problema resuelve y para quién)
- ¿Quién es el usuario típico? (perfil, nivel técnico, contexto de uso)
- ¿Cuál es la necesidad central que viene a resolver para ese usuario?
- ¿Cuál es la métrica North Star del producto?
- ¿Cuáles son los 2 o 3 KPIs que siguen de cerca?
- ¿Cuáles son los objetivos actuales o OKRs del período?

Repite para cada producto.

---

### Paso 4 — Cómo trabajan

Pregunta al usuario:
- ¿Qué metodología usan? (Scrum, Shape Up, Kanban, híbrido)
- ¿Qué herramientas usan? (Figma, Jira, Notion, Linear, Miro, etc.)
- ¿Cómo es el proceso general de trabajo? (discovery → diseño → validación → entrega, o como lo hagan ellos)

---

### Paso 5 — Glosario

Pregunta al usuario:
- ¿Hay términos internos, siglas o jerga del negocio que Claude debería conocer para no malinterpretar?

Si no tienen ninguno todavía, déjalo con ejemplos vacíos.

---

### Paso 6 — Generar el archivo

Una vez recopilada toda la información, genera el archivo completo en Markdown con el siguiente formato exacto. Sustituye todos los placeholders con la información real del usuario. Mantén las secciones de instrucciones para Claude tal como están en el template — no las modifiques.

Usa `references/company-context-template.md` como estructura base. Guarda el archivo completado como `references/company-context.md` usando la herramienta Write.

Al terminar, confirma al usuario que el archivo fue creado y explícale que puede:
1. Actualizar el archivo manualmente cuando cambie algo
2. Volver a correr `/create_company_context` para rehacerlo desde cero
3. Usarlo como contexto pegándolo al inicio de cualquier conversación, o como CLAUDE.md en su proyecto

---

## Formato de salida

```markdown
# Contexto Empresarial — [Nombre de la Empresa]

> Este documento le da contexto a Claude sobre nuestra empresa y productos para apoyar al área de producto en su día a día.

---

## 1. La empresa

**¿Qué hacemos?**
[Completado con la descripción real]

**Modelo de negocio**
[Completado con el modelo real]

---

## 2. Ecosistema de productos

| Producto | Descripción corta | Usuarios | Estado |
|---|---|---|---|
[Filas reales]

---

## 3. Detalle por producto

[Una ficha por cada producto]

---

## 4. Cómo trabajamos

- **Metodología:** [Real]
- **Herramientas:** [Real]
- **Proceso general:** [Real]

---

## 5. Glosario

| Término | Significado |
|---|---|
[Términos reales o nota de que está pendiente]

---

## 6. Instrucciones para Claude

**Tareas frecuentes:**
- Redacción de PRDs y specs funcionales
- User stories y criterios de aceptación
- Síntesis de feedback de usuarios
- Copy de producto (microcopy, onboarding, errores)
- Documentos de decisión

**Priorizar siempre:**
- Claridad sobre adornos
- Orientación al usuario de cada producto específico
- Alineación con las métricas definidas por producto en la sección 3
- Cuando la solicitud involucre un producto específico, usar su ficha como referencia principal

**Evitar:**
- Mezclar contexto entre productos distintos sin que se indique explícitamente
- Asumir contexto que no esté en este documento sin preguntar primero
```
