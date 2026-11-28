# La inversión en medios con el MMM

**Sale en las láminas:**
- El modelo, probado con semanas nuevas
- Dónde rinde el siguiente euro
- Simulador: mueve el presupuesto
- La decisión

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

## Lo que tiene que salir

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
