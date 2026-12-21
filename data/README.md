# Datos

Los datos no están en el repositorio: `train.csv` pesa más de 100 MB, el límite de GitHub.

## Cómo obtenerlos

1. Entrar en la competición [Store Sales – Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data) con una cuenta de Kaggle y aceptar las reglas (botón *Join Competition*).
2. Descargar el ZIP desde la pestaña *Data* (botón *Download All*).
   También se puede usar la API de Kaggle:
   ```
   kaggle competitions download -c store-sales-time-series-forecasting
   ```
3. Descomprimir los CSV en `data/raw/`.

Debe quedar así:

```
data/raw/
├── train.csv
├── test.csv
├── stores.csv
├── oil.csv
├── holidays_events.csv
├── transactions.csv
└── sample_submission.csv
```

`data/processed/` lo genera el notebook `02_preprocesado_modelos.ipynb` y tampoco se sube.
