# Los tres casos que salen de los datos

Tres prompts completos, uno por caso. Cada uno se copia entero en un asistente que pueda ejecutar código y lee del
repositorio todo lo que necesita: no hay que adjuntar nada. Debajo de cada prompt está lo que tiene que salir.

1. **Caso CRM** (prompt 06): a los clientes que nos compran menos de lo que come su mascota, una campaña con control.
2. **Caso web en vivo** (prompt 07): qué hace en la web quien está cerca de su primera compra, la regla que lo
   aprovecha y el test que la comprueba.
3. **Caso MMM** (prompt 08): dónde rinde el siguiente euro de medios y cómo probarlo.

Los datos son simulados para la clase.

---

## 1. Caso CRM: campaña para quien compra menos de lo que come su mascota

Fichero propio: [`06_cuota_mascota.md`](06_cuota_mascota.md). Sale en las láminas: Por debajo, en lo esperado y por encima, Campaña de CRM: la decisión.

### Prompt

```text
Vas a trabajar con el caso Hocicos Felices. Todo lo que necesitas está en el repositorio público
https://github.com/mjimcua/imsed (rama main). No uses ningún otro fichero ni nada que yo te pegue aparte.

Cómo leerlo:
- Si puedes ejecutar comandos, clónalo: git clone https://github.com/mjimcua/imsed.git
- Si no, descarga cada fichero con su dirección: https://raw.githubusercontent.com/mjimcua/imsed/main/<ruta>
- Si no tienes acceso a internet, dímelo y para: te adjuntaré el repositorio en un zip.

Lee estos ficheros enteros antes de empezar, en este orden:
1. 02_contexto_negocio/contexto.xml: el negocio: la empresa, cómo gana dinero, el catálogo, sus dinámicas, la situación, el encargo y el objetivo.
2. 01_descripcion_fuentes/datos_descripcion.xml: qué significa cada fichero y cada columna, sus reglas, sus problemas de calidad y cómo se unen.
3. 04_crm_por_mascota/racion_revisada.xml: la ración revisada: la fórmula y los factores exactos. Úsala tal cual.
4. 04_crm_por_mascota/analisis_cuota_mascota.xml: lo que tienes que hacer: el análisis de la cuota. Síguelo.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).
- 00_datos_raw_y_enunciado/brutos/mascotas.csv: una fila por mascota: especie, tamaño, peso y fecha de nacimiento.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Para que el resultado sea el mismo cada vez que se ejecute, fija estas decisiones:
- Cuota = kg_mes_12m ÷ la ración del cliente (la suma de sus mascotas).
- Tramos: por debajo, 0,3 o menos; compra parte, más de 0,3 hasta 0,7; en lo esperado, más de 0,7 hasta 1,3;
  por encima, más de 1,3.
- En el paso 5 (proponer una acción por grupo y lo que valdría), la acción de los que están por debajo va solo a los que tienen frecuencia_12m de 2 o más. Supón que
  un 10 % de ellos pasa a comprar parte y valóralo con la diferencia de margen medio entre los dos tramos.

Empieza por el paso 1 (los kilos al mes que come cada mascota).
```

### Lo que tiene que salir

- Clientes con ración: 3.120; sin ración (ni perro ni gato): 172. Cuota mediana: 45 %.

| Tramo | n | Conversión a 30 días | Margen al año | Pedidos al año |
|---|---|---|---|---|
| por debajo (<30 %) | 1.188 | 20,2 % | 27,0 € | 1,7 |
| compra parte (30-70 %) | 933 | 38,6 % | 100,1 € | 5,2 |
| en lo esperado (70-130 %) | 885 | 52,7 % | 203,6 € | 8,9 |
| por encima (>130 %) | 114 | 50,0 % | 143,9 € | 8,5 |

- La campaña de CRM: 504 clientes por debajo con dos pedidos o más, 41,8 € de margen medio; los que compran
  parte, 100,1 €. Si un 10 % pasa a comprar parte: unos 2.934 € más de margen al año, antes del coste
  del descuento.

Comprobado con `codigo/casos_v2_datos.py`.

---

## 2. Caso web en vivo: la idea, la regla y su test

Fichero propio: [`07_test_primera_compra.md`](07_test_primera_compra.md). Sale en las láminas: Lo que hace en la web, Señales de un visitante nuevo, Cómo se monta el test, Qué salió, Lo que se decidió.

### Prompt

```text
Vas a trabajar con el caso Hocicos Felices. Todo lo que necesitas está en el repositorio público
https://github.com/mjimcua/imsed (rama main). No uses ningún otro fichero ni nada que yo te pegue aparte.

Cómo leerlo:
- Si puedes ejecutar comandos, clónalo: git clone https://github.com/mjimcua/imsed.git
- Si no, descarga cada fichero con su dirección: https://raw.githubusercontent.com/mjimcua/imsed/main/<ruta>
- Si no tienes acceso a internet, dímelo y para: te adjuntaré el repositorio en un zip.

Lee estos ficheros enteros antes de empezar, en este orden:
1. 02_contexto_negocio/contexto.xml: el negocio: la empresa, cómo gana dinero, el catálogo, sus dinámicas, la situación, el encargo y el objetivo.
2. 01_descripcion_fuentes/datos_descripcion.xml: qué significa cada fichero y cada columna, sus reglas, sus problemas de calidad y cómo se unen.
3. 05_propension_y_test/propension_senales.xml: primera parte: de dónde sale la idea. Qué hace en la web quien está cerca de su primera compra y qué regla en vivo lo aprovecha. Síguelo.
4. 05_propension_y_test/analisis_test_primera_compra.xml: segunda parte: el análisis del test que comprueba esa regla. Síguelo después.

Datos:
- 00_datos_raw_y_enunciado/tablas/sesiones_visitantes_simulado.csv: una fila por sesión de un visitante sin cuenta: las dos señales y si compró. Simulado para la clase.
- 00_datos_raw_y_enunciado/tablas/test_primera_compra_simulado.csv: una fila por visitante del test: grupo (control u oferta) y primera_compra, de 0 o 1. Simulado para la clase.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Hazlo en dos partes y para entre una y otra:
1. La idea: sigue propension_senales.xml. Cuando tengas tu regla en JSON, compárala con
   05_propension_y_test/regla_primera_compra.json, la que se puso en la web, y dime en qué se parecen y en qué no.
2. El test: sigue analisis_test_primera_compra.xml y termina con la decisión: escalar, repetir o parar, con el
   grupo de control que dejarías y qué mirarías a 90 días.
```

