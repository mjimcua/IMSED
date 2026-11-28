# Paso 1 · ¿Separa el margen el dueño?

**Sale en las láminas:**
- El margen, en conjunto
- Primera pregunta: ¿separa el dueño?
- La renta del dueño y el margen
- Ninguna variable del dueño separa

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
4. 03_segmentacion/exploracion_dueno.xml: lo que tienes que hacer: ¿separa el margen lo que sabemos del dueño? Síguelo paso a paso.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Para que el resultado sea el mismo cada vez que se ejecute, fija estas decisiones:
- Distancia de una variable: reparte los clientes por sus grupos, deja fuera "sin dato", "sin encuesta" y los grupos
  de menos de 100 clientes, calcula el margen medio de cada grupo que queda y resta el más bajo al más alto.
- Azar: para cada variable, un generador nuevo numpy.random.default_rng(28112026); con los grupos que entran en la
  distancia, 1.000 repartos de las etiquetas con generador.permutation; en cada uno, la distancia entre el margen
  medio más alto y el más bajo. Lo que da el azar es el percentil 95 de esas 1.000 distancias.

Empieza por el paso 1 (el KPI en conjunto).
```

## Lo que tiene que salir

**El KPI en conjunto.** 3.292 clientes en marzo (la cifra de control). Margen medio 98,6 €, mediana
49,7 €; el 20 % que más deja aporta el 61,3 % del margen. Conversión a 30 días 35,8 %; ticket 49,2 €.

**Las variables del dueño.**

| Variable | Distancia | Al azar (p95) | Supera al azar |
|---|---|---|---|
| tramo_edad | 6,9 € | 17,7 € | no |
| tipo_hogar | 5,8 € | 18,3 € | no |
| renta_tramo | 9,7 € | 13,3 € | no |
| comunidad_autonoma | 22,0 € | 38,1 € | no |

**La gráfica, con la renta.** baja 105,2 € ± 8,9 (n = 1.026); media 96,0 € ± 6,8 (n = 1.257); alta 95,5 € ± 8,2 (n = 910). Las bandas se tocan y la distancia, 9,7 €, es menor
que la que da el azar, 13,3 €.

**Qué significa.** Ninguna variable del dueño separa el margen más de lo que lo separaría un reparto al azar. Lo que
es el dueño no nos sirve para segmentar el margen. Datos simulados: asociaciones, no causas.

Comprobado con `codigo/comprobar_pasos_caso.py`.
