# 04 · Seguridad, tokens y permisos

## Ciclo de vida de un token

1. **Creación (panel o script):** se generan 32 bytes aleatorios con un generador criptográfico (`secrets.token_urlsafe(32)`) y se añade el prefijo `mm_`.
2. Se muestra **una sola vez** en pantalla. En la BD solo se guardan el `token_prefix` y el `token_hash` (SHA-256).
3. **Uso:** Claude envía `Authorization: Bearer mm_...`. El servidor calcula el SHA-256, lo busca y comprueba que no esté revocado ni caducado.
4. **Revocación (panel):** se rellena `revoked_at` y el token deja de funcionar al instante.

### ¿Por qué SHA-256 para tokens y argon2/bcrypt para contraseñas?

- Una **contraseña** la elige una persona, así que tiene poca entropía y se puede adivinar por fuerza bruta. Necesita un hash **lento a propósito** (argon2, bcrypt).
- Un **token** tiene 256 bits aleatorios: es imposible adivinarlo aunque el hash sea rápido. SHA-256 basta, y permite buscarlo con un índice.
- Si alguien roba la BD, no puede usar los tokens: solo tiene sus hashes.

Compara hashes con `hmac.compare_digest`, no con `==`, para evitar ataques por tiempo de respuesta. Aquí el riesgo es pequeño, porque buscas por índice, pero es buena costumbre.

## Modelo de permisos

```
token ──(token_projects)──> proyecto : read | write
```

| Operación | read | write |
|---|---|---|
| `list_projects`, `start_session`, `search_memory`, `list_memories`, `get_memory` | ✅ | ✅ |
| `save_memory`, `update_memory`, `end_session` | ❌ | ✅ |
| Borrar memorias, gestionar tokens o proyectos | ❌ (solo panel) | ❌ (solo panel) |

La comprobación se hace **en un único sitio** (una función o decorador `require_permission(project, nivel)`), nunca repartida por cada herramienta.

## Exposición

| Superficie | Dónde escucha | Quién llega | Protección |
|---|---|---|---|
| `mcp` | `127.0.0.1:8000` | Internet, solo a través de Tailscale Funnel | Token obligatorio + límite de peticiones |
| `admin` | `127.0.0.1:8080` | Solo tú, por túnel SSH (`ssh -L 8080:localhost:8080 ...`) | SSH con clave + login de admin |
| `db` | Ningún puerto publicado | Solo los contenedores de la red interna de Docker | Usuario de BD con permisos mínimos |
| SSH | Host, puerto 22 | Red local y tailnet, según el firewall del servidor | Solo clave pública (ya configurado en el servidor) |

### Docker y el firewall

Docker añade sus propias reglas al firewall del sistema. Un puerto publicado como `8000:8000` se redirige **antes** de llegar a la cadena de entrada del host, así que **el firewall no lo bloquea** aunque su política sea descartar. Por eso:

- Publica siempre en `127.0.0.1:8000:8000`, nunca `8000:8000`.
- La BD no publica puerto en producción.
- Comprueba desde **otra máquina** que los puertos no responden (T04 y T21).
- No uses `nft flush ruleset`: borraría también las reglas de Docker y de Tailscale.

### El grupo `docker`

Añadir tu usuario al grupo `docker` permite usar Docker sin `sudo`, pero **equivale a darle permisos de root**: quien controla Docker puede montar cualquier directorio del sistema en un contenedor. Es una decisión consciente: o usas `sudo docker ...`, o aceptas que tu usuario sea, en la práctica, administrador.

## Secretos

- Contraseña de la BD, API key de Voyage y clave de sesión del panel van en un fichero **`.env`** con permisos `600`, **incluido en `.gitignore`**. Compose lo lee y se lo pasa a los contenedores.
- En el repo hay un `.env.example` con los nombres de las variables y valores ficticios.
- Las **imágenes de Docker no deben contener secretos**: nada de `COPY .env` en el `Dockerfile`. Un `.dockerignore` excluye `.env`.
- Lo mismo para el repositorio público: ni IPs, ni nombres de la tailnet, ni la URL de Funnel.

## Otras medidas

- **Límite de peticiones** por token (por ejemplo, 60 por minuto) y por IP en los 401, para frenar intentos de adivinar tokens.
- **Usuario de BD propio** (`memoria`) con permisos solo sobre su base de datos. La app nunca usa `root`.
- **Contenedores sin root:** la app se ejecuta dentro del contenedor con un usuario sin privilegios (`USER` en el `Dockerfile`).
- **Backups** diarios con `mariadb-dump`, guardando los 7 últimos y copiándolos fuera del servidor.
- **Logs** sin tokens: nunca escribas la cabecera `Authorization` en un log.
