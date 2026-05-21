<div align="center">

# 🤖 Página 3 · Modelo y Evaluación

**Celdas del notebook: 6 y 7**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← ⚙️ Pág 2](2-Metodología-y-Preprocesamiento) · **🤖 Pág 3** · [⚖️ Pág 4 →](4-Equidad-Algorítmica)

---

## 🎯 Baseline — El Punto de Partida

Antes de entrenar Ridge, se establece el **baseline mínimo** que todo modelo real debe superar: un `DummyRegressor` que siempre predice la media del target.

| Métrica | DummyRegressor (baseline) | Ridge (nuestro modelo) |
|:---|:---:|:---:|
| Predicción | Siempre 53.72 | Variable |
| RMSE | **23.45** | **10.21** |
| R² | **0.00** | **0.81** |
| Mejora | — | **56.5%** ✅ |

> Si nuestro modelo no supera el baseline, tiene menos valor que predecir siempre la media — un criterio de aceptación mínimo fundamental.

---

## 🔁 Validación Cruzada 5-Fold

### ¿Por qué 5 folds?

Con 5,488 muestras en train, cada fold tiene ~1,098 registros para validación — suficiente para una estimación estadísticamente robusta. El balance entre varianza del estimador y costo computacional es óptimo en 5 folds para este tamaño de dataset.

### Resultados por Fold

| Fold | RMSE Train | RMSE Validación |
|:---:|:---:|:---:|
| 1 | 10.19 | **10.03** |
| 2 | 10.12 | **10.31** |
| 3 | 10.16 | **10.12** |
| 4 | 10.12 | **10.28** |
| 5 | 10.17 | **10.09** |
| **Promedio** | **10.15** | **10.17 ± 0.11** |

> 💡 La **baja desviación estándar (±0.11)** entre folds confirma que el modelo es **estable** — no depende fuertemente de qué datos caen en train vs. validación.

### Protocolo Correcto

```python
cv = KFold(n_splits=5, shuffle=True, random_state=42)

cv_resultados = cross_validate(
    pipeline,    # ← El Pipeline completo (sin ajustar)
    X_train,     # ← Datos RAW con NaN — el Pipeline los procesa internamente
    y_train,
    cv=cv,
    scoring=['neg_mean_squared_error', 'neg_mean_absolute_error', 'r2'],
    return_train_score=True
)
```

> **Punto crítico:** Se pasa `X_train` con NaN directamente al Pipeline. El Winsorizer, Imputer y Scaler se ajustan **dentro de cada fold** sobre los datos de ese fold específico — sin ningún filtrado de información del conjunto de validación.

---

## 🔧 GridSearchCV — Optimización de Alpha

### ¿Qué es Alpha en Ridge?

Ridge minimiza:

```
L(w) = ||y − Xw||²  +  α · ||w||²
         (error)         (penalización)
```

- **α muy pequeño** → poca regularización → posible overfitting
- **α muy grande** → mucha regularización → underfitting (coeficientes → 0)
- **α óptimo** → balance sesgo-varianza

### Búsqueda en Grilla

| Alpha | RMSE CV (aprox.) |
|:---:|:---:|
| 0.001 | 10.173 |
| 0.01 | 10.173 |
| 0.1 | 10.171 |
| **1.0** ⭐ | **10.168** |
| 10.0   | 10.168 |
| 100.0  | 10.186 |
| 1000.0 | 10.817 |

**Alpha óptimo: 1.0** — mínimo RMSE en validación cruzada.

> El RMSE es estable entre α=0.001 y α=10, lo que indica que el modelo no es altamente sensible a la regularización en este rango. El salto brusco en α=1000 confirma que una regularización excesiva perjudica significativamente el modelo.

---

## 📊 Evaluación Final del Modelo

### Métricas en el Conjunto de Test (1,372 registros nunca vistos)

<div align="center">

| Métrica | Train | Test | Interpretación |
|:---|:---:|:---:|:---|
| **RMSE** | 10.15 | **10.21** | Error promedio de ±10.21 puntos en escala 0–100 |
| **MAE** | — | **8.06** | El 50% de las predicciones tienen error < 8.06 pts |
| **R²** | 0.81 | **0.81** | Explica el 81% de la varianza del estrés |
| **Gap train→test** | — | **0.54%** | Sin overfitting ✅ (umbral < 15%) |
| **% predicciones ±10 pts** | — | **67.5%** | Dos tercios dentro del margen clínico |

</div>

### Análisis de Overfitting

```
RMSE Train: 10.15 pts
RMSE Test:  10.21 pts
Gap:        0.54%   ← Muy por debajo del umbral del 15%
```

Un gap tan pequeño confirma que el Pipeline (especialmente el Winsorizer y el alpha de regularización) controló efectivamente el overfitting.

### Análisis de Residuales

Los residuales (`y_real − y_predicho`) muestran un comportamiento deseable:

- **Media ≈ 0.08** — sin sesgo sistemático
- **Distribución normal** — residuales bien comportados
- **Patrón aleatorio** vs. predicción — sin estructura no capturada
- **Sesgo de regresión hacia la media:** el modelo sub-predice en valores extremos (estrés muy bajo o muy alto), efecto esperado en modelos lineales

### ¿Qué significa RMSE = 10.21 en la práctica?

```
El modelo predice el nivel de estrés con un error promedio de ±10.21 puntos.

Ejemplos concretos:
• Desarrollador con estrés real = 80 → Predicción: ~69 a 91
• Desarrollador con estrés real = 50 → Predicción: ~40 a 60
• Desarrollador con estrés real = 20 → Predicción: ~10 a 30

Para una herramienta de ALERTA TEMPRANA, este nivel de precisión es
suficiente para identificar desarrolladores en riesgo alto vs. riesgo bajo.
NO es suficiente para diagnóstico médico individual.
```

---

## 📈 CV R² por Fold

| Fold | R² Validación |
|:---:|:---:|
| 1 | 0.818 |
| 2 | 0.803 |
| 3 | 0.812 |
| 4 | 0.806 |
| 5 | 0.815 |
| **Promedio** | **0.811 ± 0.009** |

> La variación de R² entre folds es mínima (±0.009), confirmando la robustez y estabilidad del modelo.

---

<div align="center">

[← ⚙️ Pág 2 · Metodología](2-Metodología-y-Preprocesamiento) · **🤖 Pág 3** · [⚖️ Pág 4 · Equidad Algorítmica →](4-Equidad-Algorítmica)

</div>
