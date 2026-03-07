# 1. Resumen
El presente análisis identifica los patrones críticos que llevan a la pérdida de clientes. Tras procesar un dataset de +7,000 registros, se determinó que la antigüedad del cliente y los cargos mensuales son los predictores primordiales. Se evaluaron dos modelos de Machine Learning, resultando el Random Forest como la herramienta más equilibrada para la toma de decisiones operativas.

# 2. Rendimiento de los Modelos
Se aplicó un balanceo de clases mediante SMOTE para compensar el desbalance (73% permanencia vs. 27% abandono).

La Exactitud de KNN fue 69% y de RandomForest de 76% La Precision de KNN fue de 45% y de RandomForest de 54% El Recall de KNN fue 68% y de RandomForest 62% El F1-Score de KNN fue 0.54 y de RandomForest de 0.58

# 3. Factores Determinantes de la Cancelación
Basado en la Importancia de Variables y la Correlacion, los factores importantes son:

1. Antiguedad: El riesgo de abandono es maximo en los primeros 12 meses. Si el cliente supera los 24 meses, la probabilidad de fuga cae drasticamente
2. Cargos Mensuales: Existe una correlacion positiva (0.19) entre el costo de servicio y la cancelacion. Los clientes con cargos altos son los primeros en buscar competencia.
3. Tipo de Servicio: Los usuarios de fibra optica muestran una tasa de desercion significativamente mayor que los de ADSL.
4. Seguridad Online: El modelo KNN revelo que los clientes con servicios de seguridad adicionales tienen una "distancia" menor con los clientes leales.
