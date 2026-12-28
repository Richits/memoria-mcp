# TAREAS

Cada tarea tiene:

- **Objetivo:** qué se consigue y por qué.
- **DoR (Definition of Ready):** qué tiene que cumplirse para **empezarla**.
- **DoD (Definition of Done):** qué tiene que cumplirse para darla por **terminada**.

Marca `[x]` al terminar. Haz un commit por tarea (o varios, pero que el último mencione la tarea: `T07: esquema SQL`).

**Dónde se hace cada tarea:** 💻 portátil de desarrollo · 🖥️ servidor · 🌐 web (GitHub, Claude, Voyage).

Fases: F0 preparación · F1 aprender Docker · F2 datos · F3 núcleo · F4 vectorización · F5 MCP · F6 contenedores y despliegue · F7 skills · F8 panel · F9 operación.

---

## F0 · Preparación

### [x] T01 · Repositorio y estructura 💻🌐

- **Objetivo:** tener el repositorio en GitHub con esta documentación y la estructura de carpetas del proyecto.
- **DoR:** cuenta de GitHub con tu clave SSH dada de alta; esta documentación descargada.
- **DoD:**
  - Repositorio `memoria-mcp` creado, con `README.md`, `TAREAS.md` y `docs/`.
  - Carpetas vacías (con un `.gitkeep`): `app/`, `sql/`, `skills/`, `scripts/`, `tests/`.
  - `.gitignore` con al menos `.env`, `__pycache__/`, `.venv/`, `*.pyc` y `backups/`.
  - `.env.example` con las variables y valores ficticios: `MARIADB_ROOT_PASSWORD`, `DB_HOST=db`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `VOYAGE_API_KEY`, `EMBEDDINGS_PROVIDER`, `ADMIN_SECRET_KEY`.
  - Push hecho y diagramas Mermaid visibles en GitHub.
  - Revisado que no hay IPs, nombres de la tailnet ni secretos en ningún fichero.

### [x] T02 · Servidor preparado para el proyecto 🖥️

- **Objetivo:** que el servidor pueda descargar el repositorio y tenga espacio y RAM para el proyecto.
- **DoR:** T01 terminada; acceso SSH al servidor funcionando.
- **DoD:**
  - `git` instalado y configurado (`user.name`, `user.email`).
  - Si el repo es **privado**: una *deploy key* (clave SSH de solo lectura, creada en el servidor y dada de alta en el repo de GitHub). Si es **público**: clonado por HTTPS.
  - Repositorio clonado en `~/memoria-mcp`.
  - Anotados `free -h` y `df -h /` como referencia antes de instalar nada.
  - Entrada añadida en el diario del servidor.

---

## F1 · Aprender Docker

### [x] T03 · Instalar Docker y Compose 🖥️💻

- **Objetivo:** Docker funcionando en el servidor y en el portátil, sin romper el firewall ni el acceso SSH.
- **DoR:** T02 terminada; doc 09 leído; **una segunda sesión SSH abierta** como vía de rescate.
- **DoD:**
  - Docker Engine y el plugin Compose instalados desde el repositorio oficial de Docker (en el servidor y en el portátil).
  - `docker run --rm hello-world` funciona en los dos.
  - Decidido y anotado si tu usuario entra en el grupo `docker` o usas `sudo` (ver doc 04, "El grupo docker").
  - Tras instalar: una **nueva** conexión SSH funciona, `tailscale status` está bien y tus reglas de nftables siguen cargadas (`sudo nft list tables` muestra tu tabla y las de Docker).
  - Rotación de logs global en `/etc/docker/daemon.json` (por ejemplo, `max-size 10m`, `max-file 3`).
  - Entrada en el diario del servidor (qué se instaló y cómo revertirlo).

### [ ] T04 · Laboratorio de Docker 🖥️

- **Objetivo:** entender imágenes, contenedores, volúmenes, redes y puertos **antes** de usarlos en el proyecto, y comprobar en persona lo de Docker y el firewall.
- **DoR:** T03 terminada.
- **DoD:** fichero `docs/10-laboratorio-docker.md` con lo que hiciste y lo que observaste en cada punto:
  1. Arrancar un `mariadb:11.8` con `docker run`, conectarte dentro con `docker exec` y crear una tabla.
  2. Borrar el contenedor y crear otro **sin volumen** → los datos se pierden. Repetirlo **con volumen** → los datos siguen.
  3. Publicar un puerto como `8081:80` (con `nginx`, por ejemplo) y comprobar **desde otra máquina de tu red** que responde **aunque tu firewall descarta por defecto**. Repetir con `127.0.0.1:8081:80` → ya no responde desde fuera, pero sí con `curl` dentro del servidor.
  4. Dos contenedores en la misma red de usuario: uno alcanza al otro por su nombre.
  5. Un contenedor con `--memory 64m` y ver el límite en `docker stats`.
  6. Limpieza: `docker ps -a`, `docker volume ls`, `docker system df`, y borrar todo lo del laboratorio.

