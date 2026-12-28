# 01 · Arquitectura

## Visión general

```mermaid
flowchart LR
    U([Tú]) --> CW
    LEN([Portátil de desarrollo]) -- "ssh -L 8080:localhost:8080" --> SSHD

    subgraph NUBE["Nube de Anthropic"]
        CW["Claude web / app<br/>+ skills memoria-*"]
    end

    CW -- "MCP · Streamable HTTP<br/>Authorization: Bearer mm_..." --> TF

    subgraph SRV["Servidor · Debian 13"]
        TF["Tailscale Funnel<br/>HTTPS público"] -- "127.0.0.1:8000" --> MCP
        SSHD["OpenSSH"] -- "127.0.0.1:8080" --> ADM

        subgraph DOCKER["Docker Compose · red interna"]
            MCP["mcp<br/>servidor MCP · Python"] --> DB[("db<br/>MariaDB 11.8")]
            ADM["admin<br/>panel web · Python"] --> DB
        end
    end

    MCP -- "HTTPS · texto → vector" --> VOY["Voyage AI<br/>voyage-4-lite · 512 dim"]
```

Tres ideas clave:

1. **Claude web no se ejecuta en tu ordenador.** Las llamadas al conector salen de los servidores de Anthropic. Por eso el servidor MCP debe ser accesible por HTTPS desde internet, y de eso se encarga Tailscale Funnel.
2. **Nada escucha en la red.** Los contenedores publican sus puertos **solo en `127.0.0.1`**. Funnel y SSH, que corren en el propio servidor, son las únicas puertas de entrada. Así no hay que abrir ningún puerto en el firewall.
3. **La base de datos no publica ningún puerto.** Solo es accesible desde la red interna de Docker, por los contenedores `mcp` y `admin`.

## Componentes

| Componente | Dónde corre | Responsabilidad | Puerto |
|---|---|---|---|
| **Tailscale Funnel** | Servidor (host) | URL pública HTTPS fija (`https://<equipo>.<tailnet>.ts.net`). Gestiona el TLS y reenvía a `127.0.0.1:8000`. | 443 público |
| **OpenSSH** | Servidor (host) | Acceso de administración, y túnel para llegar al panel. | 22 |
| **mcp** | Contenedor | Habla MCP con Claude. Autenticación, herramientas, lógica de memoria y llamadas a Voyage. | `127.0.0.1:8000` |
| **admin** | Contenedor | Panel web: tokens, proyectos, memorias, estadísticas. Login propio. | `127.0.0.1:8080` |
| **db** | Contenedor | MariaDB 11.8. Datos en un volumen de Docker. | ninguno (solo red interna) |
| **Voyage AI** | Externo | Convierte texto en vectores. | — |

`mcp` y `admin` comparten código (la capa de datos, los tokens), pero son **contenedores separados**: si el panel falla, la memoria sigue funcionando, y solo `mcp` está expuesto a internet.

## Flujos principales

### Inicio de sesión de trabajo (`memoria-start`)

```mermaid
sequenceDiagram
    actor Tú
    participant C as Claude
    participant S as mcp
    participant DB as db
    Tú->>C: /memoria-start pi-monitor
    C->>S: start_session(project="pi-monitor")
    S->>DB: ¿token con acceso a pi-monitor?
    DB-->>S: sí (write)
    S->>DB: crear fila en sessions
    S->>DB: últimas decisiones, problemas abiertos, último resumen
    S-->>C: session_id + resumen del proyecto
    C-->>Tú: "Retomamos pi-monitor. Último punto: ..."
```

### Guardar una memoria

```mermaid
sequenceDiagram
    participant C as Claude
    participant S as mcp
    participant V as Voyage AI
    participant DB as db
    C->>S: save_memory(project, category="decision", title, content)
    S->>S: validar token + permiso write
    S->>V: embed(title + content, input_type="document")
    alt Voyage responde
        V-->>S: vector[512]
    else Voyage falla
        S->>S: vector = NULL (se rellenará después)
    end
    S->>DB: INSERT memories (+ vector)
    S->>DB: INSERT usage_log
    S-->>C: id de la memoria
```

### Buscar

```mermaid
sequenceDiagram
    participant C as Claude
    participant S as mcp
    participant V as Voyage AI
    participant DB as db
    C->>S: search_memory(project, query)
    S->>V: embed(query, input_type="query")
    par
        S->>DB: top N por FULLTEXT (MATCH ... AGAINST)
    and
        S->>DB: top N por distancia coseno (VEC_DISTANCE_COSINE)
    end
    S->>S: fusionar rankings (RRF)
    S-->>C: resultados ordenados
```

## Entornos

| | Desarrollo | Producción |
|---|---|---|
| Máquina | Portátil (Ubuntu) | Servidor (Debian 13) |
| Base de datos | Contenedor `db`, con el puerto publicado en `127.0.0.1:3306` para inspeccionarla | Contenedor `db`, **sin** puerto publicado |
| Aplicación | Python ejecutándose directamente (rápido de iterar), o en contenedor | Contenedores `mcp` y `admin` |
| Acceso de Claude | MCP Inspector en local | Tailscale Funnel |
| Datos | De prueba | Reales |

El mismo `compose.yaml` sirve para los dos; las diferencias van en un fichero de override (ver doc 09).

## Recursos del servidor

| Recurso | Valor | Consecuencia en el diseño |
|---|---|---|
| CPU | Intel Atom, 4 núcleos, x86-64 | Las imágenes oficiales de Docker funcionan sin problemas. Suficiente para pocas peticiones por minuto. |
| RAM | ~1,9 GB (unos 1,45 GB libres en reposo) | Límites de memoria en cada contenedor. MariaDB afinada para poca memoria. Sin embeddings en local. |
| Almacenamiento | eMMC de 32 GB | Las escrituras la desgastan: logs de Docker con rotación y limpieza de imágenes antiguas. |
| Red | Solo WiFi | Una caída del WiFi deja el servicio sin acceso: Claude debe recibir errores claros y no quedarse colgado. |

Presupuesto aproximado de RAM:

| Proceso | RAM objetivo |
|---|---|
| Sistema base + SSH + Tailscale | ~400 MB (medido en reposo) |
| Docker (dockerd + containerd) | ~100 MB |
| `db` (límite) | 256 MB |
| `mcp` (límite) | 192 MB |
| `admin` (límite) | 160 MB |
| Margen | ~800 MB |

## Riesgos

| Riesgo | Mitigación |
|---|---|
| Los puertos publicados por Docker se saltan el firewall del host | Publicar siempre en `127.0.0.1:...`. Comprobarlo desde otra máquina (T04 y T21). |
| MariaDB consume más RAM de la prevista | Configuración de poca memoria + `mem_limit` en Compose. Vigilar con `docker stats`. |
| Voyage cae o se acaban los tokens gratis | La búsqueda FULLTEXT funciona sola; los vectores pendientes se rellenan después (backfill). |
| Alguien encuentra la URL pública | Todo requiere token. Los tokens se guardan hasheados, hay límite de peticiones y el panel no se expone. |
| Se pierden los datos (fallo de la eMMC, `docker compose down -v` por error) | Backups diarios fuera del volumen, copiados fuera del servidor, y restauración probada (T32). |
