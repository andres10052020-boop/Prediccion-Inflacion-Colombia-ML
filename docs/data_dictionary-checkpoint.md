# Diccionario de Datos

## Base de Datos 1: Indicadores Macroeconómicos de Colombia

**Descripción de la fuente de datos:**

Esta base de datos contiene información histórica mensual de variables macroeconómicas utilizadas para analizar y predecir el comportamiento de la inflación en Colombia. Los datos provienen de fuentes oficiales como el DANE, Banco de la República y DNP.

| Variable           | Descripción                                             | Tipo de dato      | Rango/Valores posibles    | Fuente de datos              |
| ------------------ | ------------------------------------------------------- | ----------------- | ------------------------- | ---------------------------- |
| fecha              | Fecha de observación mensual                            | Fecha             | 2010-2025                 | DANE / Banco de la República |
| ipc                | Índice de Precios al Consumidor (Inflación mensual)     | Numérico continuo | 0% - 20%                  | DANE                         |
| tasa_interes       | Tasa de interés de política monetaria                   | Numérico continuo | 0% - 20%                  | Banco de la República        |
| trm                | Tasa Representativa del Mercado (COP/USD)               | Numérico continuo | 1.500 - 6.000             | Banco de la República        |
| desempleo          | Tasa de desempleo nacional                              | Numérico continuo | 5% - 25%                  | DANE                         |
| ipp                | Índice de Precios al Productor                          | Numérico continuo | Variable según periodo    | DANE                         |
| salario_minimo     | Salario mínimo legal vigente                            | Numérico continuo | Según año correspondiente | Ministerio de Trabajo        |
| crecimiento_pib    | Variación porcentual del PIB                            | Numérico continuo | -10% a 15%                | DANE                         |
| exportaciones      | Valor mensual de exportaciones                          | Numérico continuo | Valores positivos         | DANE                         |
| importaciones      | Valor mensual de importaciones                          | Numérico continuo | Valores positivos         | DANE                         |
| precio_petroleo    | Precio internacional del petróleo Brent                 | Numérico continuo | 20 - 150 USD/barril       | Banco Mundial                |
| inflacion_objetivo | Meta de inflación definida por el Banco de la República | Numérico continuo | 2% - 5%                   | Banco de la República        |

## Variable Objetivo

| Variable | Descripción                                                                  | Tipo de dato      | Fuente |
| -------- | ---------------------------------------------------------------------------- | ----------------- | ------ |
| ipc      | Inflación mensual que se desea predecir mediante modelos de Machine Learning | Numérico continuo | DANE   |

## Observaciones

* La frecuencia de los datos será mensual.
* Los datos serán consolidados en una única tabla para facilitar el análisis y modelamiento.
* Se realizará un proceso de limpieza, transformación y validación previo al entrenamiento de los modelos.
* La variable objetivo será el IPC mensual.

