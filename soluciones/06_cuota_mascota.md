# La cuota: lo que nos compra frente a lo que come su mascota

**Sale en las láminas:**
- Por debajo, en lo esperado y por encima
- Campaña de CRM: la decisión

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
4. 04_crm_por_mascota/analisis_cuota_mascota.xml: lo que tienes que hacer: el análisis de la cuota. Síguelo.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).
- 00_datos_raw_y_enunciado/brutos/mascotas.csv: una fila por mascota: especie, tamaño, peso y fecha de nacimiento.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Para que el resultado sea el mismo cada vez que se ejecute, fija estas decisiones:
- Cuota = kg_mes_12m ÷ la ración del cliente (la suma de sus mascotas).
- Tramos: por debajo, 0,3 o menos; compra parte, más de 0,3 hasta 0,7; en lo esperado, más de 0,7 hasta 1,3;
  por encima, más de 1,3.
- En el paso 5 (proponer una acción por grupo y lo que valdría), la acción de los que están por debajo va solo a los que tienen frecuencia_12m de 2 o más. Supón que
  un 10 % de ellos pasa a comprar parte y valóralo con la diferencia de margen medio entre los dos tramos.

Empieza por el paso 1 (los kilos al mes que come cada mascota).
```

## Lo que tiene que salir

- Clientes con ración: 3.120; sin ración (ni perro ni gato): 172. Cuota mediana: 45 %.

| Tramo | n | Conversión a 30 días | Margen al año | Pedidos al año |
|---|---|---|---|---|
| por debajo (<30 %) | 1.188 | 20,2 % | 27,0 € | 1,7 |
| compra parte (30-70 %) | 933 | 38,6 % | 100,1 € | 5,2 |
| en lo esperado (70-130 %) | 885 | 52,7 % | 203,6 € | 8,9 |
| por encima (>130 %) | 114 | 50,0 % | 143,9 € | 8,5 |

- La campaña de CRM: 504 clientes por debajo con dos pedidos o más, 41,8 € de margen medio; los que compran
  parte, 100,1 €. Si un 10 % pasa a comprar parte: unos 2.934 € más de margen al año, antes del coste
  del descuento.

Comprobado con `codigo/casos_v2_datos.py`.
