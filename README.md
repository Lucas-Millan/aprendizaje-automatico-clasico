# Aprendizaje automático clásico

Notebooks con algoritmos clásicos y sus métricas, programadas a mano. Trabajos en grupo con Brian Molina para Aprendizaje Automático (UNAHUR, 2026).

| Notebook | Contenido | Resultado en test |
|---|---|---|
| `find_s_y_naive_bayes.ipynb` | FIND-S y naïve Bayes desde cero para otorgamiento de créditos, con matriz de confusión y curva ROC | Naïve Bayes: accuracy 0,78 y F1 0,45 |
| `id3_y_random_forest.ipynb` | Árbol de decisión ID3 con entropía y Random Forest de 10 árboles, desde cero, sobre los mismos créditos | ID3: accuracy 0,77 y F1 0,46. Random Forest: accuracy 0,78 y F1 0 |
| `regresion_y_svm.ipynb` | Regresión lineal múltiple por mínimos cuadrados, regresión logística y 16 variantes de SVM (4 kernels × 4 valores de C) para rendimiento de estudiantes | R² 0,60. Mejor clasificador, SVM con kernel RBF: accuracy 0,78 y F1 0,80 |

El Random Forest muestra por qué no alcanza con mirar la accuracy: con clases desbalanceadas llega a 0,78 rechazando todos los créditos, y por eso su F1 es 0.

Los notebooks tienen las salidas guardadas. Los datasets son de la cátedra y no se incluyen.

`pandas` · `numpy` · `matplotlib` · `scikit-learn` (solo regresión logística y SVM)
