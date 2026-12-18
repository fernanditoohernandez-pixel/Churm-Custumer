# Predicción de pérdida de clientes (Churn) en telecomunicaciones

Proyecto de clasificación supervisada para anticipar qué clientes tienen mayor probabilidad de cancelar su servicio y priorizar campañas de retención con enfoque en impacto de negocio.

## Resultados de los modelos
Se compararon cuatro algoritmos usando validación estratificada (75% entrenamiento / 25% prueba) y ajuste de pesos de clase para mejorar la detección de clientes en riesgo:

| Modelo | AUC-ROC | Recall |
| :--- | :---: | :---: |
| Regresión Logística (Baseline) | 0.8464 | 0.5546 |
| Random Forest (`class_weight='balanced'`) | 0.8472 | 0.7794 |
| LightGBM (`class_weight='balanced'`) | 0.8445 | 0.7816 |
| **CatBoost (`auto_class_weights='Balanced'`)** | **0.8508** | **0.8201** |

**Modelo seleccionado:** CatBoost, con un **AUC-ROC de 0.8508** y un **Recall de 0.8201** (detecta a ~82 de cada 100 clientes que planean cancelar). En contraste, la regresión logística base se queda en un Recall de `0.5546`, lo que implicaría dejar sin detectar (falsos negativos) a casi la mitad de los clientes que sí cancelarían.

## Impacto de negocio
- **Enfoque accionable:** En lugar de lanzar promociones masivas a toda la base, el pipeline genera una lista priorizada de alerta (`clientes_para_retencion.csv`) con `customerid`, `churn_probability`, `monthlycharges` y `tenure_months`.
- **Volumen identificado en prueba:** Se señalaron **735 clientes en riesgo** ordenados por probabilidad de fuga para que el equipo de marketing pueda intervenir de forma focalizada (descuentos, mejoras de plan o soporte técnico prioritario).
- **Patrón observado en el top de riesgo:** Los casos con mayor probabilidad (>88%) corresponden principalmente a clientes nuevos (`tenure_months` de 1 a 2 meses) con cargos mensuales altos (~$76 a $95).

## Enfoque técnico
- **Integración de datos:** Fusión (`left join`) por `customerID` de 4 tablas: `contract`, `personal`, `internet` y `phone` (7,043 clientes).
- **Limpieza e ingeniería de variables:**
  - Creación de la variable objetivo binaria `Churn` a partir de `EndDate`.
  - Relleno de valores ausentes en servicios no contratados con `"No"`.
  - Conversión de `TotalCharges` a numérico (imputando espacios vacíos con `0`).
  - Cálculo de antigüedad (`Tenure_Months`) usando `2020-02-01` como fecha de referencia para clientes activos.
- **Preprocesamiento:** `ColumnTransformer` + `Pipeline` con `StandardScaler` para variables numéricas y `OneHotEncoder(drop='first')` para categóricas.

## Datos
Los archivos CSV originales (`/datasets/final_provider/*.csv`) pertenecen al entorno de formación de TripleTen y **no se redistribuyen en este repositorio**. El notebook incluye todas las salidas de ejecución para que el análisis y las métricas puedan revisarse directamente.

## Tecnologías
Python, Pandas, NumPy, Scikit-learn, LightGBM, CatBoost, Matplotlib.
