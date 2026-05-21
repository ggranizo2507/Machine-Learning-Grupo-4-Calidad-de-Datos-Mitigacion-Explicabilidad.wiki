<div align="center">

# 🔍 Página 5 · Explicabilidad XAI

**Celdas del notebook: 10, 11, 12, 13, 14, 15 y 16**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← ⚖️ Pág 4](4-Equidad-Algoritmica) · **🔍 Pág 5** · [🧭 Pág 6 →](6-Reflexion-Etica)

---

## ¿Por qué explicabilidad?

Un modelo que predice el nivel de estrés de una persona y cuya salida puede influir en decisiones de Recursos Humanos **no puede ser una caja negra**. La explicabilidad es:

- ✅ **Técnica:** permite verificar que el modelo aprende patrones reales, no ruido
- ✅ **Ética:** permite detectar sesgos ocultos y discriminación encubierta
- ✅ **Legal:** requerida por normativas como la LOPDP (Ecuador) y GDPR (Europa)
- ✅ **Práctica:** permite diseñar intervenciones específicas y accionables

Este proyecto aplica **5 técnicas XAI** con validación cruzada de consistencia.

---

## Técnica 1 — Coeficientes Ridge (Celda 10)

### ¿Qué son?

Los coeficientes de Ridge Regression son la forma más **directa e interpretable** de entender el modelo: cada coeficiente indica cuántos puntos cambia el estrés predicho por cada unidad estandarizada de la variable, manteniendo el resto constante.

### Resultados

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

### ¿Qué es?

La Permutation Importance mide el **impacto real en el RMSE** al permutar aleatoriamente los valores de cada variable. Si el RMSE aumenta mucho al permutar una variable, esa variable es importante. Si el RMSE no cambia, la variable no aporta.

A diferencia de los coeficientes, este método es **model-agnostic** y captura interacciones no lineales.

### Resultados (30 repeticiones)

| Variable | Incremento en RMSE² | Importancia relativa |
|:---|:---:|:---:|
| `daily_work_hours` | **316.87 ± 10.55** | **35.2%** |
| `bugs_per_day` | **240.64 ± 7.25** | 26.7% |
| `meetings_per_day` | **133.64 ± 5.07** | 14.8% |
| `sleep_hours` | **59.53 ± 3.56** | 6.6% |
| `caffeine_intake` | **41.95 ± 2.65** | 4.7% |
| `exercise_hours` | 16.01 ± 1.65 | 1.8% |
| `screen_time` | 3.14 ± 0.58 | 0.4% |
| `experience_years` | 0.13 ± 0.08 | ~0 |
| `commits_per_day` | 0.03 ± 0.03 | ~0 |
| `age` | −0.04 ± 0.13 | ~0 |

### Consistencia con Coeficientes Ridge

Ambas técnicas **coinciden en el ranking** (top 3: daily_work_hours → bugs_per_day → meetings_per_day), lo que valida que la interpretación no es un artefacto del método de análisis.

---

## Técnica 3 — Partial Dependence Plots — PDP (Celda 11)

### ¿Qué son?

Los PDP muestran la relación **marginal** entre una variable y el estrés predicho, manteniendo el resto de variables en sus valores promedio. Permiten visualizar si la relación es lineal, no lineal o tiene umbrales.

### Hallazgos Principales

| Variable | Tipo de relación | Interpretación |
|:---|:---:|:---|
| `daily_work_hours` | Lineal positiva | Cada hora adicional suma ~1.5 pts de estrés |
| `sleep_hours` | Lineal negativa | Cada hora adicional de sueño resta ~1.2 pts |
| `bugs_per_day` | Lineal positiva | Más bugs = más presión = más estrés |
| `meetings_per_day` | Lineal positiva | Interrupciones = carga cognitiva acumulada |

> 💡 Las relaciones lineales confirmadas por los PDP **justifican retroactivamente** la elección de Ridge Regression. Si hubiera relaciones no lineales importantes, necesitaríamos un modelo más complejo.

---

## Técnica 4 — SHAP (Shapley Values) (Celda 12)

### ¿Qué es SHAP?

SHAP (SHapley Additive exPlanations) distribuye la predicción del modelo entre todas las variables de forma **matemáticamente exacta**, basándose en la teoría de juegos cooperativos (valores de Shapley).

Para Ridge Regression, SHAP es **exacto** (no aproximado): la suma de todos los valores SHAP más el valor base iguala exactamente la predicción del modelo.

```
predicción = valor_base + SHAP(daily_work_hours) + SHAP(bugs_per_day) + ... + SHAP(age)
```

### Interpretación Global (Beeswarm Plot)

El beeswarm plot muestra para cada variable:
- **Eje X:** Valor SHAP (impacto positivo o negativo en la predicción)
- **Color:** Valor real de la variable (rojo = alto, azul = bajo)

