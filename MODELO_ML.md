# Modelo de Machine Learning — Predicción de Tiempos de Vuelta de F1

> Documentación del modelo predictivo reconstruido en la **Sección 3** del notebook
> [`F1_Proyecto_Completo.ipynb`](F1_Proyecto_Completo.ipynb).

## 1. Objetivo

Construir un modelo de **regresión** capaz de predecir el tiempo de vuelta (`LapTime`, en
segundos) de un piloto a partir de información disponible **antes** de que la vuelta ocurra.
La meta es dar a los estrategas de carrera una estimación cuantitativa del ritmo esperado
para anticipar decisiones (paradas en boxes, gestión de neumáticos, etc.).

## 2. Datos

- **Fuente:** dataset construido desde la API de **FastF1** (Sección 1 del notebook),
  guardado como `preliminary_data.csv`.
- **Tamaño de referencia:** ~19,000 vueltas, 12 columnas (todos los pilotos, equipos y
  circuitos de la temporada).
- **Filtrado:** se eliminan vueltas de entrada/salida de boxes, vueltas bajo Safety Car
  (`TrackStatus != 1`) y vueltas sin tiempo registrado, para que el modelo aprenda el
  **ritmo de carrera puro**, no el ruido.

### Variable objetivo (target)

| Variable | Descripción |
|---|---|
| `LapTime` | Tiempo de vuelta en segundos (convertido desde `timedelta`). |

### Variables predictoras (features)

**Numéricas** (estandarizadas con `StandardScaler`):

| Variable | Significado |
|---|---|
| `CircuitRefTime` | Tiempo de referencia del circuito = promedio de las mejores vueltas de Qualy. Fija la "línea base" de rendimiento de la pista. |
| `TyreLife` | Vueltas acumuladas sobre el neumático (degradación). |
| `LapNumber` | Número de vuelta dentro de la carrera. |
| `TrackTemp` | Temperatura de la pista (°C). |
| `AirTemp` | Temperatura del aire (°C). |
| `Humidity` | Humedad relativa (%). |
| `Rainfall` | Indicador de lluvia (0/1). |

**Categóricas** (codificadas con `OneHotEncoder(handle_unknown="ignore")`):

| Variable | Significado |
|---|---|
| `Compound` | Compuesto del neumático (SOFT/MEDIUM/HARD/INTERMEDIATE/WET). |
| `Team` | Escudería. |
| `Driver` | Piloto. |
| `EventName` | Gran Premio. |

> **Corrección de datos aplicada:** en la extracción original, `AirTemp` se asignaba por
> error al valor de `TrackTemp` (columnas duplicadas). Se corrigió para que `AirTemp`
> use realmente la temperatura del aire del clima de FastF1.

## 3. Metodología

```
preliminary_data.csv
        │
        ▼
 ColumnTransformer ── num: StandardScaler
        │           └─ cat: OneHotEncoder
        ▼
   Pipeline(prep → modelo)
        │
        ▼
 train_test_split (80/20, random_state=42)
        │
        ▼
 Entrenar y comparar 3 modelos → elegir el mejor por MAE
```

### Modelos comparados

| Modelo | Tipo | Rol |
|---|---|---|
| **Ridge** | Regresión lineal regularizada (L2) | *Baseline* lineal (equivalente al GLM/Ridge). |
| **Random Forest** | Ensamble de árboles (bagging) | Captura relaciones no lineales e interacciones. |
| **Gradient Boosting** | Ensamble de árboles (boosting) | Alternativa no lineal de alto rendimiento. |

Todos se envuelven en un `Pipeline` que aplica el mismo preprocesamiento, evitando fugas
de información entre `train` y `test`.

### Métricas de evaluación

Sobre el conjunto de prueba (20 %):

| Métrica | Qué mide | Mejor |
|---|---|---|
| **MAE** | Error medio absoluto (s) — criterio de selección | menor |
| **RMSE** | Error cuadrático medio (s) — penaliza errores grandes | menor |
| **R²** | Proporción de varianza explicada | mayor (→1) |

El **mejor modelo** se elige automáticamente como el de **menor MAE**.

## 4. Diagnóstico y visualizaciones generadas

La Sección 3 del notebook produce (equivalentes a las imágenes del reporte original):

| Salida del notebook | Imagen equivalente en el reporte |
|---|---|
| Barras comparativas MAE / RMSE / R² | `comparacion_mae.png`, `comparacion_rmse.png`, `comparacion_r2.png` |
| Importancia de variables (top 15) | `feature_importance.png` |
| Real vs. Predicho | `real_vs_prediccion.png` |
| Análisis de residuos | `residuos_plot.png` |
| Curva de aprendizaje | `rf_curva_aprendizaje.png` |

## 5. Hallazgo esperado (coherente con las diapositivas)

La variable más influyente es **`CircuitRefTime`** (cada circuito tiene un rango de tiempos
muy marcado), seguida de **`TyreLife`** (degradación = principal motor de la pérdida de
ritmo en carrera). El clima (`Humidity`, `TrackTemp`, `AirTemp`) y `LapNumber` aportan la
precisión restante. En datos lineales sintéticos el `Ridge` puede ganar; en los datos reales
de F1 (con interacciones y no linealidades) se espera que **Random Forest / Gradient
Boosting** ofrezcan el menor error y muestren esta jerarquía de importancia.

