# 🎬 Review Classifier

Este proyecto implementa un sistema de clasificación de reseñas de películas utilizando técnicas de procesamiento de lenguaje natural (NLP) y aprendizaje automático. Está desarrollado como parte de una solución para Film Junky Union, una comunidad de cinéfilos que busca filtrar automáticamente reseñas negativas.

## 📚 Descripción

Se entrenaron y compararon diferentes modelos de clasificación binaria para detectar si una reseña es **positiva (1)** o **negativa (0)**. El objetivo principal es lograr un valor **F1-score ≥ 0.85**.

## 🧠 Modelos utilizados

1. **Modelo 1 - Dummy Classifier**: Modelo base que siempre predice la clase más frecuente.
2. **Modelo 2 - NLTK + TF-IDF + Logistic Regression**
3. **Modelo 3 - spaCy + TF-IDF + Logistic Regression**
4. **Modelo 4 - spaCy + TF-IDF + LGBMClassifier**
5. **Modelo 5 - BERT (muestra pequeña, CPU)**

## 🛠️ Requisitos

Instala los paquetes necesarios con:

```bash
pip install -r requirements.txt

