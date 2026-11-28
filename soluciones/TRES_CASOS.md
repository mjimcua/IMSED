# Los tres casos que salen de los datos

Tres prompts completos, uno por caso. Cada uno se copia entero en un asistente que pueda ejecutar código y lee del
repositorio todo lo que necesita: no hay que adjuntar nada. Debajo de cada prompt está lo que tiene que salir.

1. **Caso CRM** (prompt 06b): quién es cada cliente por cómo está, y tres acciones (recuperar al de nicho que se va,
   proteger a los que más dejan y ganar cuota sin descuento), cada una con su control y su impacto esperado.
2. **Caso web en vivo** (prompt 07): por qué captar clientes de nicho, cómo reconocerlos en la web antes de que
   compren, la regla en vivo y el diseño del test que dirá si funciona. No hay resultados: el test no se ha hecho.
3. **Caso MMM** (prompt 08): dónde rinde el siguiente euro de medios y cómo probarlo.

Los datos son simulados para la clase.

---

## 1. Caso CRM: la situación y las tres acciones de la campaña

Fichero propio: [`06b_situacion_y_crm.md`](06b_situacion_y_crm.md). Sale en las láminas: La situación, en una tabla, ¿Qué acciones haríais?, Tres acciones para el trimestre, Acción 1: recuperar al de nicho, Acción 2: proteger a los que más dejan, Acción 3: ganar cuota sin descuento, Campaña de CRM: la decisión.

### Prompt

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

### Lo que tiene que salir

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

---

## 2. Caso web en vivo: el argumento, la regla y el diseño del test

Fichero propio: [`07_personalizacion_web.md`](07_personalizacion_web.md). Sale en las láminas: Caso: personalización en vivo, El argumento: captar clientes de nicho, Lo que hace en la web, Cómo reconocerlo antes de que compre, La regla en vivo, Cómo sabremos si funciona, El prompt del diseño.

### Prompt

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

### Lo que tiene que salir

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

---

## 3. Caso MMM: dónde rinde el siguiente euro de medios

Fichero propio: [`08_inversion_mmm.md`](08_inversion_mmm.md). Sale en las láminas: El modelo, probado con semanas nuevas, Dónde rinde el siguiente euro, Simulador: mueve el presupuesto, La decisión.

### Prompt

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
3. 06_inversion_mmm/analisis_inversion_mmm.xml: lo que tienes que hacer: construir el MMM, analizarlo y proponer la siguiente mejor acción. Síguelo.

Datos:
- 00_datos_raw_y_enunciado/brutos/mmm_semanal.csv: 103 semanas de inversión por canal y clientes nuevos de la web.
- 00_datos_raw_y_enunciado/tablas/clientes_segmentacion_corte_marzo.csv: el dataset de trabajo al 27/03/2026, una fila por cliente activo (3.292).

Reglas para todo el trabajo:
- Trabaja con Python (pandas, NumPy y, si hace falta, scipy). Cada cifra sale de código ejecutado, con su n.
- Lee los CSV con encoding utf-8-sig y los identificadores como texto, como dice la descripción de fuentes.
- Si una cifra de control no cuadra, para y dímelo antes de seguir.
- Los datos son simulados: las diferencias son asociaciones, no causas.

Empieza por el paso 1 del análisis preliminar (describir la inversión de cada canal antes de modelar).
```

### Lo que tiene que salir

- Cifras de control: 103 semanas y 16.840 clientes nuevos.
- Prueba con semanas nuevas: R² 0,752 en las 91 del ajuste y -0,136 en las 12 nuevas;
  error medio 13,3 clientes por semana, frente a 11,6 prediciendo la media. No predice mejor que la media.
- Modelo con las 103 semanas: R² 0,736; la base explica 8.850 clientes.

| Canal | Retardo | Media de saturación (€) | Efecto máximo (clientes/semana) |
|---|---|---|---|
| generico | 0,0 | 2.752 | 17,31 |
| nicho | 0,0 | 3.342 | 81,56 |
| social | 0,4 | 33.106 | 254,02 |
| display | 0,0 | 7.952 | 63,33 |
| afiliados | 0,6 | 10.453 | 137,74 |
| marca | 0,0 | 287 | 0,00 |
| accesorios | 0,0 | 13.597 | 9,06 |

- Siguiente mejor acción: mover 1.000 € a la semana de accesorios a nicho durante 13 semanas: +157 clientes
  (de +85 a +180), y probarlo antes con un test por regiones.

Comprobado con `codigo/comprobar_prompt_mmm.py`: siguiendo el prompt sale el mismo modelo que el de las láminas.
