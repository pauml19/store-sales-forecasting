# Predicción de ventas de supermercado (Kaggle Store Sales)

Proyecto de la asignatura de Machine Learning del Máster en Inteligencia Artificial de la Universidad Europea.
Trabajamos con el reto de Kaggle [Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting),
que consiste en predecir las ventas diarias de 54 tiendas de Corporación Favorita (Ecuador) para 33 familias de
producto durante 16 días. Para ello hay casi cinco años de histórico, además de promociones, festivos y el precio del petróleo.

## El problema

- Es un problema supervisado de regresión sobre 1782 series temporales (una por tienda y familia).
- El histórico va del 1 de enero de 2013 al 15 de agosto de 2017, unos 3 millones de filas, y hay que predecir del 16 al 31 de agosto de 2017.
- La métrica de Kaggle es el RMSLE. También miramos RMSE y MAE.
- Validamos con los últimos 16 días de `train` y con `TimeSeriesSplit`.
- Como parte no supervisada, agrupamos las tiendas con KMeans según su perfil de ventas y usamos el grupo como variable.

## Estructura

```
├── data/                 # instrucciones para descargar los datos (no se suben)
├── notebooks/
│   ├── 01_eda.ipynb                        # comprensión del problema y EDA
│   ├── 02_preprocesado_modelos.ipynb       # limpieza, variables y modelos
│   └── 03_optimizacion_evaluacion.ipynb    # ajuste, evaluación y conclusiones
├── results/
│   ├── figures/          # figuras de los notebooks
│   └── metrics.csv       # métricas de los modelos
├── informe/              # informe final en PDF
├── docs/                 # enunciado de la actividad
├── PLAN.md               # reparto del trabajo y acuerdos comunes
├── README.md
└── requirements.txt
```

## Cómo reproducirlo

```bash
git clone https://github.com/pauml19/store-sales-forecasting.git
cd store-sales-forecasting
python -m venv .venv
.venv\Scripts\activate        # en Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
```

1. Descargar los datos en `data/raw/` siguiendo [`data/README.md`](data/README.md).
2. Ejecutar los notebooks en orden (`01`, `02` y `03`). El `02` genera los datos procesados que usa el `03`.

Todo lo que tiene aleatoriedad usa `random_state=42`.

## Hallazgos principales del EDA

Ver [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb).

- Los datos llegan limpios (sin duplicados y con todas las series completas), pero casi un tercio de las ventas son cero, sobre todo por tiendas que abren a mitad del histórico y familias que casi no venden.
- `sales` es muy asimétrica, así que trabajamos en escala `log1p`, la misma que usa la métrica RMSLE.
- La estacionalidad semanal domina: el domingo se vende un 29 % más que la media. Las ventas también suben alrededor del cobro de fin de mes y en Navidad.
- Las promociones aumentan las ventas en casi todas las familias. El petróleo solo se relaciona con las ventas a través de la tendencia.
- Las transacciones explican mucho, pero no están en `test`. En abril de 2016 hay un pico que coincide con el terremoto de Manabí, que aparece en la tabla de eventos, y conviene aislarlo.

![Ventas totales diarias](results/figures/02_ventas_totales_tiempo.png)

## Resultados

Comparación de la Parte 2, con hiperparámetros sin ajustar ([`notebooks/02_preprocesado_modelos.ipynb`](notebooks/02_preprocesado_modelos.ipynb)).
La validación cruzada son tres bloques de 16 días y el *holdout*, los últimos 16 días de `train`.

| Modelo | RMSLE medio en CV | RMSLE holdout | RMSE holdout | MAE holdout |
|---|---|---|---|---|
| Baseline (repetir la última semana) | 0,521 | 0,617 | 348,4 | 96,5 |
| Ridge | 0,415 | 0,505 | 272,7 | 82,5 |
| Random Forest | 0,397 | 0,421 | 233,7 | 65,3 |
| **Boosting** | **0,391** | **0,409** | **220,1** | **63,1** |

Modelo optimizado de la Parte 3 ([`notebooks/03_optimizacion_evaluacion.ipynb`](notebooks/03_optimizacion_evaluacion.ipynb)): RMSLE de 0,390 en CV y 0,402 en el *holdout*, con RMSE de 228,6 y MAE de 65,3. Puntuación en Kaggle: 0,437.

## Equipo

| Parte | Responsable | Contenido |
|---|---|---|
| 1 | Pau Marcilla Lacarra | Repositorio, comprensión del problema, EDA, secciones 1–2 del informe |
| 2 | Harryson | Preprocesado, variables, modelos, secciones 3–4 del informe |
| 3 | Thaly | Optimización, evaluación, conclusiones, secciones 5–6 y montaje del informe |
