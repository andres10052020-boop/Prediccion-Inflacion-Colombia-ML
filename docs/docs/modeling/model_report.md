# Reporte del Modelo Final

## Resumen Ejecutivo

El presente proyecto tuvo como objetivo desarrollar un modelo de Machine Learning para predecir la inflación mensual en Colombia utilizando indicadores macroeconómicos relevantes. Para ello, se emplearon variables como la tasa de interés, la tasa de desempleo, la tasa representativa del mercado (TRM), el índice de precios al productor (IPP) y otras variables económicas.

Después de realizar el proceso de limpieza, análisis exploratorio, ingeniería de características y entrenamiento de modelos, se seleccionó el modelo con mejor desempeño según las métricas de evaluación establecidas.

Los resultados obtenidos muestran que el modelo es capaz de capturar una proporción significativa de la variabilidad de la inflación, permitiendo generar estimaciones útiles para apoyar la toma de decisiones económicas y financieras.

## Descripción del Problema

La inflación es uno de los principales indicadores económicos de un país, ya que afecta el poder adquisitivo de los hogares, las decisiones de inversión, el consumo y la política monetaria.

En Colombia, la inflación está influenciada por diversos factores macroeconómicos como las tasas de interés, la tasa de cambio, los precios internacionales de materias primas, el desempleo y el crecimiento económico.

El problema consiste en desarrollar un modelo predictivo que permita estimar la inflación mensual a partir de estas variables económicas, con el fin de anticipar tendencias futuras y proporcionar información útil para la toma de decisiones.

### Objetivos

#### Objetivo General

Desarrollar un modelo de Machine Learning para predecir la inflación mensual en Colombia utilizando indicadores macroeconómicos históricos.

#### Objetivos Específicos

* Recolectar y consolidar información económica proveniente de fuentes oficiales.
* Analizar el comportamiento histórico de las variables económicas.
* Construir y evaluar diferentes modelos predictivos.
* Seleccionar el modelo con mejor capacidad predictiva.
* Interpretar los factores que tienen mayor influencia sobre la inflación.

### Justificación

La capacidad de anticipar el comportamiento de la inflación es fundamental para gobiernos, empresas, inversionistas y ciudadanos. El uso de técnicas de Machine Learning permite identificar patrones complejos en los datos y mejorar la precisión de las predicciones frente a métodos tradicionales.

## Descripción del Modelo

El modelo final seleccionado corresponde a **[Nombre del Modelo Final]**.

Ejemplos:

* Random Forest Regressor
* XGBoost Regressor
* LightGBM
* Gradient Boosting Regressor

### Metodología Utilizada

Se siguió una metodología basada en CRISP-DM complementada con prácticas ágiles para proyectos de Machine Learning.

Las etapas desarrolladas fueron:

1. Comprensión del negocio.
2. Recolección de datos.
3. Limpieza y transformación de datos.
4. Análisis exploratorio.
5. Ingeniería de características.
6. Entrenamiento de modelos.
7. Evaluación y selección.
8. Documentación y entrega.

### Variables Utilizadas

* Tasa de interés.
* TRM.
* Tasa de desempleo.
* Índice de Precios al Productor.
* Crecimiento del PIB.
* Precio internacional del petróleo.
* Exportaciones.
* Importaciones.
* Salario mínimo.

### Variable Objetivo

* Inflación mensual (IPC).

## Evaluación del Modelo

### Métricas Utilizadas

Para evaluar el desempeño del modelo se utilizaron las siguientes métricas:

* Error Absoluto Medio (MAE).
* Raíz del Error Cuadrático Medio (RMSE).
* Coeficiente de Determinación (R²).

### Resultados

| Métrica | Valor       |
| ------- | ----------- |
| MAE     | [Resultado] |
| RMSE    | [Resultado] |
| R²      | [Resultado] |

### Interpretación de Resultados

El modelo obtuvo un desempeño satisfactorio al explicar una proporción importante de la variabilidad observada en la inflación.

Un valor bajo de MAE y RMSE indica que los errores de predicción son relativamente pequeños, mientras que un valor elevado de R² sugiere que el modelo logra capturar adecuadamente la relación entre las variables macroeconómicas y la inflación.

Además, el análisis de importancia de variables permitió identificar cuáles factores tienen mayor influencia sobre las predicciones realizadas por el modelo.

## Conclusiones y Recomendaciones

### Conclusiones

* Fue posible construir un modelo de Machine Learning capaz de estimar la inflación mensual utilizando variables macroeconómicas.
* Las variables monetarias y cambiarias mostraron una influencia significativa sobre la inflación.
* El modelo seleccionado superó el desempeño del modelo baseline utilizado como referencia.
* La metodología empleada permitió desarrollar una solución reproducible y documentada.

### Fortalezas

* Capacidad de capturar relaciones complejas entre variables económicas.
* Flexibilidad para incorporar nuevas variables.
* Aplicabilidad en análisis económico y financiero.

### Debilidades

* Dependencia de la calidad de los datos históricos.
* Sensibilidad a cambios estructurales en la economía.
* Posible reducción del desempeño ante eventos extraordinarios.

### Recomendaciones

* Incorporar más variables económicas y financieras.
* Actualizar periódicamente los datos utilizados para entrenamiento.
* Evaluar modelos de series de tiempo como LSTM, Prophet o modelos híbridos.
* Implementar un sistema de monitoreo del desempeño del modelo.

## Referencias

Banco de la República de Colombia. Series estadísticas macroeconómicas.

DANE. Índice de Precios al Consumidor (IPC).

DANE. Mercado Laboral Colombiano.

Scikit-Learn Documentation.

Géron, A. (2023). Hands-On Machine Learning with Scikit-Learn, Keras and TensorFlow.

James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). An Introduction to Statistical Learning.

Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning.
