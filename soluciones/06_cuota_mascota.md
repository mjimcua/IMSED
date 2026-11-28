# Paso 3 · Cómo está el cliente (2): la cuota, frente a lo que come su mascota

**Sale en las láminas:**
- Cuánto podría comprarnos
- Por debajo, en lo esperado y por encima
- Dos varas, dos grupos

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
3. 04_crm_por_mascota/racion_revisada.xml: la ración revisada: la fórmula y los factores exactos. Úsala tal cual.
4. 04_crm_por_mascota/analisis_cuota_mascota.xml: lo que tienes que hacer: la cuota y los dos grupos. Síguelo paso a paso.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).
- 00_datos_raw_y_enunciado/brutos/mascotas.csv: una fila por mascota: especie, tamaño, peso y fecha de nacimiento.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Empieza por el paso 1 (los kilos al mes que come cada mascota).
```

## Lo que tiene que salir

- Clientes con ración: 3.120; sin ración (ni perro ni gato): 172. Cuota mediana: 45 %.

| Tramo de cuota | n | Margen al año | Compra en 30 días | Pedidos al año |
|---|---|---|---|---|
| por debajo | 1.188 | 27,0 € ± 1,7 | 20,2 % | 1,7 |
| compra parte | 933 | 100,1 € ± 6,1 | 38,6 % | 5,2 |
| en lo esperado | 885 | 203,6 € ± 11,2 | 52,7 % | 8,9 |
| por encima | 114 | 143,9 € ± 31,9 | 50,0 % | 8,5 |

- Cuota baja (0,3 o menos y 2 pedidos o más): 504 clientes. De ellos, 246 están también en la fuga
  y cuentan como fuga.
- **Cuota por ganar:** 258 clientes, 46,5 € de margen medio y 11.999 € al año. Siguen comprando
  (el 52,7 % compra en 30 días), pero su cuota mediana es del 20 %.

**Qué significa.** De comparar las dos varas salen dos grupos: los que se van (604, a retener) y los que
nunca nos han comprado todo lo que come su mascota (258, a ganarles cuota). Datos simulados.

Comprobado con `codigo/comprobar_pasos_caso.py`.
