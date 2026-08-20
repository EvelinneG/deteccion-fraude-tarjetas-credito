# Detección de Fraude en Transacciones con Tarjetas de Crédito

Modelo de clasificación para identificar transacciones fraudulentas en un dataset real de 284,807 transacciones, donde solo el 0.17% son fraude.
Problema
Detectar fraude es un reto particular porque los casos reales son muy raros comparados con las transacciones normales. Esto hace que métricas simples como accuracy no sirvan: un modelo que nunca predijera fraude tendría 99.8% de accuracy sin detectar un solo caso real.

Proceso
1. Análisis exploratorio para identificar el desbalance de clases (99.83% contra 0.17%).
2. División en train y test (80/20, estratificada) antes de aplicar cualquier balanceo, para evitar fuga de datos y mantener el set de prueba representativo de la realidad.
3. Balanceo con SMOTE, aplicado solo al set de entrenamiento, generando ejemplos sintéticos de fraude en lugar de duplicar registros existentes.
4. Escalado de variables con StandardScaler, ajustado únicamente con los datos de entrenamiento.
5. Entrenamiento con Regresión Logística.
6. Evaluación con matriz de confusión, precision, recall y F1-score, en lugar de accuracy.
7. Ajuste del umbral de decisión para equilibrar detectar más fraude (recall) y reducir falsas alarmas (precision).

 Resultados
Con el umbral ajustado a 0.9:

Recall de 89%. El modelo detecta 89 de cada 98 fraudes reales.
Precision de 40%. De las transacciones marcadas como fraude, el 40% lo eran realmente.

Conclusión
El proyecto muestra el equilibrio que existe entre precision y recall en problemas de detección de fraude, y cómo el umbral de decisión se puede ajustar según las prioridades del negocio: reducir el fraude no detectado o reducir las falsas alarmas a clientes.

 Herramientas
Python, pandas, scikit-learn, imbalanced-learn (SMOTE), Google Colab

Dataset
Credit Card Fraud Detection, disponible en Kaggle: https://www.kaggle.com/mlg-ulb/creditcardfraud
