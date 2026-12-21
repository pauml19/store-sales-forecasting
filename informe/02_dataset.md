## 2. Descripción del dataset

Los datos vienen de la competición de Kaggle y se reparten en seis tablas. Todo el análisis de esta sección está en
el notebook `01_eda.ipynb`, y las figuras están en `results/figures/`.

| Tabla | Filas | Contenido |
|---|---|---|
| `train.csv` | 3.000.888 | Ventas diarias por tienda y familia, del 1 de enero de 2013 al 15 de agosto de 2017, con el número de productos en promoción |
| `test.csv` | 28.512 | Las mismas columnas sin `sales`, del 16 al 31 de agosto de 2017 |
| `stores.csv` | 54 | Ciudad, provincia, tipo (A-E) y grupo (`cluster`) de cada tienda |
| `oil.csv` | 1.218 | Precio diario del petróleo WTI en días laborables |
| `holidays_events.csv` | 350 | Festivos y eventos de Ecuador, con su ámbito (nacional, regional o local) y si se trasladaron |
| `transactions.csv` | 83.488 | Número de tickets por tienda y día, solo en el periodo de entrenamiento |

**Calidad.** No hay filas duplicadas y cada fecha tiene las 1782 series completas. Solo faltan los 25 de diciembre,
que las tiendas cierran, y los únicos nulos son 43 precios del petróleo, al que además le faltan los fines de semana.
Lo que sí hay son muchos ceros. Casi un tercio de las filas de `train` tienen ventas nulas, y en la mayoría de casos
no es que no haya demanda. Ocho tiendas abren a mitad del histórico y hasta entonces aparecen con ventas a cero, y
familias como BOOKS o BABY CARE casi nunca venden. Hay 53 series que no venden nada en todo el periodo.

**Variable objetivo.** La mediana de `sales` es 11 unidades, pero hay días con más de 100.000. En escala logarítmica
(`log1p`) la distribución es mucho más regular (figura `01_distribucion_ventas`), y como la métrica de Kaggle también
trabaja con logaritmos, los modelos se entrenan sobre esa transformación.

**Tendencia y estacionalidad.** Las ventas totales crecen cada año, aunque cada vez menos (figura
`02_ventas_totales_tiempo`). El 1 de enero casi no se vende nada. En 2014 y a mediados de 2015 hay saltos de nivel
que parecen más un cambio en el registro de los datos que demanda real. En abril de 2016 hay además un pico que se
explica con la tabla de eventos, donde aparece el terremoto de Manabí marcado del 16 de abril al 16 de mayo. En
esos días la venta media es un 17 % más alta que el mes anterior, aunque casi todo el salto está en la primera
semana y sobre todo en GROCERY I (figura `10_terremoto`). Lo que más se nota es la semana, con el
domingo un 29 % por encima de la media y el jueves como peor día (figura `03_estacionalidad`). Dentro del mes, las
ventas suben alrededor del cobro de fin de mes y algo menos después del 15. Diciembre es el mes más fuerte y su
máximo cae el día 23.

**Familias y tiendas.** GROCERY I y BEVERAGES suman más de la mitad de las ventas (figura `04_ventas_por_familia`).
El tipo de tienda separa bastante bien el volumen, y las de tipo A venden de media el doble que las de tipo D o B
(figura `05_tiendas_tipo_cluster`).

**Variables de contexto.**
- *Promociones.* Una de cada cinco filas tiene algún producto en promoción. En casi todas las familias la venta
  media con promoción es mayor que sin ella (figura `06_efecto_promociones`), y como `onpromotion` también está en
  `test`, se puede usar directamente.
- *Petróleo.* Su correlación con las ventas es negativa y fuerte (figura `07_petroleo_ventas`), pero sale de dos
  tendencias que van en sentido contrario. El petróleo se hunde a finales de 2014 mientras las ventas siguen
  creciendo, así que no esperamos que aporte mucho a dos semanas vista.
- *Festivos.* Los festivos nacionales no tienen un efecto único. En lunes o viernes, que suelen ser puentes, suben
  las ventas, y a mitad de semana o en sábado las bajan. Hay que tener en cuenta el día en que caen, los traslados y
  unir los festivos locales y regionales con la ciudad y la provincia de cada tienda.
- *Transacciones.* Es la variable más ligada a las ventas (correlación de 0,84 por tienda y día), pero no existe
  en `test` y por eso no se puede usar tal cual.

En la figura `08_correlaciones` se ven estas relaciones a nivel diario. Casi todas las correlaciones fuertes vienen
de la tendencia, y el día de cobro por sí solo no se relaciona con las ventas, porque su efecto aparece en los días
de alrededor.

**Outliers.** Solo un 1,75 % de las filas está por encima de Q3 + 3 IQR de su propia serie (figura
`09_outliers_familias`). Los valores más altos son de las semanas posteriores al terremoto. Como son ventas reales,
no los eliminamos, y proponemos marcar ese periodo o dejarlo fuera del entrenamiento.

Con todo esto, el resto del trabajo entrena sobre `log1p(sales)` desde 2016, usa solo retardos de 16 días o más,
rellena el petróleo, construye los festivos por ámbito, deja fuera las transacciones como variable directa y predice
cero en las series que no venden.
