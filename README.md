# 🧩 Solucionador de CAPTCHAs con Machine Learning

> Un enfoque de aprendizaje automático supervisado para resolver CAPTCHAs numéricos mediante segmentación de imágenes y clasificación de dígitos.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Completado-green)

## 📖 Descripción

Este proyecto tiene como objetivo resolver CAPTCHAs visuales compuestos por **6 dígitos numéricos**. En lugar de intentar predecir la secuencia completa de una sola vez (lo cual requeriría redes neuronales profundas complejas), la estrategia utilizada divide el problema en dos partes:

1.  **Segmentación:** Dividir la imagen original en 6 sub-imágenes, una por cada dígito.
2.  **Clasificación:** Entrenar un modelo para reconocer dígitos individuales (0-9).

El modelo final reconstruye la secuencia prediciendo cada dígito por separado y concatenando los resultados.

## 🛠️ Metodología y Preprocesamiento

El flujo de trabajo implementado en el notebook `SolucionadorDeCaptcha.ipynb` es el siguiente:

1.  **Carga de Datos:** Se cargan imágenes en escala de grises (formato PNG) y sus etiquetas correspondientes desde archivos CSV.
2.  **Slicing (Segmentación):**
    * Las imágenes originales tienen un tamaño de **80x200 píxeles**.
    * Se asume que los dígitos están equiespaciados.
    * Se divide cada imagen en 6 partes iguales de **80x33 píxeles**.
3.  **Aplanado y Normalización:**
    * Las matrices de píxeles se aplanan a vectores 1D.
    * Se normalizan los valores de píxeles (0-255) a un rango de (0-1).
4.  **Modelado:** Se probaron y optimizaron varios algoritmos de clasificación.

## 🤖 Modelos Evaluados

Se experimentó con los siguientes clasificadores para la detección de dígitos individuales:

* **K-Nearest Neighbors (KNN):**
    * Utilizado como línea base (*baseline*).
    * *Configuración:* k=5, weights='distance'.
    * *Accuracy:* ~94.4%

* **Support Vector Machine (SVM):**
    * Probado con kernel RBF y optimización de hiperparámetros.
    * *Accuracy:* ~85.5%

* **Random Forest (El Ganador 🏆):**
    * Se realizó un ajuste fino mediante `RandomizedSearchCV` y `GridSearchCV`.
    * *Mejores parámetros:* 200 estimadores, criterio 'gini', sin profundidad máxima limitada.
    * *Accuracy en Validación:* **~96.15%**

## 📂 Estructura del Proyecto

```text
├── SolucionadorDeCaptcha.ipynb  # Notebook principal con todo el código
├── train/                       # Carpeta con imágenes de entrenamiento
├── test/                        # Carpeta con imágenes de prueba
├── validation/                  # Carpeta con imágenes de validación
├── train.csv                    # Etiquetas de entrenamiento
├── validation.csv               # Etiquetas de validación
├── submission_rf.csv            # Resultados finales generados
└── README.md                    # Documentación
