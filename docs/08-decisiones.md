# 08 · Registro de decisiones (ADR)

Formato: contexto → decisión → consecuencias. Cuando cambies una decisión, no la borres: márcala como *sustituida* y añade la nueva.

### ADR-01 · Vectorización con Voyage AI (capa gratuita)
- **Contexto:** el servidor tiene poca RAM y una CPU lenta para ejecutar un modelo de embeddings. Se quiere coste cero.
- **Decisión:** Voyage `voyage-4-lite` a 512 dimensiones, detrás de una interfaz `EmbeddingProvider`.
- **Consecuencias:** depende de internet y de un servicio externo; el texto de las memorias sale del servidor. Con FULLTEXT como reserva, nunca queda sin búsqueda.

### ADR-02 · MariaDB 11.8 en lugar de SQLite
- **Contexto:** hace falta búsqueda por palabras clave, vectores y acceso concurrente desde dos contenedores.
- **Decisión:** MariaDB 11.8 (imagen oficial), con FULLTEXT y el tipo `VECTOR`.
- **Consecuencias:** más RAM que SQLite (hay que afinarla y limitarla), pero se reutiliza lo que ya sabes de MySQL y no se necesitan extensiones.

### ADR-03 · Python + SDK oficial de MCP
- **Contexto:** C sería muy costoso para HTTP, JSON y MCP. El SDK oficial existe en Python y TypeScript.
- **Decisión:** Python 3, en una imagen `python:3.x-slim`.
- **Consecuencias:** ecosistema maduro (Starlette, httpx, Jinja2) y todas las dependencias se instalan sin problemas en x86-64.

### ADR-04 · Tailscale Funnel para exponer el servidor
- **Contexto:** Claude web llama desde la nube de Anthropic; hace falta HTTPS público. El servidor ya usa Tailscale para el acceso SSH remoto. Abrir puertos en el router es más arriesgado y no da certificado.
- **Decisión:** Tailscale Funnel (gratis, URL fija `*.ts.net`, TLS automático), reenviando a `127.0.0.1:8000`.
- **Consecuencias:** dependes de Tailscale. Alternativa: Cloudflare Tunnel (necesita un dominio propio para tener una URL fija).

### ADR-05 · Servidor sin estado; el proyecto viaja en cada llamada
- **Contexto:** las conexiones de Claude pueden reiniciarse, y los contenedores también.
- **Decisión:** cada herramienta recibe `project`; la skill `memoria-start` fija el valor durante la conversación.
- **Consecuencias:** más robusto y fácil de probar; Claude debe acordarse de pasarlo (lo indica la skill).

### ADR-06 · Claude no puede borrar
- **Decisión:** no existe la herramienta `delete_memory`; borrar solo desde el panel.
- **Consecuencias:** un error del modelo no puede destruir la memoria.

### ADR-07 · Panel y servidor MCP en contenedores separados
- **Decisión:** dos servicios (`mcp` y `admin`) en el Compose; solo `mcp` se expone a internet.
- **Consecuencias:** algo más de RAM, pero menos superficie de ataque y fallos aislados.

### ADR-08 · Servidor casero x86 en lugar de la Raspberry Pi 1
- **Contexto:** la primera idea era la Pi 1 (ARMv6, 512 MB). Muchas dependencias de Python no tienen versión para ARMv6 y no hay margen de RAM.
- **Decisión:** usar el portátil reutilizado como servidor (x86-64, 2 GB). La Pi se queda para el proyecto pi-monitor.
- **Consecuencias:** desaparecen los problemas de compatibilidad; las imágenes oficiales de Docker funcionan directamente.

### ADR-09 · Despliegue con Docker Compose
- **Contexto:** es un proyecto de aprendizaje y Docker es el siguiente paso en el servidor. Se busca un despliegue reproducible y aislado del sistema.
- **Decisión:** Docker Compose con tres servicios (`db`, `mcp`, `admin`), límites de memoria y puertos publicados solo en `127.0.0.1`.
- **Consecuencias:** unos 100 MB más de RAM por el propio Docker, y una capa más que depurar. A cambio: el despliegue entero se describe en un fichero, el mismo entorno en el portátil y en el servidor, y limpieza total al borrarlo.

### ADR-10 · Panel accesible solo por túnel SSH
- **Contexto:** el panel permite crear tokens y borrar memorias; es la parte más sensible.
- **Decisión:** publicarlo solo en `127.0.0.1:8080` y acceder con `ssh -L`.
- **Consecuencias:** no hay que abrir puertos en el firewall, y la clave SSH protege el acceso además del login. Un poco menos cómodo que abrir una URL directamente.

### ADR-11 · Desarrollo en el portátil, producción en el servidor
- **Contexto:** el servidor es lento para iterar; romperlo mientras se desarrolla afecta a todo.
- **Decisión:** desarrollar y probar en el portátil (BD en Docker, app en local); desplegar en el servidor solo versiones que funcionan.
- **Consecuencias:** hace falta un override de Compose para desarrollo; se aprende la separación entre entornos.
