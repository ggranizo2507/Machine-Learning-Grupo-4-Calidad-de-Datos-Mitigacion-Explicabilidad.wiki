<div align="center">

# ⚙️ Página 2 · Metodología y Preprocesamiento

**Celda del notebook: 5**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← 📊 Pág 1](1-Descripción-del-Problema-y-Dataset) · **⚙️ Pág 2** · [🤖 Pág 3 →](3-Modelo-y-Evaluación)

---

## 📐 El Flujo Obligatorio

```
Dataset bruto (7,000 × 12 columnas)
        │
        ▼
┌─────────────────────────────────────────┐
│  PASO 1 · LIMPIAR                       │
│  Normalizar burnout_level               │
│  (.strip().capitalize())                │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  PASO 2 · ELIMINAR LEAKAGE              │
│  drop burnout_level                     │
│  → Discretización determinística        │
│    del target — leakage perfecto        │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  PASO 3 · ELIMINAR NULOS DEL TARGET     │
│  140 filas con stress_level = NaN       │
│  → 6,860 registros válidos              │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  PASO 4 · SPLIT TRAIN / TEST            │
│  80% train (5,488) / 20% test (1,372)   │
│  Estratificado por rango de estrés      │
└───────────────┬─────────────────────────┘
                │
                ▼
┌═════════════════════════════════════════╗
║  PIPELINE UNIFICADO (fit solo en train) ║
║                                         ║
║  PASO 5 · WINSORIZER P5–P95             ║
║  PASO 6 · SIMPLEIMPUTER (mean)          ║
║  PASO 7 · STANDARDSCALER               ║
║  MODELO · RIDGE (α=1.0)                 ║
╚════════════════════╤════════════════════╝
                     │
                     ▼
┌─────────────────────────────────────────┐
│  PASO 8 · np.clip(predictions, 0, 100)  │
│  Post-proceso sobre las predicciones    │
│  Ridge predijo valores fuera de rango:  │
│   4 predicciones < 0 (mín: −3.94)      │
│  15 predicciones > 100 (máx: 120.18)   │
│  → 19 total recortados al rango válido  │
└─────────────────────────────────────────┘
```

> 💡 El `np.clip` no forma parte del Pipeline (no aprende de los datos de train) — es un paso de post-proceso que garantiza predicciones físicamente válidas. Es estándar en regresión sobre variables acotadas.

---

## 🔍 Justificación de Cada Decisión

### Paso 2 — Eliminar `burnout_level` (leakage)

`burnout_level` **no es una variable correlacionada** con el target — es una **función matemática determinística** del mismo:

```
Low    → stress_level ∈ [0.00,  35.00]   (sin solapamiento)
Medium → stress_level ∈ [35.02, 69.97]   (sin solapamiento)
High   → stress_level ∈ [70.01, 100.00]  (sin solapamiento)
```

Conocer el bucket te permite acotar el valor de `stress_level` sin ningún error. Esto genera **leakage perfecto** — el modelo "haría trampa" aprendiendo la respuesta disfrazada. Se elimina antes de cualquier otro paso.

---

### Paso 4 — Split 80% / 20% estratificado

Con 6,860 registros válidos: **5,488 train** y **1,372 test**.

La estratificación sobre rangos del target (Bajo/Medio/Alto) garantiza que la distribución de estrés en train y test sea representativa del dataset completo:

- Media y_train: 53.72 pts
- Media y_test: 53.39 pts
- Diferencia: 0.33 pts ✅

---

### Paso 5 — Winsorizer P5–P95

Los valores extremos en este dataset son **plausibles en el dominio real** (un developer puede trabajar 14h o dormir 4h sin que sea error de medición). P5–P95 es más conservador que IQR y se encapsula en el Pipeline para que los percentiles se calculen **solo en X_train**.

---

### Paso 6 — SimpleImputer (mean)

Todas las features tienen |skewness| < 1 → distribuciones simétricas → la **media** es el estimador de mínima varianza para datos MCAR. 140 nulos por columna (2%).

---

### Paso 7 — StandardScaler

Ridge penaliza en escala L2. Sin escalado, variables en escalas grandes (caffeine en mg) dominarían la penalización sobre variables en escalas pequeñas (sleep en horas). El scaler se ajusta solo en X_train.

---

### Paso 8 — np.clip(0, 100)

Ridge Regression es un modelo lineal no acotado — puede predecir valores fuera del rango físico del target. En el conjunto de test se produjeron **19 predicciones fuera de rango**:

| Tipo | Cantidad | Ejemplo extremo |
|:---|:---:|:---:|
| Predicciones < 0 | 4 | −3.94 pts |
| Predicciones > 100 | 15 | 120.18 pts |

El `np.clip(predictions, 0, 100)` corrige estos casos al rango válido. Esto mejora ligeramente las métricas:

| Métrica | Sin clip | Con clip (notebook) |
|:---|:---:|:---:|
| RMSE | 10.2065 | **10.1665** |
| MAE | 8.0582 | **7.9933** |
| R² | 0.8106 | **0.8121** |
| Gap | 0.54% | **0.50%** |

---

### ¿Por qué Ridge y no otro modelo?

| Criterio | Ridge | Random Forest | XGBoost |
|:---|:---:|:---:|:---:|
| Relaciones lineales (r=0.60) | ✅ Ideal | ✅ | ✅ |
| Interpretabilidad directa | ✅ Coeficientes | ❌ | ❌ |
| Multicolinealidad (L2) | ✅ | ⚠️ | ⚠️ |
| GridSearch simple (1 param) | ✅ | ❌ Complejo | ❌ |
| SHAP exacto | ✅ | ✅ | ✅ |

---

## 📦 El Pipeline Completo

```python
numeric_transformer = Pipeline(steps=[
    ('winsor',  Winsorizer(lower=0.05, upper=0.95)),
    ('imputer', SimpleImputer(strategy='mean')),
    ('scaler',  StandardScaler())
])

preprocessor = ColumnTransformer(transformers=[
    ('num', numeric_transformer, numeric_cols)
])

pipeline = Pipeline(steps=[
    ('preprocessor', preprocessor),
    ('model',        Ridge())
])

# Predicción final (post-proceso):
y_pred = np.clip(pipeline.predict(X_test), 0, 100)
```

---

<div align="center">

[← 📊 Pág 1 · Descripción del Problema](1-Descripción-del-Problema-y-Dataset) · **⚙️ Pág 2** · [🤖 Pág 3 · Modelo y Evaluación →](3-Modelo-y-Evaluación)

</div>
