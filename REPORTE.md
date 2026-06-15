# Predicción de Tiempos de Vuelta en Fórmula 1
### Reporte Final · Proyecto de Minería de Datos / Aprendizaje Automático

**Autores:** Héctor Manuel Eguiarte Carlos · Sinuhe Tijash Salamanca Ramos · Eduardo Martínez
**Datos:** Temporada 2023 (FastF1) · **Artefactos:** [`F1_Proyecto_Completo.ipynb`](F1_Proyecto_Completo.ipynb) · dashboard [`app.py`](app.py) · [`MODELO_ML.md`](MODELO_ML.md)

---

## Resumen ejecutivo

Construimos un sistema que **predice el tiempo de vuelta** de un piloto en carrera a partir de
información disponible *antes* de que la vuelta ocurra. La contribución central del proyecto no
es un número de exactitud alto, sino una **lección metodológica honesta**:

> Un modelo que predice el tiempo de vuelta *absoluto* alcanza un R²≈**0.996** — pero ese número
> es engañoso: en su mayoría está midiendo **en qué circuito estamos**, no el ritmo de carrera.
> Al reformular el objetivo como **déficit de ritmo respecto a la Qualy** (`PaceDelta`) y validar
> sobre **Grandes Premios nunca vistos**, el problema se vuelve genuinamente difícil (R²≈**−0.56**)
> y emergen las variables que de verdad importan: **desgaste de neumático y combustible**.

Esa transición — de un 0.996 vistoso pero trivial a una evaluación honesta y útil — es la
historia del proyecto.

---

## 1. Objetivo y planteamiento del problema

**Pregunta:** ¿Podemos predecir con precisión el tiempo de una vuelta y, con ello, anticipar
decisiones de estrategia (parada en boxes, gestión de neumático) antes de que el coche cruce la
meta?

**Objetivo:** un modelo de regresión que, dada información pre-vuelta (referencia del circuito,
vida del neumático, clima, número de vuelta, etc.), estime el `LapTime`.

---

## 2. Datos

- **Fuente:** API oficial **FastF1**, temporada 2023.
- **Volumen:** **19.245 vueltas** · 20 de 22 Grandes Premios (los 2 con formato sprint/datos
  incompletos se omiten con elegancia) · **12 columnas**.
- **Filtrado ("fuente de la verdad"):** se eliminan vueltas de entrada/salida de boxes, vueltas
  bajo Safety Car (`TrackStatus ≠ 1`) y vueltas sin tiempo válido, para aislar el **ritmo de
  carrera puro**.

| Tipo | Variables |
|---|---|
| Objetivo | `LapTime` (s) |
| Numéricas | `CircuitRefTime`, `TyreLife`, `LapNumber`, `TrackTemp`, `AirTemp`, `Humidity`, `Rainfall` |
| Categóricas | `Compound`, `Team`, `Driver`, `EventName` |

> **Calidad de datos:** se corrigió un error de la extracción original donde `AirTemp` duplicaba
> a `TrackTemp`; ahora son variables independientes.

---

## 3. Análisis exploratorio (EDA)

El reporte automático generado por el *pipeline* (carpeta
[`Reporte_Automático_de_Minería_de_Datos__7_/`](Reporte_Automático_de_Minería_de_Datos__7_/))
destaca:

- **Sin valores faltantes** tras el filtrado; ~1.086 *outliers* (IQR) asociados a eventos
  atípicos (incidentes, condiciones extremas).
- **Correlación dominante:** `LapTime` ↔ `CircuitRefTime` = **0.92**. *Esta es la señal que más
  adelante resulta ser una trampa.*
- **Relación `TyreLife` ↔ `LapNumber`** positiva (degradación a lo largo de la carrera).
- Distribuciones sesgadas en categóricas (`Compound`, `Team`, `Driver`, `EventName`).

*Figuras:* `heatmap_correlacion.png`, `distribucion_LapTime.png`, `barras_Compound.png` (en la
carpeta del reporte).

---

## 4. Modelado

### 4.1 v1 — predecir el tiempo de vuelta absoluto (el espejismo)

`Pipeline` de scikit-learn (one-hot para categóricas, estandarización para numéricas) comparando
tres modelos con *split* aleatorio 80/20:

| Modelo | MAE | RMSE | R² |
|---|---|---|---|
| Ridge (GLM) | 0.98 s | 2.36 s | 0.953 |
| **Random Forest** | **0.38 s** | **0.70 s** | **0.996** |
| Gradient Boosting | 0.81 s | 1.53 s | 0.980 |

