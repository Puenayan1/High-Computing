# Taller de Configuración y Pruebas - Clúster Hadoop HDFS & Spark

**Autor:** Jesús Alberto Puenayan Quiceno
**Institución:** Pontificia Universidad Javeriana
**Materia:** Computación de Alto Desempeño

Este repositorio contiene la documentación y las pruebas de funcionamiento de un clúster distribuido utilizando el Sistema de Ficheros Distribuido Hadoop (HDFS) y Spark para hacer pruebas de un modelo de MachineLearning sobre la calidad del agua, se limpian, y se usan dos modelos, uno basado en redes y otro basado en RandomForest.

# Predicción del Índice de Calidad del Agua (WQI)  
### Big Data • PySpark • Deep Learning • Random Forest

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](ca://s?q=Python_version_requirements)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-PySpark-orange)](ca://s?q=Aprender_PySpark)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-ff6f00)](ca://s?q=TensorFlow_explicacion)
[![Scikit‑Learn](https://img.shields.io/badge/Scikit--Learn-Random%20Forest-f7931e)](ca://s?q=Scikit_Learn_que_es)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-Geospatial-green)](ca://s?q=GeoPandas_explicacion)

Este repositorio contiene un taller integral de Ingeniería de Datos y Ciencia de Datos aplicado al análisis y predicción del **Índice de Calidad del Agua (WQI)**.  
Incluye ingesta distribuida, análisis geoespacial y modelamiento predictivo con **Deep Learning** y **Random Forest**.

---

## Tabla de Contenidos
- [Descripción General](#-descripción-general)
- [Arquitectura del Proyecto](#-arquitectura-del-proyecto)
- [Pipeline de Datos](#-pipeline-de-datos)
- [Modelos Predictivos](#-modelos-predictivos)
- [Resultados](#-resultados)
- [Instalación Local](#-instalación-local)
- [Conexión Remota vía SSH + Jupyter](#-conexión-remota-vía-ssh--jupyter)
- [Referencias](#-referencias)

---

## Descripción General

Este proyecto implementa un flujo completo de **Big Data + IA** para predecir el **Water Quality Index (WQI)** a partir de parámetros fisicoquímicos del agua.  
Incluye:

- Procesamiento distribuido con PySpark  
- Análisis geoespacial con GeoPandas  
- Modelos de Deep Learning (Keras)  
- Modelos de Machine Learning (Random Forest)  
- Visualizaciones avanzadas y comparativas  

---

## Arquitectura del Proyecto

El sistema se divide en tres módulos principales:

📁 data_ingestion/
📁 geospatial_analysis/
📁 modeling/


Cada módulo es completamente reproducible y modular.

---

## 🔄 Pipeline de Datos

### 1. **Ingesta y Preprocesamiento Distribuido (Big Data)**  
Tecnologías: `PySpark`, `Pandas`, `NumPy`

- Manipulación distribuida del dataset original  
- Estandarización de esquemas (*Title Case*, trimming)  
- Imputación de valores nulos  
- Selección de variables predictoras:  
  `qrPH`, `qrDO`, `qrCOND`, `qrBOD`, `qrNN`, `qrFecal`  
- Variable objetivo: `WQI`

---

### 2. **Análisis Geoespacial y Visualización**

Tecnologías: `GeoPandas`, `Matplotlib`

- Conversión de tablas a dataframes geográficos  
- Mapas de coropletas optimizados  
- Uso de `.representative_point()` para etiquetas  
- Ajuste dinámico con `adjust_text()`  

---

### 3. **Modelamiento Predictivo con IA**

Tecnologías: `TensorFlow`, `Keras`, `Scikit-Learn`

#### 🔹 Red Neuronal Profunda (Keras Sequential)
- 3 capas densas ocultas  
- 350 neuronas por capa  
- Activación `ReLU`  
- Optimización con `Adam (lr=0.001)`  
- Pérdida: `MSE`  
- 248,501 parámetros entrenables  

#### 🔹 Random Forest Regressor
- 500 árboles  
- Ejecución paralela (`n_jobs=-1`)  
- Alta estabilidad y baja varianza  

---

## 📈 Resultados

### 🔸 Deep Learning
- Ajuste casi lineal en primeras 150 épocas  
- Oscilaciones leves en épocas 170–200  
- Excelente capacidad de aproximación universal  

### 🔸 Random Forest
- Dispersión controlada  
- Baja varianza  
- Ideal para evitar *overfitting*  

---

## 🛠️ Instalación Local

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/NOMBRE_DEL_REPOSITORIO.git
cd NOMBRE_DEL_REPOSITORIO

2. Crear entorno virtual
bash

# Linux/MacOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate

3. Instalar dependencias
bash

pip install --upgrade pip
pip install tensorflow keras scikit-learn pandas numpy matplotlib geopandas notebook pyspark

Conexión Remota vía SSH + Jupyter
1. Ejecutar Jupyter en el servidor
bash

ssh usuario@ip_del_servidor
jupyter notebook --no-browser --port=8888

Toma nota del token generado.
2. Crear túnel SSH desde tu PC
bash

ssh -N -f -L localhost:8888:localhost:8888 usuario@ip_del_servidor

Si el puerto está ocupado, usa otro:
bash

ssh -N -f -L localhost:9999:localhost:8888 usuario@ip_del_servidor

3. Abrir en el navegador
Código

http://localhost:8888/?token=EL_TOKEN_QUE_COPIASTE

## Referencias

    Apache Spark

    Pandas

    NumPy

    TensorFlow

    Keras

    Scikit-Learn

    Matplotlib

    GeoPandas