# Equidad Algorítmica (Fairness)

## Principio

Un modelo justo no predice lo mismo para todos (los grupos tienen niveles de estrés reales distintos), sino que comete **errores similares** para todos los grupos. El objetivo es que el modelo no sea más preciso con un grupo que con otro.

**Herramienta:** `fairlearn.metrics.MetricFrame`  
**Umbral de equidad:** Δ RMSE < 3 puntos entre grupos

---

## Variables Sensibles Analizadas

### Variable 1: Jornada Laboral (`daily_work_hours`)

Grupos definidos por cuantiles de `X_train` (sin contaminar con test):

| Grupo | Umbral | N (test) |
|-------|--------|--------:|
| Normal | < Q33 de train | ~478 |
| Alta | Q33 – Q66 | ~460 |
| Extrema | > Q66 | ~434 |

**Resultados:**

| Grupo | RMSE | MAE | Sesgo medio |
|-------|-----:|----:|------------:|
| Normal | 10.53 | 8.43 | +0.22 |
| Alta | 10.36 | 8.11 | −0.18 |
| Extrema | 9.53 | 7.40 | +0.35 |

**Δ RMSE entre grupos: 1.00 pt** → ✅ Equitativo (< umbral de 3 pts)

---

### Variable 2: Edad (`age`)

| Grupo | Umbral | N (test) |
|-------|--------|--------:|
| Junior | < Q33 de train | ~463 |
| Mid | Q33 – Q66 | ~477 |
| Senior | > Q66 | ~432 |

**Resultados:**

| Grupo | RMSE | MAE | Sesgo medio |
|-------|-----:|----:|------------:|
| Junior | 10.48 | 8.33 | +0.04 |
| Mid | 9.93 | 7.83 | +0.49 |
| Senior | 10.08 | 7.81 | −0.17 |

**Δ RMSE entre grupos: 0.54 pt** → ✅ Equitativo (< umbral de 3 pts)

---

## Paridad Demográfica

Se binarizó la predicción con umbral de estrés crítico = 66 pts:

| Variable sensible | DP Difference | DP Ratio | Evaluación |
|------------------|-------------:|--------:|-----------|
| Jornada laboral | 0.5353 | 0.0890 | ⚠️ Ver nota (*) |
| Edad | 0.0288 | 0.9057 | ✅ Equitativo |

**Interpretación:**
- Edad: DP Difference = 0.0288 → el modelo detecta estrés crítico con proporciones similares entre Junior, Mid y Senior. ✅
- Jornada (*): DP Difference = 0.5353 → la tasa de detección de estrés crítico difiere entre grupos de jornada. Esto es **esperable y no indica sesgo del modelo**: los grupos "Normal" (estrés real promedio 37 pts) y "Extrema" (estrés real promedio 70 pts) tienen niveles de estrés genuinamente distintos. La equidad de **error** (Δ RMSE = 1.00 pt) sí se cumple — el modelo no comete más errores con ningún grupo. No hay evidencia de que el sistema favorezca o perjudique sistemáticamente a ningún grupo.

---

## Mitigación Activa: Ablación de `age`

Se entrenó un modelo alternativo excluyendo `age` para verificar si su presencia introduce sesgo por grupo etario.

| Comparación | Modelo completo | Modelo sin `age` | Diferencia |
|-------------|---------------:|----------------:|-----------:|
| RMSE global | 10.1665 | 10.1630 | −0.0035 pts |
| R² global | 0.8121 | 0.8122 | +0.0001 |
| Δ RMSE por edad | 0.5406 | 0.5394 | −0.0012 pts |

**Cambio en RMSE global: 0.034%** — prácticamente nulo.  
**Mejora en equidad por edad: 0.0012 pts** — irrelevante.

**Decisión: MANTENER `age`**

> `age` tiene un impacto mínimo en la precisión (coeficiente ≈ 0.20) y no introduce sesgo significativo (Δ RMSE < 3 pts). Excluirla no mejora la equidad de forma relevante. Esta comparación constituye una mitigación **activa** de sesgo: se evaluó la exclusión, se midió su impacto, y se justifica la decisión con evidencia cuantitativa.

---

## Construcción Correcta de Grupos (sin Leakage)

Los grupos se construyen desde `X_test` procesado por el Pipeline (con imputación), no desde `X_test` crudo con NaN:

```python
# CORRECTO: usar datos imputados por el Pipeline
X_test_wins = pd.DataFrame(
    winsor_step.transform(X_test[numeric_cols]),  # sin .values
    columns=numeric_cols, index=X_test.index
)
X_test_imp = pd.DataFrame(
    imputer_step.transform(X_test_wins),
    columns=numeric_cols, index=X_test.index
)
# X_test_imp garantiza 0 NaN en las columnas de agrupación
```

> **Error corregido:** usar `.values` en `winsor_step.transform(X_test[numeric_cols].values)` eliminaba los nombres de columnas, causando que `clip()` usara índices posicionales en lugar de nombres y produciendo valores constantes — todos los registros caían en un mismo grupo (resultado artificialmente perfecto con Δ RMSE = 0).

---

## Nota: Umbrales 35/70 vs 33/66

El proyecto usa dos conjuntos de umbrales con propósitos distintos — no es una inconsistencia:

| Umbral | Uso | Propósito |
|--------|-----|-----------|
| [0, 35, 70, 100] | Split estratificado (Celda 5) | Garantizar representación de cada rango en train y test |
| [0, 33, 66, 100] | Clasificación de errores (Celda 15) | Medir si el modelo confunde rangos de riesgo adyacentes o graves |

Ambos producen el mismo resultado crítico: **0 errores graves** (confusión Bajo↔Alto) independientemente del umbral elegido.
