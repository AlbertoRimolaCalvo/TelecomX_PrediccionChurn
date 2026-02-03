# TelecomX - Churn Prediction

Proyecto de Machine Learning para predecir la cancelación de clientes (churn) utilizando datos tratados del desafío Telecom X.

## Objetivo
Construir modelos de clasificación para estimar la probabilidad de churn y analizar los factores más relevantes para proponer estrategias de retención.

## Dataset
Se utiliza un archivo CSV ya limpiado y estandarizado (Parte 1 del desafío).

## Modelos
- Regresión Logística (interpretabilidad por coeficientes)
- Random Forest (importancia de variables)

## Resultados (resumen)
- Variables clave (RF): Cargos_Totales, Cargos_Mensuales, Cuentas_Diarias, Antiguedad_Meses.
- Variables relevantes (LogReg): Antiguedad_Meses, contrato month-to-month, método de pago (mailed check), etc.
- Hallazgo de calidad de datos: variables con valores faltantes (NaN) influyen en predicción y deben tratarse.
