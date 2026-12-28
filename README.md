# memoria-mcp

Servidor de **memoria persistente para Claude**, desplegado con **Docker Compose** en un servidor casero.

Claude se conecta a él como un conector MCP y puede guardar y recuperar lo trabajado en cada sesión: decisiones, problemas, soluciones, tareas pendientes y contexto. Así, una conversación nueva puede retomar el trabajo donde lo dejó otra.

> **Proyecto de aprendizaje.** El objetivo no es solo que funcione, sino aprender en el camino: Docker y Compose, diseño de APIs, autenticación con tokens, bases de datos con búsqueda semántica, el protocolo MCP y cómo exponer un servicio en internet de forma segura. Por eso la documentación explica el **porqué** de cada decisión.

## Características

- **Memoria separada por proyectos**: todo lo que se guarda o se lee pertenece a un proyecto.
- **Acceso con API tokens**: cada usuario tiene su token, y cada token tiene acceso a uno o varios proyectos (lectura o lectura y escritura).
- **Búsqueda híbrida**: palabras clave (FULLTEXT) + similitud semántica (vectores), combinadas.
- **Skills para Claude**: `memoria-start`, `memoria-guardar`, `memoria-buscar` y `memoria-cierre`.
- **Panel web de administración**: gestión de tokens, proyectos, uso y estadísticas.

## Stack

| Pieza | Tecnología |
|---|---|
| Servidor | Portátil reutilizado (Intel Atom x86-64, 2 GB RAM, eMMC) con Debian 13 |
| Despliegue | Docker + Docker Compose |
| Base de datos | MariaDB 11.8 en contenedor (FULLTEXT + tipo `VECTOR`) |
| Aplicación | Python 3 + SDK oficial de MCP + Starlette/FastAPI |
| Vectorización | Voyage AI `voyage-4-lite` (capa gratuita), 512 dimensiones |
| Exposición a internet | Tailscale Funnel (HTTPS gratuito) |
| Panel | Plantillas HTML renderizadas en servidor (Jinja2), accesible por túnel SSH |
| Desarrollo | Portátil con Ubuntu + el mismo Compose |

## Documentación

| Fichero | Contenido |
|---|---|
| [docs/01-arquitectura.md](docs/01-arquitectura.md) | Diagrama, componentes, flujos y recursos del servidor |
| [docs/02-modelo-datos.md](docs/02-modelo-datos.md) | Categorías de memoria y tablas de la base de datos |
| [docs/03-mcp.md](docs/03-mcp.md) | Qué es MCP y especificación de las herramientas |
| [docs/04-seguridad.md](docs/04-seguridad.md) | Tokens, permisos y exposición a internet |
| [docs/05-vectorizacion.md](docs/05-vectorizacion.md) | Embeddings, búsqueda híbrida y plan sin coste |
| [docs/06-skills.md](docs/06-skills.md) | Diseño de las skills de Claude |
| [docs/07-panel.md](docs/07-panel.md) | Panel de administración |
| [docs/08-decisiones.md](docs/08-decisiones.md) | Registro de decisiones de arquitectura (ADR) |
| [docs/09-docker.md](docs/09-docker.md) | Conceptos de Docker y diseño del Compose |
| [TAREAS.md](TAREAS.md) | **Lista de tareas** con objetivo, DoR y DoD |

## Cómo trabajar

Sigue [TAREAS.md](TAREAS.md) en orden. Cada tarea indica cuándo puedes empezarla (*Definition of Ready*) y cuándo está terminada (*Definition of Done*).

El flujo general es: **desarrollar en el portátil → probar con Docker en local → desplegar en el servidor con el mismo Compose.**

## Privacidad del repositorio

Este repositorio puede ser público. Por eso **nunca** contiene IPs, nombres de la red privada, la URL pública del servidor, contraseñas ni tokens. Todo eso va en el fichero `.env` (excluido por `.gitignore`) o en notas privadas.