### [ ] T05 · Comprobaciones de viabilidad 🖥️

- **Objetivo:** confirmar que las piezas clave funcionan en el servidor antes de programar.
- **DoR:** T04 terminada.
- **DoD:** resultados anotados (✅/❌) en `docs/10-laboratorio-docker.md`:
  - En un contenedor `mariadb:11.8`: crear una tabla con `VECTOR(4)` y `FULLTEXT`, insertar 3 filas, ordenar con `VEC_DISTANCE_COSINE` y buscar con `MATCH ... AGAINST`.
  - Con una configuración de poca memoria y `--memory 256m`: MariaDB arranca y se mantiene estable (`docker stats`).
  - `free -h` del servidor con ese contenedor en marcha.

---

## F2 · Datos

### [ ] T06 · Compose de desarrollo con la base de datos 💻

- **Objetivo:** la base de datos del proyecto, definida en Compose, funcionando en el portátil.
- **DoR:** T05 terminada; doc 09 leído.
- **DoD:**
  - `compose.yaml` con el servicio `db`: imagen `mariadb:11.8`, volumen con nombre `db-data`, `./sql` montado en `/docker-entrypoint-initdb.d` (solo lectura), configuración de poca memoria montada, `mem_limit`, `healthcheck`, `restart: unless-stopped`, `env_file: .env`.
  - Configuración de poca memoria en `config/mariadb/low-memory.cnf` (por ejemplo, `innodb_buffer_pool_size = 64M`, `max_connections = 20`, `performance_schema = OFF`).
  - `compose.override.yaml` que publica `db` en `127.0.0.1:3306` (solo para desarrollo).
  - `docker compose up -d` → `docker compose ps` muestra `db` como `healthy`.
  - Puedes conectarte desde el portátil con `mariadb -h 127.0.0.1 -u ...`.

### [ ] T07 · Esquema SQL 💻

- **Objetivo:** traducir el doc 02 a SQL.
- **DoR:** T06 terminada; doc 02 leído.
- **DoD:**
  - `sql/01-schema.sql` crea **todas** las tablas del doc 02, con claves foráneas, `ENUM`, índices (incluido `FULLTEXT(title, content)`) y la columna `VECTOR(512)`.
  - Motor InnoDB y `utf8mb4` en todas las tablas.
  - `sql/00-usuario.sql` (o variables de la imagen) crea el usuario `memoria` con permisos solo sobre su base de datos.
  - Con el volumen vacío (`docker compose down -v && docker compose up -d`), el esquema se crea solo y `SHOW TABLES;` muestra las 8 tablas.
  - Anotado en el README cómo aplicar cambios de esquema cuando ya hay datos (los scripts de init no se repiten).

### [ ] T08 · Datos de prueba y consultas clave 💻

- **Objetivo:** validar el modelo con datos y escribir a mano las consultas que usará la app.
- **DoR:** T07 terminada.
- **DoD:**
  - `sql/90-seed.sql` (solo para desarrollo): 1 usuario, 2 proyectos, 2 tokens (uno con `read` en un proyecto y otro con `write` en ambos; el hash puede ser inventado por ahora) y unas 15 memorias variadas **sin** vector.
  - `sql/consultas.sql` con las consultas funcionando:
    - Proyectos y permisos de un token, dado su hash.
    - Problemas abiertos y tareas pendientes de un proyecto.
    - Búsqueda FULLTEXT dentro de un proyecto.
    - Memorias por categoría (`GROUP BY`).
  - Comprobado que la búsqueda FULLTEXT **no** devuelve memorias de otro proyecto.
  - Decidido cómo evitar que el seed se cargue en producción (por ejemplo, montándolo solo desde el override).

---

## F3 · Núcleo de la aplicación

### [ ] T09 · Esqueleto de la app Python 💻

