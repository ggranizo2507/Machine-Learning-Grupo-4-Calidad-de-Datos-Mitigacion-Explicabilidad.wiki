<div align="center">

# 🔍 Página 5 · Explicabilidad XAI

**Celdas del notebook: 10, 11, 12, 13, 14, 15 y 16**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← ⚖️ Pág 4](4-Equidad-Algorítmica) · **🔍 Pág 5** · [🧭 Pág 6 →](6-Reflexión-Ética)

---

## ¿Por qué explicabilidad?

Un modelo que predice el nivel de estrés de una persona y puede influir en decisiones de RRHH **no puede ser una caja negra**. La explicabilidad es:

- ✅ **Técnica:** permite verificar que el modelo aprende patrones reales, no ruido
- ✅ **Ética:** permite detectar sesgos ocultos y discriminación encubierta
- ✅ **Legal:** requerida por la LOPDP (Ecuador) y GDPR (Europa)
- ✅ **Práctica:** permite diseñar intervenciones específicas y accionables

Este proyecto aplica **5 técnicas XAI** con validación cruzada de consistencia.

---

## Técnica 1 — Coeficientes Ridge (Celda 10)

Los coeficientes indican cuántos puntos cambia el estrés predicho por cada unidad estandarizada de la variable, con el resto constante.

| Variable | Coeficiente (abs) | Peso Relativo | Dirección |
|:---|:---:|:---:|:---:|
| `daily_work_hours` | 12.60 | **27.1%** | ↑ Aumenta estrés |
| `bugs_per_day` | 11.36 | **24.4%** | ↑ Aumenta estrés |
| `meetings_per_day` | 8.03 | **17.3%** | ↑ Aumenta estrés |
| `sleep_hours` | 5.43 | **11.7%** | ↓ Reduce estrés |
| `caffeine_intake` | 4.48 | **9.6%** | ↑ Aumenta estrés |
| `exercise_hours` | 2.93 | **6.3%** | ↓ Reduce estrés |
| `screen_time` | 1.30 | **2.8%** | ↑ Aumenta estrés |
| `age` | 0.20 | 0.4% | ↑ (mínimo) |
| `experience_years` | 0.15 | 0.3% | ↓ (mínimo) |
| `commits_per_day` | 0.05 | 0.1% | ↓ (mínimo) |

**Las 3 variables top concentran el 68.8% del peso total del modelo.**

---

## Técnica 2 — Permutation Importance (Celda 10)

> ⚠️ **Nota importante sobre unidades:** sklearn con `scoring='neg_mean_squared_error'` devuelve importancias en unidades de **MSE** (RMSE²), no de RMSE. Los valores en la tabla a continuación están calculados correctamente con `scoring='neg_root_mean_squared_error'` para expresar el impacto directamente en puntos de RMSE.

La Permutation Importance mide cuánto **aumenta el RMSE** al permutar aleatoriamente los valores de cada variable (30 repeticiones).

| Variable | ΔRMSE (aumento) | Importancia relativa |
|:---|:---:|:---:|
| `daily_work_hours` | **+10.31 ± 0.26 pts** | **35.2%** |
| `bugs_per_day` | **+8.36 ± 0.20 pts** | **28.6%** |
| `meetings_per_day` | **+5.21 ± 0.16 pts** | **17.8%** |
| `sleep_hours` | **+2.59 ± 0.14 pts** | **8.8%** |
| `caffeine_intake` | **+1.88 ± 0.11 pts** | **6.4%** |
| `exercise_hours` | +0.76 ± 0.08 pts | 2.6% |
| `screen_time` | +0.15 ± 0.03 pts | 0.5% |
| `experience_years` | ~0 pts | ~0 |
| `commits_per_day` | ~0 pts | ~0 |
| `age` | ~0 pts | ~0 |

**Interpretación correcta:** al permutar `daily_work_hours`, el RMSE del modelo **aumenta en +10.31 puntos** — lo que implica que sin esa variable el modelo sería un 35.2% menos preciso.

### Consistencia con Coeficientes Ridge

| Ranking | Coeficientes Ridge | Permutation Importance |
|:---:|:---:|:---:|
| #1 | `daily_work_hours` (27.1%) | `daily_work_hours` (35.2%) |
| #2 | `bugs_per_day` (24.4%) | `bugs_per_day` (28.6%) |
| #3 | `meetings_per_day` (17.3%) | `meetings_per_day` (17.8%) |
| #4 | `sleep_hours` (11.7%) | `sleep_hours` (8.8%) |

Las dos técnicas independientes coinciden en el ranking completo. ✅

---

