# Personalización en vivo: la idea, la regla y su test

**Sale en las láminas:**
- Lo que hace en la web
- Señales de un visitante nuevo
- Cómo se monta el test
- Qué salió
- Lo que se decidió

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
3. 05_propension_y_test/propension_senales.xml: primera parte: de dónde sale la idea. Qué hace en la web quien está cerca de su primera compra y qué regla en vivo lo aprovecha. Síguelo.
4. 05_propension_y_test/analisis_test_primera_compra.xml: segunda parte: el análisis del test que comprueba esa regla. Síguelo después.

Datos:
- 00_datos_raw_y_enunciado/tablas/sesiones_visitantes_simulado.csv: una fila por sesión de un visitante sin cuenta: las dos señales y si compró. Simulado para la clase.
- 00_datos_raw_y_enunciado/tablas/test_primera_compra_simulado.csv: una fila por visitante del test: grupo (control u oferta) y primera_compra, de 0 o 1. Simulado para la clase.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Hazlo en dos partes y para entre una y otra:
1. La idea: sigue propension_senales.xml. Cuando tengas tu regla en JSON, compárala con
   05_propension_y_test/regla_primera_compra.json, la que se puso en la web, y dime en qué se parecen y en qué no.
2. El test: sigue analisis_test_primera_compra.xml y termina con la decisión: escalar, repetir o parar, con el
   grupo de control que dejarías y qué mirarías a 90 días.
```

## Lo que tiene que salir

**La idea (primera parte).** 40.000 sesiones.

| Info nutricional | Líneas sensible o dieta | Sesiones | Compra |
|---|---|---|---|
| no | no | 21.819 | 2,1 % |
| no | sí | 9.432 | 3,6 % |
| sí | no | 6.170 | 3,9 % |
| sí | sí | 2.579 | 8,4 % |

Con las dos señales compra el 8,4 %, frente al 2,1 % sin ninguna: unas 4 veces más. Es
alguien con una mascota con un problema alimentario que está leyendo si el producto le sirve. La regla: a un visitante
sin cuenta con las dos señales en la misma sesión, un banner en la ficha con un 10 % en su primera compra, con un grupo
de control sorteado por visitante (`regla_primera_compra.json`). Para ver 3 puntos sobre el 8,4 % hacen falta unos
1.365 visitantes por grupo (la lámina da 1.397 porque usa el 8,6 % del control
del test); el test usó 3.000.

**El test (segunda parte).** 3.000 visitantes por grupo. Control 8,6 %, oferta 10,7 %: diferencia de
2,1 puntos con una banda del 95 % de ±1,5. Por cada 1.000 visitantes: 20,7 clientes de más;
margen del primer pedido -132 €; margen del primer año 2.627 € (supuesto: 150 € por cliente).

**La decisión.** Escalar a los visitantes con las dos señales, con un 10 % de control, y mirar a 90 días si esos
clientes repiten. Se puede ver funcionando en la demo de la tienda (regla de primera compra en vivo).

Comprobado con `codigo/casos_v2_datos.py`.
