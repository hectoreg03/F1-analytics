# F1 Analytics — Predicción de Tiempos de Vuelta

Proyecto final de Minería de Datos / Aprendizaje Automático: un sistema que predice el
tiempo de vuelta en Fórmula 1 a partir de telemetría real extraída con **FastF1**.

**Autores:** Héctor Manuel Eguiarte Carlos · Sinuhe Tijash Salamanca Ramos · Eduardo Martínez

## Contenido

| Archivo / carpeta | Descripción |
|---|---|
| `F1_Proyecto_Completo.ipynb` | Pipeline completo: extracción (FastF1) → modelos v1/v2 → reporte automático con IA |
| `app.py` + `f1_analysis.py` | Dashboard interactivo de telemetría (Streamlit) |
| `Reporte_Automático_de_Minería_de_Datos__7_/reporte_proyecto.tex` | Reporte final (LaTeX → PDF) + sus figuras |
| `MODELO_ML.md` | Documentación técnica del modelo (v1 y v2) |
| `GUION_PRESENTACION.md` | Guion de la presentación oral |
| `F1 Tiempos de vuelta.pptx` | Diapositivas de la presentación |
| `figuras/` | Gráficas del modelo (v1 vs v2, importancia por permutación, etc.) |
| `requirements.txt` | Dependencias |

## Cómo ejecutar

```bash
pip install -r requirements.txt
```

**Notebook** (extracción + modelos + reporte): abrir `F1_Proyecto_Completo.ipynb` en Jupyter
o Google Colab y ejecutar de principio a fin. La Sección 1 genera `preliminary_data.csv`
desde FastF1 (tarda unos minutos; pon `QUICK_TEST = True` para una corrida rápida de prueba).

**Dashboard** (telemetría interactiva):

```bash
streamlit run app.py
```

## Resultado clave

| Modelo | Evaluación | R² |
|---|---|---|
| v1 — Random Forest, `LapTime` absoluto | división aleatoria | **0.996** |
| v2 — HistGBR, *pace-delta* | GroupKFold por Gran Premio | **≈ −0.6** |

El R² casi perfecto de v1 medía sobre todo *en qué circuito* estamos. Al reformular el
objetivo (déficit de ritmo respecto a la cualificación) y validar de forma honesta —prediciendo
Grandes Premios que el modelo nunca vio— el problema resulta mucho más difícil. El detalle está
en el reporte y en [`MODELO_ML.md`](MODELO_ML.md).

## Stack

Python · FastF1 · scikit-learn · pandas · NumPy · matplotlib · seaborn · Streamlit
