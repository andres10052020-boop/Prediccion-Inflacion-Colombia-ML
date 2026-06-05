# Reporte del Modelo Baseline

## Descripción del Modelo

El modelo baseline desarrollado para este proyecto corresponde a una Regresión Lineal Múltiple. Este modelo fue seleccionado por su simplicidad, interpretabilidad y capacidad para servir como punto de referencia en la evaluación de modelos más complejos.

El objetivo es predecir la inflación mensual en Colombia utilizando variables macroeconómicas relevantes. Los resultados obtenidos con este modelo permitirán establecer una línea base para comparar posteriormente algoritmos más avanzados de Machine Learning.

## Variables de Entrada

Las variables independientes utilizadas son:

* Tasa de interés de política monetaria.
* Tasa Representativa del Mercado (TRM).
* Tasa de desempleo.
* Índice de Precios al Productor (IPP).
* Crecimiento del PIB.
* Precio internacional del petróleo.
* Exportaciones.
* Importaciones.
* Salario mínimo.

## Variable Objetivo

**Inflación mensual (IPC)**

La variable objetivo corresponde al Índice de Precios al Consumidor (IPC), expresado como porcentaje de variación mensual.

## Evaluación del Modelo

### Métricas de Evaluación

Para medir el desempeño del modelo se utilizarán las siguientes métricas:

* MAE (Mean Absolute Error): mide el error absoluto promedio entre valores reales y predichos.
* RMSE (Root Mean Squared Error): penaliza más fuertemente errores grandes.
* R² (Coeficiente de Determinación): mide qué proporción de la variabilidad de la inflación es explicada por el modelo.

### Resultados de Evaluación

| Métrica | Resultado            |
| ------- | -------------------- |
| MAE     | Pendiente de cálculo |
| RMSE    | Pendiente de cálculo |
| R²      | Pendiente de cálculo |

*Los valores serán actualizados una vez finalice el entrenamiento y validación del modelo.*

## Análisis de los Resultados

La regresión lineal constituye una referencia inicial para evaluar la capacidad predictiva de las variables económicas seleccionadas.

### Fortalezas

* Fácil interpretación de los coeficientes.
* Bajo costo computacional.
* Permite identificar relaciones lineales entre variables económicas e inflación.
* Sirve como punto de comparación para modelos posteriores.

### Debilidades

* Supone relaciones lineales entre variables.
* Puede presentar bajo desempeño ante relaciones complejas y no lineales.
* Sensible a multicolinealidad entre variables económicas.
* No captura adecuadamente patrones temporales complejos.

## Conclusiones

El modelo baseline establece una línea base para el proyecto de predicción de inflación. Los resultados obtenidos permitirán determinar si modelos más sofisticados, como Random Forest, Gradient Boosting o XGBoost, ofrecen mejoras significativas en precisión predictiva.

La evaluación del modelo permitirá identificar oportunidades de mejora mediante ingeniería de características, selección de variables y ajuste de hiperparámetros.

## Referencias

* Banco de la República de Colombia. Series estadísticas macroeconómicas.
* DANE. Índice de Precios al Consumidor (IPC).
* DANE. Mercado Laboral Colombiano.
* Scikit-Learn Documentation.
* Géron, A. Hands-On Machine Learning with Scikit-Learn, Keras and TensorFlow.