### Lo que tiene que salir

**La idea (primera parte).** 40.000 sesiones.

| Info nutricional | Líneas sensible o dieta | Sesiones | Compra |
|---|---|---|---|
| no | no | 21.819 | 2,1 % |
| no | sí | 9.432 | 3,6 % |
| sí | no | 6.170 | 3,9 % |
| sí | sí | 2.579 | 8,4 % |

Con las dos señales compra el 8,4 %, frente al 2,1 % sin ninguna: unas 4 veces más. Es
alguien con una mascota con un problema alimentario que está leyendo si el producto le sirve. La regla: a un visitante
sin cuenta con las dos señales en la misma sesión, un banner en la ficha con un 10 % en su primera compra, con un grupo
de control sorteado por visitante (`regla_primera_compra.json`). Para ver 3 puntos sobre el 8,4 % hacen falta unos
1.365 visitantes por grupo (la lámina da 1.397 porque usa el 8,6 % del control
del test); el test usó 3.000.

**El test (segunda parte).** 3.000 visitantes por grupo. Control 8,6 %, oferta 10,7 %: diferencia de
2,1 puntos con una banda del 95 % de ±1,5. Por cada 1.000 visitantes: 20,7 clientes de más;
margen del primer pedido -132 €; margen del primer año 2.627 € (supuesto: 150 € por cliente).

**La decisión.** Escalar a los visitantes con las dos señales, con un 10 % de control, y mirar a 90 días si esos
clientes repiten. Se puede ver funcionando en la demo de la tienda (regla de primera compra en vivo).

Comprobado con `codigo/casos_v2_datos.py`.

---

## 3. Caso MMM: dónde rinde el siguiente euro de medios

Fichero propio: [`08_inversion_mmm.md`](08_inversion_mmm.md). Sale en las láminas: El modelo, probado con semanas nuevas, Dónde rinde el siguiente euro, Simulador: mueve el presupuesto, La decisión.

### Prompt

```text
Vas a trabajar con el caso Hocicos Felices. Todo lo que necesitas está en el repositorio público
https://github.com/mjimcua/imsed (rama main). No uses ningún otro fichero ni nada que yo te pegue aparte.

Cómo leerlo:
- Si puedes ejecutar comandos, clónalo: git clone https://github.com/mjimcua/imsed.git
- Si no, descarga cada fichero con su dirección: https://raw.githubusercontent.com/mjimcua/imsed/main/<ruta>
- Si no tienes acceso a internet, dímelo y para: te adjuntaré el repositorio en un zip.

Lee estos ficheros enteros antes de empezar, en este orden:
1. 02_contexto_negocio/contexto.xml: el negocio: la empresa, cómo gana dinero, el catálogo, sus dinámicas, la situación, el encargo y el objetivo.
2. 01_descripcion_fuentes/datos_descripcion.xml: qué significa cada fichero y cada columna, sus reglas, sus problemas de calidad y cómo se unen.
3. 06_inversion_mmm/analisis_inversion_mmm.xml: lo que tienes que hacer: construir el MMM, analizarlo y proponer la siguiente mejor acción. Síguelo.

Datos:
- 00_datos_raw_y_enunciado/brutos/mmm_semanal.csv: 103 semanas de inversión por canal y clientes nuevos de la web.
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Empieza por el paso 1 del análisis preliminar (describir la inversión de cada canal antes de modelar).
```

### Lo que tiene que salir

- Cifras de control: 103 semanas y 16.840 clientes nuevos.
- Prueba con semanas nuevas: R² 0,752 en las 91 del ajuste y -0,136 en las 12 nuevas;
  error medio 13,3 clientes por semana, frente a 11,6 prediciendo la media. No predice mejor que la media.
- Modelo con las 103 semanas: R² 0,736; la base explica 8.850 clientes.

| Canal | Retardo | Media de saturación (€) | Efecto máximo (clientes/semana) |
|---|---|---|---|
| generico | 0,0 | 2.752 | 17,31 |
| nicho | 0,0 | 3.342 | 81,56 |
| social | 0,4 | 33.106 | 254,02 |
| display | 0,0 | 7.952 | 63,33 |
| afiliados | 0,6 | 10.453 | 137,74 |
| marca | 0,0 | 287 | 0,00 |
| accesorios | 0,0 | 13.597 | 9,06 |

- Siguiente mejor acción: mover 1.000 € a la semana de accesorios a nicho durante 13 semanas: +157 clientes
  (de +85 a +180), y probarlo antes con un test por regiones.

Comprobado con `codigo/comprobar_prompt_mmm.py`: siguiendo el prompt sale el mismo modelo que el de las láminas.
