# Predicción de pérdida de clientes (Churn) en telecomunicaciones

Proyecto de clasificación supervisada para anticipar qué clientes tienen mayor probabilidad de cancelar su servicio y priorizar campañas de retención con enfoque en impacto de negocio.

- **Notebook principal:** `churn_telecom.ipynb` (con salidas guardadas)
- **Salida accionable:** `clientes_para_retencion.csv` (735 clientes priorizados en el conjunto de prueba)

## Resumen ejecutivo
- **Modelo ganador:** **CatBoost** (`AUC-ROC: 0.8508`, `Recall: 0.8201`), superando al baseline de Regresión Logística (`Recall: 0.5546`).
- **Impacto operativo:** Focaliza esfuerzos de retención en **735 clientes en riesgo**, evitando descuentos masivos sobre toda la base.
- **Perfil crítico:** Los casos con mayor probabilidad (>88%) se concentran en clientes recientes (`tenure_months` de 1–2 meses) con cargos mensuales altos (~$76–$95).

## Resultados de los modelos
Evaluación con división estratificada (75% entrenamiento / 25% prueba) y balanceo de clases:

| Modelo | AUC-ROC | Recall |
| :--- | :---: | :---: |
| Regresión Logística (Baseline) | 0.8464 | 0.5546 |
| Random Forest (`class_weight='balanced'`) | 0.8472 | 0.7794 |
| LightGBM (`class_weight='balanced'`) | 0.8445 | 0.7816 |
| **CatBoost (`auto_class_weights='Balanced'`)** | **0.8508** | **0.8201** |

*Nota:* Documenta aquí el umbral de clasificación utilizado para generar los 735 registros (p. ej., `0.50` o umbral optimizado por precisión/recall).

## Impacto de negocio
- **Priorización:** Exporta `clientes_para_retencion.csv` ordenado por riesgo con `customerid`, `churn_probability`, `monthlycharges` y `tenure_months` (normalizados tras el `left join` por `customerID`).
- **Acciones sugeridas:** Ofertas de permanencia, revisión de planes o soporte proactivo para cuentas nuevas de alto ticket.

## Enfoque técnico
- **Integración:** `left join` por `customerID` sobre `contract`, `personal`, `internet` y `phone` (7,043 clientes).
- **Limpieza y features:** Variable objetivo `Churn` desde `EndDate`, imputación de `"No"` en servicios no contratados, conversión numérica de `TotalCharges` (vacíos en `0`) y cálculo de antigüedad con corte `2020-02-01`.
- **Preprocesamiento:** `ColumnTransformer` + `Pipeline` (`StandardScaler` en numéricas y `OneHotEncoder(drop='first')` en categóricas; especifica si CatBoost usa codificación equivalente o categorías nativas).

## Visualizaciones
- `assets/roc_comparison.png` — Comparativa de curvas ROC / métricas por modelo.
- `assets/risk_distribution.png` — Distribución de probabilidades de fuga en el top de riesgo.

## Datos y reproducibilidad
Los archivos CSV originales (`/datasets/final_provider/*.csv`) pertenecen al entorno de formación de TripleTen y **no se redistribuyen en este repositorio**. El notebook conserva las salidas para inspección directa.

```bash
pip install -r requirements.txt
