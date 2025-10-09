# 🎬 Review Classifier

Este proyecto implementa un sistema de clasificación de reseñas de películas utilizando técnicas de procesamiento de lenguaje natural (**NLP**) y aprendizaje automático. Está desarrollado como parte de una solución para Film Junky Union, una comunidad de cinéfilos que busca filtrar automáticamente reseñas negativas.

El reto técnico es alcanzar un valor **F1-score de al menos 0.85** en la detección de críticas negativas, garantizando la precisión y eficiencia del modelo.

---

## 📚 Metodología y Análisis

1.  **Datos:** Se utilizó un conjunto de datos de reseñas de películas de IMDB, ya etiquetado como positivo (1) o negativo (0). El análisis exploratorio (EDA) confirmó que el conjunto de datos estaba **perfectamente balanceado**, con un número casi idéntico de críticas positivas y negativas, lo cual simplificó la fase de modelado.
2.  **Preprocesamiento:** Se normalizó el corpus de texto (minúsculas, limpieza de caracteres especiales). Se exploraron dos técnicas clave de tokenización/lematización: **NLTK** (Natural Language Toolkit) y **spaCy**.
3.  **Vectorización:** Se empleó la técnica **TF-IDF** (Frecuencia de Término - Frecuencia Inversa de Documento) para convertir el texto limpio en características numéricas aptas para los modelos de Machine Learning.
4.  **Modelado y Evaluación:** Se entrenaron y compararon cuatro modelos principales contra un modelo *Dummy* de referencia:
    * Regresión Logística (LR) con NLTK.
    * LR con spaCy.
    * LightGBM (LGBMClassifier) con spaCy.

---

## 🛠️ Tecnologías y herramientas

A continuación se presenta una lista de las principales tecnologías, librerías y algoritmos empleados:

### Librerías y Lenguajes
* **Lenguajes:** Python 3, R.
* **Core Data:** Pandas, NumPy, Scikit-learn.
* **Visualización:** Matplotlib, Seaborn, Plotly.
* **NLP & Boost:** NLTK, spaCy, Streamlit (para posible *deployment*), LightGBM.

### Algoritmos y Modelos
* **Clasificación:** Regresión Logística (LR), Árbol de Decisión, Bosque Aleatorio, Boosting (CatBoost).
* **Deep Learning:** BERT (probado en una muestra reducida debido a restricciones de recursos).

---

## 🧠 Resultados, conclusiones y Aplicación Práctica

Tras la evaluación, los modelos LR y LGBM demostraron ser satisfactorios.

| Modelo | Preprocesamiento | Métrica F1 (Test) | Accuracy (Test) | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| Modelo 1 | Dummy Classifier | **0.00** | 0.50 | Modelo de referencia |
| **Modelo 2** | NLTK + TF-IDF | **0.88** | 0.88 | **RECOMENDADO** |
| Modelo 3 | spaCy + TF-IDF | 0.88 | 0.88 | CUMPLIÓ LA META |
| Modelo 4 | spaCy + LGBM | 0.86 | 0.86 | CUMPLIÓ LA META |

**Modelo Recomendado:** El **Modelo 2 (NLTK + LR)** fue seleccionado debido a que, a pesar de obtener el mismo resultado F1 de 0.88 que el modelo con spaCy, representó un **menor costo computacional** y una mayor sencillez.

**Aplicación Práctica:** Este sistema permite a Film Junky Union filtrar automáticamente grandes volúmenes de reseñas, mejorando la moderación de la plataforma y la experiencia del usuario, con una **precisión de clasificación del 88%**.

---

### Requisitos

Instala los paquetes necesarios con:

```bash
pip install -r requirements.txt
