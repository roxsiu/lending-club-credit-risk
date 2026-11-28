# Predicción de Riesgo de Crédito — Lending Club

Construir un modelo de clasificación para predecir si un solicitante de préstamo incumplirá su pago, minimizando el riesgo financiero por falsos positivos (clientes que el modelo predice que pagarán pero no lo hacen)[cite: 8].

## Dataset

- Fuente: Lending Club Loan Dataset (Kaggle)
- Registros: 2,029,952 préstamos con 142 variables originales
- Variable objetivo: `default` (0 = Fully Paid, 1 = Default / Charged Off)[cite: 8]

## Metodología

### 1. Preparación de los datos
- Eliminación de columnas con más del 50% de valores nulos (35 columnas)
- Eliminación de columnas con correlación superior al 80% entre sí (28 columnas)
- Conversión de variables de porcentaje (`int_rate`, `revol_util`) a formato numérico
- Creación de variables derivadas: `credit_age`, `months_active`
- Codificación de variables categóricas con one-hot encoding
- Dataset final: 2,029,952 filas × 79 columnas[cite: 8]

### 2. Modelos evaluados

| Modelo | Accuracy | Precision | Recall |
|--------|----------|-----------|--------|
| Regresión Logística | 53.8% | 25.2% | 62.7% |
| **Árbol de Decisión** | **68.8%** | **34.9%** | **67.5%** |[cite: 8]

### 3. Análisis de la Matriz de Confusión

| Modelo | TP (%) | FP (%) | FN (%) | TN (%) |
|--------|--------|--------|--------|--------|
| Regresión Logística | 12.7% | 39.0% | 7.5% | 40.8% |
| **Árbol de Decisión** | **13.6%** | **25.4%** | **6.6%** | **54.4%** |[cite: 8]

El Árbol de Decisión reduce los **falsos positivos de 39% a 25.4%** — clave para el negocio porque los FP representan préstamos otorgados a clientes que terminarán sin pagar[cite: 8].

## Conclusiones

El **Árbol de Decisión** se seleccionó como modelo final por:
- Mayor accuracy (68.8% vs 53.8%)
- Mejor precision (34.9% vs 25.2%), reduciendo pérdidas por impagos
- Recall equilibrado (67.5%), manteniendo la capacidad de detectar riesgo real
- Mejor interpretabilidad para comunicar decisiones al negocio[cite: 8]

Se evaluaron también distintos umbrales de clasificación en regresión logística, seleccionando 0.5 como punto de equilibrio entre precision y recall[cite: 8].

## Tecnologías utilizadas

- Python · pandas · numpy · scikit-learn
- LogisticRegression · DecisionTreeClassifier
- train_test_split · classification_report · confusion_matrix
- matplotlib · seaborn[cite: 8]

## Autora

Roxana Siu — [linkedin.com/in/roxana-siu-loo](https://linkedin.com/in/roxana-siu-loo)[cite: 8]
