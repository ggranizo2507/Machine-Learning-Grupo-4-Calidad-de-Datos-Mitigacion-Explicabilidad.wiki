# 01 — Descripción del Proyecto

## Objetivo

Desarrollar un modelo de Machine Learning supervisado capaz de predecir el nivel de estrés laboral (`stress_level`, escala 0–100) de desarrolladores de software, a partir de métricas de comportamiento que incluyen horas de trabajo, productividad, patrones de sueño y carga de reuniones.

El proyecto integra calidad de datos, preprocesamiento anti-leakage, explicabilidad (XAI) y equidad algorítmica (fairness) como componentes de primer orden, no como añadidos opcionales.

---

## Integrantes

| Nombre | Responsabilidad principal |
|--------|--------------------------|
| **Eduardo Alejandro Ceballos Jijón** | EDA, Preprocesamiento, Metodología |
| **Guillermo Leonidas Granizo Veintimilla** | Modelo Ridge, Evaluación, SHAP |
| **José Farid Ulloa Manzur** | Fairness, Mitigación de Sesgo, Ética |
| **Christian Xavier Valle Maridueña** | LIME, PDP, Conclusiones, Documentación |

**Institución:** Universidad de Especialidades Espíritu Santo (UEES)  
**Programa:** Maestría en Inteligencia Artificial  
**Asignatura:** Machine Learning  
**Tema:** Calidad de Datos, Mitigación de Sesgos y Explicabilidad  
**Período:** 2026

---

## Tipo de Problema

**Regresión supervisada.** El target `stress_level` es una variable continua en el rango [0, 100], con distribución aproximadamente uniforme y skewness ≈ 0. No se requiere transformación del target.

La variable `burnout_level` (Low / Medium / High) fue identificada como **data leakage total** — es una discretización exacta de `stress_level` mediante `pd.cut([0, 35, 70, 100])`. Se eliminó antes del split.

---

## Pregunta de Investigación

> ¿Es posible predecir el nivel de estrés de un desarrollador de software a partir de métricas de comportamiento laboral, con suficiente precisión para guiar intervenciones preventivas de bienestar organizacional?

---

## Hipótesis

El estrés de un desarrollador es principalmente función de sus **condiciones laborales actuales** (horas trabajadas, carga de bugs, reuniones, sueño), y no de características demográficas inmutables (edad, años de experiencia). Esta hipótesis fue confirmada por el modelo: `age` y `experience_years` tienen impacto prácticamente nulo (coeficiente < 0.20).

---

## Alcance y Limitaciones

**Alcance:**
- Predicción de estrés individual a partir de 10 variables de comportamiento
- Explicabilidad a nivel global (todo el dataset) e individual (cada predicción)
- Verificación de equidad entre grupos de jornada laboral y edad
- Reflexión ética sobre el uso responsable del sistema

**Limitaciones:**
- Dataset sintético — requiere validación con datos reales (encuestas MBI)
- Modelo puntual — no captura acumulación temporal de estrés
- Variables de contexto organizacional no incluidas (tipo de proyecto, cultura de equipo)
- Error promedio de ± 10 puntos — no apto para decisiones individuales sin supervisión humana
