# Resultados

## Métricas del Modelo Final

| Métrica | Train | Test | Interpretación |
|---------|------:|-----:|----------------|
| RMSE | 10.12 | 10.17 | Error promedio de ±10 pts en escala 0–100 |
| MAE | — | 7.99 | Desviación absoluta media |
| R² | 0.813 | 0.812 | Explica el 81.2% de la varianza del estrés |
| Gap train→test | — | **0.50%** | Sin overfitting (umbral: 15%) |
| RMSE Baseline | — | 23.45 | DummyRegressor (predice siempre la media) |
| Mejora vs Baseline | — | **56.7%** | Reducción del error respecto al baseline |

**Modelo:** Ridge Regression, `alpha = 1.0`  
**Evaluado sobre:** 1,372 registros del test set (nunca vistos en entrenamiento)

---

## Validación Cruzada 5-fold

| Fold | RMSE Train | RMSE Validación | Gap % | R² |
|------|----------:|----------------:|------:|---:|
| 1 | ~10.1 | ~10.2 | < 1% | ~0.81 |
| 2 | ~10.1 | ~10.1 | < 1% | ~0.81 |
| 3 | ~10.1 | ~10.3 | < 1% | ~0.81 |
| 4 | ~10.1 | ~10.1 | < 1% | ~0.81 |
| 5 | ~10.1 | ~10.2 | < 1% | ~0.81 |
| **Media** | **10.12** | **10.18 ± 0.10** | **< 1%** | **0.811** |

La estabilidad del RMSE entre folds (desviación estándar < 0.1) confirma que el modelo generaliza de forma consistente y que los resultados no dependen de la partición aleatoria.

---

## Análisis de Predicciones sobre el Test Set

| Margen de error | Registros correctos | Porcentaje |
|----------------|--------------------:|----------:|
| ≤ 5 puntos | ~520 | ~38% |
| ≤ 10 puntos | ~929 | **67.7%** |
| ≤ 15 puntos | ~1,112 | ~81% |
| ≤ 20 puntos | ~1,301 | ~94.8% |
| > 20 puntos | ~71 | ~5.2% |

---

## Clasificación del Nivel de Riesgo

El modelo nunca confunde estrés **Bajo** (0–33) con estrés **Alto** (67–100).

| Resultado | Registros | % |
|-----------|----------:|--:|
| Nivel de riesgo correcto (Bajo/Medio/Alto) | ~1,093 | **79.7%** |
| Error adyacente (Bajo↔Medio o Medio↔Alto) | ~279 | **20.3%** |
| Error grave (Bajo↔Alto) | **0** | **0.00%** |

---

## Sesgo de Regresión hacia la Media

Patrón esperado en modelos lineales — el modelo atrae las predicciones hacia el promedio (~54 pts):

| Rango | MAE | Sesgo medio | Interpretación |
|-------|----:|------------:|----------------|
| Bajo (0–33) | 8.28 | −5.36 | Sobreestima el estrés bajo |
| Medio (34–66) | 7.66 | +0.12 | Zona más precisa |
| Alto (67–100) | 8.45 | +5.26 | Subestima el estrés alto |

**Implicación práctica:** Para casos de alto estrés, el modelo es conservador. Al usarlo para decisiones de RRHH, un valor predicho de 65 puede corresponder a una realidad de ~70. Siempre comunicar el intervalo de error.

---

## Importancia de Variables

### Por coeficientes Ridge (peso relativo %)

| Variable | Peso (%) | Dirección |
|----------|--------:|----------|
| `daily_work_hours` | **27.1%** | ↑ Aumenta estrés |
| `bugs_per_day` | 24.41% | ↑ Aumenta estrés |
| `meetings_per_day` | 17.26% | ↑ Aumenta estrés |
| `sleep_hours` | 11.68% | ↓ Reduce estrés |
| `caffeine_intake` | 9.63% | ↑ Aumenta estrés |
| `screen_time` | 2.80% | ↑ Aumenta estrés |
| `exercise_hours` | 6.29% | ↓ Reduce estrés |
| `age` | 0.43% | Irrelevante |
| `experience_years` | 0.32% | Irrelevante |

### Por Permutation Importance (Δ RMSE)

`daily_work_hours` representa el **35.23%** del impacto total según Permutation Importance.

> **Nota:** el porcentaje difiere entre coeficientes (27.1%) y Permutation Importance (35.23%) porque son métricas distintas. Los coeficientes miden el efecto lineal directo; la Permutation Importance mide el impacto real al romper la relación con el target.

---

## Conclusión

El modelo predice con precisión suficiente para guiar intervenciones preventivas. Los factores más importantes son todos **condiciones laborales controlables por la organización** — no características personales del desarrollador. Esto confirma la hipótesis inicial y tiene implicaciones directas para el diseño de intervenciones de bienestar.
