# 09 · Docker y Compose

## Conceptos básicos

| Concepto | Qué es | Analogía |
|---|---|---|
| **Imagen** | Plantilla de solo lectura: sistema mínimo + tu aplicación + dependencias. Se construye con un `Dockerfile`. | Una clase |
| **Contenedor** | Una imagen en ejecución, con su propio sistema de ficheros, red y procesos aislados. | Un objeto de esa clase |
| **Volumen** | Almacenamiento que vive **fuera** del contenedor. Sobrevive aunque el contenedor se borre. | Un disco externo |
| **Red** | Red virtual entre contenedores. Dentro de ella se encuentran por **nombre** (`db`, `mcp`). | Un switch privado |
| **Compose** | Fichero YAML que describe varios contenedores, sus redes y volúmenes, y los arranca juntos. | El plano de la instalación |

### ¿Qué aísla un contenedor? (relación con Sistemas Operativos)

Un contenedor **no es una máquina virtual**: comparte el kernel del host. El aislamiento lo da el propio kernel de Linux:
- **Namespaces:** cada contenedor ve su propio árbol de procesos (su proceso principal es el PID 1), sus propias interfaces de red y su propio sistema de ficheros.
- **cgroups:** limitan cuánta CPU y memoria puede usar. `mem_limit: 256m` en Compose es un límite de cgroup.

Por eso arranca en milisegundos y gasta mucha menos RAM que una máquina virtual.

### El ciclo de vida

```
Dockerfile ──docker build──> imagen ──docker run──> contenedor
                                                        │
                                   datos importantes ───┴──> volumen
```

Regla de oro: **los contenedores son desechables; los datos van en volúmenes.** Debes poder borrar y recrear cualquier contenedor sin perder nada.

## Diseño del Compose del proyecto

Tres servicios en una red interna:

| Servicio | Imagen | Puertos (producción) | Volúmenes | Límite RAM |
|---|---|---|---|---|
| `db` | `mariadb:11.8` (oficial) | ninguno | `db-data` (datos), `./sql` (init, solo lectura), configuración de poca memoria | 256 MB |
| `mcp` | construida desde el `Dockerfile` del repo | `127.0.0.1:8000:8000` | ninguno (sin estado) | 192 MB |
| `admin` | la misma imagen que `mcp`, otro comando | `127.0.0.1:8080:8080` | ninguno | 160 MB |

Detalles que debe tener el Compose:
- `restart: unless-stopped` en los tres: arrancan solos tras reiniciar el servidor.
- **`healthcheck`** en `db`, y `depends_on: db: condition: service_healthy` en `mcp` y `admin`, para que la app no arranque antes de que la BD acepte conexiones.
- `env_file: .env` para los secretos.
- Rotación de logs (`logging: options: max-size / max-file`) para no llenar la eMMC.

### Desarrollo frente a producción

Compose combina varios ficheros. El patrón:

- `compose.yaml`: lo común (servicios, red, volúmenes, límites).
- `compose.override.yaml`: **solo en desarrollo** (en el portátil). Compose lo aplica automáticamente si existe. Por ejemplo, publica `db` en `127.0.0.1:3306` para inspeccionarla con un cliente.
- En el servidor no existe el override, así que se usa solo `compose.yaml`.

Decide si `compose.override.yaml` va en el repo (útil como ejemplo) o en `.gitignore`.

## Dockerfile de la aplicación

Puntos que debe cumplir (T19):
- Imagen base pequeña: `python:3.x-slim`.
- **Orden de capas pensando en la caché:** primero copiar `requirements.txt` e instalar dependencias, y **después** copiar el código. Así, cambiar código no reinstala las dependencias.
- **Usuario sin privilegios** (`USER app`) al final.
- `.dockerignore` que excluya `.env`, `.git`, `.venv`, `__pycache__` y `tests/`.
- Un solo `Dockerfile` para `mcp` y `admin`: cambia el comando de arranque (`command:` en Compose).

## Comandos que vas a usar

| Comando | Para qué |
|---|---|
| `docker compose up -d` | Crear y arrancar todo en segundo plano |
| `docker compose up -d --build` | Igual, reconstruyendo la imagen (tras cambiar código) |
| `docker compose ps` | Estado de los servicios (y de los healthchecks) |
| `docker compose logs -f mcp` | Ver los logs de un servicio en directo |
| `docker compose exec db mariadb -u root -p` | Abrir un cliente SQL dentro del contenedor de la BD |
| `docker compose exec mcp sh` | Abrir una terminal dentro de un contenedor |
| `docker stats` | Consumo de CPU y RAM de cada contenedor en directo |
| `docker compose down` | Parar y borrar los contenedores (**los volúmenes se conservan**) |
| `docker compose down -v` | ⚠️ Lo mismo **y borra los volúmenes**: pierdes la base de datos |
| `docker image prune` | Borrar imágenes que ya no se usan (libera espacio en la eMMC) |

## Errores típicos

| Síntoma | Causa habitual |
|---|---|
| La app no conecta con `localhost:3306` | Dentro de un contenedor, `localhost` es **el propio contenedor**. La BD se llama `db` (el nombre del servicio). |
| Los cambios en `sql/` no se aplican | Los scripts de init solo se ejecutan con el volumen vacío. |
| El puerto responde desde otra máquina | Se publicó como `8000:8000` en lugar de `127.0.0.1:8000:8000`. |
| La BD se reinicia sola | Superó su `mem_limit` y el kernel la mató (OOM). Revisa `docker stats` y su configuración de memoria. |
| Se perdieron los datos | Se usó `down -v`, o los datos no estaban en un volumen. |
