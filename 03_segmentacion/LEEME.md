# 03 · Segmentación por margen

**Pregunta.** ¿Qué segmentación de clientes explica mejor el margen que deja cada cliente al año, y qué harías con ella?

**Adjunta.** 01, 02, `analisis_segmentacion.xml` y las dos tablas de clientes de `00_datos_raw_y_enunciado/tablas/`.

**El KPI, desde cero.** El margen (`margen_12m`) ya viene calculado en las tablas. Si quieres ver de dónde sale,
`calculo_margen.xml` lo calcula desde `brutos/` (pedidos, líneas y productos), con la limpieza previa, y lo compara con
la tabla: tiene que coincidir en los 3.292 clientes de marzo.

**El dataset, desde cero.** Las dos tablas de `00_datos_raw_y_enunciado/tablas/` son el dataset de trabajo: una fila
por cliente activo que junta la ficha, los pedidos, las mascotas, la encuesta y la navegación. `dataset_trabajo.xml`
las construye desde `brutos/` y las compara con las preparadas: tienen que salir iguales, columna a columna.

**Antes del análisis, explorar.** `exploracion_datos.xml` carga el contexto, las fuentes y el dataset de marzo y
contesta preguntas sueltas con cifras y gráficas. Trae cuatro preguntas preparadas y dice qué datos hemos creado
nosotros (el esperado y la cobertura).

**Cómo saber si va bien.** En el paso 3 la cifra de control tiene que dar 3.292 clientes en marzo. Cada paso tiene que
empezar diciendo qué tipo de análisis es y terminar con sus comprobaciones. Si el asistente no para al final de cada
paso, recuérdaselo: está en `parada`.
