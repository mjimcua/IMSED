# 03 · Segmentación por margen

**Pregunta.** ¿Qué segmentación de clientes explica mejor el margen que deja cada cliente al año, y qué harías con ella?

**Adjunta.** 01, 02, `analisis_segmentacion.xml` y las dos tablas de clientes de `00_datos_raw_y_enunciado/tablas/`.

**El KPI, desde cero.** El margen (`margen_12m`) ya viene calculado en las tablas. Si quieres ver de dónde sale,
`calculo_margen.xml` lo calcula desde `brutos/` (pedidos, líneas y productos), con la limpieza previa, y lo compara con
la tabla: tiene que coincidir en los 3.292 clientes de marzo.

**El dataset, desde cero.** Las dos tablas de `00_datos_raw_y_enunciado/tablas/` son el dataset de trabajo: una fila
por cliente activo que junta la ficha, los pedidos, las mascotas, la encuesta y la navegación. `dataset_trabajo.xml`
las construye desde `brutos/` y las compara con las preparadas: tienen que salir iguales, columna a columna.

**Paso a paso.** El análisis se hace por partes, cada una con su XML y su prompt en `soluciones/`:
`exploracion_dueno.xml` (¿separa el margen el dueño?, prompt 04a), `exploracion_mascota.xml` (¿y la mascota?, con
septiembre y el canal, prompt 04b) y `como_esta_fuga.xml` (quién se está yendo, prompt 04c). `analisis_segmentacion.xml`
es el método completo, que hace las tres de una vez (prompt 04).

**Cómo saber si va bien.** En el paso 3 la cifra de control tiene que dar 3.292 clientes en marzo. Cada paso tiene que
empezar diciendo qué tipo de análisis es y terminar con sus comprobaciones. Si el asistente no para al final de cada
paso, recuérdaselo: está en `parada`.
