# Pasos 4 y 5 · La situación y las tres acciones de CRM

**Sale en las láminas:**
- La situación, en una tabla
- ¿Qué acciones haríais?
- Tres acciones para el trimestre
- Acción 1: recuperar al de nicho
- Acción 2: proteger a los que más dejan
- Acción 3: ganar cuota sin descuento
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
4. 04_crm_por_mascota/situacion_y_acciones_crm.xml: lo que tienes que hacer: la situación y las tres acciones de CRM. Síguelo paso a paso.

Datos:
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).
- 00_datos_raw_y_enunciado/brutos/mascotas.csv: una fila por mascota: especie, tamaño, peso y fecha de nacimiento.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Empieza por el paso 1 (la tabla de la situación).
```

## Lo que tiene que salir

**La situación** (clientes · margen al año; corte de marzo, muestra del 20 %).

| Quién es | Se va | Cuota por ganar | Va bien | Un solo pedido (aparte) |
|---|---|---|---|---|
| problema alimentario | 61 · 7.070 € | 35 · 1.885 € | 337 · 79.422 € | 52 · 1.417 € |
| mascota sénior | 81 · 8.917 € | 22 · 1.382 € | 229 · 52.731 € | 55 · 1.589 € |
| perro grande o varias | 143 · 11.435 € | 53 · 4.052 € | 269 · 55.976 € | 166 · 3.815 € |
| el resto | 319 · 12.045 € | 148 · 4.680 € | 829 · 72.414 € | 493 · 5.803 € |
| total | 604 · 39.467 € | 258 · 11.999 € | 1.664 · 260.543 € | 766 · 12.625 € |

**Las tres acciones** (control: un 10 % al azar en cada una; se mide la compra y el margen a 90 días).

| Acción | Grupo | n | Margen al año | Control | Supuesto | Impacto esperado al año |
|---|---|---|---|---|---|---|
| 1. Recuperar al de nicho que se va | problema alimentario y se va | 61 | 7.070 € | 6 | vuelve 1 de cada 5; descuento del 15 % en un pedido (9,0 € por cliente) | +1.304 € |
| 2. Proteger a los que más dejan | perro grande o varias y va bien | 269 | 55.976 € | 27 | sin el detalle se irían 5 de cada 100; 5 % en un pedido cuesta 1.044 € | +1.755 € |
| 3. Ganar cuota, sin descuento | cuota por ganar | 258 | 11.999 € | 26 | 1 de cada 10 pasa a comprar parte (100,1 € de margen medio) | +1.382 € |

En total, unos 4.441 € más de margen al año en la muestra; unos 22.205 € en el negocio (×5).
En la acción 1, antes de ofrecer nada, 16 de las 61 mascotas son sénior y 7 no tienen edad: a esos, primero
una pregunta por su mascota. Quedan fuera de la campaña 543 clientes que se van y no son de nicho (32.397 € al año).

Son expectativas con su supuesto, no resultados: el efecto de verdad lo dirá cada grupo de control. Datos simulados.

Comprobado con `codigo/comprobar_pasos_caso.py`.
