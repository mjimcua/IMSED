# 01 · Descripción de las fuentes

**Por qué.** Ni tú ni el asistente conocéis los datos. Un CSV solo dice nombres de columnas; lo que significa cada
fila, qué valores puede tomar una columna o qué está mal hay que contarlo.

**Estructura.** `fuentes` > `general` (reglas para todos los ficheros) > una `fuente` por fichero, con `proceso`,
`fila`, `columnas`, `calidad`, `validacion` y `poblacion`. Al final, `uniones`: cómo se unen los ficheros. La última
fuente describe las dos tablas ya preparadas de `00_datos_raw_y_enunciado/tablas/`.

**Cuándo.** Se adjunta siempre, en todos los análisis.
