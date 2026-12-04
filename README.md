# Proyecto-Final-Deep-Learning
# ¿De qué videojuego es esta captura?
# Humberto Santiago García Torres

Proyecto de Deep Learning enfocado en la clasificación de imágenes de videojuegos mediante redes neuronales. El objetivo principal es identificar a cuál de 10 videojuegos pertenece una captura de pantalla, comparando diferentes arquitecturas y evaluando su capacidad de generalización.

El proyecto compara tres enfoques: **Multilayer Perceptron (MLP), una ResNet pequeña y ResNet50 mediante Transfer Learning**. Además de comparar su precisión, se analiza el comportamiento del entrenamiento, el sobreajuste, los errores de clasificación y el costo computacional.

## Descripción del Proyecto

Este proyecto aborda un problema de clasificación multiclase utilizando imágenes RGB de gameplay con una resolución de 256 × 144 píxeles.

Se trabaja con un conjunto de datos de 10 videojuegos, con aproximadamente 10,000 capturas originales y 10 categorías:

- Among Us
- Apex Legends
- Fortnite
- Forza Horizon
- Free Fire
- Genshin Impact
- God of War
- Minecraft
- Roblox
- Terraria

El propósito es comparar cómo diferentes arquitecturas aprenden características visuales y determinar cuál ofrece un mejor equilibrio entre rendimiento, capacidad de generalización y costo computacional.

## Metodología y Flujo de Trabajo

El proyecto está organizado en diferentes etapas para mantener un proceso de entrenamiento y evaluación controlado:

* **Bloque 0 - Exploración y configuración:** configuración del entorno, semillas aleatorias y librerías necesarias para el desarrollo del proyecto.

* **Bloque 1 - Preparación de datos:** carga del dataset, limpieza de imágenes y recuperación de la partición utilizada en los avances anteriores. Se utiliza una separación por grupos para evitar que imágenes duplicadas o muy similares aparezcan en diferentes conjuntos.

* **Bloque 2 - Definición de arquitecturas:** implementación de tres modelos: MLP como baseline, una ResNet pequeña construida desde cero y ResNet50 preentrenada con ImageNet.

* **Bloque 3 - Análisis de arquitecturas:** revisión de parámetros totales y entrenables de cada modelo. También se recuperan los pesos previamente entrenados para mantener la continuidad con los avances anteriores.

* **Bloque 4 - Experimentación:** análisis de curvas de aprendizaje y comparación del efecto de diferentes tamaños de batch y learning rates. Se identifican posibles problemas de sobreajuste o falta de convergencia.

* **Bloque 5 - Fine-Tuning (opcional):** se incluye una implementación para descongelar parcialmente las últimas capas de ResNet50 y adaptar sus características al dataset. En la evaluación presentada, este experimento permanece desactivado.

* **Bloque 6 - Evaluación final:** evaluación de los modelos sobre un conjunto de test independiente, utilizando sus mejores configuraciones seleccionadas mediante validación.

* **Bloque 7 - Análisis por clase:** generación de matrices de confusión y métricas individuales para identificar qué videojuegos presentan mayor dificultad de clasificación.

* **Bloque 8 - Análisis de probabilidades:** comparación de la confianza de las predicciones correctas e incorrectas para estudiar el comportamiento de los modelos.

* **Bloque 9 - Rendimiento computacional:** medición de tiempos de entrenamiento e inferencia para comparar el costo de cada arquitectura.

* **Bloque 10 - Interpretabilidad:** pruebas de oclusión y Grad-CAM para explorar qué regiones de las imágenes influyen en las predicciones y si los modelos utilizan información de la escena o de elementos de la interfaz.

## Arquitecturas Utilizadas

Se implementaron tres modelos con características diferentes:

**1. MLP (Baseline)**

Red neuronal de tipo perceptrón multicapa. Recibe las imágenes después de reducir su resolución y convertirlas en un vector de características. Utiliza capas densas, activación ReLU, Dropout y regularización L2.

**2. ResNet pequeña**

Red convolucional construida desde cero mediante bloques residuales y conexiones de tipo Skip Connection. Utiliza Batch Normalization para facilitar el entrenamiento y aprender características espaciales de las imágenes.

**3. ResNet50 (Transfer Learning)**

