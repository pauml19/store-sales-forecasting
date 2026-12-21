## 1. Introducción y contexto del problema

Corporación Favorita es una de las mayores cadenas de supermercados de Ecuador. En un supermercado, prever bien la
demanda decide cuánto se pide a cada proveedor. Si la previsión se queda corta, faltan productos en las estanterías,
y si se pasa, sobra stock que en el caso de los perecederos acaba en la basura. El reto *Store Sales - Time Series
Forecasting* de Kaggle plantea justo esta tarea con datos reales de la cadena.

El objetivo es predecir las ventas diarias de 54 tiendas para 33 familias de producto durante los 16 días que siguen
al final del histórico, del 16 al 31 de agosto de 2017. Cada combinación de tienda y familia es una serie temporal,
así que se trata de predecir 1782 series a la vez.

Es un problema supervisado de regresión, porque la variable objetivo (`sales`) es numérica y continua y para el
entrenamiento tenemos su valor real durante casi cinco años. Lo particular es que los datos tienen orden temporal,
lo que condiciona la validación y la construcción de variables. No se puede entrenar con información posterior a la
fecha que se predice, y el horizonte de 16 días obliga a que cualquier retardo de las ventas sea de al menos 16 días.

Además de las ventas, el reto aporta información de contexto que puede explicar parte de la demanda, como el número de
productos en promoción, el calendario de festivos de Ecuador, el precio diario del petróleo (la economía del país
depende mucho de él), las transacciones de cada tienda y la ciudad, el tipo y el grupo de cada tienda.

Kaggle evalúa las predicciones con el RMSLE, que calcula el error sobre el logaritmo de las ventas. Así, una familia
que vende miles de unidades no domina el error frente a otra que vende unas pocas, y quedarse corto penaliza más que
pasarse, algo coherente con el coste de quedarse sin producto en tienda.

Partimos de tres supuestos. El primero es que el comportamiento de los últimos años se mantiene en las dos semanas
que hay que predecir. El segundo, que las promociones, los festivos y el petróleo influyen en las ventas. Y el
tercero, que los días de cobro del sector público (el 15 y el último día de cada mes) se notan en la demanda. Los principales riesgos son las muchas series con
ventas a cero, las tiendas que abren a mitad del histórico, el terremoto de abril de 2016, que según la propia
descripción de la competición alteró las ventas durante semanas, y la fuga de información si las variables no respetan el horizonte de predicción.

El trabajo sigue las fases del enunciado, con la comprensión del problema y análisis exploratorio (notebook `01_eda`),
preprocesado y modelos (`02_preprocesado_modelos`), y optimización y evaluación (`03_optimizacion_evaluacion`).
El código está en el repositorio del proyecto: https://github.com/pauml19/store-sales-forecasting.
