<div align="center">

# ⚙️ Página 2 · Metodología y Preprocesamiento

**Celda del notebook: 5**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← 📊 Pág 1](1-Descripción-del-Problema-y-Dataset) · **⚙️ Pág 2** · [🤖 Pág 3 →](3-Modelo-y-Evaluación)

---

## 📐 El Flujo Obligatorio

El preprocesamiento sigue un **orden estricto e inamovible** de 7 pasos. Alterar este orden introduce leakage estadístico o viola principios de validación cruzada correcta.

```
Dataset bruto (7,000 × 12)
        │
        ▼
┌─────────────────────────────────────────┐
│  PASO 1 · LIMPIAR                       │
│  Normalizar categorías de burnout_level │
│  (strip + capitalize)                   │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  PASO 2 · ELIMINAR LEAKAGE              │
│  drop burnout_level                     │
│  → Correlación 1.0 con el target        │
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
║  → Outliers plausibles del dominio      ║
║                                         ║
║  PASO 6 · SIMPLEIMPUTER (mean)          ║
║  → 140 nulos por columna (2%)           ║
║                                         ║
║  PASO 7 · STANDARDSCALER               ║
║  → Ridge sensible a la escala L2        ║
║                                         ║
║  MODELO · RIDGE REGRESSION              ║
║  → α optimizado con GridSearchCV        ║
╚═════════════════════════════════════════╝
```

> 💡 El mismo Pipeline se usa en **CV**, **GridSearch**, **evaluación**, **fairness**, **SHAP** y **LIME** — garantizando que no existe ninguna forma de leakage entre folds o entre train/test.

---

## 🔍 Justificación de Cada Decisión

### Paso 4 — Split 80% / 20% estratificado

**¿Por qué 80/20?**
Con 6,860 registros válidos:
- **Train:** 5,488 muestras — suficiente para ajuste robusto con CV 5-fold
- **Test:** 1,372 muestras — suficiente para estimación confiable de métricas

**¿Por qué estratificar?**
La estratificación se hace sobre rangos del target (`pd.cut` en Bajo/Medio/Alto). Garantiza que la distribución de estrés en train y test sea representativa del dataset completo.

```python
y_bins = pd.cut(y, bins=[0, 35, 70, 100],
                labels=["Bajo", "Medio", "Alto"],
                include_lowest=True)

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, random_state=42, stratify=y_bins
)
```

**Resultado:** Media y_train = 53.72 | Media y_test = 53.39 | Diferencia: 0.33 pts ✅

---

### Paso 5 — Winsorizer P5–P95 (custom transformer)

**¿Por qué Winsorizing y no eliminar outliers?**

Los valores extremos en este dataset son **plausibles en el dominio real**:
- Un desarrollador puede trabajar 14 horas por día (presión de entrega)
- Un desarrollador puede dormir 4 horas por noche (deuda de sueño acumulada)
- Eliminar estas filas eliminaría casos de alto riesgo — exactamente los que más importan

**¿Por qué P5–P95 y no IQR?**

| Criterio | IQR (P25−1.5×IQR) | P5–P95 |
|:---|:---:|:---:|
| Agresividad | Alta | **Conservadora** ✅ |
| Valores recortados | Más | Menos |
| Apropiado para dominio real | ❌ | ✅ |

**Implementación como sklearn transformer:**
```python
class Winsorizer(BaseEstimator, TransformerMixin):
    def fit(self, X, y=None):
        X_df = pd.DataFrame(X)
        self.lower_bounds_ = X_df.quantile(0.05)   # fit SOLO en train
        self.upper_bounds_ = X_df.quantile(0.95)   # fit SOLO en train
        return self

    def transform(self, X):
        return pd.DataFrame(X).clip(
            lower=self.lower_bounds_,
            upper=self.upper_bounds_,
            axis=1
        ).values
```

---

### Paso 6 — SimpleImputer (estrategia: mean)

**¿Por qué imputar por la media y no por la mediana?**

Para cada feature numérica se calculó el skewness (asimetría):

| Feature | Skewness | Estrategia |
|:---|:---:|:---:|
| `daily_work_hours` | ≈ 0 | mean ✅ |
| `sleep_hours` | ≈ 0 | mean ✅ |
| `bugs_per_day` | ≈ 0 | mean ✅ |
| `meetings_per_day` | ≈ 0 | mean ✅ |
| *(todas las features)* | \|skew\| < 1 | mean ✅ |

> Distribuciones simétricas (|skewness| < 1) → la **media** es el estimador de mínima varianza para datos MCAR.

---

### Paso 7 — StandardScaler

**¿Por qué escalar?**

Ridge Regression minimiza la función:

```
L(w) = ||y - Xw||² + α·||w||²
```

La penalización L2 (`α·||w||²`) afecta a todos los coeficientes por igual en **escala**, no en importancia real. Sin escalado, una variable como `caffeine_intake` (en mg, escala de cientos) dominaría la penalización sobre `sleep_hours` (en horas, escala de unidades), distorsionando el modelo aunque tengan importancias reales similares.

> El `StandardScaler` se ajusta (`fit`) **únicamente en `X_train`** — sus medias y desviaciones estándar se aplican luego a `X_test` sin re-aprender. Esto previene data leakage en la normalización.

---

### ¿Por qué Ridge Regression y no otro modelo?

| Criterio | Ridge | Random Forest | XGBoost | SVR |
|:---|:---:|:---:|:---:|:---:|
| Relaciones lineales (r=0.60) | ✅ Ideal | ✅ | ✅ | ✅ |
| Interpretabilidad directa | ✅ Coeficientes | ❌ | ❌ | ❌ |
| Manejo de multicolinealidad | ✅ L2 | ⚠️ | ⚠️ | ❌ |
| Explicabilidad SHAP exacta | ✅ | ✅ | ✅ | ❌ |
| Costo computacional | ✅ Bajo | ⚠️ | ⚠️ | ❌ Alto |
| GridSearch sobre 1 parámetro | ✅ Simple | ❌ Complejo | ❌ | ⚠️ |

Las correlaciones del dataset muestran relaciones **principalmente lineales** — la más fuerte es r=0.60 para `daily_work_hours`. Ridge es la elección óptima cuando las relaciones son lineales y se requiere interpretabilidad.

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
```

> **Un único objeto** — el mismo pipeline se pasa a `cross_validate`, `GridSearchCV`, `predict`, `fairlearn.MetricFrame`, `shap.LinearExplainer` y `lime.LimeTabularExplainer`. Esto garantiza que **todas las evaluaciones son sobre los mismos datos transformados de la misma forma**.

---

<div align="center">

[← 📊 Pág 1 · Descripción del Problema](1-Descripción-del-Problema-y-Dataset) · **⚙️ Pág 2** · [🤖 Pág 3 · Modelo y Evaluación →](3-Modelo-y-Evaluación)

</div>
