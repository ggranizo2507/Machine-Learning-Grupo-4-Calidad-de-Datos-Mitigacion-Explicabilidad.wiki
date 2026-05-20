# Explicabilidad (XAI)

## Resumen de Técnicas

| Técnica | Tipo | Exactitud | Cubre | Celda |
|---------|------|-----------|-------|-------|
| Coeficientes Ridge | Global | Exacta (modelo lineal) | Todo el dataset | 10 |
| Permutation Importance | Global | Empírica (30 rep.) | Todo el dataset | 10 |
| PDP | Global | Promedio marginal | Rango P5–P95 | 11 |
| SHAP | Global + Local | **Exacta** para Ridge | Cada instancia | 12 |
| LIME | Local | Aproximada (R² variable) | Vecindad local | 13 |

---

## 1. Coeficientes Ridge

Los coeficientes del modelo lineal revelan el efecto directo y lineal de cada variable sobre `stress_level`, en unidades estandarizadas (z-scores):

```
daily_work_hours  → +12.86  (cada σ adicional de horas sube 12.86 pts de estrés)
bugs_per_day      → +10.32
meetings_per_day  →  +7.34
sleep_hours       →  −5.43  (factor protector)
caffeine_intake   →  +4.48
screen_time       →  +3.21
exercise_hours    →  −2.93  (factor protector)
age               →  +0.20  (prácticamente nulo)
experience_years  →  −0.15  (prácticamente nulo)
```

---

## 2. Permutation Importance

Mide cuánto aumenta el RMSE cuando se baraja aleatoriamente cada variable (rompiendo su relación con el target). Con 30 repeticiones garantiza robustez estadística.

**Interpretación:** si una variable es importante, perder su información (barajar sus valores) empeora significativamente el modelo. Si no aporta, el RMSE no cambia.

---

## 3. Partial Dependence Plots (PDP)

Los PDP responden: *"¿Cómo cambia la predicción cuando varío una variable de su mínimo a su máximo, manteniendo el resto en su valor promedio?"*

**Diferencia clave con SHAP:**
- PDP muestra el efecto **promedio** sobre todo el dataset
- SHAP muestra el efecto para **cada instancia individual**

**Hallazgos principales:**
- `daily_work_hours`: pendiente positiva continua, sin umbral visible — cada hora extra suma
- `sleep_hours`: pendiente negativa clara en todo el rango — el sueño es el factor protector más consistente
- `bugs_per_day`: pendiente positiva — presión de calidad acumulativa
- `meetings_per_day`: pendiente positiva — interrupciones cognitivas continuadas

---

## 4. SHAP (Shapley Additive Explanations)

Para Ridge Regression, SHAP es **exacto matemáticamente**:

```python
SHAP_i = coef_i × x_i_escalado

# Verificación: sum(SHAP_values) + intercept = predicción
# Error máximo observado: 2.84 × 10⁻¹⁴ (precisión numérica de punto flotante)
```

### Ejemplo: Perfil de Alto Estrés (predicción = 82)

| Contribución | Variable | Valor |
|:---:|---------|------:|
| Valor base (media del dataset) | — | +53.6 |
| ↑ Aumenta | `daily_work_hours` (13h) | +22.8 |
| ↑ Aumenta | `bugs_per_day` (12/día) | +14.2 |
| ↑ Aumenta | `meetings_per_day` (6/día) | +8.1 |
| ↓ Reduce | `sleep_hours` (7h) | −9.4 |
| ↑ Aumenta | `caffeine_intake` | +3.2 |
| **Predicción final** | — | **82.0** |

**Lectura para RRHH:** El estrés alto de este desarrollador se explica principalmente por su carga de trabajo (13h + 12 bugs + 6 reuniones). El sueño lo protege parcialmente. **Intervención: revisar la carga asignada y reducir reuniones.**

---

## 5. LIME (Local Interpretable Model-agnostic Explanations)

LIME entrena un modelo lineal simple en la vecindad de cada predicción, aproximando el comportamiento del modelo real en esa zona local.

### Fidelidad Local

El R² local de LIME varía entre instancias:

| Rango R² local | Interpretación | Recomendación |
|---------------|---------------|---------------|
| > 0.85 | Alta fidelidad — explicación confiable | Usar directamente |
| 0.60 – 0.85 | Fidelidad moderada — orientativo | Contrastar con SHAP |
| < 0.60 | Baja fidelidad — zona compleja | Usar solo SHAP |

**Rango observado en la muestra de test:** R² entre 0.32 y 0.96.

> LIME complementa la explicación local del modelo. Su fidelidad puede variar según el caso, por lo que sus resultados se contrastan con SHAP, que reproduce exactamente la predicción del modelo lineal.

### Comparativa SHAP vs LIME

En casos de **alta fidelidad** LIME coincide con SHAP en la **dirección de impacto** de cada variable. En casos de **baja fidelidad**, SHAP es la referencia definitiva.

Esta comparativa valida la consistencia de ambas explicaciones y refuerza la confianza en el modelo.

---

## Jerarquía de Uso Recomendada

```
Para decisiones organizacionales:
  1. SHAP waterfall individual → ¿por qué este desarrollador?
  2. PDP → ¿qué pasa si cambia esta condición?
  3. Coeficientes → ¿cuál es el efecto general de cada variable?

Para auditoría técnica del modelo:
  1. Permutation Importance → ¿qué variables son realmente necesarias?
  2. SHAP global (beeswarm) → ¿el modelo aprende patrones coherentes?
  3. LIME fidelidad → ¿el modelo es localmente lineal en todo el espacio?
```
