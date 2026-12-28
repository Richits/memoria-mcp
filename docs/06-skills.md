# 06 · Skills de Claude

## Qué es una skill

Una **skill** es una carpeta con un fichero `SKILL.md`: instrucciones que Claude carga cuando son relevantes, o cuando la invocas por su nombre. El fichero empieza con una cabecera YAML:

```markdown
---
name: memoria-start
description: Inicia una sesión de trabajo con la memoria externa de un proyecto. Úsala cuando el usuario escriba /memoria-start <proyecto> o pida retomar un proyecto.
---

# Instrucciones
...
```

- `name`: identificador. Se invoca como `/memoria-start`.
- `description`: Claude la lee para decidir cuándo usar la skill, así que debe decir **cuándo**.
- El cuerpo: instrucciones paso a paso en lenguaje natural.

Las skills **no ejecutan código** en este diseño: solo le dicen a Claude **cómo y cuándo usar las herramientas del conector MCP**. La lógica vive en el servidor.

Para subirlas: comprime cada carpeta en un `.zip` y añádela desde la sección de skills en la configuración de Claude.

## Skills

### `memoria-start` (obligatoria)

**Uso:** `/memoria-start pi-monitor`

Instrucciones para Claude:
1. Llama a `start_session(project=<nombre>)`.
2. Si el proyecto no existe o no hay acceso, llama a `list_projects` y muestra los disponibles.
3. **Recuerda el `project` y el `session_id` durante toda la conversación.** Úsalos en cada llamada posterior a la memoria sin volver a preguntar.
4. Resume al usuario en pocas líneas dónde se quedó: último resumen, problemas abiertos y tareas pendientes.
5. A partir de aquí, guarda en memoria **sin que el usuario lo pida** cuando se tome una decisión, aparezca o se resuelva un problema, o surja una tarea. Avisa con una línea breve ("Guardado como decisión: …").

### `memoria-guardar`

**Uso:** `/memoria-guardar` (guarda lo último relevante) o en lenguaje natural ("apunta esto como problema").

1. Si no hay proyecto activo, pide ejecutar `memoria-start`.
2. Elige la **categoría** según las definiciones (tabla del doc 02).
3. Escribe un `title` de una línea y un `content` que se entienda **sin la conversación**: quien lo lea en otra sesión no tendrá el contexto.
4. Si es una `solucion`, busca antes el `problema` relacionado y pasa `related_id`.
5. Antes de guardar, busca si ya existe algo muy parecido. Si existe, actualízalo con `update_memory` en lugar de duplicarlo.

### `memoria-buscar`

**Uso:** `/memoria-buscar arranque UEFI` o "¿qué decidimos sobre la base de datos?".

1. Llama a `search_memory` con una consulta reformulada en palabras clave + significado.
2. Si hay pocos resultados, prueba una segunda consulta con otras palabras.
3. Responde citando el `id` y la fecha de cada memoria usada.

### `memoria-cierre`

**Uso:** `/memoria-cierre` al terminar de trabajar.

1. Repasa la conversación y comprueba que se hayan guardado las decisiones, problemas y tareas. Guarda los que falten.
2. Marca como `resuelto` o `hecha` lo que corresponda (`update_memory`).
3. Redacta un resumen de la sesión: qué se hizo, qué quedó a medias y el siguiente paso.
4. Llama a `end_session(project, session_id, summary)`.

## Cómo probarlas

- Una conversación nueva con `/memoria-start` de un proyecto con datos de prueba → ¿resume bien?
- Toma una decisión en la conversación → ¿la guarda sola, en la categoría correcta?
- Abre **otra** conversación, haz `/memoria-start` del mismo proyecto → ¿aparece lo de la anterior?
