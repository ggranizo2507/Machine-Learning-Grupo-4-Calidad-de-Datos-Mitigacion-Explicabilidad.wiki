<div align="center">

# 📊 Página 1 · Descripción del Problema y Dataset

**Celdas del notebook: 3 y 4**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · **📊 Pág 1** · [⚙️ Pág 2 →](2-Metodologia-y-Preprocesamiento)

---

## 🔥 El Problema: ¿Qué es el Burnout en Desarrolladores?

El **burnout laboral** es un síndrome de agotamiento crónico causado por el estrés acumulado en el trabajo. En el sector de desarrollo de software, este fenómeno es especialmente crítico:

- El burnout afecta de forma significativa a una proporción importante de la comunidad de desarrolladores a nivel global
- Su detección tardía genera **rotación de personal**, **errores críticos en producción** y **daños a la salud mental**
- Las organizaciones pierden talento valioso y productividad antes de reconocer el problema

### ¿Por qué predecirlo con Machine Learning?

Un modelo predictivo permite **anticipar el riesgo** antes de que el burnout sea severo, habilitando intervenciones tempranas (redistribución de carga, apoyo psicológico, ajuste de jornada) en lugar de reacciones tardías.

> **Tipo de problema:** Regresión supervisada  
> **Variable objetivo:** `stress_level` — escala continua de **0 a 100**  
> **Interpretación:** 0 = sin estrés · 50 = estrés moderado · 100 = burnout severo

---

## 📦 El Dataset

| Característica | Detalle |
|:---|:---|
| **Fuente** | [Kaggle — Developer Burnout Prediction Dataset](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) |
| **Registros** | 7,000 filas |
| **Variables** | 12 columnas |
| **Variable objetivo** | `stress_level` (continua, 0–100) |
| **Celda del notebook** | Celda 3 |

### Variables del Dataset

| Variable | Tipo | Descripción |
|:---|:---:|:---|
| `age` | Numérica | Edad del desarrollador (años) |
| `experience_years` | Numérica | Años de experiencia laboral |
| `daily_work_hours` | Numérica | Horas de trabajo diario |
| `sleep_hours` | Numérica | Horas de sueño por noche |
| `caffeine_intake` | Numérica | Consumo diario de cafeína (mg) |
| `bugs_per_day` | Numérica | Bugs reportados/producidos por día |
| `commits_per_day` | Numérica | Commits realizados por día |
| `meetings_per_day` | Numérica | Reuniones diarias |
| `screen_time` | Numérica | Horas frente a la pantalla |
| `exercise_hours` | Numérica | Horas de ejercicio por semana |
| `stress_level` | **Target** | Nivel de estrés (0–100) |
| `burnout_level` | Categórica | Low / Medium / High ⚠️ *Ver leakage* |

---

## 🔍 Exploración y Calidad de Datos (EDA)

### 4.1 Distribución del Target: `stress_level`

El análisis del target confirmó que el problema es de **regresión** (variable continua, no clasificación):

| Estadístico | Valor |
|:---|:---:|
| Media | **53.65** |
| Mediana | **53.80** |
| Desviación estándar | **23.45** |
| Rango | **[0.0, 100.0]** |
| Skewness | **−0.062** ≈ simétrico |
| Valores únicos | Continuos → **REGRESIÓN** ✅ |

> 💡 La distribución es prácticamente simétrica (skewness ≈ 0), lo que valida el uso de la **media** como estadístico de imputación y confirma que no se necesita transformación logarítmica del target.

### 4.2 Valores Nulos

```
Todas las columnas tienen exactamente 140 nulos (2.0%)
Distribución: MCAR (Missing Completely At Random)
→ Filas con algún nulo: 1,510 de 7,000
→ Filas completamente nulas: 0
```

**Decisión:** Imputar por columna dentro del Pipeline (después del split), nunca eliminar filas. Los nulos del target (`stress_level`) sí se eliminan — no podemos imputar lo que queremos predecir.

### 4.3 Duplicados

```
Filas duplicadas: 0 ✅
```

### 4.4 Correlaciones con `stress_level`

| Variable | Correlación (r) | Dirección |
|:---|:---:|:---|
| `daily_work_hours` | **+0.601** | ↑ Más horas → más estrés |
| `screen_time` | **+0.549** | ↑ Más pantalla → más estrés |
| `bugs_per_day` | **+0.492** | ↑ Más bugs → más estrés |
| `meetings_per_day` | **+0.351** | ↑ Más reuniones → más estrés |
| `caffeine_intake` | **+0.200** | ↑ Más cafeína → más estrés |
| `age` | **+0.007** | Prácticamente nula |
| `commits_per_day` | **−0.008** | Prácticamente nula |
| `experience_years` | **−0.020** | Prácticamente nula |
| `exercise_hours` | **−0.105** | ↓ Más ejercicio → menos estrés |
| `sleep_hours` | **−0.250** | ↓ Más sueño → menos estrés |

> 💡 **Hallazgo clave:** La edad y los años de experiencia tienen correlación prácticamente **nula** con el estrés. El burnout no es una cuestión de perfil demográfico, sino de condiciones de trabajo.

### 4.5 Detección de Outliers (IQR)

Se detectaron valores extremos en varias columnas (ej. desarrolladores que trabajan 14 h o duermen 4 h). Estos son **plausibles en el dominio real** — no son errores de medición.

**Decisión:** Aplicar **Winsorizing P5–P95** dentro del Pipeline, más conservador que eliminar filas.

---

## 🚨 Data Leakage Detectado: `burnout_level`

Esta fue la **decisión más crítica** del análisis exploratorio.

### ¿Qué es Data Leakage?

Cuando una variable predictora contiene información del target de forma encubierta, el modelo aprende a "hacer trampa" — obtiene métricas perfectas en entrenamiento pero falla completamente en producción.

### El Problema con `burnout_level`

```
burnout_level es una discretización DETERMINISTA de stress_level:

  Low    → stress_level ∈ [0.00,  35.00]   sin solapamiento
  Medium → stress_level ∈ [35.02, 69.97]   sin solapamiento
  High   → stress_level ∈ [70.01, 100.00]  sin solapamiento

Correlación efectiva con el target: 1.0
```

Incluir `burnout_level` como feature equivale a **entrenar el modelo con la respuesta disfrazada**.

**Decisión:** `burnout_level` se elimina en el **Paso 1** del flujo obligatorio, antes de cualquier transformación. ✅

---

## ✅ Checklist de Calidad de Datos

| Aspecto | Estado | Acción |
|:---|:---:|:---|
| Valores nulos (2% por columna) | ⚠️ | Imputar por media — dentro del Pipeline |
| Nulos en target | ⚠️ | Eliminar 140 filas antes del split |
| Filas duplicadas | ✅ | Ninguna — sin acción necesaria |
| Categorías de `burnout_level` | ⚠️ | Normalizar con `.strip().capitalize()` |
| Data leakage (`burnout_level`) | 🚫 | **Eliminar** antes de cualquier paso |
| Outliers plausibles del dominio | ⚠️ | Winsorizing P5–P95 en Pipeline |
| Distribución simétrica del target | ✅ | No requiere transformación |

---

<div align="center">

[🏠 Inicio](Home) · **📊 Pág 1** · [⚙️ Pág 2 · Metodología y Preprocesamiento →](2-Metodologia-y-Preprocesamiento)

</div>
