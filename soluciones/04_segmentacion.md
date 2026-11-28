# El análisis de segmentación, de una vez (04a, 04b y 04c juntos)

**Sale en las láminas:**
- El dueño no separa; la mascota, sí
- Qué mascota deja más
- Se repite en septiembre
- Quién se está yendo

**Cómo se usa.** Copia el prompt entero en un asistente que pueda ejecutar código (por ejemplo, Claude o ChatGPT con
análisis de datos). El prompt le dice qué leer del repositorio; no hace falta adjuntar nada. Si el asistente no tiene
acceso a internet, descarga el repositorio en zip (botón «Code» > «Download ZIP») y adjúntalo.

## Prompt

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
3. 03_segmentacion/dataset_trabajo.xml: cómo está hecho el dataset y qué columnas hemos creado nosotros.
4. 03_segmentacion/analisis_segmentacion.xml: lo que tienes que hacer: el análisis de segmentación. Síguelo paso a paso.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion.csv: el mismo dataset al 27/09/2026, para confirmar (3.553).

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Para que el resultado sea el mismo cada vez que se ejecute, fija estas decisiones:
- Cuánto separa el margen una variable (paso 4, cortar con una variable cada vez, y paso 5, comprobar lo que más
  separa) se mide con su distancia: reparte los clientes por los grupos
  de la variable, deja fuera "sin dato", "sin encuesta" y los grupos de menos de 100 clientes, calcula el margen
  medio de cada grupo que queda y resta el más bajo al más alto. Ordena las variables por esa distancia.
- Reparto al azar del paso 5 (comprobar lo que más separa): un generador nuevo para cada variable,
  numpy.random.default_rng(28112026). Para cada variable, quédate con los grupos con dato y de 100 clientes o más;
  en cada uno de los 1.000 repartos baraja las etiquetas con generador.permutation, calcula el margen medio de cada
  grupo y guarda la distancia entre el más alto y el más bajo. Lo que sale al azar es el percentil 95 de esas 1.000
  distancias.
- Qué grupos se juntan (paso 5): con los grupos que entran en la distancia, ordenados de más a menos margen, compara cada uno
  con su vecino. Hueco = (margen medio - banda) del de más margen menos (margen medio + banda) del de menos margen.
  Si el hueco es cero o negativo, las bandas se tocan y los dos grupos se juntan. Hazlo en marzo y en septiembre.
- Robustez del paso 5 (variables con tres grupos o más): quita el grupo de un extremo que más se aleja de su vecino (compara la
  diferencia de margen medio del primero con el segundo y la del último con el penúltimo; quita el de la mayor) y
  recalcula la distancia y el azar sin sus clientes, con el mismo método y un generador nuevo con la misma semilla.
- Segmentos del paso 6 (elegir los segmentos y ver quién se está yendo), sin solapes y en este orden: 1) problema_alimentario = "Sí"; 2) mascota_senior = "Sí";
  3) tipo_mascota "perro grande" o "varias mascotas".
- Fuga del paso 6 (quién se está yendo): cobertura_3m por debajo de 0,25 y frecuencia_12m de 2 o más. Para justificar el umbral, enseña
  la conversión y el margen por tramos de cobertura_3m: menos del 25 %, 25-50 %, 50-80 %, 80-120 % y 120 % o más.
- Lo que se recupera de la fuga: supón un 20 % de su margen.

