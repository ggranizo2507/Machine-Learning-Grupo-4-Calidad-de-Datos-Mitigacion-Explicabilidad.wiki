<div align="center">

# 🧠 Wiki — Predicción de Burnout en Desarrolladores
### Grupo 4 · UEES · Maestría en IA · Machine Learning · Mayo 2026

<br/>

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Calidad-de-Datos-Mitigacion-Explicabilidad_Grupo-4.ipynb)
&nbsp;
[![README](https://img.shields.io/badge/%E2%86%90%20Volver%20al%20README-F96167?style=flat)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Calidad-de-Datos-Mitigacion-Explicabilidad/blob/main/README.md)

</div>

---

## 🗺️ Guía de Navegación

Esta Wiki documenta de forma completa y pedagógica el proyecto de Machine Learning del **Grupo 4**. Puedes recorrerla en orden o saltar directamente a la sección que te interese.

<div align="center">

```
🏠 Inicio (estás aquí)
    │
    ├──▶  📊 Pág 1 · Descripción del Problema y Dataset
    │         │
    │         ▼
    ├──▶  ⚙️  Pág 2 · Metodología y Preprocesamiento
    │         │
    │         ▼
    ├──▶  🤖  Pág 3 · Modelo y Evaluación
    │         │
    │         ▼
    ├──▶  ⚖️  Pág 4 · Equidad Algorítmica
    │         │
    │         ▼
    ├──▶  🔍  Pág 5 · Explicabilidad XAI
    │         │
    │         ▼
    ├──▶  🧭  Pág 6 · Reflexión Ética
    │         │
    │         ▼
    └──▶  ✅  Pág 7 · Conclusiones y Mejoras
```

</div>

---

## 📖 Índice de Páginas

| # | Página | Celdas | Descripción breve |
|:---:|:---|:---:|:---|
| — | **[🏠 Inicio](Home)** | — | Esta página: visión general y navegación |
| 1 | **[📊 Descripción del Problema y Dataset](1-Descripción-del-Problema-y-Dataset)** | 3–4 | Burnout, dataset, EDA, calidad de datos |
| 2 | **[⚙️ Metodología y Preprocesamiento](2-Metodología-y-Preprocesamiento)** | 5 | Flujo obligatorio, Pipeline, justificaciones |
| 3 | **[🤖 Modelo y Evaluación](3-Modelo-y-Evaluacion)** | 6–7 | Ridge, GridSearch, métricas, residuales |
| 4 | **[⚖️ Equidad Algorítmica](4-Equidad-Algoritmica)** | 8–9 | Fairness, MetricFrame, mitigación de sesgo |
| 5 | **[🔍 Explicabilidad XAI](5-Explicabilidad-XAI)** | 10–16 | SHAP, LIME, PDP, Coeficientes, Perfiles |
| 6 | **[🧭 Reflexión Ética](6-Reflexion-Etica)** | 17 | Riesgos éticos, LOPDP, análisis crítico |
| 7 | **[✅ Conclusiones y Mejoras](7-Conclusiones-y-Mejoras)** | 18–19 | Síntesis, recomendaciones, trabajo futuro |

---

## 🎯 Resumen Ejecutivo del Proyecto

### El Problema
El **burnout laboral** en desarrolladores de software afecta al 52% del sector. Su detección tardía genera rotación de personal, errores críticos en producción y daños a la salud mental. El objetivo es predecir el nivel de estrés antes de que sea severo.

### La Solución
Un modelo de **Ridge Regression** entrenado sobre 7,000 registros de métricas laborales de desarrolladores, con un pipeline unificado que garantiza reproducibilidad, equidad y plena explicabilidad.

### Los Resultados

| Métrica | Resultado |
|:---|:---:|
| R² en test | **0.81** |
| RMSE en test | **10.21 pts** |
| Gap train→test | **0.54%** |
| Mejora vs baseline | **56.5%** |
| Δ RMSE entre grupos | **< 1.0 pt** ✅ |
| Técnicas XAI aplicadas | **5** |

### La Conclusión
El estrés del desarrollador es una función de sus **condiciones laborales**, no de su perfil demográfico. La edad y los años de experiencia tienen correlación prácticamente nula con el estrés (r ≈ 0.006 y r ≈ −0.020), mientras que las horas de trabajo diario tienen r = 0.60.

---

## 👥 Equipo — Grupo 4

| Integrante | Sección en la exposición |
|:---|:---|
| **Eduardo Ceballos Jijón** | Introducción del Problema · Metodología |
| **Guillermo Granizo Veintimilla** | Análisis del Modelo · Transparencia XAI |
| **José Ulloa Manzur** | Equidad Algorítmica · Riesgos Éticos · Reflexión |
| **Christian Valle Maridueña** | Mejoras al Modelo · Conclusiones · Cierre |

---

## 🏁 Empezar a leer

<div align="center">

**[📊 Ir a la Página 1 → Descripción del Problema y Dataset](1-Descripcion-del-Problema-y-Dataset)**

</div>