- **Objetivo:** proyecto Python que arranca, lee la configuración y conecta con la BD.
- **DoR:** T07 terminada.
- **DoD:**
  - Entorno virtual en el portátil (`python3 -m venv .venv`) y `requirements.txt`.
  - `app/config.py` carga la configuración desde variables de entorno y falla con un mensaje claro si falta alguna.
  - `app/db.py` con una función para obtener una conexión (o un pool pequeño).
  - `scripts/check_db.py` conecta y muestra el número de memorias (en desarrollo, con `DB_HOST=127.0.0.1`).
  - El `.env` real **no** aparece en `git status`.

### [ ] T10 · Capa de acceso a datos (repositorio) 💻

- **Objetivo:** todas las consultas SQL en un solo módulo, con funciones claras.
- **DoR:** T08 y T09 terminadas.
- **DoD:**
  - `app/repo.py` con funciones del estilo `get_token_by_hash`, `get_project_by_slug`, `insert_memory`, `update_memory`, `list_memories`, `search_fulltext`, `insert_usage`, `create_session` y `close_session`.
  - **Todas** usan consultas parametrizadas (`%s`), nunca `f"... {variable}"`.
  - Tests en `tests/test_repo.py` contra una BD de pruebas (otra base de datos en el mismo contenedor, o un contenedor aparte): insertar y leer una memoria, filtrado por proyecto.

### [ ] T11 · Generación y verificación de tokens 💻

- **Objetivo:** crear tokens seguros y verificarlos (doc 04).
- **DoR:** T10 terminada.
- **DoD:**
  - `app/tokens.py`: `generar_token()` devuelve `(token_en_claro, prefijo, hash)`; `verificar(token)` devuelve el token de la BD o `None` (revocado, caducado o inexistente).
  - `scripts/crear_token.py --user X --label Y --project slug:write ...` crea el token y lo imprime **una vez**. (Lo usarás hasta tener el panel.)
  - Tests: token válido, revocado, caducado e inventado.
  - Comprobado en la BD que solo se guarda el hash.

### [ ] T12 · Autorización por proyecto 💻

- **Objetivo:** un único punto que decide si un token puede leer o escribir en un proyecto.
- **DoR:** T11 terminada.
- **DoD:**
  - Función `require_permission(token, project_slug, "read"|"write")` que devuelve el proyecto o lanza una excepción con un mensaje claro.
  - Tests de la matriz del doc 04: read lee ✅, read escribe ❌, write lee ✅, proyecto ajeno ❌, proyecto inexistente ❌.

---

## F4 · Vectorización

### [ ] T13 · Proveedor de embeddings 💻🌐

- **Objetivo:** convertir texto en vectores con Voyage, detrás de una interfaz intercambiable.
- **DoR:** T09 terminada; cuenta en Voyage AI y API key en el `.env`.
- **DoD:**
  - `app/embeddings.py` con la interfaz `EmbeddingProvider.embed(textos, input_type) -> list[list[float]]` y las implementaciones `VoyageProvider` y `NullProvider`.
  - `EMBEDDINGS_PROVIDER` en el `.env` elige cuál se usa.
  - Llamada HTTP con `httpx`, timeout de unos 10 s y manejo de errores (no se cuelga si no hay internet).
  - Script de prueba: vectoriza "el servidor no arranca", "el portátil no se enciende" y "receta de tortilla", y muestra que la similitud coseno de las dos primeras es mayor que la de la primera con la tercera.

### [ ] T14 · Guardado con vector y búsqueda híbrida 💻

- **Objetivo:** el servicio de memoria completo: guardar con vector y buscar combinando FULLTEXT y vectores con RRF.
- **DoR:** T10, T12 y T13 terminadas.
- **DoD:**
  - `app/memory_service.py` con `save`, `update`, `search`, `list`, `start_session` y `end_session`, que aplica permisos y registra en `usage_log` (incluido `embed_tokens`).
  - `search` ejecuta las dos búsquedas (top 20 cada una) y fusiona con RRF (k = 60) según el doc 05.
  - Test: con los datos de prueba vectorizados, una búsqueda con sinónimos encuentra la memoria correcta, y una búsqueda de un identificador exacto también.

### [ ] T15 · Fallback y backfill 💻

