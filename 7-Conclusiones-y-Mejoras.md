<div align="center">

# ✅ Página 7 · Conclusiones y Mejoras

**Celdas del notebook: 18 y 19**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← 🧭 Pág 6](6-Reflexión-Ética) · **✅ Pág 7**

---

## 📋 Resumen Ejecutivo

### El Problema
Predecir el nivel de estrés (0–100) de un desarrollador a partir de métricas de comportamiento laboral.  
**Tipo:** Regresión supervisada · **Dataset:** 7,000 registros × 12 variables (sintético, Kaggle)

### El Flujo Aplicado

```
Limpiar → Eliminar leakage → Split 80/20 → Pipeline(Winsorizar + Imputar + Escalar) → Ridge (α=1.0)
```

### El Modelo Final

| Parámetro | Valor |
|:---|:---:|
| Algoritmo | Ridge Regression |
| Alpha óptimo | 1.0 (GridSearchCV 5-fold) |
| Variable más importante | `daily_work_hours` (27.1%) |
| Variables utilizadas | 10 (todas numéricas) |

---

## 🏆 Conclusiones

### Conclusión 1 — Rendimiento

> Ridge Regression con α=1.0 logra **R²=0.81** con **RMSE=10.21 pts**, superando al DummyRegressor (baseline) en un **56.5%**. El gap train→test de **0.54%** confirma que el modelo generaliza bien sin memorizar los datos de entrenamiento.

### Conclusión 2 — Estabilidad

> La validación cruzada 5-fold produce RMSE entre 10.03 y 10.31 (desviación estándar de ±0.11), confirmando que el modelo es estable y no dependiente de la partición específica de los datos.

### Conclusión 3 — Hallazgo Principal

> **El estrés del desarrollador es una función de sus condiciones laborales, no de su perfil demográfico.** La edad (r=0.007) y los años de experiencia (r=−0.020) tienen correlación prácticamente nula con el estrés, mientras que las horas de trabajo diario (r=0.601) son el predictor más fuerte.

> **Implicación:** La responsabilidad de intervención es de la organización, no del individuo.

### Conclusión 4 — Equidad

> El modelo es equitativo: **Δ RMSE < 1 punto** entre grupos de jornada laboral (Normal/Alta/Extrema) y entre grupos de edad (Junior/Mid/Senior). No existe discriminación sistemática en ninguna dimensión evaluada.

### Conclusión 5 — Explicabilidad

> Las 5 técnicas XAI aplicadas (Coeficientes Ridge, Permutation Importance, PDP, SHAP, LIME) **coinciden en el ranking** de las variables más importantes, validando que la interpretación refleja patrones reales y no artefactos metodológicos.

---

## 🚀 Consideraciones para Mejorar el Modelo

### Mejora 1 — Variables de Contexto Organizacional

**Limitación actual:** el modelo no conoce el entorno en el que trabaja el desarrollador.

**Variables a incorporar:**
- Tipo de proyecto: legacy vs. greenfield vs. mantenimiento
- Tamaño del equipo: trabajo en solitario vs. equipo grande
- Modalidad: remoto vs. presencial vs. híbrido
- Claridad de los requisitos del sprint o entrega

**Impacto esperado:** potencial reducción del RMSE del 19% de varianza no explicada actualmente.

---

### Mejora 2 — Dimensión Temporal

**Limitación actual:** Ridge Regression captura el estrés como una **medición puntual**. El burnout real es acumulativo.

**Modelos alternativos:**
- **LSTM:** captura dependencias temporales de largo plazo entre mediciones semanales
- **Prophet:** descompone tendencias y estacionalidad (¿el lunes hay más estrés que el viernes?)
- **Sliding window features:** semanas consecutivas de estrés creciente predicen mejor el burnout clínico

**Impacto esperado:** capturar patrones de deterioro progresivo que Ridge no puede detectar.

---

### Mejora 3 — Validación con Datos Reales

**Limitación actual:** el dataset es **sintético** (generado para Kaggle). Los patrones pueden no reflejar las distribuciones reales del mundo laboral.

**Pasos necesarios:**
1. Implementar encuestas de bienestar reales en una organización piloto
2. Recolectar métricas objetivas (commits con timestamp, horas en Jira, etc.)
3. Calibrar los umbrales Bajo/Medio/Alto con la percepción subjetiva real de los empleados
4. Validar que el RMSE obtenido en datos sintéticos se mantiene en datos reales

