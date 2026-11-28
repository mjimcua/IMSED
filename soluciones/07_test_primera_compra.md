# Propensión en vivo y el test de la primera compra

**Sale en las láminas:**
- Señales de un visitante nuevo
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
2. 05_propension_y_test/regla_primera_compra.json: la regla que evalúa la web en vivo: quién, qué señales, qué ve y quién va a control.
3. 05_propension_y_test/analisis_test_primera_compra.xml: lo que tienes que hacer: analizar el test. Síguelo.

Datos:
- 00_datos_raw_y_enunciado/tablas/sesiones_visitantes_simulado.csv: una fila por sesión de un visitante sin cuenta: info_nutricional, productos_problema (líneas sensible o dieta) y compra, de 0 o 1. Simulado para la clase.
- 00_datos_raw_y_enunciado/tablas/test_primera_compra_simulado.csv: una fila por visitante del test: grupo (control u oferta) y primera_compra, de 0 o 1. Simulado para la clase.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Antes del test, con las sesiones: tasa de compra y número de sesiones para cada combinación de las dos señales.
Después, sigue el análisis del test desde el paso 1.
```

## Lo que tiene que salir

**Las señales.**

| Info nutricional | Líneas sensible o dieta | Sesiones | Compra |
|---|---|---|---|
| no | no | 21.819 | 2,1 % |
| no | sí | 9.432 | 3,6 % |
| sí | no | 6.170 | 3,9 % |
| sí | sí | 2.579 | 8,4 % |

**El test.** 3.000 visitantes por grupo. Control 8,6 %, oferta 10,7 %: diferencia de
2,1 puntos con una banda del 95 % de ±1,5. Por cada 1.000 visitantes: 20,7 clientes de más;
margen del primer pedido -132 €; margen del primer año 2.627 € (supuesto: 150 € por cliente).

**La decisión.** Escalar a los visitantes con las dos señales, con un 10 % de control, y mirar a 90 días si esos
clientes repiten.

Comprobado con `codigo/casos_v2_datos.py`.