- **Objetivo:** que el sistema funcione aunque Voyage falle.
- **DoR:** T14 terminada.
- **DoD:**
  - Si Voyage falla al guardar → se guarda con `embedding NULL` y sin error para el usuario.
  - Si falla al buscar → solo FULLTEXT, con un aviso en la respuesta.
  - `scripts/backfill.py` vectoriza las memorias con `embedding IS NULL` (en lotes).
  - Probado con una API key falsa.

---

## F5 · Servidor MCP

### [ ] T16 · Servidor MCP mínimo 💻

- **Objetivo:** un servidor MCP que responde, con una herramienta `ping`, probado con MCP Inspector.
- **DoR:** T09 terminada; doc 03 leído.
- **DoD:**
  - `app/mcp_app.py` arranca con uvicorn en el puerto 8000, transporte Streamable HTTP, endpoint `/mcp`.
  - Herramienta `ping` que devuelve `"pong"` y la hora.
  - MCP Inspector se conecta a `http://localhost:8000/mcp`, lista las herramientas y ejecuta `ping`.

### [ ] T17 · Autenticación y registro en el servidor MCP 💻

- **Objetivo:** ninguna petición llega a las herramientas sin un token válido.
- **DoR:** T11 y T16 terminadas.
- **DoD:**
  - Un middleware lee `Authorization: Bearer ...`: sin token o con token inválido → **HTTP 401**; con token válido, el token queda accesible para las herramientas.
  - `last_used_at` se actualiza.
  - Límite de peticiones: más de 60 por minuto y token → error 429.
  - La cabecera `Authorization` **no** aparece en ningún log.
  - Probado con el Inspector: sin cabecera falla; con el token de `crear_token.py` funciona.

### [ ] T18 · Herramientas de memoria 💻

- **Objetivo:** exponer por MCP las 8 herramientas del doc 03.
- **DoR:** T14 y T17 terminadas.
- **DoD:**
  - Las 8 herramientas implementadas, con **descripciones** que expliquen cuándo usarlas y con los esquemas de parámetros correctos (enums de categoría y estado).
  - Los errores de negocio se devuelven como `isError` con un mensaje claro.
  - Probado con el Inspector un flujo completo: `start_session` → `save_memory` ×3 → `search_memory` → `update_memory` (resolver un problema) → `end_session`.
  - Con un token `read` comprobado que `save_memory` falla con un mensaje claro.

---

## F6 · Contenedores y despliegue

### [ ] T19 · Dockerfile de la aplicación 💻

- **Objetivo:** empaquetar la app en una imagen, siguiendo las buenas prácticas del doc 09.
- **DoR:** T18 terminada.
- **DoD:**
  - `Dockerfile` basado en `python:3.x-slim`: dependencias primero y código después (caché de capas), usuario sin privilegios al final.
  - `.dockerignore` que excluye al menos `.env`, `.git`, `.venv`, `__pycache__` y `tests/`.
  - Servicio `mcp` añadido al `compose.yaml`: `build: .`, `127.0.0.1:8000:8000`, `mem_limit`, `depends_on` con `service_healthy`, `env_file`, `DB_HOST=db`.
  - En el portátil, `docker compose up -d --build` → el Inspector funciona contra el contenedor igual que antes.
  - Comprobado que la imagen no contiene el `.env` (`docker compose exec mcp ls -la`).
  - Anotado el tamaño de la imagen (`docker images`).

### [ ] T20 · Despliegue en el servidor 🖥️

- **Objetivo:** el mismo Compose funcionando en el servidor, con datos reales y arranque automático.
- **DoR:** T19 terminada; T03 terminada en el servidor.
- **DoD:**
  - `git pull` en el servidor; `.env` de producción creado allí a mano (permisos `600`), con contraseñas **distintas** a las de desarrollo.
  - **Sin** `compose.override.yaml` en el servidor: la BD no publica ningún puerto.
  - `docker compose up -d --build` → `db` en `healthy` y `mcp` en marcha.
  - `docker stats`: consumo dentro de los límites; `free -h` anotado.
  - `sudo reboot` → tras el arranque, todo vuelve solo (`docker compose ps`).
  - Desde el portátil, con túnel (`ssh -L 8000:localhost:8000 ...`), el Inspector funciona contra el servidor.
  - Entrada en el diario del servidor.

---

## F7 · Exposición, conexión con Claude y skills

### [ ] T21 · HTTPS público con Tailscale Funnel 🖥️

