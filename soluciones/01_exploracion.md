# Exploración de los datos, antes del análisis

**Sale en las láminas:**
- Cuatro preguntas a los datos
- Dónde está el margen en juego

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
3. 03_segmentacion/dataset_trabajo.xml: cómo está hecho el dataset de trabajo y qué columnas hemos creado nosotros.
4. 03_segmentacion/exploracion_datos.xml: lo que tienes que hacer ahora: explorar. Síguelo.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Empieza por la pregunta 1 de preguntas_preparadas y espera a que te diga «siguiente». Después podré hacerte otras.
```

## Lo que tiene que salir

**Pregunta 1. ¿Qué sabemos de la mascota?** 3.292 clientes. Tipo de mascota: todos. Edad de la mascota:
3.048 (92,6 %). Encuesta: 929 (28,2 %). Sin esperado (otros animales): 145.

**Pregunta 2. ¿Quién compra menos de la mitad de lo esperado?** 1.189 de 3.147 (37,8 %).

| Cobertura | n | Parte | Margen medio |
|---|---|---|---|
| menos del 25 % | 1.097 | 34,9 % | 43,3 € |
| 25-50 % | 92 | 2,9 % | 81,8 € |
| 50-100 % | 321 | 10,2 % | 105,3 € |
| 100 % o más | 1.637 | 52,0 % | 142,9 € |

**Pregunta 3. ¿Dónde está el margen en juego?** 669 clientes con dos pedidos o más y cobertura por debajo de 0,5;
46.666 € de margen en 12 meses.

| Tipo de mascota | n | Margen en 12 meses | Cada uno |
|---|---|---|---|
| varias mascotas | 153 | 15.042 € | 98 € |
| perro grande | 70 | 8.810 € | 126 € |
| perro mediano | 100 | 8.508 € | 85 € |
| gato | 207 | 8.094 € | 39 € |
| perro pequeño | 139 | 6.212 € | 45 € |

**Pregunta 4. Margen medio al año por canal de captación.** sem_nicho 187 €, referido_veterinario 176 €, seo 116 €, sem_marca 106 €, directo 92 €, social 85 €, afiliados 54 €, sem_generico 53 €, sem_accesorios 24 €.

Comprobado con `codigo/comprobar_exploracion.py`.
