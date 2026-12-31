# media_sources_presentable.csv: diccionario de columnas

28.384 filas · 11 columnas · una fila por medio (fuente de noticias). El archivo parece ser el directorio de medios de Media Cloud.

| Columna | Qué es | Nulos |
|---|---|---|
| media_id | Identificador único del medio (antes "Columna 1") | 0 |
| name | Dominio del medio (por ejemplo, abbynews.com). Se repite en 215 filas | 0 |
| label | Nombre legible del medio | 0 |
| homepage | URL de la página principal | 0 |
| media_type | Tipo de medio según Media Cloud: Prensa (origen impreso), Nativo digital, Video broadcast, Audio broadcast u Otro | 5.812 |
| primary_language | Idioma principal (código de 2 letras: en, es, pt...) | 3.395 |
| pub_country | País de publicación (código de 3 letras: USA, ARG, BRA...) | 5.624 |
| pub_state | Estado o provincia (formato PAÍS-código, por ejemplo US-CA o AR-B) | 10.653 |
| stories_per_week | Notas publicadas por semana (estimación) | 11.477 |
| url_search_string | Patrón de URL, usado cuando un dominio agrupa varios medios (por ejemplo, bizjournals.com/milwaukee/*) | 28.182 |
| notes | Observaciones sueltas (por ejemplo, la universidad de un diario estudiantil) | 27.859 |

## Qué se cambió respecto del Excel
1. Convertido a CSV (UTF-8).
2. `Columna 1` renombrada a `media_id`.
3. Columnas reordenadas: identificación, clasificación, geografía, actividad y extras.
4. Filas ordenadas por `media_id`.
5. Corregidos 129 textos con caracteres mal codificados (por ejemplo, "‚Äì" en lugar de "–"): 94 en `notes` y 35 en `label`.
6. `label` pasada a texto: Excel había convertido 9 etiquetas a número o fecha (por ejemplo, 9310, 225 y 2261).

7. **Presentación (códigos a nombres):**
   - `pub_country`: códigos de 3 letras pasados a nombre en español (ARG = Argentina, USA = Estados Unidos).
   - `primary_language`: códigos pasados a nombre (es = Español, pt = Portugués).
   - `pub_state`: códigos pasados a nombre de estado o provincia (AR-B = Buenos Aires, US-CA = California). Los nombres de fuera de Argentina salen de una base internacional y pueden estar en inglés.
   - `media_type`: print_native = Prensa (origen impreso), digital_native = Nativo digital, video_broadcast = Video broadcast, audio_broadcast = Audio broadcast, other = Otro. Según la documentación de Media Cloud: *print_native* es un medio originalmente impreso que migró a internet; *digital_native* nació en internet; *video_broadcast* publica sobre todo contenido en video, para radio o YouTube (no es solo TV); *audio_broadcast* publica sobre todo audio, para radio o podcast.

## Qué NO se tocó (decisiones para tu limpieza)
- **Nulos:** quedan tal cual. No se imputó ni se borró nada.
- **Duplicados:** no se eliminó ninguna fila. `name` se repite en 215 filas, pero muchas son legítimas: un mismo dominio puede agrupar varios medios (por ejemplo, advocatenews.net/malden y advocatenews.net/saugus). `homepage` tiene 2 repetidos (aajtak.in y portalclubenews.com): revisalos.
- **Valores sin traducir:** quedaron como código 1 país (`EUE`, 1 fila), 5 idiomas con código poco común (`mgx`, `box`, `val`, `vro`, `bun`; 8 filas en total) y 517 filas con estados de códigos viejos o raros (93 códigos distintos). Decidí no adivinarlos.
- **Mayúsculas y minúsculas:** al traducir, `usa` (1 fila) se unificó con `USA`; `XKX` (37 filas) pasó a Kosovo; `PT`, `EN` y `ES` (53 filas) con `pt`, `en` y `es`; y `iw` (4 filas, código antiguo de hebreo) pasó a Hebreo.
- **Outliers:** `stories_per_week` va de 0 a 57.101; no se tocó.

## Para revisar a mano
- `media_id` 41350 (26sep.net): su `label` quedó como "2026-09-26". Excel lo había convertido en fecha, así que probablemente el nombre original era otro. Hay que verificarlo en la fuente.