Hallazgos del beeswarm:
- `daily_work_hours` **alto** (rojo) → SHAP **positivo alto** → más estrés
- `sleep_hours` **bajo** (azul) → SHAP **negativo** → más estrés
- `age` y `experience_years` → SHAP cerca de 0 → impacto mínimo

### Interpretación Individual (Waterfall Plot)

Ejemplo de un desarrollador con **estrés predicho: 85 pts** (alto riesgo):

```
Valor base:            53.7 pts  (media del target)
+ daily_work_hours:   +23.1 pts  (trabaja 13 h/día → muy sobre promedio)
+ bugs_per_day:       +18.8 pts  (12 bugs/día → presión de calidad alta)
+ meetings_per_day:    +9.2 pts  (8 reuniones/día → carga cognitiva)
+ caffeine_intake:     +4.1 pts  (consumo muy alto → señal de fatiga)
- sleep_hours:         −4.6 pts  (6 h/noche → algo por debajo del promedio)
- exercise_hours:      −3.1 pts  (hace algo de ejercicio → protector parcial)
+ (otros):             −15.2 pts
─────────────────────────────────
Predicción final:      ~85.0 pts ✅
```

> Esta transparencia convierte el modelo en una **herramienta accionable**: el equipo de RRHH sabe exactamente qué intervención diseñar — reducir horas de trabajo y bugs asignados, no cambiar quién es el desarrollador.

---

## Técnica 5 — LIME (Celda 13)

### ¿Qué es LIME?

LIME (Local Interpretable Model-agnostic Explanations) explica una **predicción individual** entrenando un modelo lineal simple en el vecindario de ese punto. Es especialmente útil para validar SHAP y para audiencias no técnicas.

### Análisis de Fidelidad

No todas las explicaciones LIME tienen la misma calidad. Se calcula el **R² local** para cada explicación:

| Nivel de Fidelidad | R² local | Interpretación |
|:---|:---:|:---|
| **Alta fidelidad** | R² > 0.80 | Explicación confiable |
| **Media fidelidad** | R² 0.60–0.80 | Explicación orientativa |
| **Baja fidelidad** | R² < 0.60 | Usar SHAP como referencia |

### Comparación SHAP vs. LIME

En casos de alta fidelidad (R² > 0.80), LIME y SHAP **coinciden en dirección** para las variables principales. Cuando LIME tiene baja fidelidad, **SHAP es la referencia definitiva** (ya que para Ridge es matemáticamente exacto).

```
Tasa de acuerdo SHAP ↔ LIME (dirección):
  - daily_work_hours: ✅ Acuerdo
  - bugs_per_day:     ✅ Acuerdo
  - sleep_hours:      ✅ Acuerdo
  - meetings_per_day: ✅ Acuerdo
```

---

## Predicción con Perfiles Nuevos (Celda 14)

El modelo fue probado con **5 perfiles sintéticos** que representan arquetipos reales de desarrolladores:

| Perfil | Descripción | Predicción | Riesgo |
|:---|:---|:---:|:---:|
| **Equilibrado** | 8h trabajo, 7h sueño, pocos bugs | ~35 pts | 🟢 Bajo |
| **Sobrecargado** | 12h trabajo, 5h sueño, muchos bugs | ~78 pts | 🔴 Alto |
| **Activo y descansado** | 9h trabajo, 8h sueño, ejercicio regular | ~30 pts | 🟢 Bajo |
| **Senior sin presión** | 8h trabajo, experiencia alta, pocas reuniones | ~32 pts | 🟢 Bajo |
| **Reuniones extremas** | 10 reuniones/día, alto consumo cafeína | ~72 pts | 🟠 Medio-Alto |

---

## Resumen de Consistencia XAI

| Variable | Coeficientes | Perm. Importance | SHAP global | LIME (alta fid.) |
|:---|:---:|:---:|:---:|:---:|
| `daily_work_hours` | #1 ✅ | #1 ✅ | #1 ✅ | #1 ✅ |
| `bugs_per_day` | #2 ✅ | #2 ✅ | #2 ✅ | #2 ✅ |
| `meetings_per_day` | #3 ✅ | #3 ✅ | #3 ✅ | #3 ✅ |
| `sleep_hours` | #4 ✅ | #4 ✅ | #4 ✅ | #4 ✅ |

> **Las 4 técnicas independientes coinciden en el ranking de las variables más importantes.** Esto es evidencia sólida de que la interpretación refleja patrones reales del dato y no artefactos del método.

---

<div align="center">

[← ⚖️ Pág 4 · Equidad Algorítmica](4-Equidad-Algoritmica) · **🔍 Pág 5** · [🧭 Pág 6 · Reflexión Ética →](6-Reflexion-Etica)

</div>
