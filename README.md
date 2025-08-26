1) Objetivos: Realizar un análisis descriptivo del dataset, Explorar relaciones entre variables mediante la correlación de Spearman.
Aplicar PCA (Análisis de Componentes Principales) para reducir la dimensionalidad.
Construir y evaluar modelos de clasificación supervisada.

2)Metodología
Análisis exploratorio y descriptivo
Estadística descriptiva de cada variable (longitud y ancho de pétalos y sépalos).
Visualización de distribuciones y boxplots.
Cálculo de correlación con el coeficiente de Spearman.
Reducción de dimensionalidad
Aplicación de PCA para proyectar el dataset en componentes principales.
Visualización en 2D para observar la separación entre especies.

3)Modelado:Se entrenaron y compararon los siguientes algoritmos:
LogisticRegression
RandomForestClassifier

4)Evaluación y métricas
Accuracy, precision, recall y f1-score
Matriz de confusión para analizar aciertos por especie.

5)Resultados principales
El dataset de Iris mostró alta separabilidad entre especies usando PCA.
Tanto Random Forest como Logistic Regression alcanzaron un alto nivel de accuracy en la clasificación.
PCA ayudó a visualizar de manera clara las fronteras entre clases.
