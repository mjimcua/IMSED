# Guía de la práctica · Hocicos Felices (B)

Análisis Avanzado de Datos y Segmentación · Máster en MarTech (IMSED) · 28 de noviembre de 2026

## Qué hay en cada carpeta

| Carpeta | Qué es | Cuándo se usa |
|---|---|---|
| `00_datos_raw_y_enunciado/` | El caso en PDF, los 13 ficheros en bruto (`brutos/`) y las tablas preparadas (`tablas/`) | Leer el caso primero |
| `01_descripcion_fuentes/` | Qué significa cada fichero y cada columna, sus límites y cómo se unen | Se adjunta siempre |
| `02_contexto_negocio/` | La empresa, sus dinámicas, la situación, el encargo y el objetivo | Se adjunta siempre |
| `03_segmentacion/` | El análisis principal: qué segmentación explica el margen | Paso 1 |
| `04_crm_por_mascota/` | Cuánto debería comprarnos cada cliente por su mascota | Paso 2 |
| `05_propension_y_test/` | La regla de la web en vivo y el diseño del test que la comprobará | Paso 3 |
| `06_inversion_mmm/` | Dónde rinde el siguiente euro de medios | Paso 4 |
| `trabajo/` | Vacía: para lo que genere tu asistente | |

## Cómo se trabaja

1. Lee el caso (`00_datos_raw_y_enunciado/Caso_Hocicos_Felices.pdf`).
2. Abre una conversación nueva con un asistente que pueda ejecutar código (por ejemplo, Claude con análisis de datos
   o ChatGPT con intérprete de código).
3. Adjunta `01_descripcion_fuentes/datos_descripcion.xml` y `02_contexto_negocio/contexto.xml`.
4. Adjunta el XML de la carpeta del análisis y los datos que dice su LEEME. Escribe: «Sigue el análisis adjunto, paso a
   paso, y para al final de cada paso».
5. En cada paso, revisa tres cosas antes de dar el visto bueno:
   - ¿Dijo qué tipo de análisis es (descriptivo, diagnóstico, predictivo o prescriptivo)?
   - ¿Cada cifra lleva su n y su banda, y sale de código que ha ejecutado?
   - ¿Pasó las comprobaciones que tocan (azar, datos nuevos, tamaño mínimo, mezcla de variables)?
6. Guarda en `trabajo/` las tablas y la página final.

## Cómo saber si vas bien

- Cifra de control: 3.292 clientes activos en marzo y 3.553 en septiembre.
- Septiembre no se abre hasta el paso 5 del análisis de segmentación.
- Los grupos «sin dato» y «sin encuesta» se enseñan, pero no se comparan.
- El análisis completo le lleva al asistente bastante tiempo: en clase se hace hasta el paso 4; el resto, en casa.

## Qué se entrega

Una página para Lucía: a quién hablamos en noviembre, con qué, por qué canal, con qué grupo de control y cuánto dinero
hay en juego. Los datos son simulados: las diferencias son asociaciones, no causas.
