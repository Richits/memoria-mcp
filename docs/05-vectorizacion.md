# 05 · Vectorización y búsqueda

## Qué es un embedding

Un **embedding** es una lista de números (un vector, aquí de 512) que representa el *significado* de un texto. Textos con significado parecido tienen vectores que apuntan en direcciones parecidas, aunque no compartan palabras:

- "el servidor no arranca" ≈ "el portátil no se enciende" → vectores cercanos.
- "el servidor no arranca" vs "receta de tortilla" → vectores lejanos.

La cercanía se mide con la **similitud coseno**: el coseno del ángulo entre los dos vectores. MariaDB da la *distancia* coseno (1 − similitud), así que 0 significa idénticos.

## ¿Por qué no se calcula en el servidor?

Sería **posible**: el servidor es x86-64 y hay modelos pequeños (unos 100 MB) que funcionan en CPU. Pero con un Intel Atom y 2 GB de RAM compartidos con MariaDB y Docker, cada vectorización sería lenta y el modelo ocuparía buena parte de la memoria. Por eso se delega a una API. Queda como mejora futura opcional (`LocalProvider`, ver abajo).

## Voyage AI (capa gratuita)

- Modelo: **`voyage-4-lite`**, con salida de **512 dimensiones** (`output_dimension=512`, para ahorrar espacio).
- Cada cuenta tiene **200 millones de tokens gratis** que no caducan. Una memoria típica ronda los 200 tokens, así que para uso personal es gratis en la práctica.
- **`input_type`:** usa `"document"` al guardar y `"query"` al buscar. El modelo optimiza los vectores según el papel del texto.
- Sin método de pago, los límites de peticiones por minuto son bajos, pero de sobra para una persona.
- La API key va en el `.env`.

### Qué texto se vectoriza

`"[{category}] {title}\n{content}"`. Incluir la categoría y el título ayuda a que, por ejemplo, "problemas con el arranque" encuentre memorias de tipo `problema`.

## Búsqueda híbrida

Cada método falla en cosas distintas:

| Método | Bueno en | Malo en |
|---|---|---|
| FULLTEXT (palabras clave) | Nombres exactos: `bootia32.efi`, `nftables`, `T05` | Sinónimos y frases distintas |
| Vectorial (semántico) | "no arranca" ≈ "no se enciende" | Identificadores raros y códigos |

Por eso se ejecutan **los dos** y se combinan con **Reciprocal Rank Fusion (RRF)**:

```
puntuación(memoria) = Σ  1 / (k + posición_en_cada_ranking)      con k = 60
```

- Una memoria que sale 1.ª en FULLTEXT y 3.ª en vectorial suma `1/61 + 1/63`.
- Si solo aparece en un ranking, suma solo ese término.
- Se ordena por puntuación y se devuelven las `limit` mejores.

RRF usa **posiciones**, no puntuaciones. Así no hace falta normalizar escalas que no se pueden comparar (la puntuación de `MATCH` frente a una distancia coseno).

## Plan de reserva sin coste (y sin internet)

| Situación | Comportamiento |
|---|---|
| Voyage falla al **guardar** | Se guarda con `embedding = NULL`. Una tarea periódica (backfill) rellena los NULL cuando Voyage vuelve. |
| Voyage falla al **buscar** | Se devuelven solo los resultados FULLTEXT, y la respuesta indica que la búsqueda semántica no estaba disponible. |
| Decides no usar Voyage | Pon `EMBEDDINGS_PROVIDER=none` en el `.env`: todo funciona solo con FULLTEXT. |

Para poder cambiar de proveedor, el código habla con una **interfaz** (`EmbeddingProvider` con un método `embed(textos, input_type)`), con implementaciones `VoyageProvider` y `NullProvider`. Si algún día quieres probar un modelo local, añades `LocalProvider`, por ejemplo como un contenedor más en el Compose, sin tocar el resto.
