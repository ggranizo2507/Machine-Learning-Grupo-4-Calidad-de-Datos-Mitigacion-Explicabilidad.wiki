<div align="center">

# 🧭 Página 6 · Reflexión Ética

**Celda del notebook: 17**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← 🔍 Pág 5](5-Explicabilidad-XAI) · **🧭 Pág 6** · [✅ Pág 7 →](7-Conclusiones-y-Mejoras)

---

## 💡 Reflexión 1: ¿Qué aprendizaje desarrolló el modelo sobre cómo toma decisiones?

El hallazgo más significativo del análisis de explicabilidad es que el modelo aprendió que el estrés del desarrollador es principalmente una función de sus **condiciones de trabajo actuales**, no de quién es como persona.

### Lo que SÍ importa (según el modelo)

| Variable | Correlación | Peso en el modelo | Mensaje |
|:---|:---:|:---:|:---|
| `daily_work_hours` | r = 0.601 | 27.1% | Jornadas largas → estrés |
| `bugs_per_day` | r = 0.492 | 24.4% | Presión de calidad → estrés |
| `meetings_per_day` | r = 0.351 | 17.3% | Interrupciones → carga cognitiva |
| `sleep_hours` | r = −0.250 | 11.7% | Sueño → protector del estrés |
| `caffeine_intake` | r = 0.200 | 9.6% | Proxy indirecto de fatiga |

### Lo que NO importa (según el modelo)

| Variable | Correlación | Peso en el modelo |
|:---|:---:|:---:|
| `age` | r = 0.007 | **0.4%** |
| `experience_years` | r = −0.020 | **0.3%** |
| `commits_per_day` | r = −0.008 | **0.1%** |

### Implicación para la práctica

> Un desarrollador **senior con 15 años de experiencia** puede tener estrés **BAJO** si trabaja jornadas razonables y duerme suficiente.  
> Un desarrollador **junior** puede tener estrés **ALTO** si está sobrecargado, independientemente de su edad.

Esto coloca la **responsabilidad de intervención en la organización**, no en el individuo. El burnout no es una debilidad personal — es una consecuencia organizacional.

---

## ⚠️ Reflexión 2: ¿Hay alguna variable con peso excesivo?

### Análisis de Dominancia

`daily_work_hours` es claramente la variable más importante, pero ¿tiene un peso **excesivo**?

| Técnica | Peso de daily_work_hours | Peso de las 3 top variables |
|:---|:---:|:---:|
| Coeficientes Ridge | 27.1% | 68.8% |
| Permutation Importance | 35.2% | 76.7% |

### ¿Concentración excesiva?

Un peso uniforme hipotético sería 10% por variable (100%/10 variables). Con 27.1%, `daily_work_hours` tiene ~2.7 veces el peso uniforme — dominante pero **no monopolizador**.

La distribución puede considerarse razonable: el modelo no concentra toda la decisión en una sola variable, sino que distribuye el peso entre 5–6 variables con contribución significativa.

### El Riesgo de Goodhart's Law

> *"Cuando una medida se convierte en un objetivo, deja de ser una buena medida."*
> — Charles Goodhart

Si los desarrolladores saben que `daily_work_hours` es la variable más importante del modelo:

```
Escenario de manipulación:
  → Desarrollador registra 8h de trabajo en el sistema
  → Sistema predice estrés moderado
  → En realidad trabaja 12h desde casa sin registrar
  → El modelo da una falsa sensación de seguridad
```

**Mitigación:** usar métricas objetivas y verificables (commits con timestamp, tiempo en herramientas de gestión), no solo datos auto-reportados.

---

## 🚫 Reflexión 3: ¿Qué pasaría si este modelo se implementa sin explicabilidad?

### Comparativa: Con vs. Sin Explicabilidad