Empieza por el paso 1 (planteamiento: objetivo, KPI y criterios de validación).
```

## Lo que tiene que salir

**Los siete pasos del análisis** (los de `analisis_segmentacion.xml`):

1. Planteamiento: antes de mirar los datos, el objetivo, el KPI y qué tiene que cumplir un segmento.
2. Separar los datos: marzo para buscar, septiembre para confirmar.
3. El KPI en conjunto: margen medio, mediana, cuánto deja el 20 % que más deja y la cifra de control.
4. Cortar con una variable cada vez: primero las del dueño, después las de la mascota.
5. Comprobar lo que más separa: frente al azar, qué grupos se juntan, sin el grupo extremo y, después, en septiembre.
6. Elegir dos o tres segmentos de mascota sin solapes y ver quién se está yendo.
7. Proponer la acción de noviembre, con grupo de control.

**El KPI (paso 3, el KPI en conjunto).** 3.292 clientes en marzo; margen medio 98,6 € y mediana 49,7 €; el 20 % que más deja
aporta el 61,3 % del margen; conversión a 30 días 35,8 %; ticket 49,2 €. En septiembre,
3.553 clientes y 99,8 € de media.

**Qué separa el margen (paso 4, cortar con una variable cada vez, y paso 5, comprobar frente al azar y en septiembre).**

*Qué es la distancia.* Es la diferencia de margen medio al año entre el grupo que más deja y el que menos deja dentro
de una misma variable; «cuánto separa» una variable es esa cifra. Se calcula así: se reparten los clientes por los
grupos de la variable; se dejan fuera «sin dato», «sin encuesta» y los grupos de menos de 100 clientes; se calcula el
margen medio de cada grupo que queda, y se resta el más bajo al más alto. Por ejemplo, en `tipo_mascota`: perro
grande, 185,0 €, menos otros animales, 12,9 € = 172,1 € (otros animales entra porque tiene 145 clientes). En
`canal_captacion`: búsqueda de nicho, 187,4 €, menos búsqueda genérica, 53,0 € = 134,4 €; búsqueda de accesorios deja
menos, pero tiene 79 clientes y se queda fuera.

*Qué es «al azar».* Una distancia sola no dice si es mucho: con más grupos o grupos pequeños sale más grande solo por
casualidad. Por eso se repite el cálculo 1.000 veces con los mismos clientes y los mismos tamaños de grupo, pero
repartiendo las etiquetas al azar, y se toma el percentil 95 de esas 1.000 distancias. Si la distancia real lo
supera, la variable separa el margen más de lo que lo separaría el ruido. El tipo de mascota da 172,1 € frente a
27,8 € al azar; la renta, 9,7 € frente a 13,3 €.

*Lo que no dice.* Solo mira los dos extremos, no cómo se reparten los grupos del medio. Por eso se mira además la
tabla completa de cada variable, con la banda de cada grupo.

| Variable | Familia | Distancia en marzo | Al azar (p95) | Supera al azar | Distancia en septiembre |
|---|---|---|---|---|---|
| tipo_mascota | mascota | 172,1 € | 27,8 € | sí | 173,7 € |
| canal_captacion | dueño | 134,4 € | 34,5 € | sí | 142,4 € |
| problema_alimentario | mascota | 130,8 € | 17,8 € | sí | 125,6 € |
| mascota_senior | mascota | 107,3 € | 12,9 € | sí | 101,7 € |
| numero_mascotas | mascota | 74,6 € | 11,0 € | sí | 74,7 € |
| especie_principal | mascota | 58,9 € | 9,5 € | sí | 59,9 € |
| comunidad_autonoma | dueño | 22,0 € | 38,1 € | no | 20,9 € |
| renta_tramo | dueño | 9,7 € | 13,3 € | no | 12,0 € |
| tramo_edad | dueño | 6,9 € | 17,7 € | no | 8,3 € |
| tipo_hogar | dueño | 5,8 € | 18,3 € | no | 5,0 € |

**Qué grupos se juntan (paso 5).** En `tipo_mascota`, marzo: perro grande (166-204 €) y varias mascotas (145-175 €) se tocan (se solapan 8,9 €): se juntan; varias mascotas y perro mediano no se tocan (quedan a 16,4 €); perro mediano y perro pequeño no se tocan (quedan a 38,1 €); perro pequeño y gato no se tocan (quedan a 1,8 €); gato y otros animales no se tocan (quedan a 36,5 €). Quedan 5 grupos: perro grande o varias mascotas / perro mediano / perro pequeño / gato / otros animales. En septiembre:
perro grande (168-205 €) y varias mascotas (145-177 €) se tocan (se solapan 8,8 €): se juntan; varias mascotas y perro mediano no se tocan (quedan a 17,9 €); perro mediano y perro pequeño no se tocan (quedan a 37,0 €); perro pequeño y gato no se tocan (quedan a 1,6 €); gato y otros animales no se tocan (quedan a 38,3 €). Quedan 5 grupos: perro grande o varias mascotas / perro mediano / perro pequeño / gato / otros animales. En las variables de dos grupos (problema alimentario,
mascota sénior, número de mascotas) las bandas no se tocan.

**Robustez (paso 5).** Sin otros animales (145 clientes, 12,9 €), perro grande frente a gato da 130,4 €, y el azar recalculado sin ese grupo, 21,7 €: sigue separando.

**Segmentos (paso 6, elegir los segmentos), sin solapes.**

| Segmento | n | Margen medio al año |
|---|---|---|
| problema alimentario | 485 | 185,1 € |
| mascota sénior | 387 | 167,0 € |
| perro grande o varias mascotas | 631 | 119,3 € |

**Fuga (paso 6, quién se está yendo).** 604 clientes (18,3 % de la cartera), 65,3 € de margen medio; compran en 30 días
el 6,0 %, frente al 42,5 % del resto. Margen en juego: 39.467 €; recuperar un 20 %: 7.893 €.

Comprobado con `codigo/resultados_caso_v3.py` y `codigo/comprobar_pasos_caso.py`.
