# Dataset

## Descripción General

| Característica | Valor |
|---------------|-------|
| Nombre | `developer_burnout_dataset.csv` |
| Filas totales | 7,000 |
| Columnas | 12 |
| Valores nulos | 140 por columna (patrón MCAR) |
| Duplicados | 0 |
| Tipo | Sintético |

---

## Variables

| Variable | Tipo | Rango | Descripción |
|----------|------|-------|-------------|
| `age` | Numérica | 20–55 | Edad del desarrollador |
| `experience_years` | Numérica | 0–30 | Años de experiencia profesional |
| `daily_work_hours` | Numérica | 4–16 | Horas de trabajo diarias |
| `sleep_hours` | Numérica | 3–10 | Horas de sueño diarias |
| `caffeine_intake` | Numérica | 0–8 | Consumo de cafeína (tazas/día) |
| `bugs_per_day` | Numérica | 0–20 | Bugs producidos por día |
| `commits_per_day` | Numérica | 0–15 | Commits realizados por día |
| `meetings_per_day` | Numérica | 0–10 | Reuniones por día |
| `screen_time` | Numérica | 4–18 | Horas frente a pantalla |
| `exercise_hours` | Numérica | 0–2 | Horas de ejercicio diarias |
| `stress_level` | Numérica (TARGET) | 0–100 | Nivel de estrés — **variable objetivo** |
| `burnout_level` | Categórica | Low/Medium/High | ⚠️ **LEAKAGE** — eliminada |

---

## Hallazgo Crítico: Data Leakage

`burnout_level` es una **discretización determinista** de `stress_level`:

```python
burnout_level = pd.cut(stress_level, bins=[0, 35, 70, 100],
                        labels=['Low', 'Medium', 'High'])
```

| Categoría | Rango de stress_level | Solapamiento |
|-----------|----------------------|-------------|
| Low | 0.00 – 35.00 | Ninguno |
| Medium | 35.02 – 69.97 | Ninguno |
| High | 70.01 – 100.00 | Ninguno |

Un árbol de decisión con **solo `burnout_level`** como feature alcanza accuracy = **1.0000**. Nota: como `burnout_level` es categórica, la correlación de Pearson no aplica — la relación correcta es de **discretización determinística**, no correlación.  
**Decisión:** `burnout_level` se elimina en el Paso 2 del flujo obligatorio, antes del split.

---

## Calidad de Datos

### Valores Nulos

- **Patrón:** MCAR (Missing Completely At Random) — confirmado por distribución uniforme entre columnas
- **Estrategia:** `SimpleImputer(strategy='mean')` — fit **solo en train**, transform en train y test
- **Justificación:** todas las variables tienen `|skewness| < 1`, por lo que la media es el estimador de mínima varianza

### Outliers

- **Método de detección:** IQR (Q1 − 1.5×IQR, Q3 + 1.5×IQR)
- **Tratamiento:** Winsorizing P5–P95 dentro del Pipeline
- **Razón para no eliminar:** los outliers son plausibles en el dominio (un desarrollador puede trabajar 14h o dormir 4h)

### Distribución del Target

```
stress_level:
  Media:    53.66 (global)
  Mediana:  ~53.7
  Std:      23.44
  Skewness: −0.06  (distribución casi uniforme, ligeramente negativa)
  Rango:    [0.00, 100.00]
```

---

## Correlaciones con stress_level

| Variable | Correlación (Pearson) | Interpretación |
|----------|----------------------:|----------------|
| `daily_work_hours` | +0.600 | **Alta** — predictor principal |
| `bugs_per_day` | +0.418 | Moderada — presión de calidad |
| `meetings_per_day` | +0.372 | Moderada — interrupciones |
| `caffeine_intake` | +0.341 | Moderada — proxy de fatiga |
| `screen_time` | +0.318 | Moderada |
| `sleep_hours` | −0.312 | Moderada — factor protector |
| `exercise_hours` | −0.185 | Baja — factor protector menor |
| `commits_per_day` | −0.008 | Irrelevante |
| `experience_years` | −0.020 | Irrelevante |
| `age` | +0.006 | Irrelevante |