**Impacto esperado:** aumentar la validez de constructo del modelo — que lo que mide realmente coincida con el burnout percibido.

---

### Mejora 4 — Retroalimentación del Modelo en Producción

**Limitación actual:** un modelo estático en un entorno dinámico pierde precisión con el tiempo.

**Sistema de retroalimentación:**

```
RRHH interviene (intervención A)
        ↓
Semanas después: medir stress_level real del desarrollador
        ↓
¿Bajó? → Intervención A fue efectiva
        ↓
Registrar: (perfil, intervención, resultado)
        ↓
Reentrenar modelo cada 6 meses con este historial
        ↓
El modelo aprende qué intervenciones funcionan
```

**Impacto esperado:** el modelo evoluciona y mejora con el uso real, en lugar de degradarse.

---

## 📊 Cumplimiento de Rúbrica

| Criterio | Técnica / Evidencia | Celda | Estado |
|:---|:---|:---:|:---:|
| Carga y exploración del dataset | EDA completo, 7,000 registros | 3–4 | ✅ |
| Detección de leakage | `burnout_level` eliminada | 4 | ✅ |
| Flujo obligatorio | Pipeline unificado 7 pasos | 5 | ✅ |
| Modelo supervisado | Ridge Regression | 6 | ✅ |
| Validación cruzada | 5-fold, RMSE ± std | 6 | ✅ |
| GridSearchCV | α=1.0 óptimo | 6 | ✅ |
| Métricas de evaluación | RMSE=10.21, R²=0.81, MAE=8.06 | 7 | ✅ |
| Análisis de overfitting | Gap=0.54% | 7 | ✅ |
| Equidad algorítmica | MetricFrame, Δ RMSE < 1 pt | 8 | ✅ |
| Mitigación activa de sesgo | Ablación de `age` | 9 | ✅ |
| XAI — Coeficientes Ridge | Dirección e intensidad | 10 | ✅ |
| XAI — Permutation Importance | 30 repeticiones | 10 | ✅ |
| XAI — PDP | 4 variables principales | 11 | ✅ |
| XAI — SHAP | Global + 4 perfiles individuales | 12 | ✅ |
| XAI — LIME | Con análisis de fidelidad | 13 | ✅ |
| Comparación SHAP vs LIME | Tasa de acuerdo | 13 | ✅ |
| Predicción con perfiles nuevos | 5 perfiles sintéticos | 14 | ✅ |
| Riesgos éticos identificados | 5 riesgos + mapa visual | 17 | ✅ |
| Análisis de variable dominante | Goodhart's Law | 17 | ✅ |
| Escenario sin explicabilidad | Comparativa con/sin SHAP | 17 | ✅ |
| Reflexión ética completa | 3 preguntas respondidas | 17 | ✅ |
| Resumen ejecutivo | Todas las métricas | 18 | ✅ |
| Tabla de rúbrica | Ordenada por flujo | 19 | ✅ |

---

## 🔗 Referencias y Recursos

| Recurso | Enlace |
|:---|:---|
| Dataset original | [Kaggle — Developer Burnout Prediction](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) |
| Notebook en Colab | [Abrir en Google Colab](https://colab.research.google.com/github/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Calidad-de-Datos-Mitigacion-Explicabilidad_Grupo-4.ipynb) |
| Documentación SHAP | [shap.readthedocs.io](https://shap.readthedocs.io) |
| Documentación Fairlearn | [fairlearn.org](https://fairlearn.org) |
| Documentación LIME | [github.com/marcotcr/lime](https://github.com/marcotcr/lime) |
| LOPDP Ecuador | [Ley Orgánica de Protección de Datos](https://www.gob.ec/regulaciones/ley-organica-proteccion-datos-personales) |
| Ridge Regression — scikit-learn | [sklearn.linear_model.Ridge](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html) |

---

<div align="center">

[← 🧭 Pág 6 · Reflexión Ética](6-Reflexión-Ética) · **✅ Pág 7** · [🏠 Volver al Inicio](Home)

<br/><br/>

**Grupo 4 · UEES · Maestría en Inteligencia Artificial · Machine Learning · Mayo 2026**

*Eduardo Ceballos Jijón · Guillermo Granizo Veintimilla · José Ulloa Manzur · Christian Valle Maridueña*

</div>
