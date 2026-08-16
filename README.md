# Movilidad urbana y productividad económica — Caso EverPeak

Análisis de datos para **EverPeak**: evaluar cómo la congestión y los tiempos de viaje se relacionan con la productividad económica (PIB per cápita) en ciudades latinoamericanas, y priorizar dónde conviene invertir en infraestructura de transporte.

El trabajo combina **TomTom Traffic Index** (movilidad) con **OECD Cities** (economía), limpia y une ambas fuentes, y resume hallazgos para 2024 (15 ciudades en 7 países).

---

## ¿De qué trata este proyecto?

EverPeak necesita evidencia para decidir en qué ciudades de América Latina invertir en movilidad. La pregunta central es:

> ¿Qué relación existe entre la movilidad urbana (congestión, retrasos, tiempos de viaje) y la productividad económica (PIB per cápita)?

El análisis no asume una relación lineal. Ciudades como **Lima, Bogotá y Buenos Aires** se acercan a la hipótesis de alta congestión con menor PIB per cápita; **Ciudad de México y São Paulo** combinan alto PIB y alta congestión; casos como **Montevideo y Fortaleza** rompen el patrón. La conclusión es que el fenómeno es **multifactorial** (población, densidad, estructura económica) y que hay ciudades prioritarias para profundizar la inversión en transporte.

---

## ¿Qué contiene este repositorio?

| Archivo | Descripción |
| --- | --- |
| [`S5 ladb_mobility_economy_project_student.ipynb`](S5%20ladb_mobility_economy_project_student.ipynb) | Notebook principal: carga, limpieza, unión, visualizaciones, reflexiones y resumen ejecutivo. |
| `ladb_mobility_economy_2024_clean.csv` | Dataset final (se genera al ejecutar el Paso 7 del notebook). |

El notebook incluye tres visualizaciones clave:

- **Boxplot** de `jams_delay` (congestión y valores atípicos; p. ej. Ciudad de México).
- **Histograma** del PIB per cápita (`city_gdp_capita`).
- **Gráfico de barras** que compara congestión y PIB per cápita por ciudad.

Librerías: `pandas`, `numpy`, `seaborn`, `matplotlib`.

Fuentes de datos (cargadas dentro del notebook):

- `/datasets/tomtom_traffic.csv` — indicadores de tráfico TomTom.
- `/datasets/oecd_city_economy.csv` — indicadores económicos OECD Cities.

---

## Cómo abrir el notebook en Colab

1. Entra a [Google Colab](https://colab.research.google.com/).
2. Menú **Archivo → Subir notebook**.
3. Selecciona `S5 ladb_mobility_economy_project_student.ipynb`.
4. Ejecuta las celdas en orden (**Entorno de ejecución → Ejecutar todo**).

Cuando el notebook esté en GitHub, también puedes abrirlo con este enlace (reemplaza `USUARIO` y `REPO`):

```text
https://colab.research.google.com/github/USUARIO/REPO/blob/main/S5%20ladb_mobility_economy_project_student.ipynb
```

Badge para el README del repositorio (ajusta la URL):

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

---

## Cómo reproducir el análisis

El notebook **ya incluye la carga del dataset**. No hace falta un script aparte: abre un solo archivo y ejecuta de arriba hacia abajo.

### Orden de trabajo

1. Abre `S5 ladb_mobility_economy_project_student.ipynb` (Colab, Jupyter o la plataforma del bootcamp).
2. Ejecuta las celdas **en orden**, de la Introducción al Resumen ejecutivo.
3. Al final del Paso 7 se exporta `ladb_mobility_economy_2024_clean.csv`.

### Qué hace cada paso

| Paso | Qué ocurre |
| --- | --- |
| 1 | Importa librerías y carga `traffic` y `eco` desde `/datasets/`. |
| 2 | Explora tipos, nulos y formatos; estandariza nombres de columnas. |
| 3 | Extrae el año y filtra **2024**. |
| 4 | Calcula promedios de tráfico por ciudad (`traffic_city_year_2024`). |
| 5 | Une tráfico y economía con un **INNER JOIN** por ciudad y año (`merged`). |
| 6 | Grafica boxplot, histograma y barras; documenta hallazgos. |
| 7 | Exporta el CSV limpio y cierra con el resumen ejecutivo. |

### Datos y rutas

En la plataforma del curso (TripleTen / entorno con carpeta `/datasets/`), las rutas del notebook funcionan tal cual:

```python
traffic = pd.read_csv('/datasets/tomtom_traffic.csv')
eco = pd.read_csv('/datasets/oecd_city_economy.csv')
```

Si corres el notebook **en Colab o en local**, sube ambos CSV al entorno y, si hace falta, cambia esas rutas (por ejemplo a archivos en el mismo directorio o a rutas de Google Drive). El resto del flujo no cambia.

### Requisitos

- Python 3
- `pandas`, `numpy`, `seaborn`, `matplotlib`

En Colab estas librerías ya vienen instaladas. En local:

```bash
pip install pandas numpy seaborn matplotlib
```