- **Objetivo:** que el servidor MCP sea accesible por HTTPS desde internet, y **solo** él.
- **DoR:** T20 terminada (nunca expongas un servidor sin autenticación).
- **DoD:**
  - Funnel activo apuntando a `127.0.0.1:8000`, y configurado para persistir tras reiniciar.
  - Desde el móvil **con datos** (fuera de tu WiFi): `https://<equipo>.<tailnet>.ts.net/mcp` sin token → 401.
  - Desde otra máquina de tu **red local**: ni el 8000 ni el 8080 responden en la IP del servidor.
  - URL anotada en tus notas privadas o en el `.env` (**no** en el repositorio).

### [ ] T22 · Conector en Claude web 🌐

- **Objetivo:** Claude usa tu memoria.
- **DoR:** T21 terminada; token creado con acceso a un proyecto de prueba (`docker compose exec mcp python -m scripts.crear_token ...`).
- **DoD:**
  - Conector personalizado añadido en Claude con la URL del Funnel y, en *Request headers*, `Authorization: Bearer mm_...`.
  - En una conversación, Claude lista las herramientas y ejecuta `list_projects` correctamente.
  - Las llamadas aparecen en `usage_log`.

### [ ] T23 · Skill `memoria-start` 💻🌐

- **Objetivo:** iniciar una sesión ligada a un proyecto con un solo comando.
- **DoR:** T22 terminada; doc 06 leído.
- **DoD:**
  - `skills/memoria-start/SKILL.md` escrito según el doc 06, y subido a Claude.
  - En una conversación nueva, `/memoria-start <proyecto>` llama a `start_session`, resume el estado del proyecto y las llamadas siguientes usan ese proyecto sin volver a preguntarlo.
  - Con un proyecto inexistente, muestra la lista de disponibles.

### [ ] T24 · Skills `memoria-guardar`, `memoria-buscar` y `memoria-cierre` 💻🌐

- **Objetivo:** completar el conjunto de skills.
- **DoR:** T23 terminada.
- **DoD:**
  - Las tres en `skills/`, subidas a Claude.
  - Cada una probada con al menos un caso de los descritos en el doc 06.

### [ ] T25 · Prueba de extremo a extremo entre sesiones 🌐

- **Objetivo:** comprobar que la memoria **cruza conversaciones**, que es la razón de ser del proyecto.
- **DoR:** T24 terminada.
- **DoD:**
  - Conversación A: `/memoria-start memoria-mcp`, se toma una decisión, se encuentra un problema, `/memoria-cierre`.
  - Conversación B (nueva): `/memoria-start memoria-mcp` → Claude menciona la decisión y el problema abierto **sin que tú se lo digas**.
  - Conversación C con un token sin acceso a ese proyecto → no ve nada.
  - Resultado anotado en `docs/11-pruebas.md`.

---

## F8 · Panel de administración

### [ ] T26 · Esqueleto del panel y login 💻

- **Objetivo:** web en el puerto 8080 con login de admin, en su propio contenedor.
- **DoR:** T10 terminada; doc 07 leído.
- **DoD:**
  - `app/admin_app.py` con plantilla base Jinja2 (cabecera y menú).
  - Servicio `admin` en el `compose.yaml`: misma imagen que `mcp`, otro `command`, `127.0.0.1:8080:8080`, `mem_limit`.
  - `scripts/crear_admin.py`, ejecutable con `docker compose exec admin ...`, crea un admin con la contraseña hasheada con argon2/bcrypt.
  - Login y logout funcionan; sin sesión, cualquier ruta redirige a `/login`.
  - Cookie de sesión firmada y `HttpOnly`.

### [ ] T27 · Gestión de tokens 💻

- **Objetivo:** crear, ver, editar permisos y revocar tokens desde el panel.
- **DoR:** T11 y T26 terminadas.
- **DoD:**
  - Pantallas `/tokens`, `/tokens/nuevo` y `/tokens/{id}` según el doc 07.
  - Al crear un token se muestra una sola vez; al recargar la página ya no aparece.
  - Revocar funciona al instante (comprobado con el Inspector: el token revocado da 401).
  - Formularios con protección CSRF.

### [ ] T28 · Gestión de proyectos 💻

- **Objetivo:** crear proyectos y ver su detalle.
- **DoR:** T26 terminada.
- **DoD:**
  - `/proyectos` (listar y crear) y `/proyectos/{slug}` (detalle y tokens con acceso).
  - El slug se valida (minúsculas, números y guiones) y es único.

### [ ] T29 · Estadísticas y registro de uso 💻