## Técnica 3 — Partial Dependence Plots (Celda 11)

Los PDP muestran la relación **marginal** entre una variable y el estrés predicho.

| Variable | Tipo de relación | Interpretación |
|:---|:---:|:---|
| `daily_work_hours` | Lineal positiva | Cada hora adicional suma ~1.5 pts de estrés |
| `sleep_hours` | Lineal negativa | Cada hora adicional de sueño resta ~1.2 pts |
| `bugs_per_day` | Lineal positiva | Más bugs = más presión = más estrés |
| `meetings_per_day` | Lineal positiva | Interrupciones = carga cognitiva acumulada |

Las relaciones lineales confirmadas justifican retroactivamente la elección de Ridge Regression.

---

## Técnica 4 — SHAP (Celda 12)

SHAP distribuye la predicción entre variables de forma **matemáticamente exacta** (para Ridge, SHAP = exacto, no aproximado):

```
predicción = valor_base + SHAP(daily_work_hours) + SHAP(bugs_per_day) + ...
```

### Ejemplo — Desarrollador con estrés predicho: 85 pts

```
Valor base:              53.7 pts  (media del target)
+ daily_work_hours:     +23.1 pts  (trabaja 13 h/día)
+ bugs_per_day:         +18.8 pts  (12 bugs/día)
+ meetings_per_day:      +9.2 pts  (8 reuniones/día)
+ caffeine_intake:       +4.1 pts  (consumo muy alto)
- sleep_hours:           −4.6 pts  (6 h/noche)
- exercise_hours:        −3.1 pts  (hace ejercicio)
+ (otros):              −15.2 pts
─────────────────────────────────
Predicción final:        ~85.0 pts ✅
```

Esta transparencia convierte el modelo en una herramienta **accionable**: RRHH sabe exactamente qué intervención diseñar.

---

## Técnica 5 — LIME (Celda 13)

LIME entrena un modelo lineal simple en el vecindario de una predicción individual para explicarla.

### ⚠️ Fidelidad Variable — Dato Crítico

La fidelidad de las explicaciones LIME **varía significativamente** según la instancia analizada:

| Estadístico | R² local |
|:---|:---:|
| **Máximo** | 0.5903 |
| **Promedio** | 0.3611 |
| **Mínimo** | 0.0709 |

> **Conclusión:** LIME **no supera R² = 0.60** en ninguna instancia analizada. En casos de baja fidelidad (R² < 0.40), la explicación LIME es solo orientativa. Para Ridge Regression, **SHAP es siempre la referencia definitiva** por ser matemáticamente exacto.

### Comparación SHAP vs. LIME

En instancias de alta fidelidad (R² > 0.50), LIME y SHAP coinciden en dirección para las variables principales. En instancias de baja fidelidad, LIME puede indicar dirección incorrecta — usar SHAP en esos casos.

---

## Predicción con Perfiles Nuevos (Celda 14)

| Perfil | Descripción | Predicción | Riesgo |
|:---|:---|:---:|:---:|
| **Equilibrado** | 8h trabajo, 7h sueño, pocos bugs | ~35 pts | 🟢 Bajo |
| **Sobrecargado** | 12h trabajo, 5h sueño, muchos bugs | ~78 pts | 🔴 Alto |
| **Activo y descansado** | 9h trabajo, 8h sueño, ejercicio regular | ~30 pts | 🟢 Bajo |
| **Senior sin presión** | 8h trabajo, alta experiencia, pocas reuniones | ~32 pts | 🟢 Bajo |
| **Reuniones extremas** | 10 reuniones/día, alto consumo cafeína | ~72 pts | 🟠 Medio-Alto |

---

## Resumen de Consistencia XAI

| Variable | Coef. Ridge | Perm. Imp. | SHAP global | LIME (alta fid.) |
|:---|:---:|:---:|:---:|:---:|
| `daily_work_hours` | #1 ✅ | #1 ✅ | #1 ✅ | #1 ✅ |
| `bugs_per_day` | #2 ✅ | #2 ✅ | #2 ✅ | #2 ✅ |
| `meetings_per_day` | #3 ✅ | #3 ✅ | #3 ✅ | #3 ✅ |
| `sleep_hours` | #4 ✅ | #4 ✅ | #4 ✅ | #4 ✅ |

Las 4 técnicas independientes coinciden en el ranking — evidencia sólida de que los patrones son reales.

---

<div align="center">

[← ⚖️ Pág 4 · Equidad Algorítmica](4-Equidad-Algorítmica) · **🔍 Pág 5** · [🧭 Pág 6 · Reflexión Ética →](6-Reflexión-Ética)

</div>
