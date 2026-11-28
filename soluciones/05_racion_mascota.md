# La ración: lo que come cada mascota (la idea feliz)

**Sale en las láminas:**
- La idea feliz: lo que come cada mascota
- Lo que come una mascota
- La ración, recopilada por un LLM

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
2. 04_crm_por_mascota/prompt_racion_mascota.xml: lo que tienes que hacer: recopilar la ración. Síguelo.

Datos:
- ninguno: este paso es conocimiento del sector, no sale de nuestros datos.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Cuando tengas la tabla, compárala con 04_crm_por_mascota/racion_revisada.xml, que es la ración que revisamos y
usamos en el análisis: dime en qué factores coincide y en cuáles no.
```

## Lo que tiene que salir

Este es el único paso que no tiene una cifra exacta: lo recopila un LLM y cada ejecución puede elegir un factor
algo distinto. Por eso la ración que se usa después está fija en `04_crm_por_mascota/racion_revisada.xml`. Con ella,
un perro come al mes:

| Peso | Adulto (factor 1,6) | Sénior (factor 1,4) |
|---|---|---|
| 2 kg | 1,59 kg | 1,39 kg |
| 5 kg | 3,16 kg | 2,77 kg |
| 10 kg | 5,32 kg | 4,65 kg |
| 15 kg | 7,21 kg | 6,31 kg |
| 20 kg | 8,94 kg | 7,83 kg |
| 30 kg | 12,12 kg | 10,61 kg |
| 40 kg | 15,04 kg | 13,16 kg |
| 50 kg | 17,78 kg | 15,56 kg |
