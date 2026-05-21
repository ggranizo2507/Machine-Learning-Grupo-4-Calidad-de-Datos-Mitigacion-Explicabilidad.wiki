# Reflexión Ética

## Lo que Aprendió el Modelo

El análisis SHAP y los PDP revelaron que el modelo opera como una suma ponderada de señales de comportamiento, sin interacciones complejas significativas.

**Lo que SÍ importa:**

| Variable | Impacto | Interpretación |
|----------|---------|----------------|
| Horas de trabajo | ↑ Alto | Relación directa y continua |
| Bugs por día | ↑ Moderado | Presión de calidad acumulativa |
| Reuniones por día | ↑ Moderado | Interrupciones cognitivas |
| Horas de sueño | ↓ Moderado | Principal factor protector |
| Cafeína | ↑ Bajo | Proxy de fatiga acumulada |

**Lo que NO importa:**

| Variable | Impacto | Interpretación |
|----------|---------|----------------|
| Edad | Irrelevante (0.43%) | El estrés no depende de quién eres |
| Años de experiencia | Irrelevante (0.32%) | Sino de tus condiciones actuales |

**Conclusión:** el estrés no es un destino inevitable para ciertos perfiles demográficos. Es una consecuencia de las condiciones de trabajo actuales. **La responsabilidad recae sobre la organización, no sobre el individuo.**

---

## Variable con Peso Excesivo

`daily_work_hours` representa el **27.1%** del peso relativo por coeficientes y el **35.23%** según Permutation Importance.

Este nivel **no es excesivo** — un modelo donde una variable explicara el 80–90% del peso sería preocupante. Con ~27–35%, el resto de variables retiene suficiente importancia.

Sin embargo, existe el riesgo de **Goodhart's Law**:

> *"Cuando una medida se convierte en objetivo, deja de ser una buena medida."*

Si los desarrolladores saben que `daily_work_hours` domina el modelo, pueden registrar jornadas más cortas sin que eso refleje la realidad. **Mitigación:** no publicar los pesos del modelo internamente; usar métricas objetivas y no auto-reportadas.

---

## Riesgos si se Implementa sin Controles

### Sin Explicabilidad

| Con SHAP/LIME | Sin explicabilidad |
|--------------|-------------------|
| "El estrés alto viene de 13h de trabajo (+22.8 pts)" | "Estrés: 78/100" |
| Intervención específica posible | No se sabe qué cambiar |
| Auditoría de sesgo factible | Sesgo indetectable |
| El empleado puede apelar | No hay base para apelar |
| Mejora del modelo posible | No se sabe dónde fallar |

Sin explicabilidad, el sistema podría incumplir principios de transparencia, trazabilidad y protección de datos establecidos en la LOPDP, dificultando además la auditoría y la mejora del modelo.

---

## Mapa de Riesgos

| Riesgo | Nivel | Mitigación |
|--------|-------|-----------|
| Vigilancia encubierta | 🔴 Alto | Consentimiento informado explícito |
| Uso punitivo de predicciones | 🔴 Alto | Restricción contractual: solo bienestar voluntario |
| Falsa objetividad del número | 🟡 Medio | Comunicar siempre el intervalo ±10 pts |
| Manipulación de métricas | 🟡 Medio | No publicar pesos internamente (Goodhart) |
| Degradación temporal del modelo | 🟡 Medio | Reentrenar cada 6 meses |

---

## Marco Ético Mínimo para Implementación

Antes de desplegar este modelo en un entorno productivo con personas reales:

- [ ] **Consentimiento informado** explícito de todos los empleados
- [ ] **Transparencia del propósito:** bienestar y apoyo, nunca evaluación o sanción
- [ ] **Derecho a explicación:** el empleado puede solicitar la explicación de su predicción
- [ ] **Supervisión humana** obligatoria en toda decisión que afecte al empleado
- [ ] **Auditoría semestral** de sesgo por grupos sensibles con MetricFrame
- [ ] **Reentrenamiento periódico** (mínimo 6 meses) con datos nuevos etiquetados
- [ ] **Mecanismo de apelación** para predicciones que el empleado considere incorrectas
- [ ] **Verificación LOPDP** y principios de IA ética vigentes en Ecuador

---

## Consideraciones para Mejorar el Modelo

### 1. Variables de Contexto
Incorporar: tipo de proyecto (legacy vs nuevo), tamaño del equipo, modalidad (remoto/presencial), cultura organizacional y claridad de los requisitos del sprint.

### 2. Dimensión Temporal
El burnout es acumulativo. Un modelo de series temporales (LSTM, Prophet, o Ridge con features rezagadas) capturaría semanas consecutivas de estrés moderado que el modelo puntual no puede detectar.

### 3. Validación con Datos Reales
El dataset es sintético. La calibración con encuestas del **Maslach Burnout Inventory (MBI)** permitiría ajustar los umbrales Bajo/Medio/Alto a la percepción subjetiva real de los desarrolladores.

### 4. Retroalimentación Continua
Cuando RRHH interviene y el estrés cambia, esa información debe realimentar el modelo. Sin este ciclo, el sistema no aprende qué intervenciones son efectivamente eficaces y puede degradarse con el tiempo (data drift).

---

## Referencias

- Lundberg, S. M., & Lee, S. I. (2017). A unified approach to interpreting model predictions. *NeurIPS*.
- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why should I trust you?" *KDD 2016*.
- Maslach, C., & Leiter, M. P. (2016). Understanding the burnout experience. *World Psychiatry, 15(2)*.
- Ley Orgánica de Protección de Datos Personales (LOPDP). (2021). Registro Oficial 459. Ecuador.
- Bird, S., Dudík, M., Edgar, R., et al. (2020). Fairlearn: A toolkit for assessing and improving fairness in AI. *Microsoft Research*.
