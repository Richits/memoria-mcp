# 03 · Servidor MCP

## Qué es MCP

**Model Context Protocol** es un protocolo abierto para que un modelo como Claude use herramientas externas. Por debajo es **JSON-RPC 2.0**: Claude envía mensajes como `{"method": "tools/call", "params": {...}}` y el servidor responde.

Los métodos que importan:

| Método | Qué hace |
|---|---|
| `initialize` | Saludo inicial: versión del protocolo y capacidades |
| `tools/list` | El servidor devuelve sus herramientas: nombre, descripción y esquema JSON de parámetros |
| `tools/call` | Claude ejecuta una herramienta con unos argumentos |

**Transporte:** *Streamable HTTP*. Todo va por un único endpoint (`POST /mcp`) con JSON. Es el transporte que usan los conectores remotos de Claude.

> **La descripción de cada herramienta es un prompt.** Claude decide cuándo y cómo usarla leyendo esa descripción. Escríbelas con cuidado: qué hace, cuándo usarla y qué formato esperar.

## Diseño sin estado

Cada herramienta recibe el **`project` explícitamente**. El servidor no "recuerda" en qué proyecto estás entre llamadas, porque:

1. Claude web puede abrir conexiones nuevas en cualquier momento.
2. Un servidor sin estado es más simple, más fácil de probar y se puede reiniciar (o reconstruir su contenedor) sin perder nada.

La skill `memoria-start` es la que hace que Claude use siempre el mismo `project` durante la conversación.

## Herramientas

| Herramienta | Parámetros | Devuelve | Permiso |
|---|---|---|---|
| `list_projects` | — | Proyectos a los que tiene acceso el token, con su permiso | cualquiera |
| `start_session` | `project` | `session_id` + resumen del proyecto (ver abajo) | read |
| `save_memory` | `project`, `category`, `title`, `content`, `tags?`, `status?`, `related_id?`, `session_id?` | `id` creado | write |
| `search_memory` | `project`, `query`, `category?`, `limit?` (por defecto 8, máximo 20) | Lista de memorias con su puntuación | read |
| `list_memories` | `project`, `category?`, `status?`, `limit?` | Memorias más recientes que cumplen los filtros | read |
| `get_memory` | `project`, `id` | Memoria completa | read |
| `update_memory` | `project`, `id`, campos a cambiar | Memoria actualizada (se recalcula el vector si cambia el texto) | write |
| `end_session` | `project`, `session_id`, `summary` | `id` de la memoria `sesion` creada | write |

**No hay `delete_memory` para Claude.** Borrar solo se puede desde el panel. Así un error de Claude no destruye información.

### Resumen de `start_session`

Para que Claude arranque con contexto, devuelve en un solo bloque:
- Datos del proyecto (nombre y descripción).
- Último resumen de sesión.
- Problemas `abierto`.
- Tareas `pendiente`.
- Las 5 decisiones `vigente` más recientes.

Cada memoria va con su `id`, `title` y una versión recortada de `content` (unos 300 caracteres), para no gastar el contexto de Claude.

### Validaciones

- `project` existe y el token tiene acceso a él → si no, error `sin acceso al proyecto`.
- `category` está entre las 7 categorías.
- `status` es válido para esa categoría (por ejemplo, `abierto`/`resuelto` solo en `problema`).
- `title` ≤ 200 caracteres y `content` ≤ 8000 caracteres.
- `related_id` pertenece al mismo proyecto.

### Errores

Los errores de negocio se devuelven como **resultado de herramienta con error** (`isError: true`) y un mensaje claro, para que Claude pueda explicárselo al usuario. Los fallos de autenticación (token ausente o inválido) se devuelven como **HTTP 401** antes de llegar a MCP.

## Pruebas

- **MCP Inspector** (`npx @modelcontextprotocol/inspector`, en el portátil):
  - En desarrollo: conectar a `http://localhost:8000/mcp`.
  - Contra el servidor: como `mcp` solo escucha en `127.0.0.1`, primero se abre un túnel (`ssh -L 8000:localhost:8000 <servidor>`) y luego se conecta igual a `http://localhost:8000/mcp`.
  - En los dos casos, con la cabecera `Authorization: Bearer mm_...`.
- **Tests automáticos** (pytest) de la capa de servicio: guardar, buscar, permisos. Se ejecutan contra una base de datos de prueba levantada con Docker.
