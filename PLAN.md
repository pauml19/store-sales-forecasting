# Plan del ML challenge: Store Sales – Time Series Forecasting

Entrega: **22 dic 2026** en Canvas. Somos 3 y el trabajo se reparte en 3 partes iguales.
Cada parte tiene su notebook y sus secciones del informe.

Competición: https://www.kaggle.com/competitions/store-sales-time-series-forecasting
Datos: `train.csv`, `test.csv`, `stores.csv`, `oil.csv`, `holidays_events.csv`, `transactions.csv`.
Objetivo: predecir `sales` de cada par tienda × familia (54 × 33 = 1782 series) en los 16 días de `test.csv`.
Métrica de Kaggle: RMSLE.

## Acuerdos comunes (para poder trabajar en paralelo)
- Python 3.11 o superior con `pip install -r requirements.txt`. `random_state=42` en todo lo que tenga aleatoriedad.
- Datos en bruto en `data/raw/` y **fuera de git**, porque `train.csv` supera el límite de GitHub.
  `data/README.md` explica cómo descargarlos.
- Validación: los últimos 16 días de `train` (2017-07-31 a 2017-08-15) son el *holdout*, igual que el horizonte de test.
  Para la validación cruzada, `TimeSeriesSplit`. Nunca se mezclan fechas futuras en el entrenamiento.
- Métrica principal RMSLE. Como apoyo, RMSE y MAE.
- La Parte 2 guarda `data/processed/train_feat.parquet` y `test_feat.parquet` (fuera de git) y la Parte 3 los carga.
- Figuras en `results/figures/` y métricas en `results/metrics.csv`.
- Cada uno sube su notebook ejecutado y sin errores al repo con sus propios commits.

## Parte 1 (Pau): montaje del repo, problema y EDA (hoy, 21 dic)
- Repo público en GitHub con la estructura del enunciado, `requirements.txt`, `.gitignore`, borrador del README y `data/README.md`.
- `notebooks/01_eda.ipynb`
  - **a.** Problema: regresión sobre series temporales, horizonte de 16 días, supuestos y riesgos
    (ventas a cero, tiendas que abren tarde, terremoto de abril de 2016, pagos los días 15 y fin de mes, petróleo).
  - **b.** EDA: estadísticos, nulos, distribución de `sales` (muy asimétrica, de ahí `log1p`),
    estacionalidad semanal y anual, efecto de `onpromotion`, festivos, petróleo, *outliers* y primeras hipótesis.
- Informe: secciones **1. Introducción** y **2. Descripción del dataset** (unas 3 páginas).

## Parte 2 (Harryson): preprocesado, variables y modelos
- `notebooks/02_preprocesado_modelos.ipynb`
  - **c.** Unir `stores`, `oil` (interpolar los nulos), `holidays_events` y `transactions`. Tratar lo que sale en el
    EDA (ceros antes de que abra cada tienda y semanas del terremoto). Codificar las categóricas (`family`, `store_nbr`, `type`, `cluster`) y **escalar** las numéricas
    para Ridge y KMeans con `StandardScaler` (los árboles no lo necesitan, y hay que decirlo). Variables de calendario,
    *lags* y medias móviles sin fuga de información. Objetivo en `log1p`. Justificar cada decisión.
  - **d.** Modelos: un *baseline* ingenuo (repetir la semana anterior), Ridge, Random Forest y un *boosting*
    (`HistGradientBoostingRegressor` o LightGBM). Extra: KMeans de tiendas según su perfil de ventas como variable
    nueva, para combinar no supervisado y supervisado, con el codo o la silueta para elegir k y un **gráfico de los
    grupos** (por ejemplo con PCA). Comparativa en el *holdout*.
  - Guardar los `parquet` procesados para la Parte 3.
- Informe: secciones **3. Metodología** y **4. Modelos utilizados y justificación** (unas 3 páginas).

## Parte 3 (Thaly): optimización, evaluación, conclusiones y entrega
- `notebooks/03_optimizacion_evaluacion.ipynb`
  - **e.** `RandomizedSearchCV` o `GridSearchCV` con `TimeSeriesSplit` sobre el mejor modelo de la Parte 2.
    Comparar el error de *train* y el de validación para vigilar el sobreajuste.
  - **f.** RMSLE, RMSE y MAE en el *holdout*. Predicción frente a real por familia, errores por tienda y familia,
    importancia de variables.
  - **g.** Qué funciona y qué no, limitaciones y mejoras.
  - Opcional, pero puntúa: enviar `submission.csv` a Kaggle y poner la puntuación.
- Se puede empezar ya, sin esperar a la Parte 2: montar la validación y las métricas con un modelo simple de
  variables de calendario y cambiarlo después por las variables de la Parte 2.
- Informe: secciones **5. Resultados y evaluación** y **6. Conclusiones**, más el montaje del PDF final
  (8–12 páginas, sin código, con el enlace al repo) y la **subida a Canvas**.

## Sección 7 del informe: reparto de tareas
Cada uno escribe su línea. Además, el README del repo lleva una tabla con quién hizo cada parte.

## Cobertura del enunciado

| Requisito del enunciado | Dónde se cubre | Parte | Estado |
|---|---|---|---|
| a. Objetivo, tipo de problema, supuestos y riesgos | `01_eda`, sección a; informe 1 | 1 | Hecho |
| b. Estadísticos, distribuciones, correlaciones, outliers, gráficos, hipótesis | `01_eda`, sección b; informe 2 | 1 | Hecho |
| c. Limpieza (nulos, duplicados, incoherencias) | Detectado en `01_eda`, se aplica en `02` | 1 y 2 | Pendiente en `02` |
| c. Escalado y codificación de categóricas, con justificación | `02` | 2 | Pendiente |
| d. Al menos un modelo justificado y entrenado | `02` | 2 | Pendiente |
| d. Comparativa de modelos (valorado) | `02` | 2 | Pendiente |
| d. Supervisado + no supervisado (valorado) | KMeans de tiendas en `02` | 2 | Pendiente |
| e. Búsqueda de hiperparámetros, validación cruzada, control del sobreajuste | `03` | 3 | Pendiente |
| f. Métricas, análisis de resultados, interpretación de errores, gráficos | `03` (y gráfico de grupos en `02`) | 3 | Pendiente |
| g. Qué funciona, limitaciones y mejoras | `03`; informe 6 | 3 | Pendiente |
| Repo con `data/`, `notebooks/`, `results/`, `README.md`, `requirements.txt` | Raíz del repo | 1 | Hecho |
| Código ejecutable, ordenado, con semillas | Todos los notebooks | Todas | Hecho en `01` |
| `results/metrics.csv` con las métricas | `02` y `03` | 2 y 3 | Pendiente |
| Informe PDF de 8-12 páginas, sin código, 7 secciones | `informe/Informe_ML_challenge.docx` | Todas | 1, 2 y 7 hechas |
| Enlace al repo público en el PDF | Informe 1 | 1 y 3 | Hecho (cambiarlo si se usa un fork) |
| Envío a Kaggle (valorado) | `03` | 3 | Pendiente |
| Subida a Canvas | | 3 | Pendiente |

Si al final se trabaja en un fork, hay que cambiar el enlace del repo en la portada del informe y en el README
por el del fork.

## Calendario
- **21 dic**: Parte 1 subida al repo.
- **22 dic por la mañana** (hora de España): Partes 2 y 3 subidas al repo.
- **22 dic por la tarde**: la Parte 3 monta el PDF y lo sube a Canvas antes de la hora límite.
  Pau está de viaje sin conexión desde la noche del 21 y no puede entregar el 22.