## 6. Modelo en producción

- El mejor pipeline se serializa con `joblib` en **`modelo_laptime_f1.joblib`**.
- La función `create_race_pace_dataset_last_event(SEASON)` genera las *features* del último
  GP **sin** `LapTime`; con `RUN_PRODUCTION = True` (celda 3.10) se predicen esos tiempos y
  se exportan a `prediccion_produccion.csv`.

Reutilización:

```python
import joblib
modelo = joblib.load("modelo_laptime_f1.joblib")
pred = modelo.predict(nuevas_filas[NUM_FEATURES + CAT_FEATURES])
```

## 7. Cómo ejecutarlo

1. Abre `F1_Proyecto_Completo.ipynb` (Colab o Jupyter).
2. Ejecuta la **Sección 0** (instalación e imports) y la **Sección 1** (genera/lee
   `preliminary_data.csv`).
3. Ejecuta la **Sección 3** completa para entrenar, evaluar y guardar el modelo.

## 8. Posibles mejoras

- Validación cruzada + búsqueda de hiperparámetros (`GridSearchCV`/`RandomizedSearchCV`).
- Probar modelos adicionales (SVR, XGBoost/LightGBM, redes neuronales) como mencionan las
  diapositivas.
- *Feature engineering*: deltas respecto a `CircuitRefTime`, codificación por frecuencia de
  pilotos/equipos, interacción `Compound × TyreLife`.
- Agrupar la importancia de variables *one-hot* por su variable original para una lectura
  más directa.

---

# v2 — Modelo de *pace delta* (Sección 3b del notebook)

La v1 logra R²≈0.99, pero ese número es engañoso: `LapTime` correlaciona 0.92 con
`CircuitRefTime`, así que el modelo sobre todo aprende **qué circuito es** (longitud de
pista), no el ritmo de carrera. La v2 corrige esto en tres frentes.

## 9.1 Objetivo reformulado

**`PaceDelta = LapTime − CircuitRefTime`** — el déficit de ritmo de la vuelta de carrera
respecto a la referencia de Qualy. Elimina la señal trivial del circuito y obliga al modelo
a aprender la física de la carrera (degradación, combustible, clima). Variante relativa
disponible: `PaceDeltaRel = PaceDelta / CircuitRefTime`.

## 9.2 Features de dominio añadidas

| Feature | Qué aporta |
|---|---|
| `FuelProxy = 1 − LapNumber/TotalLaps` | Carga de combustible (el coche se aligera ~0.03–0.05 s/vuelta). |
| `CompoundOrd` | Compuesto como **ordinal** (SOFT<MEDIUM<HARD<INTER<WET). |
| `Comp_x_Tyre` | Interacción compuesto × `TyreLife` (los blandos se degradan más rápido). |

## 9.3 Codificación mejorada

- **`HistGradientBoostingRegressor`** con **categóricas nativas** (`categorical_features="from_dtype"`)
  → sin one-hot para `Team`/`Driver`/`EventName`; suele ser el mejor modelo tabular.
- Baseline **Ridge** con one-hot, solo para contraste.

## 9.4 Validación honesta — `GroupKFold` por Gran Premio

Cada *fold* entrena con unos GPs y **predice GPs que nunca vio** (el escenario real del
estratega). Un *split* aleatorio filtraría información entre vueltas del mismo stint y
sobreestimaría el rendimiento.

## 9.5 Interpretabilidad

- **Importancia por permutación** (no sesgada hacia categóricas de alta cardinalidad, como
  sí lo está la de impureza).
- **Dependencia parcial** (`PartialDependenceDisplay`) de `TyreLife`, `FuelProxy`, `CompoundOrd`.
- **SHAP** opcional (`pip install shap`).

## 9.6 Resultado real (temporada completa 2023)

Validado sobre la **temporada 2023 completa**: 20 de 22 GPs cargados (los 2 restantes fallan
por formato sprint/datos y se omiten con elegancia) → **19.245 vueltas**, *idéntico* al
dataset del reporte original (confirma que el pipeline reconstruido reproduce los datos):

| Modelo | Esquema | MAE | R² |
|---|---|---|---|
| Random Forest (v1) | objetivo `LapTime`, split aleatorio | **0.38 s** | **0.996** |
| HistGBR (v2) | objetivo `PaceDelta`, GroupKFold (5) por GP | 3.03 s | **−0.56** |

El contraste **es** la historia: el R²≈0.996 de v1 cae a **−0.56** al predecir honestamente
GPs no vistos — porque v1 medía el circuito, no el ritmo. Pasar de −5.3 (3 GPs) a −0.56
(temporada completa) confirma que el modelo mejora con más circuitos, pero **generalizar a un
circuito nunca visto sigue siendo difícil**: cada pista tiene su propio desfase Qualy→carrera
que el modelo no infiere sin haberla visto. `PaceDelta` medio = **5.28 s**; caso *Mónaco
oculto* = MAE **5.58 s** sobre el LapTime reconstruido (1.259 vueltas).

> **Lectura honesta y siguiente paso:** "circuito totalmente nuevo" es el escenario más
> duro. El uso real del estratega es predecir **vueltas posteriores de una carrera en un
> circuito con historial**: un *split temporal* (entrenar con vueltas tempranas, predecir las
> tardías) daría métricas mucho mejores y sería la evaluación a añadir a continuación.
