# 🤖 Perfiles de Uso de Inteligencia Artificial en Estudiantes Universitarios (CRISP-DM)

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=for-the-badge&logo=RStudio&logoColor=white)
![Methodology](https://img.shields.io/badge/Metodolog%C3%ADa-CRISP--DM-2ea44f?style=for-the-badge)

Este proyecto aplica la metodología **CRISP-DM** y el algoritmo de agrupamiento **K-Means** en R para identificar y caracterizar perfiles de uso de herramientas de Inteligencia Artificial (como ChatGPT y Claude) en estudiantes universitarios, analizando horas de uso semanal, propósito principal, nivel de satisfacción y rendimiento académico.

## 🎯 Objetivos del Proyecto
* **Limpieza y Preparación:** Depurar el conjunto de datos (*Student AI Tool Usage Dataset*, Kaggle), pasando de 199 a **187 registros limpios** tras eliminar inconsistencias y valores atípicos extremos (más de 70 horas semanales).
* **Transformación de Datos:** Unificar categorías bilingües, aplicar **One-Hot Encoding** a los motivos de uso y estandarizar variables mediante **Z-score**.
* **Segmentación y Evaluación:** Evaluar agrupamientos de $k = 2$ hasta $k = 6$ utilizando el **Coeficiente de Silueta**, seleccionando **$k = 4$** como la partición óptima (Silueta = **0.4457**).

## 📊 Resultados: Perfiles Identificados

| Clúster | Perfil / Motivo Principal | Estudiantes | Horas Promedio / Sem | Satisfacción (1-5) | Rendimiento Promedio |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **1** | ✍️ **Redacción** (Escribir) | 43 | 7.05 hrs | **4.14** *(más alta)* | 76.7 |
| **2** | 🔍 **Investigación** | 36 | 8.08 hrs | 3.75 | 77.3 |
| **3** | 📚 **Estudio General** (Estudiar) | **70** *(más numeroso)* | **8.37 hrs** *(más alto)* | 3.63 | **78.4** *(más alto)* |
| **4** | 💻 **Programación** (Codificación) | 38 | 7.32 hrs | 3.87 | 78.2 |

## 💡 Hallazgos Clave
* El **estudio general** concentra la mayor cantidad de estudiantes y se asocia con el mayor tiempo de uso semanal y el rendimiento académico promedio más alto.
* Quienes utilizan la IA principalmente para **redacción** reportan el nivel de satisfacción más alto (4.14/5), aun dedicándole menos horas semanales que los demás grupos.
* El uso de **K-Means** dentro de **CRISP-DM** permitió segmentar comportamientos sin etiquetas previas en cuatro perfiles claros y accionables.

## 📁 Estructura del Repositorio
```text
├── docs/
│   └── Metodologia CRISP-DM.pdf   # Reporte completo del análisis
├── scripts/
│   └── analisis_kmeans.R          # Script de limpieza, K-Means y evaluación (opcional)
└── README.md                      # Este archivo
