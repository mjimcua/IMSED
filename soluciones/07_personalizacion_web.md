# Personalización en vivo: el argumento, la regla y el diseño del test

**Sale en las láminas:**
- Caso: personalización en vivo
- El argumento: captar clientes de nicho
- Lo que hace en la web
- Cómo reconocerlo antes de que compre
- La regla en vivo
- Cómo sabremos si funciona
- El prompt del diseño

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
3. soluciones/04b_exploracion_mascota.md: lo que salió de la segmentación por mascota (de ahí sale el argumento).
4. 05_propension_y_test/regla_primera_compra.json: la regla que se puso en la web en vivo.
5. 05_propension_y_test/diseno_personalizacion_web.xml: lo que tienes que hacer: el argumentario, las señales, la regla y el diseño del test. Síguelo paso a paso.

Datos:
- ninguno: este prompt no analiza datos: no hay datos de ningún test, porque el test no se ha hecho.

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Empieza por el paso 1 (el argumento).
```

## Lo que tiene que salir

No hay cifras que comprobar más allá de las de partida: es un prompt de diseño. Tiene que entregar una página con:

1. **El argumento.** Los clientes cuya mascota tiene un problema alimentario dejan unos 185 € de margen al año,
   frente a 54 € los que no (prompt 04b). Merece la pena captar más clientes así. Asociación en datos simulados.
2. **Las señales.** Miran fichas de las líneas sensible o dieta (view_item, que ya se registra) y abren la
   información nutricional. Este segundo evento hoy no se registra: hay que añadir view_nutrition_info.
3. **La regla en JSON**, comparada con `regla_primera_compra.json`: visitante sin cuenta, las dos señales en la misma
   sesión, banner con un 10 % en la primera compra, grupo de control por sorteo del visitante.
4. **El plan del test.** Sorteo por visitante; métrica principal, la primera compra; de control, el margen del primer
   pedido, el margen del primer año y la compra a 90 días; la tasa de partida se mide antes, con el evento ya
   registrado, y con ella se fija el tamaño (16 × p × (1 − p) ÷ δ²); no se mira a medias.
5. **La regla de decisión, escrita antes de tener datos.** Escalar solo si la diferencia supera su banda y el margen
   del primer año de los clientes de más compensa el descuento que se lleva también quien iba a comprar igual;
   repetir si no se llega al tamaño; parar si no compensa.

Ningún resultado: el test es lo que dará los datos. La regla se ve funcionando en la demo de la tienda («Hocicos
Felices en vivo»).
