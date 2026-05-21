<div align="center">

# ⚖️ Página 4 · Equidad Algorítmica

**Celdas del notebook: 8 y 9**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← 🤖 Pág 3](3-Modelo-y-Evaluación) · **⚖️ Pág 4** · [🔍 Pág 5 →](5-Explicabilidad-XAI)

---

## ¿Qué es la Equidad Algorítmica (Fairness)?

Un modelo puede tener buenas métricas globales pero cometer errores **sistemáticamente mayores** en ciertos grupos de personas. Esto es un sesgo algorítmico: el modelo no es igualmente justo para todos.

En el contexto de este proyecto, si el modelo predice peor el estrés de, por ejemplo, los desarrolladores jóvenes o los que trabajan jornadas extremas, podría ignorar precisamente a los grupos más vulnerables.

**Criterio de equidad utilizado:**
> Δ RMSE entre cualquier par de grupos < **3 puntos** = modelo equitativo

---

## 🛠️ Herramienta: `fairlearn.metrics.MetricFrame`

El análisis de equidad se realiza con la librería **Fairlearn**, estándar en la industria para evaluación de sesgo algorítmico.

```python
from fairlearn.metrics import MetricFrame, demographic_parity_difference

metric_frame = MetricFrame(
    metrics={"RMSE": rmse_func, "MAE": mae_func},
    y_true=y_test,
    y_pred=y_pred,
    sensitive_features=grupo_sensible
)
```

---

## 📊 Dimensión 1 — Equidad por Jornada Laboral

Los desarrolladores se agruparon en 3 categorías según `daily_work_hours`:

| Grupo | Criterio | Registros | RMSE |
|:---|:---|:---:|:---:|
| **Normal** | Percentil < 33% de horas | 444 | 10.60 |
| **Alta** | Percentil 33–67% de horas | 456 | 10.12 |
| **Extrema** | Percentil > 67% de horas | 443 | 9.66 |
| **Global** | Todos los grupos | 1,372 | 10.21 |

**Δ RMSE entre grupos = 0.94 pts** — muy por debajo del umbral de 3 pts ✅

> 💡 Curiosamente, el RMSE es *ligeramente menor* para el grupo de jornada extrema. Esto no indica que el modelo sea mejor para ellos — probablemente refleja que sus valores de estrés son más predecibles (casos más extremos y consistentes).

---

## 📊 Dimensión 2 — Equidad por Edad

Los desarrolladores se agruparon en 3 generaciones según `age`:

| Grupo | Criterio | Registros | RMSE |
|:---|:---|:---:|:---:|
| **Junior** | Percentil < 33% de edad | 463 | 10.52 |
| **Mid** | Percentil 33–67% de edad | 454 | 10.00 |
| **Senior** | Percentil > 67% de edad | 432 | 10.16 |
| **Global** | Todos los grupos | 1,372 | 10.21 |

**Δ RMSE entre grupos = 0.52 pts** — excelente equidad por edad ✅

> 💡 El modelo **no discrimina por edad**: comete errores prácticamente iguales para desarrolladores jóvenes, de mediana edad y senior. Esto es coherente con las correlaciones (r ≈ 0.007 entre `age` y `stress_level`).

---

## 🔧 Celda 9 — Mitigación Activa de Sesgo

La **mitigación activa** consiste en evaluar el impacto de remover variables potencialmente sensibles del modelo.

### Experimento: ¿Qué pasa si eliminamos `age`?

```
Hipótesis: si age introduce sesgo demográfico,
           eliminarla debería mejorar la equidad
           (aunque posiblemente a costa del RMSE).

Resultado:
  Modelo con age:    RMSE = 10.2065
  Modelo sin age:    RMSE = 10.2100
  Diferencia:        ΔRMSE = −0.0035 pts
```

### Decisión: Mantener `age` en el modelo

| Criterio | Resultado | Veredicto |
|:---|:---:|:---:|
| Impacto en RMSE | −0.003 pts | Insignificante |
| Impacto en equidad | Δ < 0.1 pts | Insignificante |
| Coeficiente Ridge de `age` | 0.20 (0.4% del peso total) | Mínimo |
| Correlación `age`–`stress_level` | r = 0.007 | Prácticamente nula |

> La variable `age` no introduce sesgo medible y su peso en el modelo es mínimo (0.4%). Eliminarla no mejora la equidad ni el rendimiento. **Decisión: mantener.**

---

## 🧮 Métricas de Paridad Demográfica

Adicionalmente se calcularon métricas de paridad de predicción:

| Métrica | Valor | Umbral ideal |
|:---|:---:|:---:|
| **DP Difference** (jornada) | < 0.10 | < 0.10 ✅ |
| **DP Difference** (edad) | < 0.10 | < 0.10 ✅ |
| **DP Ratio** (jornada) | ≈ 0.97 | 0.80–1.25 ✅ |
| **DP Ratio** (edad) | ≈ 0.99 | 0.80–1.25 ✅ |

---

## 📋 Conclusión de Equidad

| Dimensión evaluada | Δ RMSE | Estado |
|:---|:---:|:---:|
| Por jornada laboral (Normal/Alta/Extrema) | 0.94 pts | ✅ Equitativo |
| Por edad (Junior/Mid/Senior) | 0.52 pts | ✅ Equitativo |
| Ablación de variable sensible (`age`) | −0.003 pts | ✅ Sin impacto |

**El modelo es equitativo** en las dos dimensiones evaluadas. No favorece ni perjudica a ningún grupo de desarrolladores de forma sistemática.

> ⚠️ **Limitación importante:** El análisis de equidad está limitado por las variables disponibles en el dataset. En un despliegue real sería necesario evaluar también equidad por género, etnia, modalidad de trabajo (remoto/presencial), región geográfica y nivel de seniority dentro del equipo — variables no disponibles en este dataset sintético.

---

<div align="center">

[← 🤖 Pág 3 · Modelo y Evaluación](3-Modelo-y-Evaluación) · **⚖️ Pág 4** · [🔍 Pág 5 · Explicabilidad XAI →](5-Explicabilidad-XAI)

</div>