Un R²=0.996 parece extraordinario. **Pero es engañoso:** como `LapTime` está dominado por la
longitud del circuito (corr. 0.92 con `CircuitRefTime`), el modelo básicamente aprende a
distinguir Mónaco (~78 s) de Spa (~104 s). Acertar eso no tiene mérito y no ayuda al estratega.

*Figuras:* `comparacion_mae.png`, `feature_importance.png`, `real_vs_prediccion.png`,
`residuos_plot.png`, `rf_curva_aprendizaje.png`.

### 4.2 v2 — predecir el *pace delta* (la versión honesta)

Tres cambios convierten el problema trivial en uno real:

1. **Objetivo reformulado:** `PaceDelta = LapTime − CircuitRefTime` (cuánto más lenta es la
   vuelta de carrera que la referencia de Qualy). Elimina la señal trivial del circuito.
2. **Features de dominio:** `FuelProxy` (carga de combustible), `Compound` ordinal e interacción
   `Compound × TyreLife` (degradación).
3. **Validación honesta:** `GroupKFold` **por Gran Premio** — cada *fold* entrena con unos GPs y
   **predice GPs que nunca vio** (el escenario real del estratega). Modelo principal:
   `HistGradientBoostingRegressor` con categóricas nativas.

| Modelo | Esquema | MAE | R² |
|---|---|---|---|
| **HistGBR** | `PaceDelta`, GroupKFold(5) por GP | 3.03 s | **−0.56** |
| Ridge (one-hot) | `PaceDelta`, GroupKFold(5) por GP | 5.91 s | −3.33 |

- `PaceDelta` medio = **5.28 s** (la carrera es, en promedio, ~5.3 s/vuelta más lenta que Qualy).
- Caso de estudio *Mónaco oculto* (entrenando con el resto): **MAE 5.58 s** sobre el `LapTime`
  reconstruido (1.259 vueltas).

### 4.3 ¿Por qué el R² es negativo (y por qué está bien)?

Un R²≈−0.56 significa que, al predecir un circuito **totalmente nuevo**, el modelo es algo peor
que apostar por la media. La razón es honesta: **cada pista tiene su propio desfase Qualy→carrera**
(severidad de degradación, trazado) que el modelo no puede inferir sin haber visto esa pista.
No es un fallo del código — es la dificultad real del problema, que el R²=0.996 de v1 ocultaba.

Como evidencia de mejora: pasar de 3 GPs (R²≈−5.3) a la temporada completa (R²≈−0.56) muestra que
**con más circuitos el modelo generaliza mejor**.

---

## 5. Hallazgos

1. **El espejismo del R² alto:** el 0.996 medía el circuito, no el ritmo. La métrica más
   impresionante era la menos informativa.
2. **Quién manda de verdad:** removida la identidad del circuito, **`TyreLife` y la carga de
   combustible** emergen como las variables de mayor peso — coherente con la física de la carrera.
3. **Generalizar a lo desconocido es difícil:** predecir una pista nueva es el escenario más duro;
   el desfase Qualy→carrera por circuito es el límite principal.

---

## 6. Limitaciones y próximos pasos

- **Validación temporal (recomendado):** el uso real del estratega no es "circuito nuevo" sino
  **predecir las vueltas posteriores de una carrera en un circuito con historial**. Un *split*
  temporal (entrenar con vueltas tempranas, predecir las tardías) daría métricas mucho mejores y
  es la evaluación natural a añadir.
- **Compuesto de referencia:** capturar `RefCompound` en la extracción para el cruce
  compuesto-referencia × compuesto-actual.
- **Incertidumbre:** pasar de predicción puntual a **intervalos** (regresión por cuantiles) para
  comunicar *riesgo*, no solo un número.
- **Variables de circuito:** longitud, nº de curvas y abrasividad ayudarían a generalizar a
  pistas no vistas.

---

## 7. Conclusión

El proyecto entrega un *pipeline* reproducible de extremo a extremo (extracción → modelo →
reporte) y, sobre todo, una **lectura honesta**: distinguir entre un modelo que *parece* preciso
y uno que *de verdad* aprende el ritmo de carrera. Esa distinción — y la metodología para
revelarla (reformular el objetivo + validar por Gran Premio) — es la aportación más valiosa para
un equipo de estrategia.

---

## 8. Reproducibilidad

```bash
# Pipeline completo (extracción → modelo v1/v2 → reporte IA)
abrir F1_Proyecto_Completo.ipynb   # Colab o Jupyter, ejecutar de arriba a abajo

# Dashboard interactivo de telemetría
pip install -r requirements.txt && streamlit run app.py
```

Detalle técnico del modelo en [`MODELO_ML.md`](MODELO_ML.md).
