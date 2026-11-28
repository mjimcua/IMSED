# Cálculo del margen (el KPI) desde los ficheros en bruto

**Sale en las láminas:**
- Cómo se calcula el margen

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
3. 03_segmentacion/calculo_margen.xml: lo que tienes que hacer: calcular el margen desde los ficheros en bruto. Síguelo.

Datos:
- 00_datos_raw_y_enunciado/brutos/pedidos_web.csv: los pedidos.
- 00_datos_raw_y_enunciado/brutos/lineas_pedido_web.csv: las líneas de cada pedido.
- 00_datos_raw_y_enunciado/brutos/productos.csv: el coste unitario de cada sku.
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Empieza por la limpieza y enséñame cuántos pedidos quitas en cada paso.
```

## Lo que tiene que salir

- Cifra de control: 3.292 clientes activos.
- Margen medio 98,6 €, mediana 49,7 €.
- Ningún cliente difiere más de 5 céntimos de la columna `margen_12m` de la tabla preparada.
