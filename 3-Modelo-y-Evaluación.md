<div align="center">

# 🤖 Página 3 · Modelo y Evaluación

**Celdas del notebook: 6 y 7**

</div>

---

> **Navegación:**  
> [🏠 Inicio](Home) · [← ⚙️ Pág 2](2-Metodología-y-Preprocesamiento) · **🤖 Pág 3** · [⚖️ Pág 4 →](4-Equidad-Algorítmica)

---

## 🎯 Baseline

| Métrica | DummyRegressor | Ridge (nuestro) |
|:---|:---:|:---:|
| Predicción | Siempre 53.72 | Variable |
| RMSE | **23.45** | **10.17** |
| R² | **0.00** | **0.81** |
| Mejora | — | **56.7%** ✅ |

---

## 🔁 Validación Cruzada 5-Fold

| Fold | RMSE Train | RMSE Validación | R² Validación |
|:---:|:---:|:---:|:---:|
| 1 | 10.19 | **10.03** | 0.823 |
| 2 | 10.12 | **10.31** | 0.796 |
| 3 | 10.16 | **10.11** | 0.813 |
| 4 | 10.12 | **10.28** | 0.808 |
| 5 | 10.17 | **10.09** | 0.817 |
| **Promedio** | **10.15** | **10.17 ± 0.11** | **0.811 ± 0.009** |

---

## 🔧 GridSearchCV — Optimización de Alpha

| Alpha | RMSE CV |
|:---:|:---:|
| 0.001 | 10.168 |
| 0.01 | 10.168 |
| 0.1 | 10.168 |
| **1.0** ⭐ | **10.168** |
| 10.0 | 10.168 |
| 100.0 | 10.186 |
| 1000.0 | 10.817 |

**Alpha óptimo: 1.0** — mínimo RMSE en validación cruzada.

---

## 📊 Evaluación Final — Conjunto de Test (1,372 registros)

> ⚠️ Todos los valores incluyen `np.clip(predictions, 0, 100)` aplicado tras la predicción, exactamente como en el notebook Colab.

<div align="center">

| Métrica | Train | Test | Interpretación |
|:---|:---:|:---:|:---|
| **RMSE** | 10.15 | **10.17** | Error promedio de ±10.17 pts en escala 0–100 |
| **MAE** | — | **7.99** | Desviación absoluta media de 7.99 pts |
| **R²** | 0.81 | **0.81** | Explica el 81% de la varianza del estrés |
| **Gap train→test** | — | **0.50%** | Sin overfitting ✅ (umbral < 15%) |
| **% predicciones ±10 pts** | — | **67.7%** | Dos tercios dentro del margen aceptable |
| **Mejora vs baseline** | — | **56.7%** | Sobre DummyRegressor |

</div>

### Análisis de Overfitting

```
RMSE Train: 10.15 pts
RMSE Test:  10.17 pts
Gap:        0.50%  ← Muy por debajo del umbral del 15% ✅
```

### Análisis de Residuales

- **Media ≈ 0.08** — sin sesgo sistemático global
- **Distribución normal** — residuales bien comportados
- **Sesgo por rango** (comportamiento esperado en modelos lineales):
  - Bajo (0–35): sesgo ≈ −5.1 → el modelo **sobreestima** (predice más alto de lo real)
  - Medio (35–70): sesgo ≈ −0.3 → prácticamente equilibrado
  - Alto (70–100): sesgo ≈ +5.6 → el modelo **subestima** (predice más bajo de lo real)

Este es el efecto clásico de **regresión hacia la media** — esperado y documentado en modelos lineales.

---

<div align="center">

[← ⚙️ Pág 2 · Metodología](2-Metodología-y-Preprocesamiento) · **🤖 Pág 3** · [⚖️ Pág 4 · Equidad Algorítmica →](4-Equidad-Algorítmica)

</div>
