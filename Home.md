<div align="center">

# 🧠 Wiki — Predicción de Burnout en Desarrolladores
### Grupo 4 · UEES · Maestría en IA · Machine Learning · Mayo 2026

<br/>

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout/blob/main/Calidad-de-Datos-Mitigacion-Explicabilidad_Grupo-4.ipynb)
&nbsp;
[![README](https://img.shields.io/badge/%E2%86%90%20Volver%20al%20README-F96167?style=flat)](https://github.com/ggranizo2507/Machine-Learning-Grupo-4-Developer-Burnout#readme)

</div>

---

## 🗺️ Guía de Navegación

| # | Página | Celdas | Descripción |
|:---:|:---|:---:|:---|
| — | **[🏠 Inicio](Home)** | — | Esta página |
| 1 | **[📊 Descripción del Problema y Dataset](1-Descripción-del-Problema-y-Dataset)** | 3–4 | EDA, calidad de datos, leakage |
| 2 | **[⚙️ Metodología y Preprocesamiento](2-Metodologóa-y-Preprocesamiento)** | 5 | Pipeline, `np.clip`, justificaciones |
| 3 | **[🤖 Modelo y Evaluación](3-Modelo-y-Evaluación)** | 6–7 | Ridge, GridSearch, métricas corregidas |
| 4 | **[⚖️ Equidad Algorítmica](4-Equidad-Algoritmica)** | 8–9 | Fairness, MetricFrame, mitigación |
| 5 | **[🔍 Explicabilidad XAI](5-Explicabilidad-XAI)** | 10–16 | SHAP, LIME (fidelidad real), PDP |
| 6 | **[🧭 Reflexión Ética](6-Reflexión-Ética)** | 17 | Riesgos, LOPDP, análisis crítico |
| 7 | **[✅ Conclusiones y Mejoras](7-Conclusiones-y-Mejoras)** | 18–19 | Síntesis, recomendaciones |

---

## 🎯 Resumen Ejecutivo

### El Problema
Predecir el nivel de estrés (0–100) de un desarrollador a partir de métricas laborales, antes de que el burnout sea severo.

### El Modelo
Ridge Regression (α=1.0) con pipeline unificado: Winsorizer P5–P95 → Imputer(mean) → StandardScaler → Ridge → `np.clip(0,100)`

### Los Resultados

| Métrica | Resultado |
|:---|:---:|
| R² en test | **0.81** |
| RMSE en test | **10.17 pts** |
| MAE en test | **7.99 pts** |
| Gap train→test | **0.50%** |
| Mejora vs baseline | **56.7%** |
| Δ RMSE por jornada | **≈ 1.02 pts** (< 3 pts ✅) |
| Δ RMSE por edad | **≈ 0.54 pts** (< 3 pts ✅) |
| Técnicas XAI aplicadas | **5** |

> **Nota:** Los valores incluyen `np.clip(0,100)` aplicado tras la predicción, exactamente como en el notebook Colab.

### La Conclusión Central
El estrés del desarrollador es función de sus **condiciones laborales** (horas trabajo r=0.60, bugs r=0.49, reuniones r=0.35), no de su perfil demográfico (edad r=0.007, experiencia r=−0.020).

---

## 👥 Equipo — Grupo 4

| Integrante | Sección en la exposición |
|:---|:---|
| **Eduardo Ceballos Jijón** | Introducción del Problema · Metodología |
| **Guillermo Granizo Veintimilla** | Análisis del Modelo · Transparencia XAI |
| **José Ulloa Manzur** | Equidad Algorítmica · Riesgos Éticos · Reflexión |
| **Christian Valle Maridueña** | Mejoras al Modelo · Conclusiones · Cierre |

---

## 🏁 Empezar

<div align="center">

**[📊 Ir a la Página 1 → Descripción del Problema y Dataset](1-Descripción-del-Problema-y-Dataset)**

</div>
