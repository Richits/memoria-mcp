# 07 · Panel de administración

Aplicación web pequeña, **renderizada en servidor** (plantillas Jinja2 + HTML + un poco de CSS). Sin frameworks de JavaScript: menos que instalar y menos RAM. Para las gráficas puedes usar Chart.js desde un CDN.

Corre en su propio contenedor (`admin`), publicado solo en `127.0.0.1:8080` del servidor.

## Cómo se accede: túnel SSH

Desde tu portátil:

```bash
ssh -L 8080:localhost:8080 <servidor>
```

y abres `http://localhost:8080` en el navegador.

**Qué hace el túnel:** SSH escucha en el puerto 8080 de tu portátil y reenvía, cifrado, todo lo que llegue ahí al `localhost:8080` **del servidor**. El panel nunca se expone a ninguna red, ni siquiera a la de casa: para llegar a él hace falta tu clave SSH.

## Pantallas

| Ruta | Pantalla | Contenido |
|---|---|---|
| `/login` | Login | Usuario y contraseña del admin (tabla `admins`) |
| `/` | Resumen | Tarjetas: nº de proyectos, tokens activos, memorias totales, llamadas hoy, tokens de Voyage consumidos frente a los 200 M gratis. Gráfica de llamadas de los últimos 30 días. |
| `/tokens` | Tokens | Tabla: prefijo, etiqueta, usuario, proyectos, último uso, estado. Botones: crear, revocar. |
| `/tokens/nuevo` | Crear token | Usuario, etiqueta, caducidad opcional, proyectos con permiso read/write. Al guardar, **muestra el token una única vez** con un botón de copiar. |
| `/tokens/{id}` | Detalle de token | Editar proyectos y permisos; historial de uso del token. |
| `/proyectos` | Proyectos | Tabla: slug, nombre, nº de memorias por categoría, última actividad. Crear proyecto. |
| `/proyectos/{slug}` | Detalle de proyecto | Estadísticas del proyecto, tokens con acceso, explorador de memorias. |
| `/memorias` | Explorador | Filtros (proyecto, categoría, estado, texto) y tabla paginada. Ver, editar y **borrar** (el único sitio donde se puede borrar). |
| `/uso` | Registro de uso | `usage_log` paginado y filtrable: token, proyecto, herramienta, resultado y latencia. |

## Estadísticas

Todas salen de consultas `GROUP BY` sobre `memories` y `usage_log`:

- Memorias por proyecto y por categoría.
- Problemas abiertos frente a resueltos, por proyecto.
- Llamadas por día, por herramienta y por token.
- Tasa de errores y latencia media de `search_memory`.
- Tokens de Voyage usados (suma de `embed_tokens`) frente a la cuota gratuita.
- Memorias con `embedding IS NULL` (pendientes de backfill).

## Seguridad del panel

- Contraseña de admin hasheada con argon2 o bcrypt.
- Sesión con cookie firmada (`ADMIN_SECRET_KEY` en el `.env`), `HttpOnly`.
- Protección CSRF en los formularios que modifican datos (crear o revocar token, borrar memoria).
- Comando para crear el primer admin, ejecutado dentro del contenedor (`docker compose exec admin python -m scripts.crear_admin`). No hay registro público.
