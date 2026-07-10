# 📊 ConnectaTel Customer Usage Analysis

**Tecnologías:** Python · Pandas · NumPy · Matplotlib · Seaborn

**Habilidades demostradas:** Data Cleaning · Data Wrangling · EDA · Feature Engineering · Data Visualization · Business Insights



## 📌 Objetivo del proyecto

Este proyecto tiene como objetivo realizar un **Análisis Exploratorio de Datos (Exploratory Data Analysis, EDA)** sobre la información de clientes y su historial de uso de los servicios de ConnectaTel.

Durante el análisis se identifican problemas de calidad en los datos, se aplican técnicas de limpieza y transformación, se construyen nuevas variables para segmentar a los clientes y se generan visualizaciones que permiten identificar patrones de comportamiento. Finalmente, se presentan recomendaciones de negocio dirigidas a la empresa para optimizar su oferta de planes.

---

## 📁 Datasets utilizados

El proyecto utiliza dos conjuntos de datos:

### `users.csv`

Contiene información demográfica y administrativa de los clientes, incluyendo:

- `user_id`
- `first_name`
- `last_name`
- `age`
- `city`
- `reg_date`
- `plan`
- `churn_date`

---

### `usage.csv`

Contiene el historial de uso de los servicios por usuario.

Variables principales:

- `user_id`
- `type` (call / text)
- `duration`
- `length`
- `date`

---

## 🔍 Etapas del análisis

El proyecto se desarrolló siguiendo las etapas de un proceso de análisis exploratorio de datos:

### 1. Inspección inicial
- Revisión de estructura del dataset.
- Identificación de tipos de datos.
- Exploración de variables categóricas y numéricas.

### 2. Limpieza de datos
- Corrección de valores sentinels.
- Conversión de fechas.
- Tratamiento de valores nulos.
- Identificación de valores atípicos (outliers).
- Validación de calidad de los datos.

### 3. Ingeniería de variables
Se generaron nuevas variables como:

- Cantidad total de mensajes.
- Cantidad total de llamadas.
- Total de minutos de llamadas.
- Grupo de uso del cliente.
- Grupo de edad.

### 4. Integración de información
Se combinaron los datasets de usuarios y uso para construir un perfil consolidado de cada cliente.

### 5. Análisis exploratorio
Se realizaron:

- Estadísticos descriptivos.
- Histogramas.
- Boxplots.
- Distribuciones por plan.
- Segmentación de clientes.

### 6. Insights de negocio
Se elaboró un análisis ejecutivo con:

- Principales hallazgos.
- Segmentos de clientes.
- Identificación de oportunidades.
- Recomendaciones para ConnectaTel.

---

## 🛠 Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## ▶️ Cómo ejecutar el proyecto

### Opción 1: Google Colab

1. Descarga este repositorio o clónalo.
2. Abre Google Colab.
3. Selecciona **Archivo → Subir notebook**.
4. Carga el archivo `.ipynb`.
5. Sube los archivos `users.csv` y `usage.csv` cuando el notebook los solicite.
6. Ejecuta las celdas en orden.

---

### Opción 2: Jupyter Notebook

1. Clona el repositorio:

```bash
git clone https://github.com/TU-USUARIO/connectatel-eda.git
```

2. Entra al directorio:

```bash
cd connectatel-eda
```

3. Instala las dependencias:

```bash
pip install pandas numpy matplotlib seaborn
```

4. Abre el notebook:

```bash
jupyter notebook
```

5. Ejecuta todas las celdas.

---

## 🔄 Guía de reproducción

Para reproducir completamente el análisis:

1. Coloca los archivos `users.csv` y `usage.csv` en el mismo directorio del notebook.
2. Ejecuta las celdas en el orden establecido.
3. Revisa las visualizaciones generadas.
4. Consulta la sección **Insight Ejecutivo para Stakeholders** al final del notebook para conocer las conclusiones y recomendaciones de negocio.

---

## 📈 Resultados principales

- Se identificaron y corrigieron problemas de calidad de datos.
- Se segmentó a los clientes por edad y nivel de uso.
- Se detectó que el segmento de **Uso medio** representa la mayor parte de la base de clientes.
- Los usuarios de **Alto uso** constituyen el segmento de mayor valor para la empresa.
- Se propusieron estrategias para fortalecer el plan Premium, incentivar la migración desde el plan Básico y evaluar, en el futuro, un plan intermedio basado en evidencia.

---

## 👤 Autor

**Biól. Isaías Hernández Velasco**

- isa.hzv@hotmail.com
- LinkedIn: https://www.linkedin.com/in/isaias-hz-velasco/?skipRedirect=true

Proyecto desarrollado como parte de un ejercicio de **Análisis Exploratorio de Datos (EDA)** utilizando Python.
