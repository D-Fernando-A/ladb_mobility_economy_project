# 🚦 LADB Mobility & Economy Analysis (2024)

## 📌 1. ¿De qué trata este proyecto?

Este proyecto analiza la posible relación entre la **movilidad urbana y la productividad económica** en 15 ciudades de Latinoamérica durante el año 2024.

El objetivo principal es explorar si las ciudades con mayores niveles de congestión vehicular y tiempos de desplazamiento más altos presentan también diferencias en su PIB per cápita.

Para desarrollar el análisis se utilizaron dos fuentes de información:

- **TomTom Traffic Index:** datos de movilidad urbana, incluyendo índice de tráfico, retrasos por embotellamientos, longitud de los atascos y tiempos de viaje.
- **OECD City Economy:** indicadores económicos de las ciudades, principalmente PIB per cápita, desempleo, población y contaminación PM2.5.

El proyecto fue desarrollado como parte de mi formación en el bootcamp de análisis de datos, utilizando Python y herramientas de análisis y visualización.

## 📂 2. ¿Qué contiene este repositorio?

El repositorio contiene los siguientes archivos:

- `S5_ladb_mobility_economy_project_student.ipynb`: notebook principal donde se desarrolla todo el proceso de análisis, desde la exploración y limpieza de datos hasta la visualización y obtención de conclusiones.
- `ladb_mobility_economy_2024_clean.csv`: dataset final limpio, resultado de combinar los indicadores de movilidad y economía correspondientes a 2024.

### Principales etapas del análisis

1. **Exploración de datos:** carga de los datasets, revisión de su estructura, columnas y tipos de datos.
2. **Limpieza y preparación:** estandarización de nombres de columnas, conversión de fechas y corrección de formatos numéricos.
3. **Filtrado:** selección de los registros correspondientes al año 2024.
4. **Análisis de movilidad:** cálculo de promedios anuales de tráfico por ciudad.
5. **Integración de datos:** combinación de los indicadores de tráfico y economía mediante una unión INNER, utilizando ciudad y año como claves.
6. **Visualización:** creación de gráficos para identificar distribuciones, valores atípicos y posibles relaciones entre las variables.
7. **Exportación:** generación de un archivo CSV con los datos finales limpios.

### Visualizaciones realizadas

- **Boxplot:** distribución de los retrasos por embotellamientos (`jams_delay`).
- **Histograma:** distribución del PIB per cápita (`city_gdp_capita`).
- **Gráfico de barras:** comparación del retraso por embotellamientos y el PIB per cápita por ciudad.

## 💻 3. ¿Cómo abrir el notebook en Google Colab?

Puedes ejecutar el proyecto directamente desde Google Colab sin necesidad de instalar Python en tu computador.

Sigue estos pasos:

1. Descarga o clona este repositorio desde GitHub.
2. Ingresa a [Google Colab](https://colab.research.google.com/).
3. Selecciona la opción **Archivo → Abrir notebook → GitHub**.
4. Pega la URL de este repositorio.
5. Selecciona el archivo `S5_ladb_mobility_economy_project_student.ipynb`.
6. Una vez abierto, puedes ejecutar las celdas en orden utilizando el botón **Ejecutar todo**.

## ⚙️ 4. ¿Cómo reproducir el análisis?

Para reproducir el proyecto necesitas Python y las siguientes librerías:

- pandas
- numpy
- seaborn
- matplotlib

Puedes instalarlas utilizando:

```bash
pip install pandas numpy seaborn matplotlib
```

### Archivos necesarios

El análisis utiliza dos archivos CSV originales:

- `tomtom_traffic.csv`
- `oecd_city_economy.csv`

Estos archivos deben estar disponibles antes de ejecutar las primeras celdas del notebook.

**Importante:** el notebook utiliza inicialmente las siguientes rutas para cargar los datos:

```python
traffic = pd.read_csv('/datasets/tomtom_traffic.csv')
eco = pd.read_csv('/datasets/oecd_city_economy.csv')
```

Si ejecutas el proyecto en otro entorno, asegúrate de ajustar las rutas de acuerdo con la ubicación de los archivos CSV.

### Orden de ejecución

1. Abrir el notebook principal en Google Colab o Jupyter Notebook.
2. Importar las librerías necesarias y cargar los dos datasets originales.
3. Ejecutar las etapas de exploración, limpieza y preparación.
4. Continuar con el filtrado del año 2024 y el cálculo de promedios por ciudad.
5. Ejecutar la integración de los datos económicos y de movilidad.
6. Generar las visualizaciones y revisar los resultados.
7. Ejecutar la última sección para exportar el dataset final:

```python
merged.to_csv("ladb_mobility_economy_2024_clean.csv", index=False)
```

## 📊 Principales hallazgos

El análisis permitió identificar algunos resultados interesantes:

- **Bogotá, Ciudad de México y Lima** presentan los índices de congestión más altos de la muestra.
- Ciudad de México registra el mayor retraso promedio por embotellamientos, con aproximadamente 2.833 minutos.
- No se encontró una relación clara entre un mayor PIB per cápita y una menor congestión vehicular.
- Montevideo presenta el PIB per cápita más alto de la muestra y uno de los menores niveles de retraso.
- Bogotá destaca como un caso particular al combinar una congestión elevada con un PIB per cápita relativamente bajo.

## 🛠️ Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## 🎯 Objetivo de aprendizaje

Este proyecto me permitió poner en práctica habilidades fundamentales del análisis de datos: exploración, limpieza, transformación, integración, visualización e interpretación de datos para responder preguntas de negocio a partir de información real.

---

**Autor:** Proyecto académico desarrollado como parte de un bootcamp de análisis de datos.
