# 🎬 Review Classifier

Este proyecto implementa un sistema de clasificación de reseñas de películas utilizando técnicas de procesamiento de lenguaje natural (NLP) y aprendizaje automático. Está desarrollado como parte de una solución para Film Junky Union, una comunidad de cinéfilos que busca filtrar automáticamente reseñas negativas.
El reto técnico es alcanzar un valor **F1-score de al menos 0.85** en la detección de críticas negativas, garantizando la precisión y eficiencia del modelo.


### 📚 Metodología y Análisis

1.  [cite_start]**Datos:** Se utilizó un conjunto de datos de reseñas de películas de IMDB, ya etiquetado como positivo (1) o negativo (0)[cite: 2]. [cite_start]El análisis exploratorio (EDA) confirmó que el conjunto de datos estaba **perfectamente balanceado**, con un número casi idéntico de críticas positivas y negativas, lo cual simplificó la fase de modelado[cite: 18].
2.  [cite_start]**Preprocesamiento:** Se normalizó el corpus de texto (minúsculas, limpieza de caracteres especiales)[cite: 22]. [cite_start]Se exploraron dos técnicas clave de tokenización/lematización: **NLTK** (Natural Language Toolkit) y **spaCy**[cite: 37, 47].
3.  [cite_start]**Vectorización:** Se empleó la técnica **TF-IDF** (Frecuencia de Término - Frecuencia Inversa de Documento) para convertir el texto limpio en características numéricas aptas para los modelos de Machine Learning[cite: 34].
4.  [cite_start]**Modelado y Evaluación:** Se entrenaron y compararon cuatro modelos principales contra un modelo *Dummy* de referencia[cite: 35, 37]:
    * Regresión Logística (LR) con NLTK.
    * LR con spaCy.
    * LightGBM (LGBMClassifier) con spaCy.
  


### 🧠 Conclusiones y Aplicación Práctica

[cite_start]Tras la evaluación, los modelos LR y LGBM demostraron ser satisfactorios[cite: 51, 56].

| Modelo | Preprocesamiento | Métrica F1 (Test) | Resultado |
| Modelo 1 | Dummy Classifier | (llenar) | Modelo base |
| **Modelo 2** | NLTK | **0.88** | **CUMPLIÓ LA META** |
| Modelo 3 | spaCy | 0.88 | CUMPLIÓ LA META |
| Modelo 4 | LGBM | 0.86 | CUMPLIÓ LA META |

[cite_start]**Modelo Recomendado:** El **Modelo 2 (NLTK + LR)** fue seleccionado debido a que, a pesar de obtener el mismo resultado F1 de 0.88 que el modelo con spaCy, representó un **menor costo computacional** y una mayor sencillez[cite: 51].

[cite_start]**Aplicación Práctica:** Este sistema permite a Film Junky Union filtrar automáticamente grandes volúmenes de reseñas, mejorando la moderación de la plataforma y la experiencia del usuario, con una **precisión de clasificación del 88%**[cite: 39].


### 🛠️ Requisitos

Instala los paquetes necesarios con:

```bash
pip install -r requirements.txt

