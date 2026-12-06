# ConnectaTel Analysis – Sprint 7

Este repositorio contiene el análisis realizado durante el Sprint 7 del caso del comportamiento de los usuarios de la empresa ConnectaTel en el año 2024 según su edad y su nivel de uso (llamadas y mensajes), segmentarlos y proponer recomendaciones comerciales para mejorar la oferta de planes.

## Datasets del Proyecto: ##

plans.csv (plans): Catálogo de planes con sus precios y beneficios (incluye 2 planes)
users_latam.csv (users): Información de cada usuario (datos personales, plan, fecha de registro, churn) (incluye 4000 usuarios)
usage.csv (usage): Actividad generada por los usuarios: llamadas, mensajes, duración, longitud (incluye 40000 datos)

## Etapas del análisis: ##

- Cargar y explorar: carga de datasets y exploración de estructura y tipos de columna
- Identificación de problemas de calidad: identificar nulos, detectar sentinels, revisar fechas fuera de rango
- Limpieza básica: reemplazar sentinels, convertir fechas, imputar o marcar NA según sea apropiado
- Summary statistics: medidas clave (media, mediana, percentiles) en variables categóricas y numéricas que muestran el comportamiento típico y extremo
- Visualización y outliers Creación de histogramas y boxplots: visualización de sesgos, patrones de usuarios o datos atípicos.
- Segmentación: creación de segmentaciones basadas en la edad y uso de los usuarios
- Insight ejecutivo: conclusiones y recomendaciones comerciales basadas en los pasos anteriores

## 📂 Contenido del repositorio

- `notebooks/S7 Project-ConnectaTel.ipynb`
  → Notebook principal con limpieza, EDA, distribuciones, outliers y conclusiones.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Camila0842/sprint7-final-project/blob/main/S7%20Project-ConnectaTel.ipynb)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/S7 Project-ConnectaTel.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)

## 🧠 Objetivo del análisis

- Identificar problemas de calidad de datos
- Construir un pipeline de limpieza reproducible
- Analizar comportamientos, distribuciones y outliers
- Generar insights para el equipo de Estrategia e Integración de EverPeak