- **Objetivo:** ver cómo se usa el sistema.
- **DoR:** T26 terminada; hay datos en `usage_log`.
- **DoD:**
  - Página `/` con las tarjetas y la gráfica del doc 07.
  - `/uso` paginado y filtrable.
  - Indicador de cuota de Voyage (tokens usados frente a 200 M).
  - Las consultas de estadísticas tardan menos de 2 s en el servidor con los datos actuales.

### [ ] T30 · Explorador de memorias 💻

- **Objetivo:** buscar, revisar, corregir y borrar memorias.
- **DoR:** T14 y T26 terminadas.
- **DoD:**
  - `/memorias` con filtros y paginación; vista de detalle; edición (recalcula el vector si cambia el texto).
  - Borrado con confirmación (único sitio donde se puede borrar).

### [ ] T31 · Desplegar el panel 🖥️

- **Objetivo:** el panel funcionando en el servidor, accesible solo por túnel SSH.
- **DoR:** T27–T30 terminadas.
- **DoD:**
  - `git pull` + `docker compose up -d --build` en el servidor; `admin` en marcha.
  - Primer admin de producción creado con `docker compose exec admin ...`.
  - Desde el portátil: `ssh -L 8080:localhost:8080 <servidor>` → el panel abre en `http://localhost:8080`.
  - Comprobado que el 8080 **no** responde desde la red local ni desde la URL de Funnel.

---

## F9 · Operación

### [ ] T32 · Copias de seguridad 🖥️💻

- **Objetivo:** no perder la memoria si falla la eMMC o se borra el volumen.
- **DoR:** T20 terminada.
- **DoD:**
  - `scripts/backup.sh` ejecuta `docker compose exec -T db mariadb-dump ...`, guarda el resultado comprimido y con fecha **fuera del volumen** (por ejemplo, `~/backups/memoria-mcp/`) y conserva los 7 últimos.
  - Programado con cron o un timer de systemd (diario).
  - Copia periódica al portátil (`rsync` o `scp`).
  - **Restauración probada** en el portátil: levantar un `db` vacío, restaurar el backup y comprobar los datos. (Un backup que no se ha probado a restaurar no cuenta.)

### [ ] T33 · Endurecimiento y mantenimiento 🖥️

- **Objetivo:** reducir riesgos y el desgaste de la eMMC con el sistema en marcha.
- **DoR:** T31 terminada.
- **DoD:**
  - Backfill programado (por ejemplo, cada hora con `docker compose exec mcp python -m scripts.backfill` desde cron o un timer).
  - Procedimiento de actualización documentado: `git pull` → `docker compose up -d --build` → comprobar → `docker image prune`.
  - Actualización de la imagen de MariaDB probada primero en el portátil.
  - Repasada la tabla de exposición del doc 04 punto por punto, desde fuera y desde la red local.
  - `docker system df` revisado; espacio de la eMMC bajo control.

### [ ] T34 · Documentación final 💻

- **Objetivo:** que tu yo futuro (o cualquiera) pueda reinstalarlo desde cero.
- **DoR:** el resto de tareas terminadas.
- **DoD:**
  - README con la instalación paso a paso: clonar → `.env` → `docker compose up -d` → crear admin → Funnel → conector → skills.
  - ADR actualizados con los cambios que hayan surgido.
  - Diagrama de arquitectura actualizado a lo que se construyó de verdad.
  - Repasado que el repositorio sigue sin contener datos privados.

---

## Orden y dependencias

```mermaid
flowchart LR
    T01 --> T02 --> T03 --> T04 --> T05
    T05 --> T06 --> T07 --> T08
    T07 --> T09
    T08 & T09 --> T10 --> T11 --> T12
    T09 --> T13
    T10 & T12 & T13 --> T14 --> T15
    T09 --> T16
    T11 & T16 --> T17
    T14 & T17 --> T18 --> T19 --> T20 --> T21 --> T22 --> T23 --> T24 --> T25
    T10 --> T26
    T11 & T26 --> T27
    T26 --> T28
    T26 --> T29
    T14 & T26 --> T30
    T27 & T28 & T29 & T30 --> T31
    T20 --> T32
    T31 --> T33
    T25 & T32 & T33 --> T34
```

**Primer hito con valor real: T22** (Claude conectado a tu memoria). El panel (F8) puede esperar: hasta entonces, los tokens se crean con `scripts/crear_token.py`.
