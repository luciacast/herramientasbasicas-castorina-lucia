# Medios de Argentina frente a Latinoamérica

**Autora:** Lucia Castorina · **Curso:** Herramientas básicas para el Análisis de Datos · **Cohorte:** 186376

## Objetivo
Analizar cómo se compone el ecosistema de medios argentino frente al de otros países de Latinoamérica, y qué provincias argentinas concentran más medios y en cuáles pesan más los nativos digitales.

## Dataset
Directorio de fuentes de [Media Cloud](https://zenodo.org/records/18189311) (licencia CC0): 28.384 medios y 11 columnas. El archivo está en `data/raw/`, convertido a CSV.

## Herramientas
Python (pandas, matplotlib, seaborn), Google Colab, Power BI y GitHub.

## Pasos realizados
1. Auditoría con pandas: tipos de dato, nulos, duplicados y outliers.
2. Limpieza: se eliminaron las filas sin país y los duplicados; los nulos de tipo de medio y provincia se rotularon "Sin dato". Quedaron 22.756 filas.
3. Recorte a 11 países latinoamericanos (4.454 medios).
4. Cinco gráficos con matplotlib y seaborn, cada uno con su interpretación.
5. Dashboard en Power BI con 3 KPIs, 4 gráficos y filtros.

## Dashboard
![Dashboard de Power BI](dashboard/dashboard.jpg)

## Resultados principales
- Argentina tiene 1.853 medios, más que Brasil (1.418).
- El 62 % de los medios argentinos son nativos digitales, contra 36 % en el resto de Latinoamérica.
- La provincia de Buenos Aires concentra 433 medios, el mayor número del país.
- Los nativos digitales pesan de 38 % en la Ciudad de Buenos Aires a 82 % en Catamarca.
- Infobae es el medio argentino que más publica: 2.713 notas por semana.

## Estructura del repositorio
- [`data/raw/`](data/raw): [media_sources_presentable.csv](data/raw/media_sources_presentable.csv)
- [`data/processed/`](data/processed): [media_sources_clean.csv](data/processed/media_sources_clean.csv) y `media_latam.csv`
- [`notebooks/`](notebooks): [Notebook de análisis](notebooks/eda_medios_argentina_latam.ipynb)
- [`dashboard/`](dashboard): [media_dashboard.pbix](dashboard/media_dashboard.pbix) y [dashboard.jpg](dashboard/dashboard.jpg)

## Fuentes
- Media Cloud, directorio de medios: https://zenodo.org/records/18189311
- Roberts, H. et al. (2021). *Media Cloud: Massive Open Source Collection of Global News on the Open Web.* ICWSM: https://ojs.aaai.org/index.php/ICWSM/article/view/18127
- Guía de fuentes de Media Cloud: https://www.mediacloud.org/documentation/source-guide
