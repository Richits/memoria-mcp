# 02 · Modelo de datos

## Categorías de memoria

Cada memoria pertenece a **una** categoría. Las categorías son fijas (un `ENUM` en la BD), para que Claude clasifique siempre igual.

| Categoría | Qué guarda | Ejemplo | ¿Tiene estado? |
|---|---|---|---|
| `decision` | Una elección tomada y su porqué | "Usamos MariaDB en lugar de SQLite porque…" | `vigente` / `sustituida` |
| `problema` | Un fallo o bloqueo encontrado | "El USB de Debian 13 no arranca en UEFI de 32 bits" | `abierto` / `resuelto` |
| `solucion` | Cómo se resolvió un problema (enlaza con él) | "Usar el instalador de Debian 12 y actualizar" | — |
| `tarea` | Algo pendiente de hacer | "Configurar backups de la BD" | `pendiente` / `hecha` / `descartada` |
| `contexto` | Hechos estables del proyecto | "El servidor tiene 2 GB de RAM y UEFI de 32 bits" | — |
| `aprendizaje` | Algo aprendido que conviene recordar | "`git commit --amend` cambia el hash" | — |
| `sesion` | Resumen al cerrar una sesión | "Hoy: esquema SQL terminado, falta índice FULLTEXT" | — |

`solucion` → `problema`: una solución puede apuntar al problema que resuelve con `related_id`. Al guardarla, el servidor puede marcar el problema como `resuelto`.

## Tablas

> Esta es la especificación. El SQL lo escribes tú (tarea T07).

### `users`
Personas que usan el sistema. Un usuario puede tener varios tokens (uno por dispositivo, por ejemplo).

| Columna | Tipo | Notas |
|---|---|---|
| `id` | INT PK AUTO_INCREMENT | |
| `name` | VARCHAR(100) | Único |
| `created_at` | DATETIME | Por defecto, la hora actual |

### `api_tokens`

| Columna | Tipo | Notas |
|---|---|---|
| `id` | INT PK | |
| `user_id` | INT FK → users | |
| `label` | VARCHAR(100) | Nombre descriptivo: "Claude web portátil" |
| `token_prefix` | CHAR(12) | Primeros caracteres, para reconocerlo en el panel (`mm_a1b2c3d4`) |
| `token_hash` | CHAR(64) | SHA-256 en hexadecimal. **Nunca se guarda el token en claro.** Índice único. |
| `created_at` | DATETIME | |
| `last_used_at` | DATETIME NULL | Se actualiza en cada uso |
| `expires_at` | DATETIME NULL | NULL = no caduca |
| `revoked_at` | DATETIME NULL | NULL = activo |

### `projects`

| Columna | Tipo | Notas |
|---|---|---|
| `id` | INT PK | |
| `slug` | VARCHAR(50) | Único. Minúsculas y guiones: `pi-monitor`. Es lo que se escribe en `memoria-start`. |
| `name` | VARCHAR(100) | Nombre legible |
| `description` | TEXT NULL | |
| `created_at` | DATETIME | |

### `token_projects` (relación N:M)

| Columna | Tipo | Notas |
|---|---|---|
| `token_id` | INT FK → api_tokens | PK compuesta (`token_id`, `project_id`) |
| `project_id` | INT FK → projects | |
| `permission` | ENUM('read','write') | `write` incluye leer |

### `sessions`

| Columna | Tipo | Notas |
|---|---|---|
| `id` | INT PK | |
| `project_id` | INT FK | |
| `token_id` | INT FK | Quién la abrió |
| `started_at` | DATETIME | |
| `ended_at` | DATETIME NULL | |
| `summary_memory_id` | INT NULL FK → memories | La memoria `sesion` creada al cerrar |

### `memories` (tabla principal)

| Columna | Tipo | Notas |
|---|---|---|
| `id` | INT PK | |
| `project_id` | INT FK | **Toda consulta filtra por aquí** |
| `session_id` | INT NULL FK | Sesión en la que se creó |
| `token_id` | INT FK | Autor |
| `category` | ENUM(…las 7 categorías…) | |
| `status` | VARCHAR(20) NULL | Solo para categorías con estado |
| `title` | VARCHAR(200) | Una línea |
| `content` | TEXT | Desarrollo |
| `tags` | VARCHAR(255) NULL | Separados por comas |
| `related_id` | INT NULL FK → memories | Por ejemplo, solución → problema |
| `embedding` | VECTOR(512) NULL | NULL si Voyage falló (pendiente de backfill) |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | Se actualiza al modificar |

Índices:
- `FULLTEXT (title, content)`: búsqueda por palabras clave.
- `(project_id, category, status)`: listados del tipo "problemas abiertos de pi-monitor".
- Índice vectorial sobre `embedding`: **opcional**. Con pocos miles de filas, la fuerza bruta va bien. Pruébalo en T05.

### `usage_log`

| Columna | Tipo | Notas |
|---|---|---|
| `id` | BIGINT PK | |
| `token_id` | INT NULL FK | NULL si el token era inválido |
| `project_id` | INT NULL FK | |
| `tool` | VARCHAR(50) | `save_memory`, `search_memory`… |
| `ok` | BOOLEAN | |
| `error` | VARCHAR(255) NULL | |
| `latency_ms` | INT | |
| `embed_tokens` | INT | Tokens enviados a Voyage (para vigilar la cuota gratuita) |
| `created_at` | DATETIME | Índice |

### `admins`
Usuarios del panel (normalmente solo tú).

| Columna | Tipo | Notas |
|---|---|---|
| `id` | INT PK | |
| `username` | VARCHAR(50) | Único |
| `password_hash` | VARCHAR(255) | argon2 o bcrypt, **nunca** SHA-256 (ver doc 04) |

## Funciones de MariaDB que vas a usar

- `MATCH(title, content) AGAINST (? IN NATURAL LANGUAGE MODE)`: puntuación por palabras clave.
- `VEC_FromText('[0.1, 0.2, ...]')`: convierte texto JSON en un valor `VECTOR`.
- `VEC_DISTANCE_COSINE(embedding, VEC_FromText(?))`: distancia coseno (0 = idénticos). Ordena de forma **ascendente**.

## Cómo se carga el esquema en Docker

La imagen oficial de MariaDB ejecuta automáticamente los ficheros `.sql` de `/docker-entrypoint-initdb.d/` **la primera vez** que arranca con un volumen vacío. Montando la carpeta `sql/` del repositorio ahí, el esquema se crea solo.

Ojo: si el volumen ya tiene datos, esos scripts **no se vuelven a ejecutar**. Para cambios de esquema posteriores hace falta un script de migración que se ejecute a mano (ver T07).

## Diagrama entidad-relación

```mermaid
erDiagram
    users ||--o{ api_tokens : tiene
    api_tokens ||--o{ token_projects : accede
    projects ||--o{ token_projects : "es accedido"
    projects ||--o{ memories : contiene
    projects ||--o{ sessions : tiene
    sessions ||--o{ memories : "se crean en"
    api_tokens ||--o{ memories : escribe
    memories ||--o| memories : "related_id"
    api_tokens ||--o{ usage_log : genera
```
