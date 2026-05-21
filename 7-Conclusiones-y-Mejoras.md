<div align="center">

# ✅ Página 7 · Conclusiones y Mejoras

**Celdas del notebook: 18 y 19**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← 🧭 Pág 6](6-Reflexion-Etica) · **✅ Pág 7**

---

## 📋 Resumen Ejecutivo

| Parámetro | Valor |
|:---|:---:|
| Algoritmo | Ridge Regression |
| Alpha óptimo | 1.0 (GridSearchCV 5-fold) |
| Post-proceso | `np.clip(predictions, 0, 100)` |
| Variable más importante | `daily_work_hours` (27.1% coef. / 35.2% perm. imp.) |
| Variables utilizadas | 10 (numéricas) |

---

## 🏆 Conclusiones

**Conclusión 1 — Rendimiento**
> Ridge Regression con α=1.0 logra **R²=0.81** con **RMSE=10.17 pts** y **MAE=7.99 pts**, superando al DummyRegressor en un **56.7%**. Valores calculados con `np.clip(0,100)` exactamente como el notebook.

**Conclusión 2 — Estabilidad**
> Gap train→test de **0.50%** — modelo sin overfitting, robusto y generalizable. CV 5-fold: RMSE=10.17 ± 0.11.

**Conclusión 3 — Hallazgo Principal**
> El estrés del desarrollador es función de sus **condiciones laborales, no de su perfil demográfico**. La edad (r=0.007) y los años de experiencia (r=−0.020) tienen correlación prácticamente nula, mientras que las horas de trabajo diario (r=0.601) son el predictor más fuerte.

**Conclusión 4 — Equidad**
> Δ RMSE ≈ **1.03 pts** entre grupos de jornada y **0.48 pts** entre grupos de edad — ambos menores al umbral de 3 puntos establecido. El modelo es equitativo en ambas dimensiones evaluadas.

**Conclusión 5 — Explicabilidad**
> Las 5 técnicas XAI coinciden en el ranking de variables. SHAP es exacto para Ridge. LIME tiene fidelidad variable (R² ≈ 0.07–0.59) y siempre se contrasta con SHAP.

---

## 🚀 Consideraciones para Mejorar el Modelo

### Mejora 1 — Variables de Contexto Organizacional
Tipo de proyecto, tamaño del equipo, modalidad de trabajo, claridad de requisitos. Podrían explicar parte del 19% de varianza no capturada actualmente.

### Mejora 2 — Dimensión Temporal
LSTM o Prophet para capturar estrés acumulado semana a semana — más predictivo del burnout real que una medición puntual.

### Mejora 3 — Validación con Datos Reales
El dataset es sintético (Kaggle). Necesario validar que R²=0.81 se mantiene con encuestas de bienestar real antes de cualquier despliegue.

### Mejora 4 — Retroalimentación en Producción
Registrar el resultado de cada intervención de RRHH y reentrenar cada 6 meses. Un modelo estático en un entorno dinámico pierde precisión inevitablemente.

---

## 📊 Cumplimiento de Rúbrica

| Criterio | Evidencia | Estado |
|:---|:---|:---:|
| Carga y exploración del dataset | EDA, 7,000 registros, correlaciones | ✅ |
| Detección de leakage | `burnout_level` eliminada (discretización determinística) | ✅ |
| Flujo obligatorio | Pipeline unificado + `np.clip` | ✅ |
| Modelo supervisado | Ridge Regression (α=1.0) | ✅ |
| Validación cruzada | 5-fold, RMSE=10.17 ± 0.11 | ✅ |
| GridSearchCV | α=1.0 óptimo | ✅ |
| Métricas de evaluación | RMSE=10.17, R²=0.81, MAE=7.99, Gap=0.50% | ✅ |
| Equidad algorítmica | MetricFrame, Δ ≈ 1.03 pts (< 3 pts) | ✅ |
| Mitigación activa | Ablación de `age` (ΔRMSE=−0.0035) | ✅ |
| XAI — Coeficientes Ridge | `daily_work_hours` = 27.1% | ✅ |
| XAI — Permutation Importance | ΔRMSE = +10.31 pts (35.2%) | ✅ |
| XAI — PDP | 4 variables, efecto lineal confirmado | ✅ |
| XAI — SHAP | Global + 4 perfiles individuales | ✅ |
| XAI — LIME | Con análisis de fidelidad (R²≈0.07–0.59) | ✅ |
| Riesgos éticos | 5 riesgos + mapa visual + LOPDP | ✅ |
| Reflexión crítica | 3 preguntas respondidas | ✅ |
| Resumen ejecutivo | Todas las métricas | ✅ |
| Tabla de rúbrica | Celda 19 | ✅ |

---

## 🔗 Referencias

| Recurso | Enlace |
|:---|:---|
| Dataset | [Kaggle — Developer Burnout Prediction](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) |
| Notebook | [Abrir en Google Colab](https://colab.research.google.com/github/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Calidad-de-Datos-Mitigacion-Explicabilidad_Grupo-4.ipynb) |
| SHAP | [shap.readthedocs.io](https://shap.readthedocs.io) |
| Fairlearn | [fairlearn.org](https://fairlearn.org) |
| LIME | [github.com/marcotcr/lime](https://github.com/marcotcr/lime) |
| LOPDP Ecuador | [gob.ec — Ley de Protección de Datos](https://www.gob.ec/regulaciones/ley-organica-proteccion-datos-personales) |

---

<div align="center">

[← 🧭 Pág 6 · Reflexión Ética](6-Reflexión-Ética) · **✅ Pág 7** · [🏠 Volver al Inicio](Home)

<br/><br/>

**Grupo 4 · UEES · Maestría en Inteligencia Artificial · Machine Learning · Mayo 2026**

*Eduardo Ceballos Jijón · Guillermo Granizo Veintimilla · José Ulloa Manzur · Christian Valle Maridueña*

</div>
