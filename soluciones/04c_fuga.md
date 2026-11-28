# Paso 3 · Cómo está el cliente (1): quién se está yendo

**Sale en las láminas:**
- Ya sabemos quién es; ahora, cómo está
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
3. 03_segmentacion/dataset_trabajo.xml: cómo está hecho el dataset; ahí se explica kg_mes_esperado y cobertura_3m.
4. 03_segmentacion/como_esta_fuga.xml: lo que tienes que hacer: quién se está yendo. Síguelo paso a paso.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Empieza por el paso 1 (los tramos de cobertura_3m).
```

## Lo que tiene que salir

| Cobertura en 3 meses | n | Compra en 30 días | Margen medio al año |
|---|---|---|---|
| menos del 25 % | 1.097 | 4,6 % | 43,3 € |
| 25-50 % | 92 | 42,4 % | 81,8 € |
| 50-80 % | 154 | 51,3 % | 109,3 € |
| 80-120 % | 352 | 55,4 % | 102,8 € |
| 120 % o más | 1.452 | 52,9 % | 147,9 € |

Sin esperado (otros animales): 145. La conversión cae de golpe por debajo del 25 %: ese es el umbral.

**La fuga.** Cobertura por debajo de 0,25 y 2 pedidos o más: 604 clientes, el 18,3 % de la
cartera; 65,3 € de margen medio y 39.467 € en total al año. Compran en 30 días el
6,0 %, frente al 42,5 % del resto. Con un solo pedido y la misma cobertura hay otros
493, que no cuentan: no tenían costumbre que perder.

**Qué significa.** Son los clientes a retener. Por qué compran menos (compran fuera o su mascota ha muerto) no lo
dicen estos datos. Datos simulados: asociaciones, no causas.

Comprobado con `codigo/comprobar_pasos_caso.py`.
