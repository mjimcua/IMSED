# Paso 2 · ¿Separa el margen la mascota? (y septiembre, y el canal)

**Sale en las láminas:**
- Segunda pregunta: ¿separa la mascota?
- El tipo de mascota y el margen
- Qué mascota deja más
- El dueño no separa; la mascota, sí
- Se repite en septiembre
- Sin buscarlo: el canal también separa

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
4. 03_segmentacion/exploracion_mascota.xml: lo que tienes que hacer: ¿separa el margen la mascota? Síguelo paso a paso.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion.csv: el mismo dataset al 27/09/2026, para confirmar (3.553).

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
- Qué grupos se juntan: con los grupos que entran en la distancia, ordenados de más a menos margen, compara cada uno
  con su vecino. Hueco = (margen medio - banda) del de más margen menos (margen medio + banda) del de menos margen.
  Si el hueco es cero o negativo, las bandas se tocan y los dos grupos se juntan. Hazlo en marzo y en septiembre.
- Robustez (variables con tres grupos o más): quita el grupo de un extremo que más se aleja de su vecino (compara la
  diferencia de margen medio del primero con el segundo y la del último con el penúltimo; quita el de la mayor) y
  recalcula la distancia y el azar sin sus clientes, con el mismo método y un generador nuevo con la misma semilla.

Empieza por el paso 1 (una tabla por variable de la mascota). Septiembre no se abre hasta el paso 4.
```

## Lo que tiene que salir

**Las variables de la mascota, en marzo y en septiembre.**

| Variable | Distancia | Al azar (p95) | Supera al azar | Distancia en septiembre |
|---|---|---|---|---|
| tipo_mascota | 172,1 € | 27,8 € | sí | 173,7 € |
| problema_alimentario | 130,8 € | 17,8 € | sí | 125,6 € |
| mascota_senior | 107,3 € | 12,9 € | sí | 101,7 € |
| numero_mascotas | 74,6 € | 11,0 € | sí | 74,7 € |

**La gráfica, con el tipo de mascota.** perro grande 185,0 € ± 18,9 (n = 386); varias mascotas 159,9 € ± 15,1 (n = 586); perro mediano 117,9 € ± 10,5 (n = 514); perro pequeño 64,5 € ± 4,8 (n = 635); gato 54,6 € ± 3,3 (n = 1.026); otros animales 12,9 € ± 1,9 (n = 145).

*Primera pregunta: ¿la variable lleva información?* La distancia, 172,1 €, es unas
6 veces la que da el azar, 27,8 €: sí.

*Segunda pregunta: ¿qué grupos son segmentos distintos?* Ordenados por margen, cada grupo con su vecino. En marzo:
perro grande (166-204 €) y varias mascotas (145-175 €) se tocan (se solapan 8,9 €): se juntan; varias mascotas y perro mediano no se tocan (quedan a 16,4 €); perro mediano y perro pequeño no se tocan (quedan a 38,1 €); perro pequeño y gato no se tocan (quedan a 1,8 €); gato y otros animales no se tocan (quedan a 36,5 €). Quedan 5 grupos: perro grande o varias mascotas / perro mediano / perro pequeño / gato / otros animales. En septiembre: perro grande (168-205 €) y varias mascotas (145-177 €) se tocan (se solapan 8,8 €): se juntan; varias mascotas y perro mediano no se tocan (quedan a 17,9 €); perro mediano y perro pequeño no se tocan (quedan a 37,0 €); perro pequeño y gato no se tocan (quedan a 1,6 €); gato y otros animales no se tocan (quedan a 38,3 €). Quedan 5 grupos: perro grande o varias mascotas / perro mediano / perro pequeño / gato / otros animales.
La propuesta ya junta perro grande y varias mascotas; perro pequeño y gato quedan los dos en «el resto».

*Robustez.* La distancia depende del grupo extremo. Sin otros animales (145 clientes, 12,9 €), perro grande frente a gato da 130,4 €, y el azar recalculado sin ese grupo, 21,7 €: sigue separando. En septiembre:
Sin otros animales (161 clientes, 13,1 €), perro grande frente a gato da 130,5 €, y el azar recalculado sin ese grupo, 21,1 €: sigue separando.

**La trampa de la mezcla: sénior dentro de cada tramo de antigüedad.**

| Antigüedad | Sénior: sí | Sénior: no |
|---|---|---|
| 0-12 meses | 117,3 € (n = 164) | 52,8 € (n = 1.308) |
| 12-24 meses | 189,1 € (n = 118) | 106,0 € (n = 569) |
| 24-36 meses | 212,8 € (n = 72) | 138,2 € (n = 276) |
| más de 36 meses | 280,9 € (n = 136) | 171,8 € (n = 225) |

La diferencia se mantiene en todos los tramos: no es solo que lleven más tiempo.

**Septiembre.** 3.553 clientes, de los que 2.685 (el 76 %) ya estaban en marzo, y las
ventanas de 12 meses comparten seis meses: se repite, pero no es una confirmación del todo independiente.

**Lo que salió sin buscarlo: el canal de captación.** Distancia 134,4 € frente a 34,5 € al azar
(142,4 € en septiembre). sem_nicho 187,4 €; referido_veterinario 175,9 €; seo 115,8 €; sem_marca 106,4 €; directo 92,5 €; social 85,4 €; afiliados 53,7 €; sem_generico 53,0 €. Se apunta como hallazgo; no es un segmento de la campaña.

**Qué significa.** La hipótesis de Carmen se sostiene en estos datos: la mascota separa el margen y el dueño no.
Datos simulados: asociaciones, no causas.

Comprobado con `codigo/comprobar_pasos_caso.py`.
