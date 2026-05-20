# Metodología

## Flujo Obligatorio Anti-Leakage

El preprocesamiento sigue un orden estricto e irreversible. Ningún transformador aprende estadísticas del conjunto de test.

```
PASO 1 → Limpiar
PASO 2 → Eliminar Leakage
PASO 3 → Split TRAIN / TEST
PASO 4 → Imputar      (fit solo en train)
PASO 5 → Encoding     (no aplica — todas numéricas)
PASO 6 → Scaling      (fit solo en train)
```

---

## Pipeline Unificado

El mismo objeto `pipeline` se usa en **todos** los módulos del proyecto:

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer

numeric_transformer = Pipeline(steps=[
    ('winsor',  Winsorizer(lower=0.05, upper=0.95)),  # fit en train
    ('imputer', SimpleImputer(strategy='mean')),       # fit en train
    ('scaler',  StandardScaler())                      # fit en train
])

preprocessor = ColumnTransformer(transformers=[
    ('num', numeric_transformer, numeric_cols)
])

pipeline = Pipeline(steps=[
    ('preprocessor', preprocessor),
    ('model',        Ridge(alpha=1.0))
])
```

Este diseño garantiza que **no existe** `X_train_scaled`, `X_train_raw` ni versiones paralelas de los datos. Los folds de CV y GridSearch procesan los datos crudos internamente — sin leakage entre folds.

---

## Justificación del Winsorizer

| Decisión | Razón |
|----------|-------|
| P5–P95 (no IQR) | IQR recorta valores plausibles del dominio (14h trabajo, 4h sueño). P5–P95 es más conservador |
| Dentro del Pipeline | Los percentiles se aprenden de `X_train`, nunca de `X_test` |
| Antes de imputar | Reduce el impacto de outliers en el cálculo de la media de imputación |

---

## Justificación de la Imputación

Todas las variables tienen `|skewness| < 1.0` → distribuciones aproximadamente simétricas → **media** es el estimador de mínima varianza para MCAR.

| Variable | Skewness | Estrategia |
|----------|--------:|-----------|
| `daily_work_hours` | 0.01 | mean |
| `sleep_hours` | 0.00 | mean |
| `bugs_per_day` | 0.02 | mean |
| `meetings_per_day` | 0.01 | mean |
| `screen_time` | 0.02 | mean |
| (todas las demás) | < 0.5 | mean |

---

## Justificación del Scaler

`StandardScaler` (z-score normalization) porque:
- Ridge Regression es **sensible a la escala** — la regularización L2 penaliza coeficientes, y sin escalar las variables de mayor magnitud dominarían la penalización
- Las relaciones son principalmente lineales — no hay necesidad de preservar rangos (MinMaxScaler) ni resistencia extrema a outliers (RobustScaler, ya cubierta por el Winsorizer previo)

---

## Split Train / Test

```python
y_bins = pd.cut(y, bins=[0, 35, 70, 100],
                labels=["Bajo", "Medio", "Alto"],
                include_lowest=True)

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.20,
    random_state=42,
    stratify=y_bins      # garantiza representación de cada rango
)
```

| Conjunto | Registros | % |
|----------|----------:|--:|
| Train | 5,488 | 80% |
| Test | 1,372 | 20% |

La estratificación auxiliar por rangos del target garantiza que train y test tengan proporciones similares de desarrolladores en cada zona de estrés. No convierte el problema en clasificación — es solo una partición controlada.

---

## Selección del Modelo

**Ridge Regression** fue seleccionada porque:

1. Las relaciones en el dataset son principalmente lineales (`r = 0.60` para `daily_work_hours`)
2. La regularización L2 maneja la multicolinealidad residual entre variables correlacionadas
3. Los coeficientes son directamente interpretables — facilita toda la explicabilidad XAI
4. El GridSearchCV sobre `alpha` optimizó la regularización con `alpha = 1.0`

---

## Validación Cruzada y GridSearch

```python
cv = KFold(n_splits=5, shuffle=True, random_state=42)

# GridSearch sobre el Pipeline completo (sin leakage en folds)
param_grid = {'model__alpha': [0.001, 0.01, 0.1, 1.0, 10.0, 100.0, 1000.0]}

gs = GridSearchCV(pipeline, param_grid,
                  scoring='neg_root_mean_squared_error',
                  cv=cv, n_jobs=-1)
gs.fit(X_train, y_train)
```

**Por qué CV sobre el Pipeline (no sobre datos ya escalados):**  
Cada fold aplica winsorización, imputación y scaling solo sobre los datos de entrenamiento del fold. El fold de validación es transformado con los parámetros aprendidos del fold de entrenamiento — sin leakage.