| Situación | SIN Explicabilidad | CON Explicabilidad (SHAP) |
|:---|:---|:---|
| El modelo predice estrés alto | "El modelo dice: estrés alto." | "+23 pts: trabaja 13h/día | +19 pts: 12 bugs/día | −4 pts: hace ejercicio" |
| ¿Por qué? | ❌ Desconocido | ✅ Razón exacta y accionable |
| ¿Es justo? | ❌ No se puede verificar | ✅ Auditable variable por variable |
| ¿Hay sesgo? | ❌ No se puede detectar | ✅ Detectable con análisis de SHAP por grupo |
| ¿Se puede apelar? | ❌ No hay base | ✅ El empleado puede contestar cada factor |
| ¿Qué se interviene? | ❌ No se sabe qué cambiar | ✅ Reducir horas y bugs asignados |

### Consecuencias concretas de operar sin explicabilidad

**1. Pérdida de confianza**  
Los empleados no confían en un sistema que no puede explicar sus decisiones. La resistencia al sistema crece y los datos se vuelven menos confiables (comportamiento estratégico).

**2. Discriminación oculta**  
Sin auditoría de las decisiones individuales, un modelo puede discriminar sistemáticamente a un grupo sin que nadie lo detecte hasta que el daño sea extenso.

**3. Riesgo legal — LOPDP Ecuador**  
La Ley Orgánica de Protección de Datos Personales (LOPDP) en Ecuador exige:
- Transparencia en el tratamiento automatizado de datos
- Trazabilidad de las decisiones que afectan a personas
- Derecho del titular a conocer la lógica del tratamiento automatizado

Un sistema sin explicabilidad podría incumplir estos principios, exponiendo a la organización a sanciones.

**4. Mejora imposible**  
Sin saber qué variables importan, no se pueden diseñar intervenciones efectivas. Si el modelo dice "alto estrés" sin más, ¿qué hace RRHH? ¿Reducir reuniones? ¿Asignar menos bugs? ¿Ajustar jornadas? Con SHAP, la respuesta es concreta.

---

## 🗺️ Mapa de Riesgos Éticos

| Riesgo | Probabilidad | Impacto | Zona | Mitigación |
|:---|:---:|:---:|:---:|:---|
| **Vigilancia encubierta** | Alta | Alto | 🔴 Crítica | Consentimiento informado explícito |
| **Uso punitivo** | Alta | Alto | 🔴 Crítica | Restricción contractual del uso |
| **Falsa objetividad** | Alta | Medio | 🔴 Alta | Comunicar siempre el intervalo de error (±10 pts) |
| **Goodhart's Law** | Media | Medio | 🟡 Moderada | Usar métricas objetivas verificables |
| **Degradación temporal** | Media | Medio | 🟡 Moderada | Reentrenar cada 6 meses |
| **Discriminación oculta** | Media | Alto | 🟠 Alta | Auditoría SHAP por grupos sensibles |

---

## ✅ Marco Ético Mínimo para Implementación Responsable

Antes de desplegar este modelo en cualquier organización real, deben cumplirse **todos** estos requisitos:

| # | Requisito | Justificación |
|:---:|:---|:---|
| 1 | **Consentimiento informado** de todos los empleados | Privacidad y autonomía |
| 2 | **Transparencia del propósito** (bienestar, no evaluación) | Confianza organizacional |
| 3 | **Derecho a solicitar explicación** (SHAP individual) | LOPDP + GDPR |
| 4 | **Supervisión humana obligatoria** en toda decisión | Responsabilidad |
| 5 | **Auditoría semestral de sesgo** por grupos sensibles | Equidad continua |
| 6 | **Reentrenamiento periódico** con datos actualizados | Precisión en producción |
| 7 | **Mecanismo de apelación** para predicciones impugnadas | Derechos del trabajador |
| 8 | **Cumplimiento LOPDP Ecuador** | Marco legal nacional |

> ⛔ Sin estos controles, el modelo **no debería desplegarse** en ningún entorno productivo que involucre personas reales.

---

<div align="center">

[← 🔍 Pág 5 · Explicabilidad XAI](5-Explicabilidad-XAI) · **🧭 Pág 6** · [✅ Pág 7 · Conclusiones y Mejoras →](7-Conclusiones-y-Mejoras)

</div>