Arquitectura preentrenada con ImageNet. Se mantiene congelado el backbone y únicamente se entrena la cabeza clasificadora, reutilizando características visuales aprendidas previamente.

## Experimentación y Evaluación

Se realizaron diferentes experimentos para estudiar el comportamiento de los modelos y seleccionar las mejores configuraciones mediante los resultados de validación.

Se analizaron principalmente:

- Tamaños de batch de 32, 64, 128 y 256, según el experimento.
- Diferentes valores de learning rate.
- Regularización y aumento de datos.
- Curvas de pérdida y accuracy durante el entrenamiento.
- Diferencias entre resultados de entrenamiento y validación.

La evaluación final utiliza un conjunto de test independiente y considera distintas métricas:

- **Accuracy:** porcentaje total de imágenes clasificadas correctamente.
- **Balanced Accuracy:** promedio del recall de cada clase, dando el mismo peso a todos los videojuegos.
- **Macro-F1:** promedio del F1-score de las diez clases.
- **MCC (Matthews Correlation Coefficient):** mide la correlación entre las predicciones y las etiquetas reales.
- **Log Loss:** evalúa la calidad de las probabilidades asignadas por el modelo.

También se utilizan matrices de confusión, intervalos de confianza mediante Bootstrap y la prueba de McNemar para analizar las diferencias entre modelos.

## Resultados Principales

Los resultados obtenidos en el conjunto de test fueron los siguientes:

| Modelo | Accuracy | Macro-F1 |
|---|---:|---:|
| MLP | 95.39 % | 0.9534 |
| ResNet pequeña | 97.40 % | 0.9696 |
| ResNet50 | 97.62 % | 0.9725 |

ResNet50 obtuvo el mejor resultado general, seguida muy de cerca por la ResNet pequeña. Sin embargo, la prueba de McNemar no encontró una diferencia estadísticamente significativa entre ambas arquitecturas.

Los resultados muestran que las redes convolucionales consiguieron un mejor desempeño que el modelo MLP en esta tarea de clasificación.

## Tecnologías y Librerías Utilizadas

- **Python 3.x**
- **TensorFlow / Keras:** implementación y entrenamiento de redes neuronales.
- **NumPy:** operaciones numéricas y procesamiento de arreglos.
- **Pandas:** organización y análisis de datos.
- **Matplotlib:** visualización de resultados y curvas de aprendizaje.
- **Pillow (PIL):** procesamiento de imágenes.
- **Scikit-learn:** métricas de evaluación, matrices de confusión y análisis estadístico.
- **SciPy:** pruebas estadísticas.
- **Hugging Face Datasets:** obtención del conjunto de imágenes.

## Estructura del Repositorio

- `Evaluacion_Final_Test.ipynb`: notebook principal con la evaluación final, experimentos y análisis de resultados.
- `Presentacion_Final.pptx`: presentación del proyecto.
- `README.md`: documentación general e instrucciones del proyecto.

## Cómo ejecutar el proyecto

1. Descargar o clonar este repositorio.
2. Abrir la notebook en Google Colab.
3. Seleccionar un entorno de ejecución con GPU, si está disponible.
4. Ejecutar las celdas en orden.
5. La notebook instalará las dependencias necesarias y permitirá recuperar los archivos de apoyo o reconstruir los elementos faltantes.

**Nota:** el entrenamiento puede tardar dependiendo del hardware disponible. Se recomienda utilizar GPU para reducir los tiempos de ejecución.

## Limitaciones y Trabajo Futuro

Aunque los resultados obtenidos fueron favorables, existen algunas limitaciones:

- El proyecto trabaja únicamente con diez videojuegos.
- Algunas imágenes contienen menús, HUD, chats y efectos visuales que pueden influir en las predicciones.
- Se pueden realizar más experimentos con diferentes semillas y épocas de entrenamiento.
- Se podría explorar el fine-tuning de ResNet50 para adaptar mejor las características preentrenadas.
- Sería interesante evaluar la capacidad de generalización utilizando capturas de otras fuentes.

Como trabajo futuro, se busca mejorar la capacidad de generalización y estudiar con mayor profundidad qué características visuales utilizan las redes para identificar cada videojuego.

## Fuente del Dataset

Bingsu - Gameplay Images:

https://huggingface.co/datasets/Bingsu/Gameplay_Images
